# harvester-vm — Crossplane Configuration

A Crossplane v2 Configuration that provisions a Harvester / KubeVirt virtual machine from a namespaced `HarvesterVM` XR.

## Overview

The Composition pipeline first loads shared per-environment infrastructure defaults via [`function-environment-configs`](https://github.com/crossplane-contrib/function-environment-configs), then:

1. renders a [`VolumeClaim`](../../k8s/volume-claim/) composite (the VM's root disk PVC) and a [`CloudInit`](../../k8s/cloud-config/) composite (the bootstrap Secret `<vmName>-cloud-init`) via [`function-patch-and-transform`](https://github.com/crossplane-contrib/function-patch-and-transform), then
2. renders a KubeVirt `VirtualMachine` (`kubevirt.io/v1`) as a [provider-kubernetes](https://github.com/crossplane-contrib/provider-kubernetes) `Object` via [`function-go-templating`](https://github.com/crossplane-contrib/function-go-templating), wiring in the PVC and the cloud-init Secret, plus an Observe-only `Object` on the resulting `VirtualMachineInstance` whose reported IP is surfaced on `status.share.ip`, and — when `spec.ansible.enabled` is set — an [`AnsibleRun`](../../cicd/ansible-run/) (Tekton PipelineRun) gated on that IP for post-create base-OS provisioning.

Per-VM settings (vm name, cpu, memory, disk, cloud-init users/packages, …) come from the XR spec. Shared infrastructure settings (provider config, storage class, target namespace, Multus network, base image) default from an `EnvironmentConfig` and are overridable per XR.

> This Configuration composes the repo's `volume-claim` and `cloud-config` Configurations — both are declared as `dependsOn` and must be installed on the cluster.

## Features

- **Composed building blocks** — reuses `volume-claim` (PVC) and `cloud-config` (cloud-init Secret) rather than re-implementing them.
- **Shared defaults via EnvironmentConfig** — `spec.environmentConfig` (default `default`) selects a Crossplane `EnvironmentConfig` (matched by the config-scoped label `harvester-vm.resources.stuttgart-things.com/environment`) whose `data` supplies per-environment defaults for `providerConfigRef`, `storageClassName`, `namespace`, `networkName` and `imageId`. Anything set explicitly on the XR spec wins; if no EnvironmentConfig matches, XR spec / built-in defaults apply. The label key is namespaced to this Configuration so it never collides with another Configuration's EnvironmentConfig. See [`examples/environmentconfig.yaml`](examples/environmentconfig.yaml).
- **Harvester image wiring** — `imageId` is rendered into the PVC annotation `harvesterhci.io/imageId`.
- **VM IP on status** — an Observe-only provider-kubernetes `Object` reads the `VirtualMachineInstance` and the Composition lifts its agent-reported IP onto `status.share.ip` (and the VMI `phase` onto `status.vm.ready`). This matches the `status.share.ip` convention of the OpenTofu-backed VM Configurations, so a `HarvesterVM` can feed the same shared provisioning / Ansible layer. **Requires the in-guest QEMU guest agent** — `cloudInit.packages` defaults to `[qemu-guest-agent]` for this reason; on a bridge/Multus network the VMI reports no IP without it.
- **Ready means reachable** — the XR reports Ready only once `status.share.ip` is filled, and with Ansible enabled only after the run has succeeded. See [When is the VM Ready?](#when-is-the-vm-ready).
- **Optional Ansible base-OS provisioning** — set `spec.ansible.enabled: true` to emit an `AnsibleRun` (Tekton PipelineRun) **after** the VM is Running and its IP is known; the IP auto-populates the Ansible inventory (`all+["<ip>"]`). Disabled by default — a plain `HarvesterVM` creates only the VM. Reuses the same IP gate as the OpenTofu path. Composes the repo's [`ansible-run`](../../cicd/ansible-run/) Configuration (declared as `dependsOn`).

## Status

| Field | Description |
|---|---|
| `status.share.ip` | VM IP address(es) as reported by the QEMU guest agent on the VMI. `[]` until the guest boots, leases an address and the agent reports. |
| `status.vm.ready` | `true` once the VMI `phase` is `Running`. |
| `status.ansibleReady` | `true` when the emitted `AnsibleRun`'s PipelineRun `Succeeded`. Always `true` when Ansible is disabled. |
| `status.vm.name` / `status.volume.*` / `status.cloudInit.*` | VM name and composed-resource readiness. |

> The IP only appears when `qemu-guest-agent` is installed **and** running in the guest. Verify with `kubectl get vmi -n <ns> <vmName> -o jsonpath='{.status.interfaces[0].infoSource}'` — the output must contain `guest-agent`.

## Parameters

| Parameter | Source | Default | Description |
|---|---|---|---|
| `volume.pvcName` | XR (required) | - | Root disk PVC name |
| `volume.storage` | XR | `10Gi` | Disk size |
| `volume.accessModes` | XR | `[ReadWriteOnce]` | PVC access modes |
| `volume.volumeMode` | XR | `Filesystem` | PVC volume mode |
| `volume.storageClassName` | XR or EnvironmentConfig | - | Storage class |
| `volume.namespace` | XR or EnvironmentConfig | - | Target namespace |
| `volume.imageId` | XR or EnvironmentConfig | - | Harvester image id (PVC annotation `harvesterhci.io/imageId`) |
| `cloudInit.vmName` | XR (required) | - | VM / cloud-init name (Secret is `<vmName>-cloud-init`) |
| `cloudInit.hostname` | XR (required) | - | VM hostname |
| `cloudInit.namespace` | XR or EnvironmentConfig | - | Target namespace |
| `cloudInit.packages` | XR | `[qemu-guest-agent]` | Cloud-init packages. Keep `qemu-guest-agent` if overriding, or `status.share.ip` stays empty. |
| `cloudInit.*` | XR | various | domain, users, runcmd, … (see XRD) |
| `vm.cpu.cores` | XR (required) | - | vCPU cores |
| `vm.resources.memory` / `vm.resources.cpu` | XR (required) | - | Memory / CPU limits |
| `vm.waitForIP` | XR | `true` | Report Ready only once the VM has an IP. `false` for images without the QEMU guest agent, see [When is the VM Ready?](#when-is-the-vm-ready) |
| `vm.networks` | XR | from EnvironmentConfig `networkName` | Multus networks; one `default` interface to `networkName` when omitted |
| `vm.networks[].macAddress` | XR | the VM's current MAC | Fixed MAC, e.g. for a static DHCP lease. Required when the XR takes over an existing VM, see [MAC address](#mac-address) |
| `vm.extraDisks` | XR | - | Existing PVCs as further disks (`[{name, pvcName, bus}]`, bus `scsi`). See [Additional disks](#additional-disks) |
| `backup.enabled` | XR | `true` | Label `stuttgart-things.com/backup` on the VM and its root disk PVC. See [Backup label](#backup-label) |
| `vm.hostDevices` | XR | - | PCI passthrough (`[{name, deviceName}]`), e.g. a GPU. See [PCI passthrough](#pci-passthrough-gpu) |
| `vm.*` | XR | various | os, runStrategy, machineType, … (see XRD) |
| `providerConfigRef` | XR or EnvironmentConfig | - | provider-kubernetes ClusterProviderConfig name |
| `environmentConfig` | XR | `default` | EnvironmentConfig selector label value |
| `ansible.enabled` | XR | `false` | Run base-OS Ansible provisioning after the VM has an IP |
| `ansible.playbooks` | XR | `[sthings.baseos.setup]` | Playbooks to run |
| `ansible.varsInventory` | XR | auto (VM IP) | Inventory; auto-populated with the VM IP when omitted |
| `ansible.varsFile` | XR | - | Ansible vars (`key+-value` form) |
| `ansible.credentialsSecretName` | XR | `ansible-credentials` | Ansible credentials Secret |
| `ansible.pipelineNamespace` | XR | `tekton-ci` | Tekton namespace |
| `ansible.crossplaneProviderConfig` | XR | `in-cluster` | provider-kubernetes config wrapping the PipelineRun |
| `ansible.*` | XR | various | extraCollections, extraRoles, wrapInCrossplane, … (see XRD) |

> Override precedence: **XR spec → EnvironmentConfig → built-in default.**

## Usage

### Minimum

See [`examples/xr-min.yaml`](examples/xr-min.yaml) — only the required fields; all placement and the base image come from the EnvironmentConfig.

### Realistic

See [`examples/xr.yaml`](examples/xr.yaml) — VM sized per spec, infra inherited from the EnvironmentConfig.

### Maximum

See [`examples/xr-max.yaml`](examples/xr-max.yaml) — every field set explicitly, overriding all EnvironmentConfig defaults.

## When is the VM Ready?

| Situation | Ready |
|---|---|
| VM runs, guest agent has not reported an IP yet | `False`, unready resource `<vmName>-vmi` |
| IP is on `status.share.ip` | `True` |
| Ansible enabled, run not started or still running | `False` |
| IP disappears after Ready (guest reboot) | stays `True`; `status.share.ip` is `[]` until the agent reports again |
| VM stopped | `False`; the next start waits for its IP again |

The Composition remembers "was Ready" through the XR's own `Ready` condition,
not through a field of its own. A VM that is Ready when this version is rolled
out therefore stays Ready.

A VM without the QEMU guest agent never reports an IP. Set
`spec.vm.waitForIP: false` for it. It has no effect with `ansible.enabled`: the
run needs the IP for its inventory.

## MAC address

Harvester generates a MAC and writes it into the VM. The Composition reads it
back (VM spec, else the annotation `harvesterhci.io/mac-address`, else the
running VMI) and re-emits it. Without that, provider-kubernetes with
server-side apply removes it: the VM reports `RestartRequired` and gets a new
MAC, and another DHCP address, on its next start.

**Taking over an existing VM** (moved from another management cluster): set
`spec.vm.networks[].macAddress`. Before the first apply nothing is observed, so
the MAC cannot be kept on its own. Set `hostDevices[].name` to the name the VM
carries on Harvester as well.

## Backup label

The VirtualMachine and its root disk PVC carry
`stuttgart-things.com/backup: "true"`, or `"false"` with
`spec.backup.enabled: false`. A Kasten policy selects the VMs by it; without
such a policy the label does nothing. It sits on the VM's metadata, not on
`spec.template`, so it needs no restart on a running VM.

## Additional disks

```yaml
spec:
  vm:
    extraDisks:
      - name: olddata
        pvcName: old-vm-disk   # must exist in the VM's namespace
        bus: scsi              # default
```

The disks come after `rootdisk` and `cloudinitdisk`, and the VM still boots from
`rootdisk`. The PVC is only attached: deleting the XR keeps it, and it does not
get the backup label. It must not be in use by another VM. A disk added to a
running VM appears after its next restart.

Do not attach a disk by hand next to this: `disks` and `volumes` are rendered as
whole lists, and the next reconcile removes what is not in the XR.

## PCI passthrough (GPU)

`spec.vm.hostDevices` lands unchanged in the KubeVirt
`domain.devices.hostDevices`:

```yaml
spec:
  vm:
    hostDevices:
      - name: gpu0
        deviceName: nvidia.com/GB206_GEFORCE_RTX_5060_TI
```

`deviceName` is not something you choose: it is the resource name Harvester's
`pcidevices-controller` advertises once passthrough is enabled for the device
(Harvester UI → Advanced → PCI Devices → Enable Passthrough, which creates a
`PCIDeviceClaim`):

```bash
kubectl get pcidevices -o custom-columns=NAME:.metadata.name,RESOURCE:.status.resourceName,ADDR:.status.address
```

Preconditions on the Harvester side: IOMMU (VT-d / AMD-Vi) on in the host
BIOS, the `pcidevices-controller` add-on enabled, and every function in the
device's IOMMU group claimed (a GPU usually brings its HDMI audio function).
Pass the audio function as a second entry only if the guest needs it.

A VMI with host devices cannot live-migrate; the default
`evictionStrategy: LiveMigrateIfPossible` then falls back to shutting it down
on a drain. One device serves one VM.

## Retrying a failed Ansible run (`ansible.runID`)

The AnsibleRun is sticky. Once it exists it is re-emitted verbatim, so editing
`spec.ansible` does not re-run anything. **Deleting the AnsibleRun does not
either:** the recreated AnsibleRun adopts the completed PipelineRun's Object and
stays `Synced=False` on Tekton's "Once the PipelineRun is complete, no updates
are allowed"
([#554](https://github.com/stuttgart-things/crossplane-configurations/issues/554)).

Bump `ansible.runID` instead, in the order file (GitOps PR):

```yaml
  ansible:
    enabled: true
    runID: "2"   # was unset; next retry "3"
```

A runID that differs from the observed AnsibleRun's rebuilds the AnsibleRun from
the current spec. [ansible-run](../../cicd/ansible-run/) then suffixes the
PipelineRun and the Object with it (`<vm>-ansible` -> `<vm>-ansible-2`). The
rebuild waits until the VMI is `Running` with an IP; until then the old
AnsibleRun stays. This works the same as in [vspherevm](../vspherevm/) and
[proxmoxvm](../proxmoxvm/) (#555).

> **Read the failed run's logs first.** The previous Object is no longer
> composed and is deleted, and with it (through its `Delete` management policy,
> ansible-run #75) the failed PipelineRun and its TaskRun logs. Find the cause,
> then bump.

## Cluster preconditions

### 1. provider-kubernetes + ClusterProviderConfig

```bash
kubectl apply -f examples/provider.yaml
kubectl apply -f examples/cluster-provider-config.yaml
```

Start provider-kubernetes with **`--enable-watches`** (a DeploymentRuntimeConfig `args` entry). The VMI Object is `watch: true`, so the VM's IP reaches `status.share.ip` as soon as the guest agent reports it; without the flag it arrives only on the next `--poll` (default 10 minutes).

The `ClusterProviderConfig` name must match `providerConfigRef` / EnvironmentConfig `providerConfigRef` (default `default`). `InjectedIdentity` assumes Crossplane runs on the same Harvester / KubeVirt cluster the VMs are created on; target a remote cluster by switching to a kubeconfig Secret.

### 2. Dependency Configurations

`harvester-vm` composes `volume-claim`, `cloud-config` and (for Ansible) `ansible-run` — all declared as `dependsOn`, so the package manager pulls them automatically when this Configuration is installed:

```bash
kubectl apply -f ../../k8s/volume-claim/examples/configuration.yaml
kubectl apply -f ../../k8s/cloud-config/examples/configuration.yaml
kubectl apply -f ../../cicd/ansible-run/examples/configuration.yaml   # only when ansible.enabled
```

> Ansible is **opt-in** (`spec.ansible.enabled: false` by default). When you enable it, the `ansible-run` preconditions also apply — the Tekton stack, the credentials Secret (`ansible.credentialsSecretName`), and the provider-kubernetes config named by `ansible.crossplaneProviderConfig`. See the [`ansible-run` README](../../cicd/ansible-run/).

### 3. EnvironmentConfig (shared defaults)

Edit [`examples/environmentconfig.yaml`](examples/environmentconfig.yaml) for your Harvester environment (the shipped values are placeholders), then:

```bash
kubectl apply -f examples/environmentconfig.yaml
```

## Install

```bash
kubectl apply -f examples/functions.yaml
kubectl apply -f examples/configuration.yaml
```

## Development

### Render the Composition

`crossplane render` does not resolve EnvironmentConfigs from a cluster, so pass the example one as an extra resource:

```bash
crossplane render examples/xr.yaml apis/composition.yaml examples/functions.yaml \
  --extra-resources examples/environmentconfig.yaml \
  --include-function-results
```

Or via the repo Taskfile:

```bash
CONFIG=machinery/harvester-vm XR=xr.yaml task render
```

`crossplane render` has no live `VirtualMachineInstance`, so the Observe-only VMI `Object` yields nothing and `status.share.ip` renders `[]` — expected offline.

### Trace resource status

> Needs the Crossplane CLI **v2.3.0 or newer**. Before the beta subcommands were
> promoted this was `crossplane beta trace`; that spelling no longer exists.
> The `sthings.baseos` binaries role ships v2.4.1.

```bash
crossplane resource trace harvestervm.resources.stuttgart-things.com dev9 -n default
```

## Files

- `crossplane.yaml` — package metadata + dependencies
- `apis/definition.yaml` — XRD (`HarvesterVM`, v1alpha1, namespaced)
- `apis/composition.yaml` — Composition pipeline (function-environment-configs + function-patch-and-transform + function-go-templating)
- `examples/xr-min.yaml` — only required fields; everything else from the EnvironmentConfig
- `examples/xr.yaml` — realistic single VM
- `examples/xr-max.yaml` — every spec field exercised
- `examples/environmentconfig.yaml` — shared per-environment defaults (placeholders)
- `examples/functions.yaml` — required Crossplane Functions
- `examples/configuration.yaml` — install manifest (OCI ref)
- `examples/provider.yaml` — provider-kubernetes install
- `examples/cluster-provider-config.yaml` — provider-kubernetes ClusterProviderConfig

## License

Apache-2.0
