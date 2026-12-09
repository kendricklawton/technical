# Domain 1 — Quiz 1: Control Plane Architecture, PKI Certificates & RBAC

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 25% (Cluster Architecture, Installation & Configuration)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Cross-namespace ServiceAccount access

The CI ServiceAccount `ci-runner` lives in namespace `build`. Its pipeline must read Pods and stream their logs in namespace `staging` — and nowhere else. A ClusterRole `pod-log-reader` (`get`, `list`, `watch` on `pods` and `pods/log`) already exists and is the platform team's single source of truth; copying it into namespaced Roles is not allowed.

**Which single command grants exactly this access — `staging` only — while reusing `pod-log-reader`?**

- **A.** `kubectl create rolebinding ci-logs -n build --clusterrole=pod-log-reader --serviceaccount=build:ci-runner`
- **B.** `kubectl create rolebinding ci-logs -n staging --clusterrole=pod-log-reader --serviceaccount=build:ci-runner`
- **C.** `kubectl create clusterrolebinding ci-logs --clusterrole=pod-log-reader --serviceaccount=build:ci-runner`
- **D.** `kubectl create rolebinding ci-logs -n staging --clusterrole=pod-log-reader --serviceaccount=staging:ci-runner`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Two questions decide this: *where do the permissions apply*, and *who is the subject*? A RoleBinding may reference a ClusterRole; the ClusterRole's rules are then granted **only inside the RoleBinding's own namespace**. So the binding must live in `staging` (where the Pods are), while the subject is identified by its home namespace: `build:ci-runner` (`system:serviceaccount:build:ci-runner`).

Verify both sides of the boundary:
```bash
kubectl auth can-i get pods --subresource=log -n staging --as=system:serviceaccount:build:ci-runner   # yes
kubectl auth can-i get pods --subresource=log -n default --as=system:serviceaccount:build:ci-runner   # no
```

#### Distractor Analysis
- **Why A is incorrect**: The RoleBinding sits in `build`, so the ClusterRole's rules apply to Pods in `build`, not `staging`. The binding's namespace — not the subject's namespace — defines the scope.
- **Why C is incorrect**: A ClusterRoleBinding grants `pod-log-reader` in every namespace, including `kube-system`, which violates the `staging`-only requirement.
- **Why D is incorrect**: The subject resolves to `system:serviceaccount:staging:ci-runner`, a different (likely non-existent) identity. The pipeline's token belongs to `build:ci-runner`, so it stays Forbidden.
</details>

---

### Question 2: Subresource permissions

User `dana` is bound (RoleBinding `dana-read`, namespace `dev`) to a Role created with `kubectl create role dev-reader -n dev --verb=get,list,watch --resource=pods,deployments`. `kubectl get pods -n dev --as dana` works, but `kubectl logs api-7c9f5d-x2kq -n dev --as dana` fails:

```text
Error from server (Forbidden): pods "api-7c9f5d-x2kq" is forbidden: User "dana" cannot get resource "pods/log" in API group "" in the namespace "dev"
```

**Which change lets `dana` read container logs in `dev` while granting the LEAST additional privilege?**

- **A.** Create a ClusterRole with `--verb=get --resource=nodes/proxy` and bind it to `dana` with a ClusterRoleBinding so the kubelet log endpoint is reachable
- **B.** Add a second RoleBinding in `dev` binding the built-in `view` ClusterRole to `dana`, which already includes read access to `pods/log`
- **C.** Recreate `dev-reader` with `--verb=get,list,watch,create --resource=pods,pods/exec,deployments` so `dana` can `cat` the log files
- **D.** Recreate `dev-reader` with `--verb=get,list,watch --resource=pods,pods/log,deployments`, keeping the existing RoleBinding

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What object is `kubectl logs` actually requesting? The error names it: the `log` **subresource** of `pods`. RBAC authorizes subresources separately (`pods/log`, `pods/exec`, `pods/portforward`, `deployments/scale`), so `get` on `pods` never implies `get` on `pods/log`. Adding `pods/log` to the existing Role is the smallest possible delta, and the existing RoleBinding keeps it scoped to `dev`.

```bash
kubectl auth can-i get pods --subresource=log -n dev --as dana   # yes
```

