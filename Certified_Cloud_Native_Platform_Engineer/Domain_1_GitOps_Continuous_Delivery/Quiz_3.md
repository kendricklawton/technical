# Domain 1 — Quiz 3: GitOps and Continuous Delivery — Troubleshooting and Pipeline Operations

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Repo-Server OOMKills During a Mass Refresh

Argo CD manages 400 Helm-based Applications. After a platform-wide chart bump, the two `argocd-repo-server` pods (2Gi memory limit each) are repeatedly OOMKilled (exit code 137) while rendering manifests, and Applications flap between `Unknown` and `OutOfSync`. The node pool has no spare memory this quarter, so the total memory allocated to Argo CD must not grow. Slower syncs during a mass refresh are acceptable.

**Which change stops the OOMKills without increasing the total memory allocated to Argo CD?**

- **A.** Scale `argocd-repo-server` to 4 replicas at 1Gi each so the same total memory is spread across more pods
- **B.** Raise `controller.status.processors` and `controller.operation.processors` so rendering finishes sooner
- **C.** Lower `timeout.reconciliation` in `argocd-cm` so manifests are regenerated in smaller, more frequent batches
- **D.** Set `reposerver.parallelism.limit` in `argocd-cmd-params-cm` to cap concurrent manifest generation per pod

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Each manifest generation (`helm template`, Kustomize build) runs as a child process of the repo-server, and a mass refresh starts hundreds of them at once. `reposerver.parallelism.limit` bounds how many generations a repo-server pod runs concurrently; extra requests wait in a queue. Peak memory becomes proportional to the limit instead of the number of Applications, so the pods fit inside their existing 2Gi limits at the cost of slower refreshes, which the team accepted.

#### Distractor Analysis
- **Why A is incorrect**: Concurrency per pod stays unbounded, so each 1Gi pod still receives a burst of renders and runs out of memory even sooner.
- **Why B is incorrect**: More controller processors send more concurrent manifest requests to the repo-server, which increases memory pressure rather than relieving it.
- **Why C is incorrect**: A shorter reconciliation timeout refreshes Applications more often, adding load; the chart bump still invalidates every cache at once.
</details>

---

### Question 2: Automatic Rollback for Flaky Helm Upgrades

A Flux `HelmRelease` (`helm.toolkit.fluxcd.io/v2`) named `payments-api` sometimes fails its upgrade because a post-upgrade test hook times out on a cold cache; a second attempt usually succeeds. The team wants Flux to retry a failed upgrade up to 3 times and, if every attempt fails, return automatically to the last successful release instead of leaving the release in a `failed` state.

**Which configuration implements this behaviour?**

- **A.** `spec.install.remediation.retries: 3`, so failed actions are retried before Flux gives up on the release
- **B.** `spec.upgrade.remediation.retries: 3` with `strategy: rollback`, which also remediates the final failure
- **C.** `spec.upgrade.remediation.retries: 3` with `strategy: uninstall`, so retries start from a clean install
- **D.** `spec.timeout: 15m` on the HelmRelease, so slow test hooks have time to finish during the upgrade action

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`spec.upgrade.remediation` controls what helm-controller does when an upgrade fails. `retries: 3` allows three remediated retries, `strategy: rollback` (the default) rolls back to the last successful release before retrying, and `remediateLastFailure` defaults to `true` whenever `retries` is greater than 0, so the final failure is rolled back too. The release ends on the last good version rather than in `failed`.

#### Distractor Analysis
- **Why A is incorrect**: Install remediation only applies to the first installation of a release; upgrade failures keep the default of no retries.
- **Why C is incorrect**: The `uninstall` strategy removes the release between attempts, which deletes the running service and causes an outage instead of returning to the last good version.
- **Why D is incorrect**: A longer timeout may reduce failures, but when one still occurs there is no retry and no rollback, so the release stays `failed`.
</details>

---

### Question 3: Pulling Traffic Off a Bad Canary Immediately

The `checkout` Rollout is managed by an Argo CD Application with automated sync and self-heal. It is paused at canary step `setWeight: 40` while a background analysis is still running, and error dashboards are spiking. The on-call engineer must move all traffic back to the stable version immediately, must not edit the Rollout spec (self-heal would revert it), and cannot wait for the analysis to fail on its own.

**Which command meets these requirements?**

