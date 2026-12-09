# Domain 2 — Quiz 3: ConfigMaps, Secrets, Probes, Resource Limits, QoS Classes & Autoscaling

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 15% (Workloads & Scheduling)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: One file updates, the other does not

Deployment `web` mounts two ConfigMaps: key `nginx.conf` of ConfigMap `nginx-conf` at `/etc/nginx/nginx.conf` using `subPath: nginx.conf`, and the whole ConfigMap `site-conf` as a directory at `/etc/nginx/conf.d`. Both ConfigMaps were edited. Three minutes later, `/etc/nginx/conf.d/default.conf` shows the new content inside the containers, but `/etc/nginx/nginx.conf` still shows the old content.

**Which explanation and fix are correct?**

- **A.** The kubelet refreshes ConfigMap volumes one key per sync period, so waiting another sync period delivers `nginx.conf` too
- **B.** The kubelet refreshes only volumes mounted without `readOnly: true`; removing that flag lets the `nginx.conf` file update
- **C.** A `subPath` mount never receives ConfigMap updates; restart the Pods (for example `kubectl rollout restart deployment/web`)
- **D.** Edits through `kubectl edit` skip the kubelet's watch for `subPath` keys; re-applying the ConfigMap with `kubectl apply` fixes it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does the kubelet update a ConfigMap volume? It writes a new timestamped directory and atomically swaps the `..data` symlink — which only works for the **directory** mount. A `subPath` mount bind-mounts one specific file at Pod start, so it never sees the swap. The file is refreshed only when the container restarts; restarting the Deployment (or mounting the whole ConfigMap as a directory and pointing nginx at it) solves it.

#### Distractor Analysis
- **Why A is incorrect**: All keys of a directory mount update together within the sync and cache delay; `subPath` files never update, no matter how long you wait.
- **Why B is incorrect**: ConfigMap volumes are always mounted read-only; the flag has nothing to do with update propagation.
- **Why D is incorrect**: The kubelet observes the ConfigMap object, not the client tool that changed it; any update method behaves the same.
</details>

---

### Question 2: An optional key in someone else's Secret

Pod `checkout-api` is stuck in `CreateContainerConfigError`. `kubectl describe pod` shows `Error: couldn't find key STRIPE_WEBHOOK_SECRET in Secret payments/stripe`. That key exists only in regions where webhooks are enabled. The Secret is owned by the payments team and must not be modified, and the container must not receive any other key from it.

**Which change lets the Pod start whether or not the key exists?**

- **A.** Mark that `secretKeyRef` as `optional: true`, so the variable is simply left unset whenever the key is missing
- **B.** Replace the `secretKeyRef` with `envFrom: [{secretRef: {name: stripe}}]`, so only existing keys become variables
- **C.** Add the key with an empty value through `kubectl patch secret stripe -n payments` and keep the reference as is
- **D.** Mount the Secret as a volume with `items: [{key: STRIPE_WEBHOOK_SECRET, path: webhook}]` instead of env vars

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why does the kubelet refuse to create the container? A `secretKeyRef` is **required** by default: if the Secret or key is missing, the kubelet cannot build the container configuration. Setting `optional: true` tells it to skip the variable when the key is absent, without touching the Secret and without exposing other keys.

```yaml
env:
- name: STRIPE_WEBHOOK_SECRET
  valueFrom:
    secretKeyRef:
      name: stripe
      key: STRIPE_WEBHOOK_SECRET
      optional: true
```

#### Distractor Analysis
- **Why B is incorrect**: `envFrom` imports **every** valid key in the Secret as an environment variable, exposing keys the container must not receive.
- **Why C is incorrect**: It modifies a Secret owned by another team, which the requirement forbids.
- **Why D is incorrect**: A volume that projects a missing key via `items` fails to mount (unless also marked optional), so the Pod stays in `ContainerCreating`.
</details>

---

### Question 3: File permissions on a Secret volume

Secret `ssh-key` is mounted at `/home/app/.ssh` with `defaultMode: 400` in the manifest. The ssh client inside the container refuses the key: `Permissions 0620 for '/home/app/.ssh/id_ed25519' are too open`. The file must be readable by its owner only (`0400`).

