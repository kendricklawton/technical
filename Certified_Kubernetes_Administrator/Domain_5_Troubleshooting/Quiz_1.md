# Domain 5 — Quiz 1: Control Plane, API Server & etcd Failure Triage

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 30% (Troubleshooting)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: The API server refuses connections

On control-plane node `cp1` (kubeadm, containerd), every `kubectl` command fails with `The connection to the server 10.0.0.10:6443 was refused - did you specify the right host or port?` The kubelet service is `active (running)`. You need to see why kube-apiserver is not serving.

**Which commands show kube-apiserver's own error output?**

- **A.** `kubectl -n kube-system logs kube-apiserver-cp1 --previous`, which shows the crashed container's last output
- **B.** `sudo systemctl status kube-apiserver` and `sudo journalctl -u kube-apiserver`, for the unit kubeadm installs
- **C.** `sudo crictl ps -a --name kube-apiserver` to get the container ID, then `sudo crictl logs` with that ID
- **D.** `sudo journalctl -u containerd`, because containerd records the standard output of every container it runs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why can't `kubectl` help? `kubectl logs` is served through the API server — the very component that is down. kube-apiserver is a static Pod that the kubelet runs through containerd, so ask the runtime directly; the same output also sits in files under `/var/log/pods/`.

```bash
sudo crictl ps -a --name kube-apiserver
sudo crictl logs --tail 30 "$(sudo crictl ps -a --name kube-apiserver -q | head -n 1)"
sudo ls /var/log/pods/ | grep kube-apiserver
```

#### Distractor Analysis
- **Why A is incorrect**: `kubectl logs` needs the API server, which is refusing connections.
- **Why B is incorrect**: kubeadm runs kube-apiserver as a static Pod, not as a systemd unit; no `kube-apiserver` service exists.
- **Why D is incorrect**: containerd's journal holds the runtime's own messages; container output goes to the log files under `/var/log/pods/`, which `crictl logs` reads.
</details>

---

### Question 2: The API server cannot reach etcd

After someone edited `/etc/kubernetes/manifests/kube-apiserver.yaml` on `cp1`, the API server container restarts every few seconds. Its `crictl logs` output ends with:

```text
W1209 10:42:11.120473       1 logging.go:55] [core] grpc: addrConn.createTransport failed to connect to {Addr: "127.0.0.1:2397"}. Err: connection error: desc = "transport: Error while dialing: dial tcp 127.0.0.1:2397: connect: connection refused"
F1209 10:42:31.120711       1 instance.go:226] Error creating leases: error creating storage factory: context deadline exceeded
```

The etcd static Pod on `cp1` is running and healthy, and etcd's configuration must stay exactly as kubeadm generated it.

**What is the fix?**

- **A.** Correct the flag to `--etcd-servers=https://127.0.0.1:2379` in the manifest and let the kubelet recreate the Pod
- **B.** Add port 2397 to etcd's `--listen-client-urls`, so that etcd also listens on the very port the API server is dialing
- **C.** Run `kubectl -n kube-system delete pod kube-apiserver-cp1`, so that the kubelet recreates it from the manifest
- **D.** Run `sudo systemctl restart kubelet`, because the kubelet caches the static Pod definition from before the edit

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does the log say? The API server dials etcd on port **2397** — the edit introduced a typo, while kubeadm's etcd serves clients on 2379. Fix the flag; the kubelet watches the manifest directory and recreates the static Pod by itself.

```bash
sudo grep -n 'etcd-servers' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo sed -i 's#--etcd-servers=https://127.0.0.1:2397#--etcd-servers=https://127.0.0.1:2379#' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo crictl ps --name kube-apiserver
kubectl get --raw='/readyz?verbose' | grep etcd
```

#### Distractor Analysis
- **Why B is incorrect**: It changes etcd, which must stay as generated, and leaves the API server's wrong flag in place.
- **Why C is incorrect**: With the API server down, `kubectl` cannot delete anything — and deleting a mirror Pod never changes the manifest.
- **Why D is incorrect**: The kubelet re-reads manifests on its own; a restart just recreates the same broken container.
</details>

---

### Question 3: The whole control plane vanished

After an administrator "tidied up" `/var/lib/kubelet/config.yaml` on `cp1` and restarted the kubelet, no control-plane containers run there: `crictl ps -a` shows only `kube-proxy` and the CNI agent. The files in `/etc/kubernetes/manifests/` are unchanged, and the kubelet log contains no parse errors for them.

**What should you check and fix?**