#### Distractor Analysis
- **Why A is incorrect**: `kubectl logs` is still authorized against `pods/log`, so the error persists; meanwhile `nodes/proxy` is cluster-scoped and exposes the whole kubelet API on every node — a major privilege escalation.
- **Why B is incorrect**: It works, but `view` also grants read access to ConfigMaps, Services, PVCs, Jobs, and more in `dev` — far more than the single missing permission.
- **Why C is incorrect**: `create` on `pods/exec` lets `dana` run arbitrary commands inside containers, and it still does not grant `pods/log`, so `kubectl logs` keeps failing.
</details>

---

### Question 3: Reproducing a ServiceAccount's authorization decision

DaemonSet `node-exporter` in namespace `monitoring` runs as ServiceAccount `telemetry-agent`. Its logs show:

```text
daemonsets.apps is forbidden: User "system:serviceaccount:monitoring:telemetry-agent" cannot list resource "daemonsets" in API group "apps" in the namespace "kube-system"
```

Before touching any RBAC object, you want to reproduce this exact decision from your admin kubeconfig.

**Which command evaluates the authorization decision for that exact identity and target namespace?**

- **A.** `kubectl auth can-i list daemonsets.apps -n kube-system --as=system:serviceaccount:monitoring:telemetry-agent`
- **B.** `kubectl auth can-i list daemonsets.apps -n monitoring --as=system:serviceaccount:kube-system:telemetry-agent`
- **C.** `kubectl auth can-i list daemonsets.apps -n kube-system --as=telemetry-agent --as-group=system:serviceaccounts`
- **D.** `kubectl auth can-i list daemonsets.apps -n kube-system --as=serviceaccount:monitoring:telemetry-agent`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which string does the API server actually authorize? A ServiceAccount authenticates as `system:serviceaccount:<sa-namespace>:<sa-name>`, and `-n` sets the namespace of the request being evaluated. Impersonating that exact username (your admin identity holds `impersonate`) makes the API server evaluate the same subject — including its ServiceAccount groups — against the same namespace, so the `no` you get back is the real decision.

#### Distractor Analysis
- **Why B is incorrect**: The namespaces are swapped. It evaluates a different ServiceAccount (`kube-system:telemetry-agent`) acting in `monitoring`, which is not the failing request.
- **Why C is incorrect**: It impersonates a *user* literally named `telemetry-agent`. RoleBindings with `kind: ServiceAccount` subjects never match that username, so the result reflects only group-level grants.
- **Why D is incorrect**: Without the `system:` prefix the string is just an arbitrary username, not a ServiceAccount identity, so none of the ServiceAccount's bindings are evaluated.
</details>

---

### Question 4: Extending built-in roles for a CRD

An operator installed the CRD `backups.stash.example.io` (group `stash.example.io`, plural `backups`). Twenty application teams already hold RoleBindings to the built-in `view` ClusterRole in their own namespaces, yet `kubectl get backups -n team-a` returns `Forbidden` for them.

Every subject that has `view` in a namespace must be able to `get`, `list`, and `watch` `backups` in that same namespace — nothing broader. You may not edit any existing RoleBinding.

**Which change meets the requirement and persists across controller reconciliation?**

- **A.** `kubectl edit clusterrole view` and append a rule granting `get`, `list`, `watch` on `backups` in API group `stash.example.io`
- **B.** Create ClusterRole `backup-reader` with that rule and a ClusterRoleBinding granting it to the group `system:authenticated`
- **C.** Create ClusterRole `backup-reader` with that rule and the label `rbac.authorization.k8s.io/aggregate-to-view: "true"`
- **D.** Create ClusterRole `backup-reader` with that rule plus an `aggregationRule` selecting `rbac.authorization.k8s.io/aggregate-to-view: "true"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why does nobody edit `view` directly? Because `view` is an **aggregated** ClusterRole: its `aggregationRule.clusterRoleSelectors` selects every ClusterRole labeled `rbac.authorization.k8s.io/aggregate-to-view: "true"`, and the ClusterRole aggregation controller in kube-controller-manager rewrites `view.rules` as the union of those roles. Labeling `backup-reader` pushes its rule into `view`, so every existing RoleBinding to `view` gains `backups` access in its own namespace only.

```bash
kubectl auth can-i list backups.stash.example.io -n team-a --as=alice   # alice holds view in team-a: yes
kubectl auth can-i list backups.stash.example.io -n team-b --as=alice   # no view in team-b: no
```

#### Distractor Analysis
- **Why A is incorrect**: The aggregation controller owns the `rules` of an aggregated ClusterRole and overwrites manual edits on its next reconciliation.
- **Why B is incorrect**: It grants every authenticated identity read access to `backups` in every namespace — far broader than "subjects that hold `view` in that namespace."
- **Why D is incorrect**: An `aggregationRule` turns `backup-reader` itself into an aggregate that *pulls* rules from labeled roles (and its hand-written rule gets overwritten); nothing flows into `view`.
</details>

---

### Question 5: Restricting access to a single named object

Developers in group `flag-editors` must view and edit only the ConfigMap `feature-flags` in namespace `app-prod`. No other ConfigMap may be readable. The team applied:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: flags-editor
  namespace: app-prod
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["feature-flags"]
  verbs: ["get", "list", "update", "patch"]
```

