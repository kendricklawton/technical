# Domain 1 — Quiz 2: GitOps and Continuous Delivery — Multi-Tenant and Multi-Cluster Delivery

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Applications in Tenant Namespaces

Argo CD 3.x runs in the `argocd` namespace. The `payments` team should manage its own `Application` objects in namespace `payments-apps` from its GitOps repository, without receiving any RBAC in `argocd`. An AppProject named `payments` already restricts destinations to namespaces matching `payments-*`.

The platform team added `application.namespaces: payments-apps` to `argocd-cmd-params-cm` and restarted the API server and application controller. The team's first Application in `payments-apps` is now reported as not permitted to use project `payments`.

**Which additional change lets the tenant's Applications reconcile while keeping them confined to the `payments` project?**

- **A.** Add `payments-apps` to `spec.destinations` of the `payments` AppProject so the namespace becomes a permitted target
- **B.** Add `applicationsetcontroller.namespaces: payments-apps` to `argocd-cmd-params-cm` and restart that controller
- **C.** Add `payments-apps` to `spec.sourceNamespaces` of the `payments` AppProject so its Applications may use the project
- **D.** Bind the tenants to a Role in `argocd` that allows creating Applications whose `spec.project` is `payments`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Applications in any namespace need two switches. The controller and API server must watch the namespace (`application.namespaces`, already done), and the AppProject must explicitly allow Applications that live in that namespace through `spec.sourceNamespaces`. An Application outside the control-plane namespace can only reference a project that lists its namespace, which is exactly what confines the tenant to `payments` and its `payments-*` destinations.

#### Distractor Analysis
- **Why A is incorrect**: `spec.destinations` limits where an Application may deploy, not where the Application object itself may live, so the permission error remains.
- **Why B is incorrect**: `applicationsetcontroller.namespaces` enables ApplicationSets in other namespaces; it does nothing for plain Applications and does not authorise the project.
- **Why D is incorrect**: It grants the tenants RBAC in `argocd`, which the requirement forbids, and it does not solve the project permission for Applications in `payments-apps`.
</details>

---

### Question 2: Locking Down Flux Tenant Impersonation

A shared cluster runs Flux. Each tenant gets a namespace, a ServiceAccount `<tenant>-reconciler` bound to an admin Role in that namespace, and a root `Kustomization` that sets `spec.serviceAccountName: <tenant>-reconciler`. An audit found that one tenant committed a nested Kustomization without `serviceAccountName` to its own repository; kustomize-controller reconciled it with the controller's cluster-wide identity and created a ClusterRoleBinding.

The platform team needs every tenant Kustomization or HelmRelease that omits `serviceAccountName` to be reconciled with a non-privileged identity, including objects the platform team never reviews.

**Which configuration enforces this for all current and future tenant objects?**

- **A.** Start kustomize-controller and helm-controller with `--default-service-account=default` for impersonation
- **B.** Start kustomize-controller and helm-controller with `--no-cross-namespace-refs=true` to isolate tenants
- **C.** Set `spec.serviceAccountName` on every tenant's root Kustomization in the platform's fleet repository
- **D.** Replace the controllers' cluster-admin ClusterRoleBinding with a Role scoped to the `flux-system` namespace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`--default-service-account` is part of Flux's multi-tenancy lockdown. When a Kustomization or HelmRelease does not set `serviceAccountName`, the controller impersonates the named ServiceAccount in the object's own namespace (here the tenant's `default` ServiceAccount, which holds no permissions) instead of using its own privileged identity. The rule is enforced by the controller, so it covers nested objects that no reviewer ever sees.

#### Distractor Analysis
- **Why B is incorrect**: `--no-cross-namespace-refs` stops tenants from referencing sources or objects in other namespaces, but an object without `serviceAccountName` would still be applied with the controller's own cluster-wide permissions.
- **Why C is incorrect**: The root Kustomizations already set it; the escalation came from a nested object the tenant created, which the platform repository does not control.
- **Why D is incorrect**: The controllers need cluster-wide rights to reconcile the platform's own objects and to impersonate tenant ServiceAccounts, so a namespace-scoped Role would break the platform itself.
</details>

---

### Question 3: Capping Pod Count During a Long Canary

The `search` Rollout runs 40 replicas with Istio traffic routing and canary steps at 10%, 25%, 50% and 100% spread over two hours. During each release the stable ReplicaSet stays at 40 pods while the canary ReplicaSet grows with its weight, so the namespace needs capacity for up to 80 pods. Finance wants the release to run within roughly the normal 40-pod footprint, and the team accepts that an abort will have to scale the stable ReplicaSet back up before traffic returns.

