# Domain 5 — Quiz 2: Worker Nodes, Kubelet, Container Runtime & Node Conditions

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 30% (Troubleshooting)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: The kubelet will not even start

Worker `node-2` is `NotReady`. On the node, `systemctl status kubelet` shows:

```text
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: activating (auto-restart) (Result: exit-code)
    Process: 48211 ExecStart=/usr/local/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS (code=exited, status=203/EXEC)
```

`which kubelet` prints `/usr/bin/kubelet`.

**Which fix brings the kubelet back?**

- **A.** Reinstall the package with `apt-get install --reinstall kubelet`, because exit status 203 means a corrupted binary
- **B.** Fix `ExecStart` in `10-kubeadm.conf` to `/usr/bin/kubelet`, then run `systemctl daemon-reload` and restart the kubelet
- **C.** Fix `ExecStart` in `10-kubeadm.conf` to `/usr/bin/kubelet`, then run `systemctl restart kubelet` without any reload
- **D.** Run `kubeadm join` again on the node, because status 203 means the kubelet's bootstrap credentials are missing

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `203/EXEC` mean? systemd could not execute the `ExecStart` program at all — almost always a wrong path. The drop-in points at `/usr/local/bin/kubelet`, but the binary lives at `/usr/bin/kubelet`. After editing a unit or drop-in, systemd must reload its configuration before the restart.

```bash
sudo sed -i 's#/usr/local/bin/kubelet#/usr/bin/kubelet#' /usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf
sudo systemctl daemon-reload
sudo systemctl restart kubelet
systemctl is-active kubelet
```

#### Distractor Analysis
- **Why A is incorrect**: The binary is intact at `/usr/bin/kubelet`, and a reinstall keeps the locally edited drop-in, so the wrong path stays.
- **Why C is incorrect**: Without `daemon-reload`, systemd keeps using the cached unit definition, so the restart fails the same way.
- **Why D is incorrect**: Bootstrap problems show up as authentication errors from a *running* kubelet; status 203 means it never started.
</details>

---

### Question 2: The runtime socket is missing

Worker `node-3` is `NotReady`. `journalctl -u kubelet -n 20` repeats:

```text
E1209 11:02:44.581233    5120 run.go:72] "command failed" err="failed to run Kubelet: validate service connection: validate CRI v1 runtime API for endpoint \"unix:///run/containerd/containerd.sock\": rpc error: code = Unavailable desc = connection error: desc = \"transport: Error while dialing: dial unix /run/containerd/containerd.sock: connect: no such file or directory\""
```

**What do you check and do first?**

- **A.** Re-run `kubeadm join`, because the kubelet lost its CRI configuration when the node rebooted
- **B.** Change the kubelet's `containerRuntimeEndpoint` to `unix:///run/crio/crio.sock`, the default socket
- **C.** Restart the kubelet, because it caches a stale socket path from before the node rebooted
- **D.** Check `systemctl status containerd`; start and enable it, then confirm with `crictl info`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does "no such file or directory" on a socket mean? Nothing is listening: containerd is not running — or it crashed at startup, in which case its journal says why (often a broken `/etc/containerd/config.toml`). The kubelet cannot run Pods without its CRI runtime.

```bash
systemctl status containerd
sudo journalctl -u containerd -n 30
sudo systemctl enable --now containerd
sudo crictl info | head -n 20
sudo systemctl restart kubelet
```

#### Distractor Analysis
- **Why A is incorrect**: The kubelet's configuration is intact; the socket is missing because the runtime is not running.
- **Why B is incorrect**: The node runs containerd; pointing the kubelet at a CRI-O socket that does not exist fails the same way.
- **Why C is incorrect**: A restart repeats the same dial, and nothing creates the socket until containerd runs.
</details>

---

### Question 3: A new worker with swap enabled

A newly added worker never registers. The kubelet log shows `failed to run Kubelet: running with swap on is not supported, please disable swap or set --fail-swap-on flag to false`. The cluster standard is that nodes run without swap, and the fix must survive reboots.

**Which fix meets the standard?**

