# Domain 3 — Quiz 3: NetworkPolicies & CoreDNS

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 20% (Services & Networking)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Combining namespace and pod selectors

Namespace `data` runs Pods labeled `app=db` that listen on TCP 5432, and a default-deny ingress policy already exists there. You are writing NetworkPolicy `allow-api` in `data` with `podSelector: {matchLabels: {app: db}}`, `policyTypes: [Ingress]` and `ports: [{protocol: TCP, port: 5432}]`. Only Pods labeled `app=api` running in namespace `prod-api` may connect. No namespace in the cluster carries custom labels.

**Which `from` value enforces exactly that?**

- **A.** `from: [{namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: prod-api}}}, {podSelector: {matchLabels: {app: api}}}]`
- **B.** `from: [{podSelector: {matchLabels: {app: api, kubernetes.io/metadata.name: prod-api}}}]`
- **C.** `from: [{namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: prod-api}}, podSelector: {matchLabels: {app: api}}}]`
- **D.** `from: [{namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: prod-api, app: api}}}]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How are the entries of a `from` list combined? Separate list items are **ORed**; selectors inside the **same item** are **ANDed**. Option C has one item holding both selectors: Pods labeled `app=api` *and* located in `prod-api`. No custom label is needed, because the API server sets `kubernetes.io/metadata.name` on every namespace to the namespace's own name.

```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: prod-api
    podSelector:
      matchLabels:
        app: api
  ports:
  - protocol: TCP
    port: 5432
```

#### Distractor Analysis
- **Why A is incorrect**: Two items are ORed: it admits every Pod in `prod-api`, plus every `app=api` Pod in `data` itself.
- **Why B is incorrect**: A `podSelector` alone matches Pods in the policy's own namespace, and `kubernetes.io/metadata.name` is a namespace label, not a Pod label, so nothing matches.
- **Why D is incorrect**: It requires the namespace itself to carry `app=api`, which `prod-api` lacks; even with that label it would admit every Pod in the namespace.
</details>

---

### Question 2: Default deny breaks DNS

Namespace `shop` has a policy with `podSelector: {}`, `policyTypes: [Ingress, Egress]` and no rules. Since it was applied, `nslookup api` times out in every Pod. CoreDNS runs in `kube-system` with label `k8s-app=kube-dns`. You must restore name resolution — over UDP and TCP, because large responses are retried over TCP — without allowing any other egress.

**Which additional policy restores DNS correctly?**

- **A.** Egress in `shop` for `podSelector: {}` to `kube-system` Pods labeled `k8s-app=kube-dns` (one `to` item), on UDP 53 and TCP 53
- **B.** An ingress policy in `kube-system` that admits UDP and TCP port 53 to the CoreDNS Pods from the namespace `shop`
- **C.** Egress in `shop` for `podSelector: {}` to `kube-system` Pods labeled `k8s-app=kube-dns` (one `to` item), on UDP 53 only
- **D.** Egress in `shop` for `podSelector: {}` to the namespace `kube-system` (by `kubernetes.io/metadata.name`), with no `ports` list

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where is the traffic being dropped? At the **source**: the default-deny policy blocks egress from every `shop` Pod, so the fix must be an egress rule in `shop`. Selecting the CoreDNS Pods (namespace AND pod selector in one item) on both protocols allows DNS and nothing else.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

#### Distractor Analysis
- **Why B is incorrect**: A connection needs both the source's egress and the destination's ingress allowed; an ingress rule in `kube-system` cannot lift the egress deny in `shop`.
- **Why C is incorrect**: Truncated responses retried over TCP would still fail, and the requirement explicitly includes TCP.
- **Why D is incorrect**: Without `ports`, every port on every Pod in `kube-system` becomes reachable — far more than DNS.
</details>

---

### Question 3: Excluding one host from a CIDR

Pods labeled `app=payments` in namespace `pay` are under a default-deny egress policy. They must reach a partner network, 203.0.113.0/24, on TCP 443 — except host 203.0.113.50, a decommissioned gateway that must stay unreachable. DNS egress is already allowed by another policy.

**Which egress rule implements this?**

- **A.** One rule allowing `ipBlock: {cidr: 203.0.113.0/24}` on TCP 443, plus a second rule with `action: Deny` for `203.0.113.50/32`
- **B.** One rule with `ipBlock: {cidr: 203.0.113.50/32, except: [203.0.113.0/24]}` and `ports: [{protocol: TCP, port: 443}]`
- **C.** One rule with `ipBlock: {cidr: 203.0.113.0/24}` on TCP 443, plus a separate policy with no egress rules for `203.0.113.50/32`
- **D.** One rule with `ipBlock: {cidr: 203.0.113.0/24, except: [203.0.113.50/32]}` and `ports: [{protocol: TCP, port: 443}]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you subtract an address when NetworkPolicy can only allow? Inside the `ipBlock` itself: `except` lists ranges carved out of `cidr`, and each must lie within it.

