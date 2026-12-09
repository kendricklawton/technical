# Domain 1 — Quiz 2: kubeadm Installation, Upgrades, HA Topologies & etcd Backup/Restore

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 25% (Cluster Architecture, Installation & Configuration)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Sizing a stacked etcd control plane

You are designing a kubeadm control plane with the **stacked etcd** topology (each control plane node runs an etcd member). The availability requirement says the cluster must keep accepting writes — etcd must keep quorum — if **any two** control plane nodes fail at the same time. Hardware is expensive, so the node count must be as small as possible.

**What is the minimum number of control plane nodes that meets the requirement?**

- **A.** Three nodes — quorum is 2, so after two failures the remaining member can still serve writes
- **B.** Four nodes — quorum is 2 with one spare member, so two simultaneous failures are tolerated
- **C.** Five nodes — quorum is 3, so the three survivors of a two-node failure still form a majority
- **D.** Six nodes — an even member count is needed so Raft leader elections can never end in a tie

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does Raft need to commit a write? A majority: quorum = ⌊N/2⌋ + 1, so fault tolerance = N − quorum.

| Members | Quorum | Failures tolerated |
| :---: | :---: | :---: |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | **2** |
| 6 | 4 | 2 |

Five is the smallest member count that survives two simultaneous failures.

#### Distractor Analysis
- **Why A is incorrect**: After two failures only one of three members remains, which is below the quorum of 2, so etcd stops accepting writes.
- **Why B is incorrect**: The quorum of a four-member cluster is 3, not 2; it tolerates only one failure — the same as three members, at higher cost.
- **Why D is incorrect**: Raft avoids ties through randomized election timeouts, not even counts; six members tolerate two failures but use one more node than five.
</details>

---

### Question 2: Package repository for a minor upgrade

Every node in a kubeadm cluster currently runs the previous minor release, and the target is v1.37.2. On `cp-01`, `sudo apt-get update && apt-cache madison kubeadm` lists only builds of the old minor. The repository file `/etc/apt/sources.list.d/kubernetes.list` contains:

```text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /
```

**What must you do so that the v1.37.2 kubeadm package can be installed from the official community repository?**

- **A.** Edit that line so its path ends in `/v1.37/deb/`, run `apt-get update`, and then install `kubeadm=1.37.2-1.1`
- **B.** Replace the URL with `https://pkgs.k8s.io/core:/stable/deb/ /`, a channel that always tracks the newest minor
- **C.** Run `apt-mark unhold kubeadm` first, because held packages are hidden from the `apt-cache madison` listing
- **D.** Run `kubeadm upgrade plan v1.37.2`, which downloads the target kubeadm binary from `dl.k8s.io` for you

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why can't apt see the new version? Each `pkgs.k8s.io` repository contains **exactly one minor version**, encoded in the path. Moving to the next minor therefore requires pointing the repository line at the new minor's path (the same signing key is used for every minor, so the keyring can stay):

```bash
sudo sed -i 's#/v1.36/deb/#/v1.37/deb/#' /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update && apt-cache madison kubeadm   # now lists 1.37.x builds
sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm=1.37.2-1.1 && sudo apt-mark hold kubeadm
```

#### Distractor Analysis
- **Why B is incorrect**: There is no version-less "latest" channel on `pkgs.k8s.io`; every repository path includes a minor version, so that URL returns errors.
- **Why C is incorrect**: `apt-mark hold` only blocks upgrades; held packages still appear in `apt-cache madison`. Unholding is needed for the install, but not for visibility.
- **Why D is incorrect**: `kubeadm upgrade plan` only reports available versions and component upgrades; it never downloads or replaces the kubeadm binary.
</details>

---

### Question 3: Upgrading the second control plane node

`cp-01` has finished `sudo kubeadm upgrade apply v1.37.2`. You are now on `cp-02`, the second node of a stacked-etcd HA control plane, and you have already upgraded its kubeadm package to `1.37.2-1.1`.

