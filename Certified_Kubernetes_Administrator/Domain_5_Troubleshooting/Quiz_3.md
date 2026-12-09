# Domain 5 — Quiz 3: Application, CNI, DNS & Service Routing Triage

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 30% (Troubleshooting)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: CreateContainerConfigError after a release

After a release, Pods of Deployment `checkout` in namespace `shop` stay in `CreateContainerConfigError`. `kubectl -n shop describe pod -l app=checkout` shows the event `Error: couldn't find key DB_PASSWORD in Secret shop/db-creds`, and `kubectl -n shop get secret db-creds -o jsonpath='{.data}'` returns the keys `db-password` and `db-user`. The security team owns the Secret, which must not change; the application reads the environment variable `DB_PASSWORD`.

**What fixes the rollout?**

- **A.** Add `optional: true` to the `secretKeyRef`, so the container starts even when the key is missing
- **B.** Delete the failing Pods, because the kubelet caches Secrets and only re-reads them for new Pods
- **C.** Rename the container's environment variable to `db-password`, so that it matches the Secret's key
- **D.** Change `secretKeyRef.key` to `db-password`, keeping the environment variable's name as `DB_PASSWORD`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What exactly does the error name? A **key** inside a Secret that does exist. `env[].name` is what the application sees; `secretKeyRef.key` is the key looked up in the Secret — the two can differ.

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-creds
      key: db-password
```

```bash
kubectl -n shop rollout status deployment checkout
```

#### Distractor Analysis
- **Why A is incorrect**: The container would start without a password, so the application fails at runtime instead.
- **Why B is incorrect**: New Pods hit the same missing key; nothing is cached — the reference itself is wrong.
- **Why C is incorrect**: The application reads `DB_PASSWORD`, so renaming the variable breaks it.
</details>

---

### Question 2: Reading a crashed container's output

Pod `web-7f9c` has two containers, `app` and a `log-forwarder` sidecar. `app` is in `CrashLoopBackOff` with 14 restarts and crashes about 20 seconds after each start. You need the error output that `app` printed just before its most recent crash.

**Which command shows it?**

- **A.** `kubectl logs web-7f9c -c app --previous`
- **B.** `kubectl logs web-7f9c --all-containers --timestamps`
- **C.** `kubectl describe pod web-7f9c | grep -A 20 Events`
- **D.** `kubectl logs web-7f9c -c log-forwarder --previous`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which container *instance* holds the crash output? The previous instance of `app`. After a restart, `kubectl logs` shows the new instance, which may not have failed yet; `--previous` (`-p`) reads the terminated one, and `-c` selects the container in a multi-container Pod.

```bash
kubectl logs web-7f9c -c app --previous --tail=50
kubectl get pod web-7f9c -o jsonpath='{.status.containerStatuses[?(@.name=="app")].lastState.terminated.exitCode}'
```

#### Distractor Analysis
- **Why B is incorrect**: It shows the *current* instances, and the new `app` instance may not have crashed yet.
- **Why C is incorrect**: Events record restarts and back-off, not the application's own error output.
- **Why D is incorrect**: It targets the sidecar, which never restarted, so there is no previous instance to read.
</details>

---

### Question 3: Inspecting a distroless container

Container `api` in Pod `api-5d8c` (namespace `prod`) is built from a distroless image with no shell. Its process is burning CPU, and you must inspect its process list and open files live, without restarting or replacing the Pod.

**Which command gives you that view?**

- **A.** `kubectl -n prod exec -it api-5d8c -c api -- sh`, which opens a shell inside the running container
- **B.** `kubectl -n prod debug -it api-5d8c --copy-to=api-debug --image=busybox:1.37 --share-processes`
- **C.** `kubectl -n prod debug -it api-5d8c --image=busybox:1.37 --target=api`, adding an ephemeral container
- **D.** `kubectl -n prod debug -it api-5d8c --image=busybox:1.37`, adding an ephemeral container to the running Pod

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How can a second container see `api`'s processes? An ephemeral container started with `--target=api` joins that container's PID namespace, so `ps` lists its processes and `/proc/<pid>/fd` shows its open files — while the Pod keeps running untouched.

```bash
kubectl -n prod debug -it api-5d8c --image=busybox:1.37 --target=api -- sh
# inside the debug shell
ps aux
ls -l /proc/1/fd
```

#### Distractor Analysis
- **Why A is incorrect**: The distroless image has no `sh`, so the exec fails with `executable file not found`.
- **Why B is incorrect**: `--copy-to` creates a new Pod with fresh processes, so the misbehaving process in the live Pod is never inspected.
- **Why D is incorrect**: Without `--target`, the ephemeral container gets its own PID namespace (the Pod does not share one), so `api`'s processes stay invisible.
</details>

---

### Question 4: Connection refused through a Service

Service `catalog` in namespace `shop` has `port: 80` and `targetPort: 8080`, but the `catalog` container actually listens on 8000. From another Pod, `curl -s -m 3 http://catalog.shop` fails with `Connection refused`, and `kubectl -n shop get endpointslices -l kubernetes.io/service-name=catalog` lists the three Pod IPs on port 8080, all ready. Clients must keep using port 80.