```yaml
egress:
- to:
  - ipBlock:
      cidr: 203.0.113.0/24
      except:
      - 203.0.113.50/32
  ports:
  - protocol: TCP
    port: 443
```

#### Distractor Analysis
- **Why A is incorrect**: The `networking.k8s.io/v1` NetworkPolicy API has no deny action; the unknown `action` field is rejected by strict field validation.
- **Why B is incorrect**: `cidr` and `except` are swapped; `except` ranges outside the `cidr` fail validation.
- **Why C is incorrect**: Policies are additive — each can only add allowed traffic, so a second policy cannot remove a host that the first one allows.
</details>

---

### Question 4: A default deny that denies nothing

An engineer applied the following to namespace `ledger`, intending to block all inbound traffic to its Pods. The CNI enforces other policies in the cluster correctly, yet every Pod in `ledger` still accepts connections from anywhere.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: ledger
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - {}
```

**Which change turns this into a default-deny ingress policy?**

- **A.** Change `podSelector: {}` to a `matchExpressions` selector using `Exists`, because an empty selector selects no Pods
- **B.** Delete the `ingress` list, because `- {}` is one rule with no `from` and no `ports`, which admits every source
- **C.** Add `Egress` to `policyTypes`, because a policy is enforced only when it lists both traffic directions
- **D.** Give the rule an explicit empty `from: []` list, so that the rule names no permitted sources at all

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a rule with no fields match? A missing (or empty) `from` means *all sources*, and a missing `ports` means *all ports*, so `- {}` allows everything. A policy that lists `Ingress` in `policyTypes` but has **no** ingress rules allows nothing in:

```yaml
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

#### Distractor Analysis
- **Why A is incorrect**: An empty `podSelector` selects *every* Pod in the namespace; the selector is already right.
- **Why C is incorrect**: Each listed type is enforced on its own; adding `Egress` with no egress rules would also cut all outbound traffic, while the allow-all ingress rule stays.
- **Why D is incorrect**: An empty `from` list is treated like a missing one — it matches all sources.
</details>

---

### Question 5: Which port does a policy see?

Service `api` in namespace `core` maps `port: 80` to `targetPort: 8080`, and the `api` container listens on 8080. Namespace `core` has default-deny ingress. You added policy `allow-web`, which selects `app=api` Pods and allows ingress from Pods labeled `app=web` (Deployment `web`, also in `core`) with `ports: [{protocol: TCP, port: 80}]`. From a web Pod, `curl -m 3 http://api` times out, while the Service's EndpointSlice lists both api Pods as ready.

**What must change in the policy?**

- **A.** Change the port to 8080, because a policy's `ports` refer to the selected Pod's port, not the Service port
- **B.** Add an `ipBlock` for the Service's ClusterIP to `from`, because the traffic arrives from the Service address
- **C.** Add `namespaceSelector: {}` to the `from` item, because a lone `podSelector` matches Pods in every namespace
- **D.** Add `Egress` to this policy's `policyTypes`, so that the replies from the api Pods are allowed to leave

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does the packet look like when it reaches the api Pod? The Service VIP and port have already been translated to the Pod IP and **target port** 8080, and NetworkPolicy matches on Pod addresses and ports. Use `port: 8080` — or the container port's name, if it has one.

```bash
kubectl -n core patch networkpolicy allow-web --type=json -p='[{"op":"replace","path":"/spec/ingress/0/ports/0/port","value":8080}]'
kubectl -n core exec deploy/web -- curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://api
```

#### Distractor Analysis
- **Why B is incorrect**: The source of the connection is the web Pod's own IP; the ClusterIP is only a destination that gets translated.
- **Why C is incorrect**: A lone `podSelector` matches Pods in the policy's own namespace, which is exactly where the web Pods are.
- **Why D is incorrect**: NetworkPolicy is stateful: replies to an allowed connection are permitted automatically.
</details>

---

### Question 6: Addressing one StatefulSet member

