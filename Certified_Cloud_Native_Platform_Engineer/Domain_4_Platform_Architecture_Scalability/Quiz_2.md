# Domain 4 — Quiz 2: Platform Architecture and Infrastructure — Compute, Storage and Cost Optimization

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Consolidation Only Outside Trading Hours

The Karpenter NodePool `general` (API `karpenter.sh/v1`) uses `consolidationPolicy: WhenEmptyOrUnderutilized`, which cuts compute cost by about 30%. Node replacements during trading hours (09:00–17:00 UTC, Monday to Friday) cause latency spikes. The platform team wants no voluntary node disruption during trading hours, and at most 10% of the nodes disrupted at a time outside them.

**Which NodePool change meets both requirements?**

- **A.** Set `consolidationPolicy: WhenEmpty`, so that only empty nodes are removed during trading hours
- **B.** Set `consolidateAfter: 8h`, so nodes are consolidated only after the trading hours have ended
- **C.** Add a PodDisruptionBudget with `maxUnavailable: 0` to every workload so that evictions are blocked
- **D.** Add a budget `nodes: "0"` with `schedule: "0 9 * * mon-fri"` and `duration: 8h`, next to `nodes: "10%"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`spec.disruption.budgets` accepts several budgets, and Karpenter applies the most restrictive one that is active. The scheduled budget (`schedule` is a cron expression evaluated in UTC, active for `duration: 8h`) allows zero disrupted nodes from 09:00 to 17:00 on weekdays. Outside that window only the `nodes: "10%"` budget is active, so consolidation continues at night and at weekends at a controlled rate. Budgets without `reasons` apply to every voluntary disruption reason (`Empty`, `Drifted` and `Underutilized`).

#### Distractor Analysis
- **Why A is incorrect**: The policy applies at all hours, so underutilised nodes would never be consolidated, losing most of the savings at night too.
- **Why B is incorrect**: `consolidateAfter` is a quiet period after pods are added to or removed from a node, not a time-of-day window.
- **Why C is incorrect**: A zero-disruption PDB blocks evictions around the clock, which stops night-time consolidation and also blocks node drains and upgrades.
</details>

---

### Question 2: Publishing a Legacy Service Under a Prefix

The legacy `billing` service serves its API at `/invoices/...`. The platform team publishes it on the shared Gateway under `/billing`, using an HTTPRoute rule that matches `PathPrefix` `/billing`. A client request for `/billing/invoices/42` must reach the backend as `/invoices/42`, clients must not receive a redirect, and every other path under `/billing` must keep its remainder.

**Which HTTPRoute filter on that rule does this?**

- **A.** A `URLRewrite` filter with `path.type: ReplacePrefixMatch` and `replacePrefixMatch: /`
- **B.** A `URLRewrite` filter with `path.type: ReplaceFullPath` and `replaceFullPath: /invoices`
- **C.** A `RequestRedirect` filter with `path.type: ReplacePrefixMatch` and `replacePrefixMatch: /`
- **D.** A `RequestHeaderModifier` filter that sets `X-Forwarded-Prefix: /billing` on each request

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`URLRewrite` changes the request before it is forwarded to the backend, invisibly to the client. `ReplacePrefixMatch` replaces only the part of the path matched by the rule's `PathPrefix` match, so `/billing/invoices/42` becomes `/invoices/42` and every other path under `/billing` keeps its remainder. `ReplacePrefixMatch` is valid only on rules with a `PathPrefix` match, which this rule has.

#### Distractor Analysis
- **Why B is incorrect**: `ReplaceFullPath` replaces the entire path, so every request, including `/billing/invoices/42`, reaches the backend as `/invoices`.
- **Why C is incorrect**: `RequestRedirect` returns a 3xx response to the client, which then requests `/invoices/42`, a path the `/billing` rule does not match.
- **Why D is incorrect**: A header does not change the path; the backend still receives `/billing/invoices/42`.
</details>

---

### Question 3: A Request Rejected by a Default Limit

Namespace `team-c` has a LimitRange of type `Container` with `default.memory: 512Mi` and `defaultRequest.memory: 256Mi`, and no `max`. A team's new Deployment sets `requests.memory: 1Gi` and no memory limit for its `indexer` container. The ReplicaSet reports: `Pod "indexer-6b8c9" is invalid: spec.containers[0].resources.requests: Invalid value: "1Gi": must be less than or equal to memory limit of 512Mi`.

**What causes the rejection, and how does the team fix it without changing the LimitRange?**

- **A.** The namespace memory quota is exhausted; the team must free 1Gi of requests before deploying
- **B.** The 512Mi default limit was injected because none was set; declare a limit of at least 1Gi
- **C.** The 256Mi `defaultRequest` replaced the 1Gi request; remove the request so the default applies
- **D.** The 512Mi value acts as a namespace maximum; lower the request to 512Mi or less to be admitted

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The LimitRanger admission plugin fills in only the fields a container omits. The container declared a request but no limit, so the 512Mi `default` limit was injected, producing a container whose request (1Gi) exceeds its limit (512Mi), which pod validation rejects. Declaring an explicit memory limit of 1Gi or more stops the default from being injected, and the pod is admitted with the request the team needs.

#### Distractor Analysis
- **Why A is incorrect**: A quota failure reads `exceeded quota`; this is a validation error comparing the request with the limit.
- **Why C is incorrect**: `defaultRequest` is applied only when a request is omitted, and removing the request would leave the indexer with 256Mi instead of the 1Gi it needs.
- **Why D is incorrect**: No `max` is set; the 512Mi is a default limit, and capping the request at 512Mi would starve the indexer instead of fixing the missing limit.
</details>

---

### Question 4: More CPU Without a Restart

The StatefulSet pod `matching-engine-0` is Burstable, with requests `cpu: 1`, limits `cpu: 2` and `resizePolicy` left at its defaults. It holds an order book that takes 25 minutes to rebuild after a restart. During a market event it needs requests `cpu: 3` and limits `cpu: 4` immediately, and the container must not restart. The cluster runs Kubernetes v1.37.

**Which action applies the new CPU values to the running pod?**

- **A.** Run `kubectl set resources statefulset/matching-engine` with the new CPU requests and limits
- **B.** Run `kubectl patch pod matching-engine-0` with the new CPU values written directly into `spec`
- **C.** Run `kubectl patch pod matching-engine-0 --subresource resize` with the new CPU values
- **D.** Raise the values in the StatefulSet template, then delete the pod so it is recreated at once

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
In-place pod resize changes container resources through the pod's `resize` subresource. CPU's default `resizePolicy` is `NotRequired`, so the kubelet updates the container's cgroup limits without restarting it, and `status.containerStatuses[].resources` shows the applied values (progress appears in the `PodResizePending` and `PodResizeInProgress` conditions). The pod stays Burstable, so the QoS class does not change. The team should also update the StatefulSet template afterwards, or the next rollout recreates the pod with the old values.

#### Distractor Analysis
- **Why A is incorrect**: Changing the pod template starts a rolling update that recreates the pod and forces the 25-minute rebuild.
- **Why B is incorrect**: Container resources can be changed only through the `resize` subresource; a plain update of the pod `spec` is rejected.
- **Why D is incorrect**: Deleting the pod restarts the container by definition.
</details>

---

### Question 5: Tenants Copying the GPU Toleration

GPU nodes carry the taint `nvidia.com/gpu=present:NoSchedule`, and the ML team's pods use a matching toleration plus required node affinity on `node-pool: gpu`. The `etl` team copied the toleration and node affinity into its CPU-only batch Jobs, which now fill the expensive GPU nodes with pods that request no GPUs. Only namespaces labelled `team: ml` may tolerate the GPU taint, using built-in Kubernetes features only.

**Which control enforces this?**

- **A.** A ValidatingAdmissionPolicy and binding rejecting pods that tolerate `nvidia.com/gpu` outside `team: ml`
- **B.** A ResourceQuota of `requests.nvidia.com/gpu: "0"` in every namespace that is not labelled `team: ml`
- **C.** Changing the taint effect to `NoExecute` so that pods from other teams are evicted from GPU nodes
- **D.** A ClusterRole that withholds permission to set tolerations from every subject outside the ML team

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A ValidatingAdmissionPolicy evaluates pod fields with CEL at admission. A policy on pod `CREATE`, bound with a `namespaceSelector` for namespaces whose `team` label is not `ml`, can reject any pod whose `spec.tolerations` contains the `nvidia.com/gpu` key. It should also reject tolerations with an empty key and `operator: Exists`, which tolerate every taint. The `etl` Jobs then cannot create pods that tolerate the GPU taint.

#### Distractor Analysis
- **Why B is incorrect**: The `etl` pods request no GPUs, so a GPU quota of zero does not affect them.
- **Why C is incorrect**: `NoExecute` evicts only pods without a matching toleration, and the `etl` pods carry the copied toleration.
- **Why D is incorrect**: RBAC authorises verbs on resources, not individual pod fields, so it cannot allow pods while forbidding tolerations.
</details>

---

### Question 6: Growing a Database Volume Online

The claim `data-postgres-0` (100Gi) is 92% full. Its StorageClass has `allowVolumeExpansion: true`, and the CSI driver supports online expansion. The team needs 200Gi without stopping Postgres.

**Which action expands the volume?**

- **A.** Raise `spec.capacity.storage` on the bound PersistentVolume to 200Gi and wait for the resize
- **B.** Snapshot the volume, restore it into a new 200Gi claim, and repoint the pod to the new claim
- **C.** Set `persistentVolumeReclaimPolicy: Retain`, delete the claim, then rebind it at 200Gi
- **D.** Raise `spec.resources.requests.storage` on the claim `data-postgres-0` to 200Gi and apply it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Expansion is requested on the claim. When its storage request grows and the StorageClass allows expansion, the CSI external-resizer calls the driver to grow the volume, and the kubelet then grows the filesystem while it stays mounted, because the driver supports online expansion. The new size appears in the claim's `status.capacity`. The StatefulSet's claim template affects only claims created later.

#### Distractor Analysis
- **Why A is incorrect**: Editing the PersistentVolume object only changes its recorded capacity; it does not trigger a resize of the disk.
- **Why B is incorrect**: Repointing the pod means stopping Postgres, and the StatefulSet would still look for the claim named `data-postgres-0`.
- **Why C is incorrect**: Deleting the claim requires stopping its pod, and a claim requesting 200Gi cannot bind to a 100Gi volume.
</details>

---

### Question 7: Spare Capacity for Flash Sales

Flash sales triple traffic within 60 seconds. The HPAs react quickly, but new pods stay Pending for about 4 minutes while the cluster autoscaler adds nodes. The platform team wants about two nodes of spare capacity that any workload can claim instantly, refilled automatically after use, without raising each team's replica counts.

**Which design provides this?**

- **A.** Set the autoscaler's `--scale-down-unneeded-time` to 2h so that empty nodes linger after each sale
- **B.** Run placeholder pods with a PriorityClass of value 1000 and with `preemptionPolicy: Never`
- **C.** Run placeholder pause pods with a PriorityClass of value -5 so real pods preempt them on demand
- **D.** Raise `minReplicas` on each HPA to its peak value so the capacity is reserved before sales

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Placeholder (balloon) pods run `pause` containers whose requests add up to about two nodes. Because their priority is below the default of 0, the scheduler preempts them as soon as real pods are Pending, so real pods start in seconds. The evicted placeholders become Pending themselves and trigger a scale-up, which refills the buffer. Their priority must stay at or above the autoscaler's `--expendable-pods-priority-cutoff` (default -10), or the placeholders no longer trigger scale-ups.

#### Distractor Analysis
- **Why A is incorrect**: Lingering nodes exist only after a sale and are not guaranteed to be there when the next one starts.
- **Why B is incorrect**: Workloads at priority 0 cannot preempt pods at priority 1000; `preemptionPolicy: Never` only stops the placeholders from preempting others.
- **Why D is incorrect**: It raises every team's replica counts, which the platform team ruled out.
</details>

---

### Question 8: A Job That Never Completes

A nightly Job's pod runs a `report` container and a `log-shipper` container. Since `log-shipper` was added, `report` exits with code 0 after 10 minutes, but the Job never completes because `log-shipper` keeps running. Neither image nor entrypoint may change, and logs must be shipped for the whole run, including its start.

**Which change makes the Job complete?**

- **A.** Set `activeDeadlineSeconds: 900` on the Job, so the pod is stopped once the report is done
- **B.** Move `log-shipper` to `initContainers` with `restartPolicy: Always` as a native sidecar
- **C.** Set `shareProcessNamespace: true` so `report` can stop `log-shipper` when it finishes
- **D.** Move `log-shipper` to `initContainers` with no restart policy, so it runs ahead of `report`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
An init container with `restartPolicy: Always` is a native sidecar. It starts before the regular containers, keeps running alongside them without blocking pod startup, and does not count towards pod completion. Once `report` exits, the kubelet terminates the sidecar, the pod succeeds and the Job completes. Because the sidecar starts first, logs are shipped from the start of the run.

#### Distractor Analysis
- **Why A is incorrect**: Reaching the deadline marks the Job as failed with reason `DeadlineExceeded`, even though the report succeeded.
- **Why C is incorrect**: A shared process namespace only makes stopping possible; `report`'s entrypoint would have to be changed to kill the shipper.
- **Why D is incorrect**: A regular init container must exit before `report` starts, so a long-running shipper blocks the pod forever.
</details>

---

### Question 9: A LoadBalancer Blocked by a Node Port Quota

Tenant namespaces have a ResourceQuota `svc-limits` with `services.loadbalancers: "1"` and `services.nodeports: "0"`, because NodePort Services are banned. The cloud load balancer targets pod IPs directly. A tenant's first LoadBalancer Service, with ports 80 and 443, is rejected: `services "web" is forbidden: exceeded quota: svc-limits, requested: services.nodeports=2, used: services.nodeports=0, limited: services.nodeports=0`.

**Which change lets the tenant create the Service while the quota stays unchanged?**

- **A.** Set `loadBalancerClass` on the Service, so that the cloud controller provisions it without node ports
- **B.** Split the Service into two Services with a single port each, so each stays within the quota
- **C.** Set `externalTrafficPolicy: Local` on the Service, so traffic reaches pods without node ports
- **D.** Set `allocateLoadBalancerNodePorts: false`, since a LoadBalancer counts its node ports by default

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
By default, a LoadBalancer Service allocates a node port for each of its ports, and the quota counts them against `services.nodeports`. With `spec.allocateLoadBalancerNodePorts: false`, no node ports are allocated, so only explicitly set `nodePort` values would count. The Service then uses one of the namespace's one LoadBalancer and zero node ports. This is safe here because the load balancer sends traffic to pod IPs and never needs node ports.

#### Distractor Analysis
- **Why A is incorrect**: `loadBalancerClass` selects which controller implements the Service; node ports are still allocated and counted.
- **Why B is incorrect**: Each single-port Service still requests one node port against a limit of zero, and the second one would also exceed `services.loadbalancers: "1"`.
- **Why C is incorrect**: `Local` changes how nodes forward traffic but still allocates node ports, plus a health-check node port.
</details>

---

### Question 10: Losing the Client IP

The `edge-api` LoadBalancer Service fronts a rate limiter that keys on the client's source IP. The cloud load balancer forwards to node ports, and the pods see node IPs as the source, so clients share rate-limit buckets. The team needs the real client IP at the pod, and accepts that only nodes running `edge-api` pods will receive traffic.

**Which Service setting achieves this?**

- **A.** `internalTrafficPolicy: Local`, so each node delivers traffic only to endpoints on that node
- **B.** `externalTrafficPolicy: Local`, so nodes forward only to local pods without SNAT to node IPs
- **C.** `sessionAffinity: ClientIP`, so that every client is pinned to a single pod by its source IP
- **D.** `trafficDistribution: PreferClose`, so that traffic is kept on endpoints close to the client

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
With the default `externalTrafficPolicy: Cluster`, a node may forward traffic to a pod on another node and source-NATs it to its own IP, so the client address is lost. With `Local`, nodes deliver external traffic only to local endpoints and skip the SNAT, preserving the client IP. Nodes without an `edge-api` pod fail the load balancer's health check on the allocated `healthCheckNodePort` and stop receiving traffic, which the team has accepted.

#### Distractor Analysis
- **Why A is incorrect**: `internalTrafficPolicy` applies only to traffic from inside the cluster, not to traffic arriving from the load balancer.
- **Why C is incorrect**: Affinity only chooses which pod a client reaches; the pod still sees the node's address after SNAT.
- **Why D is incorrect**: It only prefers endpoints in the same zone; traffic is still source-NATed, so the client IP is still lost.
</details>

---