**Which `defaultMode` setting produces mode `0400`?**

- **A.** Keep `defaultMode: 400`; the kubelet applies modes only on first mount, so the Pod just needs to be recreated
- **B.** Use `defaultMode: "0400"` as a quoted string, so the YAML parser cannot reinterpret the value as decimal
- **C.** Keep the mode and set `readOnly: true` on the `volumeMount`, which forces the projected files to mode `0400`
- **D.** Use `defaultMode: 0400` with a leading zero (YAML octal, decimal 256), or write the decimal value `256`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What number did the API server actually receive? `defaultMode` is an integer. Without a leading zero, `400` is **decimal** 400, which is octal `0620` (`-rw--w----`) — exactly what ssh reports. With a leading zero, the YAML parser reads `0400` as octal (decimal 256); in JSON manifests, which have no octal literals, you must write `256`.

```bash
kubectl exec deploy/sync -- stat -Lc '%a %n' /home/app/.ssh/id_ed25519   # 400
```

#### Distractor Analysis
- **Why A is incorrect**: The value itself is wrong (decimal 400 = `0620`); recreating the Pod reproduces the same mode.
- **Why B is incorrect**: `defaultMode` must be an integer; a string fails validation and the object is rejected.
- **Why C is incorrect**: `readOnly` makes the mount read-only at the filesystem level; it does not change the files' permission bits.
</details>

---

### Question 4: Protecting a static, widely used ConfigMap

ConfigMap `region-catalog` (900 KiB) never changes between releases and is mounted by about 3,000 Pods across the cluster. API server metrics show heavy watch traffic from kubelets for it, and last week someone edited it by accident during an incident.

**Which change both reduces that watch load and blocks accidental modification of its data?**

- **A.** Add `readOnly: true` to every Pod's `volumeMount` that references the `region-catalog` ConfigMap
- **B.** Set the top-level field `immutable: true` on the ConfigMap; changes then require delete and re-create
- **C.** Remove the `update` and `patch` verbs on ConfigMaps from every non-administrator RBAC role in the cluster
- **D.** Add the annotation `kubernetes.io/immutable: "true"` so that kubelets cache the object and stop polling it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `immutable: true` change on both sides? The API server **rejects any update** to `data` or `binaryData` (the object can only be deleted and re-created), and because the content can no longer change, kubelets **stop watching** it — which removes the watch load from thousands of Pods.

#### Distractor Analysis
- **Why A is incorrect**: ConfigMap volumes are already read-only inside the container; the flag neither blocks API edits nor reduces kubelet watches.
- **Why C is incorrect**: It narrows who can edit (administrators still can), and kubelets keep watching the object, so the load is unchanged.
- **Why D is incorrect**: No such annotation exists; immutability is a first-class field, not an annotation.
</details>

---

### Question 5: A slow-starting application killed by its liveness probe

A Java service needs 60–150 seconds to start. Its liveness probe (`httpGet /healthz`, `initialDelaySeconds: 30`, `periodSeconds: 10`, `failureThreshold: 3`) kills it before it finishes starting, so it loops through restarts. Requirement: allow up to 150 seconds for start-up, yet detect a deadlock within 30 seconds at **any** point after start-up completes.

**Which probe configuration meets both requirements?**

- **A.** Add a `startupProbe` on `/healthz` with `periodSeconds: 10` and `failureThreshold: 15`, keeping the liveness probe unchanged
- **B.** Raise the liveness probe's `initialDelaySeconds` to 150, so checks begin only after the longest observed start-up time
- **C.** Raise the liveness probe's `failureThreshold` to 15, so the probe tolerates 150 seconds of failures before restarting
- **D.** Replace the liveness probe with a `readinessProbe` that uses `failureThreshold: 15` on the same `/healthz` endpoint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How can one container have two different failure budgets? A **startup probe** disables liveness and readiness checks until it succeeds once; with `10 s × 15` it allows 150 seconds to start. As soon as it passes, it never runs again, and the unchanged liveness probe (`10 s × 3`) detects a deadlock within 30 seconds from then on — whether start-up took 60 or 150 seconds.

