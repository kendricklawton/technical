# Domain 2 — Quiz 2: Scheduling, Taints & Tolerations, Node/Pod Affinity, PriorityClass & PDB

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 15% (Workloads & Scheduling)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Dedicating nodes to one workload

Nodes `gpu-01` and `gpu-02` are labeled `accelerator=nvidia-l4` and tainted `dedicated=ml:NoSchedule`. Deployment `trainer` (4 replicas) has a matching toleration, yet two replicas landed on general-purpose nodes. Requirement: `trainer` Pods may run **only** on the GPU nodes, and other workloads must stay off the GPU nodes.

**Which change meets both parts of the requirement?**

- **A.** Change the taint effect to `NoExecute`, so that Pods tolerating the taint are pulled onto the tainted GPU nodes
- **B.** Keep the taint and toleration, and add required node affinity (or a `nodeSelector`) for `accelerator=nvidia-l4`
- **C.** Replace the toleration with required node affinity for `accelerator=nvidia-l4`, so the selector alone places Pods
- **D.** Taint every general-purpose node with `dedicated=general:NoSchedule` so that `trainer` Pods are repelled from them

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does each mechanism do? A **taint** repels Pods that lack a matching toleration — it keeps *others* off the GPU nodes. A **toleration** merely *permits* `trainer` to land there; it never attracts it. **Node affinity / `nodeSelector`** restricts `trainer` to nodes with the label. Dedicating nodes needs both halves: taint + toleration (others out) and affinity (this workload in).

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: accelerator
          operator: In
          values: ["nvidia-l4"]
```

#### Distractor Analysis
- **Why A is incorrect**: `NoExecute` additionally evicts non-tolerating Pods already on the node; it still attracts nothing, so replicas keep landing elsewhere.
- **Why C is incorrect**: Without the toleration, the `dedicated=ml:NoSchedule` taint repels `trainer` from the only nodes its affinity allows, so the Pods stay `Pending`.
- **Why D is incorrect**: Every other workload lacks that toleration too, so it would be repelled from the general-purpose nodes — breaking the rest of the cluster.
</details>

---

### Question 2: Applying a NoExecute taint to a busy node

Node `worker-02` runs four Pods:

- `node-agent` — DaemonSet Pod whose template tolerates every taint (`operator: Exists`, no key)
- `api-1` and `api-2` — no tolerations
- `batch-7` — toleration `{key: maintenance, operator: Exists, effect: NoExecute, tolerationSeconds: 600}`

An administrator runs `kubectl taint nodes worker-02 maintenance=true:NoExecute`.

**What happens to these Pods?**

- **A.** All four Pods are evicted at once, because a `NoExecute` taint ignores tolerations on Pods that are already running
- **B.** Nothing happens to running Pods; `NoExecute`, like `NoSchedule`, only blocks new Pods from scheduling onto the node
- **C.** `api-1` and `api-2` are evicted after the default 300 seconds, `batch-7` after 600 seconds, and `node-agent` keeps running
- **D.** `api-1` and `api-2` are evicted immediately, `batch-7` is evicted after 600 seconds, and `node-agent` keeps running

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does `NoExecute` treat Pods that are *already running*? Pods without a matching toleration are evicted **immediately**; Pods whose toleration sets `tolerationSeconds` stay bound for that long and are then evicted; Pods that tolerate the taint without a time limit stay indefinitely. `node-agent`'s bare `operator: Exists` toleration matches every taint.

#### Distractor Analysis
- **Why A is incorrect**: Tolerations are honored for running Pods; `node-agent` tolerates the taint and stays.
- **Why B is incorrect**: That describes `NoSchedule`; `NoExecute` also evicts running Pods that do not tolerate it.
- **Why C is incorrect**: The 300-second default comes from tolerations that admission adds automatically for the `not-ready` and `unreachable` taints only; Pods without any toleration for `maintenance` leave immediately.
</details>

---

### Question 3: Evaluating node affinity terms

A Pod has this required node affinity:

```yaml
nodeSelectorTerms:
- matchExpressions:
  - key: topology.kubernetes.io/zone
    operator: In
    values: ["zone-a"]
  - key: disktype
    operator: In
    values: ["ssd"]
