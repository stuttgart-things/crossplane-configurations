# cluster

A Crossplane v2 Configuration that builds a whole Kubernetes cluster — machine, distribution, access, platform — from a single namespaced `ClusterStack` XR (group `config.stuttgart-things.com`).

## Why

Standing up `u26-kind1` today means hand-writing and hand-correlating **five** XRs across two repos:

| # | Object | File (stuttgart-things/crossplane) |
|---|---|---|
| 1 | `NativeProxmoxVM` (+ baseos) | `xrs/proxmoxvm/labul/kind1/nativeproxmoxvm-u26-kind1.yaml` |
| 2 | `AnsibleRun` — k3s + Cilium | `xrs/ansiblerun/labul/kind1/ansiblerun-k3s-u26-kind1.yaml` |
| 3 | `AnsibleRun` — kubeconfig → Vault | `xrs/ansiblerun/labul/kind1/ansiblerun-kubeconfig-vault-u26-kind1.yaml` |
| 4 | `RemoteCluster` | `xrs/proxmoxvm/labul/kind1/remotecluster-u26-kind1.yaml` |
| 5 | `Platform` | `xrs/proxmoxvm/labul/kind1/platform-u26-kind1.yaml` |

That is ~250 lines in which `u26-kind1` is repeated **8×** and the VM IP `10.31.102.108` **3×** — all by hand, all after the fact, because the IP is only knowable once the VM exists.

The point of this Configuration is **not** less YAML. It is that the IP and the name stop being copy-paste facts:

- the **VM IP** is discovered from the VM child and threaded into both ansible inventories;
- **`clusterName`** becomes the VM name, the guest hostname, the ansible `cluster_name`, the Vault path, the `ClusterAccess` name and `Platform.clusterName`;
- **`platform.cni.enabled`** is derived from the distribution rather than restated.

## Usage

```yaml
apiVersion: config.stuttgart-things.com/v1alpha1
kind: ClusterStack
metadata:
  name: u26-kind1
  namespace: crossplane-system
spec:
  provider: proxmox
  size: medium
  distribution: k3s
  environmentConfig: labul
  platform:
    fluxInit: {enabled: true}
    ipReservation: {enabled: true, createDNS: true}
```

`provider` is the only required field. See [`examples/xr-min.yaml`](examples/xr-min.yaml) (defaults only), [`examples/xr.yaml`](examples/xr.yaml) (reproduces `u26-kind1`), [`examples/xr-max.yaml`](examples/xr-max.yaml) (every field, vSphere + kind).

## What gets created

```mermaid
flowchart TD
    CS["ClusterStack<br/>the XR you apply"]
    VM["NativeProxmoxVM | NativeVsphereVM<br/>{name}-vm<br/>VM + base-OS ansible"]
    D["AnsibleRun<br/>{name}-distribution<br/>k3s / kind / rke2 install"]
    K["AnsibleRun<br/>{name}-kubeconfig<br/>kubeconfig → Vault"]
    A["ClusterAccess<br/>{name}-access<br/>→ ClusterProviderConfigs"]
    P["Platform<br/>{name}-platform<br/>flux, apps, cilium, issuer"]

    CS --> VM
    VM ==>|"IP + baseos succeeded"| D
    D ==>|"succeeded"| K
    K ==>|"succeeded"| A
    A ==>|"ready"| P

    classDef xr fill:#e8f0fe,stroke:#4285f4,color:#000
    class CS,VM,D,K,A,P xr
```

Everything is a **child XR** — this Configuration never talks to a provider itself. Plus three `Usage` resources for teardown ordering.

| Depth | Resource | Name | From |
|---|---|---|---|
| 0 | `ClusterStack` | *yours* | you |
| 1 | `NativeProxmoxVM` / `NativeVsphereVM` | `{name}-vm` | [proxmoxvm](../../machinery/proxmoxvm/) / [vspherevm](../../machinery/vspherevm/) |
| 1 | `AnsibleRun` ×2 | `{name}-distribution`, `{name}-kubeconfig` | [ansible-run](../../cicd/ansible-run/) |
| 1 | `ClusterAccess` | `{name}-access` | [remote-cluster](../remote-cluster/) |
| 1 | `Platform` | `{name}-platform` | [platform](../platform/) |
| 1 | `Usage` ×3 | `platform-uses-vm`, `platform-uses-access`, `access-uses-vm` | core Crossplane |

## `distribution: rancher-rke2` — Rancher creates the cluster (v0.7.0)

The catalog entry carries a `provisioner`, and it decides the **shape** of the stack, not just which playbook runs.

```mermaid
flowchart TD
    CS["ClusterStack<br/>the XR you apply"]
    R["RancherCluster<br/>{name}-rancher<br/>Rancher creates the cluster"]
    VM["NativeProxmoxVM | NativeVsphereVM<br/>{name}-vm<br/>VM + base-OS ansible"]
    J["AnsibleRun<br/>{name}-join<br/>register + kubeconfig → Vault"]
    A["ClusterAccess<br/>{name}-access<br/>→ ClusterProviderConfigs"]
    P["Platform<br/>{name}-platform<br/>cni, issuer, apps"]

    CS --> R
    R ==>|"node command published"| VM
    VM ==>|"IP + baseos succeeded"| J
    J ==>|"succeeded"| A
    A ==>|"ready"| P

    classDef xr fill:#e8f0fe,stroke:#4285f4,color:#000
    class CS,R,VM,J,A,P xr
```

- **The RancherCluster comes first**, configured from `spec.rancher` (verbatim passthrough). The Composition supplies `name` and forces `nodeRegistration.publish`, with `secretNamespace` defaulting to the ansible pipeline namespace — `ansible-run` reads `extraEnvSecretName` from the **PipelineRun's** namespace, so a command published only next to the XR is one the join cannot read.
- **The VM waits for that Secret.** A node that boots before Rancher minted a token has nothing to join, and the play fails on an empty env var rather than retrying.
- **One join stage replaces two.** `sthings.rke.rancher_register` registers the node **and** uploads its admin kubeconfig to Vault — both need this node at this moment. Re-run it with `spec.runIDs.join`.
- **The CNI comes from the Platform, and it has to.** Every path Rancher offers runs through its proxy, which needs `cattle-cluster-agent` — an ordinary Deployment on the pod network. Until cilium runs, that pod stays `Pending` and the Rancher kubeconfig answers **403** (measured). So the cluster is reachable only through the node's own kubeconfig, the catalog entry sets `cniOwnership: platform`, and its `cniDefaults` (API address `127.0.0.1`, Gateway API, L2 announcements, externalIPs, hubble) are merged **under** whatever you put in `platform.cni`.
- **rke2 is told to stay out of the network** by the catalog's `machineGlobalConfig`: `cni: none`, `disable-kube-proxy: true`, `ingress-controller: none`, and the bundled Gateway API CRD chart disabled — it lands after the CNI and at rke2's pin, pairing with neither cilium 1.19 (1.4.1) nor 1.20 (1.6.1). Override one key with `spec.rancher.machineGlobalConfig`; it merges over the catalog's.
- **A fourth Usage:** the VM must outlive the RancherCluster, which applies Objects *through* the cluster its own node runs.