#### Distractor Analysis
- **Why B is incorrect**: The fixed 150-second delay applies on every start; after a fast 60-second start, a deadlock goes undetected for up to 90 seconds.
- **Why C is incorrect**: The larger threshold applies for the container's whole life, so deadlock detection degrades to 150 seconds.
- **Why D is incorrect**: Readiness failures never restart a container, so a deadlocked process stays deadlocked forever.
</details>

---

### Question 6: Readiness fails while liveness passes

Deployment `api` runs 3 replicas behind Service `api`. On one Pod the readiness probe starts failing (its database connection pool is exhausted), while its liveness probe keeps passing.

**What does Kubernetes do?**

- **A.** The kubelet restarts the container once the readiness probe reaches its `failureThreshold`, then resumes probing
- **B.** The ReplicaSet controller creates a replacement Pod because the number of Ready replicas fell below three
- **C.** The container keeps running, the Pod becomes `Ready=False`, and its endpoint is marked not ready for the Service
- **D.** The Service keeps routing traffic to the Pod, because kube-proxy only removes endpoints whose liveness fails

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What is each probe's *consequence*? A liveness failure restarts the container. A readiness failure only flips the Pod's `Ready` condition to `False`; the EndpointSlice controller marks its endpoint `ready: false`, and kube-proxy stops sending Service traffic to it until the probe passes again.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=api -o yaml | grep -B2 -A3 'ready: false'
```

#### Distractor Analysis
- **Why A is incorrect**: Readiness probes never restart containers; that is the liveness probe's job.
- **Why B is incorrect**: The ReplicaSet counts existing Pods, not Ready ones; the Pod still exists, so no replacement is created.
- **Why D is incorrect**: kube-proxy routes only to ready endpoints; it knows nothing about liveness probes.
</details>

---

### Question 7: Determining the QoS class

A Pod has two containers, and its namespace has no LimitRange:

```yaml
containers:
- name: app
  image: registry.example.com/app:5.1
  resources:
    requests: {cpu: 500m, memory: 512Mi}
    limits: {cpu: 500m, memory: 512Mi}
- name: exporter
  image: registry.example.com/exporter:0.9
  resources:
    limits: {cpu: 200m, memory: 128Mi}
```

**Which `status.qosClass` does the Pod receive?**

- **A.** `Burstable`, because the `exporter` container declares limits without any requests
- **B.** `Guaranteed`, because `exporter`'s requests default to its limits during admission
- **C.** `BestEffort`, because at least one container in the Pod declares no requests at all
- **D.** `Burstable`, because the two containers request different amounts of CPU and memory

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does the API server store for `exporter`'s requests? When a container specifies a limit but no request for a resource (and no LimitRange supplies a default), Kubernetes **copies the limit into the request**. Both containers then have `requests == limits` for CPU and memory, which is exactly the `Guaranteed` rule.

```bash
kubectl get pod metrics-demo -o jsonpath='{.status.qosClass}'   # Guaranteed
```

#### Distractor Analysis
- **Why A is incorrect**: Missing requests are defaulted from the limits, so `exporter` ends up with equal requests and limits.
- **Why C is incorrect**: `BestEffort` requires that **no** container has any request or limit; both containers have limits.
- **Why D is incorrect**: The Guaranteed rule is per container (requests equal limits), not equal sizes across containers.
</details>

---

### Question 8: Quota rejects Pods without resources

Namespace `analytics` has a ResourceQuota with `requests.cpu: "4"`, `limits.cpu: "8"`, `requests.memory: 8Gi`, and `limits.memory: 16Gi`. Developers' existing manifests declare no resources, and every Pod is now rejected with `failed quota: compute-quota: must specify limits.cpu for: test; limits.memory for: test; requests.cpu for: test; requests.memory for: test`.

**Which change admits those manifests unchanged while keeping the quota enforced?**

- **A.** Add `default` and `defaultRequest` values to the ResourceQuota's `spec`, so that it fills in the missing resources
- **B.** Remove the two `limits.*` entries from the quota, because only limits must be declared by every container
- **C.** Label the namespace `pod-security.kubernetes.io/enforce: baseline`, which injects default container resources
- **D.** Create a LimitRange in `analytics` with `default` and `defaultRequest` for CPU and memory on containers

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
In what order do the admission plugins run? The **LimitRanger** mutating plugin fills in missing container limits (`default`) and requests (`defaultRequest`) first; the **ResourceQuota** plugin then validates and charges the now-complete Pod against the quota.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: analytics
spec:
  limits:
  - type: Container
    default: {cpu: 500m, memory: 512Mi}
    defaultRequest: {cpu: 250m, memory: 256Mi}
```

