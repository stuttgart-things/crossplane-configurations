# postgres-db

One database with its own role in a shared CloudNativePG cluster, from a
namespaced `PostgresDB` XR. Replaces `configurations/apps/postgres-db` of the old
`crossplane` repo, which used provider-sql.

```yaml
apiVersion: database.stuttgart-things.com/v1alpha1
kind: PostgresDB
metadata:
  name: snack-voting
  namespace: default
spec:
  clusterName: apps-dev
  postgresCluster:
    name: shared
  database: snack_voting
  owner: user:default/jdoe
  app:
    namespace: snack-voting
```

The app then finds the Secret `postgres-snack-voting` in its namespace, with
`username`, `password`, `database`, `host`, `port` and `uri`.

Database and role have the same name on purpose: the shared cluster admits a role
only to the database of its own name
([postgres-cluster](../postgres-cluster/README.md#isolation)).

## Credentials

```mermaid
flowchart LR
    V["Vault<br/>clusters/&lt;cluster&gt;/&lt;pg&gt;-&lt;db&gt;"]
    O["Vault<br/>users/&lt;name&gt;/… or groups/&lt;team&gt;/…"]
    R["Secret in the CNPG namespace"]
    A["Secret in the app namespace"]
    P["DatabaseRole"]
    H["Orderer, ZITADEL login"]
    V -->|ESO| R --> P
    V -->|ESO| A
    V -->|adopted once| O --> H
```

- The password is generated once by a [VaultSecretSet](../../vault/vault-secrets/).
  It is never in an `Object` spec.
- With `spec.owner`, the same credentials are written to the orderer's own path
  (`status.vaultPath`), which they may read after logging in to Vault with ZITADEL.
- Postgres itself does not know ZITADEL. Apps and people log in with role and
  password.

### Verify the server

`uri` uses `sslmode=require`: encrypted, but the server is not checked. When the
shared cluster takes its certificate from an issuer
([server certificate](../postgres-cluster/README.md#server-certificate)),
`status.serverCA` names the ConfigMap and key with the CA, and the Secret also has
`uri_verify_full`. The CA is a file, so the app mounts it and says where it is:

```yaml
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef: {name: postgres-snack-voting, key: uri_verify_full}
  - name: PGSSLROOTCERT
    value: /etc/postgres-ca/trust-bundle.pem
volumeMounts:
  - {name: postgres-ca, mountPath: /etc/postgres-ca, readOnly: true}
volumes:
  - name: postgres-ca
    configMap: {name: cluster-trust-bundle}
```

`PGSSLROOTCERT` works for libpq and the drivers that follow it. Others take the
path in the URL (`&sslrootcert=...`) or in their own settings.

### Rotate

1. Set `rotatePassword: true`.
2. Delete the data Secret of `<xr>-credentials` in the XR's namespace
   (`status.share.secrets[].dataSecret` of that `VaultSecretSet`). Wait until it
   is Ready again.
3. With `spec.owner`: do the same for `<xr>-owner-credentials`. In this order,
   otherwise it adopts the old password again.
4. Set `rotatePassword: false`.

ESO follows within 5 minutes and CNPG then sets the new password. In between, new
connections can fail. The app has to re-read its Secret.

## Deletion

- `Orphan` (default): database, role and Vault entries stay.
- `Delete`: the database is dropped, then the role, and the Vault entries go. A
  `Usage` keeps that order, because `DROP ROLE` fails while the role owns the
  database.

### Ordering a name again

The ConfigMap `<pg>-<db>-claim` next to the CNPG Cluster records who owns a
database name. It is created before anything else and stays after `Orphan`.

- The same `spec.owner` orders the name again: they get their data and password
  back. The claim holds the `uid` of the order that wrote it; when that is another
  order, the password is read from Vault instead of generated.
- If the Vault entry is gone although the claim is still there, the new order does
  not become Ready (`SourcesResolved=False` on `<xr>-credentials`). Set
  `rotatePassword: true` to generate a new password, then back to `false`.
- Anyone else is refused. The XR does not become Ready, `status.message` says the
  name is taken, and no credentials are created.
- To give the name away, the platform team drops the database, the role and the
  Vault entries, then deletes the ConfigMap.

`Delete` removes the claim last, once database, role and password are gone. Only
then is the name free again. Databases left behind by
v0.1.0 have no claim and are not protected.

## Backup

There is no switch here: the shared cluster is backed up as a whole.
`status.backup` shows its retention and whether archiving works.

## Limits

- The app must run on the same cluster as Postgres: `host` is a Service name.
- Two XRs must not name the same database in the same shared cluster. They would
  manage the same objects.
- An extension needs an operand image that ships it.

## Cluster preconditions

- everything [postgres-cluster](../postgres-cluster/README.md#cluster-preconditions)
  needs, with CloudNativePG 1.30 or later
- a KV v2 mount (default `postgres`) that the provider-vault
  `ClusterProviderConfig` (default `vault-cluster-secrets`) may write below
  `clusters/`, `users/` and `groups/`
- a `ClusterSecretStore` (default `vault-postgres`) on the target cluster that may
  read `clusters/<clusterName>/*`
- for `spec.owner`: Vault policies on `users/<name>/*` and `groups/<team>/*` for
  the ZITADEL login

## Examples

| File | Purpose |
|---|---|
| `xr-min.yaml` | required fields only |
| `xr.yaml` | database for one user |
| `xr-max.yaml` | every field: team owner, extensions, `Delete`, rotation |
