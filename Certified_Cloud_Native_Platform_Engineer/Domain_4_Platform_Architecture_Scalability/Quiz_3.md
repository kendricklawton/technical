# Domain 4 — Quiz 3: Platform Architecture and Infrastructure — Networking, Isolation and Capacity Planning

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Testers Always on the Canary

The `checkout` HTTPRoute currently sends all traffic to Service `checkout-v1`. For the v2 rollout, requests carrying the header `x-canary: always` (internal testers) must always reach `checkout-v2`, and all other requests must be split 90% to v1 and 10% to v2.

**Which HTTPRoute design achieves this?**

- **A.** Two rules: one matching the `x-canary: always` header that routes to v2, and one weighted 90/10 rule
- **B.** One rule listing the header match and a `/` path match, routing to v1 and v2 with weights 90 and 10
- **C.** One rule whose single match combines the header and the `/` path, with v1 and v2 weighted 90/10
- **D.** One weighted 90/10 rule, plus a `RequestMirror` filter that copies `x-canary` requests to v2

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Gateway API picks the most specific matching rule. Both rules match the path `/` (a rule without a path match defaults to the prefix `/`), and the tie is broken in favour of the rule with more header matches. Requests carrying `x-canary: always` therefore hit the header rule and go only to v2, while every other request falls through to the weighted rule, which sends 90% to v1 and 10% to v2.

#### Distractor Analysis
- **Why B is incorrect**: Matches within one rule are ORed, so requests carrying the header match the same rule and are still split 90/10.
- **Why C is incorrect**: Conditions inside one match are ANDed, so only requests carrying the header match; all other requests find no rule and receive a 404.
- **Why D is incorrect**: Mirrored requests are copies whose responses are discarded, so testers still receive responses from the weighted split.
</details>

---

### Question 2: Allowing One Frontend Into a Locked Namespace

Namespace `payments` has a default-deny ingress NetworkPolicy. The `api` pods in it must accept traffic only from pods labelled `app: frontend` in namespace `web`. Every namespace carries the automatic `kubernetes.io/metadata.name` label.

**Which `ingress.from` configuration, in a policy that selects the `api` pods, allows exactly this?**

- **A.** Two `from` entries: a `namespaceSelector` for `web`, and a separate `podSelector` for `app: frontend`
- **B.** One `from` entry with only a `podSelector` for `app: frontend`, because pod labels are cluster-wide
- **C.** One `from` entry with an `ipBlock` covering the pod CIDRs of the nodes that run the `web` frontends
- **D.** One `from` entry holding both a `namespaceSelector` for `web` and a `podSelector` for `app: frontend`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
When `namespaceSelector` and `podSelector` appear in the same `from` element, both must match: the peer must be an `app: frontend` pod and live in a namespace labelled `kubernetes.io/metadata.name: web`. This is the only configuration that admits exactly the `web` frontends.

#### Distractor Analysis
- **Why A is incorrect**: Separate entries are ORed, so any pod in `web` is allowed, and so is any `app: frontend` pod in `payments`.
- **Why B is incorrect**: A `podSelector` on its own selects pods only in the policy's own namespace (`payments`), so the `web` frontends are not matched.
- **Why C is incorrect**: An `ipBlock` over node pod ranges also admits every other pod on those nodes, and pod IPs change as pods are rescheduled.
</details>

---

### Question 3: A Percentile for Right-Sizing

The platform team right-sizes CPU requests from cAdvisor metrics. For each container in namespace `orders`, they want the 95th percentile of its 5-minute CPU usage rate over the last 7 days, so that a single short spike does not set the request.

**Which PromQL expression returns this?**

- **A.** `quantile(0.95, avg_over_time(rate(container_cpu_usage_seconds_total{namespace="orders"}[5m])[7d:5m]))`
- **B.** `histogram_quantile(0.95, sum by (le) (rate(container_cpu_usage_seconds_total{namespace="orders"}[7d])))`
- **C.** `quantile_over_time(0.95, rate(container_cpu_usage_seconds_total{namespace="orders"}[5m])[7d:5m])`
- **D.** `max_over_time(rate(container_cpu_usage_seconds_total{namespace="orders"}[5m])[7d:5m])`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
The subquery `[7d:5m]` evaluates the inner 5-minute `rate()` every 5 minutes across the last 7 days, separately for each container series. `quantile_over_time(0.95, ...)` then returns the 95th percentile of those values for each series, which ignores the top 5% of samples and therefore short spikes.

