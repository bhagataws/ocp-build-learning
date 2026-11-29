# OpenShift OADP Backup and Restore

Quick reference for the OADP operator and the backup/restore manifests in [`OADP-Operator/`](../OADP-Operator/).

## What the setup uses

- OADP operator in `openshift-adp` (the install manifest selects OADP `1.6.2`).
- A `DataProtectionApplication` named `dpa-sample`, using the GCP plugin and the `default` backup location.
- GCP object storage bucket `openshift-oadp`, with Velero data under prefix `velero`.
- Node Agent with Kopia for file-system backup of persistent volumes.

The GCP credential Secret `cloud-credentials-gcp` must exist in `openshift-adp` and contain the key `cloud`. Keep credential files and Secret values out of Git and logs.

## Install and configure

Run from the repository root as a cluster administrator. First create the credential Secret using your secured GCP credential file:

```bash
oc create secret generic cloud-credentials-gcp -n openshift-adp \
  --from-file=cloud=/path/to/secured-gcp-credentials.json
```

Apply the operator subscription, then wait for the operator to install:

```bash
oc apply -f OADP-Operator/01-install.yaml
oc get subscription,csv,pods -n openshift-adp
```

Apply the DPA and wait for it to become ready:

```bash
oc apply -f OADP-Operator/02-dpa.yaml
oc get dpa -n openshift-adp
oc get backupstoragelocations -n openshift-adp
oc get pods -n openshift-adp
```

Check the DPA and pod status before creating backups. The backup storage location should be available.

## Back up a namespace

The sample workload manifest creates an `nginx` deployment and service in `oadp-demo`:

```bash
oc apply -f OADP-Operator/03-backup-deploy.yaml
oc get pods,svc -n oadp-demo
```

The backup examples are in [`04-backup-run.yaml`](../OADP-Operator/04-backup-run.yaml). They currently target `keycloak`, not `oadp-demo`:

- `nginx-backup` includes the `keycloak` namespace and does not request file-system volume backup.
- `keycloak-full-backup` includes `keycloak` and sets `defaultVolumesToFsBackup: true`.

To back up the sample Nginx workload instead, change the relevant `includedNamespaces` entry to `oadp-demo` before applying. Make sure the namespace in the Backup matches the namespace containing the resources you intend to protect.

```bash
oc apply -f OADP-Operator/04-backup-run.yaml
oc get backups -n openshift-adp
oc describe backup <backup-name> -n openshift-adp
```

Wait for the Backup phase to become `Completed`; investigate `Failed` or `PartiallyFailed` before relying on it. A completed backup should also be visible in the configured object storage.

## Restore

[`05-backup-restore.yaml`](../OADP-Operator/05-backup-restore.yaml) defines restores for the two sample Backup names. Apply it only after the referenced backup has completed:

```bash
oc apply -f OADP-Operator/05-backup-restore.yaml
oc get restores -n openshift-adp
oc describe restore <restore-name> -n openshift-adp
oc get all -n <namespace-to-restore>
```

The restore resource's `backupName` must exactly match an existing Backup. Check the Restore phase and its warnings/errors, then verify the restored application and persistent data. Velero generally does not overwrite existing resources during restore; test restores in an isolated namespace or cluster when possible. Do not delete an existing namespace or application just to make a restore work unless its data is safely backed up and you intend to replace it.

## Scheduled backups

[`06-schedule-backup.yaml`](../OADP-Operator/06-schedule-backup.yaml) creates the `daily-cluster-backup` schedule with these settings:

- Cron: `30 20 * * *` (daily at 20:30, according to the Velero controller's schedule timezone).
- Includes all namespaces, including `oadp-demo` and `keycloak` when present.
- Excludes `openshift-adp`, `openshift-monitoring`, and `openshift-logging`.
- Uses storage location `default`, retains backups for `720h` (30 days), and requests file-system volume backup.

```bash
oc apply -f OADP-Operator/06-schedule-backup.yaml
oc get schedules -n openshift-adp
oc get backups -n openshift-adp
```

Applying the manifest creates or updates the schedule; it does not create an immediate backup. Review namespace scope and retention before using it on a production cluster.

## Quick troubleshooting

| Symptom | Check |
|---|---|
| DPA or BackupStorageLocation not ready | `oc describe dpa dpa-sample -n openshift-adp`; verify GCP credentials, bucket access, and plugin configuration. |
| Backup fails or is partial | `oc describe backup <name> -n openshift-adp`; confirm the namespace exists and volumes can be accessed by Node Agent. |
| No workload appears after restore | Confirm the Backup completed, the Restore references its exact name, and you are checking the namespace included in that backup. |
| Persistent data is missing | Check the Backup/Restore details and Node Agent status; confirm the backup used file-system backup or the appropriate storage snapshot integration. |
| Sample backup has no Nginx resources | The sample workload is in `oadp-demo`, while the current Backup examples target `keycloak`. Align the namespace before applying the Backup. |

Useful checks:

```bash
oc get dpa,backupstoragelocations,backups,restores,schedules -n openshift-adp
oc get pods -n openshift-adp
```
