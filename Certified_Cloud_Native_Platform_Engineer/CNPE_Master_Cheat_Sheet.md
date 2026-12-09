# Certified Cloud Native Platform Engineer (CNPE) — Master Cheat Sheet

> **Target Ecosystem (Dec 2026):** Kubernetes v1.37, Argo CD 3.6, Argo Rollouts 1.11, Flux 2.10, Crossplane 2.5, OpenTelemetry Collector 0.166 / Operator 0.165, Kyverno 1.20 (`policies.kyverno.io/v1`), ESO 2.x (`external-secrets.io/v1`), Gatekeeper 3.24, KEDA 2.21

---

## 1. Argo CD & ApplicationSet Essentials

### 1.1 Argo CD Application Manifest
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io # Cascading deletion of managed resources!
spec:
  project: default
  source:
    repoURL: https://github.com/enterprise/gitops-manifests.git
    targetRevision: HEAD
    path: environments/production/payment-service
  destination:
    server: https://kubernetes.default.svc
    namespace: payments
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
      - RespectIgnoreDifferences=true
```

### 1.2 Argo CD ApplicationSet (Matrix Generator: Git + Cluster)
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cluster-addons
  namespace: argocd
spec:
  generators:
    - matrix:
        generators:
          - clusters:
              selector:
                matchLabels:
                  environment: production
          - git:
              repoURL: https://github.com/enterprise/gitops-addons.git
              revision: HEAD
              directories:
                - path: addons/*
  template:
    metadata:
      name: '{{name}}-{{path.basename}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/enterprise/gitops-addons.git
        targetRevision: HEAD
        path: '{{path}}'
      destination:
        server: '{{server}}'
        namespace: '{{path.basename}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

## 2. Progressive Delivery with Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: catalog-service
  namespace: e-commerce
spec:
  replicas: 10
  strategy:
    canary:
      analysis:
        templates:
          - templateName: success-rate-check
        args:
          - name: service-name
            value: catalog-service
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 30
        - pause: { duration: 10m }
        - setWeight: 60
        - pause: { duration: 5m }
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate-check
  namespace: e-commerce
spec:
  args:
    - name: service-name
  metrics:
    - name: success-rate
      interval: 1m
      successCondition: result[0] >= 0.99
      failureLimit: 2
      provider:
        prometheus:
          address: http://prometheus-k8s.monitoring.svc:9090
          query: |
            sum(rate(http_requests_total{service="{{args.service-name}}",status=~"2.*"}[2m]))
            /
            sum(rate(http_requests_total{service="{{args.service-name}}"}[2m]))
```

---

## 3. Crossplane Control Plane Architecture

### 3.1 CompositeResourceDefinition (XRD) — Crossplane v2
```yaml
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: xpostgresinstances.database.platform.io
spec:
  scope: Namespaced          # v2 default: developers create the XR itself in their namespace (no Claim)
  group: database.platform.io
  names:
    kind: XPostgresInstance
    plural: xpostgresinstances
  versions:
    - name: v1alpha1
      served: true
      referenceable: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [storageGB]
              properties:
                storageGB:
                  type: integer
                  minimum: 20        # RDS PostgreSQL minimum allocated storage
            status:
              type: object
              properties:
                address:
                  type: string
```

### 3.2 Composition (Function Pipeline) + Developer XR
```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: xpostgresinstances.aws
  labels:
    provider: aws
spec:
  compositeTypeRef:
    apiVersion: database.platform.io/v1alpha1
    kind: XPostgresInstance
  mode: Pipeline             # the only mode in Crossplane v2 (native `resources:` P&T was removed)
  pipeline:
    - step: patch-and-transform
      functionRef:
        name: function-patch-and-transform
      input:
        apiVersion: pt.fn.crossplane.io/v1beta1
        kind: Resources
        resources:
          - name: rds-instance
            base:
              apiVersion: rds.aws.m.upbound.io/v1beta1   # namespaced MR (.m. group) created in the XR's namespace
              kind: Instance
              spec:
                forProvider:
                  region: us-east-1
                  engine: postgres
                  engineVersion: "16"
                  instanceClass: db.t4g.micro
                  username: platformadmin
                  manageMasterUserPassword: true   # master password lives in AWS Secrets Manager
                  skipFinalSnapshot: true
            patches:
              - type: FromCompositeFieldPath
                fromFieldPath: spec.storageGB
                toFieldPath: spec.forProvider.allocatedStorage
              - type: ToCompositeFieldPath
                fromFieldPath: status.atProvider.address
                toFieldPath: status.address
    - step: auto-ready
      functionRef:
        name: function-auto-ready
---
# Developer request: a namespaced XR (Crossplane v2 has no Claim for Namespaced XRDs)
apiVersion: database.platform.io/v1alpha1
kind: XPostgresInstance
metadata:
  name: orders-db
  namespace: team-orders
spec:
  storageGB: 50
```

---

## 4. Policy as Code with Kyverno

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: enforce-pod-hardening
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
          values: [kube-system, kyverno]
  validations:
    - expression: "has(object.spec.securityContext) && has(object.spec.securityContext.runAsNonRoot) && object.spec.securityContext.runAsNonRoot == true"
      message: "Running as root is forbidden. Set spec.securityContext.runAsNonRoot: true"
    - expression: "object.spec.containers.all(c, has(c.securityContext) && has(c.securityContext.allowPrivilegeEscalation) && c.securityContext.allowPrivilegeEscalation == false)"
      message: "Every container must set securityContext.allowPrivilegeEscalation: false"
    - expression: "object.spec.containers.all(c, has(c.securityContext) && has(c.securityContext.capabilities) && has(c.securityContext.capabilities.drop) && 'ALL' in c.securityContext.capabilities.drop)"
      message: "Every container must drop ALL Linux capabilities"
```

---

## 5. Secret Management with External Secrets Operator (ESO)

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "https://vault.internal.corp:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "platform-workloads"
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app-db-credentials
  namespace: production
spec:
  refreshInterval: "1h"
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: live-db-secret # Kubernetes Secret created by ESO
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: database/production
        property: db_password
```

---

## 6. OpenTelemetry Collector Pipeline Configuration

```yaml
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: platform-otel-collector
  namespace: observability
spec:
  config:
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318

    processors:
      memory_limiter:
        check_interval: 1s
        limit_percentage: 75
        spike_limit_percentage: 20
      batch:
        send_batch_size: 1024
        timeout: 5s

    exporters:
      otlp/tempo:
        endpoint: tempo.observability.svc:4317
        tls:
          insecure: true
      prometheus:
        endpoint: 0.0.0.0:8889

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [otlp/tempo]
        metrics:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [prometheus]
```

---

## 7. Event-Driven Autoscaling with KEDA

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-processor-scaler
  namespace: orders
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-processor
  pollingInterval: 15
  cooldownPeriod: 300
  minReplicaCount: 1
  maxReplicaCount: 50
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-k8s.monitoring.svc:9090
        metricName: queue_pending_messages
        query: sum(rabbitmq_queue_messages_ready{queue="order-checkout"})
        threshold: '50'
```
