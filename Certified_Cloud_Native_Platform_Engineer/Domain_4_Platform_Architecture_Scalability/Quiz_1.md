# Domain 4 — Quiz 1: Platform Architecture and Infrastructure — Multi-Tenancy and Scaling

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A Tenant That Needs Its Own CRDs

A data-science tenant on a shared production cluster wants to install operators that bring their own CRDs, including an older version of a streaming operator whose CRDs conflict with the version the platform already runs. They expect a cluster-admin-like experience for their own resources. The platform team refuses to grant any cluster-scoped permissions on the host cluster and will not provision additional clusters for cost reasons.

**Which tenancy model meets these constraints?**

- **A.** A dedicated namespace with an admin RoleBinding, plus a ResourceQuota and a default-deny NetworkPolicy
- **B.** A virtual cluster (vCluster) in a host namespace, giving the tenant its own API server and CRD set
- **C.** A dedicated node pool with taints and tolerations so tenant workloads never share nodes with others
- **D.** A Cluster API workload cluster per tenant from a ClusterClass with the tenant's add-ons preinstalled

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
A virtual cluster runs a separate control plane (API server and data store) inside a namespace of the host cluster. The tenant is cluster-admin of the virtual cluster and can install any CRDs there, including versions that conflict with the host's, while a syncer runs the resulting pods in the host namespace under the host's quotas and policies. No host-level cluster permissions and no new clusters are required.

#### Distractor Analysis
- **Why A is incorrect**: CRDs are cluster-scoped, so a namespace admin cannot install them, and the conflicting CRD version would clash with the platform's existing definitions.
- **Why C is incorrect**: Node isolation separates compute only; the tenant still shares the host API server and its CRDs.
- **Why D is incorrect**: A workload cluster per tenant is exactly the additional-cluster cost the platform team refuses.
</details>

---

### Question 2: Scaling Fast Up and Slowly Down

The `search` Deployment uses an `autoscaling/v2` HorizontalPodAutoscaler targeting 70% CPU utilisation. Traffic bursts double within a minute; after each burst the HPA removes replicas so quickly that the next burst hits cold pods. The team wants, for this workload only, scale-up that may double the replica count every 15 seconds, and scale-down that starts only after the lower recommendation has held for 5 minutes and then removes at most 10% of pods per minute.

**Which `spec.behavior` configuration implements this?**

- **A.** `scaleUp` policy `Percent: 100` per 15s; `scaleDown` with `selectPolicy: Disabled` so it never shrinks
- **B.** Default `behavior`, plus the controller flag `--horizontal-pod-autoscaler-downscale-stabilization=5m`
- **C.** `scaleUp` policy `Percent: 100` per 15s; `scaleDown` window `300` seconds and policy `Percent: 10` per 60s
- **D.** `scaleUp` window of `300` seconds; `scaleDown` policies `Percent: 10` per 60s and also `Percent: 100` per 15s

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A scale-up policy of type `Percent` with value 100 and `periodSeconds: 15` allows doubling every 15 seconds. On scale-down, `stabilizationWindowSeconds: 300` makes the HPA use the highest recommendation of the last 5 minutes, so it only shrinks after load has stayed low, and a `Percent: 10` policy with `periodSeconds: 60` caps removal at 10% of pods per minute. All of it lives in this HPA's `behavior`, so it applies to this workload only.

#### Distractor Analysis
- **Why A is incorrect**: `selectPolicy: Disabled` turns scale-down off completely, so the workload never shrinks after bursts.
- **Why B is incorrect**: The controller flag applies to every HPA in the cluster, and it sets no 10%-per-minute rate limit.
- **Why D is incorrect**: The stabilisation window is on scale-up, delaying it by 5 minutes, and with the default `Max` select policy the 100% scale-down policy wins, so pods are removed quickly.
</details>

---

### Question 3: Right-Sizing Memory Without Fighting the HPA

The `catalog` Deployment is scaled by an HPA on 60% CPU utilisation. OpenCost shows that its memory requests are far too large: each pod requests 4Gi while p95 usage is about 900Mi. The team wants memory requests right-sized automatically, without creating a feedback loop with the CPU-based HPA.

**Which configuration achieves this?**