- **A.** `kubectl rollout undo rollout/checkout -n shop` to return the Rollout to its previous pod template
- **B.** `kubectl argo rollouts undo checkout -n shop` to roll the pod template back to the previous revision
- **C.** `kubectl argo rollouts abort checkout -n shop` to send all traffic back to the stable ReplicaSet
- **D.** `kubectl argo rollouts promote checkout --full -n shop` to skip the remaining steps and analysis

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
`abort` sets the abort flag in the Rollout status, not the spec. The controller immediately routes 100% of traffic to the stable ReplicaSet, scales the canary down and marks the Rollout `Degraded`. Because the spec is untouched, Argo CD has nothing to revert; the permanent fix is then a Git revert, which starts a clean rollout of the previous version.

#### Distractor Analysis
- **Why A is incorrect**: `kubectl rollout` subcommands only support built-in workloads such as Deployments, DaemonSets and StatefulSets, not the `Rollout` custom resource.
- **Why B is incorrect**: `undo` rewrites `spec.template` to the previous revision; Argo CD self-heal sees the drift from Git and reapplies the bad version.
- **Why D is incorrect**: A full promotion sends 100% of traffic to the failing canary, the opposite of what the incident requires.
</details>

---

### Question 4: Prometheus Restarts Aborting Healthy Canaries

An Argo Rollouts `AnalysisTemplate` for the `cart` service contains this metric:

```yaml
metrics:
  - name: success-rate
    interval: 1m
    failureLimit: 0
    consecutiveErrorLimit: 0
    successCondition: result[0] >= 0.99
    provider:
      prometheus:
        address: http://prometheus-operated.monitoring:9090
        query: |
          sum(rate(http_requests_total{app="cart",code!~"5.."}[2m]))
          /
          sum(rate(http_requests_total{app="cart"}[2m]))
```

During node maintenance, Prometheus pods restart and the query returns connection errors for one to two minutes, aborting canaries of a perfectly healthy service. The team wants to tolerate up to three consecutive query errors, while any measurement that actually shows a success rate below 99% must still abort the rollout immediately.

**Which single change meets this requirement?**

- **A.** Set `consecutiveErrorLimit: 3`, so up to three back-to-back query errors are tolerated
- **B.** Set `failureLimit: 3`, so up to three measurements may miss the success condition
- **C.** Set `inconclusiveLimit: 3`, so up to three measurements may end without any verdict
- **D.** Set `count: 3`, so each analysis takes three measurements before reaching a verdict

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Argo Rollouts distinguishes measurement phases: `Successful`, `Failed` (the condition evaluated false), `Inconclusive` and `Error` (the provider could not return a value). `consecutiveErrorLimit` counts consecutive `Error` measurements, and the metric only errors out once that count exceeds the limit; any successful measurement resets it. Setting it to 3 absorbs a short Prometheus outage, while `failureLimit: 0` keeps the first genuinely bad measurement fatal.

#### Distractor Analysis
- **Why B is incorrect**: `failureLimit` tolerates measurements that really show a bad success rate, which the requirement forbids, and connection errors would still abort because `consecutiveErrorLimit` stays at 0.
- **Why C is incorrect**: `Inconclusive` applies when neither the success nor the failure condition matches; provider errors are counted as `Error`, so canaries would still abort.
- **Why D is incorrect**: `count` only limits how many measurements are taken; it changes nothing about how query errors are handled.
</details>

---

### Question 5: Applying a Hotfix Commit Right Now

A hotfix commit was merged to `main` 30 seconds ago. The Flux `GitRepository` named `apps` and the `Kustomization` named `apps` both use a 10-minute interval. The on-call engineer ran `flux reconcile kustomization apps`, and the output reported that revision `main@sha1:9f8e7d6` (the previous commit) was applied. The hotfix must be applied now through Flux, without changing any Flux object's spec.

**Which command applies the hotfix immediately?**

- **A.** `kubectl annotate kustomization apps reconcile.fluxcd.io/requestedAt="$(date +%s)" --overwrite`
- **B.** `flux suspend kustomization apps` followed by `kubectl apply -k` from a local checkout of the hotfix
- **C.** `flux reconcile kustomization apps --with-source`, refreshing the GitRepository before applying
- **D.** `flux resume kustomization apps`, restarting the Kustomization's reconciliation loop from scratch

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A Kustomization applies the artifact that its source last fetched. `flux reconcile kustomization apps` alone re-applies the old artifact, which is what the engineer saw. `--with-source` first requests a reconcile of the referenced GitRepository, waits for it to fetch the new commit and publish a new artifact, and then reconciles the Kustomization, so the hotfix revision is applied immediately without changing any spec.

