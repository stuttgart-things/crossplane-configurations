# github-runner-set

A Crossplane v2 Configuration that deploys one **GitHub Actions runner scale set** (ARC chart `gha-runner-scale-set`) on a target cluster from a namespaced `GithubRunnerSet` XR. The cluster needs the ARC controller first — see [github-arc-controller](../github-arc-controller/), which also explains why these are two Configurations.

## Overview

The Composition (`function-go-templating` + `function-auto-ready`) emits exactly one `helm.m.crossplane.io/v1beta1` `Release`:

| | |
|---|---|
| chart | `oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set` (public, no pull secret) |
| version | `spec.version`, default `0.15.0` — must equal the controller's |
| scale set name | `spec.runnerScaleSetName`, default `ghr-{repository\|organization}-{clusterName}` — also the Helm release name and the **`runs-on:` label** |
| registration URL | `spec.githubConfigUrl`, else `https://github.com/{organization}/{repository}`, else `https://github.com/{organization}` (org-level runners) |
| namespace | `spec.namespace`, default `arc-runners`, created by Helm |
| credential | `spec.githubConfigSecret` — name of an existing Secret, see [Credentials](#credentials) |
| runner image | `ghcr.io/actions/actions-runner:2.338.0` (`spec.runnerImage`) |
| container mode | `kubernetes` with an ephemeral work volume (`spec.containerMode`), job container required |
| job pod template | `spec.containerMode.jobPodTemplate` — ConfigMap handed to the container hook, see [Untrusted code](#untrusted-code) |
| provider config | `ClusterProviderConfig` `spec.helmProviderConfigRef`, default `{clusterName}-helm` |

The XR reports Ready once the Release does and publishes `status.runnerScaleSetName` (shown as `RUNS-ON` by `kubectl get githubrunnersets`) and `status.githubConfigUrl`.

## Credentials

The XR never carries a token. `spec.githubConfigSecret` is the **name** of a Secret that already exists in `spec.namespace` on the target cluster, and the chart receives that name only (`githubConfigSecret: <name>`) — so the credential is in neither the XR, the managed resource, nor the Helm release values Helm stores in its release Secret.

The Secret must carry the keys the ARC listener expects:

| auth | keys |
|---|---|
| PAT | `github_token` |
| GitHub App | `github_app_id`, `github_app_installation_id`, `github_app_private_key` |

Provide it with External Secrets, e.g. from OpenBao/Vault:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: github-arc
  namespace: arc-runners
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: openbao                  # the cluster's store
  target:
    name: github-arc               # = spec.githubConfigSecret
  data:
    - secretKey: github_token
      remoteRef:
        key: cicd/github-arc       # your KV path
        property: token
```

The namespace has to exist before the ExternalSecret can; create it alongside (Helm would create it too, but only once the Release installs).

## Usage

### Minimum — organization-level runners

```yaml
apiVersion: resources.stuttgart-things.com/v1alpha1
kind: GithubRunnerSet
metadata:
  name: stuttgart-things-org
  namespace: crossplane-system
spec:
  clusterName: runner-cluster
  githubConfigSecret: github-arc   # runs-on: ghr-stuttgart-things-runner-cluster
```

### One repository on a dedicated runner cluster

```yaml
apiVersion: resources.stuttgart-things.com/v1alpha1
kind: GithubRunnerSet
metadata:
  name: ansible-in-cluster
  namespace: crossplane-system
spec:
  clusterName: in-cluster          # keeps runs-on: ghr-ansible-in-cluster
  helmProviderConfigRef: in-cluster
  repository: ansible
  githubConfigSecret: github-arc
  containerMode:
    type: kubernetes
    requireJobContainer: true        # default; jobs without `container:` fail
    jobPodTemplate:
      configMapName: arc-job-pod-template   # see "Untrusted code"
    storageClassName: openebs-hostpath
    storage: 50Mi
```

`clusterName: in-cluster` with `helmProviderConfigRef: in-cluster` is the shape for a cluster whose own Crossplane installs the runners; the ConfigMap `arc-job-pod-template` must exist in `arc-runners` (example under [Untrusted code](#untrusted-code)).

Every field: [`examples/xr-max.yaml`](examples/xr-max.yaml). `spec.values` is merged last; maps merge, **lists are replaced** — setting `values.template` replaces the runner container the composition builds.

### Container modes

| `containerMode.type` | what the chart does |
|---|---|
| `kubernetes` (default) | job containers run as separate pods via the container hooks, on an ephemeral work PVC (`storageClassName`, `storage`). `requireJobContainer: true` (default) fails jobs without `container:`; `false` lets them run in the runner pod itself — see [Untrusted code](#untrusted-code) before you set it. |
| `kubernetes-novolume` | as above, without the work PVC. |
| `dind` | Docker-in-Docker sidecar — privileged. |
| `none` | no container mode; the runner pod is just the composed template (plus `values`). |

## Untrusted code

Treat every runner set that serves a public repository as running hostile code: a pull request can change the workflow it runs. In the kubernetes modes three facts meet in `spec.namespace`:

- ARC reads `githubConfigSecret` from the scale set's own namespace — the runner pods' namespace. The controller resolves it there; there is no field for a Secret in another namespace (the only alternative ARC offers is an Azure Key Vault).
- The chart gives the runner pod a ServiceAccount whose Role allows `get`/`list`/`create`/`delete` on **all** Secrets in that namespace. The container hook checks for exactly these verbs (namespace-wide, `SelfSubjectAccessReview`) before every job, so a narrower Role, or one limited by `resourceNames`, makes every job fail.
- Its token is mounted into the runner pod.

So the credential is only safe while job code never runs in the runner pod and job pods carry no token that could read it:

| control | how |
|---|---|
| no job code in the runner pod | `containerMode.requireJobContainer: true` (default since v0.2.0): a job without `container:` fails instead of running next to the token. |
| no token in job pods | `containerMode.jobPodTemplate` with `automountServiceAccountToken: false` (example below). Without a template, job pods run as the namespace's `default` ServiceAccount, which holds no Role but still gets a token mounted. |
| no API access from job pods | a NetworkPolicy on the job pods (outside this package — they carry the hook's label `runner-pod`, container-step pods the Job's `batch.kubernetes.io/job-name`). |
| no privileged job pods | Pod Security Admission `baseline` on `spec.namespace` (outside this package). The runner pod and plain job pods pass it; a job publishing `ports: ["8080:80"]` asks for a hostPort and is refused. |

`jobPodTemplate` names a ConfigMap that must already exist in `spec.namespace`; the composition mounts it read-only into the runner container and sets `ACTIONS_RUNNER_CONTAINER_HOOK_TEMPLATE`. The hook merges the template into every job pod **and** every container-step Job it creates (`metadata.labels`/`annotations`, pod `spec` keys; a container named `$job` extends the job container):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: arc-job-pod-template
  namespace: arc-runners
data:
  template.yaml: |
    metadata:
      labels:
        app.kubernetes.io/component: workflow-job
    spec:
      automountServiceAccountToken: false
      enableServiceLinks: false
      securityContext:
        seccompProfile:
          type: RuntimeDefault
```

This narrows the exposure to the runner pod itself (the runner binary and the container hook, both from the runner image). A credential that is worth less when it leaks is the other half: prefer a GitHub App (short-lived installation tokens, scoped to the repositories) over a PAT.

## Upgrading

Bump `spec.version` on every `GithubRunnerSet` together with the controller (see [github-arc-controller → Upgrading](../github-arc-controller/README.md#upgrading), including the manual CRD step). Keep `runnerImage.tag` current: GitHub deprecates runner versions server-side, and a deprecated runner exits with code 7 on every start, which ARC reports as phase `Outdated` and retries forever. Latest: https://github.com/actions/runner/releases/latest

**v0.1.0 → v0.2.0:** the default of `containerMode.requireJobContainer` flips from `false` to `true`. An XR that does not set the field now fails jobs without `container:`; set `false` explicitly only for repositories that never run untrusted code. Install the v0.2.0 package before applying XRs that use `containerMode.jobPodTemplate` — the v0.1.0 XRD prunes the unknown field without an error.

## Migrating from `stuttgart-things/crossplane` `github-runner`

The old package's `GithubRunner` claims map 1:1:

| old (`resources.stuttgart-things.com/v1alpha1` `GithubRunner`) | new (`GithubRunnerSet`) |
|---|---|
| `clusterConfig: in-cluster` | `clusterName: in-cluster` + `helmProviderConfigRef: in-cluster` (keeps the `ghr-<repo>-in-cluster` name) |
| `group` | `organization` |
| `repository` | `repository` |
| `version` | `version` |
| `runnerImageTag` | `runnerImage.tag` |
| `githubTokenSecret{name,namespace,key}` (token copied into the release values) | `githubConfigSecret` (Secret name in the runner namespace, key `github_token`) |
| `deploymentNamespace` (default `arc-systems`) | `namespace` (default `arc-runners`; set `arc-systems` to stay put) |
| hard-coded kubernetes mode, `openebs-hostpath`, 50Mi | `containerMode` |

The Helm release name stays `ghr-<repo>-<clusterName>`, so with `namespace: arc-systems` provider-helm should pick up the existing release (not yet exercised on a live cluster). As for the controller: set `deletionPolicy: Orphan` on the old Release object before deleting the old claim, so the two MRs never manage the same release. Moving to `arc-runners` instead is a reinstall (new release in the new namespace, the old one uninstalled with its claim) — runners re-register under the same name.

## Cluster preconditions

- The ARC controller on the target cluster, same chart version ([github-arc-controller](../github-arc-controller/)). The chart discovers its ServiceAccount by label at install time; set `spec.controllerServiceAccount` when there is more than one controller.
- The credential Secret in `spec.namespace` (External Secrets, see above).
- With `containerMode.jobPodTemplate`: its ConfigMap in `spec.namespace`.
- `provider-helm` with a `ClusterProviderConfig` named `{clusterName}-helm` or `spec.helmProviderConfigRef`.

## Development

```bash
crossplane render examples/xr.yaml apis/composition.yaml examples/functions.yaml --include-function-results
task render                      # repo-wide picker
CONFIG=cicd/github-runner-set task render-golden
```

```bash
kubectl get githubrunnersets -A          # RUNS-ON column = the label for workflows
crossplane resource trace githubrunnerset.resources.stuttgart-things.com ansible-in-cluster -n crossplane-system
```

## Files

- `crossplane.yaml` — package metadata + dependencies
- `apis/definition.yaml` — XRD (`GithubRunnerSet`, v1alpha1, namespaced)
- `apis/composition.yaml` — Composition pipeline (go-templating + auto-ready)
- `examples/xr-min.yaml` — only XRD-required fields (org-level runners)
- `examples/xr.yaml` — one repository on a dedicated runner cluster, job pod template set
- `examples/xr-max.yaml` — every spec field exercised (GitHub App secret, explicit name, job pod template key, values)
- `examples/functions.yaml` — required Crossplane Functions
- `examples/configuration.yaml` — install manifest (OCI ref)
