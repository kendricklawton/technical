# Domain 3 — Quiz 2: Ingress Resources & the Gateway API

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 20% (Services & Networking)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Creating an Ingress imperatively

Create Ingress `shop` in namespace `web` for IngressClass `traefik`. Requests for host `shop.example.com` whose path is `/api` or anything below it (for example `/api/v2/orders`) must go to Service `api-svc` on port 8080. No other host and no other path may be routed to `api-svc`.

**Which command creates exactly this Ingress?**

- **A.** `kubectl create ingress shop -n web --class=traefik --rule="shop.example.com/api=api-svc:8080"`
- **B.** `kubectl create ingress shop -n web --class=traefik --rule="shop.example.com/api*=api-svc:8080"`
- **C.** `kubectl create ingress shop -n web --class=traefik --rule="shop.example.com/*=api-svc:8080"`
- **D.** `kubectl create ingress shop -n web --class=traefik --rule="*.shop.example.com/api*=api-svc:8080"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does `kubectl create ingress` choose the `pathType`? A path ending in `*` becomes `pathType: Prefix` (with the `*` stripped); without it the path is `Exact`. `Prefix` matching is element-wise on `/`-separated segments, so `/api` matches `/api` and `/api/v2/orders` but not `/apix`.

```bash
kubectl get ingress shop -n web -o jsonpath='{.spec.rules[0].http.paths[0].pathType}'   # Prefix
```

#### Distractor Analysis
- **Why A is incorrect**: Without `*` the path is `Exact`, so `/api/v2/orders` is not routed.
- **Why C is incorrect**: `/*` becomes `Prefix` `/`, which matches every path on the host, so `/checkout` would also reach `api-svc`.
- **Why D is incorrect**: A wildcard host matches exactly one extra DNS label (such as `eu.shop.example.com`) and never the bare `shop.example.com`, so the required host is not routed while other hosts are.
</details>

---

### Question 2: Ingress path precedence

An Ingress for host `shop.example.com` has three paths: `/` (`Prefix`) → `web-svc`, `/api` (`Prefix`) → `api-svc`, and `/api/v1/health` (`Exact`) → `health-svc`. Three requests arrive: `/api/v1/health`, `/api/v1/health/` (trailing slash), and `/apiv2`.

**Which backends receive these requests, in that order?**

- **A.** `health-svc`, then `api-svc`, then `web-svc`
- **B.** `health-svc`, then `health-svc`, then `api-svc`
- **C.** `api-svc`, then `api-svc`, then `web-svc`
- **D.** `health-svc`, then `api-svc`, then `api-svc`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which rules decide? Among matching paths the **longest** wins, and `Exact` beats `Prefix` on a tie; `Exact` requires a character-for-character match; `Prefix` compares whole path elements.

- `/api/v1/health` matches all three; the longest is the `Exact` path → `health-svc`.
- `/api/v1/health/` does not match the `Exact` path (trailing slash); the longest remaining match is `/api` → `api-svc`.
- `/apiv2` is not under the `/api` element (`apiv2` ≠ `api`), so only `/` matches → `web-svc`.

#### Distractor Analysis
- **Why B is incorrect**: `Exact` does not tolerate a trailing slash, and `Prefix` is not a string prefix, so `/apiv2` does not match `/api`.
- **Why C is incorrect**: It ignores the longest-match rule, which gives the `Exact` `/api/v1/health` path priority over `/api` for the first request.
- **Why D is incorrect**: It treats `Prefix` as a raw string comparison; `/apiv2` contains no `/api` path element.
</details>

---

### Question 3: Ingresses created without a class

Two Ingress controllers are installed, with IngressClasses `traefik` and `haproxy`; neither is marked as the default. Teams keep applying Ingress manifests that omit `spec.ingressClassName`, and those Ingresses never get an address. From now on, every new Ingress created without a class must be served by Traefik, without editing anyone's manifests.

**Which change achieves this?**

- **A.** Set `spec.ingressClassName: traefik` in every existing and future Ingress manifest the teams apply
- **B.** Delete the `haproxy` IngressClass, so that Traefik becomes the only class and adopts classless Ingresses
- **C.** Set `spec.default: true` on the `traefik` IngressClass, the field the API server uses to pick a default
- **D.** Annotate the `traefik` IngressClass with `ingressclass.kubernetes.io/is-default-class: "true"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who fills in a missing class? The `DefaultIngressClass` admission plugin: when exactly one IngressClass carries the `is-default-class` annotation, it sets `spec.ingressClassName` on new Ingresses that omit it, so the Traefik controller picks them up. (Existing classless Ingresses must be re-created or patched once.)

```bash
kubectl annotate ingressclass traefik ingressclass.kubernetes.io/is-default-class="true"
```

#### Distractor Analysis
- **Why A is incorrect**: It works only by editing every manifest, which the requirement forbids.
- **Why B is incorrect**: Removing the other class marks nothing as default, so classless Ingresses still get no class; it also breaks every HAProxy user.
- **Why C is incorrect**: IngressClass has no `spec.default` field; defaulting is driven only by the annotation.
</details>

---

### Question 4: TLS secret for an Ingress

Ingress `portal` in namespace `portal` terminates HTTPS for `portal.example.com` and has `spec.tls: [{hosts: [portal.example.com], secretName: portal-tls}]`. The Traefik controller runs in namespace `traefik`. You have the PEM files `portal.crt` and `portal.key`.

**Which command creates the Secret the Ingress needs?**

- **A.** `kubectl create secret tls portal-tls -n traefik --cert=portal.crt --key=portal.key`
- **B.** `kubectl create secret generic portal-tls -n portal --from-file=portal.crt --from-file=portal.key`
- **C.** `kubectl create secret tls portal-tls -n portal --cert=portal.crt --key=portal.key`
- **D.** `kubectl create configmap portal-tls -n portal --from-file=tls.crt=portal.crt --from-file=tls.key=portal.key`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What must the referenced object look like? An Ingress `secretName` always refers to a Secret in the **Ingress's own namespace**, containing the keys `tls.crt` and `tls.key`. `kubectl create secret tls` builds exactly that: type `kubernetes.io/tls` with both keys.

```bash
kubectl get secret portal-tls -n portal -o jsonpath='{.type}'   # kubernetes.io/tls
```

#### Distractor Analysis
- **Why A is incorrect**: The Secret lands in the controller's namespace; the Ingress can only reference Secrets in `portal`.
- **Why B is incorrect**: `--from-file` uses the file names as keys (`portal.crt`, `portal.key`), not the required `tls.crt` and `tls.key`.
- **Why D is incorrect**: Ingress TLS references a Secret; a ConfigMap with the same name is never consulted (and private keys do not belong in ConfigMaps).
</details>

---

### Question 5: Gateway API roles

The platform team has installed a Gateway API implementation. The infrastructure team must run one shared entry point in namespace `infra` for `*.apps.example.com`, and each application team must manage its own routing rules in its own namespace — without being able to change listeners or load balancer settings.

**Which division of Gateway API objects implements this model?**

- **A.** Platform team: an `IngressClass`; infra team: a `Gateway`; app teams: `Ingress` objects whose `parentRefs` name that Gateway
- **B.** Platform team: a `GatewayClass`; infra team: a separate `Gateway` in each app namespace; app teams: `HTTPRoute` objects
- **C.** Platform team: a `GatewayClass`; infra team: one `HTTPRoute` listing every host; app teams: their own `Gateway` objects
- **D.** Platform team: a cluster-scoped `GatewayClass`; infra team: a `Gateway` in `infra`; app teams: `HTTPRoute` objects

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why is the Gateway API split into three kinds? Each maps to a persona: the **GatewayClass** (cluster-scoped, names the controller) belongs to the infrastructure provider; the **Gateway** (listeners, ports, hostnames, TLS) belongs to the cluster operator; **HTTPRoutes** (matches, filters, backends) belong to application developers and attach to the shared Gateway through `parentRefs`. RBAC on each kind enforces the separation.

#### Distractor Analysis
- **Why A is incorrect**: `Ingress` is a different API with no `parentRefs`; Ingress objects cannot attach to a Gateway.
- **Why B is incorrect**: A Gateway per app namespace gives every team its own entry point (usually its own load balancer) instead of one shared entry point in `infra`.
- **Why C is incorrect**: The roles are inverted — app teams would own listeners (and each Gateway usually provisions its own load balancer), while the infra team would own every route.
</details>

---

### Question 6: A route that the listener refuses

Gateway `shared-gw` in namespace `infra` has one listener named `http` (port 80) with no `allowedRoutes` set. HTTPRoute `store` in namespace `store` has `parentRefs: [{name: shared-gw, namespace: infra}]`, and its status shows `Accepted: False` with reason `NotAllowedByListeners`. Only namespaces labeled `gateway-access: "true"` may attach routes to this Gateway.

**Which change lets the `store` route attach while respecting that rule?**

- **A.** Create a ReferenceGrant in `infra` that allows HTTPRoutes from namespace `store` to reference Gateway `shared-gw`
- **B.** Set the listener's `allowedRoutes.namespaces.from: Selector` with `matchLabels: {gateway-access: "true"}` and label `store`
- **C.** Move HTTPRoute `store` into namespace `infra`, because a listener accepts routes only from its own namespace by design
- **D.** Set the listener's `allowedRoutes.namespaces.from: All`, so that routes from any namespace can attach to the listener

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Who decides which routes may attach? The **listener**, through `allowedRoutes`. The default is `from: Same` — only routes in the Gateway's namespace — which is why the cross-namespace route is refused. `from: Selector` admits routes from namespaces matching the label selector:

```yaml
listeners:
- name: http
  protocol: HTTP
  port: 80
  allowedRoutes:
    namespaces:
      from: Selector
      selector:
        matchLabels:
          gateway-access: "true"
```
Then `kubectl label namespace store gateway-access=true`.

#### Distractor Analysis
- **Why A is incorrect**: ReferenceGrant governs references to objects such as backend Services and certificate Secrets; route attachment to a Gateway is controlled only by `allowedRoutes`.
- **Why C is incorrect**: It takes the route away from the store team's namespace, and its backends would then need cross-namespace grants; the default can simply be changed.
- **Why D is incorrect**: `All` admits routes from every namespace, violating the label requirement.
</details>

---

### Question 7: A backend in another namespace

HTTPRoute `checkout` in namespace `frontend` is attached to its Gateway, but one rule's `backendRefs` points to Service `payment-svc` (port 8080) in namespace `billing`. The route status shows `ResolvedRefs: False` with reason `RefNotPermitted`. The billing team agrees to allow exactly this reference and nothing broader.

**Which object grants it?**

- **A.** A ReferenceGrant in `frontend` whose `from` lists Services in `billing` and whose `to` lists the HTTPRoute `checkout`
- **B.** A RoleBinding in `billing` granting the Gateway controller's ServiceAccount `get` and `list` on Service objects
- **C.** A ReferenceGrant in `billing` with `from` HTTPRoutes in namespace `frontend` and `to` the Service `payment-svc`
- **D.** A NetworkPolicy in `billing` that allows ingress to `payment-svc` Pods from every Pod in namespace `frontend`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Who must consent to a cross-namespace reference? The owner of the **target**. A ReferenceGrant lives in the target namespace (`billing`) and lists which kinds from which namespaces may refer to which objects. Its key fields:

```yaml
kind: ReferenceGrant
metadata:
  name: allow-frontend-checkout
  namespace: billing
spec:
  from:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    namespace: frontend
  to:
  - group: ""
    kind: Service
    name: payment-svc
```

#### Distractor Analysis
- **Why A is incorrect**: The grant must live in the namespace being referenced (`billing`) and point from the route to the Service, not the reverse.
- **Why B is incorrect**: RBAC controls API access for identities; the Gateway API checks cross-namespace references only through ReferenceGrant.
- **Why D is incorrect**: A NetworkPolicy filters packets; it cannot change the route's `RefNotPermitted` status.
</details>

---

### Question 8: A weighted canary in HTTPRoute

Services `web-v1` and `web-v2` (both port 80) serve the same host. The team wants 90% of requests to reach `web-v1` and 10% to reach `web-v2`, using only standard Gateway API fields and independent of how many Pods each version runs.

**Which HTTPRoute configuration does this?**

- **A.** One rule with `backendRefs` to `web-v1` (`weight: 90`) and `web-v2` (`weight: 10`), both on port 80
- **B.** Two rules with identical matches — the first sending to `web-v1`, the second to `web-v2`
- **C.** One rule listing both backends without weights, while running `web-v1` with 9 Pods and `web-v2` with 1 Pod
- **D.** One rule sending to `web-v1`, plus a `RequestMirror` filter that copies requests to `web-v2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does an HTTPRoute split traffic? Within one rule, each `backendRef` receives a share proportional to `weight / sum(weights)` — 90/100 and 10/100 here — regardless of Pod counts. Shifting the canary is just editing the two numbers.

```yaml
rules:
- backendRefs:
  - name: web-v1
    port: 80
    weight: 90
  - name: web-v2
    port: 80
    weight: 10
```

#### Distractor Analysis
- **Why B is incorrect**: With identical matches, precedence picks one rule for every request; the second rule never receives traffic.
- **Why C is incorrect**: Unweighted `backendRefs` default to weight 1 each, so the split is 50/50 between the Services, whatever their Pod counts.
- **Why D is incorrect**: Mirroring sends *copies* whose responses are discarded; users are still served entirely by `web-v1`.
</details>

---

### Question 9: Redirecting HTTP to HTTPS

Gateway `shared-gw` has two listeners: `http` (port 80) and `https` (port 443, `tls.mode: Terminate`). For `shop.example.com`, a second HTTPRoute already sends HTTPS traffic to `shop-svc:8080` through the `https` listener. Plain HTTP requests must receive a `301` redirect to the HTTPS URL.

**Which HTTPRoute implements the redirect?**

- **A.** A route attached with `sectionName: https` whose rule has only a `RequestRedirect` filter with `scheme: https` and `statusCode: 301`
- **B.** A route attached with `sectionName: http`, using a `URLRewrite` filter that changes the request's scheme to `https`
- **C.** A route attached with `sectionName: http` whose rule has only a `RequestRedirect` filter with `scheme: https` and `statusCode: 301`
- **D.** A route attached with `sectionName: http`, using a `RequestHeaderModifier` filter that sets the `Location` header to the HTTPS URL

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Two details matter: *where* the route attaches and *what* answers the client. `sectionName: http` binds the route to the port-80 listener only, and a `RequestRedirect` filter makes the Gateway itself answer with `301` and a `Location` header holding the same URL with the `https` scheme — no backend is involved.

```yaml
spec:
  parentRefs:
  - name: shared-gw
    namespace: infra
    sectionName: http
  hostnames: ["shop.example.com"]
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
```

#### Distractor Analysis
- **Why A is incorrect**: `sectionName: https` binds the route to the port-443 listener, so plain HTTP requests on port 80 still match no route and never receive the redirect.
- **Why B is incorrect**: `URLRewrite` changes only the hostname or path forwarded to the backend (it has no scheme field), and it never sends a redirect to the client.
- **Why D is incorrect**: That filter edits headers on the request sent upstream; the client receives no redirect.
</details>

---

### Question 10: Reading HTTPRoute status

HTTPRoute `api` in namespace `api` routes to Service `api-svc`, which exposes `port: 80` with `targetPort: 8080` (the container listens on 8080). The route's `backendRefs` entry is `{name: api-svc, port: 8080}`. The route reports `Accepted: True`, but `ResolvedRefs: False`, and the controller's message says the Service has no port 8080. Other clients use `api-svc:80`, so the Service must not change.

**Which fix is correct?**

- **A.** Change the Service's `port` from 80 to 8080, so that the Service exposes the port named in the backendRef
- **B.** Change the backendRef's `port` to 80, because backendRef ports refer to the Service port, not the target port
- **C.** Add `sectionName: http` to the route's `parentRefs`, so the listener can resolve the backend port correctly
- **D.** Create a ReferenceGrant in namespace `api` that permits the HTTPRoute to reference Service `api-svc`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `Accepted: True` plus `ResolvedRefs: False` tell you? Attachment to the Gateway is fine; a **reference inside the route** cannot be resolved. For a Service backend, `backendRefs[].port` is the **Service port** (80); the Service then maps it to `targetPort` 8080 on the Pods.

```bash
kubectl get httproute api -n api -o jsonpath='{.status.parents[0].conditions[?(@.type=="ResolvedRefs")].status}'   # True
```

#### Distractor Analysis
- **Why A is incorrect**: It would work, but it changes the Service that other clients rely on, which the requirement forbids.
- **Why C is incorrect**: `sectionName` selects a listener for attachment; attachment already succeeded, and it plays no role in resolving backends.
- **Why D is incorrect**: References within the same namespace need no grant; a missing grant would show the reason `RefNotPermitted`, not a missing port.
</details>

---
