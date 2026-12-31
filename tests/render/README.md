# Golden render snapshots

Output-assertion tests for the Configuration packages. They complement `verify`
(render + kubeconform + xpkg build): `verify` proves a Composition renders
**without erroring**; the goldens prove it renders the **same output** as a
committed snapshot. This is the layer that catches the silent-wrong-output bugs
the root `CLAUDE.md` records — an `nindent` column off by 12, a Secret encoded as
`\n` instead of a block scalar — which all render successfully and pass `verify`.

## Layout

For each Configuration, every example XR (`examples/xr*.yaml`) is rendered to a
snapshot mirroring its path under `tests/render/golden/`:

```
k8s/namespace/examples/xr.yaml         →  tests/render/golden/k8s/namespace/xr.yaml
k8s/namespace/examples/xr-min.yaml     →  tests/render/golden/k8s/namespace/xr-min.yaml
k8s/namespace/examples/xr-max.yaml     →  tests/render/golden/k8s/namespace/xr-max.yaml
```

**Not** next to the source XR, which is where they lived first. The crossplane
dagger module's verify harness loops over `examples/xr*.yaml`, and
`examples/xr-max.rendered.yaml` matched that glob: verify then validated rendered
OUTPUT as an input XR and failed every Configuration on `additionalProperties
'conditions' not allowed` (rendered XRs carry a status, input XRs never do).
Snapshots are test fixtures, so they live under `tests/`, out of reach of any
`examples/` glob. It also keeps them out of `verify.yaml`, which already carries
`paths-ignore: tests/**` — re-seeding no longer fans out a verify job per
Configuration.

Override the root with `GOLDEN_ROOT=<path>`; both scripts honour it.

## Scripts

| Script | What it does |
|---|---|
| `render-golden.sh` | (Re)generate the snapshots under `tests/render/golden/`. |
| `check-golden.sh`  | Regenerate, then fail if a committed snapshot drifted. |

Both honour `CONFIG=<path>` (e.g. `CONFIG=k8s/namespace`) to scope to one
Configuration; with no `CONFIG` they cover every Configuration in the repo. Both
require the `crossplane` CLI on `PATH` and a container runtime for the render
Functions — the same prerequisites as `task render`.

Via the task runner:

```bash
task render-golden                 # regenerate all snapshots
CONFIG=k8s/namespace task render-golden
```

## Seeding the snapshots (one-time)

The snapshots are generated, not hand-written, so they are seeded once on a
machine (or CI runner) that has `crossplane` + a container runtime:

```bash
task render-golden
git add tests/render/golden
git commit -m "test: seed golden render snapshots"
```

The `render-golden` CI workflow (`.github/workflows/render-golden.yaml`) also
uploads freshly rendered snapshots as the `golden-render-snapshots` artifact on
every run, so you can trigger it via **workflow_dispatch**, download the artifact,
and commit that as the seed instead of rendering locally.

Two things to expect the first time:

- **`git diff --exit-code` ignores untracked files.** Before seeding, nothing is
  tracked, so `check-golden.sh` passes and just lists the new snapshots. Drift is
  only enforced once the snapshots are committed.
- **Rendered Secrets carry high-entropy data.** Compositions that emit a `Secret`
  (e.g. `k8s/cloud-config`, the `vault-*` packages) produce snapshots that
  `detect-secrets` flags — 71 hits across the seeded set, all of them the literal
  `password:` / `token:` KEYS the templates emit, none a credential. Rather than
  baseline them, `.pre-commit-config.yaml` excludes `^tests/render/golden/`
  outright: generated files would have to be re-baselined on every regeneration,
  and a permanently churning allowlist is how a baseline stops catching real
  hits. Nothing is lost — rendering only transforms inputs the hooks already
  scan.

## CI

`render-golden.yaml` runs nightly and on demand: it installs the pinned
`crossplane` CLI (`CROSSPLANE_VERSION`, kept in step with the crossplane dagger
module the rest of CI uses), regenerates every snapshot, and fails on drift in a
committed golden.

It deliberately does **not** gate PRs yet — pre-seed that would be noise. Once the
snapshots are committed, add a `pull_request` trigger to catch drift at review
time; ideally scope it to the changed Configurations (reuse verify.yaml's
`discover` diff logic) so a PR only re-renders what it touched instead of the
whole set.

## Determinism