StatefulSet `pg` in namespace `data` has `serviceName: pg-hl` (a headless Service selecting `app=pg`) and three replicas. A migration Job in namespace `tools` must connect only to the primary, Pod `pg-0`, by DNS name — never to `pg-1` or `pg-2`. The cluster domain is `cluster.local`.

**Which host name should the Job use?**

- **A.** `pg-0.data.svc.cluster.local`, the Pod's own record directly under the namespace's Service domain
- **B.** `pg-hl.data.svc.cluster.local`, the headless Service name that the StatefulSet references in `serviceName`
- **C.** `pg-0.pg-hl.data.svc.cluster.local`, the Pod's host name under its governing headless Service
- **D.** `pg-0.pg.data.svc.cluster.local`, the Pod's host name under the StatefulSet's own name

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which object creates per-Pod DNS records? The **governing headless Service**. Each StatefulSet Pod gets the stable name `<pod>.<service>.<namespace>.svc.<cluster-domain>`, which keeps pointing to `pg-0` even after it is rescheduled with a new IP.

```bash
kubectl -n tools run dnstest --rm -it --image=busybox:1.37 --restart=Never -- nslookup pg-0.pg-hl.data.svc.cluster.local
```

#### Distractor Analysis
- **Why A is incorrect**: Per-Pod records exist only under a Service name; no record is created directly under `data.svc`.
- **Why B is incorrect**: A headless Service name resolves to the IPs of *all* ready Pods, so the Job could land on a replica.
- **Why D is incorrect**: The records use the Service named in `serviceName` (`pg-hl`), not the StatefulSet's name.
</details>

---

### Question 7: Wasted lookups and ndots

A Pod in namespace `shop` calls `api.partner.example.com` thousands of times per minute. CoreDNS metrics show that each lookup first produces NXDOMAIN answers for names such as `api.partner.example.com.shop.svc.cluster.local`. The Pod's `/etc/resolv.conf` is:

