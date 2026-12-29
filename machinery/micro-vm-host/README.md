# micro-vm-host

Prepares an existing cluster for [micro-vm](../micro-vm/) orders, from one
namespaced `MicroVMHost` XR per cluster: Kata Containers, a narrow access for the
orders, and a report of what the cluster still lacks.

> **Needs >= v0.1.1.** v0.1.0 never finishes the access, the API server rejects one
> of its Objects. Tested on 2026-12-29 with one RKE2 node (v1.35.10, Cilium 1.19.5)
> and a `MicroVM`, without a ZITADEL login. Not tested: k3s, more than one node.

```yaml
apiVersion: resources.stuttgart-things.com/v1alpha1
kind: MicroVMHost
metadata:
  name: demo1
  namespace: default
spec:
  clusterName: demo1
  nodes:
    - demo1.example.com
  environmentConfig: default
```

> **Installing Kata restarts the RKE2 or k3s service of every node in
> `spec.nodes`.** On a single-node cluster the API is away meanwhile.

| Field | |
|---|---|
| `clusterName` | the cluster, as `MicroVM` orders name it. Immutable |
| `nodes` | nodes that get Kata, by Kubernetes node name. Each needs `/dev/kvm` |
| `adminProviderConfigName` | admin access used by this XR only, default `<clusterName>-kubernetes` |
| `apiServer` | API server URL for the orders' kubeconfig. Default: the first address behind the Service `kubernetes`, port 6443. Set it with more than one control-plane node |
| `kata.install` | `false` where Kata comes another way. It is still checked. Default `true` |
| `kata.distribution` | `rke2` (default) or `k3s`, the service the installer restarts |
| `kata.fluxTag` | tag of `stuttgart-things/flux` that `infra/kata` is taken from |
| `environmentConfig` | micro-vm's EnvironmentConfig, default `default` |

## What it does

| Part | |
|---|---|
| Kata | labels the nodes `stuttgart-things.com/kata=true`, then installs [`infra/kata`](https://github.com/stuttgart-things/flux/tree/main/infra/kata) through Flux |
| Access | ServiceAccount `crossplane-micro-vm` with the kinds micro-vm composes, an admission policy that limits it to `microvm-*` namespaces, its kubeconfig and `ClusterProviderConfig` on the management cluster |
| Cilium, Gateway, ClusterSecretStore, CA ConfigMap | only checked |

`status.checks` has one entry per check, `status.message` what is missing. The XR
is Ready once every check passes. The names of Gateway, store and ConfigMap come
from micro-vm's EnvironmentConfig, so what is checked is what an order uses.

- **Rights last:** the ClusterRoleBinding is created once the admission policy and
  its binding exist, so the account does not start with rights outside `microvm-*`.
- **The token** is long-lived. On the management cluster it is in two Secrets
  beside the XR, `<name>-access` and `<name>-kubeconfig`. **Without
  `--sanitize-secrets` it is also in the status of the Object
  `<name>-access-token`**, for everyone who may read Objects there.
- **Kata counts as installed** when the node has `katacontainers.io/kata-runtime=true`.
  The RuntimeClass exists before that.

## Preconditions

- provider-kubernetes with the `ClusterProviderConfig` `in-cluster`, allowed to
  write ClusterProviderConfigs
- `ClusterProviderConfig` `<clusterName>-kubernetes` with admin rights on the target,
  as [remote-cluster](../../bootstrap/remote-cluster/) creates it
- provider-kubernetes started with `--sanitize-secrets` (or `SANITIZE_SECRETS=true`),
  off by default. It holds for the whole provider: check first that no other
  Configuration reads a Secret from an Object's status
- Flux on the target cluster (source-, kustomize- and helm-controller), with
  `kata.install`
- micro-vm >= v0.3.0, and `providerConfigName` in its EnvironmentConfig:

```yaml
data:
  providerConfigName: "{cluster}-micro-vm"
```

`<clusterName>-kubernetes`, micro-vm's default, is the admin access on clusters
built with remote-cluster. The render fails when both names are the same.

> `providerConfigName` holds for every cluster that uses the EnvironmentConfig. A
> cluster whose narrow access has another name needs its own EnvironmentConfig, or
> a ClusterProviderConfig under the new name first.

## Deleting

The access stays until no object of a `MicroVM` uses it any more (`Usage`s
`<name>-hold-*`), so the order of deletion does not matter. The admission policy goes
after the rights it limits. Kata, its Flux objects and the node label stay, because
removing Kata stops running micro-VMs and restarts the node's service.

## Not included

Gateway, certificate and External Secrets
([platform](../../bootstrap/platform/)), DNS and IP, the ZITADEL project.

## Examples

- [`xr-min.yaml`](examples/xr-min.yaml), [`xr.yaml`](examples/xr.yaml): one RKE2 node
- [`xr-max.yaml`](examples/xr-max.yaml): two k3s nodes, every field set
- [`environmentconfig.yaml`](examples/environmentconfig.yaml): the fields read here