#### Distractor Analysis
- **Why A is incorrect**: `quantile` aggregates across series at one instant, so it ranks the containers' 7-day averages against each other instead of returning a percentile per container.
- **Why B is incorrect**: The metric is a counter, not a histogram with `le` buckets, so `histogram_quantile` has no buckets to work with.
- **Why D is incorrect**: The maximum is exactly the single short spike the team wants to ignore.
</details>

---

### Question 4: Orphaned Disks From Preview Environments

Each preview environment creates a StatefulSet `cache` with a `volumeClaimTemplates` entry. When an environment is torn down by deleting its StatefulSet, the claims and their cloud disks remain, and the orphaned disks now cost more than the previews themselves. When a preview is scaled down for the night, its claims must survive so the data is still there after scaling back up.

**Which change meets both requirements?**

- **A.** Set the StorageClass `reclaimPolicy: Delete`, so disks are removed when the StatefulSet is deleted
- **B.** Set the StatefulSet `persistentVolumeClaimRetentionPolicy` to `whenDeleted: Delete`, `whenScaled: Retain`
- **C.** Set the StatefulSet `persistentVolumeClaimRetentionPolicy` to `whenDeleted: Retain`, `whenScaled: Delete`
- **D.** Tear environments down with `kubectl delete statefulset --cascade=foreground` to remove claims too

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`persistentVolumeClaimRetentionPolicy` controls what happens to claims created from `volumeClaimTemplates`. With `whenDeleted: Delete`, the controller makes the claims owned by the StatefulSet, so deleting the StatefulSet garbage-collects them, and the StorageClass's `Delete` reclaim policy then removes the disks. `whenScaled: Retain` keeps the claims of scaled-down replicas so they are reattached when the preview scales back up.

#### Distractor Analysis
- **Why A is incorrect**: The reclaim policy acts only when a claim is deleted, and the template claims survive the StatefulSet's deletion by default.
- **Why C is incorrect**: It is the reverse: claims survive teardown and are deleted on the nightly scale-down, losing the data.
- **Why D is incorrect**: Template claims are not owned by the StatefulSet by default, so cascading deletion leaves them behind.
</details>

---

### Question 5: A Disruption Budget That Blocks Every Drain

The `ledger` Deployment runs 3 replicas with a PodDisruptionBudget of `maxUnavailable: 0`. Node drains during upgrades hang, and the cluster autoscaler never removes underused nodes that host `ledger` pods. The business requirement is that at least 2 `ledger` pods stay available during voluntary disruptions.

**Which change unblocks drains and scale-down while meeting the requirement?**

- **A.** Raise the Deployment to 4 replicas, so the drain has a spare pod to evict ahead of the others
- **B.** Annotate the pods with `cluster-autoscaler.kubernetes.io/safe-to-evict: "true"` to allow drains
- **C.** Replace `maxUnavailable: 0` with `minAvailable: 2`, so that one pod at a time can be evicted
- **D.** Drain the nodes with `kubectl drain --disable-eviction`, so the PDB stops blocking the drain

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
With `maxUnavailable: 0`, the budget allows zero disruptions at any replica count, so every eviction is refused. With `minAvailable: 2` and 3 healthy pods, one eviction is allowed; the evicted pod is recreated on another node, and once it is Ready the next eviction can proceed. Drains and autoscaler scale-down complete while 2 pods always stay available.

#### Distractor Analysis
- **Why A is incorrect**: `maxUnavailable: 0` still allows zero disruptions with 4 replicas.
- **Why B is incorrect**: The annotation only affects the autoscaler's own drainability checks; the evictions still go through the Eviction API, which the PDB refuses, and `kubectl drain` is unaffected.
- **Why D is incorrect**: `--disable-eviction` deletes pods directly and bypasses the PDB, so several `ledger` pods can go down at once.
</details>