**What is the fix?**

- **A.** Change the Service's `port` to 8000, so that clients connect straight to the port the container listens on
- **B.** Change the Service's `targetPort` to 8000 (or to the container port's name), so traffic reaches the app
- **C.** Add `containerPort: 8080` to the container spec, so that the container also accepts connections on 8080
- **D.** Restart the kube-proxy Pods, because their rules still point at a port from an older version of the Service

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where does "refused" come from? The packet reached the Pod IP — DNS, the Service and its endpoints all work — but nothing listens on 8080 inside the Pod. `targetPort` must name the port the process actually binds.

```bash
kubectl -n shop patch service catalog -p '{"spec":{"ports":[{"port":80,"targetPort":8000}]}}'
kubectl -n shop get endpointslices -l kubernetes.io/service-name=catalog -o jsonpath='{.items[*].ports[*].port}'
```

#### Distractor Analysis
- **Why A is incorrect**: Clients must keep using port 80, and changing `port` alone still forwards to `targetPort` 8080.
- **Why C is incorrect**: `containerPort` is informational; it does not make the process listen on 8080.
- **Why D is incorrect**: kube-proxy's rules already match the Service (endpoints on 8080); the refusal comes from inside the Pod.
</details>

---

### Question 5: A Service without endpoints

Service `api` in namespace `core` has `selector: {app: api-server}`. The Deployment's Pods are `Running` and `1/1` ready, with labels `app=api,tier=backend`. Requests to `api.core` time out, and `kubectl -n core get endpointslices -l kubernetes.io/service-name=api` shows a slice with no endpoints. The fix must keep endpoints in sync as Pods come and go.

**What is the fix?**

- **A.** Patch the Service's selector to `{app: api}`, so that it matches the labels of the running Pods
- **B.** Add a readiness probe to the Deployment, because only Pods with a probe are added as endpoints
- **C.** Restart the CoreDNS Deployment, because `api.core` resolves to a stale ClusterIP address
- **D.** Create an EndpointSlice by hand that lists the three Pod IPs on the Service's target port

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why is the slice empty? The EndpointSlice controller adds Pods whose labels match the Service's selector — and no Pod carries `app=api-server`. Compare both sides, then fix the selector.

```bash
kubectl -n core get pods --show-labels
kubectl -n core patch service api -p '{"spec":{"selector":{"app":"api"}}}'
kubectl -n core get endpointslices -l kubernetes.io/service-name=api
```

#### Distractor Analysis
- **Why B is incorrect**: Pods without a readiness probe count as ready; the slice is empty because the selector matches no Pods.
- **Why C is incorrect**: DNS resolves correctly — the ClusterIP simply has no endpoints behind it.
- **Why D is incorrect**: A hand-made slice does not follow Pods as they come and go, and the broken selector remains.
</details>

---

### Question 6: CoreDNS detects a loop

On a new kubeadm cluster built on Ubuntu 24.04 nodes, the CoreDNS Pods are in `CrashLoopBackOff`. `kubectl -n kube-system logs -l k8s-app=kube-dns` shows:

```text
[FATAL] plugin/loop: Loop (127.0.0.1:40273 -> :53) detected for zone ".", see https://coredns.io/plugins/loop#troubleshooting. Query: "HINFO 4547991504243258144.3688648895315093531."
```

The kubelet configuration on the nodes was customized to `resolvConf: /etc/resolv.conf`, which contains `nameserver 127.0.0.53`. External names must keep resolving through the nodes' real upstream servers.

**What is the fix?**

