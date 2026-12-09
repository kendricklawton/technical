# Domain 3 — Quiz 1: Pod Connectivity, CNI, Services & EndpointSlices

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 20% (Services & Networking)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Which Pods does a NetworkPolicy isolate?

The CNI (Calico) enforces NetworkPolicy. Namespace `sales` contains Pods `web` (`app=web`, port 8080), `api` (`app=api`), and `db` (`app=db`, port 5432), and exactly one NetworkPolicy, `db-lockdown`, which selects `app=db` and allows ingress only from `app=api` Pods in `sales`. Namespace `marketing` has no policies. A Pod in `marketing` connects directly to the `web` Pod IP on 8080 and to the `db` Pod IP on 5432.

**Which connections succeed?**

- **A.** Neither — once any NetworkPolicy exists in `sales`, every Pod in that namespace becomes isolated for ingress
- **B.** Only `web` — a Pod is isolated only if a policy selects it, and no policy in `sales` selects the `web` Pod
- **C.** Both — NetworkPolicies only filter traffic between Pods that live in the same namespace as the policy itself
- **D.** Neither — Pods in different namespaces cannot reach each other by Pod IP unless a Service exposes them

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What makes a Pod "isolated"? Being **selected** by at least one NetworkPolicy (for that direction). `db-lockdown` selects only `app=db`, so `db` accepts ingress only from `api` Pods in `sales`; `web` is selected by no policy and keeps the default Kubernetes model — every Pod can reach every other Pod across namespaces, without NAT.

#### Distractor Analysis
- **Why A is incorrect**: Isolation is per selected Pod, not per namespace; unselected Pods stay fully open.
- **Why C is incorrect**: Policies apply to all traffic reaching the selected Pods, regardless of the source namespace; the connection to `db` is blocked.
- **Why D is incorrect**: The Kubernetes network model requires flat, cross-namespace Pod-to-Pod reachability; Services are not needed for connectivity.
</details>

---

### Question 2: A NodePort with a fixed port number

Deployment `api` (Pods labeled `app=api`) listens on port 8080. A firewall rule already permits only TCP 30080 to the nodes. You must create a Service named `api` of type NodePort with Service port 80, target port 8080, and node port exactly **30080**, in a single command.

**Which command does this?**

- **A.** `kubectl expose deployment api --type=NodePort --port=80 --target-port=8080 --node-port=30080`
- **B.** `kubectl create service nodeport api --tcp=8080:80 --node-port=30080`
- **C.** `kubectl expose deployment api --type=NodePort --port=30080 --target-port=8080`
- **D.** `kubectl create service nodeport api --tcp=80:8080 --node-port=30080`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which imperative command can set `nodePort`? Only `kubectl create service nodeport`, via `--node-port`. Its `--tcp` value is `<port>:<targetPort>`, and it sets the selector `app=<service-name>` — here `app=api`, which matches the Deployment's Pods.

```bash
kubectl get svc api -o jsonpath='{.spec.ports[0]}'   # port 80, targetPort 8080, nodePort 30080
kubectl get endpointslices -l kubernetes.io/service-name=api
```

#### Distractor Analysis
- **Why A is incorrect**: `kubectl expose` has no `--node-port` flag, so the command fails with an unknown-flag error.
- **Why B is incorrect**: The pair is reversed: the Service would listen on 8080 and forward to port 80, where nothing listens.
- **Why C is incorrect**: That sets the Service **port** to 30080; the node port is still allocated randomly from 30000–32767.
</details>

---

### Question 3: Headless Service records and readiness

StatefulSet `db` (3 replicas) in namespace `data` is governed by Service `db` with `clusterIP: None` and default settings. Pod `db-2` is currently failing its readiness probe; `db-0` and `db-1` are Ready. From a client Pod you run `nslookup db.data.svc.cluster.local`.

**What do `kubectl get svc db` and the lookup return?**

- **A.** `CLUSTER-IP` shows `None`; the lookup returns A records for the two Ready Pods, with `db-2` left out until it is Ready
- **B.** `CLUSTER-IP` shows `None`; the lookup returns all three Pod IPs, because headless Services ignore Pod readiness
- **C.** `CLUSTER-IP` shows a virtual IP from the Service range; the lookup returns that single IP, balanced by kube-proxy
- **D.** `CLUSTER-IP` shows `None`; the lookup returns a CNAME to `db-0.db.data.svc.cluster.local`, the lowest ordinal

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does CoreDNS publish for a headless Service? No virtual IP, so the Service name resolves directly to the **ready** endpoints' Pod IPs (one A/AAAA record each), plus per-Pod records such as `db-0.db.data.svc.cluster.local` for StatefulSet Pods. Not-ready endpoints are left out unless the Service sets `publishNotReadyAddresses: true`.