**Which command upgrades `cp-02`'s control plane components while preserving the cluster's stored kubeadm configuration and without repeating cluster-wide upgrade phases?**

- **A.** `sudo kubeadm upgrade apply v1.37.2`, repeating the first node's command so `cp-02` receives identical manifests
- **B.** `sudo kubeadm init phase control-plane all`, regenerating the static Pod manifests from the new binary's defaults
- **C.** Upgrade and restart the kubelet first; the new kubelet version rewrites the static Pod manifests on its own
- **D.** `sudo kubeadm upgrade node`, which upgrades this node's static Pods and kubelet configuration from cluster state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which steps are cluster-wide and which are per node? `kubeadm upgrade apply` runs **once**: it upgrades the first control plane node and performs cluster-wide work (uploading the new configuration, upgrading CoreDNS and kube-proxy, updating RBAC). Every other node — additional control plane nodes and workers — runs `kubeadm upgrade node`, which reads the `kubeadm-config` and `kubelet-config` ConfigMaps, rewrites this node's static Pod manifests (including its stacked etcd member), renews its certificates, and updates `/var/lib/kubelet/config.yaml`. After that: drain, upgrade kubelet/kubectl, restart the kubelet, uncordon.

#### Distractor Analysis
- **Why A is incorrect**: It re-executes the cluster-wide phases (addon upgrades and configuration upload) from a second node, which the documented procedure reserves for the first control plane node only.
- **Why B is incorrect**: Without the cluster's stored configuration it renders default manifests, dropping customizations such as `certSANs` and extra arguments, and it does not touch etcd or the kubelet configuration.
- **Why C is incorrect**: The kubelet only runs whatever manifests exist in `/etc/kubernetes/manifests`; it never generates or upgrades them.
</details>

---

### Question 4: Joining a worker after the bootstrap token expired

`worker-04` must join a kubeadm cluster that was initialized three months ago. The original `kubeadm init` output is gone, and `kubeadm token list` on `cp-01` prints nothing because the default 24-hour bootstrap token expired long ago.

**Which approach produces a working `kubeadm join` command with the LEAST manual assembly?**

- **A.** Run `kubeadm token generate` on `cp-01` and combine its output with a `sha256:` hash of `/etc/kubernetes/pki/ca.crt`
- **B.** Run `kubeadm token create --print-join-command` on `cp-01` and execute the printed command on `worker-04`
- **C.** Run `kubectl create token default -n kube-system --duration=24h` and pass that JWT to `kubeadm join --token`
- **D.** Reuse the old join command with `--discovery-token-unsafe-skip-ca-verification` so the token check is skipped

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a join actually need? A **bootstrap token stored in the cluster** (a `bootstrap.kubernetes.io/token` Secret named `bootstrap-token-<id>` in `kube-system`) plus the CA public-key hash for discovery pinning. `kubeadm token create --print-join-command` creates the token (24-hour TTL by default), computes the hash of `/etc/kubernetes/pki/ca.crt`, and prints the complete line:

```text
kubeadm join k8s-api.lab.internal:6443 --token 9a08jv.c0izixklcxtmnze7 --discovery-token-ca-cert-hash sha256:7c2e69131a36ae2a042a339b33381c6d0d43887e2de83720eff5359e26aec866
```

#### Distractor Analysis
- **Why A is incorrect**: `kubeadm token generate` only prints a random string locally; nothing is stored in `kube-system`, so the API server rejects it during TLS bootstrap.
- **Why C is incorrect**: That is a ServiceAccount JWT, not a bootstrap token in `<6 chars>.<16 chars>` format; kubeadm rejects it.
- **Why D is incorrect**: That flag only disables CA pinning during discovery; the expired token has already been deleted by the token cleaner, so authentication still fails (and security is weakened).
</details>

---

### Question 5: Taking an etcd snapshot on a kubeadm control plane