```text
search shop.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

The Pod must keep resolving short in-cluster names such as `orders` and `orders.billing`, and the partner rotates its IP addresses often, so the name must still be resolved through DNS.

**Which Pod spec change removes the wasted queries for the partner name?**

- **A.** Set `dnsPolicy: Default`, so that the Pod inherits the node's resolver and skips the cluster search list
- **B.** Add `dnsConfig: {options: [{name: ndots, value: "2"}]}`, so names with two or more dots are tried as absolute first
- **C.** Set `dnsPolicy: None` with `dnsConfig.nameservers: [10.96.0.10]` and no search list or options
- **D.** Add a `hostAliases` entry that maps `api.partner.example.com` to the IP address that the name resolves to today

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does a name with three dots hit the search list first? With `ndots:5`, any name containing fewer than five dots is tried with every search suffix before being tried as-is. With `ndots:2`, `api.partner.example.com` (three dots) is queried as an absolute name first, while `orders` (no dots) and `orders.billing` (one dot) still get the search suffixes. Options from `dnsConfig` override the same-named generated options.

```yaml
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
```

#### Distractor Analysis
- **Why A is incorrect**: `Default` uses the node's resolver configuration, which does not know cluster names, so `orders` and `orders.billing` stop resolving.
- **Why C is incorrect**: Without a search list, `orders` and `orders.billing` are sent as-is and fail.
- **Why D is incorrect**: It stops the queries but pins a static IP in `/etc/hosts`, breaking the Pod at the partner's next IP rotation.
</details>

---

### Question 8: DNS for host-network Pods

DaemonSet `net-agent` in namespace `infra` runs a network agent with `hostNetwork: true`. Its Pods must resolve `metrics.monitoring.svc.cluster.local`, but `nslookup` in the Pod uses the node's upstream resolver and returns NXDOMAIN. The Pod spec does not set `dnsPolicy`.

**Which change makes the agent's Pods use cluster DNS while staying on the host network?**

- **A.** Set `dnsPolicy: ClusterFirst` explicitly, so that the Pod's resolver points at the cluster DNS Service address
- **B.** Set `dnsPolicy: Default`, which on host-network Pods means using the kubelet's cluster DNS settings
- **C.** Add `hostAliases` that map `metrics.monitoring.svc.cluster.local` to the Service's current ClusterIP
- **D.** Set `dnsPolicy: ClusterFirstWithHostNet`, so that a host-network Pod receives the cluster DNS configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does the default policy do for a host-network Pod? `ClusterFirst` is the default, but for `hostNetwork: true` Pods it falls back to the `Default` behavior — the node's resolver. `ClusterFirstWithHostNet` is the explicit opt-in that writes the cluster DNS server and search list into the Pod's `resolv.conf`.

```bash
kubectl -n infra patch daemonset net-agent --type=merge -p '{"spec":{"template":{"spec":{"dnsPolicy":"ClusterFirstWithHostNet"}}}}'
```

#### Distractor Analysis
- **Why A is incorrect**: `ClusterFirst` is already in effect, and on host-network Pods it falls back to the node's resolver.
- **Why B is incorrect**: `Default` means "use the node's resolver configuration" — exactly the current, failing behavior.
- **Why C is incorrect**: It fixes one name with a static IP; every other Service still fails, and the entry breaks if the Service is re-created.
</details>

---

### Question 9: Forwarding a corporate zone

Workloads must resolve names under `corp.example.com`, which only the corporate DNS servers 10.50.0.10 and 10.50.0.11 can answer. All other external names must keep using the nodes' upstream resolvers. CoreDNS uses the default kubeadm Corefile in ConfigMap `coredns` (namespace `kube-system`), which includes `forward . /etc/resolv.conf` and `reload`.

**Which change implements this?**

- **A.** Add a separate `corp.example.com:53` server block whose body has `errors`, `cache 30` and `forward . 10.50.0.10 10.50.0.11`
- **B.** In the `.:53` block, replace `forward . /etc/resolv.conf` with `forward . 10.50.0.10 10.50.0.11` for all queries
- **C.** Append `nameserver 10.50.0.10` to `/etc/resolv.conf` on every node, so that CoreDNS also forwards queries there
- **D.** Add a `hosts` block to the main `.:53` server that lists every `corp.example.com` name together with its current IP

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does CoreDNS route a query to a different upstream? By **zone**: a query goes to the server block with the most specific matching zone, so a `corp.example.com:53` block handles only that domain while `.:53` keeps serving everything else.

```text
corp.example.com:53 {
    errors
    cache 30
    forward . 10.50.0.10 10.50.0.11
}
```

```bash
kubectl -n kube-system edit configmap coredns
kubectl run dnstest --rm -it --image=busybox:1.37 --restart=Never -- nslookup intranet.corp.example.com
```
The `reload` plugin applies the change once the updated ConfigMap reaches the Pods (typically within two minutes); `kubectl -n kube-system rollout restart deployment coredns` applies it immediately.

#### Distractor Analysis
- **Why B is incorrect**: Every external query would go to the corporate servers, violating the requirement that other names keep using the nodes' upstream resolvers.
- **Why C is incorrect**: `forward` picks among all listed upstreams at random, so corporate names fail whenever another resolver is chosen; it also reaches only CoreDNS Pods created after the edit.
- **Why D is incorrect**: Static entries bypass the corporate DNS servers and go stale whenever those records change.
</details>

---

### Question 10: Giving an external database an in-cluster name

Applications in namespace `shop` connect to `orders-db:5432`. The database has moved out of the cluster to the managed endpoint `orders.db.example.net`, whose IP addresses change during failovers. The old in-cluster `orders-db` Service has been deleted. Application configuration must not change, and the in-cluster name must follow the managed endpoint automatically.

**Which command implements this?**

- **A.** `kubectl create service clusterip orders-db -n shop --tcp=5432:5432`, then an EndpointSlice with the endpoint's current IP
- **B.** `kubectl create service externalname orders-db -n shop --external-name=tcp://orders.db.example.net:5432`
- **C.** `kubectl create service clusterip orders-db -n shop --clusterip=None --tcp=5432:5432` with no selector
- **D.** `kubectl create service externalname orders-db -n shop --external-name=orders.db.example.net`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which Service type exists only in DNS? `ExternalName`: CoreDNS answers `orders-db.shop.svc.cluster.local` with a CNAME to `orders.db.example.net`, so clients always resolve the managed endpoint's current IPs. There is no ClusterIP and no proxying; the client connects to port 5432 on the resolved address.

```bash
kubectl -n shop run dnstest --rm -it --image=busybox:1.37 --restart=Never -- nslookup orders-db
```
The output shows `canonical name = orders.db.example.net`.

#### Distractor Analysis
- **Why A is incorrect**: A manually maintained EndpointSlice pins today's IP; after a failover the Service keeps sending traffic to the old address.
- **Why B is incorrect**: `externalName` must be a plain DNS name; a URL with a scheme and port fails validation.
- **Why C is incorrect**: A headless Service without a selector has no endpoints, so its name resolves to no address at all.
</details>

---