Verified end to end by hand before this existed: `rancher-join-test4` on u26-kind3, 2026-09-15 — join clean, kubeconfig in Vault, cilium through the node kubeconfig, then Rancher `Connected`, Argo CD registration with a clusterbook IP, a Vault-signed certificate and an L2-announced LoadBalancer ([#422](https://github.com/stuttgart-things/crossplane-configurations/issues/422), [#438](https://github.com/stuttgart-things/crossplane-configurations/issues/438)). See [`examples/xr-rancher.yaml`](examples/xr-rancher.yaml).

## Argo CD labels: profiles instead of a hand-written list (v0.9.0)

`rancher-join-test5` carried ~35 hand-written labels and annotations and needed **five edits** after it was ordered. That list mixed two things, and the stack now separates them:

```yaml
spec:
  profiles: [network, security, storage-openebs, observability]   # choices
  secretStores: [homerun2-pr, schmetterpause, observability]      # KV mounts ESO opens
  rancher:
    argocd:
      register: true
      labels: {env: LabUL}                                         # overrides win
      annotations:
        observability-platform.stuttgart-things.com/alert-webhook-url: https://…   # environment
```

**Profiles** are choices, from `xplane-cluster-catalog`. **Facts** are derived from what the stack composes:

| derived | from |
|---|---|
| `auto-project: true` — without it no AppProject exists and every AppSet refuses its Applications (v0.9.1) | `rancher.argocd.register` |
| `vault-server`, `wildcard-issuer-name`, `cert-manager-vault-pki: false` | `platform.vaultIssuer` |
| `kv-mounts`, `security-platform/external-secrets-stores: true` | `secretStores` |
| `security-platform/oidc-rbac: true` — ClusterRoleBindings for the lab's ZITADEL roles (argocd `oidc-rbac-security`; needs the `security` profile for the umbrella) (v0.18.0, xplane-cluster 0.29.1) | `rancher.apiserverAuthentication.enabled` (rancher-cluster >= v0.13.0: kube-apiserver `--authentication-config`, stuttgart-things#5016) |
| `secrets-config: true`, `secret-store: vault-observability`, `alert-webhook-secret-key: _omni-pitcher` | `platform.clusterSecrets` + `observability` in `secretStores` |

The opt-in gates are only ever derived: each asserts that a Vault role can read a mount, which only the stack composing the role can know. **Precedence:** profile < derived < `rancher.argocd`. The render fails on an unknown profile, on `secretStores` without `vaultIssuer`, and without an `additionalAuths` entry named `eso` — **but only while the Platform is enabled**. `platformEnabled: false` is phase 1 of every teardown; up to v0.9.1 the check fired there, the render failed, and the Platform could not be removed (rancher-join-test6). With the Platform off, `secretStores` derives nothing (v0.9.2).

### Vault token policies come from the environment, never from the order (v0.10.0)

A Vault Kubernetes-auth role has no `allowed_policies`: whoever may write the role may attach **any** existing policy. Passing `tokenPolicies` from the order would let whoever orders a ClusterStack bind a `kubeconfigs` reader to a ServiceAccount on a cluster they control — cluster-admin fleet-wide ([#454](https://github.com/stuttgart-things/crossplane-configurations/issues/454)).

So in **rancher mode** the order names stores, and the policies come from an **EnvironmentConfig**, selected by `spec.environmentConfig` via the label `cluster.stuttgart-things.com/environment` and loaded by the new `load-environment` step:

```yaml
# examples/environment-config-vault-labul.yaml
metadata:
  labels:
    cluster.stuttgart-things.com/environment: labul
data:
  vault:
    certManagerPolicies: [pki-issue]
    secretStores:
      homerun2-pr: [read-homerun2-pr]
      homerun2: [read-homerun2-clusters]
      schmetterpause: [read-schmetterpause-clusters]
      observability: [read-observability-clusters]
```

- The cert-manager auth gets `certManagerPolicies`; the whole `eso` auth (SA `external-secrets/eso`, `createServiceAccounts`) is derived with the policies of every listed store.
- **The render fails** on a hand-written `tokenPolicies` (on `vaultIssuer` or any `additionalAuths` entry), a hand-written `eso` entry, a store the environment does not map (the map is an allow-list — `secretStores: [kubeconfigs]` is rejected), and missing `certManagerPolicies` while the issuer is enabled.
- **The ansible path is unchanged**: seed-labda-1 passes `tokenPolicies` today; closing it there is a migration of its own.
- **Cluster precondition** for rancher mode: that EnvironmentConfig. Every policy it names must exist in Vault — a role referencing a missing policy is accepted and silently grants nothing.
- **A policy per cluster (v0.23.0, xplane-cluster 0.34.0).** `{cluster}` in a mapped policy name becomes the order's `clusterName`, or `metadata.name` when it sets none (v0.23.1, xplane-cluster 0.34.1; v0.23.0 failed the render for such orders): `minio-buckets: [minio-buckets-cluster-{cluster}]` gives apps-dev `minio-buckets-cluster-apps-dev`, which reads only `minio-buckets/clusters/apps-dev/*` (bucket keys for clusters, stuttgart-things#5615). Mappings without it render as before.
- **Own mounts through a credential of their own (v0.19.0, xplane-cluster 0.30.0, platform >= v0.10.0).** `vault.eso: {ownMount: true, mountProviderConfigName: vault-cluster-eso}` without `providerConfigName` keeps the `eso` auth on the issuer's Vault and in its VaultK8sAuth — nothing for a live order to adopt — and only the mount `<cluster>` plus the policy `xp-<cluster>-eso-own` go through `vault-cluster-eso` (AppRole `cluster-eso-provisioner`), for orders with `secretStores: [own]`. Orders without `own` render exactly as before. `mountProviderConfigName` without `ownMount` fails the render (LabUL, stuttgart-things#5016 A2).

See [`examples/xr-rancher.yaml`](examples/xr-rancher.yaml) for the complete order.

### ZITADEL login for the cluster's own Argo CD (v0.20.0)

stuttgart-things#5016 A4, xplane-cluster 0.31.0. With the profile `argocd`, `spec.oidc.argocd.enabled: true` composes a [`ZitadelOidcClient`](../../zitadel/zitadel-oidc-client/) `<name>-oidc-argocd` and derives the annotation `cicd-platform.stuttgart-things.com/argocd-oidc-issuer` that turns the login on:

| | from |
|---|---|
| ZITADEL app `argocd-<cluster>`, project `oidc.projects.argocd` | EnvironmentConfig |
| redirect `https://argocd.<cluster>.<oidc.clusterDomain>/auth/callback` | EnvironmentConfig |
| ZITADEL domain, machine-key Secret `oidc.zitadel.credentialsSecretName` (stack's namespace), tofu state `oidc.stateProviderConfigName` | EnvironmentConfig |
| org by ID `oidc.zitadel.orgId` (optional, v0.22.0, xplane-cluster 0.33.0) — the client then does no org lookup by name. That lookup lists orgs at instance level, so a machine key with only org roles fails with PermissionDenied (AUTH-5mWD2, labul-stack-test3) | EnvironmentConfig |
| Vault `<cicd>/<cluster>-argocd-oidc` through `vault.writer.providerConfigName` | AppSecretProfile `argocd` — what appset-argo-cd reads as `<argocd-secret-key>-oidc` |

- **Opt-in.** A cluster whose client was ordered by hand (apps-dev, on machinery-dev) must leave it off, or ZITADEL gets a second app.
- **Owned by the stack** (`releaseOnDelete: false`): deleting the stack or switching it off removes the ZITADEL app and the Vault entry; `platformEnabled: false` keeps them.
- **Render errors:** a non-rancher distribution, no profile `argocd`, a missing `oidc` key.
- **Cluster preconditions:** the zitadel-oidc-client Configuration (`dependsOn`, >= v0.3.0 since v0.22.0), the machine-key Secret in the stack's namespace, the state and writer CPCs, the lab CA in provider-opentofu (see its README), and the ZITADEL project.

See [`examples/xr-rancher-argocd-oidc.yaml`](examples/xr-rancher-argocd-oidc.yaml).

### App secrets from AppSecretProfiles (v0.11.0)

[#464](https://github.com/stuttgart-things/crossplane-configurations/issues/464), step 5. An app profile (`homerun2`, `tabletennis`) selects the ApplicationSet **and** its secrets: the catalog names the [`AppSecretProfile`](../../vault/app-secret-profile/)s its workloads read, and the stack fetches exactly those (function-kcl `ExtraResources`, by name).

For `profiles: [..., homerun2, tabletennis]` on `rke2-rancher-1` that is:

| composed / derived | |
|---|---|
| `VaultSecretSet rke2-rancher-1-secrets-homerun2` | `homerun2/rke2-rancher-1`: `authToken`, `redisPassword` generated |
| `VaultSecretSet rke2-rancher-1-secrets-schmetterpause` | `schmetterpause/rke2-rancher-1`: `password`, `session-key` generated, `username` literal; `schmetterpause/rke2-rancher-1-scoreboard`: `token` |
| stores | `homerun2`, `schmetterpause` added to `spec.secretStores` → eso policies, `kv-mounts` |
| `homerun2-platform.stuttgart-things.com/secrets-config: "true"`, `…/secret-store: vault-homerun2` | one store serves homerun2 |
| `tabletennis-platform`: `secrets-config` + store and entry per owning app (`schmetterpause-*`, `shared-object-store-backup-*`, `homerun2-*`) | v0.11.1 / xplane-cluster 0.18.0 — tabletennis reads two mounts, so the facts are published per owner instead of one `secret-store` |

`shared` keys (`githubToken`, `teamsWebhookUrl`, `openrouterApiKey`, the backup key pair) and `reads` are **never written**: consumers read `homerun2/_git-pat`, `homerun2/_teams-webhook`, `homerun2/_openrouter`, `schmetterpause/_backup` or the owning app's entry directly. Entries are deleted with every version when the **stack** goes; `platformEnabled: false` keeps them.

`spec.secretOverrides` adopts an existing value per overridable key (`vaultRef` through the writer credential, `secretKeyRef` from the XR's namespace) — the migration path for a live fleet.

The environment half extends the same EnvironmentConfig: `vault.mounts` (logical → real), `vault.shared` (name → `_` entry), `vault.reservedEntries` (live hand-seeded entries no order may take), `vault.writer.providerConfigName`. **The render fails** on a missing profile, an unmapped mount or shared name, a read from an app no listed profile brings, an invalid override, a cluster name ending in an entry suffix, or a written entry that is reserved — failing is what keeps a gap from deleting generated secrets.

**Cluster preconditions** for app profiles: the `AppSecretProfile`s, the extended EnvironmentConfig, the writer `ClusterProviderConfig` (`vault-cluster-secrets`, AppRole `cluster-secrets-writer`), and the Vault policies and `_` entries from stuttgart-things/stuttgart-things#3017.

## LabDA vSphere through the LabDA Rancher (v0.12.2)

[`examples/xr-vsphere-rancher.yaml`](examples/xr-vsphere-rancher.yaml), [#508](https://github.com/stuttgart-things/crossplane-configurations/issues/508). The join path needed nothing: it reads `status.share.ip`, whichever VM kind wrote it. What LabDA needed is around it:

- **One value, two selectors.** `spec.environmentConfig: labda` resolves both the VM environment (`vspherevm-labda`) and the Vault mapping, so [`examples/environment-config-vault-labda.yaml`](examples/environment-config-vault-labda.yaml) has to exist. It maps only the cert-manager policy (`pki-issue-4sthings`): LabDA's ESO KV lives in a second Vault (OpenBao on sthings-infra), and the stack derives both auths against one — so an order naming `secretStores` fails the render there instead of creating an eso role on the PKI Vault.
- **Its own Rancher.** `spec.rancher.environmentConfig: rancher-labda` ([rancher-cluster](../../machinery/rancher-cluster/examples/environment-config-rancher-labda.yaml), k3s `v1.35.8+k3s1`) over the `rancher-mgmt-labda` ClusterProviderConfig — not LabUL's, which a LabDA node would register across the lab boundary.
- **DNS before the join.** The LabDA Rancher answers only under `4sthings.tiab.ssc.sva.de`, and the lab resolver `10.100.101.5` does not reach that zone's PowerDNS (adding the missing apex NS on 2026-09-27 did not change that). So the base-OS stage runs `sthings.baseos.dns_zones` via `ansible.stages.baseos.extraPlaybooks` (xplane-cluster 0.23.0) with `dns_k3s_coredns: true` (sthings-baseos ≥ 26.927.1372): a route-only resolved drop-in for the node, and a `coredns-custom` manifest in k3s's manifests directory for the pods — `cattle-cluster-agent` has to resolve the Rancher to register, and without the second half the node joins while the cluster never becomes Active.
- **DHCP.** The vSphere branch emits no cloudInit; the node takes an address on the portgroup (seed-labda-1 did, 2026-08-20). clusterbook in LabDA reserves the LoadBalancer address only (`platform.ipReservation`, `clusterbookProviderConfigRef: clusterbook-labda`).
- **No Argo CD in LabDA yet**, so `profiles: []` and `argocd.register: false`; network, issuer and StorageClass come from the Platform (`apps` cert-manager/cilium/openebs, `vaultIssuer` via `provider-vault` and `vault-labda`).

**Built once, 2026-09-27** (`labda-rancher-1` on machinery, stuttgart-things#3236): DHCP `10.100.136.114`, Rancher `Active`, cilium 1.19.6, LoadBalancer `10.100.136.233` from clusterbook with `*.labda-rancher-1.4sthings…`, `vault-pki-k8s` signing from `pki/sign/4sthings.tiab.ssc.sva.de`, a PVC bound on `openebs-hostpath`. Two things to know from it: the 4sthings PKI role has `require_cn`, so a `Certificate` without `commonName` is refused with a 400 while the issuer reports Ready (`vaultIssuer.wildcardCertificate` sets one, and the role issues wildcards — the example turns it on for the Gateway's `wildcard-tls`); and the node keeps k3s's own `local-path` StorageClass as a second default beside `openebs-hostpath`.

**Cluster preconditions** on the management cluster: the two EnvironmentConfigs above; `rancher-mgmt-labda` with its kubeconfig Secret; a clusterbook `ClusterProviderConfig` for the LabDA clusterbook, trusting the LabDA PKI root (`customCA`); `default/vault-pki-source-ca-labda` with that root; and a CoreDNS that resolves the 4sthings zone (flux `coredns-lab-zone` on rke2) — Rancher's downstream kubeconfigs and the clusterbook API are named there too.

## Sizes and node count (v0.16.0)

`size` is the shape of **one** node, `nodes` is how many (xplane-cluster-catalog 0.12.0, xplane-cluster 0.27.0):

| `size` | vCPU | memory | disk |
|---|---|---|---|
| `small` | 2 | 4096 MiB | 40 GiB |
| `medium` (default) | 4 | 8192 MiB | 64 GiB |
| `medium-mem` | 4 | 12288 MiB | 100 GiB |
| `large` | 8 | 16384 MiB | 100 GiB |

| `nodes` | |
|---|---|
| unset / `1` | one node — every distribution |
| `3`, `5` | that many all-role nodes — `rancher-k3s` / `rancher-rke2` on proxmox or vsphere only (below) |

Any other count is refused by the XRD enum (an even count cannot hold etcd quorum).

**Deprecated aliases.** Up to v0.15.0 the multi-node shapes were sizes of their own. They still resolve, because `size` is immutable and a live order uses one (`labda-apps-test1`, `app-ha`):

| deprecated | write instead |
|---|---|
| `size: medium-ha` | `size: medium`, `nodes: 3` |
| `size: app-ha` | `size: medium-mem`, `nodes: 3` |

The two spellings render **byte-identical** children: [`examples/xr-vsphere-rancher-ha.yaml`](examples/xr-vsphere-rancher-ha.yaml) uses the new one and [`examples/xr-vsphere-rancher-ha-alias.yaml`](examples/xr-vsphere-rancher-ha-alias.yaml) the alias, and their goldens (`tests/render/golden/bootstrap/cluster/xr-vsphere-rancher-ha*.yaml`, including the `--all-joined` state) are the same bytes. An alias next to a `nodes` that agrees is accepted (`app-ha` + `nodes: 3`); a contradiction (`app-ha` + `nodes: 1`) fails the render and names the replacement.

`nodes` has **no XRD default**, on purpose. The API server applies schema defaults when it reads an object back, so `default: 1` would turn the live `app-ha` order into `app-ha` + `nodes: 1` — a contradiction — on its next reconcile. Unset means 1 for a t-shirt, 3 for an alias; the module decides.

## Multi-node: three all-role nodes on the Rancher path (v0.15.0)

[`examples/xr-vsphere-rancher-ha.yaml`](examples/xr-vsphere-rancher-ha.yaml), [#170](https://github.com/stuttgart-things/crossplane-configurations/issues/170). `nodes: 3` or `5` (until v0.15.0: the sizes `medium-ha` / `app-ha`) builds that many VMs on the **Rancher custom-node path** (`rancher-k3s` / `rancher-rke2`, provider `proxmox` or `vsphere`). Each node is **etcd + control-plane + worker**. xplane-cluster 0.26.0 implements it.

```
ClusterStack  size: medium-mem, nodes: 3, distribution: rancher-rke2
├─ RancherCluster          {name}-rancher    publishes the node command, as before
├─ NativeVsphereVM         {name}-vm         node 1: base-OS stage, then ...
├─ AnsibleRun              {name}-join       ... join + kubeconfig -> Vault (unchanged)
├─ NativeVsphereVM ×2      {name}-vm-2, -3   after {name}-join SUCCEEDED: base OS + join in one run,
│                                            rancher_upload_kubeconfig false, all three roles
├─ ClusterAccess, Platform                   talk to node 1, do not wait for nodes 2..N
└─ Usage                                     + rancher/access/platform/mgmt-uses-vm-<i> per extra node
```

- **Node 1 is the single-node path, byte for byte.** Every single-node order renders the same children as on v0.14.0. That was checked against all example XRs and the two live orders on machinery (app-dev, homerun2-dev2), across every build state. Nodes 2..N are added only when the order asks for them.
- **Nodes 2..N** run `sthings.baseos.setup`, the base-OS `extraPlaybooks` and `sthings.rke.rancher_register` in **one** run from their own VM XR's `spec.ansible`. That run uses node 1's base-OS vars with its own `vm_hostname` (`<cluster>-<i>`), the join vars with the upload off and the three role vars stated, base-OS ∪ join `extraCollections`, and the node-command Secret as `extraEnvSecretName`. The VM XRs keep that run sticky themselves and publish `share.ansibleSucceeded`, so nodes 2..N need no `_reemit`/`_sealed` of their own. They also have no `runIDs` lever: a failed extra node is rebuilt by deleting its VM XR.
- **Order.** Nodes 2..N register only after node 1's join succeeded, which means node 1's API server answered. Node 1 is therefore Rancher's init node, and the kubeconfig in Vault points at the etcd that bootstrapped.
- **Ready means all nodes.** `status.ready` waits for every extra node's run. `status.stage` reads `nodes` once platform and management plane are done and a node is still missing. `status.stages.nodes` shows `total`, `ready`, `pending` and `members` (name, ip, joined). ClusterAccess and the Platform do not wait, because cilium is what lets the other nodes go Ready.
- **Teardown.** Each extra VM outlives the RancherCluster, ClusterAccess, Platform and ManagementPlane, the same as node 1. Losing two of three etcd members takes node 1's API server down with them. Node 1's Usage labels are unchanged.
- **Refused at render**, so only ever on a new order (`size` and `nodes` are immutable):
  - `nodes > 1` on the ansible path (catalog `multiNode = False`);
  - a Harvester machine pool (Rancher sizes it);
  - `provider: harvester` with `infrastructure: generic` (`HarvesterVM` has no `extraEnvSecretName`);
  - a static `vm.ipv4Address`.
- **Needs** vspherevm ≥ v0.10.0 / proxmoxvm ≥ v0.14.0 (`spec.ansible.extraEnvSecretName`). `dependsOn` says so.

**DNS on rke2 in LabDA.** `dns_k3s_coredns` writes a k3s manifest and does nothing on rke2. The example sends the pod half through Rancher instead: `rancher.clusterSpec.rkeConfig.chartValues.rke2-coredns`, which rancher-cluster merges into the provisioning Cluster's `rkeConfig`. It holds two server blocks, modeled on flux `infra/coredns/components/lab-zone`: the zone `4sthings.tiab.ssc.sva.de.` forwarded to `10.100.136.115`, and the chart's default `.` block copied verbatim, because `servers` is a list and **replaces** the chart's. The node half (`sthings.baseos.dns_zones`) runs on every node, since the extra nodes inherit the base-OS hooks. `rancher.environmentConfig: rancher-labda-rke2` must be an environment with `distro: rke2` and a `kubernetesVersion`. The module refuses `rancher-rke2` against the k3s `rancher-labda`.

**Limits.**

- The kubeconfig, ClusterAccess and Argo CD point at **node 1's IP** ([#171](https://github.com/stuttgart-things/crossplane-configurations/issues/171)): three etcd members behind one address.
- There is **no resize** ([#172](https://github.com/stuttgart-things/crossplane-configurations/issues/172)).
- Addresses come from **DHCP** on vSphere, so a changed lease breaks that node's etcd peer URL.
- A successful join play means the Rancher **agent** runs on the node. Whether Rancher finished adding the etcd member shows in Rancher's cluster status.
- **No three-node reference run yet.** The first LabDA order is that run.

## A read-only kubeconfig for clusterscope (v0.17.0)

clusterscope on `platform` reads the lab's clusters through the OpenBao KV mount `clusterscope`, one entry per cluster, property `kubeconfig` ([harvester#753](https://github.com/stuttgart-things/harvester/issues/753)). Those entries must be **read-only ServiceAccount kubeconfigs, never the admin ones** in `kubeconfigs`: a ClusterSecretStore on platform can be referenced from any namespace ([#454](https://github.com/stuttgart-things/crossplane-configurations/issues/454)). Until now each entry was seeded by hand; since xplane-cluster 0.28.0 the stack does it, **opt-in per order**:

```yaml
spec:
  clusterscope:
    reader:
      enabled: true          # default false
      # all optional:
      # vaultAddr: …         default kubeconfig.lifecycle.vaultAddr
      # mount: clusterscope
      # entry: <clusterName> the cluster's name in clusterscope
      # server: https://…    default: the admin kubeconfig's server
      # credentialSecret: vault-kubeconfig-writer
      # providerConfigName: … default kubeconfig.lifecycle's, then in-cluster
```

Once `ClusterAccess` is Ready (a sticky gate, like every other) it composes **one Workspace, `{name}-clusterscope-reader`**, which reads the admin kubeconfig from `<kubeconfig.lifecycle.mount>/<kubeconfig.vaultPath or clusterName>` only to reach the cluster, creates `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding` and a token Secret — all `clusterscope-reader` in `kube-system`, get/list/watch on what clusterscope shows, no Secrets, no writes — and writes a kubeconfig to `<mount>/<entry>`. `status.stages.clusterscopeReader = {ready, emitted}` appears only when enabled; a stack without the block renders byte-identical to v0.16.4.

- **Credential:** the kubeconfig-writer AppRole (`vault-kubeconfig-writer`) needs the `write-clusterscope-kubeconfigs` policy on top of reading `kubeconfigs/data/+`. Without it the Workspace fails with a 403 on `clusterscope/data/<entry>` and the stage stays `ready: false`.
- **Seeded by hand before?** The four objects already exist and the Workspace fails with `AlreadyExists`. Delete them first (`kubectl -n kube-system delete sa,secret clusterscope-reader clusterscope-reader-token; kubectl delete clusterrole,clusterrolebinding clusterscope-reader`); the Vault entry is simply overwritten.
- **Teardown:** destroy removes the RBAC (revoking the token) and every version of the entry. The stack cannot be deleted while the Workspace exists, so phase 1 is `platformEnabled: false` **and** `clusterscope.reader.enabled: false`.
- **The token lives in TF state only** — nothing reaches the Workspace's or the XR's status.

`examples/xr-clusterscope-reader.yaml` is `xr-vsphere-rancher-ha.yaml` with the reader enabled; its `--all-joined` golden differs from that example's only by the Workspace, the seven Usages that order its teardown (VM and extra nodes, ClusterAccess, `kubeconfig-vault`, the stack itself) and the stage; `--reader-ready` observes the Workspace Ready.

## kube-apiserver OIDC on the ansible path (v0.21.0)

`ansible.apiserverAuthentication.enabled: true` (opt-in, xplane-cluster 0.32.0,
[stuttgart-things#5016](https://github.com/stuttgart-things/stuttgart-things/issues/5016) A3)
is the ansible-path counterpart of `rancher.apiserverAuthentication`. The
distribution `AnsibleRun` gets the cluster EnvironmentConfig's
`apiserverAuthenticationConfig` as `rke2_authentication_config` in its
**`varsFile`**. `sthings.rke.rke2_cluster` checks the issuer from the node,
writes `/etc/rancher/rke2/authn/authentication-config.yaml` and sets
`kube-apiserver-arg: authentication-config=…`. Example:
`examples/xr-rke2-apiserver-authn.yaml`, golden `--vm-ready`.

The render fails on:
- a distribution other than `rke2`;
- no file in the environment;
- Jinja in the file (#4878);
- an apiVersion the effective `rke2_k8s_version` does not serve;
- no `sthings-rke` >= 26.1124.1555 in the distribution stage's `extraCollections`.

The setting is **build time only**, because the distribution run is sealed. The
ansible path does not register the cluster in Argo CD, so the
`security-platform/oidc-rbac` label comes with whatever registers it.

## Gates: sticky, and keyed on success

Each stage opens when the previous one **succeeded** — not when it is Ready. An `AnsibleRun` whose PipelineRun failed still reports Ready once its Object is applied; unblocking on that would upload a kubeconfig from a cluster that was never installed.

Every gate is also **sticky**: `(previous succeeded) OR (this child already exists)`. Not emitting a composed resource is what makes Crossplane *delete* it, and bpg / VMware Tools read the VM address from the guest agent — so a momentarily empty value is normal, and without stickiness a blip would delete an `AnsibleRun` whose recreation re-runs the play against a live machine. The `AnsibleRun` children are additionally re-emitted **verbatim** from observed state, because a rebuild during that same blip would rewrite the inventory to an empty IP.

`status.stage` is the single field to look at when a build is stuck:

```console
$ kubectl get clusterstack -n crossplane-system
NAME        READY   STAGE      PROVIDER   DISTRIBUTION   ENDPOINT                     AGE
u26-kind1   true    ready      proxmox    k3s            https://10.31.102.108:6443   40m
```

## Turning the platform layer off

`spec.platformEnabled: false` stops once the cluster is targetable (ClusterAccess ready) — the useful shape for a machine that only needs to exist and be reachable. It is deliberately a **sibling** of `spec.platform` rather than a key inside it: `platform` is a verbatim passthrough of the `Platform` XRD's spec, and a block that preserves unknown fields must not also declare known ones, or schema converters emit `additionalProperties: false` and reject every passthrough key.

## Making it a cluster that builds clusters

`spec.managementPlaneEnabled: true` composes a **ManagementPlane** child alongside the Platform: Crossplane on the target, plus the providers, functions, configurations and in-cluster provider configs that let it build other clusters.

```yaml
spec:
  provider: proxmox
  distribution: rke2
  managementPlaneEnabled: true
  managementPlane:
    profile: machinery
```

That is the whole seed→control-plane path in one XR: VM, base OS, rke2, kubeconfig, ClusterAccess, Platform **and** the control plane on top.

**Default false**, unlike `platformEnabled`. Most stacks build workload clusters; a control plane is the exception, and installing Crossplane plus the fleet's twenty packages on a machine that did not ask for it is not a default anyone wants to discover.

The child is gated on `ClusterAccess`, exactly like the Platform child — both need only the ClusterProviderConfigs and neither needs the other, so they install in parallel. `status.stage` gains `management-plane`, and `ready` now means *both* components are done; a disabled one counts as done rather than pending.

What gets installed is not in this XR: it comes from a named profile in [`xplane-crossplane-catalog`](https://github.com/stuttgart-things/kcl/tree/main/crossplane/xplane-crossplane-catalog), because the package set is a fleet fact. See [management-plane](../management-plane/).

`clusterName` is supplied by this Composition and a passed-through one **cannot** win — it is the one field this layer owns, and two sources would let the child point at a different cluster than the stack that built it.

## The API endpoint is derived, not copied

When `platform.vaultIssuer` is enabled and `kubernetesHost` is unset, it is injected from `ClusterAccess`'s discovered `status.share.apiEndpoint`. Every `Platform` in the fleet states it by hand today — a literal node IP that goes stale the moment the machine is rebuilt with a new DHCP lease, and nothing notices until an issuer stops working.

An explicit value always wins, so pointing at a VIP or a load balancer stays possible.

This does **not** make the endpoint highly available: it is one node's address, and with multi-node it will be the *first* node's. That is a deliberate interim choice — HA for the control plane's state, not for its reachability — tracked in [#171](https://github.com/stuttgart-things/crossplane-configurations/issues/171) along with the one thing that has to happen early: `--tls-san` is set at **install** time, so a VIP introduced later needs its name in the certificate from the start or every existing cluster needs new certs.

## What you cannot set

- **`platform.cni.enabled`** — derived from the distribution's CNI ownership. k3s installs cilium itself (its config disables flannel and kube-proxy, so the role *must*), and rke2 does the same via `rke2_cni: none` + `install_cilium: true`; kind is built deliberately without one. Setting it by hand is how a cluster ends up with two CNIs. Your other `cni` keys (chart version, values) pass through untouched.
- **`platform.clusterName`** — supplied from `clusterName`.
- **Placement** — node, datastore, bridge, vlan, pool (Proxmox) or the MOIDs (vSphere) live in the per-environment `EnvironmentConfig`. Keeping them out is what makes `provider` a one-word switch rather than a second placement API.

## `clusterName` reaches the cluster itself, not just the resource names

For `distribution: kind` the name is passed as **`kind_cluster_name`**, which is the var `sthings.container.kind` actually reads — `cluster_name` reaches only the upload play, where it is the Vault secret name. Until [#232](https://github.com/stuttgart-things/crossplane-configurations/issues/232) that var was never set, so every kind cluster was built under the play's own default, `dev`, while the `Cni` child aimed cilium at `<clusterName>-control-plane`. That container did not exist, and with `kubeProxyReplacement: true` it deadlocks rather than degrades: nothing programs the `10.96.0.1` VIP until cilium is up, so there is no fallback route to the API. Every node stays `NotReady`, the cilium operator crashloops and its agents sit at `Init:0/6` — with all three ansible stages reporting success, because the failure is only visible inside the target cluster.

The name is set in **both** ansible stages. `upload_kubeconfig_vault` derives `kubeconfig_path` from `kind_cluster_name` too, and before the fix both plays independently defaulted to `dev` and therefore agreed by accident — the upload worked only because the cluster was equally misnamed. Setting it in the distribution stage alone would have broken a working upload.

**Clusters built before v0.2.1 keep the name `dev`.** A completed Tekton `PipelineRun` is immutable, so nothing renames them in place: rebuild the stack, or re-run the distribution stage with `rebuild_kind_cluster` overridden (`rebuild_kind_cluster` is pinned `false` precisely so a reconcile never destroys a live cluster).

## Immutable fields

`provider`, `clusterName`, `distribution`, `size` and `nodes` are rejected on update by CEL. The first three are obvious; `size` is blunt on purpose — a deprecated alias still carries a node count, and CEL cannot see the catalog to tell a cpu change (in place) from a node-count change (a rebuild). Day-2 scaling is [#172](https://github.com/stuttgart-things/crossplane-configurations/issues/172).

`nodes` (v0.16.0) is stricter than `size`: it cannot be **added** to an existing order, changed or removed (`has(self.nodes) == has(oldSelf.nodes) && …`). `size` always carries its default, `nodes` has none, so the lenient `!has(oldSelf…)` form would have let a single-node order grow by adding `nodes: 3`. The rule is two `has()` and an integer compare — constant CEL cost (unlike the unbounded string that overran the budget in v0.11.0, #473). Checked on a throwaway kind API server with a CRD built from this XRD: the CRD establishes; an `app-ha` order without `nodes` updates normally and refuses an added `nodes: 3`; `nodes: 3 → 5` and removing `nodes` are refused; `nodes: 2` is refused by the enum.

`vm.templateVmId` / `vm.templateUuid` are create-only in the underlying providers: changing either forces delete+recreate rather than a re-clone.

## Deliberate re-runs are per stage

```yaml
runIDs:
  kubeconfig: "2"    # re-runs the upload only
```

Bumping a stage's id suffixes its `PipelineRun` and wrapped Object, which is what makes provider-kubernetes create a *new* run — a completed Tekton `PipelineRun` is immutable and the wrapped Object excludes `Update`, so editing anything else is a **silent no-op** (see [ansible-run](../../cicd/ansible-run/)).

It is a **map, not a single value**, and that is the whole point: one global id renames every stage, so repairing the kubeconfig upload also re-runs the k3s install against a live cluster. That is exactly what the fleet's hand-written XRs warn about in their headers — and exactly what happened on the first live build of this Configuration. A re-run has to name its stage.

The base-OS stage is absent on purpose: it runs from the VM XR's own `spec.ansible`, whose XRD has no re-run knob.

## Cluster preconditions

Beyond the wrapped Configurations' own (see each):

- **Tekton** plus the `ansible-credentials` Secret in the pipeline namespace, and an in-cluster provider-kubernetes config — the ansible stages need them.
- **`provider-kubeconfig`** with a `vault-kubeconfigs` ClusterProviderConfig — see [remote-cluster](../remote-cluster/). That is the **read** side. The **write** side is a Secret in the pipeline namespace, `kubeconfig.vaultSecretName`, defaulting to `vault` — the same name the fleet's sops-git-secrets already materializes, so nothing extra is needed. Until v0.3.1 it defaulted to `vault-kubeconfigs`, matching the ClusterProviderConfig's name but naming a Secret nothing creates; every fresh management cluster failed the upload with `failed to determine alias name from login request` until the alias was made by hand.
- A per-environment **`EnvironmentConfig`** for the chosen provider (`proxmoxvm.…/environment` or `vspherevm.…/environment`) matching `spec.environmentConfig`.

## Verification status

Be precise about what has and has not been proven, because the gaps are where the next surprise lives.

**Proven on a real cluster** (kind1 → Proxmox LabUL, 2026-07-27): the full build chain. One `ClusterStack` produced a VM, ran base-OS provisioning, installed k3s, uploaded the kubeconfig to Vault, and had `ClusterAccess` read it back and emit both ClusterProviderConfigs — `status.ready: true`, endpoint discovered, cluster targetable by name. Deleting the `ClusterStack` removed every resource with no permanent finalizer hangs, and the Proxmox VM was destroyed.

**`distribution: kind` is fixed but NOT yet re-proven.** The first live kind build (kind1 → Proxmox LabUL, 2026-08-10) produced a cluster named `dev` and a deadlocked cilium — [#232](https://github.com/stuttgart-things/crossplane-configurations/issues/232), fixed in v0.2.1 by passing `kind_cluster_name`. The fix is covered by unit tests in the KCL module, not by a live build; until a kind `ClusterStack` reaches `status.ready: true` with `kubectl get nodes` `Ready` on the target, treat the kind path as unverified. The k3s chain below is the one with a live run behind it.

**`distribution: rke2` (new in v0.3.0) is PROVEN as a `ClusterStack`** — u26-kind3 → Proxmox LabUL, 2026-08-12, on v0.3.1. One XR of six lines (`provider`, `size`, `distribution`, `environmentConfig`, `platformEnabled: false`) produced a VM, base-OS'd it, installed rke2, uploaded the kubeconfig to Vault, and had `ClusterAccess` read it back:

```
u26-rke2-1   true   ready   proxmox   rke2   https://10.31.102.191:6443
  status.share: clusterType rke2, serverVersion v1.35.1+rke2r1, cniOwnership self
  ClusterProviderConfigs: u26-rke2-1-kubernetes, u26-rke2-1-helm
  target cluster: u26-rke2-1.labul.sva.de  Ready  control-plane,etcd  v1.35.1+rke2r1
                  cilium + cilium-envoy + cilium-operator Running
```

70 minutes wall clock: ~7 to a base-OS'd VM, ~10 for rke2, ~2 for the upload. Nothing in the XR names the IP or the cluster name twice.

The catalog entry behind it was written only after a separate reference run, as `xplane-cluster-catalog`'s `main.k` demands: on 2026-08-11 an `AnsibleRun` drove `sthings.rke.rke2_cluster` against a VM u26-kind3 had built (VMID 132), producing the same version pair.

**What this run cost, and what it therefore proves about a fresh cluster:** two RBAC grants, both documented in [remote-cluster](../remote-cluster/) §3 and neither previously exercised — `create remoteclusters`, and `patch clusterproviderconfigs.helm.m.crossplane.io` for a dry-run SSA on an *Observe-only* Object. The second is the one to remember, because it fails deceptively: `status.ready` goes **true** and `status.share` fills in, while only Crossplane's own `Ready` condition stays False. A stack can look finished and not be.

**`platformEnabled: true` on rke2 is proven too** — same cluster, same day. Flipping the flag brought the Platform child up in about two minutes: `flux-operator` (chart 0.55.0) installed, the `FluxInstance` reconciled to Flux v2.9.2, the `cert-manager` OCIRepository and Kustomization applied v1.18.1, and cert-manager, cainjector and webhook all Running on the target. `componentCount 2 / readyComponents 2`.

Note what was *not* set: `cni`. On rke2 the ansible role already installed cilium, so the Composition derived `cni.enabled = false` from the catalog's `cniOwnership: self` and composed no `Cni` child — the one field whose hand-setting puts two CNIs on one datapath.

The **kubeconfig stage** for rke2 is proven too, and separately — it is the only thing xplane-cluster 0.4.0 changed in code. On 2026-08-12 an `AnsibleRun` carrying exactly the vars the Composition emits (`kubeconfigStage.vars` + `clusterNameVars` + the new `_serverPaths` lookup) ran against that same VM: the kubeconfig was fetched from `/etc/rancher/rke2/rke2.yaml`, IP-rewritten, stored raw under `kubeconfigs/rke2-reference`, and `kubectl` against it returned the `Ready` node. Three things that a render cannot check — `ansible_become` reaches a 0600 root:root file, and `replace_ip` is **not** a no-op on rke2 (its kubeconfig ships `server: https://127.0.0.1:6443`, so uploading it verbatim would store a kubeconfig no other machine can use, failing much later in `ClusterAccess`).

That run is also what found the `vaultSecretName` default bug fixed in v0.3.1.

Two values in that entry are pinned **against** the play's own defaults, deliberately: `rke2_k8s_version: 1.35.1` and `rke2_release_kind: rke2r1`, where `sthings.rke.rke2_cluster` defaults to 1.36.1 / rke2r2. Every rke2 cluster this fleet runs is on the former pair; shipping the play default would have pinned a combination nobody here has booted — the same trap the k3s entry already records.

**Teardown needs two phases — and with them it is clean.** Deleting a `ClusterStack` that has a Platform child in one step does **not** work: a live run tore the whole tree down in parallel within about three seconds, the `ClusterAccess`'s `RemoteCluster` (owner of the kubeconfig Secret and both ClusterProviderConfigs) went while the Platform's own resources still needed those credentials, and four resources were left behind — a stuck `flux-instance` Object, a `flux-operator` Release that was never deleted at all, and both ClusterProviderConfigs.

The three `Usage` resources that order the children cannot prevent this. They are **composed children of the same XR**, so deleting the `ClusterStack` removes them in the same parallel sweep, and a Usage whose object is gone blocks nothing. They are kept because they do work when a child is deleted on its own; they just cannot order the teardown of their own parent.

**Since v0.3.2 a fourth Usage makes the wrong order impossible rather than silently lossy.** It protects the **composite itself** — `of: ClusterStack/<name>`, `by: Platform/<name>-platform` — and that is what lets it escape the sweep: Crossplane's no-usages webhook matches `apiGroups[*] / resources[*]` on DELETE by the `crossplane.io/in-use` label, so it fires on an XR as readily as on a managed resource, and it fires at **admission**, before Crossplane deletes anything.

```
$ kubectl delete clusterstack u26-rke2-1
Error: admission webhook "nousages.protection.crossplane.io" denied the request:
This resource is in-use by 1 usage(s), including the *v1beta1.Usage
"stack-uses-platform" (in namespace "default") by resource Platform/u26-rke2-1-platform.
```

It is emitted only while the Platform child exists, so `platformEnabled: false` clears it and the delete goes through. It carries `replayDeletion: false`, unlike the other three: replay re-issues a blocked delete once the blocker is gone, which is convenient for a child and dangerous for a whole stack — an abandoned `kubectl delete` would turn a later, unrelated `platformEnabled: false` into a surprise teardown.

**Namespace deletion is the footgun.** The namespace controller issues a DELETE per object, hits the same webhook, and the namespace sits in `Terminating`. True of Usages in general; worse here because the blocked object is the composite. Clear the guard first (`platformEnabled: false`, or delete the Usage) before deleting a namespace that holds a `ClusterStack`.

### The supported procedure

```bash
# Phase 1 — remove only the Platform child. ClusterAccess and the VM stay, so the
# kubeconfig Secret and both ClusterProviderConfigs still exist and the
# Platform's Objects can finalize against a reachable cluster.
kubectl patch clusterstack <name> -n <ns> --type=merge -p '{"spec":{"platformEnabled":false}}'
kubectl wait --for=delete platform/<name>-platform -n <ns> --timeout=5m

# Phase 2 — now delete the stack itself.
kubectl delete clusterstack <name> -n <ns>
```

Since v0.3.2 you cannot get this wrong by accident — skipping phase 1 is rejected, not silently mis-executed.

**Played through end to end on `u26-rke2-1`, 2026-08-12, on v0.3.2** — an rke2 stack with a live Platform (Flux + cert-manager on the target), not a dry run:

| step | result |
|---|---|
| Composition emits the guard | `stack-uses-platform`, `of: ClusterStack/u26-rke2-1`, `by: Platform/…`, `replayDeletion: false`; `crossplane.io/in-use=true` on the composite |
| **real** `kubectl delete clusterstack` | rejected by the webhook. No `deletionTimestamp`, all three platform XRs still `Ready` — the command was a no-op, not a partial teardown |
| phase 1 (`platformEnabled: false`) | ~80 s. Guard removed after ~16 s, Platform child finished ~60 s later. `access-uses-vm` correctly survived |
| phase 2 (`kubectl delete`) | **22 seconds**, and zero leftovers |
| Proxmox | VM 132 destroyed |

Nothing was left behind: no ClusterStack, VM, AnsibleRuns, ClusterAccess, Usages, RemoteCluster, Objects, Releases, ClusterProviderConfigs, kubeconfig Secret or PipelineRuns. Only the two `in-cluster` ClusterProviderConfigs that belong to the management cluster remained.

Compare the same command *before* the guard: on kind1 it tore the tree down in about three seconds and stranded four resources, reporting success.

**One honest gap.** The guard clears as soon as the Composition stops emitting it, which is ~60 s *before* the Platform child finishes deleting. A `kubectl delete` fired inside that window is accepted and can still strand resources. That is exactly what the `kubectl wait --for=delete platform/<name>-platform` line above is for — the guard removes the silent failure from the common case, it does not remove the wait.

Verified end to end on a live cluster: phase 1 removed the Platform child and its resources in 50 seconds with nothing wedged, and phase 2 left **zero** leftovers — no Objects, Releases, ClusterProviderConfigs, kubeconfig Secret, RemoteCluster or PipelineRuns, and the Proxmox VM destroyed.

A `ClusterStack` with `platformEnabled: false` from the start tears down cleanly in one step; the two phases are only needed once a Platform child exists.

## Not supported yet

- **Multi-node outside the Rancher custom-node path.** Since v0.15.0, `nodes: 3|5` (until v0.15.0: `medium-ha` / `app-ha`) builds N all-role nodes with `rancher-k3s` / `rancher-rke2` on proxmox or vsphere (see above). Other shapes still fail the render:
  - k3s, kind and rke2 through ansible: their catalog entries declare `multiNode = False`, because deploy_configure_rke would need the master inventory groups across N VMs;
  - a Harvester machine pool;
  - worker-only nodes, which need an API address every node can reach ([#171](https://github.com/stuttgart-things/crossplane-configurations/issues/171)).
- **An API endpoint that is not node 1's IP** — [#171](https://github.com/stuttgart-things/crossplane-configurations/issues/171).
- **Day-2 scaling** — [#172](https://github.com/stuttgart-things/crossplane-configurations/issues/172).

## Local render

```bash
crossplane render examples/xr.yaml apis/composition.yaml examples/functions.yaml
# or: CONFIG=bootstrap/cluster XR=xr.yaml task render
```

Offline this emits **only the VM child** — every other stage is gated on live status that `render` has none of. That is expected, not a bug. To exercise the chain, pass `--observed-resources` with fake children carrying `status.share.ansibleSucceeded` / `status.succeeded` / `status.ready`.