A nightly job on `cp-01` must back up the stacked etcd member to `/opt/backup/etcd-nightly.db` with `etcdctl snapshot save`. The etcd static Pod manifest contains `--listen-client-urls=https://127.0.0.1:2379,https://10.116.0.5:2379`, `--client-cert-auth=true`, `--trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt`, and `--cert-file=/etc/kubernetes/pki/etcd/server.crt`.

**Which flag set lets the snapshot succeed?**

- **A.** `--endpoints=https://127.0.0.1:2380 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/peer.crt --key=/etc/kubernetes/pki/etcd/peer.key`
- **B.** `--endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key`
- **C.** `--endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver.crt --key=/etc/kubernetes/pki/apiserver.key`
- **D.** `--endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Three things must line up: the **client port** (2379), a CA that verifies etcd's serving certificate (**the etcd CA**), and a client certificate **signed by the etcd CA** (required by `--client-cert-auth=true`). kubeadm's `etcd/server.crt` carries both server and client usages, so it works as the client identity (as would `etcd/healthcheck-client.crt`).

```bash
etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/backup/etcd-nightly.db
etcdutl snapshot status /opt/backup/etcd-nightly.db -w table
```

#### Distractor Analysis
- **Why A is incorrect**: Port 2380 is the peer (Raft replication) listener; it does not serve the client gRPC API that `snapshot save` calls.
- **Why B is incorrect**: The client certificate is valid, but `--cacert` points at the cluster CA, which cannot verify etcd's serving certificate, so the TLS handshake fails.
- **Why C is incorrect**: `apiserver.crt` is signed by the cluster CA, not the etcd CA, so etcd rejects it as an untrusted client certificate.
</details>

---

### Question 6: Restoring etcd from a snapshot

`cp-01` is the only control plane node. You must roll the cluster back to `/opt/backup/etcd-pre-change.db`, already verified with `etcdutl snapshot status`. The etcd manifest runs etcd with `--data-dir=/var/lib/etcd` and mounts the `etcd-data` volume (`hostPath: /var/lib/etcd`) at `/var/lib/etcd` inside the container.

**Which sequence brings the cluster back with the snapshot's data?**

- **A.** `etcdutl snapshot restore /opt/backup/etcd-pre-change.db --data-dir /var/lib/etcd-restore`, then point the `etcd-data` hostPath in `etcd.yaml` to `/var/lib/etcd-restore`
- **B.** `etcdutl snapshot restore /opt/backup/etcd-pre-change.db --data-dir /var/lib/etcd` while etcd runs, then wait for the kubelet to restart the etcd Pod
- **C.** `etcdutl snapshot restore /opt/backup/etcd-pre-change.db --data-dir /var/lib/etcd-restore`, then run `systemctl restart etcd` to load the new directory
- **D.** `etcdutl snapshot restore /opt/backup/etcd-pre-change.db --data-dir /var/lib/etcd-restore`, then change only the container's `--data-dir` flag to match

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Restore is an **offline** operation performed by `etcdutl` (the restore subcommand was removed from `etcdctl` in etcd 3.6); it writes a brand-new data directory. How does the running etcd learn about it? Through the static Pod manifest: changing the host side of the `etcd-data` volume makes the kubelet recreate the etcd Pod, which still sees the data at `/var/lib/etcd` inside the container, so `--data-dir` stays unchanged.

```bash
etcdutl snapshot restore /opt/backup/etcd-pre-change.db --data-dir /var/lib/etcd-restore
sudo sed -i 's#path: /var/lib/etcd$#path: /var/lib/etcd-restore#' /etc/kubernetes/manifests/etcd.yaml
crictl ps --name etcd    # new container; then: kubectl get pods -A
```
(On multi-node control planes, stop every kube-apiserver before restoring and restore every member.)

#### Distractor Analysis
- **Why B is incorrect**: `etcdutl snapshot restore` refuses to write into an existing data directory, and overwriting a live member's files would corrupt it anyway.
- **Why C is incorrect**: kubeadm runs etcd as a static Pod, not a systemd unit, so there is no `etcd.service`; nothing points etcd at the new directory either.
- **Why D is incorrect**: `/var/lib/etcd-restore` is not mounted into the container, so etcd starts a brand-new empty member in the container's writable layer — the cluster comes back empty.
</details>

---

### Question 7: Worker node upgrade order

The control plane already runs v1.37.2. Worker `worker-01` still runs kubeadm, kubelet, and kubectl `1.37.1`. You must upgrade it following the documented kubeadm procedure, keeping workloads off the node while the kubelet is replaced.

**Which sequence is correct?**

- **A.** Drain → upgrade kubeadm, kubelet, and kubectl → restart the kubelet → `kubeadm upgrade node` → uncordon
- **B.** Drain → `kubeadm upgrade node` with the old kubeadm → upgrade all three packages → restart the kubelet → uncordon
- **C.** Upgrade kubeadm → `kubeadm upgrade node` → drain → upgrade kubelet and kubectl → restart the kubelet → uncordon
- **D.** Upgrade kubeadm → `kubeadm upgrade node` → cordon → upgrade kubelet and kubectl → restart the kubelet → uncordon

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does each step depend on? `kubeadm upgrade node` must be run by the **new** kubeadm, because it writes the kubelet configuration for the target version. The node is then drained so workloads are evicted, and only then is the kubelet binary replaced and restarted so it starts with both the new binary and the new configuration:

```bash
sudo apt-get install -y kubeadm=1.37.2-1.1 && sudo kubeadm upgrade node
kubectl drain worker-01 --ignore-daemonsets --delete-emptydir-data     # from a control plane node
sudo apt-get install -y kubelet=1.37.2-1.1 kubectl=1.37.2-1.1
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon worker-01
```

#### Distractor Analysis
- **Why A is incorrect**: The kubelet restarts before `kubeadm upgrade node` writes the new `/var/lib/kubelet/config.yaml`, so it runs the new binary with the old configuration until yet another restart.
- **Why B is incorrect**: Running `kubeadm upgrade node` with the old binary performs the old version's logic; the per-node upgrade must be done by the target-version kubeadm.
- **Why D is incorrect**: Cordoning only blocks new scheduling; existing Pods stay on the node while the kubelet is replaced, violating the requirement to keep workloads off it.
</details>

---

### Question 8: Preflight failure on a fresh node

On a fresh Ubuntu 24.04 Droplet with containerd already running, `sudo kubeadm init` stops at preflight:

```text
[ERROR FileContent--proc-sys-net-ipv4-ip_forward]: /proc/sys/net/ipv4/ip_forward contents are not set to 1
```

**Which fix lets `kubeadm init` pass and keeps forwarding enabled after every reboot?**

- **A.** Run `iptables -P FORWARD ACCEPT`, which allows the kernel to route packets between interfaces, then re-run `kubeadm init`
- **B.** Add `net.ipv4.ip_forward = 1` to `/etc/sysctl.d/k8s.conf`, run `sudo sysctl --system`, then re-run `kubeadm init`
- **C.** Run `sudo sysctl -w net.ipv4.ip_forward=1`, which also writes the value to `/etc/sysctl.conf`, then re-run `kubeadm init`
- **D.** Load `br_netfilter` and list it in `/etc/modules-load.d/k8s.conf`, which turns on IPv4 forwarding at boot time

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which mechanism is both immediate *and* persistent? Files under `/etc/sysctl.d/` are applied at every boot by `systemd-sysctl`, and `sysctl --system` applies them right now, so the preflight check sees `1` and the value survives reboots. Kernel IPv4 forwarding is required for routing Pod and Service traffic between interfaces.

```bash
cat /proc/sys/net/ipv4/ip_forward   # 1
```

#### Distractor Analysis
- **Why A is incorrect**: That changes the netfilter FORWARD chain policy; it does not enable kernel forwarding, so `/proc/sys/net/ipv4/ip_forward` stays `0`.
- **Why C is incorrect**: `sysctl -w` changes only the running kernel; nothing is written to disk, so forwarding is disabled again after a reboot.
- **Why D is incorrect**: `br_netfilter` lets iptables see bridged traffic; it does not set `net.ipv4.ip_forward`, so the preflight error remains.
</details>

---

### Question 9: Choosing an HA etcd topology

A regulated platform requires that the failure of any single control plane host must **not** remove an etcd member — the API server tier and the datastore must be separate failure domains. You must follow kubeadm's HA guidance and use the fewest hosts that satisfy the requirement.

**Which topology and host count meet the requirement?**

- **A.** External etcd: three control plane hosts plus three dedicated etcd hosts, for six hosts in total
- **B.** Stacked etcd on three hosts, because each etcd member is isolated inside its own static Pod
- **C.** External etcd: three control plane hosts plus two dedicated etcd hosts, for five hosts in total
- **D.** Stacked etcd on five hosts, because the larger quorum isolates etcd from control plane failures

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where does each etcd member physically run? In a **stacked** topology every control plane host also hosts an etcd member, so losing the host always loses a member. Only the **external** topology separates the failure domains, and kubeadm's HA guidance calls for at least three control plane hosts and three etcd hosts (three members keep quorum through one failure).

#### Distractor Analysis
- **Why B is incorrect**: A static Pod shares the host with the API server; when the host fails, its etcd member fails with it.
- **Why C is incorrect**: A two-member etcd cluster has a quorum of 2, so losing either etcd host stops all writes — it is less available than a single member.
- **Why D is incorrect**: More stacked members improve fault tolerance, but every control plane host failure still removes an etcd member, which the requirement forbids.
</details>

---

### Question 10: Adding a control plane node the next day

Yesterday `cp-01` was initialized with `kubeadm init --control-plane-endpoint k8s-api.lab.internal:6443 --upload-certs`. Today, the saved control-plane join command fails on `cp-03` in the `download-certs` phase:

```text
error downloading the secret: Secret "kubeadm-certs" was not found in the "kube-system" Namespace
```

**Which recovery completes the join of `cp-03` with the LEAST manual certificate handling?**

- **A.** Copy `/etc/kubernetes/pki/ca.crt` to `cp-03` and rerun the join with `--discovery-token-unsafe-skip-ca-verification`
- **B.** Run `kubeadm certs renew all` on `cp-01`, which recreates the `kubeadm-certs` Secret and prints a new certificate key
- **C.** Rerun the join on `cp-03` without `--certificate-key`; kubeadm then generates the shared CA and keys locally
- **D.** On `cp-01` run `kubeadm init phase upload-certs --upload-certs`, then join with the new `--certificate-key` and token

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why did yesterday's command stop working? `--upload-certs` encrypts the shared CA, service-account, front-proxy, and etcd CA keys into the `kubeadm-certs` Secret, which is deleted after **two hours**; the certificate key only decrypts that Secret. Re-uploading creates a new Secret and prints a new key. The bootstrap token (24-hour TTL) has also expired, so print a fresh join line:

```bash
sudo kubeadm init phase upload-certs --upload-certs        # prints the new certificate key
sudo kubeadm token create --print-join-command             # then append on cp-03:
#   --control-plane --certificate-key <printed key>
```

#### Distractor Analysis
- **Why A is incorrect**: CA pinning is not what failed — the shared private keys are missing — and skipping verification only weakens discovery security.
- **Why B is incorrect**: `kubeadm certs renew` re-signs leaf certificates on `cp-01`; it uploads nothing and prints no certificate key.
- **Why C is incorrect**: Without `--certificate-key`, kubeadm expects you to copy the shared CA and key files to `cp-03` manually; it never creates a new CA for a joining control plane node.
</details>

---

### Question 11: kubeadm configuration API v1beta4

You are bootstrapping `cp-01` on a DigitalOcean Droplet whose private VPC address on `eth1` is `10.116.0.5`. `sudo kubeadm init --config kubeadm.yaml` fails while decoding this file:

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.116.0.5
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    node-ip: 10.116.0.5
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.37.2
controlPlaneEndpoint: k8s-api.lab.internal:6443
networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/12
apiServer:
  extraArgs:
    service-node-port-range: 30000-32000
```

