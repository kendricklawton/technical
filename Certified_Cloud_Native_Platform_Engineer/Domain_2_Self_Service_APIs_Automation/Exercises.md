# Domain 2: Self-Service Platform APIs & Automation — Performance Labs & Drills

---

## Lab 1: Building a Complete Crossplane XRD and Composition

### Objective
Define a Crossplane v2 CompositeResourceDefinition (XRD) for an object storage bucket (`XBucket`, namespaced), author a function-pipeline Composition mapping it to a namespaced AWS S3 `Bucket` managed resource, and request a bucket by creating the `XBucket` directly in the developer namespace `analytics`.

```bash
# 0. Prerequisites: Crossplane v2, the S3 provider and the two composition functions
helm repo add crossplane-stable https://charts.crossplane.io/stable && helm repo update
helm install crossplane crossplane-stable/crossplane -n crossplane-system --create-namespace --wait
kubectl apply -f - <<'EOF'
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-aws-s3
spec:
  package: xpkg.crossplane.io/crossplane-contrib/provider-aws-s3:v2.10.0
---
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-patch-and-transform
spec:
  package: xpkg.crossplane.io/crossplane-contrib/function-patch-and-transform:v0.11.3
---
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-auto-ready
spec:
  package: xpkg.crossplane.io/crossplane-contrib/function-auto-ready:v0.7.5
EOF
kubectl get providers,functions   # wait for INSTALLED=True HEALTHY=True
# Credentials: a ClusterProviderConfig named "default" (aws.m.upbound.io) pointing at an AWS credentials Secret
```

```yaml
# 1. CompositeResourceDefinition (xbuckets.storage.platform.io)
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: xbuckets.storage.platform.io
spec:
  scope: Namespaced          # v2 default: developers create the XR itself in their namespace (no Claim)
  group: storage.platform.io
  names:
    kind: XBucket
    plural: xbuckets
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
              required: [region]
              properties:
                region:
                  type: string
            status:
              type: object
              properties:
                arn:
                  type: string
---
# 2. Composition (function pipeline)
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: xbucket.aws
  labels:
    provider: aws
spec:
  compositeTypeRef:
    apiVersion: storage.platform.io/v1alpha1
    kind: XBucket
  mode: Pipeline             # the only mode in Crossplane v2 (native `resources:` P&T was removed)
  pipeline:
    - step: patch-and-transform
      functionRef:
        name: function-patch-and-transform
      input:
        apiVersion: pt.fn.crossplane.io/v1beta1
        kind: Resources
        resources:
          - name: bucket
            base:
              apiVersion: s3.aws.m.upbound.io/v1beta1    # namespaced MR, created in the XR's namespace
              kind: Bucket
              spec:
                forProvider:
                  region: us-east-1
            patches:
              - type: FromCompositeFieldPath
                fromFieldPath: spec.region
                toFieldPath: spec.forProvider.region
              - type: ToCompositeFieldPath
                fromFieldPath: status.atProvider.arn
                toFieldPath: status.arn
    - step: auto-ready
      functionRef:
        name: function-auto-ready
---
# 3. Developer request: the namespaced XR itself (no Claim in Crossplane v2)
apiVersion: storage.platform.io/v1alpha1
kind: XBucket
metadata:
  name: analytics-raw-data
  namespace: analytics
spec:
  region: us-east-1
```

### Verification
```bash
kubectl get xrd xbuckets.storage.platform.io          # ESTABLISHED=True, OFFERED is empty (no claims in v2)
kubectl get xbucket -n analytics                      # SYNCED=True, READY=True once AWS reports the bucket
kubectl get buckets.s3.aws.m.upbound.io -n analytics  # the composed MR lives in the same namespace
crossplane beta trace xbucket analytics-raw-data -n analytics
```

---

## Lab 2: Authoring a Backstage Software Template for Self-Service Deployments

### Objective
Create a Backstage Software Template that collects developer parameters (app name, port, team), renders a skeleton directory with a Dockerfile and Kubernetes manifests, and pushes the new repository to GitHub.