- matchExpressions:
  - key: gpu
    operator: Exists
```

Node labels: `n1` (zone-a, disktype=ssd) · `n2` (zone-a, disktype=hdd) · `n3` (zone-b, disktype=ssd, gpu=l4) · `n4` (zone-b, disktype=hdd).

**Which nodes are eligible for this Pod?**

- **A.** `n1` and `n3` — the terms are ORed, and the expressions inside one term are ANDed
- **B.** `n1` only — the first term that matches any node wins, and later terms are fallbacks
- **C.** `n1`, `n2`, and `n3` — expressions inside a term are ORed, and the terms are ORed
- **D.** `n3` only — expressions inside a term are ORed, and both terms must match a node

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does the scheduler combine the pieces? A node satisfies the rule if it matches **any one** `nodeSelectorTerm` (OR), and it matches a term only if it satisfies **every** `matchExpression` in that term (AND). `n1` matches term 1 (zone-a AND ssd); `n3` matches term 2 (has `gpu`). `n2` fails term 1 on `disktype`, and `n4` matches neither term.

#### Distractor Analysis
- **Why B is incorrect**: Terms are not ordered fallbacks; they are evaluated together as a logical OR, so `n3` is eligible too.
- **Why C is incorrect**: Expressions inside one term are ANDed, so `n2` (hdd) does not satisfy term 1.
- **Why D is incorrect**: It inverts both rules; terms are ORed, so a node never needs to match both terms.
</details>

---

### Question 4: Hard anti-affinity with more replicas than nodes

A cluster has three worker nodes (all in one zone); the control plane must not run workloads. Deployment `redis-cluster` was scaled to **4** replicas with this rule, and the fourth Pod is `Pending`:

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: redis-cluster
      topologyKey: kubernetes.io/hostname
```

**Which change runs all four replicas while guaranteeing no worker ever has more than one replica more than another?**

- **A.** Keep the rule but change `topologyKey` to `topology.kubernetes.io/zone`, which is coarser and lets replicas share a node
- **B.** Keep the rule and add a toleration for `node-role.kubernetes.io/control-plane` so the fourth replica uses that node
- **C.** Replace the rule with `topologySpreadConstraints` on `kubernetes.io/hostname`, `maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule`
- **D.** Replace the rule with `preferredDuringSchedulingIgnoredDuringExecution` anti-affinity on `kubernetes.io/hostname`, weight 100

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why is the fourth Pod stuck? Required anti-affinity on `kubernetes.io/hostname` allows at most one replica per node, and there are only three workers. A topology spread constraint instead bounds the **difference** between domains: with `maxSkew: 1` and `DoNotSchedule`, a 2/1/1 placement is allowed, but 3/1/0 is never produced — a hard guarantee of even spreading that still fits all four replicas.

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: kubernetes.io/hostname
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: redis-cluster
```

#### Distractor Analysis
- **Why A is incorrect**: All workers share one zone, so zone-level anti-affinity allows only **one** replica in the entire cluster.
- **Why B is incorrect**: The control plane must not run workloads, so tolerating its taint violates the requirement.
- **Why D is incorrect**: Preferred anti-affinity is only a scoring hint; all four replicas run, but nothing guarantees the even 2/1/1 distribution.
</details>

---

### Question 5: A spread constraint that does nothing

Six nodes are labeled `topology.kubernetes.io/zone` (three in `zone-a`, three in `zone-b`). Deployment `web` has 6 replicas whose Pods are labeled `app: web`, and this constraint:

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: web-frontend
```

All six replicas ended up on `zone-a` nodes, and the scheduler reported no constraint violations.

**Which change makes the constraint actually spread the replicas across zones?**