**Which change makes this file valid for kubeadm v1.37 while keeping both settings?**

- **A.** Quote both values (`"10.116.0.5"` and `"30000-32000"`), because the decoder rejects unquoted IPs and ranges in `extraArgs`
- **B.** Convert both `extraArgs` maps into lists of `name`/`value` entries, the structure v1beta4 requires for extra arguments
- **C.** Move `node-ip` into a separate `KubeletConfiguration` document under its `extraArgs` field and keep `apiServer` unchanged
- **D.** Run `kubeadm config migrate --old-config kubeadm.yaml --new-config new.yaml` to convert the map-style arguments

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What changed in `kubeadm.k8s.io/v1beta4`? Every `extraArgs` field (API server, controller manager, scheduler, local etcd) and `nodeRegistration.kubeletExtraArgs` changed from a string map to a **list of `{name, value}` entries**, which also allows repeated flags:

```yaml
nodeRegistration:
  kubeletExtraArgs:
  - name: node-ip
    value: 10.116.0.5
```
and likewise `apiServer.extraArgs: [{name: service-node-port-range, value: "30000-32000"}]`.

#### Distractor Analysis
- **Why A is incorrect**: Quoting changes scalar types, not structure; a map is still not a list, so decoding fails the same way.
- **Why C is incorrect**: `KubeletConfiguration` has no `extraArgs` field, and `--node-ip` is a command-line flag that kubeadm passes through `kubeletExtraArgs`.
- **Why D is incorrect**: `migrate` converts files from an older API version; this file already declares v1beta4, so it fails on the same malformed fields.
</details>

