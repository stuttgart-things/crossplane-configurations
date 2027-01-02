# kata-node

Adds one worker node with Kata Containers to a running RKE2 cluster, from one
namespaced `KataNode` XR: more room for [micro-vm](../micro-vm/) orders
([ADR 0010](https://github.com/stuttgart-things/machinery-order-service/blob/main/docs/adr/0010-wait-for-capacity.md),
step 2).

> Tested on `kata-labul` (2027-01-01): node joined, Kata installed, a Kata pod runs
> on it. Not tested: a teardown, and an ordered micro-VM on the new node.

```yaml
apiVersion: resources.stuttgart-things.com/v1alpha1
kind: KataNode
metadata:
  name: kata-labul-2
  namespace: default
spec:
  environmentConfig: labul
  clusterName: kata-labul
  server: kata-labul.labul.sva.de
  vm:
    templateVmId: "280"
```

| Field | |
|---|---|
| `clusterName` | the cluster, as `MicroVM` orders name it. Immutable |
| `server` | DNS name or IP of its RKE2 server |
| `vm.templateVmId` | Proxmox template. Required: with the environment's value, a new template there would rebuild the node |
| `vm.cpu`, `vm.memory`, `vm.disk` | default 8, 32768 MiB, 200 GB |
| `vm.node`, `vm.tags` | Proxmox node (needs nested virtualization) and additional tags |
| `environmentConfig` | proxmoxvm's EnvironmentConfig, default `default` |
| `ansible.runID` | change it to run the join again, e.g. after a failure |
| `ansible.varsFile` | more variables for the setup of the VM |
| `ansible.joinCollections` | Ansible collections for the join, instead of the environment's |

## What it does

1. A `NativeProxmoxVM` `<name>-vm` with CPU type `host`, set up by
   `sthings.baseos.setup`.
2. An `AnsibleRun` `<name>-join` with `sthings.rke.rke2_join_worker`. It reads the
   RKE2 version and the join token from the server over SSH, joins the VM as a
   worker and labels the node `stuttgart-things.com/kata=true`. The server is not
   restarted.
3. Kata's CronJob in the cluster installs Kata on the labelled node, within 15
   minutes. The join run waits for it.

The XR is Ready only after that. `status.message` says what it is doing or what
failed.

## Preconditions

- On the management cluster: the preconditions of [proxmoxvm](../proxmoxvm/) and
  [ansible-run](../../cicd/ansible-run/). The `sthings.rke` collection has to
  contain `rke2_join_worker` (>= 27.101.1636), from the environment or through
  `ansible.joinCollections`.
- On the cluster: RKE2 with Cilium and Kata from `infra/kata` of
  stuttgart-things/flux >= v1.302.0 with `KATA_RECONCILE: "true"`. Without it the
  join run waits 30 minutes and fails.
- The Ansible credentials have to work on the server too.

## Good to know

- **The server token is on the node.** Who becomes root there can take over the
  cluster.
- The node finds the server by the IP that it had at the join. If that IP changes,
  the node may lose its cluster.
- **Deleting the XR deletes the VM at once**, with every micro-VM on it. Drain the
  node first. The Node object stays in the cluster as `NotReady`: remove it with
  `kubectl delete node`, otherwise no new node can join under that name.

## Examples

- [`xr-min.yaml`](examples/xr-min.yaml): required fields only
- [`xr.yaml`](examples/xr.yaml): a second node for `kata-labul`
- [`xr-max.yaml`](examples/xr-max.yaml): every field set
