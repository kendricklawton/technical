# Domain 5: Security, Governance & Policy Enforcement — In-Depth Master Study Guide

> [!IMPORTANT]
> **Exam Weighting & Core Architecture Focus:** Domain 5 accounts for **15% of the Certified Cloud Native Platform Engineer (CNPE)** examination. Questions test your mastery of platform policy enforcement: Kyverno declarative policies (validation, mutation, resource generation, and image signing verification), OPA Gatekeeper vs. Kubernetes native `ValidatingAdmissionPolicy` (CEL in v1.30+), External Secrets Operator (ESO) integration with enterprise vaults, automated TLS issuance with cert-manager, Cilium L7 network security, and FinOps cost allocation.

---

## 1. Kubernetes Policy Engines: Kyverno vs. OPA Gatekeeper vs. ValidatingAdmissionPolicy

Cloud-native platform engineers enforce enterprise governance and compliance guardrails using dynamic admission controllers:

```mermaid
flowchart TD
    API["API Request (kubectl / GitOps)"] --> Mutate["Mutating Admission Controller<br>(Kyverno injects defaults / securityContext)"]
    Mutate --> Schema["Schema Validation"]
    Schema --> Validate["Validating Admission Controller<br>(Kyverno / Gatekeeper / CEL Policy)"]
    Validate -- "Passed" --> etcd["etcd Persistence"]
    Validate -- "Violated" --> Reject["Admission Blocked (403 Forbidden)"]
```

### 1.1 Kyverno: Declarative Kubernetes-Native Policies

Kyverno is a CNCF-graduated policy engine. Since v1.17 its policies are CEL-based types in the `policies.kyverno.io/v1` API, modelled on Kubernetes' own admission policies (each kind also has a `Namespaced*` variant scoped to one namespace):

* **`ValidatingPolicy`:** CEL `validations` with `validationActions: [Deny]`, `[Audit]` or `[Warn]`; `matchConstraints` uses the same `resourceRules`/`namespaceSelector` shape as `ValidatingAdmissionPolicy`.
* **`MutatingPolicy`:** `mutations` using `ApplyConfiguration` or `JSONPatch` CEL expressions to inject securityContexts, labels or sidecars.
* **`GeneratingPolicy`:** creates downstream resources when a trigger occurs (e.g., a default-deny `NetworkPolicy` in every new `Namespace`), with `evaluation.synchronize` to keep them in place.
* **`ImageValidatingPolicy`:** verifies Cosign/Notary signatures and attestations (`matchImageReferences`, `attestors`, `verifyImageSignatures()`) before pods are admitted.
* **`DeletingPolicy`:** scheduled clean-up of matching resources.

> [!WARNING]
> The legacy `kyverno.io/v1` `ClusterPolicy`/`Policy` (rules with `validate`/`mutate`/`generate`/`verifyImages` blocks and `validationFailureAction`) were deprecated in Kyverno 1.19. Kyverno 1.20 rejects new or changed legacy policies and no longer evaluates them; migrate with the official CEL migration guide. Recognise the old syntax in existing repos, but write new policies with the types above.

```yaml
apiVersion: policies.kyverno.io/v1
kind: GeneratingPolicy
metadata:
  name: generate-default-network-policy
spec:
  evaluation:
    synchronize:
      enabled: true      # Kyverno reverts edits to, and re-creates deletions of, the generated object
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE]
        resources: [namespaces]
  generate:
    - template:
        interpolate: cel   # evaluates ((...)) placeholders as CEL before the YAML is parsed
        value: |
          apiVersion: networking.k8s.io/v1
          kind: NetworkPolicy
          metadata:
            name: default-deny-ingress
            namespace: ((object.metadata.name))
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
---
# The Kyverno background controller creates the downstream objects, so it needs RBAC for them
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kyverno:background-controller:networkpolicies
  labels:
    rbac.kyverno.io/aggregate-to-background-controller: "true"
rules:
  - apiGroups: [networking.k8s.io]
    resources: [networkpolicies]
    verbs: [create, update, patch, delete, get, list, watch]
```

### 1.2 Kubernetes Native `ValidatingAdmissionPolicy` (CEL Engine)

Kubernetes ships native **`ValidatingAdmissionPolicy`** (`admissionregistration.k8s.io/v1`; alpha in v1.26, beta in v1.28, GA in v1.30) using the Common Expression Language (CEL):
* **Zero Webhook Latency:** Evaluated directly in-process inside `kube-apiserver`, eliminating external webhook network round-trips, timeout failures, and certificate bootstrapping overhead!

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: "require-non-root.platform.corp"
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  validations:
    - expression: "object.spec.securityContext.runAsNonRoot == true || object.spec.containers.all(c, has(c.securityContext) && c.securityContext.runAsNonRoot == true)"
      message: "Containers must strictly enforce runAsNonRoot: true"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: "require-non-root-binding"
spec:
  policyName: "require-non-root.platform.corp"
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchExpressions:
        - key: environment
          operator: In
          values: [production]
```

---

## 2. Secrets Governance: External Secrets Operator (ESO)

Storing secrets directly in Git (even in private repositories) violates GitOps security principles. The **External Secrets Operator (ESO)** synchronizes credentials from enterprise vaults directly into native Kubernetes `v1/Secret` objects.

```mermaid
flowchart LR
    Vault["External Vault<br>(AWS Secrets Manager / HashiCorp Vault / GCP)"]
    
    subgraph K8s["Kubernetes Cluster"]
        CSS["ClusterSecretStore<br>(Authenticates to Vault via IAM/WIF)"]
        ES["ExternalSecret CRD<br>(Defines which keys to fetch)"]
        Sec["Kubernetes v1/Secret<br>(Native In-Memory Secret)"]
        Pod["Workload Pod"]
    end

    Vault <==|"Syncs every 1h"| CSS --> ES --> Sec --> Pod
```

### 2.1 Production `ExternalSecret` Specification

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  refreshInterval: 1h # Polling interval for secret rotation
  secretStoreRef:
    name: enterprise-vault
    kind: ClusterSecretStore
  target:
    name: app-db-secret # Target Kubernetes Secret name
    creationPolicy: Owner
  data:
    - secretKey: DB_PASSWORD # Key name inside the Kubernetes Secret
      remoteRef:
        key: production/order-service/database # Path in Vault
        property: password
```

---

## 3. Automated Certificate Lifecycle with Cert-Manager

Cert-manager automates the issuance and renewal of X.509 TLS certificates from Let's Encrypt (ACME), HashiCorp Vault, or private enterprise CAs:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform-alerts@enterprise.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token
              key: api-token
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-platform-tls
  namespace: ingress-gateway
spec:
  secretName: wildcard-platform-tls-cert
  issuerRef:
    name: letsencrypt-production
    kind: ClusterIssuer
  commonName: "*.enterprise.com"
  dnsNames:
    - "*.enterprise.com"
```

* **Automatic Renewal:** Cert-manager checks certificate validity daily and automatically initiates ACME renewal **30 days before certificate expiration**.

---

## 4. Zero-Trust Network Security: Cilium L7 Network Policies

Standard Kubernetes `NetworkPolicy` operates only at Layer 3 and Layer 4 (IPs and TCP/UDP ports). **Cilium** leverages eBPF in the Linux kernel to enforce application-layer (Layer 7) filtering:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: secure-payment-api
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: payment-api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: web-frontend
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              # Allow GET /api/v1/payments and POST /api/v1/checkout only!
              - method: "GET"
                path: "/api/v1/payments"
              - method: "POST"
                path: "/api/v1/checkout"
```
