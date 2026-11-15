# OpenShift (OCP): Create a New HTPasswd User

Step-by-step notes for creating a local user in OpenShift Container Platform using the **HTPasswd identity provider**.

---

## 1. Key Concepts

| Term | Meaning |
|------|---------|
| **User** | An OpenShift object that represents a person or service that interacts with the cluster API. Permissions (roles) are granted to the User. |
| **Identity** | Records a successful login from a specific **identity provider** (IdP). Format: `<provider_name>:<username_in_provider>` (e.g. `developer:Sonu`). |
| **UserIdentityMapping** | Links one Identity to one User. Without it, a login cannot be tied to a User. |
| **Identity Provider (IdP)** | The system that authenticates the user (HTPasswd, LDAP, GitHub, OIDC, etc.). It is configured in the `OAuth` custom resource named `cluster`. |
| **HTPasswd** | A file-based IdP. Usernames and bcrypt-hashed passwords are stored in a Secret in the `openshift-config` namespace. |
| **OAuth server** | Runs in the `openshift-authentication` namespace and issues tokens after login. |
| **mappingMethod** | Defines how Identities map to Users (`claim` is the default, `lookup`, `add`, `generate`). |

**Flow:**

```
Login (HTPasswd) --> Identity (developer:Sonu) --> UserIdentityMapping --> User (Sonu) --> Roles/RBAC
```

> **Note:** With the default `mappingMethod: claim`, OpenShift **automatically creates the User and Identity on first login**. Steps 5-7 (manual create) are only **required** when `mappingMethod: lookup`, but they are useful for learning and for pre-creating users.

---

## 2. Prerequisites

- Logged in as `kubeadmin` or a `cluster-admin` user.
- `htpasswd` utility installed (`httpd-tools` package on RHEL/Fedora, `apache2-utils` on Ubuntu).
- HTPasswd IdP already configured in OAuth, using the secret `htpass-secret`.

Verify the IdP name and secret reference:

```bash
oc get oauth cluster -o yaml
```

Look for:

```yaml
spec:
  identityProviders:
  - name: developer          # <-- this is the provider name used in the Identity
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpass-secret  # <-- secret name
```

---

## 3. Steps

### Step 1: Extract the existing users from the cluster

Do this **first**, so existing users are preserved and not overwritten.

```bash
oc get secret htpass-secret -n openshift-config \
  -o jsonpath='{.data.htpasswd}' | base64 -d > users.htpasswd

cat users.htpasswd
```

Example content (hashes shortened/redacted):

```
developer:$2a$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
kubeadmin:$2a$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
dbhagat:$2a$05$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> **Never commit real password hashes or plain-text passwords to Git or share them.**

### Step 2: Add the new user to the file

```bash
htpasswd -B -b users.htpasswd Sonu '<your-password>'
```

| Flag | Meaning |
|------|---------|
| `-B` | Use bcrypt hashing (required by OpenShift) |
| `-b` | Take the password from the command line (visible in shell history, use only in labs) |
| `-c` | **Create/overwrite** the file. **Do NOT use it here**, it wipes existing users. Use it only for the very first user. |

Safer alternative (prompts for the password, nothing is stored in history):

```bash
htpasswd -B users.htpasswd Sonu
```

Check the file now has the new entry:

```bash
cat users.htpasswd
```

> To **change a password**, run the same command again for the existing username (without `-c`).

### Step 3: Replace the secret in the cluster

```bash
oc create secret generic htpass-secret \
  --from-file=htpasswd=users.htpasswd \
  -n openshift-config \
  --dry-run=client -o yaml | oc replace -f -