---

### Question 12: Finishing an expired-certificate recovery

A kubeadm cluster has not been upgraded for 13 months. `kubectl get nodes` (using `~/.kube/config`, copied from `admin.conf` at install time) fails with `x509: certificate has expired or is not yet valid`. You ran `sudo kubeadm certs check-expiration` (most certificates expired) and `sudo kubeadm certs renew all`, which reported success — yet `kubectl` still fails the same way.

**Which remaining steps restore both the control plane components and your `kubectl` access?**

- **A.** Run `kubeadm init phase certs all` and then renew again, because `renew` only extends certificates that have not expired yet
- **B.** Restart the kubelet service; it reloads every control plane certificate from `/etc/kubernetes/pki` into the static Pods
- **C.** Restart the static control plane Pods (move their manifests out and back), then copy the renewed `admin.conf` to `~/.kube/config`
- **D.** Approve the pending kubelet CSRs with `kubectl certificate approve`, since expired kubelet client certificates block kubectl

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What did `renew all` actually change? Only **files on disk**. kube-apiserver, kube-controller-manager, kube-scheduler, and etcd loaded their certificates at start-up, and dynamic reload is not supported for all of them, so kubeadm's documentation requires restarting the control plane Pods. Separately, `~/.kube/config` is an old *copy* that embeds the expired client certificate; the renewed one is in `/etc/kubernetes/admin.conf`.

```bash
sudo mkdir -p /root/manifests-tmp && sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests-tmp/
sleep 20 && sudo mv /root/manifests-tmp/*.yaml /etc/kubernetes/manifests/
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
```

#### Distractor Analysis
- **Why A is incorrect**: `renew` re-signs expired certificates without issue; `init phase certs all` only creates *missing* files and changes nothing here.
- **Why B is incorrect**: Restarting the kubelet does not restart running static Pod containers, so they keep the old certificates in memory.
- **Why D is incorrect**: kubelet client certificates play no part in `kubectl`-to-API-server authentication, and `kubectl` cannot reach the API to approve anything yet.
</details>

---
