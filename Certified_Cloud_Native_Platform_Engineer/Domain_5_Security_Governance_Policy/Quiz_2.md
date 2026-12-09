# Domain 5 — Quiz 2: Security and Policy Enforcement — Supply Chain Security and Compliance

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 15%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Only Signed Production Images

Pods may only run images from `registry.example.com/prod/*` that are signed with the platform's cosign key, and pods with unsigned images must be rejected at admission. The cluster runs Kyverno 1.20.

**Which policy enforces this?**

- **A.** A `kyverno.io/v1` ClusterPolicy with a `verifyImages` rule that holds the same cosign public key
- **B.** A ValidatingPolicy whose CEL check requires every image reference to end with an `@sha256:` digest
- **C.** An ImageValidatingPolicy with a cosign key attestor, the signature check and `validationActions: [Audit]`
- **D.** An ImageValidatingPolicy for `registry.example.com/prod/*` with a cosign key attestor and `[Deny]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
A `policies.kyverno.io/v1` ImageValidatingPolicy selects images with `matchImageReferences` (here `glob: "registry.example.com/prod/*"`) and declares an attestor named `cosign` whose public key is set in `cosign.key.data`. Its validation expression, `images.containers.map(image, verifyImageSignatures(image, [attestors.cosign])).all(e, e > 0)`, requires at least one valid signature for every container image, and `validationActions: [Deny]` rejects pods that fail it.

#### Distractor Analysis
- **Why A is incorrect**: The legacy `kyverno.io/v1` ClusterPolicy kind is blocked in Kyverno 1.20.
- **Why B is incorrect**: A digest makes the reference immutable but proves nothing about who built or signed the image.
- **Why C is incorrect**: `Audit` admits pods with unsigned images and only reports them.
</details>

---

### Question 2: An Incomplete Violation List

Gatekeeper's audit shows `status.totalViolations: 340` on the constraint `require-cost-center`, but `status.violations` lists only 20 entries. The compliance team needs the complete list of violating resources in the constraint status for its quarterly report.

**Which change provides the complete list?**

- **A.** Switch the constraint to `enforcementAction: dryrun`, which records every violation in its status
- **B.** Raise the audit controller's `--constraint-violations-limit` flag, whose default value is 20
- **C.** Shorten `--audit-interval`, so the remaining violations are appended on the following audit runs
- **D.** Set `--audit-from-cache=true`, so that audit reads every object from the controller's informer cache

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
To keep constraint objects small, the audit controller stores at most `--constraint-violations-limit` violations (default 20) in each constraint's `status.violations`, while `status.totalViolations` still counts all of them. Raising the limit to cover the 340 violations records the full list, within the size limits of a Kubernetes object.

#### Distractor Analysis
- **Why A is incorrect**: The enforcement action affects admission only; the audit status is capped the same way.
- **Why C is incorrect**: Each audit run replaces the status with the current violations up to the same cap; nothing is appended.
- **Why D is incorrect**: That flag changes where audit reads objects from, not how many violations it records.
</details>

---

### Question 3: Provenance the Build Cannot Forge

Builds run as Tekton PipelineRuns. Auditors now require signed SLSA provenance for every image built, produced by the build platform itself rather than by steps that developers write, so that a compromised build step cannot forge it.

**Which approach meets this requirement?**

- **A.** Install Tekton Chains, which observes completed TaskRuns and signs the images and their provenance
- **B.** Add a final Task that runs `cosign attest` using a provenance file written by an earlier build step
- **C.** Enable Tekton Results to archive each PipelineRun record, and present the records as provenance
- **D.** Require an ImageValidatingPolicy in each cluster to generate provenance when images are admitted

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Tekton Chains is a controller that runs outside the pipelines. It watches TaskRuns, reads the image results they declare (such as `IMAGE_URL` and `IMAGE_DIGEST`), generates SLSA provenance from what the platform observed, and signs the image and the provenance with a key that pipeline steps cannot access. The attestations are stored in the registry next to the image.

#### Distractor Analysis
- **Why B is incorrect**: The provenance comes from a developer-controlled step, and the signing key must be available inside the pipeline, so a compromised step could forge it.
- **Why C is incorrect**: Results stores run records; it creates no signed attestation bound to the image.
- **Why D is incorrect**: Admission policies verify attestations; they cannot generate provenance and know nothing about how an image was built.
</details>

---

### Question 4: Which Images Are Affected?

A critical CVE is published for a widely used logging library. Within the hour, the security team must identify which of the 600 images running in production contain a vulnerable version. A CycloneDX SBOM generated at build time is stored for every image, and pulling 600 images from the registry would take too long.

**Which approach meets the deadline?**

- **A.** Rebuild every image on the latest base image, so the pipeline scans report the vulnerable ones
- **B.** Run `trivy image` against all 600 image references, so Trivy downloads and rescans each image
- **C.** Run `trivy sbom` on each stored SBOM, which rescans it against the latest vulnerability database
- **D.** Run `cosign verify` on each image, as the signature payload lists the dependency versions inside

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
`trivy sbom` matches the component list recorded in an SBOM against the current vulnerability database, without pulling any image. Rescanning 600 stored SBOMs takes minutes, which is exactly why platforms keep an SBOM inventory for every image they run.

#### Distractor Analysis
- **Why A is incorrect**: Rebuilding replaces images instead of identifying the affected ones, and takes far longer than an hour.
- **Why B is incorrect**: It works, but it downloads every image, which the team has ruled out as too slow.
- **Why D is incorrect**: A signature payload holds the image digest and optional annotations, not the dependency list.
</details>

---

### Question 5: Granting `view` Without Holding It

Access managers in namespace `team-a` must be able to grant the built-in `view` ClusterRole to team members through RoleBindings in `team-a`. They must not be able to read workloads themselves, and must not be able to grant any other role, such as `admin`.

**Which permissions should the access managers receive in `team-a`?**

- **A.** A Role with rolebindings permissions plus `bind` on the `view` ClusterRole via `resourceNames: [view]`
- **B.** A Role with permissions on rolebindings, plus a RoleBinding that grants the access managers `view`
- **C.** A Role with permissions on rolebindings plus the `escalate` verb on the `clusterroles` resource
- **D.** A Role with permissions on rolebindings only, since creating bindings does not need further checks

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
RBAC escalation prevention allows creating a RoleBinding only if the user already holds every permission in the referenced role within that namespace, or has the `bind` verb on that role. A rule for `clusterroles` in the `rbac.authorization.k8s.io` group with verb `bind` and `resourceNames: ["view"]` lets the access managers bind `view` in `team-a` without holding its permissions, and binding any other role is still refused.

#### Distractor Analysis
- **Why B is incorrect**: Holding `view` would let them bind it, but it also gives them read access to workloads, which is forbidden.
- **Why C is incorrect**: `escalate` applies to creating and updating roles, not bindings, so binding `view` is still refused, and it would let them write roles with arbitrary permissions.
- **Why D is incorrect**: Escalation prevention refuses the binding, because they hold neither the permissions in `view` nor `bind` on it.
</details>

---

### Question 6: One Caller, One Operation

Namespace `payments` runs the `payments-api` workload in an Istio mesh with STRICT mTLS. Only the `checkout` ServiceAccount in namespace `shop` may call `POST /charge` on it; every other caller, path and method must be denied.

**Which AuthorizationPolicy achieves this?**

- **A.** An ALLOW policy on `payments-api` with `source.namespaces: ["shop"]`, limited to `POST /charge`
- **B.** A DENY policy on `payments-api` whose rule matches `notPrincipals` set to the checkout identity
- **C.** An ALLOW policy on `payments-api` with `source.requestPrincipals` for checkout on `POST /charge`
- **D.** An ALLOW policy on `payments-api` with principal `cluster.local/ns/shop/sa/checkout` on `POST /charge`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`principals` match the mTLS peer identity, which Istio derives from the client's ServiceAccount as `cluster.local/ns/<namespace>/sa/<name>`. Once an ALLOW policy applies to a workload, any request that matches none of its rules is denied, so only `POST /charge` from `checkout` gets through.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-api-charge
  namespace: payments
spec:
  selector:
    matchLabels:
      app: payments-api
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/shop/sa/checkout"]
      to:
        - operation:
            methods: ["POST"]
            paths: ["/charge"]
```

