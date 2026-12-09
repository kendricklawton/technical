# Domain 5 — Quiz 3: Security and Policy Enforcement — Workload Identity, Mesh Security and Governance Operations

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A Slow Registry Behind a Webhook

An in-house image-verification webhook checks signatures against a remote registry. It is registered with `failurePolicy: Fail` and the default timeout. When the registry is slow, pod creation fails with `failed calling webhook "verify.images.acme.io": failed to call webhook: Post "https://image-verifier.policy-system.svc:443/validate?timeout=10s": context deadline exceeded`. Registry responses occasionally take up to 20 seconds, and the policy must stay fail-closed.

**Which change addresses this?**

- **A.** Set `failurePolicy: Ignore`, so that slow registry responses no longer reject the pod creation
- **B.** Raise `timeoutSeconds` to 25, which stays under the 30-second maximum the API server accepts
- **C.** Raise `timeoutSeconds` to 60, so that even the slowest registry responses have time to finish
- **D.** Set `reinvocationPolicy: IfNeeded`, so that the API server calls the webhook again after a timeout

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
For `admissionregistration.k8s.io/v1` webhooks, `timeoutSeconds` defaults to 10 and must be between 1 and 30. A value of 25 covers the 20-second worst case with some margin, and `failurePolicy: Fail` still rejects requests whenever the webhook fails or times out. Caching verification results inside the webhook further reduces how often the registry is called.

#### Distractor Analysis
- **Why A is incorrect**: `Ignore` makes the policy fail-open, so unverified images are admitted whenever the registry is slow.
- **Why C is incorrect**: The API server rejects webhook configurations with a timeout above 30 seconds.
- **Why D is incorrect**: `reinvocationPolicy` exists only for mutating webhooks and re-invokes them after later mutations, not after timeouts.
</details>

---

### Question 2: Upgrades Without Surprise Rejections

Tenant namespaces enforce the `restricted` Pod Security Standard with `pod-security.kubernetes.io/enforce-version: latest`. The security team wants to guarantee that, after each Kubernetes minor upgrade, enforcement cannot start rejecting workloads because of check changes in the new release, while still seeing which pods would fail the new release's checks. The cluster currently runs v1.37.

**Which labelling meets these requirements?**

- **A.** Set `enforce-version: latest` and `warn-version: v1.37`, so warnings use the version in use today
- **B.** Remove the `enforce` label during the upgrade, and restore it once workloads have been re-tested
- **C.** Pin `enforce-version: v1.37`, and set both `warn-version` and `audit-version` to `latest`
- **D.** Switch `enforce` to `baseline` and set `warn: restricted` for the duration of the upgrade window

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Each Pod Security Admission mode can be pinned to the checks of a specific release. With `enforce-version: v1.37`, enforcement keeps using the v1.37 definitions of `restricted` after the upgrade, so nothing new is rejected. `warn-version: latest` and `audit-version: latest` evaluate the new release's checks and report pods that would fail them. Once those are fixed, the team raises the pinned enforce version.

#### Distractor Analysis
- **Why A is incorrect**: It is reversed: enforcement follows the new release immediately, while the warnings keep using the old checks.
- **Why B is incorrect**: Nothing is enforced during the upgrade window.
- **Why D is incorrect**: It weakens enforcement to `baseline` for the whole window.
</details>

---

### Question 3: Who Still Receives Plaintext?

Namespace `orders` runs Istio sidecars with PeerAuthentication in `PERMISSIVE` mode. Before switching to `STRICT`, the team must find which `orders` workloads still receive plaintext requests. They will group `istio_requests_total` by `destination_workload` over the last day, and need the right label selector.

**Which label selector finds the plaintext traffic?**

