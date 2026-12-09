# Domain 5 — Quiz 1: Security and Policy Enforcement — Admission Control and Policy Engines

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A Webhook That Blocked Its Own Recovery

The policy engine's validating webhook is registered with `failurePolicy: Fail` for all namespaces. During a zone outage the engine's pods were evicted, and the cluster could not recover: new CoreDNS pods in `kube-system` and the engine's own pods in `policy-system` were rejected because the webhook was unreachable. Tenant namespaces must stay fail-closed.

**Which webhook change prevents this deadlock while keeping tenants fail-closed?**

- **A.** Set `failurePolicy: Ignore` on the webhook, so requests are admitted while the engine is unreachable
- **B.** Raise `timeoutSeconds` to 30, so that the API server waits longer for the engine to come back up
- **C.** Add a `namespaceSelector` that excludes `kube-system` and `policy-system`, keeping `failurePolicy: Fail`
- **D.** Add an `objectSelector` that skips objects labelled `policy.acme.io/exempt: "true"` in all namespaces

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A `namespaceSelector` using the automatic `kubernetes.io/metadata.name` label with the `NotIn` operator stops the API server from calling the webhook for `kube-system` and `policy-system`. Cluster-critical components and the engine itself can then always be recreated, while every tenant namespace stays fail-closed. The excluded namespaces should be protected with RBAC instead, since admission policy no longer covers them.

#### Distractor Analysis
- **Why A is incorrect**: `Ignore` makes every namespace fail-open, so tenants bypass the policies whenever the engine is down.
- **Why B is incorrect**: With no engine pods, calls fail at once rather than slowly, so waiting longer cannot break the deadlock.
- **Why D is incorrect**: Tenants can set the same label on their own objects to bypass the policies, and every system object would need the label as well.
</details>

---

### Question 2: A Legacy Policy Refused by Kyverno

The cluster runs Kyverno 1.20. Production namespaces are labelled `env: prod`, and every Deployment created or updated in them must have at least 2 replicas; violating requests must be rejected. A team copied a `kyverno.io/v1` ClusterPolicy from an old blog post, and the API server refuses it.

**Which policy should the team write instead?**

- **A.** A `policies.kyverno.io/v1` ValidatingPolicy with `validationActions: [Deny]` and a CEL replica check
- **B.** The same `kyverno.io/v1` ClusterPolicy, with `failureAction: Enforce` set on its validate rule
- **C.** A `policies.kyverno.io/v1` ValidatingPolicy with `validationActions: [Audit]` and the CEL check
- **D.** A `policies.kyverno.io/v1` MutatingPolicy that raises `spec.replicas` to 2 whenever it is lower

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Kyverno 1.20 uses the CEL-based `policies.kyverno.io/v1` kinds. A ValidatingPolicy matches requests with `matchConstraints`, evaluates CEL `validations`, and with `validationActions: [Deny]` rejects violating requests.

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: require-min-replicas
spec:
  validationActions:
    - Deny
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
    namespaceSelector:
      matchLabels:
        env: prod
  validations:
    - expression: "object.spec.replicas >= 2"
      message: "Production Deployments need at least 2 replicas."