- **A.** Run `kubeadm init phase control-plane all` to regenerate the manifests, because the kubelet rejected the old ones
- **B.** Restart containerd, because the control-plane containers were dropped from its state when the kubelet restarted
- **C.** Check `/etc/kubernetes/kubelet.conf`, because the kubelet needs working API access before it can start any static Pods
- **D.** Check `staticPodPath` in `/var/lib/kubelet/config.yaml`; set it to `/etc/kubernetes/manifests` and restart the kubelet

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does the kubelet learn about static Pods? From `staticPodPath` in its configuration file, which kubeadm sets to `/etc/kubernetes/manifests`. If that line is removed or mistyped, the kubelet watches nothing and every control-plane Pod disappears, even though the manifests are intact.

```bash
sudo grep -n staticPodPath /var/lib/kubelet/config.yaml
sudo vi /var/lib/kubelet/config.yaml          # staticPodPath: /etc/kubernetes/manifests
sudo systemctl restart kubelet
sudo crictl ps --name 'kube-apiserver|etcd'
```

#### Distractor Analysis
- **Why A is incorrect**: The manifests are fine; regenerating them changes nothing while the kubelet is not watching that directory.
- **Why B is incorrect**: containerd only runs what the kubelet asks for; restarting it does not make the kubelet read the manifests.
- **Why C is incorrect**: Static Pods start from local files without the API server — that is how the control plane bootstraps itself.
</details>

---

### Question 4: Deployments that never create Pods

`kubectl create deployment web --image=nginx:alpine --replicas=3` succeeds, but `kubectl get rs,pods -l app=web` returns nothing, even minutes later. Existing Pods keep running, and Pods created directly with `kubectl run` are scheduled and started normally.

**Which component should you investigate first, and how?**

- **A.** kube-scheduler: `kubectl -n kube-system logs kube-scheduler-cp1`, because new Pods are not being placed
- **B.** kube-controller-manager: `kubectl -n kube-system get pods -l component=kube-controller-manager` and its logs
- **C.** The workers' kubelets: check `journalctl -u kubelet`, because the nodes are not reporting the newly created Pods
- **D.** etcd: `etcdctl endpoint health`, because the Deployment object was not persisted to the datastore

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which component turns a Deployment into a ReplicaSet and Pods? The deployment and replicaset controllers inside **kube-controller-manager**. Objects stored but never reconciled point to the controller manager; Pods that exist but stay `Pending` point to the scheduler.

```bash
kubectl -n kube-system get pods -l component=kube-controller-manager
kubectl -n kube-system logs kube-controller-manager-cp1 --tail=30
sudo grep -n kubeconfig /etc/kubernetes/manifests/kube-controller-manager.yaml
```

#### Distractor Analysis
- **Why A is incorrect**: The scheduler places Pods that exist; here no ReplicaSet or Pod was ever created, and `kubectl run` Pods are scheduled fine.
- **Why C is incorrect**: A kubelet runs Pods already bound to its node; there are no Pods to run.
- **Why D is incorrect**: The `create` call succeeded, so the Deployment was stored; etcd is serving reads and writes.
</details>

---

### Question 5: Pending Pods without a single event

New Pods in every namespace stay `Pending`. `kubectl describe pod` shows `Node: <none>` and no events at all — not even `FailedScheduling`. Nodes are `Ready` with plenty of free capacity, and ReplicaSets are creating Pods normally.

**What is the most likely cause, and how do you confirm it?**

- **A.** kube-scheduler is not running: `kubectl -n kube-system get pods -l component=kube-scheduler`, then its logs
- **B.** The nodes are tainted: `kubectl describe nodes | grep Taints`, because tainted nodes produce no events
- **C.** A ResourceQuota is exhausted: `kubectl describe quota`, because quotas block scheduling silently
- **D.** kube-controller-manager is down: check its logs, because it binds each new Pod to a node right after creation

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Who binds Pods to nodes and writes `FailedScheduling` events? Only the scheduler. When Pods exist, nothing binds them, and nothing even reports a failure, the scheduler is not running (or no instance holds the leader lease).

```bash
kubectl -n kube-system get pods -l component=kube-scheduler
kubectl -n kube-system logs kube-scheduler-cp1 --tail=30
kubectl -n kube-system get lease kube-scheduler -o jsonpath='{.spec.holderIdentity}'
```

#### Distractor Analysis
- **Why B is incorrect**: Taints and other filter failures produce `FailedScheduling` events that list why nodes were rejected.
- **Why C is incorrect**: An exhausted quota rejects the Pod at creation time, so it would never exist as `Pending`.
- **Why D is incorrect**: Binding is the scheduler's job, and the controller manager is clearly working, because ReplicaSets create Pods.
</details>

