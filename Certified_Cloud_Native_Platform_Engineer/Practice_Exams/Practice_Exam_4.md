# CNPE Full-Length Performance Practice Exam 4

**Time Limit:** 120 Minutes  
**Passing Score:** 70% (Score Target: $\ge 80\%$)  
**Topology:** Kubernetes v1.37, Argo CD 3.x, Argo Rollouts, Flux, Crossplane v2 (namespaced XRs), Kyverno 1.20 (`policies.kyverno.io/v1`), ESO (`external-secrets.io/v1`), OpenTelemetry Operator, KEDA, Gateway API, Cilium  
**Format:** 15 Real-World Hands-On Platform Engineering Tasks with Full Solution Manifests & Verification Commands

---

### Task 1: Argo CD Sync Phases & PreSync Database Migration Hook (Weight: 7%)
**Scenario:** A deployment `web-app` requires a database migration script to run and finish successfully before the new application pods are deployed. If the migration fails, the sync must abort immediately.
**Requirements:**
1. Create a Kubernetes `Job` named `db-migration-job` in namespace `production`.
2. Configure Argo CD annotations:
   - `argocd.argoproj.io/hook: PreSync`
   - `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation`
3. Job must execute container image `postgres:16-alpine` running `echo Migrating DB schema; exit 0`.

**Solution:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration-job
  namespace: production
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: postgres:16-alpine
          command: ["sh", "-c", "echo Migrating DB schema; exit 0"]
```
**Verification:**
```bash
kubectl apply -f migration-hook.yaml
argocd app sync web-app
```

---

### Task 2: Crossplane Connection Secret Propagation (Weight: 8%)
**Scenario:** Configure a Crossplane v2 `Composition` so that credentials generated for a managed MySQL database are automatically available as a Kubernetes Secret in the tenant's namespace.
**Requirements:**
1. Let Crossplane generate the master password into a Secret named `<xr-name>-mysql-password` (`autoGeneratePassword` + `passwordSecretRef`).
2. Write the connection details (endpoint, port, username, password) to a Secret named `<xr-name>-mysql-conn`. Namespaced MRs write connection Secrets into their own namespace (= the XR's tenant namespace), so no `crossplane-system` copy or claim propagation is needed. `publishConnectionDetailsTo` and `writeConnectionSecretsToNamespace` belong to the removed v1 claim model.

**Solution:**
```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: mysql-with-secrets
  labels:
    provider: aws
spec:
  compositeTypeRef:
    apiVersion: database.platform.io/v1alpha1
    kind: XDatabase
  mode: Pipeline             # the only mode in Crossplane v2 (native `resources:` P&T was removed)
  pipeline:
    - step: patch-and-transform
      functionRef:
        name: function-patch-and-transform
      input:
        apiVersion: pt.fn.crossplane.io/v1beta1
        kind: Resources
        resources:
          - name: mysql-instance
            base:
              apiVersion: rds.aws.m.upbound.io/v1beta1
              kind: Instance
              spec:
                forProvider:
                  region: us-east-1
                  engine: mysql
                  engineVersion: "8.4"
                  instanceClass: db.t4g.micro
                  allocatedStorage: 20
                  username: appadmin
                  autoGeneratePassword: true
                  passwordSecretRef:
                    key: password
                  skipFinalSnapshot: true
            patches:
              - type: FromCompositeFieldPath
                fromFieldPath: metadata.name
                toFieldPath: spec.forProvider.passwordSecretRef.name
                transforms:
                  - type: string
                    string:
                      type: Format
                      fmt: "%s-mysql-password"
              - type: FromCompositeFieldPath
                fromFieldPath: metadata.name
                toFieldPath: spec.writeConnectionSecretToRef.name
                transforms:
                  - type: string
                    string:
                      type: Format
                      fmt: "%s-mysql-conn"
              - type: ToCompositeFieldPath
                fromFieldPath: status.atProvider.id
                toFieldPath: status.dbInstanceId
    - step: auto-ready
      functionRef:
        name: function-auto-ready
```
**Verification:**
```bash
kubectl get xdatabase orders-db -n team-orders
kubectl get secret orders-db-mysql-conn -n team-orders -o jsonpath='{.data}' | jq 'keys'   # endpoint, port, username, password
```

---

### Task 3: OpenTelemetry OTTL Span Attribute Enrichment (Weight: 7%)
**Scenario:** Enrich all incoming OpenTelemetry trace spans with the Kubernetes cluster name (`production-us-east-1`) and cloud provider environment (`aws`) using the OTel Collector `transform` processor.

**Solution:**
```yaml
processors:
  transform:
    error_mode: ignore
    trace_statements:
      - context: resource
        statements:
          - set(attributes["k8s.cluster.name"], "production-us-east-1")
          - set(attributes["cloud.provider"], "aws")