`kubectl get cm feature-flags -n app-prod -o yaml` and `kubectl edit cm feature-flags -n app-prod` work, but `kubectl get configmaps -n app-prod` returns `Forbidden`.

**Which explanation is correct, given that no other ConfigMap may become readable?**

- **A.** A `list` restricted by `resourceNames` is only authorized when the request carries a `metadata.name=feature-flags` field selector; the unfiltered list is denied by design
- **B.** `resourceNames` can never apply to `list`, so add a second rule granting `list` on `configmaps` without `resourceNames` to make the listing work safely
- **C.** `resourceNames` restrictions on `list` are only honored in ClusterRoles; convert the Role to a ClusterRole bound by a RoleBinding in `app-prod`
- **D.** The `list` verb also requires `watch` in the same rule, because `kubectl get` opens a watch before it filters the result down to `feature-flags`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What is the API server being asked to authorize? `kubectl get configmaps` is a **collection** list with no name in it, so a rule scoped by `resourceNames` cannot match. RBAC does allow `list`/`watch` restricted by `resourceNames`, but only when the client sends a matching `metadata.name` field selector:

```bash
kubectl get configmaps -n app-prod --field-selector metadata.name=feature-flags   # allowed
```

The Role is therefore already correct for the requirement. (Note that `create` and `deletecollection` can never be restricted by `resourceNames`.)

#### Distractor Analysis
- **Why B is incorrect**: The premise is false, and an unrestricted `list` rule returns the full contents of every ConfigMap in the namespace — exactly what the requirement forbids.
- **Why C is incorrect**: Name restrictions are evaluated identically for Roles and ClusterRoles; converting the object changes nothing about collection lists.
- **Why D is incorrect**: `kubectl get` does not open a watch (only `-w` does), and adding `watch` still would not authorize an unfiltered collection request.
</details>

---

### Question 6: Onboarding a user with a client certificate

New SRE `sarah` must authenticate with an X.509 client certificate issued by the cluster CA through the CertificateSigningRequest API. Her read-only access must come from the existing ClusterRoleBinding `sre-readers`, which binds ClusterRole `view` to the Group `sre-team`.

You will generate `sarah.key`, create a request with `openssl req -new -key sarah.key -subj <subject>`, submit it as a `certificates.k8s.io/v1` CertificateSigningRequest, and approve it with `kubectl certificate approve`.

**Which subject, `signerName`, and `usages` combination authenticates as `sarah` and inherits `sre-readers` without creating any new binding?**