- **A.** Run `sudo swapoff -a` and comment out the swap entry in `/etc/fstab`, then restart the kubelet
- **B.** Run `sudo swapoff -a` and restart the kubelet, because `swapoff` changes persist across reboots
- **C.** Set `failSwapOn: false` in `/var/lib/kubelet/config.yaml`, then restart the kubelet
- **D.** Set `vm.swappiness=0` in `/etc/sysctl.d/k8s.conf` and apply it with `sysctl --system`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which part is "now" and which part is "after reboot"? `swapoff -a` disables swap immediately; commenting out the fstab entry keeps it off after the next boot. (If swap comes from a systemd swap unit or zram, mask that unit instead.)

```bash
sudo swapoff -a
sudo sed -i '/\sswap\s/ s/^#*/#/' /etc/fstab
swapon --show
sudo systemctl restart kubelet
```

#### Distractor Analysis
- **Why B is incorrect**: `swapoff` lasts only until the next boot, when the fstab entry enables swap again.
- **Why C is incorrect**: The kubelet would start, but the node would keep running with swap — against the standard.
- **Why D is incorrect**: Swappiness only discourages swapping; swap stays enabled, so the kubelet still refuses to start.
</details>

---

### Question 4: A kubelet dialing an old API address

The control-plane endpoint moved from 10.0.0.99 to a load balancer at `k8s-api.internal:6443`, and every component was updated except worker `node-4`, which is now `NotReady`. Its kubelet log repeats `"Unable to register node with API server" err="Post \"https://10.0.0.99:6443/api/v1/nodes\": dial tcp 10.0.0.99:6443: connect: no route to host"`.

**Which file must you correct on `node-4`?**

- **A.** `/var/lib/kubelet/config.yaml`, whose `clusterDNS` field tells the kubelet where the API server lives
- **B.** `/etc/kubernetes/manifests/kube-apiserver.yaml`, so that the API server advertises the new endpoint
- **C.** `/etc/kubernetes/kubelet.conf`, whose `server:` field holds the API endpoint, then restart the kubelet
- **D.** `/etc/kubernetes/bootstrap-kubelet.conf`, the kubeconfig the kubelet uses for all API calls after joining

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which kubeconfig does a running kubelet use? `/etc/kubernetes/kubelet.conf` (passed with `--kubeconfig`); its `server:` still points at the old address. The API server certificate already covers `k8s-api.internal`, because every other component works through it.

```bash
sudo grep -n 'server:' /etc/kubernetes/kubelet.conf
sudo sed -i 's#server: https://10.0.0.99:6443#server: https://k8s-api.internal:6443#' /etc/kubernetes/kubelet.conf
sudo systemctl restart kubelet
kubectl get node node-4
```

#### Distractor Analysis
- **Why A is incorrect**: `clusterDNS` is the DNS Service IP written into Pods' `resolv.conf`; it plays no role in reaching the API server.
- **Why B is incorrect**: Worker nodes run no API server, and the kubelet dials whatever its own kubeconfig says.
- **Why D is incorrect**: The bootstrap kubeconfig is used only for the initial TLS bootstrap, and kubeadm removes it after the join.
</details>

---

### Question 5: OOMKilled every few minutes

The single Pod of Deployment `importer` in namespace `etl` restarts every few minutes. `kubectl -n etl describe pod -l app=importer` shows `Last State: Terminated`, `Reason: OOMKilled`, `Exit Code: 137`, with `limits.memory: 256Mi`. `kubectl -n etl top pod -l app=importer --containers` shows the container at 250Mi shortly before each restart, and the node reports `MemoryPressure=False`. The job legitimately needs about 400Mi.

**What fixes the restarts?**

- **A.** Add a liveness probe with a longer `initialDelaySeconds`, so that the kubelet stops restarting the container
- **B.** Raise the node's `evictionHard` `memory.available` threshold, so the kubelet evicts other Pods first
- **C.** Raise the container's CPU limit, because the kernel OOM-kills processes that are throttled for too long
- **D.** Raise the container's memory limit (and its request) to about 512Mi, safely above the job's real working set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who killed the container? The kernel, because the container's cgroup hit its own 256Mi limit (`OOMKilled`; exit code 137 = 128 + SIGKILL). The node is not under pressure, so this is not an eviction — the limit is simply below what the job needs.

```bash
kubectl -n etl top pod -l app=importer --containers
kubectl -n etl set resources deployment importer -c importer --requests=memory=512Mi --limits=memory=512Mi
kubectl -n etl get pods -l app=importer -w
```