#### Distractor Analysis
- **Why B is incorrect**: Readiness is honored by default; including not-ready Pods requires `publishNotReadyAddresses: true`.
- **Why C is incorrect**: `clusterIP: None` means no virtual IP is allocated and kube-proxy programs no load-balancing rules for the Service.
- **Why D is incorrect**: CoreDNS returns A/AAAA records for the ready endpoints, not a CNAME to a particular ordinal.
</details>

---

### Question 4: Preserving the client source IP

Service `shop` (type LoadBalancer) sits behind an external load balancer. The application's audit log shows node addresses such as `10.116.0.4` as the client IP instead of the real customers' addresses. Compliance requires the real client IP to reach the Pods.

**Which Service setting delivers the original client IP to the Pods?**

- **A.** `spec.sessionAffinity: ClientIP`, so kube-proxy tracks and forwards each client address
- **B.** `spec.internalTrafficPolicy: Local`, so traffic is kept on the node that received it
- **C.** `spec.externalTrafficPolicy: Local`, so traffic goes only to endpoints on the receiving node
- **D.** `spec.publishNotReadyAddresses: true`, so kube-proxy stops rewriting the packets it forwards

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why is the source rewritten? With the default `externalTrafficPolicy: Cluster`, a node may forward external traffic to an endpoint on another node, and it **SNATs** the packet so the reply returns through it. With `Local`, nodes deliver external traffic only to their own endpoints, so no SNAT is needed and the client IP is preserved (with the trade-off of uneven load and no forwarding from nodes without endpoints).

#### Distractor Analysis
- **Why A is incorrect**: Session affinity only pins a client to one backend; cross-node forwarding and its SNAT still happen.
- **Why B is incorrect**: `internalTrafficPolicy` applies only to traffic from inside the cluster to the ClusterIP; external traffic is unaffected.
- **Why D is incorrect**: That field only publishes not-ready endpoints (mostly for headless Services); it has nothing to do with address translation.
</details>

---

### Question 5: Nodes without endpoints under externalTrafficPolicy Local

After `shop` was switched to `externalTrafficPolicy: Local`, the cloud load balancer marks `worker-3` unhealthy, and `curl http://worker-3:30080` times out. `worker-3` currently runs no `shop` Pod, while `worker-1` and `worker-2` serve traffic normally.

**How should you interpret this?**

- **A.** It is expected: nodes without a local endpoint drop that NodePort traffic and fail `healthCheckNodePort`, so the load balancer avoids them
- **B.** It is a kube-proxy fault: under `Local`, a node without local endpoints must forward the traffic to a remote endpoint without SNAT
- **C.** It is a scheduling gap: setting `Local` obliges the scheduler to place at least one `shop` Pod on every node in the cluster
- **D.** It is temporary: a Service with `Local` falls back to `Cluster` behavior after 30 seconds without any local endpoint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does the load balancer know which nodes to use? For `type: LoadBalancer` with `externalTrafficPolicy: Local`, Kubernetes allocates a `healthCheckNodePort`; kube-proxy on each node answers it with HTTP 200 only if the node has a ready local endpoint (503 otherwise). External traffic arriving at a node without local endpoints is dropped rather than forwarded — that is the price of preserving client IPs.

```bash
kubectl get svc shop -o jsonpath='{.spec.healthCheckNodePort}'
```

#### Distractor Analysis
- **Why B is incorrect**: Forwarding to another node would require SNAT to keep the return path symmetric — exactly what `Local` avoids — so kube-proxy drops the traffic by design.
- **Why C is incorrect**: Traffic policy never influences scheduling; spreading Pods (for example with a DaemonSet or spread constraints) is a separate decision.
- **Why D is incorrect**: There is no automatic fallback; the policy stays `Local` until you change it.
</details>

---

### Question 6: Switching kube-proxy to nftables

On a kubeadm cluster (Ubuntu 24.04, kernel 6.8), kube-proxy runs in iptables mode and rule synchronization has become slow as Services grew. The team has decided to move kube-proxy to the `nftables` mode on every node.