- **A.** A VPA with `controlledResources: ["memory"]` and `updateMode: "Recreate"`, leaving CPU to the HPA
- **B.** A VPA controlling both CPU and memory in `updateMode: "Recreate"`, running next to the existing CPU HPA
- **C.** A VPA in `updateMode: "Off"`, so recommendations appear in its status for a weekly manual review
- **D.** An HPA switched to memory utilisation, plus a VPA that controls only the CPU requests instead

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The HPA computes CPU utilisation relative to CPU requests, so a VPA must not change CPU requests on the same workload. Restricting the VPA's `resourcePolicy.containerPolicies[].controlledResources` to memory lets it apply memory recommendations (by recreating pods in `Recreate` mode) while the HPA keeps sole control of replica count based on CPU, so the two never act on the same signal.

#### Distractor Analysis
- **Why B is incorrect**: When the VPA changes CPU requests, the HPA's utilisation figure moves with them, and the two controllers chase each other.
- **Why C is incorrect**: `Off` only publishes recommendations; nothing is right-sized automatically.
- **Why D is incorrect**: The VPA would no longer manage memory, so the oversized memory requests remain, and memory-based HPA scaling reacts poorly because memory usage rarely falls after scale-out.
</details>

---

### Question 4: An HTTPRoute Rejected by a Shared Gateway

The Gateway `public-gw` in namespace `infra` has an `https` listener on port 443 with `allowedRoutes.namespaces.from: Same`. The `shop` team creates an HTTPRoute in namespace `shop` with `parentRefs: [{name: public-gw, namespace: infra, sectionName: https}]`, and its status shows `Accepted: False` with reason `NotAllowedByListeners`. The platform team wants only namespaces labelled `gateway-access: public` to be able to attach routes.

**Which change meets this requirement?**

- **A.** Create a ReferenceGrant in `infra` that allows HTTPRoutes from `shop` to reference the Gateway
- **B.** Remove `sectionName` from the parentRef so the route can attach to any listener on the Gateway
- **C.** Move the HTTPRoute into `infra` and point its `backendRefs` at the Service in namespace `shop`
- **D.** Set the listener to `from: Selector` with a selector for `gateway-access: public`, then label `shop`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Route attachment is controlled by the Gateway owner through each listener's `allowedRoutes`. Changing the listener to `namespaces.from: Selector` with `selector.matchLabels: {gateway-access: public}` admits routes from every namespace carrying that label and nothing else, and labelling `shop` lets its HTTPRoute attach. This keeps the platform team in control of which namespaces may use the shared Gateway.

#### Distractor Analysis
- **Why A is incorrect**: ReferenceGrant authorises cross-namespace references to backends and Secrets; it does not authorise a route to attach to a Gateway, which is governed only by `allowedRoutes`.
- **Why B is incorrect**: Every listener on the Gateway still allows only `Same`, so the route remains rejected.
- **Why C is incorrect**: The route would belong to the platform namespace, the cross-namespace backend would need a ReferenceGrant in `shop`, and the label-based policy would still not exist.
</details>

---

### Question 5: A Pending Pod Bound to the Wrong Zone

The StatefulSet `ledger-db` has 3 replicas that must spread across zones `a`, `b` and `c`. Its StorageClass `zonal-ssd` uses a CSI driver for zonal block disks with `volumeBindingMode: Immediate`. Pod `ledger-db-2` stays Pending with `0/9 nodes are available: 3 node(s) had volume node affinity conflict, 6 node(s) didn't match pod topology spread constraints`. Its PVC was provisioned in zone `a` before the pod was scheduled.

**Which change prevents this while keeping the replicas spread across zones?**

- **A.** Set `allowVolumeExpansion: true` on the StorageClass so the claim can be resized in another zone
- **B.** Set `reclaimPolicy: Retain` so the volume survives and can be rebound when the pod changes zone
- **C.** Restrict the StorageClass with `allowedTopologies` to zone `a` so every new volume lands in one zone
- **D.** Recreate `zonal-ssd` with `volumeBindingMode: WaitForFirstConsumer`, then recreate the pending PVC

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
With `Immediate` binding, the volume is provisioned before the scheduler has chosen a node, so it can land in a zone that the pod's spread constraints cannot use. `WaitForFirstConsumer` delays provisioning until a pod using the claim is scheduled, and the provisioner then creates the disk in that node's zone. Because `volumeBindingMode` is immutable, the StorageClass is recreated with the same name, and the empty claim for the new replica is recreated so it is provisioned in the right zone.