```

This updates the existing secret with the new file content (`--dry-run` generates YAML, `oc replace` applies it).

### Step 4: Wait for the OAuth pods to restart

```bash
oc get pods -n openshift-authentication -w
```

Wait until the `oauth-openshift-*` pods are recreated and `Running` (usually 1-2 minutes). Login will fail until the rollout finishes.

### Step 5: Create the User

```bash
oc create user Sonu --full-name="Sonu Bhagat"
oc get users
```

### Step 6: Create the Identity

Format: `<idp-name>:<username-in-htpasswd>`

```bash
oc create identity developer:Sonu
oc get identity
```

> `developer` must match the IdP `name` in the OAuth config (see Prerequisites).

### Step 7: Map the User to the Identity

```bash
oc create useridentitymapping developer:Sonu Sonu
```

Format: `oc create useridentitymapping <identity> <user>`

Verify:

```bash
oc get user Sonu -o yaml     # identities: should list developer:Sonu
```

### Step 8: Login with the new user

```bash
oc login -u Sonu                       # prompts for password
oc login -u Sonu https://api.<cluster-domain>:6443   # if not already pointed at the cluster
oc whoami                              # confirms the logged-in user
```

---

## 4. Grant Permissions (Optional)

A new user has almost no permissions by default. As `cluster-admin`:

```bash
# Project-level admin
oc adm policy add-role-to-user admin Sonu -n <project>

# Cluster-wide admin (use with care)
oc adm policy add-cluster-role-to-user cluster-admin Sonu
```

Check:

```bash
oc get rolebindings -n <project>
oc auth can-i create pods -n <project> --as Sonu
```

---

## 5. Cleanup / Delete a User

```bash
# 1. Remove the user from users.htpasswd
htpasswd -D users.htpasswd Sonu

# 2. Re-apply the secret (same command as Step 3)
oc create secret generic htpass-secret --from-file=htpasswd=users.htpasswd \
  -n openshift-config --dry-run=client -o yaml | oc replace -f -

# 3. Delete the User and Identity objects
oc delete user Sonu
oc delete identity developer:Sonu
```

> **Note:** The change is not instant. Wait about **3-5 minutes** (OAuth pods restart and caches refresh), then verify with `oc get users` and `oc get identity`.

Optional extras (only if the user still seems active):
- Remove the htpasswd entry **before** deleting the User, otherwise a new login recreates it.
- `oc logout` clears the old user from your local kubeconfig context.

---

## 6. Troubleshooting

| Problem | Check |
|---------|-------|
| `Login failed (401 Unauthorized)` | OAuth pods may still be restarting; wrong password; user missing in secret. |
| Identity created but login fails | The IdP name in `developer:Sonu` doesn't match OAuth config. |
| Existing users cannot login after update | `-c` was used and overwrote the file; re-extract/restore users. |
| Changes not reflected | Confirm the secret updated: `oc get secret htpass-secret -n openshift-config -o jsonpath='{.data.htpasswd}' \| base64 -d` |
| Check OAuth operator status | `oc get co authentication` |

---

## 7. Quick Command Reference

```bash
oc get secret htpass-secret -n openshift-config -o jsonpath='{.data.htpasswd}' | base64 -d > users.htpasswd
htpasswd -B -b users.htpasswd <user> '<password>'
oc create secret generic htpass-secret --from-file=htpasswd=users.htpasswd -n openshift-config --dry-run=client -o yaml | oc replace -f -
oc get pods -n openshift-authentication -w
oc create user <user> --full-name="<Full Name>"
oc create identity <idp-name>:<user>
oc create useridentitymapping <idp-name>:<user> <user>
oc get users; oc get identity
oc login -u <user>
```

---

## 8. Corrections Made vs. Original Notes

1. Removed `-c` from the `htpasswd` step, it overwrites the file and deletes existing users.
2. Reordered: extract existing users **first**, then add the new user.
3. Replaced `grep | awk` with `-o jsonpath`, which is cleaner and more reliable.
4. Removed real password hashes and the plain-text password from the notes.
5. Added the missing Prerequisites, permissions (RBAC), cleanup and troubleshooting sections.
6. Added the note that User/Identity are auto-created on first login with `mappingMethod: claim`.
