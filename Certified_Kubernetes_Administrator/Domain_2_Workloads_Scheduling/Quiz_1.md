# Domain 2 — Quiz 1: Pods, Native Sidecar Containers, Deployments, DaemonSets, StatefulSets & Jobs

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 15% (Workloads & Scheduling)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A log shipper that blocks Job completion

Job `etl-nightly` runs the container `etl` plus a log shipper `fluent-bit`. The shipper must start **before** `etl`, keep running while `etl` works, and must not keep the Job from completing. Today `fluent-bit` is a second entry in `spec.containers`, so after `etl` exits `0` the Pod stays `Running` forever and the Job never completes.

**Which Pod template change fixes this using built-in Kubernetes v1.37 behavior?**

- **A.** Move `fluent-bit` into `initContainers` and set `restartPolicy: Always` on that init container entry
- **B.** Keep both in `containers` and set the Job's `completionMode: Indexed`, so only the first container is counted
- **C.** Move `fluent-bit` into `initContainers` unchanged, so it is guaranteed to start before `etl` does
- **D.** Keep both in `containers` and set `shareProcessNamespace: true`, so `fluent-bit` exits together with `etl`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What makes a container a *sidecar* rather than an app container? An entry in `initContainers` with its own `restartPolicy: Always` is a **native sidecar**: it starts in init order before the app containers, keeps running (and is restarted if it dies) alongside them, and does **not** count toward Pod completion. When `etl` exits, the kubelet terminates the sidecar and the Pod reaches `Succeeded`, so the Job completes.

```yaml
initContainers:
- name: fluent-bit
  image: fluent/fluent-bit:3.2
  restartPolicy: Always
containers:
- name: etl
  image: registry.example.com/etl:1.8
```

#### Distractor Analysis
- **Why B is incorrect**: `completionMode: Indexed` assigns completion indexes to Pods; a Pod still only succeeds when *all* its app containers terminate.
- **Why C is incorrect**: A regular init container must exit before the next one starts; a never-ending shipper would block `etl` from ever starting.
- **Why D is incorrect**: Sharing the process namespace only makes processes visible to each other; nothing stops `fluent-bit` when `etl` exits.
</details>

---

### Question 2: A failing init container

Pod `orders-api` (owned by a Deployment, so `restartPolicy: Always`) has two init containers — `wait-db` (polls the database, exits `0` once reachable) and `migrate` (runs schema migrations) — and two app containers, `api` and `worker`. The database is reachable, but `migrate` exits `1` on every attempt because of a bad migration file.

**What do you observe?**