#### Distractor Analysis
- **Why A is incorrect**: Volume expansion only changes the size of a volume; it never moves it to another zone.
- **Why B is incorrect**: The reclaim policy only governs what happens when a claim is deleted; a zonal disk still cannot be attached in another zone.
- **Why C is incorrect**: Forcing every volume into zone `a` would force every replica into zone `a`, which breaks the requirement to spread across zones.
</details>

---

### Question 6: A Vendor Chart Blocked by a New Quota

The platform applied a ResourceQuota `team-a-compute` to namespace `team-a` with `requests.cpu: "20"`, `requests.memory: 64Gi` and `limits.memory: 96Gi`. The next deployment of a vendor Helm chart, which sets no resources and cannot be modified, fails with `pods "vendor-agent-5c7d9" is forbidden: failed quota: team-a-compute: must specify limits.memory for: agent; requests.cpu for: agent; requests.memory for: agent`. The quota must keep applying to every pod in the namespace.

**Which change lets the chart deploy unchanged?**

- **A.** Add `scopes: ["NotBestEffort"]` to the quota so that pods without any requests are no longer evaluated
- **B.** Add a LimitRange with `defaultRequest` and `default` values so containers receive them on admission
- **C.** Raise the quota's hard limits to cover the vendor chart's expected usage with headroom for growth
- **D.** Create a PriorityClass for the vendor pods so quota admission treats them as system workloads

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
When a quota tracks a compute resource, every new pod must declare that resource or it is rejected. A LimitRange in the namespace makes its admission plugin inject `defaultRequest` (requests) and `default` (limits) into containers that omit them, before the quota check runs, so the vendor pods arrive fully specified and are counted against the quota like every other pod.

#### Distractor Analysis
- **Why A is incorrect**: A scoped quota stops tracking BestEffort pods entirely, so the vendor pods would run unaccounted, which breaks the rule that the quota applies to every pod.
- **Why C is incorrect**: The rejection is about missing fields, not about exceeding the totals; larger limits produce the same error.
- **Why D is incorrect**: A PriorityClass does not exempt pods from quota; only an explicit quota scope on priority class would change which quota applies.
</details>

---

### Question 7: Disputing an OpenCost Bill

OpenCost attributes about $9,400 per month to namespace `analytics-batch`. The analytics team disputes this, because their dashboards show each pod averaging 0.6 cores of CPU. The namespace always runs 10 pods, each requesting 4 cores and 16Gi of memory. Finance asks what drives the figure and which action would reduce the allocated cost.

**Which explanation and action are correct?**

- **A.** OpenCost charges CPU and memory at their limits, so removing the limits from the pods lowers the cost
- **B.** OpenCost charges only measured usage, so the figure must come from idle node cost shared into the team
- **C.** OpenCost allocates the larger of request and usage, so lowering requests toward usage lowers the cost
- **D.** OpenCost splits node cost evenly by pod count, so running fewer, larger pods lowers the allocated cost

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
OpenCost allocates each resource at the maximum of the amount requested and the amount used, because requested capacity is reserved on the node and unavailable to anyone else. With 4 cores requested and 0.6 used, the team pays for 4 cores per pod. Right-sizing requests toward observed usage (with headroom), for example from VPA recommendations, directly lowers the allocated cost and frees capacity for bin packing.

#### Distractor Analysis
- **Why A is incorrect**: Limits do not enter the allocation; removing them changes nothing in the bill and only removes protection against noisy neighbours.
- **Why B is incorrect**: Usage-only allocation is not how OpenCost works, and idle cost is reported separately rather than explaining a request-driven figure.
- **Why D is incorrect**: Cost is not split by pod count; consolidating into fewer pods with the same total requests yields the same allocation.
</details>

---

### Question 8: Even Spread Across Three Zones

The `api` Deployment runs 9 replicas and will grow to 15. Replicas must be spread evenly across the cluster's three zones, with the counts in any two zones never differing by more than one, and the scheduler must refuse to place a replica that would break that balance.

**Which scheduling configuration meets these requirements?**