#### Distractor Analysis
- **Why A is incorrect**: Every workload in `shop` could call the operation, not only `checkout`.
- **Why B is incorrect**: It denies other callers, but `checkout` may then call every path and method.
- **Why C is incorrect**: `requestPrincipals` come from validated JWTs, not the mTLS identity; with no JWT, nothing matches and `checkout` is denied too.
</details>

---

### Question 7: A Continuous Compliance Record

The compliance team wants a continuously updated, per-namespace record of which Deployments, existing and new, lack memory limits. Nobody may be blocked or see warnings, the results must be readable as Kubernetes resources, and the cluster runs Kyverno 1.20.

**Which policy meets these requirements?**

- **A.** A ValidatingPolicy with `validationActions: [Deny]` and its webhook `failurePolicy` set to `Ignore`
- **B.** A `kyverno.io/v1` ClusterPolicy in audit mode, because only legacy policies write policy reports
- **C.** A ValidatingPolicy with `validationActions: [Audit]`, whose results are written to policy reports
- **D.** A MutatingPolicy that adds default memory limits and notes each change in a Deployment annotation

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
With `validationActions: [Audit]`, Kyverno admits every request and records the result. Background scanning, enabled by default, also evaluates existing Deployments, and Kyverno writes the results into namespaced policy report resources that compliance tooling and `kubectl` can read.

