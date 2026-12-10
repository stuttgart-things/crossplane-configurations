# minio

A Crossplane v2 **cluster-scoped** `MinioBucket` Configuration: one XR per
bucket, composing the bucket, its policies and the users carrying them as
native [provider-minio](https://github.com/vshn/provider-minio) managed
resources.

It replaces the `mc` commands that created every bucket in the fleet by hand —
the schmetterpause archive, the packer artifacts, the OpenTofu state bucket
([#482](https://github.com/stuttgart-things/crossplane-configurations/issues/482)).

- **XR group/kind:** `storage.stuttgart-things.com/v1alpha1` / `MinioBucket`
- **Scope:** Cluster (see below)
- **Pipeline:** `function-go-templating` → `function-auto-ready`

## What it composes

| From | Composed | Named |
|---|---|---|
| the XR | `Bucket` | `spec.bucketName`, default the XR name |
| each `spec.access` entry | `Policy` | `<bucket>-<entry>` |
| each entry with `user: true` (default) | `User` | `<bucket>-<entry>`, keys into a Secret |

A user's Secret holds `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` — the
shape an S3 backend, CNPG's barman plugin and rclone all read.

```yaml
apiVersion: storage.stuttgart-things.com/v1alpha1
kind: MinioBucket
metadata:
  name: tofu-state
spec:
  access:
    - name: writer
```

That is the whole XR for "a bucket with one reader-writer": bucket `tofu-state`,
policy and user `tofu-state-writer`, and the keys in
`crossplane-system/tofu-state-writer`.

## Deleting

`spec.deletionPolicy` decides what deleting the XR does to the **bucket**:

| | |
|---|---|
| `Orphan` (default) | the bucket stays on the instance |
| `DeleteIfEmpty` | an empty bucket is removed, a full one fails the delete |
| `DeleteAll` | bucket and every object in it are removed |

Policies and users are deleted in every case: they are access, not data.
Verified on a lab MinIO — deleting a default XR left the bucket and removed its
user.

## Object lock (immutable buckets)

`spec.objectLock.enabled: true` creates the bucket with **S3 object locking**
(WORM) -- the target for immutable backups, e.g. a Kasten K10 Location Profile
with `protectionPeriod`, or Velero.

```yaml
apiVersion: storage.stuttgart-things.com/v1alpha1
kind: MinioBucket
metadata:
  name: k10-immutable
spec:
  objectLock:
    enabled: true
  access:
    - name: writer
```

MinIO enables object locking -- and with it versioning -- **only when the
bucket is created**, and provider-minio (v0.4.5) has no field for it. So the
locked path composes differently:

1. An OpenTofu `Workspace` (`aminueza/minio`, `object_locking = true`) creates
   the bucket. It runs in the namespace of the provider-minio ProviderConfig's
   credentials Secret and reuses its keys (`MINIO_USER`/`MINIO_PASSWORD` from
   `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`); the endpoint is the
   ProviderConfig's `minioURL`. Nothing is restated on the XR.
2. Only once that Workspace is Ready is the provider-minio `Bucket` composed,
   with provider-minio's claim annotation `minio.crossplane.io/lock: claimed`,
   so it adopts the existing bucket instead of failing with *bucket already
   exists*. Composing both at once would race on who creates the bucket first.
3. Policies, users and `status.share` as usual; `status.share.objectLock` is
   `true`.

Notes:

- **Fixed at creation.** The XRD refuses a change of `objectLock.enabled`; an
  existing bucket cannot be locked afterwards.
- **No default retention** is set: the backup tool sets per-object retention
  (K10 adds its own safety buffer).
- **The Workspace never deletes.** Its `managementPolicies` omit `Delete`;
  deleting the bucket stays with the `Bucket` and `deletionPolicy` -- and
  locked objects block a delete until their retention expires, whatever the
  policy says.
- **Preconditions** on top of the ones below: provider-opentofu and an
  OpenTofu (Cluster)ProviderConfig for the state backend,
  `spec.objectLock.providerConfigRef` (default `ClusterProviderConfig/s3`).

## Versioning

```yaml
spec:
  versioning:
    enabled: true
```

Turns on S3 bucket versioning, so an object that was overwritten or deleted can
be restored from an earlier version -- e.g. an OpenTofu state a bad `apply`
wrote ([#482](https://github.com/stuttgart-things/crossplane-configurations/issues/482)).
Unlike object locking it works on an **existing** bucket.

provider-minio (v0.4.5) has no field for it either, so an OpenTofu `Workspace`
`minio-bucket-versioning-<bucket>` (`aminueza/minio`,
`minio_s3_bucket_versioning`) sets it. It is composed only once the `Bucket`
is Ready, runs in the namespace of the provider-minio ProviderConfig's
credentials Secret with the same keys and endpoint as the objectLock
Workspace, and its state goes to `spec.versioning.providerConfigRef` (default
`ClusterProviderConfig/s3`). `status.share.versioning` reports `Enabled` or
`Suspended` once it is Ready.

| `spec.versioning` | Effect |
|---|---|
| left out | not managed: whatever the bucket has stays |
| `enabled: true` (the default inside the block) | `Enabled` |
| `enabled: false` | `Suspended` -- MinIO cannot turn versioning off; versions kept so far stay |

- **With objectLock** the bucket is versioned by MinIO already: no Workspace,
  `status.share.versioning: Enabled`. `enabled: false` is refused by the XRD,
  because a locked bucket cannot suspend.
- **The Workspace never deletes** (no `Delete` policy). Removing the block or
  the XR leaves versioning as it is; use `enabled: false` to suspend.
- **No lifecycle rule** expires old versions here: a bucket with frequently
  rewritten objects grows. For a state bucket that is the point.
- Verified with `aminueza/minio` against a local MinIO: `Enabled`, then
  `Suspended`, each with an empty plan afterwards and no diff on the bucket.

## Why cluster-scoped

Every kind provider-minio serves is cluster-scoped, and Crossplane v2 refuses
to compose a cluster-scoped resource from a namespaced XR:

```
cannot compose resources: cannot apply cluster scoped composed resource
"bucket" (a Bucket named ) for a namespaced composite resource
```

A bucket is instance-wide anyway — its name is unique per MinIO, not per
namespace — so a namespaced XR would promise an isolation the object does not
have. The reason is recorded on the XRD in
`stuttgart-things.com/cluster-scope-reason`, as the repo requires. The user keys
still land wherever `access[].connectionSecret.namespace` says (default
`crossplane-system`).

## bucketName is fixed

The XRD refuses any change to `spec.bucketName`, including adding or removing
it later (that moves the name to or from the XR name). Policy and User are
named `<bucketName>-<access.name>`, and provider-minio's webhook refuses a
username change ("Changing the username is not allowed"). Before this rule a
rename left the XR on `Synced=False` at `user-replication` for weeks, while
bucket and policy still updated (#551). For a new name, create a new
`MinioBucket`, move the data, delete the old one.

## Two provider behaviours worth knowing

Both found on a lab MinIO with provider-minio v0.4.5 and Crossplane 2.3.3.

**A policy is named after its Kubernetes object, not its external-name.**
`Policy` has no name field in `forProvider`, and the provider ignores
`crossplane.io/external-name`. A composed policy would otherwise land on the
instance as `tofu-state-b6ad350b4b7b` — the generated resource name — and the
user referencing it is refused with `policy not found`. The Composition
therefore sets `metadata.name` explicitly on every composed object.

**An existing bucket is adopted only with the provider's claim annotation.**
Against a bucket that already exists the provider fails with `observe failed:
bucket already exists, try changing bucket name` -- unless the `Bucket` carries
`minio.crossplane.io/lock: claimed`, the annotation provider-minio itself sets
after creating a bucket (`operator/bucket/observe.go`, v0.4.5). The objectLock
path relies on exactly that (see *Object lock*). The hand-made buckets in the
fleet could be adopted the same way; nothing does that yet.

## Ordering

A `User` is composed only once its `Policy` is Ready. provider-minio validates
in an admission webhook that the policy exists **on the instance**, so applying
bucket, policy and user together is refused once with `policy not found`.
Crossplane would retry until it passes; composing in order keeps that out of
the events.

## status.share

Absent until the bucket is Ready, never half-filled:

```yaml
status:
  share:
    bucket: schmetterpause-cnpg
    region: us-east-1
    policies: [schmetterpause-cnpg-backup, schmetterpause-cnpg-auditor]
    users:
      - name: schmetterpause-cnpg-backup
        connectionSecret: schmetterpause/schmetterpause-cnpg-backup
        vault: minio-buckets/groups/schmetterpause/schmetterpause-cnpg  # with access[].vault
```

## Cluster preconditions

- **provider-minio**, installed as `vshn-provider-minio` — the CR name the
  package manager derives from this package's `dependsOn`. See
  `examples/provider.yaml` for why the name matters.
- **A `minio.crossplane.io/v1` ProviderConfig** (cluster-scoped) whose Secret
  carries `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. See
  `examples/provider-config.yaml`.
- **Only for `objectLock` or `versioning`:** provider-opentofu and an OpenTofu
  `ClusterProviderConfig` (default name `s3`) for the Workspace's state.
- **Only for `access[].vault`:** the `vault-secrets` Configuration
  (`VaultSecretSet`, >= v0.4.0) and a provider-vault config that may write
  the entry. This is not a `dependsOn`: a cluster without Vault keeps
  installing this package.

### The credential is a dedicated user, not root

`examples/crossplane-minio-policy.json` is the exact permission set this
Configuration needs: the `admin:` actions for users and policies, and `s3:*`
for the buckets. Measured on a lab MinIO — with this policy a MinioBucket XR
creates its bucket, policy and user, and deleting it removes them again;
without the `admin:` half the user is refused.

Per instance, once:

```bash
mc admin policy create <alias> crossplane-admin crossplane-minio-policy.json
mc admin user add <alias> crossplane '<generated-password>'
mc admin policy attach <alias> crossplane-admin --user crossplane
```

Then keep those keys where the fleet keeps credentials — a Vault entry, from
which the cluster gets them (ESO where it runs, sops-git on a machinery
cluster) — and point the ProviderConfig's `apiSecretRef` at the resulting
Secret. The MinIO root account stays out of the automation.

## Putting the keys into Vault

This Configuration writes the user keys to a Kubernetes Secret. Since v0.3.0 an
access entry can put the same keys into a Vault KV entry as well (#596):

```yaml
access:
  - name: writer
    connectionSecret: {name: dev-demo, namespace: default}
    vault:
      mount: minio-buckets            # kv-v2, must exist
      path: users/mcfly/dev-demo
      # providerConfigRef defaults to ClusterProviderConfig vault-cluster-secrets
```

The Composition then composes a `VaultSecretSet` (`vault/vault-secrets`) named
`<bucket>-<entry>` **in the connection Secret's namespace**, because its
`secretKeyRef` reads its own namespace only. The entry holds
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `BUCKET`, `AWS_REGION` and
`AWS_ENDPOINT_URL` (the provider-minio ProviderConfig's `minioURL`, read as an
extra resource), which are the names AWS SDKs, the aws CLI and rclone read.
MinIO stays the source of the credential and Vault becomes the place to read
it from:

- **Keys follow the user.** The VaultSecretSet re-reads the Secret on every
  reconcile, so the keys of a recreated user land in Vault without a copy by
  hand.
- **Write waits for the Secret.** Until the user's Secret exists, the
  VaultSecretSet holds the write back (`SourceSecretMissing`) instead of
  writing a half entry.
- **Delete removes the entry.** Deleting the XR removes the entry with all
  versions (`keepOnDelete: false`, `deleteAllVersions: true`).
- **`status.share.users[].vault`** names `<mount>/<path>`.
- **The XRD refuses `vault` on an entry with `user: false`** (no user, no
  keys) and a path with `..` or `//`.

Who may read the entry is Vault policy, not this Configuration. The writer
config (`vault-cluster-secrets` by default) needs write on `<mount>/<path>`.