- **A.** Change `whenUnsatisfiable` to `ScheduleAnyway`, so the scheduler starts scoring zones instead of only filtering them
- **B.** Change the constraint's `labelSelector` to `app: web`, because skew is computed only over Pods the selector matches
- **C.** Set `maxSkew: 0`, so that even a single additional replica in one zone is treated as a violation of the constraint
- **D.** Change `topologyKey` to `kubernetes.io/hostname`, because zone labels are only honored when a cloud provider is set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does the scheduler count when it computes skew? Only existing Pods that match the constraint's `labelSelector`. No Pod is labeled `app: web-frontend`, so every zone always counts 0 matching Pods, the skew is always 0, and the constraint never restricts placement. Matching the Pods' real labels (or adding `matchLabelKeys: ["pod-template-hash"]` alongside the correct selector) makes the 3/3 split enforceable.

#### Distractor Analysis
- **Why A is incorrect**: It weakens the constraint into a soft preference while still counting zero matching Pods, so nothing changes.
- **Why C is incorrect**: `maxSkew` must be greater than zero; the API server rejects the update.
- **Why D is incorrect**: Topology keys are ordinary node labels and need no cloud provider; per-node spreading would not deliver zone spreading either.
</details>

---

### Question 6: Placing a Pod while the scheduler is down

On a single-control-plane cluster, kube-scheduler is crash-looping because of a broken manifest. Before fixing it, you must urgently start a diagnostic Pod on `worker-01`.

**Which Pod spec gets the Pod running on `worker-01` while the scheduler is unavailable?**

- **A.** Add `nodeSelector: {kubernetes.io/hostname: worker-01}` so that the Pod can only match that one node
- **B.** Add required node affinity on `kubernetes.io/hostname` with the value `worker-01` to the spec
- **C.** Add `priorityClassName: system-node-critical`, so the kubelet admits it without any scheduling
- **D.** Set `spec.nodeName: worker-01`, binding the Pod to the node when it is created by the API server

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who normally sets `spec.nodeName`? The scheduler — that *is* the binding. If you set it yourself at creation, the Pod is already bound: the scheduler never sees it, and the kubelet on `worker-01` notices a Pod assigned to it and starts the containers (after its own admission checks, such as resource fit).

```bash
kubectl run diag --image=busybox:stable --restart=Never --overrides='{"spec":{"nodeName":"worker-01"}}' -- sleep 3600
```

#### Distractor Analysis
- **Why A is incorrect**: A `nodeSelector` is a scheduling constraint; without a running scheduler the Pod stays `Pending` with no `nodeName`.
- **Why B is incorrect**: Node affinity is likewise evaluated only by the scheduler, so the Pod remains unbound.
- **Why C is incorrect**: Priority affects queue order and preemption inside the scheduler; it does not bind Pods to nodes.
</details>

---

### Question 7: Tolerating every value of one taint key

FPGA nodes carry taints such as `special-hardware=fpga-v1:NoSchedule` and `special-hardware=fpga-v2:NoSchedule`, and new values will be added later. Deployment `fpga-runner` must tolerate **any** value of `special-hardware` with effect `NoSchedule`, and nothing else.

**Which toleration meets the requirement?**

- **A.** `{key: special-hardware, operator: Equal, value: "*", effect: NoSchedule}`
- **B.** `{key: "", operator: Exists, effect: NoSchedule}` on the runner's Pod template
- **C.** `{key: special-hardware, operator: Exists, effect: NoSchedule}`
- **D.** `{key: special-hardware, operator: In, values: [fpga-v1, fpga-v2]}`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do tolerations match values? There are only two operators: `Equal` (key, value, and effect must match) and `Exists` (key and effect must match; `value` must be omitted). `Exists` with the key and effect matches every current and future value of `special-hardware` with `NoSchedule` — and no other taint.