**Which change does this the supported way?**

- **A.** Add `--proxy-mode=nftables` to `KUBELET_EXTRA_ARGS` on each node and restart the kubelet so it relaunches the proxy
- **B.** Run `kubectl -n kube-system set env daemonset/kube-proxy KUBE_PROXY_MODE=nftables` to switch it in the DaemonSet
- **C.** Edit `/var/lib/kube-proxy/config.conf` on each node's own filesystem and then restart the kubelet so it re-reads the file
- **D.** Set `mode: "nftables"` in the `config.conf` key of ConfigMap `kube-proxy` in `kube-system`, then restart the DaemonSet

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does a kubeadm-deployed kube-proxy get its settings? From the `KubeProxyConfiguration` stored in the `kube-proxy` ConfigMap (key `config.conf`), which is mounted into each kube-proxy Pod. Change `mode`, then roll the DaemonSet so every Pod restarts with the new configuration:

```bash
kubectl -n kube-system edit configmap kube-proxy          # mode: "nftables"
kubectl -n kube-system rollout restart daemonset kube-proxy
kubectl -n kube-system logs ds/kube-proxy | grep -i nftables
```

#### Distractor Analysis
- **Why A is incorrect**: The kubelet does not run kube-proxy and has no such flag; kube-proxy is a separate DaemonSet.
- **Why B is incorrect**: kube-proxy does not read its mode from an environment variable; the variable is ignored.
- **Why C is incorrect**: That path exists only inside the kube-proxy container (projected from the ConfigMap); editing a host file changes nothing.
</details>

---

### Question 7: Cross-node Pod traffic is silently dropped

A three-Droplet kubeadm cluster runs Cilium in VXLAN tunnel mode over the private VPC interface `eth1`; `net.ipv4.ip_forward = 1` on all nodes. Pods on the same node reach each other, but cross-node Pod-to-Pod pings time out, while node-to-node SSH works. The attached DigitalOcean Cloud Firewall allows only TCP 22, 6443, 10250, and 2379–2380 from the VPC CIDR.

**Which firewall change restores cross-node Pod traffic?**

