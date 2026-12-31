# postgres-cluster

A shared [CloudNativePG](https://cloudnative-pg.io) cluster on a target cluster,
from a namespaced `PostgresCluster` XR. The platform runs it; databases in it are
ordered with [postgres-db](../postgres-db/).

## What gets created

| Object on the target cluster | When |
|---|---|
| `Namespace` (created if missing, never deleted) | always |
| CNPG `Cluster` | always |
| `ExternalSecret` with the S3 key pair and the endpoint's CA | backup or recovery |
| `ObjectStore`, `ScheduledBackup` | `backup.enabled` (default) |
| `ObjectStore` `<name>-origin`, read only | `recovery` |
| `PodMonitor`, `PrometheusRule` | `monitoring.enabled` |
| cert-manager `Certificate` `<name>-server-cert` | `serverCertificate` |

## Backup

Barman always backs up the **whole instance** and its WAL, never one database.
So retention is a property of this XR: a second retention tier is a second
`PostgresCluster`. `backup.enabled: false` is for short-lived dev and demo
clusters only.

A green XR does not prove a backup. These two do:

- `status.backup.archiving` is `True`
- a `Backup` on the target cluster reaches phase `completed`

Enabling or disabling backup on a running cluster restarts Postgres.

Order the bucket separately ([minio](../../storage/minio/)), so the backups
outlive this XR.

## Monitoring

`monitoring.enabled: true` scrapes every instance and creates these alerts. It is
off by default because it needs the Prometheus Operator CRDs on the target cluster.

| Alert | Severity | When |
|---|---|---|
| `PostgresWALArchivingFailing` | critical | the last archive attempt failed, none succeeded for 15 min |
| `PostgresStorageAlmostFull` | critical | less than `storageMinFreePercent` (10) free on a volume for 15 min |
| `PostgresWALArchiveBacklog` | warning | more than 10 WAL segments waiting for 30 min |
| `PostgresBackupTooOld` | warning | newest base backup older than `backupMaxAgeHours` (26) |
| `PostgresBackupMissing` | warning | still no base backup after `backupMaxAgeHours` |
| `PostgresBackupFailed` | warning | a base backup failed after the last successful one |
| `PostgresMetricsMissing` | warning | no metrics for 10 min, so the others cannot fire |

Without backup only the storage and the metrics alert exist. Where alerts go is
the target cluster's Alertmanager's business: check once that one arrives.

On a hostpath StorageClass the volume size is not enforced, and the storage alert
sees the node's disk. The default of 10 percent stays below the kubelet's image
clean-up, which starts at 85 percent used.

With `deletionPolicy: Orphan` both objects stay on the target cluster, like the
Cluster itself, when the XR is deleted or monitoring is switched off again.

## Server certificate

By default CNPG signs the server certificate with a CA of its own, which clients
do not have. With `serverCertificate.issuerRef` it comes from cert-manager:

```yaml
serverCertificate:
  issuerRef:
    name: cluster-ca
```

Clients then use `sslmode=verify-full` with the ConfigMap in `trustBundle`
(default `cluster-trust-bundle`).

- The issuer must sign in-cluster names such as `shared-rw.postgres-shared.svc`.
- Its CA must **keep its key on renewal** (`rotationPolicy: Never`). Otherwise
  the bundle stops matching the certificate until that is reissued.
- The Cluster switches only after the certificate was issued;
  `status.serverCertificate.issuer` shows which one is in use.
- Clients that pinned CNPG's CA (`<name>-ca`) must change to the bundle.
- The client CA stays CNPG's own, so the issuer cannot create database logins.

## Recovery

`recovery` is read only when the CNPG Cluster is created. `backup.serverName`
must differ from `recovery.sourceServerName`: the plugin refuses a non-empty
archive, and the restored cluster would run without ever backing itself up. The
Composition refuses to render that case.

To get back **one** database, recover into a temporary `PostgresCluster` and copy
it with `pg_dump` and `pg_restore`. This is not automated.

## Isolation

PostgreSQL lets every role connect to every database by default, and CNPG's
`Database` cannot revoke that. The cluster therefore carries two `pg_hba` rules:

```text
hostssl sameuser all all scram-sha-256
host all all all reject
```

A role reaches only the database of its own name, and only over TLS. Every
database here must have an owner role with the same name, which `PostgresDB`
guarantees.

## Deletion

`deletionPolicy: Orphan` (default) leaves the CNPG Cluster running when the XR is
deleted. `Delete` removes it **with its volumes and every database in it**.

## Cluster preconditions

On the management cluster:

- the `ClusterProviderConfig` `{clusterName}-kubernetes`
  (see [remote-cluster](../../bootstrap/remote-cluster/))

On the target cluster:

- CloudNativePG 1.30 or later (`DatabaseRole`, used by postgres-db)
- for backup and recovery: the Barman Cloud plugin, External Secrets, the
  `ClusterSecretStore` named in `objectStore.credentials`, and the CA ConfigMap
  (default `cluster-trust-bundle`) in the Cluster's namespace

- for `serverCertificate`: cert-manager and the issuer
- for monitoring: the Prometheus Operator CRDs, and a Prometheus that selects
  `PodMonitor` and `PrometheusRule` objects in the Cluster's namespace

## Examples

| File | Purpose |
|---|---|
| `xr-min.yaml` | demo cluster without backup |
| `xr.yaml` | shared cluster, 7 days retention |
| `xr-max.yaml` | every field: restored from another archive, 3 instances |