#### Distractor Analysis
- **Why A is incorrect**: `Equal` compares the value literally; `"*"` is not a wildcard, so it only matches a taint whose value is the string `*`.
- **Why B is incorrect**: An empty key with `Exists` tolerates **every** `NoSchedule` taint on every node, far more than required.
- **Why D is incorrect**: `In` is not a valid toleration operator, so the API server rejects the Pod; a fixed list would also miss future values.
</details>

---

### Question 8: A drain blocked by a disruption budget

Deployment `etcd-gateway` has 3 replicas (`3/3 Ready`) and a PodDisruptionBudget with `minAvailable: 3`. `kubectl drain worker-01 --ignore-daemonsets` keeps retrying with `Cannot evict pod as it would violate the pod's disruption budget`. The maintenance must complete with the drain still going through the Eviction API (no bypass), and at least two replicas must stay available throughout.

**Which action allows the drain to complete under these rules?**

- **A.** Lower the PDB to `minAvailable: 2` (or scale `etcd-gateway` to 4 replicas first), then re-run the drain
- **B.** Re-run the drain with `--force`, which tells the Eviction API to override PodDisruptionBudgets
- **C.** Re-run the drain with `--disable-eviction`, which deletes the Pods directly instead of evicting them
- **D.** Cordon `worker-01` and wait; the Deployment then moves the Pod to another node on its own schedule

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What is the budget actually allowing? With 3 healthy replicas and `minAvailable: 3`, `ALLOWED DISRUPTIONS` is 0, so every eviction is refused. Lowering the budget to 2 (or adding a fourth replica so that 4 − 3 = 1 disruption is allowed) lets the Eviction API evict one Pod, while the budget itself guarantees two stay available.

```bash
kubectl get pdb etcd-gateway   # ALLOWED DISRUPTIONS 1 after the change
```

#### Distractor Analysis
- **Why B is incorrect**: `--force` only allows deleting Pods that have no controller; it does not override PodDisruptionBudgets.
- **Why C is incorrect**: It bypasses the Eviction API and the budget entirely, which the requirement forbids.
- **Why D is incorrect**: Cordoning only stops new scheduling; running Pods are never moved, so the node is never emptied.
</details>

---

### Question 9: High priority without preemption

The cluster is full. Nightly batch Pods should be scheduled ahead of every other `Pending` Pod as soon as capacity frees up, but they must **never** evict Pods that are already running.

**Which PriorityClass meets the requirement?**

- **A.** `value: 1000000` with `preemptionPolicy: PreemptLowerPriority`, referenced by the batch Pods
- **B.** `value: 1000000` with `globalDefault: true`, so that every Pod in the cluster receives it
- **C.** `value: 1000000` with `preemptionPolicy: Never`, referenced by the batch Pods' templates
- **D.** No class; set `spec.priority: 1000000` directly in the batch Pods' templates instead

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which two behaviors does priority control? **Queue order** (higher priority Pods are tried first) and **preemption** (evicting lower-priority Pods to make room). `preemptionPolicy: Never` keeps the first and disables the second: the batch Pods jump the queue but wait for capacity instead of evicting anything.

#### Distractor Analysis
- **Why A is incorrect**: `PreemptLowerPriority` (the default) lets the scheduler evict lower-priority running Pods to place the batch Pods.
- **Why B is incorrect**: `globalDefault` applies the value to every Pod without a class, so nothing is prioritized relative to anything else, and preemption stays enabled.
- **Why D is incorrect**: The Priority admission plugin rejects Pods that set `spec.priority` directly; the value must come from a PriorityClass.
</details>

---

### Question 10: Choosing a built-in priority class

A CSI node plugin DaemonSet was preempted during a capacity crunch, breaking volume mounts on several nodes. You want it to use the highest **built-in** PriorityClass, the one intended for components that must run on every node.

**Which class should the DaemonSet's Pod template reference?**