```

#### Distractor Analysis
- **Why B is incorrect**: The legacy `kyverno.io/v1` ClusterPolicy and Policy kinds were deprecated in 1.19 and are blocked in 1.20, however the rule's failure action is set.
- **Why C is incorrect**: `Audit` records violations in policy reports but admits the request.
- **Why D is incorrect**: Mutation silently changes the request and admits it, instead of rejecting it as required.
</details>

---

### Question 3: Enforce Now, Prepare for Restricted

Tenant namespaces must block pods that violate the `baseline` Pod Security Standard now, using the `pod-security.kubernetes.io/` namespace labels. They will move to `restricted` next quarter, so developers should already see, in their `kubectl` output, which pods would violate `restricted`, and the security team wants the same violations recorded in the API server audit log.

**Which namespace labels meet these requirements?**

- **A.** `enforce: restricted` and `warn: baseline`, so that the stricter profile is applied immediately
- **B.** `enforce: baseline`, `warn: restricted` and `audit: restricted` on every tenant namespace
- **C.** `enforce: baseline` and `audit: restricted` only, since audit results are also shown to users
- **D.** `enforce: baseline` and `warn: restricted` only, as warnings are written to the audit log too

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The three Pod Security Admission modes are independent. `enforce: baseline` rejects baseline violations now; `warn: restricted` returns a warning to the client (shown by `kubectl`) for pods that would violate `restricted`; and `audit: restricted` adds a violation annotation to the API server audit event. Together they block what must be blocked and report what will be blocked next quarter.

#### Distractor Analysis
- **Why A is incorrect**: Enforcing `restricted` now rejects pods that are only meant to be reported until next quarter.
- **Why C is incorrect**: `audit` only annotates audit events; developers see nothing in their `kubectl` output.
- **Why D is incorrect**: `warn` only returns warnings to the client; nothing is recorded in the audit log.
</details>

---

### Question 4: Mesh-Wide Strict mTLS

Istio's root namespace is `istio-system`, and every workload is now injected with a sidecar. The security team requires every service-to-service connection in the mesh to use mutual TLS, including in namespaces created later, with plaintext connections rejected.

**Which configuration enforces this?**

- **A.** A PeerAuthentication with `mtls.mode: STRICT` created in each application namespace that exists today
- **B.** A DestinationRule for `*.local` hosts with `tls.mode: ISTIO_MUTUAL` in the `istio-system` namespace
- **C.** A PeerAuthentication with `mtls.mode: PERMISSIVE` and no selector in the root namespace `istio-system`
- **D.** A PeerAuthentication with `mtls.mode: STRICT` and no selector in the root namespace `istio-system`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
A PeerAuthentication without a selector in the root namespace applies mesh-wide, including to namespaces created later. `STRICT` makes every sidecar accept only mutual TLS and reject plaintext. Namespace- or workload-level policies can still override it, so creating PeerAuthentication objects should be restricted to the platform team.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

#### Distractor Analysis
- **Why A is incorrect**: Namespaces created later have no policy and keep accepting plaintext.
- **Why B is incorrect**: A DestinationRule only controls the TLS that clients originate; servers still accept plaintext from other clients.
- **Why C is incorrect**: `PERMISSIVE` accepts both mutual TLS and plaintext.
</details>

---

### Question 5: A CI Account That Updates One Deployment

The CI ServiceAccount `deployer` in namespace `ci` runs `kubectl set image` against Deployment `web` in namespace `shop`. It must be able to change only that Deployment, and nothing else in any namespace.

**Which RBAC objects grant exactly this?**

- **A.** A ClusterRole for `deployments` with `resourceNames: [web]` and `get`/`patch`, bound by ClusterRoleBinding
- **B.** A Role in `shop` for `apps` `deployments` with `resourceNames: [web]` and `get`/`patch`, bound in `shop`
- **C.** A Role in `ci` for `apps` `deployments` with `resourceNames: [web]` and `get`/`patch`, bound in `ci`
- **D.** A Role in `shop` for core-group `deployments` with `resourceNames: [web]` and `get`/`patch`, bound in `shop`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`kubectl set image` reads the Deployment and sends a patch, so `get` and `patch` suffice. A Role in `shop` limits the grant to that namespace, `resourceNames` limits it to `web`, and a RoleBinding in `shop` names the subject `kind: ServiceAccount, name: deployer, namespace: ci`. RBAC permissions take effect in the namespace of the binding, not the subject's namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: web-image-updater
  namespace: shop
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    resourceNames: ["web"]
    verbs: ["get", "patch"]
```

#### Distractor Analysis
- **Why A is incorrect**: A ClusterRoleBinding grants access to every Deployment named `web` in every namespace.
- **Why C is incorrect**: A binding in `ci` grants access in `ci`, not in `shop`, so the command is forbidden.
- **Why D is incorrect**: Deployments belong to the `apps` group; a rule for the core group grants nothing for them.
</details>

---

### Question 6: Rolling Out a Gatekeeper Constraint Safely

Gatekeeper is installed with the ConstraintTemplate `K8sRequiredLabels` (`templates.gatekeeper.sh/v1`). The platform team wants a new constraint requiring a `cost-center` label on every namespace, but first wants to see which existing namespaces violate it, without blocking or warning anyone.

**How should the constraint be rolled out first?**

- **A.** With `enforcementAction: warn`, and then read the violations from the constraint's audit status
- **B.** With `enforcementAction: deny` and the webhook's `failurePolicy` set to `Ignore` for safety
- **C.** With `enforcementAction: dryrun`, then read the violations from the constraint's audit status
- **D.** As the ConstraintTemplate alone, which audits namespaces before any constraint is created

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
With `dryrun`, admission requests are neither denied nor warned. The audit controller still evaluates existing resources periodically and writes `status.totalViolations` and `status.violations` on the constraint, so the team can fix the namespaces before switching to `deny`.

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: namespaces-need-cost-center
spec:
  enforcementAction: dryrun
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Namespace"]
  parameters:
    labels: ["cost-center"]
```

#### Distractor Analysis
- **Why A is incorrect**: `warn` returns warnings to every user who creates or updates a namespace without the label.
- **Why B is incorrect**: `deny` rejects violating requests whenever the webhook is reachable; `Ignore` only matters when it is not.
- **Why D is incorrect**: A template only defines a constraint kind; nothing is evaluated until a constraint exists.
</details>

---

### Question 7: Secret Values in the Audit Log

The API server audit policy (`audit.k8s.io/v1`) begins with a rule that logs all requests at `RequestResponse`, followed by a rule that logs `secrets` at `Metadata`. A compliance review finds Secret values in the audit log. Every Secret access must still be logged with user, verb and time.

**Which policy change fixes this?**

- **A.** Add `omitStages: ["RequestReceived"]` to the first rule so that the Secret bodies are dropped
- **B.** Add `omitManagedFields: true` to the policy, so that Secret contents are dropped from events
- **C.** Insert a rule at the top with `level: None` for `secrets`, so that values are never logged
- **D.** Move the `Metadata` rule for `secrets` above the first rule, because the first match wins

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Audit policy rules are evaluated in order, and the first matching rule sets the level. Because the catch-all rule comes first, Secrets are logged with request and response bodies. With the `Metadata` rule first, Secret requests are logged with user, verb, resource and timestamp but no bodies, and everything else still falls through to the catch-all rule.

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - RequestReceived
rules:
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets"]
  - level: RequestResponse
```