---

### Question 6: Capping Premium Storage

Tenant namespaces may use up to 500Gi of persistent storage in total, of which at most 50Gi may come from the expensive `premium-ssd` StorageClass. Tenants choose the class for each claim.

**Which configuration enforces both limits?**

- **A.** A ResourceQuota with `requests.storage: 500Gi` and `premium-ssd.storageclass.storage.k8s.io/requests.storage: 50Gi`
- **B.** A ResourceQuota with `requests.storage: 500Gi`, plus a LimitRange that caps each single claim at 50Gi
- **C.** A ResourceQuota with `requests.storage: 50Gi` and a scope selector that matches the `premium-ssd` class
- **D.** A ResourceQuota with `requests.storage: 500Gi` and `premium-ssd.storageclass.storage.k8s.io/persistentvolumeclaims: "50"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
ResourceQuota can track storage per StorageClass with `<class>.storageclass.storage.k8s.io/requests.storage`. The quota caps total requested storage at 500Gi and, separately, the sum of requests on `premium-ssd` claims at 50Gi; a claim that would exceed either limit is rejected.

#### Distractor Analysis
- **Why B is incorrect**: A LimitRange limits each claim, not the total, and it applies to every class, so tenants could create many 50Gi premium claims.
- **Why C is incorrect**: Quota scopes do not include StorageClass, so this would also cap all storage at 50Gi.
- **Why D is incorrect**: That key limits the number of premium claims, not their capacity.
</details>

---

### Question 7: A Drain Stuck on Broken Pods

A bad configuration push left all 3 pods of `report-api` Running but not Ready. Its PodDisruptionBudget has `minAvailable: 2` and the default policy for unhealthy pods. A node drain for a kernel patch now loops on `Cannot evict pod as it would violate the pod's disruption budget`. The team wants drains to evict pods that are not Ready, while healthy pods stay protected by the budget.

**Which change achieves this?**

- **A.** Set the PDB to `minAvailable: 0` during maintenance, and restore it after the drains have finished
- **B.** Set `unhealthyPodEvictionPolicy: AlwaysAllow` on the PDB, so pods that are not Ready can be evicted
- **C.** Run `kubectl drain --force`, which evicts pods that are not Ready regardless of the disruption budget
- **D.** Set `unhealthyPodEvictionPolicy: IfHealthyBudget` on the PDB, so unhealthy pods are evicted first

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Under the default policy, `IfHealthyBudget`, Running pods that are not Ready can be evicted only while the application has at least the desired number of healthy pods. Here none is healthy, so even the broken pods are protected and the drain loops. `AlwaysAllow` lets the Eviction API evict Running pods that are not Ready regardless of the budget, while Ready pods still count against `minAvailable: 2`.

#### Distractor Analysis
- **Why A is incorrect**: Removing the budget also removes protection from healthy pods for the whole maintenance window.
- **Why C is incorrect**: `--force` only allows deleting pods without a managing controller; it does not bypass disruption budgets.
- **Why D is incorrect**: `IfHealthyBudget` is the default that causes the loop, because it allows evicting unhealthy pods only while the budget is met.
</details>

---

### Question 8: Spot First, On-Demand as a Fallback

Spot nodes carry the taint `capacity=spot:NoSchedule` and the label `karpenter.sh/capacity-type: spot`. The stateless `render` workers should run on spot nodes whenever spot capacity exists, fall back to on-demand nodes when it does not, and never stay Pending just because spot is unavailable.

**Which scheduling configuration on the `render` pods achieves this?**

- **A.** A toleration for the spot taint only, so that the scheduler places the `render` pods on spot nodes
- **B.** A toleration for the spot taint, plus required node affinity for `karpenter.sh/capacity-type: spot`
- **C.** Preferred node affinity for `karpenter.sh/capacity-type: spot`, without a toleration for its taint
- **D.** A toleration for the spot taint, plus preferred node affinity for `karpenter.sh/capacity-type: spot`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
The toleration makes spot nodes eligible, and the preferred (soft) node affinity makes the scheduler score them higher, so `render` pods land on spot nodes whenever there is room. When no spot capacity exists, the soft preference is ignored and the pods schedule on on-demand nodes instead of staying Pending.