- **A.** Allow TCP 179 between the nodes, so that BGP sessions can exchange the routes to each node's Pod CIDR
- **B.** Allow UDP and TCP 53 between the nodes, so that Pods can resolve each other's names across nodes again
- **C.** Allow UDP 8472 between the nodes, the port Cilium uses by default to carry VXLAN-encapsulated traffic
- **D.** Allow UDP 4789 between the nodes, the IANA-assigned VXLAN port that every CNI tunnel uses by default

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does a cross-node Pod packet travel in tunnel mode? Cilium encapsulates it in VXLAN and sends it node-to-node over UDP — on port **8472** by default (the Linux kernel's VXLAN default). The firewall drops that UDP traffic, so only same-node traffic works.

```bash
cilium-dbg status | grep -i tunnel      # inside a cilium Pod: Routing: Tunnel [vxlan]
```

#### Distractor Analysis
- **Why A is incorrect**: TCP 179 carries BGP for routed (non-tunnel) designs such as Calico's BGP mode; Cilium in VXLAN mode does not need it.
- **Why B is incorrect**: The pings use Pod IPs, so name resolution is not involved; DNS is not what is failing.
- **Why D is incorrect**: UDP 4789 is the IANA port (Calico's VXLAN default, for example), but Cilium defaults to 8472, so opening 4789 alone changes nothing.
</details>

---

### Question 8: A Service for a database outside the cluster

A legacy PostgreSQL VM at `10.116.0.50:5432` has no DNS name. Applications must reach it as `legacy-db.apps.svc.cluster.local:5432` through a normal ClusterIP. You created Service `legacy-db` in namespace `apps` **without a selector**, with one port named `pg` (5432). You must use the current discovery API, not the deprecated one.

**Which object completes the setup?**

- **A.** An EndpointSlice named `legacy-db` listing `10.116.0.50` and port 5432 with no labels, since Services find slices by name
- **B.** An EndpointSlice labeled `kubernetes.io/service-name: legacy-db`, `addressType: IPv4`, endpoint `10.116.0.50`, port `pg` 5432
- **C.** An EndpointSlice labeled `kubernetes.io/service-name: legacy-db`, `addressType: IPv4`, endpoint `10.116.0.50`, port `postgres` 5432
- **D.** An `Endpoints` object named `legacy-db` listing the address and port, because EndpointSlices cannot be written by hand

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does kube-proxy associate a slice with a Service? Through the label `kubernetes.io/service-name`, and it matches each slice port to a Service port **by name**. For a selector-less Service, no controller manages the slices, so you write one yourself (a `endpointslice.kubernetes.io/managed-by` label with your own value is recommended):

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-db-1
  namespace: apps
  labels:
    kubernetes.io/service-name: legacy-db
    endpointslice.kubernetes.io/managed-by: cluster-admins
addressType: IPv4
ports:
- name: pg
  protocol: TCP
  port: 5432
endpoints:
- addresses: ["10.116.0.50"]
```

#### Distractor Analysis
- **Why A is incorrect**: Slice names are arbitrary; without the `kubernetes.io/service-name` label the slice is never associated with the Service.
- **Why C is incorrect**: The slice port name `postgres` does not match the Service port name `pg`, so kube-proxy programs no backend for it.
- **Why D is incorrect**: EndpointSlices can be created manually, and the `Endpoints` API is deprecated — the requirement asks for the current discovery API.
</details>

---

### Question 9: Sticky sessions for exactly one hour

A legacy web application keeps user sessions in local memory. In-cluster frontends reach it through ClusterIP Service `legacy-web`. Requests from the same client Pod must reach the same backend for **one hour** after its last request, and must then be eligible for rebalancing.

**Which Service configuration meets the requirement?**

- **A.** `spec.clusterIP: None`, so each client resolves the Pod IPs and keeps using the first one it receives
- **B.** `spec.externalTrafficPolicy: Local`, so each client's requests stay with an endpoint on its own node
- **C.** `spec.sessionAffinity: ClientIP` on its own, relying on the default affinity timeout of the Service
- **D.** `spec.sessionAffinity: ClientIP` together with `sessionAffinityConfig.clientIP.timeoutSeconds: 3600`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does kube-proxy need to know? That affinity is by client IP, and for how long. `sessionAffinity: ClientIP` pins each source IP to one endpoint, and `timeoutSeconds` sets the stickiness window measured from the client's last activity.

#### Distractor Analysis
- **Why A is incorrect**: Stickiness would depend on each client's DNS caching and connection reuse; Kubernetes guarantees nothing for one hour.
- **Why B is incorrect**: `externalTrafficPolicy` applies to external NodePort/LoadBalancer traffic, not to in-cluster ClusterIP clients, and it is not per-client affinity.
- **Why C is incorrect**: The default timeout is 10800 seconds (three hours), not one hour.
</details>

---

### Question 10: LoadBalancer Services stuck at pending

A kubeadm cluster runs on plain DigitalOcean Droplets with no cloud integration installed. `kubectl expose deployment web --type=LoadBalancer --port=80` produces a Service whose `EXTERNAL-IP` stays `<pending>` indefinitely. The team wants LoadBalancer Services to provision real load balancers automatically from now on.

**Which change achieves this?**

- **A.** Install a load balancer implementation, such as the DigitalOcean cloud controller manager (or MetalLB for bare metal)
- **B.** Restart kube-controller-manager with `--cloud-provider=digitalocean` so that its built-in provider creates load balancers
- **C.** Patch each Service with `spec.externalIPs` set to a Droplet's public address so that the load balancer gets that IP
- **D.** Wait until kube-proxy has programmed the NodePort on every node; it requests the external address once that is done

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Who actually creates the external load balancer? Not core Kubernetes: the `type: LoadBalancer` contract is fulfilled by a **cloud controller manager** or another implementation that watches such Services, provisions the load balancer, and writes `status.loadBalancer.ingress`. Without one, the Service still gets its ClusterIP and NodePort, but the external IP stays `<pending>`.

#### Distractor Analysis
- **Why B is incorrect**: All in-tree cloud providers have been removed from Kubernetes (and DigitalOcean never had one); cloud integration lives in out-of-tree cloud controller managers.
- **Why C is incorrect**: `externalIPs` only makes kube-proxy accept traffic for an address you route yourself; no load balancer is provisioned, so nothing becomes automatic.
- **Why D is incorrect**: kube-proxy only programs node-local forwarding rules; it never requests or allocates external addresses.
</details>

---