#### Distractor Analysis
- **Why A is incorrect**: Omitting a stage only drops the events for that stage; the later `ResponseComplete` events still carry the bodies.
- **Why B is incorrect**: `omitManagedFields` only removes the `managedFields` metadata, not the Secret data.
- **Why C is incorrect**: `None` records nothing, so Secret access is no longer logged at all.
</details>

---

### Question 8: Failing Builds Only on Fixable Severe Vulnerabilities

The CI pipeline must fail the build when the image has HIGH or CRITICAL vulnerabilities for which a fixed version exists. Vulnerabilities without an available fix, and vulnerabilities of lower severity, must not fail the build.

**Which command implements this gate?**

- **A.** `trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed registry.example.com/app:1.4.2`
- **B.** `trivy image --exit-code 0 --severity HIGH,CRITICAL --ignore-unfixed registry.example.com/app:1.4.2`
- **C.** `trivy image --exit-code 1 --severity HIGH,CRITICAL --scanners vuln registry.example.com/app:1.4.2`
- **D.** `trivy image --exit-code 1 --scanners vuln --ignore-unfixed registry.example.com/app:1.4.2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`--severity HIGH,CRITICAL` limits the findings to those severities, `--ignore-unfixed` drops vulnerabilities that have no fixed version, and `--exit-code 1` makes Trivy exit non-zero when any finding remains, which fails the CI step.

#### Distractor Analysis
- **Why B is incorrect**: With exit code 0, Trivy succeeds even when it finds fixable HIGH or CRITICAL vulnerabilities, so the build never fails.
- **Why C is incorrect**: Without `--ignore-unfixed`, vulnerabilities with no available fix also fail the build.
- **Why D is incorrect**: Without `--severity`, every severity is included, so a fixable LOW finding fails the build.
</details>

---

### Question 9: Binding the SBOM to the Image

CI generates a CycloneDX SBOM (`sbom.cdx.json`) for each image it pushes. Auditors require each SBOM to be cryptographically bound to the exact image digest and verifiable later with the platform's public key, so that an admission policy can check it.

**Which step meets this requirement?**

- **A.** `cosign sign --key cosign.key` on the image digest, and upload `sbom.cdx.json` as a CI artifact
- **B.** `cosign attach sbom --sbom sbom.cdx.json` on the image digest, storing the SBOM beside the image
- **C.** Push `sbom.cdx.json` to the registry under the image's tag with a `.sbom` suffix for later lookup
- **D.** `cosign attest --key cosign.key --type cyclonedx --predicate sbom.cdx.json` on the image digest

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`cosign attest` wraps the SBOM in an in-toto statement whose subject is the image digest, signs it with the CI key and stores the attestation in the registry next to the image. Auditors and admission controllers verify it with `cosign verify-attestation --key cosign.pub --type cyclonedx` against the same digest, which proves both the content and the binding.

#### Distractor Analysis
- **Why A is incorrect**: The signature covers only the image; the SBOM in the CI store is not bound to it and is not signed.
- **Why B is incorrect**: `attach` stores the SBOM unsigned, so nothing proves who produced it or that it was not replaced.
- **Why C is incorrect**: Tags are mutable and the file is unsigned, so neither the binding nor the origin can be verified.
</details>

---

### Question 10: Identity-Based Authorisation in Linkerd

In a Linkerd mesh, the `payments` pods in namespace `pay` serve gRPC on port 9090. Only workloads running as ServiceAccount `orders` in namespace `shop` may call it; every other client, meshed or not, must be refused. Authorisation must rely on the mTLS workload identity, not on IP addresses or labels.

**Which configuration achieves this?**

- **A.** A Server for port 9090 and an AuthorizationPolicy on it requiring a MeshTLSAuthentication for `orders`
- **B.** A NetworkPolicy on `payments` that allows ingress on port 9090 only from pods labelled `app: orders`
- **C.** A Server for port 9090 and an AuthorizationPolicy on it requiring a NetworkAuthentication for `shop`
- **D.** A Server for port 9090, and the default inbound policy set to `all-authenticated` for all the `pay` pods

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A Linkerd Server selects the `payments` pods and port 9090; once it exists, traffic to that port is denied unless an AuthorizationPolicy allows it. An AuthorizationPolicy targeting the Server with a MeshTLSAuthentication that names the `orders` ServiceAccount in `shop` admits only clients presenting that mTLS identity, and refuses all other clients, meshed or not.

#### Distractor Analysis
- **Why B is incorrect**: NetworkPolicy works on labels and IP addresses, not on cryptographic workload identity.
- **Why C is incorrect**: NetworkAuthentication matches client IP ranges, which is exactly what the requirement rules out.
- **Why D is incorrect**: `all-authenticated` admits every meshed client, not only `orders`.
</details>

---
