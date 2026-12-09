# Domain 1 — Quiz 1: GitOps and Continuous Delivery — Reconciliation Fundamentals

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: HPA and Argo CD Replica Tug-of-War

The `checkout` Deployment in Git declares `replicas: 3`, and an `autoscaling/v2` HorizontalPodAutoscaler scales it between 3 and 20 replicas. Its Argo CD Application uses automated sync with `prune: true` and `selfHeal: true`. Last sprint the team added this to the Application:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      name: checkout
      jsonPointers:
        - /spec/replicas
```

The Application now shows `Synced` while the HPA holds 14 replicas. However, every commit that bumps the image tag triggers a sync that resets the Deployment to 3 replicas, and the HPA needs several minutes to scale back out during peak traffic.

**Without removing `replicas` from the Git manifest and while keeping automated sync with self-heal, which single change stops syncs from resetting the replica count?**

- **A.** Add `ServerSideApply=true` to `syncOptions` so the HPA's field manager keeps ownership of `spec.replicas` during syncs
- **B.** Add `RespectIgnoreDifferences=true` to `syncOptions` so ignored fields keep their live values when a sync applies
- **C.** Add `ApplyOutOfSyncOnly=true` to `syncOptions` so a sync applies only the resources that currently differ from Git
- **D.** Set `selfHeal: false` under `automated` so the controller stops reverting live drift such as the HPA's replica changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`ignoreDifferences` on its own only changes how Argo CD computes the diff, which is why the Application reports `Synced`. When a sync runs for another reason (here, the image bump), Argo CD still applies the complete Git manifest, including `replicas: 3`. The `RespectIgnoreDifferences=true` sync option makes the sync honour the same ignore rules: for resources that already exist, the ignored paths are taken from the live object before applying, so the HPA's value survives while the new image is rolled out. Removing `replicas` from Git is the other common fix, but the question rules it out.

#### Distractor Analysis
- **Why A is incorrect**: Server-side apply changes the apply mechanism, not the desired state. The submitted manifest still contains `replicas: 3`, so Argo CD becomes a manager of that field and writes 3 again on every sync.
- **Why C is incorrect**: `ApplyOutOfSyncOnly=true` skips resources that are already in sync, but the image bump makes the `checkout` Deployment itself out of sync, so its whole manifest, including `replicas: 3`, is still applied.
- **Why D is incorrect**: Self-heal only governs syncs triggered by live drift. The resets come from commit-triggered automated syncs, which still apply `replicas: 3`, and disabling self-heal also weakens drift protection for every other field.
</details>

---

### Question 2: Orphaned Workloads After App-of-Apps Pruning

The parent Application `platform-apps` renders one child `Application` manifest per file in `apps/`, with automated sync and `prune: true`. When the team deleted `apps/legacy-reports.yaml`, the parent pruned the `legacy-reports` Application object as expected, but the Deployments, Services and ConfigMaps it managed in namespace `reports` kept running and are no longer tracked by any Application. A week earlier, an engineer's `kubectl delete application billing-sandbox -n argocd` left orphans behind in exactly the same way.

**Which change makes future removals of a child Application, whether pruned by the parent or deleted with `kubectl`, also delete that child's workloads?**

- **A.** Add `PrunePropagationPolicy=foreground` to every child Application's `syncOptions` so dependents are removed first
- **B.** Replace manual deletions with `argocd app delete <name> --cascade` in the decommissioning runbook and pipeline
- **C.** Set `allowEmpty: true` under each child Application's `automated` policy so it may sync down to zero resources
- **D.** Add `resources-finalizer.argocd.argoproj.io` to `metadata.finalizers` in every child Application manifest

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Argo CD performs cascading deletion only when the Application carries the resources finalizer. When an Application with `resources-finalizer.argocd.argoproj.io` receives a deletion timestamp, the application controller deletes every resource it manages and then removes the finalizer. Without it, the API server deletes the Application object immediately and the managed resources are orphaned. Because the finalizer lives in the child manifest stored in Git, it applies no matter who deletes the object: the parent's prune or a human with `kubectl`. The `/foreground` and `/background` suffixed variants additionally select the propagation policy.

#### Distractor Analysis
- **Why A is incorrect**: `PrunePropagationPolicy` controls how resources pruned during a sync are deleted (foreground, background or orphan). It has no effect when the Application object itself is deleted.
- **Why B is incorrect**: The CLI does cascade, but only for deletions made through `argocd app delete`. The parent's prune and `kubectl delete` paths named in the requirement would still orphan workloads.
- **Why C is incorrect**: `allowEmpty` lets automated sync proceed when the source renders zero resources. It adds no cascade behaviour to deletion of the Application object.
</details>

---

### Question 3: ApplicationSet Deleted a Production Application

An ApplicationSet with a cluster generator (selector `env: prod`) deploys `edge-proxy` to 12 production clusters, and each generated Application carries the resources finalizer. During maintenance an engineer relabelled one cluster Secret to `env: maint`. The generator stopped producing that cluster's parameters, the ApplicationSet controller deleted the generated Application, and the finalizer removed `edge-proxy` from the cluster, causing an outage. Template changes, such as a new `targetRevision`, must still flow to every existing generated Application.

**Which setting prevents the ApplicationSet controller from ever deleting generated Applications while still letting template changes update them?**

- **A.** Set `spec.syncPolicy.applicationsSync: create-update` on the ApplicationSet
- **B.** Set `spec.syncPolicy.applicationsSync: create-only` on the ApplicationSet
- **C.** Set `spec.syncPolicy.preserveResourcesOnDeletion: true` on the ApplicationSet
- **D.** Add `spec.ignoreApplicationDifferences` for `/spec/destination` to the ApplicationSet

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`applicationsSync` restricts what the ApplicationSet controller may do to the Applications it generates. `create-update` lets it create new Applications and update existing ones from the template, but never delete them, so a cluster that drops out of the generator keeps its Application (and workloads) until a human decides what to do. If the controller is started with an explicit `--policy`, that value wins unless `applicationsetcontroller.enable.policy.override` is enabled, so check the controller configuration as well.

#### Distractor Analysis
- **Why B is incorrect**: `create-only` also blocks deletion, but it stops the controller from updating existing Applications, so a new `targetRevision` would never reach the 12 clusters.
- **Why C is incorrect**: `preserveResourcesOnDeletion` stops the cascade so the workloads survive, but the Application object is still deleted, leaving `edge-proxy` unmanaged with no sync or self-heal. The requirement is that Applications are never deleted.
- **Why D is incorrect**: `ignoreApplicationDifferences` lists fields of generated Applications that the controller should leave untouched during updates; it has no influence on whether Applications are deleted.
</details>

---

### Question 4: An Exact 5% Canary on Four Replicas

The `payments` service runs as an Argo Rollouts `Rollout` with 4 replicas and these canary steps: `setWeight: 5`, `pause: {duration: 30m}`, `setWeight: 25`, `pause: {duration: 30m}`. No `trafficRouting` is configured. The namespace has Istio sidecar injection enabled and a VirtualService already routes to `payments-stable`. The risk team requires that exactly 5% of requests reach the new version during the first 30 minutes and that the stable version keeps all 4 pods for the whole rollout.

**Which change delivers an exact 5% request split while keeping 4 stable pods throughout?**

- **A.** Keep the replica-based canary and set `maxSurge: 1` with `maxUnavailable: 0` so one canary pod joins four stable pods
- **B.** Insert `setCanaryScale: {replicas: 1}` before `setWeight: 5` while leaving the Rollout without a traffic router
- **C.** Add `canaryService`, `stableService` and `trafficRouting.istio.virtualService` so Rollouts sets 95/5 route weights
- **D.** Raise the Rollout to 20 replicas so `setWeight: 5` resolves to exactly one canary pod among the twenty pods

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Without a traffic router, Argo Rollouts approximates `setWeight` with the ratio of canary to stable pods, so 4 replicas can never produce a 5% split. With `trafficRouting.istio.virtualService`, the controller rewrites the route weights of the referenced VirtualService (95 to `stableService`, 5 to `canaryService`) independently of pod counts. With traffic routing, the stable ReplicaSet stays fully scaled during the canary by default, so all 4 stable pods remain while only the request split changes.

#### Distractor Analysis
- **Why A is incorrect**: One canary pod next to four stable pods receives roughly one fifth of the requests (about 20%). Replica ratios cannot express 5% at this scale.
- **Why B is incorrect**: `setCanaryScale` only decouples canary pod count from traffic weight when a traffic router is configured; Rollouts rejects the step without `trafficRouting`, and a basic canary still splits by pod ratio.
- **Why D is incorrect**: One canary pod out of 20 is about 5%, but the stable version then runs 19 pods, violating the fixed 4-pod requirement and multiplying cost.
</details>

---

### Question 5: Rejecting Unsigned Commits in Flux

Compliance requires that the production cluster only applies commits signed with release engineering's OpenPGP keys. Flux reconciles a `GitRepository` named `platform` (`source.toolkit.fluxcd.io/v1`, branch `main`) and a `Kustomization` that applies `./clusters/prod` from it. If someone with write access pushes an unsigned commit, nothing from that commit may be applied and the cluster must keep running the last verified revision.

**Which configuration enforces the signature requirement at the earliest stage of Flux's reconciliation chain?**

- **A.** On the GitRepository, set `spec.verify.mode: HEAD` and a `spec.verify.secretRef` that holds the public keys
- **B.** On the Kustomization, set `spec.decryption.provider: sops` with a Secret holding the release team's keys
- **C.** Add a notification-controller `Receiver` that validates the Git host's webhook with an HMAC token Secret
- **D.** Replace the source with an `OCIRepository` using `spec.verify.provider: cosign` that tracks branch `main`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
source-controller verifies the OpenPGP signature of the fetched commit against the keys in the referenced Secret before it publishes an artifact. If verification fails, the GitRepository reports `Ready=False` with a verification error and no new artifact is produced, so kustomize-controller keeps applying the last verified revision. Rejecting the commit at the source stage means no downstream controller ever sees the unsigned content.

#### Distractor Analysis
- **Why B is incorrect**: SOPS decryption decrypts encrypted values at apply time; it does not check who signed the commit, so an unsigned commit containing plain manifests would still be applied.
- **Why C is incorrect**: A `Receiver` only authenticates webhook calls that trigger an early reconcile. The GitRepository still fetches and publishes unsigned commits on its normal interval.
- **Why D is incorrect**: `OCIRepository` pulls OCI artifacts from a registry and verifies signatures on those artifacts. It cannot track a Git branch, so it cannot verify commit signatures.
</details>

---

### Question 6: Migration Job Fails After the First Release

The `orders` Application syncs a Deployment and a schema-migration `Job` built from the same image tag. The Job is a plain resource annotated `argocd.argoproj.io/sync-wave: "-1"`. The first sync worked, but every later image bump fails with `The Job "orders-migrate" is invalid: spec.template: field is immutable`.

The migration must run on every sync, must finish successfully before the Deployment is updated, and a failed migration must stop the sync.

**Which Job configuration satisfies all three requirements on every sync?**

- **A.** Keep wave `-1` and add the sync option `Replace=true` to the Job so Argo CD replaces it instead of patching it
- **B.** Annotate the Job as a `PostSync` hook with hook delete policy `HookSucceeded` so it reruns after each sync
- **C.** Move the Job to wave `1` and the Deployment to wave `2` so wave ordering gates the Deployment on the Job
- **D.** Annotate the Job as a `PreSync` hook with hook delete policy `BeforeHookCreation` so each sync recreates it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
PreSync hooks run before any Sync-phase resource is applied. Argo CD waits for the hook Job to complete and fails the sync if it fails, so the Deployment is never updated after a failed migration. `BeforeHookCreation` deletes the previous hook Job right before creating the new one, which removes the immutable `spec.template` conflict while keeping the last run's Job and logs available for debugging.

#### Distractor Analysis
- **Why A is incorrect**: `Replace=true` makes Argo CD use `kubectl replace`/`create`, which is still an update of the existing Job, so the immutable template error persists. Only the separate `Force=true,Replace=true` combination deletes and recreates.
- **Why B is incorrect**: PostSync hooks run after all Sync-phase resources are applied and healthy, so the new Deployment code would start before the schema migration.
- **Why C is incorrect**: Waves order resources, but the Job remains a regular tracked resource; on the next image bump Argo CD patches its immutable template again and the sync fails.
</details>

---

### Question 7: Concurrent Tekton Runs Corrupting a Shared Workspace

A `tekton.dev/v1` Pipeline runs `git-clone`, `build-image`, `trivy-scan` and `update-gitops-repo` in sequence. Each Task runs in its own Pod and they share a `source` workspace. Up to 30 PipelineRuns execute concurrently. The workspace is bound to a single ReadWriteMany PVC named `ci-shared`, and concurrent runs overwrite each other's checkouts while stale directories pile up on the volume.

**Which workspace binding in the PipelineRun gives each run private storage shared by all of its Tasks that is removed together with the run?**

- **A.** Bind `source` to `emptyDir: {}` so each Task Pod receives a clean scratch directory for its checkout
- **B.** Bind `source` with a `volumeClaimTemplate` so every PipelineRun gets its own PVC owned by that run
- **C.** Keep the `ci-shared` claim and set a per-run `subPath` on the binding so each run writes to its own folder
- **D.** Return the checkout from `git-clone` as a Task `result` and hand it to later Tasks through Pipeline `params`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
A `volumeClaimTemplate` binding makes Tekton create a fresh PVC for each PipelineRun, owned by that PipelineRun. All Tasks of the run mount the same claim, concurrent runs never see each other's files, and the PVC is garbage-collected when the PipelineRun is deleted, so no stale data accumulates.

#### Distractor Analysis
- **Why A is incorrect**: An `emptyDir` exists inside a single Pod. Because every Task runs in a separate Pod, `build-image` and `trivy-scan` would not see the files that `git-clone` wrote.
- **Why C is incorrect**: A per-run `subPath` isolates concurrent runs, but the folders stay on `ci-shared` after the runs finish, so cleanup is not tied to the run and stale data keeps growing.
- **Why D is incorrect**: Results are small strings (bounded by the termination-message size by default) intended for values such as digests or URLs; they cannot carry a source tree between Pods.
</details>

---

### Question 8: Insider-Only Release with Flagger

The `storefront` Deployment is managed by a Flagger `Canary` (`flagger.app/v1beta1`) with the Istio provider, currently configured with `stepWeight: 10` and `maxWeight: 50`. For the next release, product management wants only requests carrying the header `x-canary: insider` to reach the new version for 10 analysis iterations at a 1-minute interval. General users must never be routed to it. After 10 successful iterations, Flagger should promote the release.

**Which `spec.analysis` change implements this with the existing Canary resource?**

- **A.** Keep the weights and add `mirror: true` with `mirrorWeight: 100` so insider requests are copied to the canary
- **B.** Migrate the service to an Argo Rollouts `Rollout` with a `setHeaderRoute` step matching `x-canary: insider`
- **C.** Replace the weights with `iterations: 10` plus a `match` rule requiring header `x-canary` to equal `insider`
- **D.** Replace the weights with `iterations: 10` and no match rules so Flagger runs its iteration-based analysis

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
In Flagger, `iterations` combined with `match` conditions selects A/B testing. Istio routes only requests that match the header to the canary for the configured iterations while Flagger checks the metrics, and everyone else stays on the primary. Once the iterations succeed, Flagger promotes the canary spec to the primary and routes all traffic back to it.

#### Distractor Analysis
- **Why A is incorrect**: Mirroring sends shadow copies whose responses are discarded, and keeping the step weights still shifts general users onto the canary.
- **Why B is incorrect**: `setHeaderRoute` is a real Rollouts feature, but it requires replacing the Flagger-managed Deployment with a `Rollout`; the requirement is to keep the existing Canary.
- **Why D is incorrect**: `iterations` without `match` is Flagger's blue/green mode. The canary gets no user traffic during analysis (only load-test traffic) and then all traffic switches at once, so insiders are never routed specifically.
</details>

---

### Question 9: CI Without Cluster or GitOps Credentials

A security review found that the CI system holds a production kubeconfig and runs `kubectl set image` after each build. The new rule: CI may only push images to the registry, with no Kubernetes credentials and no write access to the GitOps repository. Flux already reconciles production from the `fleet-infra` repository. New semver image tags must reach production within minutes, and every change must be recorded as a Git commit in `fleet-infra`.

**Which design satisfies the credential rule while still recording every deployment as a commit?**

- **A.** CI runs `flux reconcile kustomization apps --with-source` with a read-only kubeconfig after each image push
- **B.** CI opens a pull request bumping the tag in `fleet-infra`, and a bot auto-merges it once status checks pass
- **C.** A notification-controller `Receiver` takes registry webhooks so Flux reapplies the `:latest` tag on push
- **D.** In-cluster image reflector and automation controllers commit the newest semver tag picked by an `ImagePolicy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Flux image automation runs inside the cluster. An ImageRepository scans the registry, an ImagePolicy selects the newest tag in a semver range, and an ImageUpdateAutomation rewrites fields marked with setter comments such as `# {"$imagepolicy": "apps:checkout"}` and pushes a commit to `fleet-infra`. The Git write credential lives in the cluster, CI only pushes images, and the existing Kustomization applies the new commit.