- **A.** `system-cluster-critical` (value 2000000000), reserved for components that must run on every node
- **B.** `system-node-critical` (value 2000001000), the class kube-proxy and the control plane Pods use
- **C.** A new class with `value: 2000002000`, created so that it outranks both of the built-in classes
- **D.** A new class with `value: 1000000000` and `globalDefault: true`, so all Pods share top priority

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which built-in class sits at the top? `system-node-critical` (2000001000) is the highest and is meant for node-level components — kubeadm's static control plane Pods and kube-proxy use it. `system-cluster-critical` (2000000000) is for cluster-wide add-ons that may run anywhere, such as CoreDNS.

```bash
kubectl get priorityclass
```

#### Distractor Analysis
- **Why A is incorrect**: It swaps the meanings — `system-cluster-critical` is for cluster add-ons such as CoreDNS and ranks below `system-node-critical`.
- **Why C is incorrect**: User-defined PriorityClasses are capped at 1000000000; values above that are reserved for the built-in classes, so creation fails.
- **Why D is incorrect**: `globalDefault` raises every Pod without a class, so the plugin gains nothing relative to them.
</details>

---

### Question 11: Using a single-node kubeadm cluster for workloads

On a single-node kubeadm lab cluster, every application Pod is `Pending` with:

```text
0/1 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
```

You want all workloads to schedule on `cp-01` without editing any Pod spec.

**Which command achieves this?**

- **A.** `kubectl uncordon cp-01`, which clears the scheduling block kubeadm sets on control plane nodes
- **B.** `kubectl label node cp-01 node-role.kubernetes.io/control-plane-`, which drops the role
- **C.** `kubectl taint nodes cp-01 node-role.kubernetes.io/control-plane:NoExecute-` on the node
- **D.** `kubectl taint nodes cp-01 node-role.kubernetes.io/control-plane:NoSchedule-` on the node

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What exactly blocks the Pods? The event names a **taint** — kubeadm applies `node-role.kubernetes.io/control-plane:NoSchedule` to control plane nodes. Removing a taint requires the exact key and effect with a trailing `-`:

```bash
kubectl taint nodes cp-01 node-role.kubernetes.io/control-plane:NoSchedule-
kubectl describe node cp-01 | grep Taints   # Taints: <none>
```

#### Distractor Analysis
- **Why A is incorrect**: The node is not cordoned (`spec.unschedulable` is false); uncordon does not touch taints.
- **Why B is incorrect**: That removes the role **label**, which only affects display and selectors; the taint stays.
- **Why C is incorrect**: No taint with effect `NoExecute` exists on the node, so kubectl reports that the taint was not found.
</details>

---

### Question 12: Insufficient CPU on idle nodes

Pod `report-builder` requests `cpu: "2"`. Each of the three workers has 4 CPUs, and `kubectl top nodes` shows them at about 20% CPU usage, yet the Pod stays `Pending` with `0/3 nodes are available: 3 Insufficient cpu`.

**Which explanation is correct?**

- **A.** The scheduler compares the request with each node's allocatable CPU minus the requests of Pods already there; live usage is not considered
- **B.** The scheduler reads live usage from metrics-server, so the 20% figure is stale and the scheduler is working from newer, higher numbers
- **C.** The scheduler sums the CPU limits of running Pods against node capacity, so heavily overcommitted limits block the new request
- **D.** The kubelet refuses Pods whose CPU request is more than half of the node's capacity unless the `static` CPU manager policy is on

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does "Insufficient cpu" really measure? **Requests**, not usage: a node fits if `allocatable − Σ(requests of Pods on the node) ≥ the new Pod's request`. Idle Pods with large requests still reserve that capacity.

```bash
kubectl describe node worker-1 | grep -A6 "Allocated resources"   # e.g. cpu 3200m (82%)
```
Lower the request, right-size the other Pods' requests, or add capacity.

#### Distractor Analysis
- **Why B is incorrect**: The scheduler never consults metrics-server; usage data feeds `kubectl top` and autoscalers only.
- **Why C is incorrect**: Limits are ignored for scheduling; only requests are summed.
- **Why D is incorrect**: No such kubelet rule exists; the CPU manager policy only affects exclusive core assignment for Guaranteed Pods.
</details>

---