- **A.** `reporter="source", destination_workload_namespace="orders", source_workload!="unknown"`
- **B.** `reporter="destination", destination_workload_namespace="orders", connection_security_policy="mutual_tls"`
- **C.** `reporter="source", destination_workload_namespace="orders", connection_security_policy="none"`
- **D.** `reporter="destination", destination_workload_namespace="orders", connection_security_policy!="mutual_tls"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Only the server-side proxy knows whether an inbound connection used mutual TLS, so `connection_security_policy` is populated on metrics with `reporter="destination"`: `mutual_tls` for mTLS and `none` for plaintext. Selecting everything that is not `mutual_tls` shows which `orders` workloads still receive plaintext; their access logs then reveal the client addresses.

#### Distractor Analysis
- **Why A is incorrect**: It counts all traffic from meshed clients, whatever its encryption, and plaintext callers are usually unmeshed clients that report nothing.
- **Why B is incorrect**: It selects the mutual TLS traffic, the opposite of what is needed.
- **Why C is incorrect**: Metrics reported by the client side set `connection_security_policy` to `unknown`, so this matches nothing.
</details>

---

### Question 4: Exec Sessions Missing From the Audit Log

Compliance requires every `kubectl exec` into a pod to be recorded in the API server audit log with the user and the target pod. The audit policy's first rule is `level: Metadata` with `resources: [{group: "", resources: ["pods"]}]`, and its final rule is a catch-all with `level: None`. Pod creations and deletions appear in the log, but exec sessions do not.

**Which change records the exec sessions?**

- **A.** Add `pods/exec` and `pods/attach` to the rule's resources, since subresources must be listed
- **B.** Raise the rule's level to `RequestResponse`, so that exec requests are captured with bodies
- **C.** Remove `RequestReceived` from `omitStages`, since exec sessions are logged only at that stage
- **D.** Add `verbs: ["exec"]` to the rule, so that exec calls are matched along with the pod resource

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
In an audit policy, `pods` matches only the pod resource itself. Exec and attach requests target the `pods/exec` and `pods/attach` subresources, which must be listed explicitly (or matched with `pods/*`). Otherwise they fall through to the catch-all `None` rule. With the subresources added, the `Metadata` rule records the user, verb, pod and namespace of every session.

#### Distractor Analysis
- **Why B is incorrect**: The level only controls how much is recorded for matching requests; exec requests still do not match the rule.
- **Why C is incorrect**: Omitted stages only drop events for matching requests; exec requests match no logging rule at all.
- **Why D is incorrect**: There is no `exec` verb; exec is a request on the `pods/exec` subresource.
</details>

---

### Question 5: A Default NetworkPolicy for Every Tenant

On Kyverno 1.20, every new namespace labelled `tenant: "true"` must automatically receive a default-deny NetworkPolicy, and if a tenant deletes or edits that NetworkPolicy, it must be restored automatically.

**Which policy implements this?**

- **A.** A `kyverno.io/v1` ClusterPolicy with a `generate` rule and `synchronize: true` for each namespace
- **B.** A `policies.kyverno.io/v1` MutatingPolicy that matches the namespaces and adds the NetworkPolicy
- **C.** A Gatekeeper constraint that rejects pods in tenant namespaces until a NetworkPolicy is created
- **D.** A `policies.kyverno.io/v1` GeneratingPolicy that matches tenant namespaces, with synchronization on

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
A GeneratingPolicy creates downstream resources when a matching trigger, here a tenant namespace, is admitted. With synchronization enabled, Kyverno keeps the generated NetworkPolicy in line with the policy: it recreates the NetworkPolicy if it is deleted and reverts changes made to it.

#### Distractor Analysis
- **Why A is incorrect**: The legacy `kyverno.io/v1` ClusterPolicy kind is blocked in Kyverno 1.20.
- **Why B is incorrect**: Mutation changes only the object being admitted (the namespace); it cannot create other resources.
- **Why C is incorrect**: Gatekeeper validates and cannot create the NetworkPolicy; it would block tenants instead of protecting them automatically.
</details>

---

### Question 6: A Cloud Key in a Values File

A developer committed a cloud access key into a Helm values file. The platform wants CI to fail every pipeline whose repository checkout contains hard-coded secrets, before any image is built.

**Which step implements this?**

- **A.** `trivy fs --scanners vuln --exit-code 1 .` as the first step of the pipeline, on the checkout
- **B.** `trivy fs --scanners secret --exit-code 1 .` as the first step of the pipeline, on the checkout
- **C.** `trivy config --exit-code 1 .` as the first step of the pipeline, on the repository checkout
- **D.** `trivy image --scanners secret --exit-code 1` on the image, after it has been built and then pushed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Trivy's secret scanner searches files for credentials such as cloud access keys, tokens and private keys using built-in rules. Running it with `fs` on the checkout as the first step, with `--exit-code 1`, fails the pipeline before any image is built. The leaked key must still be revoked and rotated, because it already exists in the Git history.

#### Distractor Analysis
- **Why A is incorrect**: The `vuln` scanner only finds vulnerable dependencies, not secrets.
- **Why C is incorrect**: `trivy config` checks for misconfigurations, not hard-coded secrets.
- **Why D is incorrect**: It runs after build and push, which is too late, and the values file is not inside the image.
</details>

---

### Question 7: Rotated Passwords That Never Arrive

An `external-secrets.io/v1` ExternalSecret with `refreshInterval: 1h` syncs a database password into Secret `db-creds`. After the password is rotated in the vault, `db-creds` updates within the hour, but the application keeps using the old password until its pods restart. The app reads `DB_PASSWORD` from an environment variable set with `secretKeyRef`, and it can re-read a file when it changes.

**Which change lets the application pick up rotated passwords without restarts?**

- **A.** Mount `db-creds` as a volume without `subPath`, and have the application read the password file
- **B.** Lower the ExternalSecret `refreshInterval` to 1m, so the environment variable updates sooner
- **C.** Mount the `password` key of `db-creds` with `subPath: password` into the app's config directory
- **D.** Set `target.creationPolicy: Merge` on the ExternalSecret, so updates merge into running pods

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The kubelet periodically refreshes Secret volumes, so the mounted file changes in place shortly after `db-creds` is updated, and the application re-reads it. Environment variables, by contrast, are set once when the container starts.

#### Distractor Analysis
- **Why B is incorrect**: Environment variables are fixed at container start, however often the Secret is refreshed.
- **Why C is incorrect**: Files mounted with `subPath` do not receive Secret updates.
- **Why D is incorrect**: `creationPolicy` controls how ESO owns the target Secret, not how running pods consume it.
</details>

---

### Question 8: An Authenticated Default for the Mesh

In a Linkerd mesh, the platform wants every meshed workload, by default, to accept only mTLS-authenticated connections from meshed clients in the same cluster. Workloads with their own Server and AuthorizationPolicy resources keep those rules, and workloads without them must still accept in-cluster meshed traffic.

**Which configuration achieves this?**

- **A.** Set the default inbound policy to `cluster-unauthenticated` for the whole of the mesh at install
- **B.** Set the default inbound policy to `all-authenticated` for the whole of the mesh at install time
- **C.** Set the default inbound policy to `cluster-authenticated` for the whole of the mesh at install
- **D.** Set the default inbound policy to `deny` for the whole of the mesh at install time, to be safe

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
`cluster-authenticated` allows only mTLS-authenticated (meshed) clients from the cluster's networks. It is set mesh-wide with the `proxy.defaultInboundPolicy` value at install, and can be overridden per namespace or workload with the `config.linkerd.io/default-inbound-policy` annotation. Explicit Server and AuthorizationPolicy resources still take precedence for the ports they cover.

#### Distractor Analysis
- **Why A is incorrect**: `cluster-unauthenticated` also accepts plaintext connections from clients in the cluster network.
- **Why B is incorrect**: `all-authenticated` accepts authenticated clients from anywhere, including other clusters, not only the same cluster.
- **Why D is incorrect**: `deny` refuses all traffic to workloads without explicit authorisation, so they stop accepting in-cluster meshed traffic.
</details>

---

### Question 9: Requiring an SBOM at Admission

Compliance now requires every image admitted to production namespaces to carry a CycloneDX SBOM attestation signed by the CI key, not just an image signature. The cluster runs Kyverno 1.20.

**Which policy enforces this?**

- **A.** An ImageValidatingPolicy that verifies a CycloneDX attestation signed by the CI key on each image
- **B.** A ValidatingPolicy that requires an `sbom-url` annotation on every pod pointing to the stored SBOM
- **C.** A Gatekeeper constraint that requires each image to be referenced by digest instead of by a tag
- **D.** An ImageValidatingPolicy that verifies the image signature only, since signed builds imply an SBOM

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
An ImageValidatingPolicy can declare the expected in-toto attestation type (CycloneDX) alongside a cosign attestor holding the CI public key, and verify that a signed attestation of that type exists for every image. With `validationActions: [Deny]`, images without a valid SBOM attestation are rejected at admission.

#### Distractor Analysis
- **Why B is incorrect**: An annotation is an unverified claim that anyone creating the pod can add.
- **Why C is incorrect**: A digest makes the reference immutable but says nothing about whether an SBOM exists.
- **Why D is incorrect**: A signature proves the image's origin, not that an SBOM was produced and attested.
</details>

---

### Question 10: Extending `edit` to a Platform CRD

The platform installs the CRD `databases.platform.acme.io`. Tenants who hold the built-in `edit` ClusterRole in their namespaces must automatically be able to manage `databases` there, without new RoleBindings in any namespace.

**Which change achieves this?**

- **A.** Add the `databases` rules directly to the built-in `edit` ClusterRole with `kubectl edit clusterrole`
- **B.** Create a ClusterRole for `databases` labelled `rbac.authorization.k8s.io/aggregate-to-edit: "true"`
- **C.** Create a RoleBinding in every tenant namespace granting a new `databases` ClusterRole to tenants
- **D.** Create a ClusterRoleBinding that grants a new `databases` ClusterRole to the tenants' shared group

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`edit` is an aggregated ClusterRole: its `aggregationRule` selects ClusterRoles labelled `rbac.authorization.k8s.io/aggregate-to-edit: "true"`, and a controller merges their rules into it. Every existing binding to `edit` then covers `databases` in that binding's namespace. Platform CRDs usually also carry the `aggregate-to-admin` label, plus `aggregate-to-view` on a read-only ClusterRole.

#### Distractor Analysis
- **Why A is incorrect**: The aggregation controller overwrites the rules of an aggregated ClusterRole, so manual edits are lost.
- **Why C is incorrect**: It requires new RoleBindings in every namespace, which the requirement rules out.
- **Why D is incorrect**: A ClusterRoleBinding grants access in every namespace, not only where tenants hold `edit`.
</details>

---