`crossplane render` is deterministic for a given (XR, Composition, Functions,
EnvironmentConfigs, CLI version) tuple, which is why the CLI version is pinned.
If a snapshot ever diffs only in field ordering or a generated suffix, normalise
it in `render-golden.sh` (e.g. pipe through `yq -P`) rather than accepting the
churn.

## Observed state: `tests/render/extra-resources/`

Large parts of a Composition can hang off resources that only exist once a
provider has **observed** the target cluster. `machinery/rancher-cluster` is the
extreme case: its Argo CD registration sits behind

```gotemplate
{{- if and $saData (hasKey $saData "token") (hasKey $saData "ca") }}
```

`crossplane render` observes nothing, so those branches used to render to
nothing and no snapshot covered them. The rancher-cluster goldens stopped at the
Observe-only extraction Object and never contained the kubeconfig, the
`ClusterbookCluster`, or the entire vault-pki block. That is how
`releaseOnDelete: false` (#388) shipped unnoticed, and it is the gap
[#392](https://github.com/stuttgart-things/crossplane-configurations/issues/392)
asks to close before anything else is added to that region.

Fixtures fill it. `tests/render/extra-resources/<config>/*.yaml` is copied into
the same scratch directory as the EnvironmentConfig examples and handed to
`crossplane render --extra-resources`, so a Composition's `ExtraResources`
requirements resolve exactly as they would against a live cluster.

A fixture must match the requirement the template asks for — same
apiVersion/kind, same `matchName`, same namespace — and carry the keys the
template reads. For a connection Secret written by an Observe-only Object, that
means the `toConnectionSecretKey` names, not the source field paths. One file
may hold one Secret per example XR; the render only picks up the one whose name
its requirement matches.

Keep fixture values obviously fake and **low entropy**. They end up in committed
goldens, and a test fixture is not the place to demonstrate that a real token can
live in git.

Coverage this bought for `machinery/rancher-cluster`:

| example | composed resources before | after |
|---|---|---|
| `xr-max` | 7 | 16 |
| `xr-harvester` | 9 | 11 |

`node-command.yaml` extends the same trick to the node-registration block
(`spec.nodeRegistration.publish`, #422). Its gates are observed in three hops — the
management cluster ID, the raw command, and on Rancher 2.15+ the registration token
— so the fixture carries `<name>-rancher-id` and `<name>-node-command-raw` for both
examples, plus `rke2-prod-registration-token`. The two examples deliberately cover
the two Rancher generations: `xr.yaml` has a raw command with the token embedded
(2.14), `xr-max.yaml` one with a literal `{token}` (2.15+), which is what makes the
token Object and the substitution show up in a golden at all.

### Observed COMPOSED resources: `tests/render/observed-resources/`

`tests/render/observed-resources/<config>/<xr>--<scenario>.yaml` renders
`examples/<xr>.yaml` once more with that file passed as
`crossplane render --observed-resources`, into the golden
`<config>/<xr>--<scenario>.yaml`. This is what feeds `ocds`. First users
(#527): `cicd/packer-build` with a failed and a succeeded PipelineRun Object,
`cicd/packer-release` with a failed nested PackerBuild. A fixture must carry the
`crossplane.io/composition-resource-name` annotation of the composed resource it
stands in for. The `machinery/proxmoxvm` / `vspherevm` gap below can be closed
the same way.

### Variants of the XR itself: `tests/render/xr-overlays/`

`tests/render/xr-overlays/<config>/<xr>--<scenario>.yaml` is deep-merged onto
`examples/<xr>.yaml` before rendering (maps merge, lists are replaced). It
combines with an observed-resources file of the same name, or stands alone.

Use it for the XR's own observed status: `machinery/harvester-vm` reads its
`Ready` condition from the last reconcile (#614). Such an XR cannot be an
example, because `verify` rejects a `status.conditions` in an input XR. It also
fits a small spec variant that needs no example of its own.

### What extra-resources fixtures cannot reach: observed COMPOSED resources

`--extra-resources` answers a Composition's `ExtraResources` requirements, which
are looked up on the control-plane API server. It does **not** supply `ocds` —
the observed *composed* resources a Composition sees for its own children.

`machinery/proxmoxvm` and `machinery/vspherevm` gate their `AnsibleRun` on
exactly that: the composed VM being Ready with an IP, read out of `ocds`. Under
`crossplane render` `ocds` is empty, the gate never opens, and **no golden
contains an `AnsibleRun` for either Configuration** — confirmed by
`grep -rl 'kind: AnsibleRun' tests/render/golden/`, which lists only `cicd/*`.
So everything inside that branch, `extraEnvSecretName` (#422) included, is
invisible to these snapshots no matter what an example XR sets. A fixture cannot
close this one; only feeding observed composed state to the renderer could.

Until then the branch is verified by running the Composition's inline KCL
directly against a synthetic `ocds` — a Ready VM with an IP — and reading the
emitted `AnsibleRun`. Not a committed test, and worth turning into one.

## `crossplane render` does not apply XRD defaults

Worth its own heading, because it is silent and it cost an afternoon.

`xr-max.yaml` was the only example that omitted `spec.environmentConfig`. The
XRD defaults it to `"default"`, so on a cluster the API server fills it in and
everything works. `crossplane render` has no API server and no defaulting
admission, so the field stayed **empty**, the `load-environment` selector
(`fromFieldPathPolicy: Optional`) dropped its matchLabel, and `$env` came out
empty. Every value sourced from the EnvironmentConfig fell back to its in-template
default, and the whole vault-pki block — gated on an env key with no default —
vanished from the snapshot without a word.

So the "every field set" example was quietly rendering the *no-environment* path.

**Whether that bites depends on the selector mode**, which is why it stayed
hidden. Measured across the repo:

| `load-environment` mode | field absent under render |
|---|---|
| `Single` (the default, no `mode:` key) | selector matches nothing, `$env` is **empty**, no error |
| `Multiple` | tolerated, the EnvironmentConfig is still merged, output identical |

`machinery/rancher-cluster` is `Single`, which is why 7 of its 16 composed
resources were missing. `cicd/scheduled-run` is `Multiple`, and setting the
field there changes nothing at all.

Note the comment in `cicd/scheduled-run/apis/composition.yaml` reasons that
"the XRD defaults spec.environmentConfig to `default` so the field is always
set". True on a cluster. Not true under `crossplane render`.

The rule that follows: **an example XR must set every field it relies on, even
one the XRD defaults.** A default that only the API server applies is not
exercised by a golden, and under `Single` a block gated on it disappears rather
than failing. Seven further examples were fixed for this — none of them changed
a golden today, because their Compositions are `Multiple` or their env values
coincide with the in-template fallbacks. They are latent: the trap springs the
moment any of those Compositions grows a branch gated on an env key, which is
exactly what #392 does to `rancher-cluster`.

If you want the defaulting path covered as well, that is what `xr-min.yaml` is
for — it just has to be read as "renders without an environment", not as
"renders the way the cluster would".

## The CLI version is a guard, not a convention

The CLI version being part of that tuple is enforced, because getting it wrong
is silent. A CLI older than v2.3.0 does not fail — it renders XRs **without**
`spec.crossplane.resourceRefs`, so one `task render-golden` on a stale
workstation rewrites the whole corpus:

```
106 files changed, 341 insertions(+), 2513 deletions(-)
```

Every removal is the same boilerplate block, which is exactly what a reviewer
skims past. It reads like a tidy-up. It is data loss (#393).

So both scripts source `crossplane-version.sh` and refuse below the floor:

```
render-golden: crossplane v2.1.3 is older than the required v2.3.0
       CI pins v2.5.1 (crossplane-versions.env).
       Regenerating with this CLI drops spec.crossplane.resourceRefs
       from every snapshot. Refusing.
```

`check-golden.sh` runs the same guard **before** it renders. A check on an old
CLI would otherwise report drift that is not there, against goldens that are
fine — and the obvious next move is to "fix" them by regenerating with the very
CLI that caused it.

On the happy path each run now names the tool that produced the output:

```
render-golden: crossplane v2.5.1 (CI pins v2.5.1, floor v2.3.0)
render-golden: core image xpkg.crossplane.io/crossplane/crossplane:v2.5.0
```

### One source for the numbers

The floor, the CI pin and the core image live in **`crossplane-versions.env`**
at the repo root — sourced by the scripts, by `render-golden.yaml` (into
`$GITHUB_ENV`) and by the `render` task. They used to be spread over four
places, and a floor that can drift from the version CI installs checks nothing.

Bumping the CLI is therefore one file, plus the golden regeneration the bump
implies. `CROSSPLANE_SKIP_VERSION_CHECK=1` disables the guard if you genuinely
need to render with something else; expect the diff to say so.
