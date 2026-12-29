# CLAUDE.md — `harvester-vm` Configuration

Context for working on this Crossplane Configuration. Repo-wide conventions
(Crossplane v2, registries, function-name rules, `task` workflows) live in the
**root `CLAUDE.md`** — read that too. This file focuses on `harvester-vm`.

## What it does
Turns a namespaced `HarvesterVM` XR (group `resources.stuttgart-things.com`,
`v1alpha1`) into a Harvester / KubeVirt `VirtualMachine`. Unlike the
OpenTofu-backed `proxmox-vm` / `vsphere-vm`, this Configuration is **composed**:
it creates a `VolumeClaim` and a `CloudInit` composite (from this repo's
`volume-claim` and `cloud-config` Configurations) and then a KubeVirt
`VirtualMachine` via provider-kubernetes.

## Composition pipeline (`apis/composition.yaml`)
1. **`load-environment`** (`function-environment-configs`) — selects an
   `EnvironmentConfig` by the **config-scoped** label
   `harvester-vm.resources.stuttgart-things.com/environment` (value from
   `spec.environmentConfig`, `fromFieldPathPolicy: Optional`) and loads its
   `data` into the pipeline environment. The label key is intentionally
   namespaced to this Configuration — a generic shared key collides across
   Configurations and `function-environment-configs` requires exactly one
   Selector match (`expected exactly one required resource, got 2`).
2. **`create-volume-claim`** (`function-patch-and-transform`) — renders a
   `VolumeClaim` composite (root disk PVC). The `imageId` becomes the PVC
   annotation `harvesterhci.io/imageId`.
3. **`create-cloud-init`** (`function-patch-and-transform`) — renders a
   `CloudInit` composite; `cloud-config` writes a Secret named
   `<vmName>-cloud-init`, which step 4's VM mounts as the cloudinit disk.
4. **`create-vm`** (`function-go-templating`) — renders the KubeVirt
   `VirtualMachine` as a `kubernetes.m.crossplane.io/v1alpha1` `Object`
   (`managementPolicies: ['*']`, ClusterProviderConfig). The same step also
   emits an **Observe-only** `Object` (`managementPolicies: ['Observe']`) on the
   resulting `VirtualMachineInstance` (resource name `<vmName>-vmi`, same
   name/namespace as the VM) and reads its agent-reported IP back onto
   `status.share.ip` (+ VMI `phase` → `status.vm.ready`).

5. **Optional Ansible (same `create-vm` step)** — when `spec.ansible.enabled`
   is true (default false) AND the VMI `phase == Running` with a resolved IP,
   the step also emits an `AnsibleRun` (`<vmName>-ansible-run`, from the
   `ansible-run` Configuration) whose `ansibleVarsInventory` auto-populates with
   the VM IP (`all+["<ip>"]`). `status.ansibleReady` reads the AnsibleRun's
   `status.succeeded == "True"` back from observed; it is `true` outright when
   Ansible is disabled. The gate (Running + IP) means the AnsibleRun never
   appears in offline `crossplane render` — same as vm-provision's tofu path.
6. **`automatically-detect-ready-composed-resources`** (`function-auto-ready`,
   added v0.1.3) — without it the directly-composed VM/VMI Objects are never
   marked ready and the XR (and any XR composing it) reports Unready forever
   even with the VM Running. Pairs with the VM Object's
   `readiness.policy: DeriveFromObject` (so its Object-level Ready tracks the
   KubeVirt VM, not the stuck `SuccessfulCreate` heuristic). Both are required.

### Usage deletion-ordering safeguard (v0.1.4, fixed in v0.1.10)
The `create-vm` step also emits two namespaced `protection.crossplane.io/v1beta1`
`Usage` resources: `of: VolumeClaim` (boot disk) and `of: CloudInit` (cloud-init
Secret), each `by:` the VM `Object`. This blocks deleting the disk/secret out
from under a running VM; teardown removes the VM first. `replayDeletion: true`
lets the protected resource's own delete proceed once the Usage is gone; the
`gotemplating.fn.crossplane.io/ready: "True"` annotation keeps the Usages from
gating XR readiness. `Usage` is core Crossplane (no `dependsOn` entry needed).