#### Distractor Analysis
- **Why A is incorrect**: ResourceQuota has no defaulting fields; it only tracks and enforces totals.
- **Why B is incorrect**: Any compute resource tracked by a quota must be declared; with only `requests.*` tracked, Pods without requests are still rejected.
- **Why C is incorrect**: Pod Security Admission only validates security settings; it never mutates resources.
</details>

---

### Question 9: HPA stuck at unknown

HPA `web` (`autoscaling/v2`, CPU `averageUtilization: 60`) shows `cpu: <unknown>/60%`. `kubectl top pods` works normally. `kubectl describe hpa web` shows:

```text
Warning  FailedGetResourceMetric  horizontal-pod-autoscaler  failed to get cpu utilization: missing request for cpu in container web of Pod web-6d4f8b9c7-x2kqp
```

**Which change lets the HPA compute utilization?**

- **A.** Install metrics-server in `kube-system`, because the HPA reads CPU data through a different API than `kubectl top`
- **B.** Change the metric to `type: Pods` with the name `cpu_usage`, so the HPA reads raw usage without needing requests
- **C.** Add `resources.requests.cpu` to the `web` container, because utilization is measured relative to the CPU request
- **D.** Raise `maxReplicas`, because the HPA cannot compute utilization while the target is at its replica ceiling

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What is "utilization" a percentage *of*? The container's CPU **request**: utilization = current usage ÷ request × 100. Without a request there is no denominator, so the HPA reports `<unknown>` and does not scale. Every container counted in the metric needs a CPU request.

```bash
kubectl set resources deployment web -c web --requests=cpu=250m
kubectl get hpa web   # TARGETS shows e.g. 35%/60%
```

#### Distractor Analysis
- **Why A is incorrect**: `kubectl top` already uses the same `metrics.k8s.io` API as the HPA, so metrics-server is clearly working.
- **Why B is incorrect**: `Pods` metrics come from the custom metrics API, which needs an adapter that does not exist here; the HPA would fail to fetch them.
- **Why D is incorrect**: The replica limits do not affect metric calculation; the error names the missing request explicitly.
</details>

---

### Question 10: Predicting HPA behavior

HPA `checkout` targets `averageUtilization: 50` for CPU, with `minReplicas: 2`, `maxReplicas: 12`, and no `behavior` section. The Deployment runs 4 replicas averaging 90% CPU utilization. Twenty minutes later, after the system has scaled, load drops and the replicas average 20%.

**What does the HPA do?**

- **A.** It scales to 7 replicas right away (rounding down), and then to 3 replicas as soon as the load drops
- **B.** It scales to 8 replicas right away, and then to 4 replicas in the same sync loop that sees the lower load
- **C.** It scales to 8 replicas by adding one Pod per minute, and then to 4 replicas once 300 seconds have passed
- **D.** It scales to 8 replicas right away, then to 4 after the 300-second scale-down stabilization window

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How is the desired count computed? `desired = ceil(current × currentMetric / target)`. Scaling up: `ceil(4 × 90/50) = ceil(7.2) = 8`; the default scale-up policy allows doubling (or +4 Pods) every 15 seconds with no stabilization window, so 8 is reached at once. Scaling down: `ceil(8 × 20/50) = ceil(3.2) = 4`, but the default **300-second scale-down stabilization window** makes the HPA use the highest recommendation of the last five minutes, so the drop happens only after the window.