#### Distractor Analysis
- **Why A is incorrect**: `Deny` rejects violating requests whenever Kyverno is reachable; `Ignore` only applies when it is not.
- **Why B is incorrect**: The legacy kinds are blocked in 1.20, and the CEL-based policies produce reports too.
- **Why D is incorrect**: Mutation changes the workloads instead of reporting on them, and it produces no report resource.
</details>

---

### Question 8: Catching Misconfigurations Before Deployment

Kubernetes manifests and Helm charts live in the `deploy/` directory of each repository. The pipeline must fail before anything is applied to a cluster when they contain HIGH or CRITICAL misconfigurations, such as privileged containers or missing resource limits.

**Which command implements this gate?**

- **A.** `trivy image --scanners misconfig --exit-code 1 --severity HIGH,CRITICAL registry.example.com/app:1.4.2`
- **B.** `trivy config --exit-code 1 --severity HIGH,CRITICAL --helm-values deploy/values-prod.yaml ./deploy`
- **C.** `trivy k8s --report summary --exit-code 1 --severity HIGH,CRITICAL --include-namespaces prod`
- **D.** `trivy fs --scanners vuln --exit-code 1 --severity HIGH,CRITICAL --skip-dirs node_modules ./deploy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`trivy config` scans infrastructure-as-code files, including Kubernetes manifests and Helm charts rendered with the given values, against its built-in misconfiguration checks. With `--severity HIGH,CRITICAL` and `--exit-code 1`, the CI step fails on those findings before anything reaches a cluster.

#### Distractor Analysis
- **Why A is incorrect**: Image misconfiguration scanning checks the image's own configuration, not the manifests and charts in the repository.
- **Why C is incorrect**: `trivy k8s` scans workloads already running in a cluster, which is too late.
- **Why D is incorrect**: `--scanners vuln` finds vulnerable dependencies, not misconfigurations.
</details>

---

### Question 9: A Pod That Needs No API Credential

A penetration test showed that a compromised `web` pod could call the API server with the ServiceAccount token mounted in it. The `web` application never talks to the Kubernetes API. The team wants the pod to hold no Kubernetes API credential at all.

**Which change achieves this?**

- **A.** Remove every RoleBinding that references the `web` ServiceAccount, leaving it without any role
- **B.** Set `automountServiceAccountToken: false` in the `web` pod spec, so that no token is mounted
- **C.** Mount a projected ServiceAccount token with `expirationSeconds: 600` in place of the default one
- **D.** Add an egress NetworkPolicy blocking the API server's address from the `web` pods' namespace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
With `automountServiceAccountToken: false` on the pod (or on its ServiceAccount, which the pod setting overrides), the kubelet does not project a token volume, so the container holds no API credential that could be stolen.

#### Distractor Analysis
- **Why A is incorrect**: The token is still mounted and still authenticates the pod, with the permissions every authenticated identity has, such as API discovery.
- **Why C is incorrect**: A short-lived token is still a credential, and the kubelet keeps refreshing it.
- **Why D is incorrect**: The token stays in the pod and can be exfiltrated and used from elsewhere.
</details>

---

### Question 10: A Policy That Does Nothing

The platform team applied a ValidatingAdmissionPolicy (`admissionregistration.k8s.io/v1`) whose CEL expression rejects containers using the `:latest` tag. `kubectl apply` succeeded and the policy's status shows no type-checking warnings, yet pods using `:latest` images are still admitted in every namespace.

**What is missing?**

- **A.** The `ValidatingAdmissionPolicy` feature gate, which is disabled by default and must be enabled first
- **B.** `failurePolicy: Fail` on the policy, because without it violations are only logged as events
- **C.** A ValidatingAdmissionPolicyBinding; a policy has no effect until a binding references it
- **D.** `spec.validationActions: [Deny]` on the policy, because it runs in audit-only mode by default

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A ValidatingAdmissionPolicy only defines the logic. A ValidatingAdmissionPolicyBinding puts it into effect: it names the policy in `policyName`, sets `validationActions` (for example `[Deny]`), and can narrow its scope with `matchResources`. Without a binding, the policy is never evaluated.

#### Distractor Analysis
- **Why A is incorrect**: ValidatingAdmissionPolicy is GA and enabled by default.
- **Why B is incorrect**: `failurePolicy` defaults to `Fail` and governs errors while evaluating the policy, not violations.
- **Why D is incorrect**: `validationActions` is a field of the binding, not of the policy.
</details>

---