#### Distractor Analysis
- **Why A is incorrect**: Probes do not cause `OOMKilled`; the kernel kills the container when it exceeds its memory limit.
- **Why B is incorrect**: Node-level eviction handles node memory pressure (status `Evicted`); this container dies at its own cgroup limit while the node is fine.
- **Why C is incorrect**: CPU limits throttle but never kill; out-of-memory kills come from memory limits.
</details>

---

### Question 6: DiskPressure on a half-empty disk

Worker `node-5` reports `DiskPressure=True`, carries the taint `node.kubernetes.io/disk-pressure:NoSchedule`, and Pods are being evicted. `df -h /var` shows the filesystem only 41% full. The kubelet's eviction events mention `nodefs.inodesFree`.

**What should you run next to find the cause?**

- **A.** `sudo crictl rmi --prune`, because unused images are filling the node's image filesystem
- **B.** `df -i /var`, then `sudo du --inodes -x /var | sort -n | tail` to find where the files are
- **C.** `sudo journalctl --vacuum-size=200M`, because the journal is consuming the space on `/var`
- **D.** `kubectl taint nodes node-5 node.kubernetes.io/disk-pressure:NoSchedule-` to lift the taint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Disk pressure has two signals: bytes (`nodefs.available`) and inodes (`nodefs.inodesFree`). Bytes are fine here, so millions of tiny files have exhausted the inode table. `df -i` confirms it, and `du --inodes` finds the directory responsible — often an application writing small files into an `emptyDir` or a log directory.

```bash
df -i /var
sudo du --inodes -x /var | sort -n | tail -n 5
```

#### Distractor Analysis
- **Why A is incorrect**: Pruning images frees bytes on the image filesystem, while the signal here is inodes on the node filesystem.
- **Why C is incorrect**: Vacuuming the journal frees bytes held in a few large files, not the exhausted inodes.
- **Why D is incorrect**: The kubelet re-applies the taint while the condition is true, and evictions continue.
</details>

---

### Question 7: Finding the busiest Pod

Task: in namespace `shop`, find the Pod labeled `app=api` that is currently using the most CPU and write only its name to `/opt/top-api-pod.txt`. metrics-server is installed and working.

**Which command does this?**

- **A.** `kubectl top pod -n shop -l app=api --sort-by=cpu --no-headers | head -n 1 | awk '{print $1}' > /opt/top-api-pod.txt`
- **B.** `kubectl top pod -n shop -l app=api --sort-by=cpu --no-headers | tail -n 1 | awk '{print $1}' > /opt/top-api-pod.txt`
- **C.** `kubectl get pods -n shop -l app=api --sort-by=.spec.containers[0].resources.requests.cpu -o name | tail -n 1 > /opt/top-api-pod.txt`
- **D.** `kubectl top node --sort-by=cpu --no-headers | head -n 1 | awk '{print $1}' > /opt/top-api-pod.txt`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does "currently using" mean? Live usage from the Metrics API — `kubectl top` — not requests. `kubectl top --sort-by=cpu` lists the heaviest Pod first, so the first line without headers holds the answer.

```bash
kubectl top pod -n shop -l app=api --sort-by=cpu
cat /opt/top-api-pod.txt
```

#### Distractor Analysis
- **Why B is incorrect**: `kubectl top` sorts in descending order, so `tail` picks the Pod using the *least* CPU.
- **Why C is incorrect**: Requests are reservations, not usage, and `-o name` also writes a `pod/` prefix.
- **Why D is incorrect**: It ranks nodes, not Pods, and writes a node name to the file.
</details>

---

### Question 8: PIDPressure from a fork-happy image

Worker `node-6` intermittently reports `PIDPressure=True`. You trace it to Pods of a buggy batch image that spawn thousands of processes, starving every other Pod on the node. Until the image is fixed, no single Pod on any worker may create more than 4096 processes.

**Which configuration enforces this?**

- **A.** `resources.limits.pids: 4096` in the batch Pods' container specs, enforced through the kubelet's PID cgroup
- **B.** `kernel.pid_max = 4096` in `/etc/sysctl.d/` on each worker, which caps the processes in each Pod
- **C.** `podPidsLimit: 4096` in each worker's kubelet configuration, followed by a restart of the kubelet
- **D.** A LimitRange in the batch namespace with `max: {pids: "4096"}` applying to each container

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where are per-Pod process limits set? In the kubelet: `podPidsLimit` caps the PID cgroup of every Pod on that node. Kubernetes has no per-container `pids` resource.

