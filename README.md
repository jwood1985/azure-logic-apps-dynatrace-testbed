# Dynatrace OneAgent — Azure Logic Apps Test Bed

Automates instrumenting Azure **Logic App Standard** resources with Dynatrace,
end to end: **discover → instrument → drive load → verify in Dynatrace**. Built
and validated live against real Logic Apps.

The **Windows site-extension lane is fully working** (4 apps instrumented, agent
reporting, tags + request telemetry confirmed in Dynatrace). The repo also
documents the **Linux lane** findings (OpenTelemetry is the right method; managed
Linux Logic App Standard is not a stable host — use Hybrid/Kubernetes).

---

## Quick Start

```bash
# 0. Prereqs: az CLI (logged in), python3, curl, a Dynatrace tenant + PaaS token.
cd azure-logic-apps

# 1. Configure Dynatrace credentials (git-ignored).
cp config.env.example config.env
#   edit config.env:  DT_TENANT=<env-id>   DT_API_TOKEN=<dt0c01... PaaS token>
source config.env

# 2. (optional) Provision throwaway Windows Logic App Standard targets.
./provision_testbed.sh                 # creates N apps on a WS1 plan + storage

# 3. Discover eligible targets (filters optional; see "Scoping filters" below).
./discover.sh                          # -> out/targets.json (Windows/Standard gating)
APP_NAME_FILTER='prod-*' RG_FILTER=my-rg ./discover.sh   # scoped discovery

# 4. Preview, then instrument. State persists; re-running resumes (skips succeeded).
./instrument.sh --all --dry-run        # mutates nothing
./instrument.sh --all                  # set DT_* settings -> ARM site-extension -> restart -> verify
#   or one app:
./instrument.sh --name <app> --rg <rg>
#   redo / retry:
./instrument.sh --all --force          # re-instrument even if already succeeded
./instrument.sh --all --retry-failed   # only re-attempt previously failed targets
./instrument.sh --all --parallel 4     # instrument 4 apps concurrently

# 4b. SUBSCRIPTION-WIDE: discover + instrument everything in one subscription,
#     no discover.sh step, no manifest, no --rg needed.
./instrument.sh --subscription-wide --subscription <sub-id>
./instrument.sh --subscription-wide --subscription <sub-id> --parallel 4
RG_FILTER=rg1,rg2 ./instrument.sh --subscription-wide --subscription <sub-id>

# 5. Deploy a sample workflow + drive load, then confirm in Dynatrace.
./drive_load.sh <app>                  # real workflow runs (or worker root load)
./verify.sh --all                      # ARM state + live Kudu /dynatrace/api/status
./dt_query.sh 'fetch dt.entity.process_group_instance
  | filter matchesValue(tags,"[Environment]LogicAppTestbed") | fields entity.name, tags'
```

Eligibility (enforced by `discover.sh`): `kind` contains `workflowapp` **and**
`reserved == false` (Windows). Site extensions are Windows/Kudu-only; Linux and
Consumption Logic Apps are correctly skipped.

---

## Scripts

| Script | Purpose |
|---|---|
| `provision_testbed.sh` | Create N disposable Windows Logic App Standard targets (WS1 plan + storage) |
| `discover.sh` | Resource-Graph sweep → `out/targets.json` with eligibility flag; honors scoping filters |
| `instrument.sh` | Per app: DT_* app settings → ARM `siteextensions` deploy → restart → verify. `--all` / `--name` / `--dry-run` / `--drive-load` / `--force` / `--retry-failed`. **Stateful + resumable** |
| `verify.sh` | Dual-signal check: ARM `provisioningState` + Kudu `/dynatrace/api/status` + `DT_TENANT` |
| `drive_load.sh` | Drive load via the workflow HTTP-trigger callback, or worker root |
| `dttags_canary.sh` | Safely test a `DT_TAGS` value on one app with health monitoring + auto-rollback |
| `dt_query.sh` | Run DQL against Dynatrace Grail (`query:execute`) using the platform token |
| `fine_probe.sh` | Characterize an app's restart health signature at 2s resolution |
| `templates/dynatrace-oneagent-siteextension.json` | The ARM template (installs the `Dynatrace` site extension) |

---

## Configuration

`config.env` (copy from `config.env.example`, **git-ignored**):