- **A.** `topologySpreadConstraints` with `maxSkew: 1` on the zone key and `whenUnsatisfiable: DoNotSchedule`
- **B.** Required `podAntiAffinity` on `topology.kubernetes.io/zone` that matches the `app: api` pod label
- **C.** Preferred `podAntiAffinity` on `topology.kubernetes.io/zone` with weight 100 for the `app: api` pods
- **D.** `nodeAffinity` requiring `topology.kubernetes.io/zone` to be one of the three zones of the cluster

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A topology spread constraint on `topology.kubernetes.io/zone` with `maxSkew: 1` keeps the difference between the most and least populated zones at most one, for any replica count, and `whenUnsatisfiable: DoNotSchedule` makes the scheduler leave a pod Pending rather than violate the balance. That gives 3-3-3 at 9 replicas and 5-5-5 at 15.

#### Distractor Analysis
- **Why B is incorrect**: Required anti-affinity per zone allows at most one matching pod per zone, so only 3 of the 9 replicas could ever be scheduled.
- **Why C is incorrect**: Preferred anti-affinity is only a scoring hint; the scheduler may still place replicas unevenly.
- **Why D is incorrect**: Node affinity only limits which zones are eligible; it does nothing to balance replicas between them.
</details>

---

### Question 9: Tenants Borrowing a Platform Priority Class

The PriorityClass `platform-critical` (value 1,000,000) is meant for ingress and DNS components in `platform-*` namespaces. A tenant set `priorityClassName: platform-critical` on its batch Jobs, which then preempted other teams' pods during a capacity crunch. Tenants must not be able to run pods with this class, platform namespaces must be unaffected, and only built-in Kubernetes mechanisms may be used.

**Which control enforces this?**

- **A.** A Role in each tenant namespace that withholds the `use` verb on the `platform-critical` PriorityClass
- **B.** Setting `preemptionPolicy: Never` on `platform-critical` so pods using it can no longer preempt others
- **C.** A ResourceQuota per tenant namespace with a `PriorityClass` scope selector and a hard limit of `pods: "0"`
- **D.** Pod Security Admission at `restricted` on tenant namespaces to reject privileged scheduling settings

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
ResourceQuota supports a `scopeSelector` with `scopeName: PriorityClass`. A quota in each tenant namespace that matches `platform-critical` with `hard: {pods: "0"}` rejects any pod using that class, while platform namespaces have no such quota. Optionally, the ResourceQuota admission plugin's `limitedResources` setting can make the class usable only in namespaces that hold a matching quota, which turns the protection into a default.

#### Distractor Analysis
- **Why A is incorrect**: Kubernetes performs no RBAC check when a pod references a PriorityClass, so there is no `use` verb to withhold.
- **Why B is incorrect**: It would also stop the real platform components from preempting, and tenant pods would still jump the scheduling queue with the high priority value.
- **Why D is incorrect**: Pod Security Standards do not evaluate `priorityClassName`, so the pods are admitted.
</details>

---

### Question 10: DNS Broken by Default-Deny Egress

Tenant namespace `team-b` received default-deny ingress and egress NetworkPolicies. Its pods now fail with `dial tcp: lookup orders.team-b.svc.cluster.local: i/o timeout`. The platform team wants to allow only what name resolution needs and nothing more.

**Which additional policy restores DNS with the least access?**

- **A.** Egress to pods labelled `k8s-app: kube-dns` in namespace `kube-system` on UDP and TCP port 53
- **B.** Egress to `0.0.0.0/0` on UDP and TCP port 53 so resolution works with resolvers on any network
- **C.** An ingress policy in `kube-system` admitting `team-b` traffic to the CoreDNS pods on UDP port 53
- **D.** Egress to pods labelled `k8s-app: kube-dns` in namespace `kube-system` on UDP port 53 only

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The blocked traffic is egress from `team-b` to the cluster DNS pods. An egress rule with a `namespaceSelector` for `kubernetes.io/metadata.name: kube-system` combined with a `podSelector` for `k8s-app: kube-dns` on port 53 over both UDP and TCP allows exactly cluster DNS. TCP is needed because resolvers retry over TCP when a UDP response is truncated.

#### Distractor Analysis
- **Why B is incorrect**: Allowing port 53 to any address lets pods query external resolvers, which opens a DNS exfiltration path and grants more than name resolution needs.
- **Why C is incorrect**: The default-deny is on egress from `team-b`; an ingress rule in `kube-system` does not lift it.
- **Why D is incorrect**: Large or truncated answers fall back to TCP, so some lookups would still fail intermittently.
</details>

---
