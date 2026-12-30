# micro-vm

A throwaway micro-VM with VS Code in the browser, from a namespaced `MicroVM` XR:
a pod with its own kernel ([Kata Containers](https://katacontainers.io/)), a
ZITADEL login in front, and egress that is closed except for a list of host names.

> **Partly tested, 2026-12-27:** the rendered namespace, policies, micro-VM and its
> Service ran on `kata-labul` (Kata 4.3.1, Cilium 1.19.5), applied with kubectl.
> Not tested: the XR through Crossplane, the login, the route. See [Open](#open).

```yaml
apiVersion: resources.stuttgart-things.com/v1alpha1
kind: MicroVM
metadata:
  name: image-build
  namespace: default
spec:
  size: S
  clusterName: apps-dev
  owner: user:default/jdoe
  environmentConfig: labul
```

`status.url` is VS Code: `https://microvm-<name>.<clusterName>.<clusterDomain>`.

| Field | |
|---|---|
| `size` | `S` (2 CPU, 4Gi, 20Gi disk) or `M` (4 CPU, 8Gi, 40Gi disk). Immutable |
| `allowedHosts` | more hosts to reach on port 443, exact names. The one field meant to change |
| `owner` | `user:default/<name>`, the only one who may log in. Immutable |
| `clusterName` | where it runs, through the `ClusterProviderConfig` `<clusterName>-kubernetes`, or the EnvironmentConfig's `providerConfigName`. Immutable |
| `runtimeClassName` | Kata RuntimeClass, default `kata` |
| `environmentConfig` | the lab's values, see [`examples/environmentconfig.yaml`](examples/environmentconfig.yaml) |

## What it composes

```mermaid
flowchart LR
    U["Browser"] -->|TLS| G["Gateway"] --> P["oauth2-proxy<br/>own pod"]
    P -->|login| Z["ZITADEL"]
    P --> V["VS Code<br/>micro-VM"]
    V -->|"443, only named hosts"| I["Registry, LLM gateway, allowedHosts"]
```

Everything is in the namespace `microvm-<name>` on the target cluster, which is
deleted with the XR. The disk is an `emptyDir`: a new pod starts empty.

Memory and disk are requested in full. A micro-VM that does not fit on a node stays
`Pending` instead of filling the node's disk. The scheduler counts with the node's
`status.capacity.ephemeral-storage`, which the kubelet reads only when it starts:
restart it after growing a node's disk.

> **Upgrading to v0.3.1** changes the pod template: running micro-VMs restart and
> lose their files.

- **Start:** the micro-VM is created once its network policy exists, so it never
  runs with open egress.
- **Login:** one ZITADEL client per micro-VM
  ([zitadel-oidc-client](../../zitadel/zitadel-oidc-client/)), removed with the
  XR. VS Code has no login of its own and takes connections only from the
  oauth2-proxy. The proxy is a separate pod, so a shell in the micro-VM does not
  reach the client secret.

## Network

A plain NetworkPolicy knows IPs, not host names, so this uses a
`CiliumNetworkPolicy` with `toFQDNs`. Open are the EnvironmentConfig's `baseHosts`
plus `spec.allowedHosts`, on port 443. No other name resolves.

- Adding a host to `allowedHosts` changes the policy, not the pod.
- A registry often serves its layers from another host. If a pull hangs, look for
  the refused name: `hubble observe -n microvm-<name> --verdict DROPPED`.
- Cilium opens the IPs a name resolves to. Another service on the same IP, as with
  a CDN, is open too.
- Trivy loads its database from `mirror.gcr.io`, then `ghcr.io`. Keep both out of
  `baseHosts` if a scan should need an approval first.

## Cluster preconditions

[micro-vm-host](../micro-vm-host/) installs Kata, creates the narrow access and
reports which of the rest is missing.

Target cluster:

- Kata Containers and its RuntimeClass. `infra/kata` in stuttgart-things/flux
  installs it as `kata`
- Cilium with its DNS proxy. With kube-proxy replacement, Kata needs
  `socketLB.hostNamespaceOnly=true`
  ([Cilium docs](https://docs.cilium.io/en/stable/network/kubernetes/kata/), also
  on the MTU)
- a Gateway with a wildcard certificate for `*.<clusterName>.<clusterDomain>` that
  takes routes from all namespaces
- External Secrets with a `ClusterSecretStore` that reads `vault.mount`

Management cluster:

- `ClusterProviderConfig` `<clusterName>-kubernetes` of provider-kubernetes, or the
  one named by the EnvironmentConfig's `providerConfigName`
- everything
  [zitadel-oidc-client](../../zitadel/zitadel-oidc-client/README.md#cluster-preconditions)
  needs. The machine key must be allowed to manage apps in `oidc.project`, and
  the Vault login must be allowed to delete the entry, not only to write it
- an `EnvironmentConfig` with the label
  `micro-vm.resources.stuttgart-things.com/environment`

`image` must start code-server and run as user 1000. The plain code-server image
has no build tools and no scanner. `images/micro-vm-workspace` in
stuttgart-things/stuttgart-things adds rootless BuildKit and Trivy, and explains
what `newuidmap` needs under Kata.

`errorPage` in the `EnvironmentConfig` replaces the oauth2-proxy's error page, for
a lab's logo and wording. The page has to bring its images inline.

## Lifetime

There is no expiry here. An order gets one from machinery-order-service (ADR 0008).

## Open

- [x] VS Code starts under Kata, `uname -r` differs from the node
- [x] only the named hosts are reachable; the Kubernetes API, the node and plain IPs
      are not. A host added to the policy works without a new pod
- [x] only the oauth2-proxy's labels get through to VS Code
- [x] an image build without `privileged` in this pod, with `micro-vm-workspace`
- [ ] oauth2-proxy accepts `preferred_username` in its list of users
- [ ] the ZITADEL client is ready fast enough
- [x] the hosts Docker Hub uses: `production.cloudfront.docker.com` for the layers
- [x] Trivy fails, and runs through once `mirror.gcr.io` is added

## Examples

| File | Purpose |
|---|---|
| `xr-min.yaml` | required fields |
| `xr.yaml` | small micro-VM, base hosts only |
| `xr-max.yaml` | every field, with the hosts Trivy needs |
| `environmentconfig.yaml` | the lab's values |