**Which Rollout setting shrinks the stable ReplicaSet in step with the traffic shifted to the canary?**

- **A.** `setCanaryScale: {matchTrafficWeight: true}` on every step so canary pods track the current weight
- **B.** `canary.scaleDownDelaySeconds: 0` so the previous stable ReplicaSet is removed right after promotion
- **C.** `canary.abortScaleDownDelaySeconds: 0` so the canary ReplicaSet is removed as soon as a rollout aborts
- **D.** `canary.dynamicStableScale: true` so the stable ReplicaSet scales down as canary traffic increases

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
By default a traffic-routed canary keeps the stable ReplicaSet fully scaled so an abort is instant. `dynamicStableScale: true` (valid only with `trafficRouting`) scales the stable ReplicaSet down proportionally as traffic moves to the canary, keeping the total close to `spec.replicas`. The trade-off is the one the team accepted: on abort, stable pods must be scaled back up before traffic can fully return.

#### Distractor Analysis
- **Why A is incorrect**: Matching canary scale to the traffic weight is already the default behaviour; it limits canary pods but leaves the stable ReplicaSet at 40.
- **Why B is incorrect**: `scaleDownDelaySeconds` only affects the old ReplicaSet after full promotion; during the two-hour canary both ReplicaSets still run side by side.
- **Why C is incorrect**: `abortScaleDownDelaySeconds` only matters after an abort; it does not reduce the footprint of a healthy canary in progress.
</details>

---

### Question 4: Change-Board Approval Before Promotion

The `ledger` service on a Linkerd mesh is released by a Flagger `Canary` that shifts traffic from 10% to 50% in 10% steps while checking success rate and latency. A new regulation requires that full promotion to 100% happen only after the change advisory board records an approval in an internal system that exposes `GET /approvals/ledger` (HTTP 200 once approved). While approval is pending, the canary must stay at its maximum weight and metric checks must keep running.

**Which Flagger configuration meets the regulation?**

- **A.** A `confirm-rollout` webhook polling the approval API, so Flagger waits for approval before analysis starts
- **B.** A `confirm-promotion` webhook polling the approval API, so promotion waits while metric checks continue
- **C.** A `pre-rollout` webhook calling the approval API, so a missing approval fails the canary before any shift
- **D.** A `rollback` webhook calling the approval API, so Flagger rolls back whenever the approval is still pending

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`confirm-promotion` webhooks are called before the promotion step. Until the hook returns HTTP 200, promotion is paused, and Flagger keeps running the metric checks and rollout hooks at the current (maximum) weight, so a regression during the wait still triggers a rollback. Approval in the internal system then lets Flagger promote.

#### Distractor Analysis
- **Why A is incorrect**: `confirm-rollout` gates the start of the canary analysis, so the canary would never receive traffic until the board approves, and promotion would not be gated afterwards.
- **Why C is incorrect**: `pre-rollout` hooks run before traffic shifting and count failures toward the threshold, so a pending approval would fail and roll back the canary instead of waiting.
- **Why D is incorrect**: A `rollback` hook tells Flagger to roll back when it returns success; using it for approvals would abort releases rather than pause their promotion.
</details>

---

### Question 5: CRDs Missing on a Fresh Cluster

New clusters bootstrap from `clusters/prod`. Kustomization `infra-controllers` applies HelmReleases for cert-manager and the Prometheus Operator, whose charts install the CRDs. Kustomization `apps` applies `Certificate` and `ServiceMonitor` objects and declares `dependsOn: [{name: infra-controllers}]`. On every fresh cluster, the first `apps` reconciliation fails with `no matches for kind "Certificate" in version "cert-manager.io/v1"` and only succeeds on a retry minutes later.

**Which change makes the first `apps` reconciliation on a fresh cluster succeed?**

- **A.** Set `spec.force: true` on `apps` so kustomize-controller recreates objects that fail to apply on the first try
- **B.** Set `spec.retryInterval: 30s` on `apps` so the failed apply is retried quickly once the CRDs are registered
- **C.** Set `spec.prune: false` on `infra-controllers` so the HelmReleases and their CRDs are never garbage-collected
- **D.** Set `spec.wait: true` on `infra-controllers` so it turns Ready only after its HelmReleases report Ready

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`dependsOn` waits for the dependency's `Ready` condition. Without `wait` or `healthChecks`, `infra-controllers` becomes Ready as soon as the HelmRelease objects are applied, before helm-controller has installed the charts and their CRDs. With `spec.wait: true`, kustomize-controller health-checks every object it applied, and a HelmRelease is only Ready once its release is installed, so `apps` starts after the CRDs exist.