- **A.** Remove the `loop` plugin from the Corefile, so that CoreDNS stops treating the forwarding path as a loop
- **B.** Replace `forward . /etc/resolv.conf` with `forward . 8.8.8.8` in the Corefile, so queries leave the node
- **C.** Scale the CoreDNS Deployment to one replica, so that replicas stop forwarding queries to each other
- **D.** Set the kubelet's `resolvConf` to `/run/systemd/resolve/resolv.conf`, then restart it and the CoreDNS Pods

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does the loop come from? CoreDNS Pods use `dnsPolicy: Default`, so they inherit the kubelet's `resolvConf`. That file names `127.0.0.53`, the systemd-resolved stub — and inside the CoreDNS Pod, a loopback address reaches CoreDNS itself. `/run/systemd/resolve/resolv.conf` lists the real upstream servers, which is why kubeadm uses it by default on systemd-resolved hosts.

```bash
grep resolvConf /var/lib/kubelet/config.yaml
cat /run/systemd/resolve/resolv.conf
sudo sed -i 's#^resolvConf:.*#resolvConf: /run/systemd/resolve/resolv.conf#' /var/lib/kubelet/config.yaml
sudo systemctl restart kubelet
kubectl -n kube-system rollout restart deployment coredns
```

#### Distractor Analysis
- **Why A is incorrect**: Removing `loop` only hides the symptom; queries keep circling until they time out, burning CPU and memory.
- **Why B is incorrect**: A hard-coded public resolver bypasses the nodes' real upstream servers, which the requirement forbids.
- **Why C is incorrect**: Each replica forwards to itself through `127.0.0.53`; a single replica loops exactly the same way.
</details>

---

### Question 7: Every node NotReady after kubeadm init

Right after `kubeadm init` and joining two workers, `kubectl get nodes` shows all three nodes `NotReady`, and the CoreDNS Pods are `Pending`. `kubectl describe node worker-1` reports `container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized`, and `/etc/cni/net.d/` is empty on every node.

**What brings the nodes to `Ready`?**

- **A.** Restart containerd on every node, so that it re-initializes the default bridge network it ships with
- **B.** Remove the `node.kubernetes.io/not-ready` taint from every node, so that CoreDNS can be scheduled
- **C.** Install a CNI plugin (for example Cilium or Calico) whose Pod CIDR matches `--pod-network-cidr`
- **D.** Re-run `kubeadm init` with `--pod-network-cidr`, because kubeadm installs a CNI only when it is set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Who writes `/etc/cni/net.d/`? The CNI plugin's own installer, usually a DaemonSet. kubeadm deliberately installs no Pod network; until a plugin is deployed, the runtime reports `NetworkReady=false`, the nodes stay `NotReady`, and CoreDNS cannot start.

```bash
kubectl -n kube-system get pods -o wide
ls /etc/cni/net.d/
kubectl get nodes
```
Run these after installing the plugin: its agent Pods become ready, a configuration file appears on every node, and the nodes turn `Ready`.

#### Distractor Analysis
- **Why A is incorrect**: containerd ships no active network configuration; restarting it changes nothing while `/etc/cni/net.d/` is empty.
- **Why B is incorrect**: The node lifecycle controller re-applies the taint while the network is not ready, and Pods still could not get IP addresses.
- **Why D is incorrect**: kubeadm never installs a CNI plugin; `--pod-network-cidr` only sets the range from which node Pod CIDRs are allocated.
</details>

---

### Question 8: ClusterIP fails from one node only

From Pods on `node-2`, `curl -m 3 http://10.96.120.15` (the ClusterIP of Service `orders`) times out, while `curl -m 3 http://10.244.2.43:8080` (one of its backend Pods, on another node) succeeds. The same ClusterIP request works from Pods on every other node. The cluster uses kube-proxy with a CNI that does not replace it.

**What do you check first?**

- **A.** CoreDNS, with `kubectl -n kube-system logs -l k8s-app=kube-dns`, because the Service's name is not resolving on that node
- **B.** kube-proxy on `node-2`, with `kubectl -n kube-system get pods -l k8s-app=kube-proxy -o wide` and that Pod's logs
- **C.** NetworkPolicies in the Service's namespace, because a policy is blocking all traffic coming from `node-2`
- **D.** The CNI agent on `node-2`, because Pod-to-Pod traffic leaving that node is no longer being routed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does the evidence separate? Pod-to-Pod traffic from `node-2` works, so the CNI is fine; only the ClusterIP fails, and only from `node-2`, so that node's Service translation is missing — and kube-proxy programs it per node.