#### Distractor Analysis
- **Why A is incorrect**: A read-only kubeconfig is still a Kubernetes credential held by CI, and forcing a reconcile does not change the image tag recorded in Git.
- **Why B is incorrect**: Opening a pull request requires CI to have write access to the GitOps repository, which the rule forbids.
- **Why C is incorrect**: A `Receiver` only triggers a reconcile. Re-applying a manifest that references the mutable `:latest` tag changes nothing in the Deployment spec, so no rollout happens and no commit records the version.
</details>

---

### Question 10: Instant Blue/Green Rollback Window

The `billing-api` Rollout uses the `blueGreen` strategy with `activeService: billing-active`, `previewService: billing-preview` and `autoPromotionEnabled: false`. The JVM needs about 4 minutes to warm up. After a manual promotion, the SRE team wants to be able to switch traffic back to the previous version instantly for 15 minutes, without waiting for any pods to start. Today the previous ReplicaSet is scaled down about 30 seconds after promotion.

**Which `blueGreen` setting keeps the previous ReplicaSet fully running for 15 minutes after promotion?**

- **A.** `scaleDownDelaySeconds: 900`, delaying scale-down of the previously active ReplicaSet
- **B.** `autoPromotionSeconds: 900`, delaying the switch from the preview to the active Service
- **C.** `abortScaleDownDelaySeconds: 900`, delaying scale-down of the preview ReplicaSet on abort
- **D.** `scaleDownDelayRevisionLimit: 1`, keeping one older ReplicaSet in its delayed scale-down

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
After promotion, the active Service selector points to the new ReplicaSet, and `scaleDownDelaySeconds` (default 30) controls how long the previously active ReplicaSet stays at full size. Setting 900 keeps it warm for 15 minutes, so rolling back within that window only needs the Service selector to flip back; no JVM has to start.

#### Distractor Analysis
- **Why B is incorrect**: `autoPromotionSeconds` controls when an automatic promotion happens before the switch; it does not affect how long the old ReplicaSet lives after promotion.
- **Why C is incorrect**: `abortScaleDownDelaySeconds` governs how long the preview ReplicaSet stays up after an aborted update, not the previous active ReplicaSet after a successful promotion.
- **Why D is incorrect**: `scaleDownDelayRevisionLimit` caps how many old ReplicaSets may wait in delayed scale-down; the delay itself remains the 30-second default.
</details>

---