```

---

### Task 4: Argo Rollouts Step-by-Step Canary Weight Progression (Weight: 7%)
**Scenario:** Configure an Argo `Rollout` for `catalog-api` in namespace `catalog` with 10 replicas. Progressively route traffic:
- 10% for 5 minutes.
- 30% for 10 minutes.
- 60% for 15 minutes.
- 100% full promotion.

**Solution:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: catalog-api
  namespace: catalog
spec:
  replicas: 10
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 30
        - pause: { duration: 10m }
        - setWeight: 60
        - pause: { duration: 15m }
        - setWeight: 100
  selector:
    matchLabels:
      app: catalog-api
  template:
    metadata:
      labels:
        app: catalog-api
    spec:
      containers:
        - name: catalog
          image: ghcr.io/enterprise/catalog:v2.0.0
          ports:
            - containerPort: 8080
```

---

### Task 5: Kyverno PolicyException Scoped Exemption (Weight: 6%)
**Scenario:** A legacy logging agent `fluentbit-legacy` in namespace `logging` requires `hostPath` access. Create a Kyverno `PolicyException` exempting this pod from the cluster policy `disallow-hostpath` without modifying the global policy.

**Solution:**
```yaml
apiVersion: kyverno.io/v2alpha1
kind: PolicyException
metadata:
  name: allow-fluentbit-hostpath
  namespace: logging
spec:
  exceptions:
    - policyName: disallow-hostpath
      ruleNames:
        - validate-no-hostpath
  match:
    any:
      - resources:
          kinds: [Pod]
          namespaces: [logging]
          names: ["fluentbit-legacy*"]
```

---

### Task 6: KEDA Autoscaling with Redis Stream Trigger (Weight: 7%)
**Scenario:** Auto-scale worker deployment `order-stream-processor` in namespace `orders` between 0 and 25 replicas based on the length of Redis Stream `orders_stream` in consumer group `processor_group`.
**Requirements:**
1. ScaledObject target: `order-stream-processor`.
2. Trigger type: `redis-streams`.
3. Stream: `orders_stream`, Group: `processor_group`.
4. Pending entries threshold: `10`.

**Solution:**
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: redis-stream-scaler
  namespace: orders
spec:
  scaleTargetRef:
    name: order-stream-processor
  minReplicaCount: 0
  maxReplicaCount: 25
  triggers:
    - type: redis-streams
      metadata:
        address: redis.messaging.svc:6379
        stream: orders_stream
        consumerGroup: processor_group
        pendingEntriesCount: "10"
```

---

### Task 7: Multi-Window Multi-Burn-Rate Prometheus Alert (Weight: 7%)
**Scenario:** Create a `PrometheusRule` triggering a SEV-1 page when a $6\times$ burn rate is sustained over a 6-hour window and verified by a 30-minute short window for a 99.9% SLO service.

**Solution:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: slo-burnrate-6x
  namespace: core
spec:
  groups:
    - name: slo.burnrate.6x
      rules:
        - alert: ServiceBurnRate6x
          expr: |
            (
              sum(rate(http_requests_total{job="checkout-api",status=~"5.."}[6h]))
              /
              sum(rate(http_requests_total{job="checkout-api"}[6h]))
              > 6 * 0.001
            )
            and
            (
              sum(rate(http_requests_total{job="checkout-api",status=~"5.."}[30m]))
              /
              sum(rate(http_requests_total{job="checkout-api"}[30m]))
              > 6 * 0.001
            )
          labels:
            severity: page
          annotations:
            summary: "5% of monthly error budget consumed within 6 hours"
```

---

### Task 8: Karpenter ARM64 Graviton NodePool Provisioning (Weight: 6%)
**Scenario:** Create a Karpenter `NodePool` dedicated to running containerized workloads on AWS Graviton (ARM64) Spot compute instances to reduce infrastructure costs by 40%.