```bash
echo 'podPidsLimit: 4096' | sudo tee -a /var/lib/kubelet/config.yaml
sudo systemctl restart kubelet
```
On kubeadm clusters, also add the field to the `kubelet-config` ConfigMap so that future joins and upgrades keep it.

#### Distractor Analysis
- **Why A is incorrect**: `pids` is not a valid container resource name, so the API server rejects the Pod spec.
- **Why B is incorrect**: `pid_max` limits the whole node, which would starve the node itself; it does not isolate Pods.
- **Why D is incorrect**: LimitRange covers CPU, memory, storage and extended resources; there is no `pids` resource to limit.
</details>

---

### Question 9: logs and exec time out, Pods work

`kubectl get pods -o wide` works, but `kubectl logs web-6d4c` and `kubectl exec -it web-6d4c -- sh` both fail with `Error from server: Get "https://10.0.0.22:10250/containerLogs/default/web-6d4c/web": dial tcp 10.0.0.22:10250: i/o timeout`. The Pods on `node-2` (10.0.0.22) serve traffic normally, and `node-2` is `Ready`.

**What is the cause?**

- **A.** The Pod's container has written no output yet, so the API server times out waiting for log lines
- **B.** The control plane cannot reach the kubelet's port 10250 on `node-2`; a firewall rule is blocking it
- **C.** The kubelet on `node-2` has stopped, so log and exec requests can no longer be served there
- **D.** The user lacks RBAC permission on `pods/log` and `pods/exec`, so the API server drops the request

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Who serves logs and exec? The API server proxies them to the kubelet's HTTPS port 10250 on the Pod's node. An `i/o timeout` to that address means packets are dropped between the control plane and `node-2`. The node still looks `Ready` because the kubelet connects *outbound* to the API server, and that path works.

```bash
nc -vz -w 3 10.0.0.22 10250                                   # from cp1
sudo ufw status numbered                                      # on node-2
sudo ufw allow from 10.0.0.0/24 to any port 10250 proto tcp   # on node-2
```

#### Distractor Analysis
- **Why A is incorrect**: An empty log returns immediately with no lines; it never produces a dial timeout to the node.
- **Why C is incorrect**: A stopped kubelet would turn `node-2` `NotReady` within about a minute; it is `Ready`.
- **Why D is incorrect**: RBAC denials are immediate `Forbidden` responses from the API server, not dial timeouts.
</details>

---

### Question 10: Logs that disappear too quickly

Developers complain that `kubectl logs` for a chatty container returns only about the last 10Mi of output, and older lines vanish within minutes. The nodes use the kubelet defaults. You must keep up to 50Mi per log file and five files per container on every worker.

**Which change does this?**

- **A.** Add `--tail=-1 --limit-bytes=262144000` to every `kubectl logs` call, so that all retained output is shown
- **B.** Configure `logrotate` for `/var/log/containers/*.log` on each worker with `size 50M` and `rotate 5`
- **C.** Set `max-size: 50m` and `max-file: 5` under `log-opts` in containerd's `config.toml` on every worker
- **D.** Set `containerLogMaxSize: 50Mi` and `containerLogMaxFiles: 5` in each kubelet's config, then restart it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who rotates container logs on a CRI node? The **kubelet**, with defaults of `containerLogMaxSize: 10Mi` and `containerLogMaxFiles: 5`. `kubectl logs` reads only the current file, so the visible history is capped by the maximum file size.

```bash
sudo tee -a /var/lib/kubelet/config.yaml <<'EOF'
containerLogMaxSize: 50Mi
containerLogMaxFiles: 5
EOF
sudo systemctl restart kubelet
sudo ls -lh /var/log/pods/
```
Edit the fields instead of appending if they already exist, and on kubeadm clusters also update the `kubelet-config` ConfigMap.

#### Distractor Analysis
- **Why A is incorrect**: Client flags can only return what the kubelet still serves — the current file, capped at 10Mi.
- **Why B is incorrect**: The kubelet owns the rotation of these files, an external `logrotate` fights it, and `/var/log/containers` holds only symlinks.
- **Why C is incorrect**: `log-opts` with `max-size` and `max-file` are Docker daemon settings; containerd's CRI plugin leaves log rotation to the kubelet.
</details>

---