#### Distractor Analysis
- **Why A is incorrect**: The annotation is exactly what `flux reconcile kustomization apps` sets; it re-applies the already-fetched artifact and does not refresh the GitRepository.
- **Why B is incorrect**: Suspending changes `spec.suspend`, and applying from a laptop bypasses the GitOps pipeline while leaving the Kustomization suspended.
- **Why D is incorrect**: `resume` only applies to suspended objects; the Kustomization is not suspended, and resuming would not fetch the new commit early.
</details>

---

### Question 6: Notifications That Must Run Even on Failure

A Tekton Pipeline runs `build`, `test` and `deploy-preview`. A `notify` Task posts the overall result as a GitHub commit status, and a `cleanup` Task deletes the preview namespace. Both currently use `runAfter: [deploy-preview]`, so whenever `test` fails, neither runs: the commit status stays pending and preview namespaces leak. Both Tasks must run on every PipelineRun, and `notify` must report whether the run succeeded or failed.

**Which change meets the requirement?**

- **A.** Keep both in `tasks` with `runAfter: [build, test, deploy-preview]` so they wait for every earlier Task
- **B.** Move `notify` and `cleanup` into the Pipeline's `finally` section and pass `$(tasks.status)` to `notify`
- **C.** Keep both in `tasks` and guard `notify` with a `when` expression testing whether `$(tasks.status)` is `Failed`
- **D.** Add `retries: 3` to the `test` Task so flaky failures are retried and the later Tasks can still be reached

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Tasks in the `finally` section run after all `tasks` complete, regardless of whether they succeeded, failed or were skipped. Inside `finally`, the variable `$(tasks.status)` exposes the aggregate result (`Succeeded`, `Failed`, `Completed` or `None`), so `notify` can post the correct commit status and `cleanup` always deletes the preview namespace.

#### Distractor Analysis
- **Why A is incorrect**: A Task whose `runAfter` dependency failed is never started, so a failing `test` still prevents both Tasks from running.
- **Why C is incorrect**: `$(tasks.status)` is only available to `finally` Tasks; the Pipeline is rejected when a regular Task references it.
- **Why D is incorrect**: Retries only help flaky failures; a genuine test failure still stops the downstream Tasks.
</details>

---

### Question 7: Environment Branches That Drifted Apart

A GitOps repository uses one long-lived branch per environment (`dev`, `staging`, `prod`), and promotions cherry-pick commits between branches. After a year, `prod` contains hotfixes that were never merged back, and a recent promotion silently reverted a prod-only security setting. Leadership wants promotion to prod to be a single reviewed change of the version, and base manifests must be identical across environments by construction.

**Which repository structure meets these requirements?**

- **A.** Keep the environment branches but allow only reviewed merge commits from `staging` into `prod`
- **B.** Split each environment into its own repository and copy tested manifests forward in a release job
- **C.** Point the prod Application at `targetRevision: staging` so prod always runs what staging tested
- **D.** Use one branch with a shared Kustomize `base/` and `overlays/<env>/`, promoting via a PR to `overlays/prod`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
With a single branch, every environment builds from the same `base/`, so shared manifests cannot diverge. Environment differences live only in `overlays/<env>/`, and promotion is a pull request that changes the version (for example `images[].newTag` or a digest) in `overlays/prod/kustomization.yaml`. Each promotion is one reviewed, revertable commit, and both Argo CD and Flux can point each environment at its overlay path.

#### Distractor Analysis
- **Why A is incorrect**: Branches still diverge; merges carry every staging difference (including staging-only settings) into prod, and prod-only commits still drift from the other branches.
- **Why B is incorrect**: Copying manifests between repositories duplicates the base, so drift is still possible, and promotion becomes a generated copy rather than a single reviewed version change.
- **Why C is incorrect**: Tracking the staging branch removes the review gate for production and leaves no place for prod-specific configuration.
</details>

---

### Question 8: Git Rate Limits from Aggressive Polling

Argo CD manages 2,000 Applications from 300 GitHub repositories. The repo-server logs `403 API rate limit exceeded`, and GitHub flagged the organisation's polling traffic. Months ago, `timeout.reconciliation` was lowered to `60s` to make deployments feel faster. The platform team must drastically cut Git polling while still starting syncs within seconds of a merge.

**Which change achieves both goals?**