**Solution:**
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: arm64-graviton-compute
spec:
  template:
    spec:
      requirements:
        - key: "kubernetes.io/arch"
          operator: In
          values: ["arm64"]
        - key: "karpenter.sh/capacity-type"
          operator: In
          values: ["spot"]
        - key: "karpenter.k8s.aws/instance-family"
          operator: In
          values: ["c7g", "m7g", "r7g"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default-ec2-class
  limits:
    cpu: "500"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

---

### Task 9: External Secrets Operator Vault AppRole Authentication (Weight: 7%)
**Scenario:** Configure a `ClusterSecretStore` in External Secrets Operator authenticating to HashiCorp Vault using AppRole authentication (`roleId` and `secretId`).

**Solution:**
```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: vault-approle
spec:
  provider:
    vault:
      server: "https://vault.internal.corp:8200"
      path: "secret"
      version: "v2"
      auth:
        appRole:
          path: "approle"
          roleId: "c2e4f01b-87d2-4e92-bc91-23d9b4b9f291"
          secretRef:
            name: vault-approle-secret
            namespace: external-secrets
            key: secret-id
```

---

### Task 10: Cilium BPF Host Routing Configuration (Weight: 7%)
**Scenario:** Enable Cilium eBPF host routing (`bpf.masquerade=true` and `bpf.hostRouting=true`) to bypass the Linux iptables network stack and accelerate container packet forwarding.

**Solution:**
```bash
helm upgrade cilium cilium/cilium -n kube-system \
  --reuse-values \
  --set bpf.masquerade=true \
  --set bpf.hostRouting=true \
  --set tunnelProtocol=vxlan
kubectl -n kube-system rollout restart ds cilium
```

---

### Task 11: Gateway API Path Rewriting & Prefix Stripping (Weight: 6%)
**Scenario:** Configure an `HTTPRoute` rule so that external requests to `https://api.internal/billing/*` have the `/billing` prefix stripped before forwarding to backend service `billing-svc` at `/`.

**Solution:**
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: billing-rewrite-route
  namespace: billing
spec:
  parentRefs:
    - name: shared-gateway
      namespace: platform-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /billing
      filters:
        - type: URLRewrite
          urlRewrite:
            path:
              type: ReplacePrefixMatch
              replacePrefixMatch: /
      backendRefs:
        - name: billing-svc
          port: 8080
```

---

### Task 12: vCluster Isolated Tenant Sandbox Creation (Weight: 6%)
**Scenario:** Deploy a dedicated virtual cluster named `analytics-vcluster` in namespace `tenant-analytics` with persistent volume syncing and network isolation enabled.

**Solution:**
```bash
kubectl create namespace tenant-analytics --dry-run=client -o yaml | kubectl apply -f -
cat <<EOF > /tmp/analytics-vc.yaml
sync:
  persistentvolumes:
    enabled: true
isolation:
  enabled: true
  networkPolicy:
    enabled: true
EOF
vcluster create analytics-vcluster -n tenant-analytics -f /tmp/analytics-vc.yaml
```

---

### Task 13: Argo CD Synced Application Ignore Differences on Dynamic Webhooks (Weight: 6%)
**Scenario:** A mutating webhook injects dynamic metadata annotations into pods. Argo CD continuously flags the deployment as `OutOfSync`. Configure the Argo CD Application to ignore changes to `metadata.annotations` matching `linkerd.io/*`.

**Solution:**
```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jqPathExpressions:
        - .spec.template.metadata.annotations["linkerd.io/proxy-version"]
```

---

### Task 14: Automated Canary Rollback on Analysis Failure (Weight: 7%)
**Scenario:** Deploy an Argo `Rollout` paired with an `AnalysisTemplate`. If the Prometheus error rate metric exceeds 2%, Argo Rollouts must automatically abort the rollout and restore the stable version.

**Solution:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payment-rollout
  namespace: payments
spec:
  replicas: 4
  strategy:
    canary:
      analysis:
        templates:
          - templateName: error-rate-check
        args:
          - name: service-name
            value: payment-rollout
      steps:
        - setWeight: 25
        - pause: { duration: 5m }
        - setWeight: 100
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
    spec:
      containers:
        - name: payment
          image: ghcr.io/enterprise/payment:v2.0.0
```

---

### Task 15: Pod Security Admission Labeling on Tenant Namespaces (Weight: 6%)
**Scenario:** Apply baseline Pod Security Standards across all existing non-system namespaces using a bash one-liner, enforcing `restricted` version `v1.37`.

**Solution:**
```bash
for ns in $(kubectl get ns -o jsonpath='{.items[*].metadata.name}'); do
  if [[ "$ns" != kube-* && "$ns" != "default" ]]; then
    kubectl label --overwrite namespace "$ns" \
      pod-security.kubernetes.io/enforce=restricted \
      pod-security.kubernetes.io/enforce-version=v1.37 \
      pod-security.kubernetes.io/warn=restricted \
      pod-security.kubernetes.io/warn-version=latest
  fi
done
```