#### Distractor Analysis
- **Why A is incorrect**: `force` recreates objects whose immutable fields changed; it cannot create a custom resource whose CRD is not registered yet.
- **Why B is incorrect**: A shorter retry still lets the first reconciliation fail; it only shortens the recovery time instead of removing the failure.
- **Why C is incorrect**: Pruning controls deletion of objects removed from Git; it has no effect on the ordering problem during bootstrap.
</details>

---

### Question 6: Filtering Webhook Deliveries in Tekton Triggers

A Tekton Triggers `EventListener` receives GitHub webhooks for every event in the organisation. Its TriggerTemplate creates a PipelineRun for each delivery, and `when` expressions in the Pipeline skip all Tasks unless the ref is `refs/heads/main`. The cluster now accumulates thousands of skipped PipelineRuns per day, and anyone who can reach the listener URL can start runs.

**Which trigger configuration ensures that only authentic GitHub `push` events to `main` create PipelineRuns?**

- **A.** Keep the `when` expressions and add a `TriggerBinding` that maps `body.ref` into a `git-ref` parameter
- **B.** Add a `cel` interceptor with the filter `body.ref == 'refs/heads/main'` as the trigger's only interceptor
- **C.** Chain the `github` interceptor (`secretRef`, `eventTypes: ["push"]`) ahead of a `cel` filter on `body.ref`
- **D.** Add the `github` interceptor with `secretRef` and `eventTypes: ["push"]`, keeping the Pipeline `when` checks

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Interceptors run in order before any resource is created. The `github` interceptor validates the `X-Hub-Signature-256` HMAC against the webhook secret and drops event types other than `push`; the following `cel` interceptor with `filter: "body.ref == 'refs/heads/main'"` drops pushes to other branches. Only deliveries that pass both reach the TriggerTemplate, so no PipelineRun is created for anything else.

#### Distractor Analysis
- **Why A is incorrect**: A binding only extracts values; every delivery still creates a PipelineRun, and nothing authenticates the sender.
- **Why B is incorrect**: The branch filter works, but without the `github` interceptor anyone can forge a payload with the right `ref`.
- **Why D is incorrect**: Signatures and event types are validated, but pushes to other branches still create PipelineRuns that the `when` expressions merely skip.
</details>

---

### Question 7: Pinning the Exact Image Built by the Pipeline

A Tekton Pipeline has a `build` Task that pushes `registry.acme.io/shop/cart:$(params.git-sha)` and an `update-manifest` Task that writes the image reference into the GitOps repository. During an incident, someone re-ran an old PipelineRun, which re-pushed the same tag with different contents, and production pulled the overwritten image. The GitOps repository must now pin exactly the image built in the same run, and the two Tasks must not share any storage.

**Which approach meets both requirements?**

- **A.** `build` emits an `IMAGE_DIGEST` result that is passed as `$(tasks.build.results.IMAGE_DIGEST)` to the next Task
- **B.** `build` writes the digest to a file on a shared workspace and `update-manifest` reads it from that workspace
- **C.** `update-manifest` receives the `$(params.git-sha)` tag so the manifest records the commit-derived image tag
- **D.** `update-manifest` runs `crane digest` against the tag just before committing and writes that digest to Git

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Task results are written by the producing Task and read by the Pipeline controller, so passing `$(tasks.build.results.IMAGE_DIGEST)` into the next Task needs no shared volume and also creates an implicit ordering dependency. Writing `registry.acme.io/shop/cart@sha256:<digest>` into Git pins the immutable content that this run built, so later tag overwrites cannot change what production pulls.

#### Distractor Analysis
- **Why B is incorrect**: It does pin the digest, but it requires a shared workspace between the Tasks, which the requirement forbids.
- **Why C is incorrect**: A tag is mutable; recording the tag is exactly what allowed the overwritten image to reach production.
- **Why D is incorrect**: Looking up the tag again later is a race: if the tag is overwritten between the push and the lookup, Git receives a digest that this run never built.
</details>

---

### Question 8: Black Friday Deployment Freeze

Project `retail` contains 140 Argo CD Applications with automated sync and self-heal. For Black Friday, no automated sync, including self-heal, may run from 27 November 00:00 UTC for 96 hours. On-call SREs must still be able to trigger a manual sync for an emergency fix, and automation must resume on its own when the freeze ends.