- **A.** Subject `/CN=sre-team/O=sarah`; `signerName: kubernetes.io/kube-apiserver-client`; `usages: ["client auth"]`
- **B.** Subject `/CN=sarah/OU=sre-team`; `signerName: kubernetes.io/kube-apiserver-client`; `usages: ["client auth"]`
- **C.** Subject `/CN=sarah/O=sre-team`; `signerName: kubernetes.io/kubelet-serving`; `usages: ["server auth"]`
- **D.** Subject `/CN=sarah/O=sre-team`; `signerName: kubernetes.io/kube-apiserver-client`; `usages: ["client auth"]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does the API server turn a certificate into an identity? The x509 authenticator maps the subject **CN to the username** and **each O to a group**. `/CN=sarah/O=sre-team` therefore yields user `sarah` in group `sre-team`, which `sre-readers` already covers. The `kubernetes.io/kube-apiserver-client` signer issues certificates the API server accepts for client authentication, and `client auth` is the required extended key usage.

```bash
kubectl certificate approve sarah
kubectl get csr sarah -o jsonpath='{.status.certificate}' | base64 -d > sarah.crt
kubectl auth whoami --kubeconfig sarah.kubeconfig   # Username: sarah, Groups: [sre-team system:authenticated]
```

#### Distractor Analysis
- **Why A is incorrect**: CN and O are swapped — the certificate authenticates as user `sre-team` in group `sarah`, which matches no binding.
- **Why B is incorrect**: Kubernetes ignores `OU`; `sarah` gets no group beyond `system:authenticated`, so `sre-readers` never applies.
- **Why C is incorrect**: `kubernetes.io/kubelet-serving` only issues kubelet serving certificates (for `system:node:<name>` subjects), and a `server auth` certificate cannot be used to authenticate a client.
</details>

---

### Question 7: Break-glass access on a kubeadm control plane

On `cp-01` — the node where `kubeadm init` originally ran — a cleanup script deleted the ClusterRoleBinding `kubeadm:cluster-admins`. Since then, `kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes` returns `Forbidden`, although every control plane Pod is still `Running`.

**Which recovery uses only credentials kubeadm already placed on `cp-01` and restores `admin.conf` access correctly?**

- **A.** Run `kubeadm certs renew admin.conf`; the renewed client certificate is reissued in the `system:masters` group and bypasses RBAC
- **B.** Restart the kubelet; the static kube-apiserver Pod re-runs its RBAC bootstrap and recreates every missing `kubeadm:` binding
- **C.** Use `/etc/kubernetes/super-admin.conf` (group `system:masters`) to recreate `kubeadm:cluster-admins`, binding `cluster-admin` to that group
- **D.** Use `/etc/kubernetes/controller-manager.conf`, whose identity holds `escalate` on RBAC objects, to recreate the deleted ClusterRoleBinding

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why did `admin.conf` stop working while the cluster stayed healthy? Current kubeadm issues `admin.conf` with `O=kubeadm:cluster-admins`, a group that receives `cluster-admin` **only** through the ClusterRoleBinding of the same name. The separate `super-admin.conf` (created only on the `kubeadm init` node) carries `O=system:masters`, which the authorizer treats as an unconditional superuser — it exists precisely for this break-glass case:

```bash
kubectl --kubeconfig /etc/kubernetes/super-admin.conf create clusterrolebinding kubeadm:cluster-admins \
  --clusterrole=cluster-admin --group=kubeadm:cluster-admins
