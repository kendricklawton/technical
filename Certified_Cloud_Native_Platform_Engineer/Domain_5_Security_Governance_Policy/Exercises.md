# Domain 5: Security, Governance & Policy Enforcement — Performance Labs & Drills

---

## Lab 1: Enforce Read-Only Root Filesystem with a Kyverno ValidatingPolicy

### Objective
Create a Kyverno `ValidatingPolicy` (`policies.kyverno.io/v1`) with `validationActions: [Deny]` that mandates every container in non-system namespaces must specify `readOnlyRootFilesystem: true` within its `securityContext`.

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: require-readonly-rootfs
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: true      # also report on existing pods (PolicyReports)
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values: [kube-system, kube-public, kyverno]
  validations:
    - expression: "object.spec.containers.all(c, has(c.securityContext) && has(c.securityContext.readOnlyRootFilesystem) && c.securityContext.readOnlyRootFilesystem == true)"
      message: "Root filesystem must be mounted read-only (readOnlyRootFilesystem: true). Use emptyDir volumes for writable scratch directories."
```

### Verification
```bash
kubectl apply -f require-readonly-rootfs.yaml
# Test non-compliant pod (must be blocked)
kubectl run bad-pod --image=nginx --restart=Never
# Test compliant pod (must succeed)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: good-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      securityContext:
        readOnlyRootFilesystem: true
EOF
```

---

## Lab 2: Synchronize Cloud Secrets using External Secrets Operator (ESO)

### Objective
Configure an `ExternalSecret` resource that pulls a secret key from an existing `ClusterSecretStore` and generates a native Kubernetes Secret.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: api-gateway-credentials
  namespace: default
spec:
  refreshInterval: "15m"
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: synced-gateway-secret
    creationPolicy: Owner
  data:
    - secretKey: CLIENT_ID
      remoteRef:
        key: kv/production/apigw
        property: clientId
    - secretKey: CLIENT_SECRET
      remoteRef:
        key: kv/production/apigw
        property: clientSecret
```

### Verification
```bash
kubectl apply -f external-secret.yaml
kubectl get externalsecrets -n default
kubectl describe externalsecret api-gateway-credentials -n default
kubectl get secret synced-gateway-secret -n default -o yaml
```

---

## Lab 3: Cryptographic Image Signature Verification Policy

### Objective
Enforce a Kyverno `ImageValidatingPolicy` (`policies.kyverno.io/v1`) requiring all images from `ghcr.io/my-org/*` to be cryptographically signed with the platform team's Cosign key pair (public key file `cosign.pub`).

```bash
# ImageValidatingPolicy has no Secret reference for keys: embed the PEM public key inline
# (cosign.pub comes from `COSIGN_PASSWORD="" cosign generate-key-pair` or the platform team).
PUBKEY=$(sed 's/^/            /' cosign.pub)
kubectl apply -f - <<EOF
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: verify-cosign-signature
spec:
  webhookConfiguration:
    timeoutSeconds: 30
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
  matchImageReferences:
    - glob: "ghcr.io/my-org/*"
  attestors:
    - name: cosign
      cosign:
        key:
          data: |
${PUBKEY}
  validations:
    - expression: >-
        images.containers.map(image, verifyImageSignatures(image, [attestors.cosign])).all(e, e > 0)
      message: "Image is not signed by the platform Cosign key."
EOF
kubectl get imagevalidatingpolicies verify-cosign-signature
```

### Verification
```bash
kubectl get imagevalidatingpolicies
# An unsigned image from the protected registry path must be denied at admission:
kubectl run unsigned-test --image=ghcr.io/my-org/unsigned:1.0 --restart=Never
# Expected: admission webhook "...kyverno..." denied the request: Image is not signed by the platform Cosign key.
```