**Which single AppProject change implements the freeze?**

- **A.** A `deny` sync window with `schedule: "0 0 27 11 *"`, `duration: 96h` and `applications: ["*"]`
- **B.** A `deny` sync window with the same schedule and duration, `applications: ["*"]` and `manualSync: true`
- **C.** An `allow` sync window covering every hour outside the freeze, with `applications: ["*"]` and no other windows
- **D.** Removing `spec.syncPolicy.automated` from all 140 Applications in one commit and restoring it afterwards

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
An active `deny` window blocks automated syncs, including self-heal, for the matching Applications. `manualSync: true` lets manual syncs proceed while the window is active, which gives on-call engineers their emergency path. Because the window is defined by a cron schedule and duration in the AppProject, automation resumes automatically after 96 hours.

#### Distractor Analysis
- **Why A is incorrect**: Without `manualSync: true`, a deny window blocks manual syncs as well, so the emergency path is lost.
- **Why C is incorrect**: When allow windows exist, syncs outside them are blocked, and manual syncs are blocked too unless `manualSync` is set, so on-call engineers could not sync during the freeze.
- **Why D is incorrect**: It is a 140-Application change rather than a single AppProject change, and automation only resumes when someone remembers to revert the commit.
</details>

---

### Question 9: Smoke Tests Before the Blue/Green Switch

The `catalog` Rollout uses the `blueGreen` strategy with `activeService: catalog-active` and `previewService: catalog-preview`. An AnalysisTemplate named `smoke-tests` uses the Job provider to run a five-minute test suite against the preview Service. If the tests fail, the active Service must never have pointed to the new version and the rollout must abort automatically; if they pass, promotion should happen without human action.

**Which configuration meets these requirements?**

- **A.** `prePromotionAnalysis` referencing `smoke-tests`, combined with `autoPromotionEnabled: true`
- **B.** `postPromotionAnalysis` referencing `smoke-tests`, so a failure switches traffic back automatically
- **C.** A background `analysis` block referencing `smoke-tests` that runs for the whole blueGreen update
- **D.** `autoPromotionSeconds: 300` with `smoke-tests` run as an Argo CD `PostSync` hook on the preview

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`prePromotionAnalysis` runs after the preview ReplicaSet is ready and before the active Service selector is switched. If the AnalysisRun fails, the rollout aborts and the active Service keeps pointing at the old ReplicaSet, so production users never reach the new version. If it succeeds, `autoPromotionEnabled: true` promotes without human action.

#### Distractor Analysis
- **Why B is incorrect**: Post-promotion analysis runs after the switch, so production traffic already reached the new version before the tests could fail.
- **Why C is incorrect**: The background `analysis` block belongs to the canary strategy; blueGreen only supports pre- and post-promotion analysis.
- **Why D is incorrect**: An Argo CD hook result does not gate a Rollouts promotion; the Rollout promotes after 300 seconds whether or not the tests passed.
</details>

---

### Question 10: Encrypted Secrets Without Extra Controllers

A platform team manages 30 clusters with Flux. Application Secrets must live in the same Git repositories as the manifests, encrypted at rest with age keys, and must only be decrypted inside each cluster at apply time. The team refuses to run any controller beyond Flux's standard set.

**Which approach meets the requirement?**

- **A.** Seal each Secret with `kubeseal` against every cluster's Sealed Secrets controller key before committing it
- **B.** Keep the values in an external secrets manager and sync them into each cluster with `ExternalSecret` objects
- **C.** Encrypt the Secret manifests with SOPS and age, and set `spec.decryption.provider: sops` on the Kustomization
- **D.** Commit base64-encoded Secret manifests to a private repository whose read access is limited to the platform

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
kustomize-controller natively decrypts SOPS-encrypted manifests during reconciliation. With `spec.decryption.provider: sops` and `spec.decryption.secretRef` pointing at a Secret that holds the age private key (a key ending in `.agekey`), values stay encrypted in Git and are only decrypted in memory inside the cluster before apply. No component beyond Flux's standard controllers is needed.

#### Distractor Analysis
- **Why A is incorrect**: Sealed Secrets works, but it requires running the Sealed Secrets controller in every cluster, which the team refuses.
- **Why B is incorrect**: External Secrets Operator is an additional controller, and the values would no longer live in the Git repositories.
- **Why D is incorrect**: Base64 is an encoding, not encryption; anyone with repository access, including CI systems and forks, can read the plaintext.
</details>

---