- **A.** Send GitHub webhooks to `https://argocd.example.com/api/webhook` and raise `timeout.reconciliation` to `1h`
- **B.** Raise `timeout.reconciliation` to `1h` and set `timeout.hard.reconciliation` to `5m` to force refreshes
- **C.** Scale `argocd-repo-server` to 6 replicas so the polling requests to GitHub spread across more pods
- **D.** Keep `timeout.reconciliation` at `60s` and add `timeout.reconciliation.jitter: 60s` to spread polling

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A push webhook (secured with `webhook.github.secret` in `argocd-secret`) makes the API server refresh the Applications that reference the pushed repository immediately, so syncs start within seconds. With change detection handled by webhooks, the periodic reconciliation becomes a safety net and can be raised to an hour, which cuts the background polling volume by roughly sixty times.

#### Distractor Analysis
- **Why B is incorrect**: A hard reconciliation regenerates manifests without the cache every 5 minutes, which increases Git and repo-server load, and there is still no near-instant trigger after a merge.
- **Why C is incorrect**: More repo-server replicas send the same number of Git requests from the same organisation, so the rate limit is still exceeded.
- **Why D is incorrect**: Jitter spreads refreshes over time to smooth bursts, but the total number of polls per hour stays the same.
</details>

---

### Question 9: Canary Analysis Starved of Traffic

A Flagger `Canary` gates releases of `reports-api` in the `staging` namespace with Istio request-success-rate and request-duration checks. Staging receives almost no traffic at night, when releases run. Flagger emits `Halt advancement no values found for istio metric request-success-rate probably reports-api.staging is not receiving traffic`, and after the `threshold` of 5 failed checks the canary is rolled back. Nightly releases must remain gated by success-rate and latency checks.

**Which change lets nightly releases complete while keeping metric-based gating?**

- **A.** Raise `analysis.threshold` to `20` so the canary tolerates more failed checks before a rollback
- **B.** Add a `rollout` webhook that calls flagger-loadtester to run `hey` against the canary Service
- **C.** Lower the success-rate `thresholdRange.min` to `90` so the check passes with sparse traffic
- **D.** Set `skipAnalysis: true` for staging so Flagger promotes the canary without metric checks

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`rollout` webhooks run at every analysis interval before the metric checks. Pointing one at flagger-loadtester with a command such as `hey -z 1m -q 10 -c 2 http://reports-api-canary.staging:8080/` generates steady synthetic traffic, so Istio produces success-rate and latency samples and the checks have real data to evaluate. Gating stays fully in place.

#### Distractor Analysis
- **Why A is incorrect**: Without traffic every check still returns no values; a higher threshold only delays the same rollback.
- **Why C is incorrect**: The checks fail because no samples exist, not because the success rate is low, so a looser range changes nothing.
- **Why D is incorrect**: Skipping analysis promotes without any metric gate, which violates the requirement.
</details>

---

### Question 10: Guaranteeing Time for Cleanup Tasks

A Tekton `PipelineRun` (`tekton.dev/v1`) has a 60-minute budget. When the `integration-test` Task hangs, the run hits its overall timeout and the `finally` Tasks that tear down a cloud test environment do not get enough time, leaking environments that keep costing money. The whole run must stop within 60 minutes, and the `finally` Tasks must always get at least 10 minutes.

**Which `PipelineRun` configuration meets both requirements?**

- **A.** `timeouts: {pipeline: 1h}` only, letting Tekton divide the hour between regular and `finally` Tasks
- **B.** `timeouts: {pipeline: 1h, tasks: 55m, finally: 10m}` so each section gets its own separate budget
- **C.** `timeout: 50m` on the `integration-test` PipelineTask so a hang leaves time for the cleanup Tasks
- **D.** `timeouts: {pipeline: 1h, tasks: 50m, finally: 10m}` so regular Tasks stop at the 50-minute mark

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
In `tekton.dev/v1`, `spec.timeouts` splits the budget into `pipeline`, `tasks` and `finally`, and `tasks + finally` must not exceed `pipeline`. With `tasks: 50m`, any regular Task still running at 50 minutes is cancelled, after which the `finally` Tasks start with their own 10-minute budget, and the run is guaranteed to end within the hour.

#### Distractor Analysis
- **Why A is incorrect**: With only `pipeline` set, regular Tasks can consume the entire hour, leaving the `finally` Tasks no time, which is the current failure.
- **Why B is incorrect**: 55 + 10 minutes exceeds the 60-minute pipeline budget, so the PipelineRun fails validation.
- **Why C is incorrect**: A per-Task timeout ignores the time already used by earlier Tasks; if `build` takes 15 minutes, a 50-minute test still pushes the run past the hour and starves `finally`.
</details>

---