```

#### Distractor Analysis
- **Why A is incorrect**: Renewal re-signs the certificate with the same subject (`O=kubeadm:cluster-admins`) and only extends validity, so access stays `Forbidden`.
- **Why B is incorrect**: The API server's bootstrap reconciliation covers only its own default (`system:`-prefixed) roles and bindings; `kubeadm:cluster-admins` is created by kubeadm, not the API server.
- **Why D is incorrect**: `system:kube-controller-manager` has no permission to create ClusterRoleBindings, and RBAC escalation prevention would block it from granting `cluster-admin` anyway.
</details>

---

### Question 8: Changing a static Pod's flags

To debug scheduling decisions, you must run kube-scheduler on `cp-01` with `--v=4`. The cluster was built with kubeadm, so the scheduler runs as a static Pod, and `/var/lib/kubelet/config.yaml` contains `staticPodPath: /etc/kubernetes/manifests`.

**Which action actually changes the flags of the running scheduler?**

- **A.** Run `kubectl -n kube-system edit pod kube-scheduler-cp-01`, add the flag, and save; the kubelet writes the mirror Pod's spec back to disk
- **B.** Edit `/etc/kubernetes/manifests/kube-scheduler.yaml` on `cp-01`; the kubelet detects the changed file and recreates the static Pod
- **C.** Add the flag under `scheduler.extraArgs` in the `kubeadm-config` ConfigMap; the kubelet re-renders its static Pods from it
- **D.** Append the flag to `/etc/kubernetes/scheduler.conf`, which the scheduler container reads its command-line settings from

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Who is the source of truth for a static Pod — the API server or the node? The **node**. The kubelet watches `staticPodPath` directly and recreates the Pod whenever a manifest changes; the object you see in `kube-system` is only a read-only *mirror Pod*. Editing the file is the supported change path (keep backups **outside** the manifests directory, or the kubelet will try to run them too).

```bash
crictl ps --name kube-scheduler                     # new container ID after a few seconds
kubectl -n kube-system get pod kube-scheduler-cp-01 -o yaml | grep -- '--v=4'
```

#### Distractor Analysis
- **Why A is incorrect**: A running Pod's container command is immutable, so the API server rejects the edit, and the kubelet never writes API changes back to the manifest file.
- **Why C is incorrect**: `kubeadm-config` is read only by kubeadm itself (for example during `kubeadm upgrade`); the kubelet never consults it.
- **Why D is incorrect**: `scheduler.conf` is a kubeconfig (API endpoint and client certificate) passed through `--kubeconfig`; it holds no command-line flags.
</details>

---

### Question 9: API server to etcd mutual TLS

After restoring `/etc/kubernetes/pki/` on `cp-01` from a mix of backups, kube-apiserver is in a restart loop. `etcdctl endpoint health` using the `healthcheck-client` certificate succeeds, but the etcd container log (`crictl logs`) repeats:

```text
{"level":"warn","msg":"rejected connection on client endpoint","remote-addr":"127.0.0.1:52814","error":"tls: failed to verify certificate: x509: certificate signed by unknown authority"}
```

**Which certificate/key pair does kube-apiserver present to etcd, and therefore must be signed by `/etc/kubernetes/pki/etcd/ca.crt`?**

- **A.** `/etc/kubernetes/pki/apiserver.crt` and `apiserver.key`, referenced by `--tls-cert-file` and `--tls-private-key-file`
- **B.** `/etc/kubernetes/pki/etcd/server.crt` and `etcd/server.key`, referenced by etcd's own `--cert-file` and `--key-file`
- **C.** `/etc/kubernetes/pki/apiserver-kubelet-client.crt` and `.key`, referenced by the `--kubelet-client-*` flag pair
- **D.** `/etc/kubernetes/pki/apiserver-etcd-client.crt` and `.key`, referenced by `--etcd-certfile` and `--etcd-keyfile`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who is rejecting whom? etcd logs a *rejected client connection*, so the **client** certificate is the problem. kubeadm runs etcd with `--client-cert-auth=true --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt`, and kube-apiserver authenticates as a client with `--etcd-certfile`/`--etcd-keyfile` = `apiserver-etcd-client.crt/.key`. That pair must chain to the etcd CA.

```bash
openssl verify -CAfile /etc/kubernetes/pki/etcd/ca.crt /etc/kubernetes/pki/apiserver-etcd-client.crt
kubeadm certs renew apiserver-etcd-client   # re-signs it with the CA currently on disk
```

#### Distractor Analysis
- **Why A is incorrect**: That is the API server's serving certificate for port 6443, signed by the cluster CA (`ca.crt`); it is never presented to etcd.
- **Why B is incorrect**: That is etcd's own serving certificate, and the successful `etcdctl` health check shows etcd's side of the handshake is fine.
- **Why C is incorrect**: That client certificate is used toward kubelets (logs, exec) and is signed by the cluster CA; it plays no part in the etcd handshake.
</details>

---

### Question 10: Leader election in an HA control plane

A three-node stacked control plane (`cp-01` to `cp-03`) sits behind a TCP load balancer. After `cp-02` recovered from a 10-minute network partition, all three `kube-controller-manager-*` Pods show `Running 1/1`. You need to know which instance is actually running the reconciliation loops right now.

**Which command identifies the controller-manager instance that currently holds leadership?**

- **A.** `kubectl -n kube-system get pods -l component=kube-controller-manager -o wide`, choosing the Pod with the oldest start time
- **B.** `kubectl -n kube-system get lease kube-controller-manager -o jsonpath='{.spec.holderIdentity}'`
- **C.** `kubectl -n kube-system get endpointslices -l component=kube-controller-manager`, choosing the only ready endpoint
- **D.** `kubectl -n kube-system get configmap kube-controller-manager -o yaml`, reading the `control-plane.alpha.kubernetes.io/leader` annotation

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why do three healthy replicas not fight each other? kube-controller-manager and kube-scheduler run with `--leader-elect=true` and coordinate through a `coordination.k8s.io/v1` **Lease** in `kube-system`. Only the holder reconciles; the others stay on standby and keep trying to acquire the lease. (kube-apiserver needs no election: every instance is active behind the load balancer because etcd provides consistency.)

```text
cp-01_5f2d9c3e-8a41-4c3b-9d7e-1b2a6c4e8f90
```
The `renewTime` field in the same Lease shows the holder is still renewing.

#### Distractor Analysis
- **Why A is incorrect**: Start time says nothing about lock ownership; after a partition the lease can move to any instance.
- **Why C is incorrect**: No Service selects the controller-manager, so it has no EndpointSlices, and all three Pods are Ready regardless of leadership.
- **Why D is incorrect**: ConfigMap and Endpoints leader-election locks were removed; current components only use Leases, so that annotation is not maintained.
</details>

---

### Question 11: Pointing crictl at the CRI socket

On `worker-02` (containerd 2.x), every `crictl` command prints:

```text
WARN[0000] runtime connect using default endpoints: [unix:///run/containerd/containerd.sock unix:///run/crio/crio.sock unix:///var/run/cri-dockerd.sock]. As the default settings are now deprecated, you should set the endpoint instead.
```

You must make `crictl` explicitly use the same CRI socket as the kubelet, for every user on the node, without modifying the kubelet or the container runtime.

**Which change satisfies this?**

- **A.** Create `/etc/crictl.yaml` with `runtime-endpoint: unix:///run/containerd/containerd.sock` and the same `image-endpoint`
- **B.** Set `containerRuntimeEndpoint: unix:///run/containerd/containerd.sock` in `/var/lib/kubelet/config.yaml` and restart it
- **C.** Set `address = "/run/containerd/containerd.sock"` under `[grpc]` in `/etc/containerd/config.toml` and restart containerd
- **D.** Run `crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps` once, so crictl caches it in `~/.crictl`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Whose configuration is missing — the server's or the client's? `crictl` is only a CRI *client*; containerd is already serving on its default socket and the kubelet is already connected to it. The system-wide client config file `/etc/crictl.yaml` fixes every shell at once:

```bash
crictl config --set runtime-endpoint=unix:///run/containerd/containerd.sock \
              --set image-endpoint=unix:///run/containerd/containerd.sock
crictl ps   # no warning
```

#### Distractor Analysis
- **Why B is incorrect**: That is the kubelet's own CRI setting (which the requirement says not to touch); `crictl` never reads kubelet configuration.
- **Why C is incorrect**: It reconfigures and restarts the runtime (forbidden), and `crictl` would still probe default endpoints because its client config is unchanged.
- **Why D is incorrect**: `crictl` does not cache flags; the endpoint applies to that one invocation only and the warning returns on the next command.
</details>

---

### Question 12: Which component executes CNI plugins

A custom OS image for `worker-03` ships the Cilium CNI binary at `/usr/libexec/cni/cilium-cni`, and the conflist is present at `/etc/cni/net.d/05-cilium.conflist`. Pods scheduled there stay in `ContainerCreating` with:

```text
Failed to create pod sandbox: rpc error: code = Unknown desc = failed to setup network for sandbox "7d2f4c1a9e3b": failed to find plugin "cilium-cni" in path [/opt/cni/bin]
```

**Which fix targets the component that actually executes CNI plugins on a Kubernetes v1.37 node?**

- **A.** Add `--cni-bin-dir=/usr/libexec/cni` to `KUBELET_EXTRA_ARGS` in `/etc/default/kubelet` and restart the kubelet
- **B.** Restart the `kube-proxy` Pod on `worker-03` so it reloads `/etc/cni/net.d` and re-programs the plugin path
- **C.** Place the binary in `/opt/cni/bin`, the plugin directory set in containerd's CRI plugin, and let the sandbox retry
- **D.** Move the conflist to `/var/lib/kubelet/cni/net.d`, which the kubelet scans for plugins before `/etc/cni/net.d`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Read the error carefully: *who* searched `[/opt/cni/bin]`? The kubelet only calls the CRI `RunPodSandbox` RPC; the **container runtime's CRI implementation** (containerd's CRI plugin) loads the conflist from its CNI config directory and executes the plugin binary from its CNI binary directory, which defaults to `/opt/cni/bin`. Putting the binary there (or changing containerd's CNI binary directory and restarting containerd) fixes the sandbox creation; the kubelet retries automatically.

#### Distractor Analysis
- **Why A is incorrect**: The kubelet's CNI flags were removed together with its built-in Docker integration; a current kubelet rejects the unknown flag and fails to start.
- **Why B is incorrect**: kube-proxy programs Service rules (iptables or nftables); it never reads CNI configuration or executes CNI plugins.
- **Why D is incorrect**: No component scans `/var/lib/kubelet/cni/net.d`; the runtime only reads its configured CNI config directory (`/etc/cni/net.d`).
</details>

---