```bash
kubectl -n kube-system get pods -l k8s-app=kube-proxy -o wide
kubectl -n kube-system logs "$(kubectl -n kube-system get pods -l k8s-app=kube-proxy --field-selector spec.nodeName=node-2 -o name)"
sudo nft list table ip kube-proxy | grep 10.96.120.15     # on node-2, nftables mode
```

#### Distractor Analysis
- **Why A is incorrect**: The test used the ClusterIP directly, so DNS was never involved.
- **Why C is incorrect**: A NetworkPolicy would also have blocked the direct Pod-IP request, which succeeded.
- **Why D is incorrect**: The direct Pod-to-Pod request from `node-2` worked, so Pod networking on that node is fine.
</details>

---

### Question 9: Exit code 127

Pod `report-gen` is in `CrashLoopBackOff`. `kubectl describe pod report-gen` shows `Last State: Terminated`, `Reason: Error`, `Exit Code: 127`, and `kubectl logs report-gen --previous` prints `/bin/sh: 1: /app/run-report.sh: not found`. The image's scripts live in `/opt/app/`.

**What does the exit code indicate, and what is the fix?**

- **A.** 127 means the container was OOM-killed; raise the memory limit so that the script can load
- **B.** 127 means the container received SIGTERM; lengthen `terminationGracePeriodSeconds`
- **C.** 127 means the liveness probe failed; increase the probe's `failureThreshold` and `periodSeconds`
- **D.** 127 means the command was not found; point `command`/`args` at the script under `/opt/app/`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you read exit codes? Values above 128 mean "killed by signal (code − 128)": 137 is SIGKILL (OOM kill or forced stop) and 143 is SIGTERM. Small values come from the process itself; shells use 127 for "command not found" and 126 for "found but not executable". The log confirms that the path is wrong.

```bash
kubectl get pod report-gen -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
kubectl debug report-gen -it --copy-to=report-gen-debug --container=report-gen -- sh -c 'ls -l /opt/app/'
```

#### Distractor Analysis
- **Why A is incorrect**: An OOM kill shows `Reason: OOMKilled` with exit code 137.
- **Why B is incorrect**: SIGTERM produces exit code 143, and the log already names a missing file.
- **Why C is incorrect**: A failed liveness probe produces `Liveness probe failed` events and typically exit code 137 or 143, not 127.
</details>

---

### Question 10: 503s from a healthy-looking backend

Requests through the Gateway route for `/shop` return `503`. The HTTPRoute is `Accepted` with `ResolvedRefs: True`. The EndpointSlice of Service `storefront` lists all three Pod IPs, each with `conditions.ready: false`; the Pods are `Running` but `0/1` ready, with events `Readiness probe failed: HTTP probe failed with statuscode: 404`. The app serves its health check at `/healthz`, while the probe uses `path: /health`. Traffic must keep being withheld from Pods whose health check fails.

**What fixes the 503s?**

- **A.** Change the readiness probe's `path` to `/healthz`, so the Pods become ready and receive traffic again
- **B.** Remove the readiness probe, so that the Pods count as ready as soon as their containers have started
- **C.** Add `publishNotReadyAddresses: true` to the Service, so that the Gateway routes to the Pods anyway
- **D.** Restart the Gateway controller's Pods, because the controller cached endpoints from before the rollout

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why a 503 when the Pods are running? The Gateway routes only to ready endpoints, and all three are `ready: false`. The probe requests `/health`, which returns 404, so the kubelet never marks the Pods ready.

```bash
kubectl -n shop patch deployment storefront --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/healthz"}]'
kubectl -n shop rollout status deployment storefront
kubectl -n shop get endpointslices -l kubernetes.io/service-name=storefront -o jsonpath='{.items[*].endpoints[*].conditions.ready}'
```

#### Distractor Analysis
- **Why B is incorrect**: Traffic would flow, but Pods would keep receiving requests even when unhealthy, which the requirement forbids.
- **Why C is incorrect**: Publishing not-ready addresses also sends traffic to Pods whose health check fails.
- **Why D is incorrect**: The controller reads live EndpointSlices; every endpoint really is not ready, so a restart changes nothing.
</details>

---