| Var | Meaning |
|---|---|
| `DT_TENANT` | Dynatrace environment ID (e.g. `abc12345`) |
| `DT_API_TOKEN` | PaaS token (`dt0c01…`) with **InstallerDownload** scope |
| `DT_SSL_MODE` | OneAgent SSL mode (`default`) |
| `DT_MONITORED_CLR` | `dotNetFramework` / `dotNetCore` / `both` |
| `AZ_SUBSCRIPTION` | Scope discovery to one subscription (optional) |

`dt_query.sh` reads a Dynatrace **platform token** (`dt0s16…`) from a local
`creds.json` (also git-ignored). Never commit tokens.

---

## Logic Apps flavors & instrumentation method

| Flavor | OS | Method |
|---|---|---|
| **Standard** (`Microsoft.Web/sites`, `workflowapp`) | **Windows** | **OneAgent site extension** ← this test bed |
| Standard | Linux | **OpenTelemetry** via `host.json` (no site extension; LD_PRELOAD causes request timeouts) |
| Standard / Hybrid | Linux container (Container Apps / Arc K8s) | OneAgent via **Dynatrace Operator / CNFS** |
| **Consumption** (`Microsoft.Logic/workflows`) | n/a | No in-process agent — platform logs/metrics only (ANDS) |

---

## Findings (validated live)

- **`DT_TAGS` does not kill the app.** Any app-setting change forces a restart;
  the transient `503`/cold-start window is what reads as "killed" but
  self-recovers. `azure.*` tag nomenclature is fine (e.g.
  `DT_TAGS=azure.logicapp_name=ABC`) — a plain restart with *no* tag change shows
  the same `503` signature. Avoid spaces in the value (az `--settings` would
  split them) and special chars (newline/`&`/quote can corrupt the settings blob).
- **Windows lane works end to end:** 4 apps instrumented (OneAgent 1.349.x),
  live CPU + request counts + the `LogicAppTestbed` tag queryable in Grail.
- **Managed Linux Logic App Standard is not a stable host:** created OK, but the
  runtime errors (`System.Linq: Sequence contains no elements`, persistent 503)
  independent of Dynatrace. The real Linux path is **Hybrid** (containers on
  Container Apps / Kubernetes) with Operator/CNFS injection.

---

## Scoping filters

All filters are environment variables, combinable, and honored by `discover.sh`,
`instrument.sh --all`, and `verify.sh --all`:

| Var | Applies to | Meaning |
|---|---|---|
| `SUBSCRIPTION_FILTER` | discover | Comma list of subscription names/IDs (blank = all visible). `AZ_SUBSCRIPTION` still works for a single one. |
| `RG_FILTER` | all | Comma list of resource groups |
| `APP_NAME_FILTER` | all | Glob on the app name, e.g. `prod-*` |

```bash
SUBSCRIPTION_FILTER="Sub A,Sub B" RG_FILTER=rg1,rg2 APP_NAME_FILTER='prod-*' ./discover.sh
APP_NAME_FILTER='prod-*' ./instrument.sh --all
```

## State & resume

`instrument.sh` appends every outcome to `out/state.tsv`
(`name ⟶ rg ⟶ sub ⟶ status ⟶ detail ⟶ timestamp`; last line per app wins; the
file survives crashes and is never truncated).

- **Resume:** re-running the same command skips apps whose last status is
  `succeeded` — a crash mid-fleet resumes where it left off with **no redundant
  restarts** of already-instrumented apps.
- **`--force`** — re-instrument targets regardless of recorded state.
- **`--retry-failed`** — only re-attempt targets whose last status was a failure
  (`deployment_failed`, `appsettings_failed`, `verify_uncertain`, …); skips
  succeeded/skipped/not-yet-run.
- **Run lock:** a `flock` on `out/.instrument.lock` prevents two concurrent runs.
- Fresh start: `rm out/state.tsv`.

## Completion semantics (when is it really done?)