- **A.** `migrate` is retried with backoff, while `api` and `worker` start anyway because `wait-db` already succeeded
- **B.** The Pod moves straight to `Failed`, because a failed init container is never retried under any restart policy
- **C.** `kubectl get pod` shows `Init:CrashLoopBackOff`; `migrate` retries with backoff and no app container starts
- **D.** `wait-db` and `migrate` are both re-run from the beginning on every attempt, and the status stays `Init:0/2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What gate stands between init containers and app containers? **Every** regular init container must exit `0`, one at a time, in order. With `restartPolicy: Always` (or `OnFailure`), the kubelet keeps restarting only the failing init container with exponential backoff, which `kubectl get pod` reports as `Init:Error` and then `Init:CrashLoopBackOff` (with `READY 0/2`). The completed `wait-db` is not re-run, and `api`/`worker` never start until `migrate` succeeds.

```bash
kubectl logs orders-api-6d9c7b-xk2lp -c migrate --previous
```

#### Distractor Analysis
- **Why A is incorrect**: App containers start only after *all* init containers succeed; one success is not enough.
- **Why B is incorrect**: Only Pods with `restartPolicy: Never` fail permanently on an init container failure; this Pod's policy is `Always`.
- **Why D is incorrect**: Only the failing init container is restarted; `wait-db` already completed and keeps that state, so the status reads `Init:1/2` between attempts.
</details>

---

### Question 3: Rolling update bounds with rounding

Deployment `catalog` has `replicas: 10` and this strategy:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

**During a rollout, what are the exact bounds on the total number of Pods and on the number of available Pods?**

- **A.** At most 12 Pods in total; at least 8 Pods available at all times
- **B.** At most 13 Pods in total; at least 8 Pods available at all times
- **C.** At most 13 Pods in total; at least 7 Pods available at all times
- **D.** At most 12 Pods in total; at least 7 Pods available at all times

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How are percentages converted to Pod counts? 25% of 10 is 2.5 for both fields, but they round in **opposite** directions, each erring on the side of availability: `maxSurge` rounds **up** (2.5 → 3, so up to 10 + 3 = 13 Pods), and `maxUnavailable` rounds **down** (2.5 → 2, so at least 10 − 2 = 8 available).

#### Distractor Analysis
- **Why A is incorrect**: It rounds `maxSurge` down to 2; the controller rounds surge up, allowing 13 Pods.
- **Why C is incorrect**: It rounds `maxUnavailable` up to 3; the controller rounds it down, guaranteeing 8 available.
- **Why D is incorrect**: It reverses both rounding directions, giving the least available and smallest surge — the opposite of the controller's behavior.
</details>

---

### Question 4: Never running two versions at once

Deployment `ledger` (3 replicas) talks to a shared database. Version 2 runs an irreversible schema migration at start-up, and any version 1 Pod still connected after that point corrupts rows. About a minute of downtime during the upgrade is acceptable; overlapping versions are not.

**Which strategy guarantees that no version 1 Pod is still running when the first version 2 Pod starts?**

- **A.** `type: RollingUpdate` with `maxSurge: 0` and `maxUnavailable: 1`, replacing one Pod at a time
- **B.** `type: RollingUpdate` with `maxSurge: 100%` and `maxUnavailable: 0`, switching all Pods at once
- **C.** `type: RollingUpdate` with `maxSurge: 0` and `maxUnavailable: 100%`, scaling the old set to zero first
- **D.** `type: Recreate`, which removes every old Pod before any Pod of the new ReplicaSet is created

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What exactly does each strategy wait for? `Recreate` scales the old ReplicaSet to zero and **waits until its Pods have terminated** before creating new Pods — the only strategy that guarantees termination precedes creation.

#### Distractor Analysis
- **Why A is incorrect**: One Pod is replaced at a time, so for most of the rollout version 1 and version 2 Pods run side by side.
- **Why B is incorrect**: All new Pods start while all old Pods are still serving — maximal overlap.
- **Why C is incorrect**: The old ReplicaSet's count drops to zero immediately, but the controller does not wait for old Pods to *finish terminating*; new Pods can start during the old Pods' grace period.
</details>

---

### Question 5: Rolling back to a specific revision

Deployment `web` in namespace `shop` shows:

```text
REVISION  CHANGE-CAUSE
3         image web:2.3.1
4         image web:2.4.0 plus FEATURE_FLAGS env and new memory limits
5         image web:2.4.1
```

Both 2.4 releases contain a data bug; revision 3 is the last good state. The fix must restore revision 3's **complete** Pod template in one step. A teammate paused the Deployment earlier and has since resumed it.

**Which command does this?**

- **A.** `kubectl rollout undo deployment/web -n shop`, which steps back through history until a healthy revision is found
- **B.** `kubectl set image deployment/web web=web:2.3.1 -n shop`, which reuses revision 3's ReplicaSet automatically
- **C.** `kubectl rollout undo deployment/web -n shop --to-revision=3`, which rolls the template back to revision 3
- **D.** `kubectl rollout pause deployment/web -n shop`, then `kubectl rollout undo --to-revision=3`, then resume it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does a revision actually store? The **entire Pod template** of its ReplicaSet. `rollout undo --to-revision=3` copies that template back into the Deployment, which scales revision 3's existing ReplicaSet back up; the restored state appears as a new revision number (6).

```bash
kubectl rollout status deployment/web -n shop
kubectl rollout history deployment/web -n shop --revision=6
```

#### Distractor Analysis
- **Why A is incorrect**: Without `--to-revision`, `undo` goes back exactly one revision — to revision 4, which still has the bug.
- **Why B is incorrect**: It changes only the image; the `FEATURE_FLAGS` env var and memory limits from revision 4 remain, so the template is not revision 3's.
- **Why D is incorrect**: `kubectl rollout undo` refuses to act on a paused Deployment and asks you to resume it first, so the sequence fails at step two.
</details>

---

### Question 6: A rollout that exceeded its deadline

Deployment `api` (8 replicas, default `progressDeadlineSeconds: 600`, `maxUnavailable: 25%`) was updated with `kubectl set image deployment/api api=registry.example.com/api:3.2.0`. The tag does not exist, so the new Pods sit in `ImagePullBackOff`. Fifteen minutes later, `kubectl rollout status deployment/api` prints `error: deployment "api" exceeded its progress deadline`.

**Which statement describes the Deployment's state and the action you must take?**

- **A.** The Deployment reports `Progressing=False` with reason `ProgressDeadlineExceeded` and keeps the partial rollout; run `kubectl rollout undo` yourself
- **B.** The controller automatically rolled back to the previous ReplicaSet when the deadline passed, so the old version is fully restored already
- **C.** The controller deleted the new ReplicaSet and paused the Deployment at the deadline, so you only need to run `kubectl rollout resume`
- **D.** The controller scaled the old ReplicaSet to zero at the deadline to free capacity, so the application is down until a valid image is set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does the progress deadline actually do? It only **reports**: the controller sets the `Progressing` condition to `False` with `reason: ProgressDeadlineExceeded`. Kubernetes takes no automatic action — the rollout stays where it stopped (six old Pods available, the failing new Pods retrying). Remediation is yours:

```bash
kubectl rollout undo deployment/api
kubectl get deployment api -o jsonpath='{.status.conditions[?(@.type=="Progressing")].reason}'
```

#### Distractor Analysis
- **Why B is incorrect**: Deployments never roll back automatically; the deadline is a signal for humans or tooling.
- **Why C is incorrect**: The controller neither deletes ReplicaSets nor pauses the Deployment when the deadline passes.
- **Why D is incorrect**: `maxUnavailable` still bounds the rollout, so the remaining old Pods keep serving; nothing is scaled to zero.
</details>

---

### Question 7: Stable network identity for a StatefulSet

StatefulSet `kafka` in namespace `messaging` (`replicas: 3`) has `spec.serviceName: kafka`, and each broker advertises `kafka-N.kafka.messaging.svc.cluster.local`. Those names do not resolve. The only Service in the namespace is a headless Service named `kafka-headless` (`clusterIP: None`) that selects the brokers. The brokers hold leader partitions, so none of them may be restarted.

**Which change makes the advertised names resolve without restarting any broker?**

- **A.** Convert `kafka-headless` into a normal ClusterIP Service, because per-Pod A records are only published for Services with a virtual IP
- **B.** Patch the StatefulSet's `spec.serviceName` to `kafka-headless` and let the controller roll the brokers onto the new subdomain
- **C.** Set `subdomain: kafka-headless` in the StatefulSet's Pod template so that each broker re-registers under the existing Service
- **D.** Create a headless Service named `kafka` (`clusterIP: None`) with the brokers' selector, matching the StatefulSet's `serviceName`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does the `kafka` part of `kafka-1.kafka.messaging.svc.cluster.local` come from? From `spec.serviceName`: the StatefulSet controller sets each Pod's `hostname` to the Pod name and its `subdomain` to `serviceName`. CoreDNS publishes `<hostname>.<subdomain>.<ns>.svc.<zone>` records only when a **headless Service with that exact name** exists and selects the Pods. Creating that Service makes the records appear without touching the Pods.

```bash
kubectl run dnscheck -n messaging --rm -it --image=busybox:stable --restart=Never -- nslookup kafka-1.kafka.messaging.svc.cluster.local
```

#### Distractor Analysis
- **Why A is incorrect**: It is the other way round — per-Pod records come from *headless* Services; a ClusterIP Service only gets a single record for its virtual IP.
- **Why B is incorrect**: `spec.serviceName` is immutable on an existing StatefulSet, so the API server rejects the patch.
- **Why C is incorrect**: The controller overwrites each Pod's `subdomain` with `serviceName`, and changing the template would roll (restart) every broker anyway.
</details>

---

### Question 8: Canary update of selected StatefulSet ordinals

StatefulSet `db` has `replicas: 5` (`db-0` through `db-4`) and `updateStrategy.type: RollingUpdate`. You must roll a new image to **only `db-3` and `db-4`** first, keep `db-0` to `db-2` on the current image until the canary is verified, and let the controller perform the update without deleting Pods by hand.

**Which configuration does this?**

- **A.** Switch `updateStrategy.type` to `OnDelete`, update the image, and let the controller pick the two highest ordinals
- **B.** Set `updateStrategy.rollingUpdate.partition: 3`, then update the image in the StatefulSet's Pod template
- **C.** Set `updateStrategy.rollingUpdate.partition: 2`, then update the image in the StatefulSet's Pod template
- **D.** Keep `podManagementPolicy: OrderedReady` and update the image; the controller pauses after two ordinals

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which Pods does a partitioned rolling update touch? Only Pods whose **ordinal is greater than or equal to `partition`**. With `partition: 3`, the controller updates `db-4` and then `db-3`, and leaves `db-0` to `db-2` on the old revision — even if they are deleted, they are recreated at the old revision. Lowering the partition to `0` later completes the rollout.

```bash
kubectl patch statefulset db -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":3}}}}'
kubectl get pods -l app=db -o custom-columns=NAME:.metadata.name,REV:.metadata.labels.controller-revision-hash
```

#### Distractor Analysis
- **Why A is incorrect**: With `OnDelete` the controller updates nothing by itself; Pods change only when you delete them manually, which the requirement rules out.
- **Why C is incorrect**: Ordinals 2, 3, and 4 are updated — three Pods instead of the two required.
- **Why D is incorrect**: `OrderedReady` governs creation and scaling order; a template change still rolls all five Pods, from the highest ordinal down.
</details>

---

### Question 9: Telling bad input apart from disruptions in a Job

Job `transcode` (`completions: 20`, `parallelism: 4`, `backoffLimit: 6`) occasionally loses Pods to node drains, and those evictions eat into `backoffLimit`. Separately, when the container `main` exits with code `42` (invalid input file), retrying is pointless and the whole Job should fail immediately.

**Which Job configuration implements both behaviors?**

- **A.** A `podFailurePolicy` with `action: FailJob` for exit code 42 of `main` and `action: Ignore` for the `DisruptionTarget` Pod condition, with Pod `restartPolicy: Never`
- **B.** `backoffLimit: 0` with Pod `restartPolicy: OnFailure`, so the container is restarted in place after disruptions and any real failure ends the Job
- **C.** A `podFailurePolicy` with `action: FailJob` for exit code 42 of `main` and `action: Ignore` for `DisruptionTarget`, with Pod `restartPolicy: OnFailure`
- **D.** `completionMode: Indexed` with `backoffLimitPerIndex: 1`, so each failing index is retried only once and evictions are retried separately

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How can a Job react differently to different failures? `podFailurePolicy` evaluates each failed Pod against ordered rules: `onExitCodes` (`containerName: main`, `operator: In`, `values: [42]`) with `FailJob` terminates the Job at once, and `onPodConditions` (`type: DisruptionTarget`) with `Ignore` retries evicted Pods without counting them toward `backoffLimit`. The API requires Pod `restartPolicy: Never` when a pod failure policy is set.

#### Distractor Analysis
- **Why B is incorrect**: Evicted Pods are deleted, not restarted in place, so with `backoffLimit: 0` the first disruption fails the Job — and exit code 42 is not distinguished.
- **Why C is incorrect**: The API server rejects a Job that combines `podFailurePolicy` with `restartPolicy: OnFailure`.
- **Why D is incorrect**: Per-index limits change *how many* retries each index gets, but still treat exit code 42 and evictions alike.
</details>

---

### Question 10: Preventing overlapping CronJob runs

CronJob `db-sync` runs on `*/10 * * * *`. A run sometimes takes 14 minutes, and two syncs running at the same time corrupt the target; a running sync must never be interrupted either. After a two-hour control plane maintenance window, the team also wants missed runs that are more than five minutes late to be skipped rather than started late.

**Which CronJob settings meet both requirements?**

- **A.** `concurrencyPolicy: Replace` and `startingDeadlineSeconds: 300`
- **B.** `concurrencyPolicy: Allow` with `parallelism: 1` in the `jobTemplate`
- **C.** `concurrencyPolicy: Forbid` with `activeDeadlineSeconds: 300` in the `jobTemplate`
- **D.** `concurrencyPolicy: Forbid` and `startingDeadlineSeconds: 300`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which field governs overlap, and which governs lateness? `concurrencyPolicy: Forbid` skips a scheduled run while the previous Job is still active, so the 14-minute sync is neither overlapped nor killed. `startingDeadlineSeconds: 300` tells the CronJob controller to skip any run that cannot start within 300 seconds of its scheduled time, so a burst of missed runs is not fired after the maintenance window.

#### Distractor Analysis
- **Why A is incorrect**: `Replace` deletes the still-running Job to start the new one, interrupting an in-progress sync.
- **Why B is incorrect**: `parallelism` limits Pods *within* one Job; separate scheduled Jobs still overlap under `Allow`.
- **Why C is incorrect**: `activeDeadlineSeconds` kills any run longer than five minutes, including every legitimate 14-minute sync, and does nothing about late starts.
</details>

---

### Question 11: Running a DaemonSet on control plane nodes

DaemonSet `node-agent` must run on all five nodes, including the three kubeadm control plane nodes, which carry the taint `node-role.kubernetes.io/control-plane:NoSchedule`. `kubectl get ds node-agent` shows `DESIRED 2`. Ordinary workloads must still be kept off the control plane.

**Which change achieves this?**

- **A.** Add `nodeSelector: {node-role.kubernetes.io/control-plane: ""}` to the DaemonSet's Pod template
- **B.** Run `kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule-` once
- **C.** Add a toleration `{key: node-role.kubernetes.io/control-plane, operator: Exists, effect: NoSchedule}`
- **D.** Set `priorityClassName: system-node-critical`, which makes the DaemonSet controller ignore taints

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Who is being repelled, and who needs an exception? The taint repels every Pod that lacks a matching toleration. Adding the toleration to the DaemonSet's Pod template exempts **only** `node-agent`, so `DESIRED` becomes 5 while other workloads stay off the control plane. (The DaemonSet controller automatically adds tolerations for conditions such as `not-ready` and `unschedulable`, but never for custom or role taints.)

#### Distractor Analysis
- **Why A is incorrect**: The selector restricts the DaemonSet to control plane nodes only, and without a toleration the taint still repels it — `DESIRED` drops to 0.
- **Why B is incorrect**: Removing the taint opens the control plane to every workload, violating the requirement.
- **Why D is incorrect**: Priority affects queue order and preemption; it does not bypass taints.
</details>

---

### Question 12: A one-shot task in a restart loop

Deployment `cache-warmer` runs a script that warms Redis and exits `0` after about 20 seconds. Its Pod cycles between `Completed` and `CrashLoopBackOff` with a growing restart count. The task must run once per release, record success, and then stop using resources.

**Which change meets the requirement?**

- **A.** Set `restartPolicy: OnFailure` in the Deployment's Pod template, so a clean exit is not restarted by the kubelet
- **B.** Run the script as a Job with Pod `restartPolicy: Never` (or `OnFailure`) instead of as a Deployment
- **C.** Add a `livenessProbe` that always succeeds, so the kubelet treats the exited container as healthy
- **D.** Append `sleep infinity` to the script so that the container keeps running after warming completes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does a successful exit cause `CrashLoopBackOff`? Deployments require Pod `restartPolicy: Always`, so the kubelet restarts the container after **any** exit, with exponential backoff. Run-to-completion work belongs in a **Job**: the Pod reaches `Succeeded`, the Job records `Complete`, and nothing keeps running.

```bash
kubectl create job cache-warmer-r42 --image=registry.example.com/cache-warmer:1.4
kubectl wait --for=condition=complete job/cache-warmer-r42 --timeout=120s
```

#### Distractor Analysis
- **Why A is incorrect**: The API server rejects a Deployment whose Pod template uses any `restartPolicy` other than `Always`.
- **Why C is incorrect**: Probes only run against running containers; they cannot stop the kubelet from restarting an exited one.
- **Why D is incorrect**: The loop stops, but the Pod runs forever, consumes resources, and never records completion.
</details>

---