---

### Question 6: An authenticated etcd health check

You suspect that etcd on `cp1` (kubeadm stacked etcd, client URL `https://127.0.0.1:2379`) is unhealthy. Each option below runs `etcdctl --endpoints=https://127.0.0.1:2379` with different TLS flags, followed by `endpoint health`.

**Which TLS flags make the health check succeed?**

- **A.** `--cacert=/etc/kubernetes/pki/ca.crt --cert=/etc/kubernetes/pki/apiserver-kubelet-client.crt --key=/etc/kubernetes/pki/apiserver-kubelet-client.key`
- **B.** `--cacert=/etc/kubernetes/pki/etcd/ca.crt` alone, because verifying the server's certificate is all that TLS needs
- **C.** `--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key`
- **D.** `--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver.crt --key=/etc/kubernetes/pki/apiserver.key`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which CA signs what in a kubeadm cluster? etcd has its **own** CA (`/etc/kubernetes/pki/etcd/ca.crt`), and it runs with `--client-cert-auth=true`, so the client must verify the server with that CA **and** present a certificate signed by it. kubeadm's `etcd/server.crt` carries client-auth usage too, so it works for `etcdctl`.

```bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
# https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 9.8ms
```

#### Distractor Analysis
- **Why A is incorrect**: The Kubernetes CA cannot verify etcd's server certificate, and a certificate from that CA is not accepted as an etcd client.
- **Why B is incorrect**: etcd requires a client certificate, so the handshake is rejected without one.
- **Why D is incorrect**: `apiserver.crt` is signed by the Kubernetes CA, not the etcd CA, so etcd rejects it as a client certificate.
</details>

---

### Question 7: mvcc: database space exceeded

Writes fail with `etcdserver: mvcc: database space exceeded`, and `etcdctl endpoint status -w table` (with the usual TLS flags) shows a 2.1 GB database with alarm `NOSPACE` on the single etcd member; the quota is the default 2 GiB. The controller bug that created millions of objects has been fixed and the objects deleted.

**Which sequence restores writes?**

- **A.** Restart the etcd static Pod; the alarm clears on startup and old revisions are compacted automatically
- **B.** Compact to the current revision, run `etcdctl defrag`, then `etcdctl alarm disarm` (all with TLS flags)
- **C.** Run `etcdctl alarm disarm` on its own; once the alarm is gone, writes work again and the freed space is reused
- **D.** Raise `--quota-backend-bytes` to 8 GiB in the etcd manifest, after which the alarm clears by itself

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why do three steps matter? Compaction discards old revisions, defragmentation returns the freed pages to the filesystem so the database file shrinks below the quota, and only then can the `NOSPACE` alarm be disarmed without being raised again.

```bash
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
rev=$(etcdctl endpoint status -w json | grep -o '"revision":[0-9]*' | head -n 1 | cut -d: -f2)
etcdctl compaction "$rev"
etcdctl defrag
etcdctl alarm disarm
etcdctl endpoint status -w table
```

#### Distractor Analysis
- **Why A is incorrect**: Alarms are persisted by etcd and survive restarts, and compaction alone never shrinks the file — defragmentation does.
- **Why C is incorrect**: The database is still over quota, so etcd raises `NOSPACE` again immediately.
- **Why D is incorrect**: The alarm never clears by itself — it must be disarmed — and a bigger quota without compaction and defragmentation only postpones the problem.
</details>

---

### Question 8: A static Pod that leaves no trace

After editing `/etc/kubernetes/manifests/kube-scheduler.yaml` on `cp1`, the scheduler disappeared: `crictl ps -a --name kube-scheduler` shows no container at all — not even an exited one — and the mirror Pod is gone from `kubectl -n kube-system get pods`.

**Where will you find the reason?**

- **A.** `kubectl -n kube-system logs kube-scheduler-cp1 --previous`, which keeps the last container's output
- **B.** `sudo crictl logs` with the scheduler's last container ID, which the runtime keeps after removal
- **C.** `kubectl get events -n kube-system`, where the API server records each static Pod manifest it rejected
- **D.** `sudo journalctl -u kubelet | grep kube-scheduler.yaml`, where the kubelet reports files it cannot parse

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
If no container was ever created, who could have logged anything? Only the **kubelet**, which reads the file and failed to turn it into a Pod. Its journal names the file together with the YAML error and line number (for example `mapping values are not allowed in this context`).