#### Distractor Analysis
- **Why A is incorrect**: A toleration only permits placement on tainted nodes; it does not attract pods, so they spread over all nodes.
- **Why B is incorrect**: Required affinity leaves the pods Pending whenever spot capacity is unavailable.
- **Why C is incorrect**: Without the toleration, the taint keeps the pods off spot nodes entirely.
</details>

---

### Question 9: A Noisy Operator Flooding the API Server

After a bug, a tenant operator running as ServiceAccount `noisy-op` in namespace `team-x` sends thousands of unpaginated LIST requests per minute. Other controllers and `kubectl` users see high API server latency and `429 Too Many Requests` responses. Until the bug is fixed, the platform team wants that ServiceAccount confined to a small, separate share of API server concurrency, without blocking it entirely and without affecting other clients.

**Which mechanism achieves this?**

- **A.** A FlowSchema for the ServiceAccount, routed to its own PriorityLevelConfiguration with few shares
- **B.** A ResourceQuota in namespace `team-x` that limits how many objects the operator may list each minute
- **C.** A Role change removing `list` from the ServiceAccount's permissions until its bug is fixed
- **D.** Raising `--max-requests-inflight` on the API servers, so that more concurrent requests fit

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
API Priority and Fairness (`flowcontrol.apiserver.k8s.io/v1`) classifies requests with FlowSchemas and executes them in priority levels that each own a share of the API server's concurrency. A FlowSchema whose subject is `noisy-op` in `team-x`, with a `matchingPrecedence` that wins over the default schema currently catching it, routes its requests to a dedicated `Limited` PriorityLevelConfiguration with small `nominalConcurrencyShares` and a `Queue` limit response. Its excess requests queue or are rejected inside that level, while other clients keep their own concurrency.

#### Distractor Analysis
- **Why B is incorrect**: ResourceQuota limits how many objects exist, not how many requests are made.
- **Why C is incorrect**: Removing `list` blocks the operator entirely and breaks its informers, which the team wanted to avoid.
- **Why D is incorrect**: Extra concurrency is shared by everyone, and the noisy client stays in the same priority level and can consume it.
</details>

---

### Question 10: Running Untrusted Customer Code

The platform will run customer-supplied code in pods for a notebook service. The security review requires that a kernel exploit in one of these pods must not compromise the node's kernel, while ordinary platform workloads keep the standard runtime. The gVisor runtime (handler `runsc`) is installed on a dedicated, tainted node pool.

**Which design meets the requirement?**

- **A.** Enforce the `restricted` Pod Security Standard on every namespace that runs the notebook pods
- **B.** Apply the `RuntimeDefault` seccomp profile and drop all capabilities in each notebook pod
- **C.** Create a RuntimeClass for the `runsc` handler and set its `runtimeClassName` on notebook pods
- **D.** Give each customer a namespace with default-deny NetworkPolicies and its own ResourceQuota

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A RuntimeClass maps pods to a different container runtime handler. gVisor's `runsc` implements the Linux system call interface in a user-space kernel, so code in the pod never calls the host kernel directly. The RuntimeClass's `scheduling` section keeps these pods on the sandbox node pool, and an admission policy can require `runtimeClassName: gvisor` in the notebook namespaces.

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
scheduling:
  nodeSelector:
    sandbox: gvisor
  tolerations:
    - key: sandbox
      operator: Equal
      value: gvisor
      effect: NoSchedule
```

#### Distractor Analysis
- **Why A is incorrect**: The restricted profile removes privileges, but the pods still share the host kernel, so a kernel exploit still reaches it.
- **Why B is incorrect**: Seccomp and dropped capabilities shrink the attack surface, but the allowed system calls still run on the host kernel.
- **Why D is incorrect**: Network and quota isolation do not separate the kernel at all.
</details>

---