**`by` MUST be a `resourceRef`, never a `resourceSelector` — a selector wedges
teardown permanently.** v0.1.4–v0.1.9 selected the VM Object by its
`app.kubernetes.io/component: virtualmachine` label, because the Object had no
`metadata.name` and therefore a generated `<xr>-<hash>` name. That is
unrecoverable: Crossplane's Usage reconciler calls `ResolveSelectors` at the
**top** of every reconcile, *before* the `WasDeleted` branch, and a selector
matching zero resources is a hard error
(`internal/controller/protection/usage/selector.go`: `if len(l.Items) == 0 {
return errors.Errorf(errFmtResourcesNotFound, …) }`) — so the reconcile returns
before `RemoveFinalizer`. Resolution is skipped only once
`spec.by.resourceRef.name` has been persisted. Teardown is precisely when the VM
Object disappears, so a Usage that had not yet persisted its resolved ref is
stranded forever, and the admission webhook then blocks the `VolumeClaim` /
`CloudInit` for good. Observed symptom: **the VM is gone on Harvester, the
KubeVirt Objects finalized cleanly, and the XR never finishes deleting.**

v0.1.10 gives the VM Object an explicit `metadata.name: <xr-name>-vm` (XR names
are unique per namespace; `vmName` is not) and both Usages a
`by.resourceRef.name` pointing at it — matching the cluster-proven `flux-init`
pattern (#166/#185). A `resourceRef` that no longer resolves just returns
NotFound and the Usage proceeds.

**Rollout note.** The rename is *not* destructive for running VMs:
`composition_functions.go:552-559` keeps the observed name for an existing
composed resource and overrides whatever the template set, so existing Objects
keep their generated names. The cost is that their Usages then point at a name
that does not exist — the ordering guarantee is silently lost for those VMs (no
wedge; the Usage just deletes immediately). Only VMs created on v0.1.10+ get the
guarantee back. To recover it on an existing VM, recreate it.

**Unwedging a stuck v0.1.4–v0.1.9 teardown** (note the group — `kubectl get
usages.apiextensions.crossplane.io` is the deprecated one and reports "No
resources found"):

```bash
kubectl -n <ns> get usages.protection.crossplane.io
kubectl -n <ns> get usage <name> -o jsonpath='{.spec.by}'   # resourceRef set?
# point it at any Object that still exists; the normal delete path (incl.
# replayDeletion of the VolumeClaim/CloudInit) then runs to completion:
kubectl -n <ns> patch usage <name> --type=merge \
  -p '{"spec":{"by":{"resourceRef":{"name":"<an-existing-object>"}}}}'
```

NOTE: all of this protects intra-composition deletion ordering — it does **not**
protect against deleting the whole `harvester-vm` package/XRD (that cascade is
avoided by NOT explicitly installing harvester-vm alongside virtual-machine's
`dependsOn`; see virtual-machine's CLAUDE.md).

## Backup label and extra disks (v0.2.3, #615)
- `stuttgart-things.com/backup` goes on the VM's `metadata.labels` and, through
  `VolumeClaim.spec.labels`, on the root PVC. **Never on `spec.template`**: that
  latches `RestartRequired` on every running VM. The PVC label sits in the P&T
  base, so the `spec.volume.labels` patch needs `toFieldPath: MergeObjects`.
- `vm.extraDisks` references existing PVCs and composes nothing for them, so
  deleting the XR cannot delete the data.

## VM IP surfacing (`status.share.ip`)
The IP lives on the **VMI**, not the VM, at `status.interfaces[].ipAddress`,
and is only populated by the **in-guest QEMU guest agent**. So:
- `cloudInit.packages` defaults to `[qemu-guest-agent]` in the XRD. Overriding
  the list without the agent ⇒ no IP on a bridge/Multus network.
- The IP is read from the observed VMI `Object`'s
  `status.atProvider.manifest.status.interfaces[0].ipAddress` via Sprig `dig`
  (nil-safe). It stays `[]` on the first reconcile, offline `render`, and until
  the guest boots + the agent reports — by design, no template error.
- The VMI Object carries **`watch: true`** (v0.1.13, harvester#345). The first
  snapshot is taken before the agent reports; without a watch,
  provider-kubernetes re-reads it only on `--poll` (default 10m), so the IP
  showed up ~10 min after Ready. The field needs provider-kubernetes started
  with `--enable-watches` (DeploymentRuntimeConfig); without it, it is ignored
  and the poll applies as before.
- **Ready waits for the IP** (v0.2.2, #614). While it is missing, `create-vm`
  marks the VMI Object `gotemplating.fn.crossplane.io/ready: "False"`, and
  function-auto-ready leaves an explicit value alone. LATCH: it only holds back
  an XR whose observed `Ready` condition is not already True, because a guest
  reboot drops the IP while the VM keeps running. Do not store the latch in
  `status`: the condition is released on a stop and covers XRs that existed
  before the upgrade. With Ansible, a run that is not composed yet holds Ready
  back regardless of the latch. Opt-out: `spec.vm.waitForIP: false`.
- `status.share.ip` deliberately mirrors the OpenTofu leaves' convention so a
  `HarvesterVM` can later feed the shared `vm-provision` / Ansible layer.

## Override semantics (the important bit)
Same pattern as `proxmox-vm`: each env-sourced field has **two** patches in
order — `FromEnvironmentFieldPath <key>` (Optional) sets the env default, then
`FromCompositeFieldPath spec.<...>` (Optional) overrides it **only when the XR
sets the field**. Precedence: **XR spec → EnvironmentConfig → built-in default**.

For this to work the XRD must **not** default the env-sourced fields
(`providerConfigRef`, `volume.storageClassName`, `volume.namespace`,
`volume.imageId`, `cloudInit.namespace`) — an XRD default would make the field
always present, so the Optional XR patch would always fire and the
EnvironmentConfig value would never win. Only purely per-VM fields
(`volume.storage/accessModes/volumeMode`, the `cloudInit.*` booleans/domain,
`vm.*`) carry XRD defaults.

The go-templating VM step reads the environment from
`index .context "apiextensions.crossplane.io/environment"` (guarded with
`| default dict`) and applies the same precedence inline via Sprig
`default` chains (e.g. `$xr.spec.cloudInit.namespace | default $env.namespace
| default "vms"`). The `imageId` annotation merge relies on patch order:
the passthrough `spec.volume.annotations` map is set first, then the
`spec.annotations[harvesterhci.io/imageId]` key is merged in.

## EnvironmentConfig data keys
`providerConfigRef, storageClassName, namespace, networkName, imageId`.
See `examples/environmentconfig.yaml` (values are PLACEHOLDERS — there is no
live Harvester environment baked in yet; replace before cluster use).

## Composes other Configurations
`dependsOn` includes `volume-claim` (>=v0.1.0) and `cloud-config` (>=v0.5.4)
from this repo. The Composition references their XR kinds `VolumeClaim` and
`CloudInit` directly. If their XRD spec field names change, the
patch-and-transform steps here must change with them — in particular the
`cloud-config` Secret name convention `<vmName>-cloud-init`, which the VM
step hardcodes as the cloudinit disk `secretRef`.

## Local render
`crossplane render` does NOT resolve EnvironmentConfigs from a cluster — pass
the example via `--extra-resources`, or the env-sourced fields come out empty:
```bash
crossplane render examples/xr.yaml apis/composition.yaml examples/functions.yaml \
  --extra-resources examples/environmentconfig.yaml --include-function-results
# or: CONFIG=machinery/harvester-vm XR=xr.yaml task render
```
Note `render` does not apply XRD defaults either, so fields like
`volume.storage` only appear when set explicitly on the XR.