```bash
sudo journalctl -u kubelet --since "10 min ago" | grep -i 'kube-scheduler.yaml'
kubectl create --dry-run=client -f /etc/kubernetes/manifests/kube-scheduler.yaml
```
The client-side dry run also points at the broken line.

#### Distractor Analysis
- **Why A is incorrect**: No Pod and no container exist for the new manifest, so there is nothing to show.
- **Why B is incorrect**: The runtime never created a container from the broken file, so it holds no log.
- **Why C is incorrect**: A file the kubelet cannot parse never becomes a Pod, so the API server sees no mirror Pod and records no event for it.
</details>

---

### Question 9: Metrics API not available

metrics-server was installed from its release manifest, but `kubectl top nodes` returns `error: Metrics API not available`. `kubectl get apiservice v1beta1.metrics.k8s.io` shows `AVAILABLE False (MissingEndpoints)`; the metrics-server Pod is `Running` but `0/1` ready, and its log repeats:

```text
"Failed to scrape node" err="Get \"https://10.0.0.21:10250/metrics/resource\": tls: failed to verify certificate: x509: cannot validate certificate for 10.0.0.21 because it doesn't contain any IP SANs" node="worker-1"
```

Security policy forbids disabling TLS verification anywhere.

**What fixes this?**

- **A.** Add `--kubelet-insecure-tls` to the metrics-server container args, so it skips kubelet certificate checks
- **B.** Start the kubelets with `--read-only-port=10255`, so that metrics-server can scrape them over plain HTTP
- **C.** Set `serverTLSBootstrap: true` in each kubelet's config, restart it, and approve the `kubelet-serving` CSRs
- **D.** Scale metrics-server to two replicas, so the APIService gets a ready endpoint while the other replica retries

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why does the scrape fail? By default each kubelet serves a self-signed certificate without its node IP in the SANs, so a verifying client rejects it. With `serverTLSBootstrap: true` the kubelet requests a serving certificate from the cluster CA (signer `kubernetes.io/kubelet-serving`) that includes its IPs and hostname; once approved, metrics-server can verify it.

```bash
# on every node (and in the kubelet-config ConfigMap so that joins and upgrades keep it)
echo 'serverTLSBootstrap: true' | sudo tee -a /var/lib/kubelet/config.yaml
sudo systemctl restart kubelet
# from the control plane, after checking each request's node name and IPs
kubectl get csr --field-selector spec.signerName=kubernetes.io/kubelet-serving
kubectl get csr --field-selector spec.signerName=kubernetes.io/kubelet-serving -o name | xargs kubectl certificate approve
kubectl top nodes
```

#### Distractor Analysis
- **Why A is incorrect**: It would work, but it disables certificate verification, which the policy forbids.
- **Why B is incorrect**: The read-only port is unauthenticated plain HTTP — disabled by default for that reason — and violates the policy just the same.
- **Why D is incorrect**: Every replica fails the same certificate check, so none of them becomes ready.
</details>

---

### Question 10: kubectl times out from a workstation

From your workstation, `kubectl get nodes` fails with `Unable to connect to the server: dial tcp 203.0.113.10:6443: i/o timeout`. On `cp1`, `kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes` works, and `sudo ss -ltnp | grep 6443` shows kube-apiserver listening on `*:6443`.

**What do you check next?**

- **A.** Firewall rules (cloud firewall or `ufw` on `cp1`) for TCP 6443 from your workstation to `203.0.113.10`
- **B.** The API server certificate's SANs, because a missing SAN for `203.0.113.10` produces this error
- **C.** The `client-certificate-data` in your kubeconfig, because an expired client certificate times out
- **D.** kube-apiserver's `--advertise-address`, because it must equal the server address in your kubeconfig

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does each failure look like? `connection refused` means the host answered but nothing listens on the port; `i/o timeout` means no answer at all — packets are dropped on the way (firewall, security group, routing); `x509` errors mean TLS started but the certificate did not verify; `Unauthorized` means the credentials were rejected. The API server is listening, so look at the path in between.

```bash
nc -vz -w 3 203.0.113.10 6443
sudo ufw status numbered
```

#### Distractor Analysis
- **Why B is incorrect**: A missing SAN fails the TLS handshake with an `x509` error; a timeout means the connection never reached TLS.
- **Why C is incorrect**: An expired client certificate is rejected after the connection is made, typically as `Unauthorized`; it never causes a timeout.
- **Why D is incorrect**: The API server listens on all addresses (`*:6443`); `--advertise-address` only sets the address published to cluster members and cannot drop your packets.
</details>

---