#### Distractor Analysis
- **Why A is incorrect**: The HPA rounds **up** (`ceil`), giving 8 and 4, not 7 and 3.
- **Why B is incorrect**: It ignores the default scale-down stabilization window, which prevents flapping on brief dips.
- **Why C is incorrect**: The default scale-up policy is not one Pod per minute; doubling within one 15-second period is allowed.
</details>

---

### Question 11: Raising CPU without restarting a database

StatefulSet Pod `pg-0` (single replica) must get more CPU now: from `1` to `2` CPUs (requests and limits) for container `postgres`. The container's `resizePolicy` for CPU is `NotRequired`. The database must not be restarted, and the Pod must not be recreated.

**Which command performs the change?**

- **A.** `kubectl patch pod pg-0 --subresource resize --patch '{"spec":{"containers":[{"name":"postgres","resources":{"requests":{"cpu":"2"},"limits":{"cpu":"2"}}}]}}'`
- **B.** `kubectl edit pod pg-0` and change `resources.requests.cpu` and `resources.limits.cpu` to `2` directly in the Pod's main spec before saving it
- **C.** `kubectl set resources statefulset pg -c postgres --requests=cpu=2 --limits=cpu=2`, which the controller applies to `pg-0` in place
- **D.** `kubectl patch pod pg-0 --subresource status --patch '{"status":{"containerStatuses":[{"name":"postgres","resources":{"limits":{"cpu":"2"}}}]}}'`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which API path accepts resource changes on a running Pod? The **`resize` subresource** (in-place Pod resize). The kubelet adjusts the container's cgroup limits; with `resizePolicy` `NotRequired` for CPU, the container keeps running. Progress shows in the Pod's resize conditions and in `status.containerStatuses[].resources`.

```bash
kubectl get pod pg-0 -o jsonpath='{.status.containerStatuses[0].resources}'
```
Update the StatefulSet template later too, or a future re-creation of `pg-0` will revert to 1 CPU.

#### Distractor Analysis
- **Why B is incorrect**: A normal update of a running Pod cannot change container resources — those fields are writable only through the `resize` subresource — so the API server rejects the edit.
- **Why C is incorrect**: Changing the StatefulSet template triggers a rolling update that deletes and re-creates `pg-0`.
- **Why D is incorrect**: `status` reports what is actually applied; writing it does not change the desired resources, and the kubelet would overwrite it.
</details>

---

### Question 12: Private registry credentials for a whole namespace

Teams in namespace `team-x` deploy dozens of workloads from the private registry `registry.internal.io`, and new Pods keep failing with `ErrImagePull` (`401 Unauthorized`) because developers forget `imagePullSecrets`. All of these Pods run under the `default` ServiceAccount, and no manifest may be edited.

**Which approach supplies the credentials to every new Pod in `team-x` automatically?**

- **A.** Create a `docker-registry` Secret and add it under `spec.template.spec.imagePullSecrets` in every Deployment in `team-x`
- **B.** Create a `docker-registry` Secret in `team-x` and add it to the `imagePullSecrets` list of the `default` ServiceAccount there
- **C.** Create one `docker-registry` Secret in `kube-system`, which Pods in all other namespaces can then reference by its name
- **D.** Create a `docker-registry` Secret and inject it into each container through `envFrom`, so the runtime can authenticate

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which component can add pull credentials without touching manifests? The ServiceAccount admission plugin copies the ServiceAccount's `imagePullSecrets` into every **new** Pod that uses it:

```bash
kubectl create secret docker-registry regcred -n team-x --docker-server=registry.internal.io \
  --docker-username=ci-puller --docker-password="$REG_TOKEN"
kubectl patch serviceaccount default -n team-x -p '{"imagePullSecrets":[{"name":"regcred"}]}'
```
Existing failing Pods must be re-created (for example with `kubectl rollout restart`).

#### Distractor Analysis
- **Why A is incorrect**: It works only by editing every manifest, which the requirement forbids.
- **Why C is incorrect**: Secrets are namespaced; a Pod can only reference pull secrets in its own namespace.
- **Why D is incorrect**: Images are pulled by the kubelet and runtime before any container starts; environment variables inside the container play no part.
</details>

---