ARM reporting `provisioningState=Succeeded` only means the **extension resource
exists** — the OneAgent binary is still downloading (Kudu shows *"Downloading
the agent… N%"*). `instrument.sh` therefore polls the extension's own status
endpoint (`{scm}/dynatrace/api/status`) and only records **`succeeded`** once
`state=Installed` **and** `isAgentInstalled=true`, logging the agent version.

| Recorded status | Meaning |
|---|---|
| `succeeded` | Agent binary confirmed installed |
| `agent_install_timeout` | Extension deployed, agent still downloading when the wait expired (not fatal — re-run `verify.sh`, or raise the wait) |
| `succeeded_unverified` | Extension deployed, but Kudu/SCM is network-blocked (403) so the agent couldn't be confirmed |

Tune the wait: `AGENT_WAIT_TRIES` (default 40) × `AGENT_WAIT_SLEEP` (default 15s)
≈ 10 minutes. **This is why a run can look "stuck" on one app** — it is waiting
for the agent, not hung. Lower `AGENT_WAIT_TRIES`, or use `--parallel` so the
waits overlap.

If SCM is unreachable the run no longer burns that whole window: a `403`/`401`
stops immediately, and repeated connection failures (`000`) give up after
`SCM_GIVEUP_AFTER` attempts (default 4) and fall back to the ARM state.

## Subscription-level deployment

Point the tool at an entire subscription and it discovers **and** instruments
every eligible (Windows Standard) Logic App in it — no separate `discover.sh`
run, no `out/targets.json`, no `--rg`:

```bash
./instrument.sh --subscription-wide --subscription <name|id>
```

- Discovery is **paginated**, so subscriptions with >100 Logic Apps are not truncated.
- `APP_NAME_FILTER` and `RG_FILTER` still apply, to narrow within the subscription.
- Combines with `--parallel`, `--dry-run`, `--force`, `--retry-failed` and resume.
- Ineligible apps (Linux, Consumption) are excluded by the query itself.

### Scope safety with `--all`

`discover.sh` defaults to **all visible subscriptions**, so `out/targets.json`
can span many of them. `--all` therefore applies `--subscription` /
`SUBSCRIPTION_FILTER` as a **filter over the manifest**:

```bash
./instrument.sh --all --subscription <sub-id>            # only that subscription
SUBSCRIPTION_FILTER="<id-a>,<id-b>" ./instrument.sh --all
```

If the selected targets span more than one subscription, the run prints a
prominent warning listing them before doing anything, and the banner always
reports the manifest's app count and age so a stale manifest can't slip through.
Always `--dry-run` first to confirm the target count.

## ARM deployment names

Azure caps deployment names at **64 characters**. The deployment name is derived
as `dt-oneagent-<sanitized app name, 40 max>-<md5 of full name, 8>` (≤61 chars).
It is **deterministic**, so re-running reuses the same deployment instead of
accumulating new ones, and the hash is taken over the *full* name so apps sharing
a 40-character prefix still get distinct deployments.

## Idempotency (already-instrumented apps)

`out/state.tsv` only records what **this tool, on this machine** did. Apps
instrumented earlier — by another run, another machine, or the portal — have no
state entry. So before touching an app, each run asks the app itself
(`{scm}/dynatrace/api/status` + its `DT_TENANT` setting):

- **Agent installed and tenant matches** → `[skip] OneAgent ALREADY INSTALLED` —
  no settings write, **no restart**, recorded as `already_installed`.
- **Agent installed but a different tenant** → *not* skipped; re-instrumented to
  rebind to the configured tenant.
- `--force` ignores the pre-check; `--no-precheck` disables it (slightly fewer
  API calls per app).

**Without SCM access** (Kudu blocked by network policy / private endpoint), the
pre-check falls back to **ARM only**, which needs no SCM: if the extension
resource exists with `provisioningState=Succeeded` *and* `DT_TENANT` already
matches, the app is treated as instrumented and skipped (recorded distinctly as
`already_installed_arm`, since ARM cannot prove the agent *binary* finished
installing). If the extension is absent, or the tenant differs, it is **not**
skipped.

This makes re-runs safe against reality, not just against local bookkeeping.

## Which version am I running?

Every run prints a version line:

```
    script:     ./instrument.sh
    version:    2026.12.08 (git fd81c12)
```

If it says **`(NOT a git clone)`** the script was copied out of the repo, so
`git pull` will not update it — a common source of "I already applied that fix"
confusion. Run `./instrument.sh` from the clone. When reporting a problem,
include that `version:` line.

## Health gate (unhealthy apps are skipped, not retried)

A site-extension install needs a healthy, running worker. On a **stopped**,
**quota-exceeded** or otherwise unhealthy app the platform refuses the install
and ARM reports it only as a generic *"unexpected InternalServerError"* — no
amount of retrying or bypassing the deployment engine helps.

This is why a single-app run can succeed while a subscription-wide sweep fails:
you pick a healthy app by hand, but a sweep walks into every sick app in the
estate. Those are now classified instead of burning retries:

| Condition | Status | Behavior |
|---|---|---|
| `state != Running` (Stopped, etc.) | `skip_not_running` | skipped with an explanation; `--start-stopped` starts it and waits for `Running` first |
| `usageState = Exceeded` (over quota) | `skip_quota_exceeded` | skipped — resolve the quota first |
| `availabilityState != Normal` | — | warning only, the run continues |

`--ignore-health` bypasses the gate entirely. The app's state is printed on
every target line: `state=Running availability=Normal usage=Normal`.

## Diagnosing deployment failures

ARM reports a generic *"At least one resource deployment operation failed"*. On
failure the tool digs for the real cause across three sources — the deployment
**operations**, the deployment's own **error tree**, and the full CLI **stderr**
(which holds the complete message the console truncates) — discards the generic
boilerplate, and prints/stores what's left in `state.tsv`, e.g.
`Access to the path C:\home\SiteExtensions\Dynatrace is denied
(UnauthorizedAccessException)`.

Retries are automatic, up to `DEPLOY_MAX_TRIES` (default **3**) with 30s/60s
backoff, and the handling depends on the class of failure:

| Class | Examples | Handling |
|---|---|---|
| **Deployment already running** | `DeploymentActive` (usually a prior attempt whose gateway response timed out) | **wait** for it to finish; if it ends `Succeeded`, adopt it and skip re-deploying |
| **SCM file-lock contention** | `UnauthorizedAccessException`, path denied, `Conflict`, "another operation in progress" | **restart** the app, wait, retry |
| **Transient Azure service error** | `InternalServerError`, `ServiceUnavailable`, `BadGateway`, `TooManyRequests`, "try again later", "gateway did not receive a response" | **immediately** try the direct ARM resource PUT (see below); if that doesn't help, wait and retry — **no restart** |
| Anything else | template/permission/validation errors | fail immediately, no pointless retry |

Lock contention usually means apps **sharing an App Service Plan** — if it
persists, run that plan's apps with `--parallel 1`. Persistent failures keep
their cause in `state.tsv`, so `--retry-failed` can re-attempt just those later.

### Fallback: direct ARM resource PUT

A `500` from the deployment engine is exactly the case this bypasses, so it is
tried **on the first such failure** (not after ~90s of backoff), and again once
the retries are exhausted. The tool stops using the ARM **deployment engine**
(`Microsoft.Resources/deployments`) and PUTs the extension resource directly:

```
PUT /subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Web/sites/<app>/siteextensions/Dynatrace?api-version=2023-01-01
```

This matters because the deployment engine sometimes wraps a perfectly
installable app in a generic, non-actionable
*"There was an unexpected InternalServerError"*. The direct PUT either
**succeeds** (the engine was the problem, not the app) or returns the **real**
error — e.g. a SKU/network restriction — instead of a 500.

If the PUT returns `provisioningState=Failed` (the install thread died
server-side), the resource is DELETEd and PUT once more. A healthy extension is
never deleted.

Disable with `--no-arm-fallback` or `ARM_PUT_FALLBACK=0`. Apps recovered this
way record `recovered-via-arm-put (engine said: ...)` in `state.tsv`.

## Parallelism

```bash
./instrument.sh --all --parallel 4
```

Safe by design: state appends are `flock`-serialized, the generated ARM template
is per-process, per-app artifacts are name-keyed, ARM deployment names are
unique per app, and each app's output is buffered and printed atomically so logs
never interleave. A global run lock still prevents two separate invocations from
racing.

**Caution:** apps sharing one **App Service Plan** share Kudu/SCM compute, and
concurrent site-extension installs on the same plan can contend on file locks
(`UnauthorizedAccessException`). Prefer `--parallel 1` within a plan, or
parallelize across plans (e.g. one run per `RG_FILTER`).

## Safety

- `config.env`, `creds.json`, `out/`, and `*.zip` are git-ignored.
- `--dry-run` validates and prints the plan without changing anything.
- Each app is handled independently — one failure doesn't abort the batch.
- `dttags_canary.sh` auto-rolls-back (removes the setting + restarts) on failure.
