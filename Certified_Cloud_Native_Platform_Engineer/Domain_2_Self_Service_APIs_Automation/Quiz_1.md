# Domain 2 — Quiz 1: Platform APIs and Self-Service Capabilities — Crossplane and Operator Fundamentals

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A Database API Developers Can Self-Serve

The platform team is building a `Database` API on Crossplane v2. Developers hold only namespace-scoped RBAC (a Role and RoleBinding in their team namespace) and must be able to create `kind: Database` objects directly in that namespace with `kubectl` or through GitOps. The composition creates a namespaced managed resource (`rds.aws.m.upbound.io/v1beta1`, kind `Instance`) and a Secret in the same namespace. The architects also want no legacy claim objects anywhere in the design.

**Which API definition satisfies all of these constraints?**

- **A.** An `apiextensions.crossplane.io/v2` XRD with `scope: Namespaced`, plus a Role granting verbs on `databases`
- **B.** A v2 XRD with `scope: Cluster`, plus a RoleBinding per team that allows creating `Database` objects
- **C.** A v2 XRD with `scope: LegacyCluster` and claim names, so teams create namespaced claims for cluster XRs
- **D.** A plain `apiextensions.k8s.io/v1` CRD for `Database` plus a Composition whose type reference targets it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
In Crossplane v2, a CompositeResourceDefinition at `apiextensions.crossplane.io/v2` defaults to `scope: Namespaced`, and the namespaced composite resource (XR) itself is the developer-facing API; there is no claim layer. A namespaced Role granting `create`, `get`, `list`, `update` and `delete` on `databases` in the XRD's group is enough for developers, and a namespaced XR composes namespaced resources such as `.m.` managed resources and Secrets into its own namespace.

#### Distractor Analysis
- **Why B is incorrect**: A cluster-scoped XR does not live in any namespace, so a namespaced RoleBinding cannot grant access to it; it would need cluster-wide RBAC, which developers must not have.
- **Why C is incorrect**: `LegacyCluster` exists only for backward compatibility with the v1 model and is the one mode that uses claims, which the architects explicitly ruled out.
- **Why D is incorrect**: Compositions only implement composite types defined by an XRD; Crossplane does not watch or compose an arbitrary CRD that it did not generate.
</details>

---

### Question 2: Mapping a T-Shirt Size to an Instance Class

The `Database` XRD exposes `spec.parameters.size` with the enum `small`, `medium` and `large`. The Composition (`mode: Pipeline`) has this step:

```yaml
pipeline:
  - step: render-db
    functionRef:
      name: function-patch-and-transform
    input:
      apiVersion: pt.fn.crossplane.io/v1beta1
      kind: Resources
      resources:
        - name: rds
          base:
            apiVersion: rds.aws.m.upbound.io/v1beta1
            kind: Instance
            spec:
              forProvider:
                engine: postgres
                region: eu-west-1
          patches: []
```

The composed `Instance` must receive `spec.forProvider.instanceClass` values `db.t4g.small`, `db.m7g.large` or `db.m7g.2xlarge` respectively.

**Which entry in `patches` sets the instance class from the developer's `size` field?**

- **A.** `ToCompositeFieldPath` from `spec.forProvider.instanceClass` to `spec.parameters.size`, using a `map` transform
- **B.** `CombineFromComposite` using `spec.parameters.size` as its only variable and the `fmt` string `db.%s`
- **C.** `FromCompositeFieldPath` from `spec.parameters.size` to `spec.forProvider.instanceClass` via a `map` transform
- **D.** `FromEnvironmentFieldPath` from `size` to `spec.forProvider.instanceClass`, with a `map` transform

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
`FromCompositeFieldPath` copies a value from the XR into the composed resource, and a `map` transform translates each enum value into the matching class:

```yaml
- type: FromCompositeFieldPath
  fromFieldPath: spec.parameters.size
  toFieldPath: spec.forProvider.instanceClass
  transforms:
    - type: map
      map:
        small: db.t4g.small
        medium: db.m7g.large
        large: db.m7g.2xlarge
```

#### Distractor Analysis
- **Why A is incorrect**: `ToCompositeFieldPath` copies in the opposite direction, from the composed resource back to the XR, so the instance class would never be set.
- **Why B is incorrect**: String formatting produces `db.small`, `db.medium` and `db.large`, which are not valid instance classes; formatting cannot map arbitrary values.
- **Why D is incorrect**: `FromEnvironmentFieldPath` reads from the pipeline's environment data (for example values loaded from an EnvironmentConfig), not from the developer's XR spec.
</details>

---

### Question 3: Duplicate Buckets After a Leader Failover

A custom operator reconciles `StorageBucket` resources by calling an object-storage API. Its `Reconcile` function creates a bucket named `sb-<random suffix>` whenever `status.bucketName` is empty, then writes the name to status. After a leader failover and during periodic resyncs, duplicate buckets appeared: the create call had succeeded, but the status write failed with a resourceVersion conflict or the pod crashed before writing it.

**Which change prevents duplicates even if the process dies between creating the bucket and writing status?**

- **A.** Add `predicate.GenerationChangedPredicate{}` so `Reconcile` only runs when the spec generation changes
- **B.** Derive the bucket name from the object's UID and look it up before creating, adopting it if found
- **C.** Keep an in-memory map of objects already provisioned and skip the create call for objects found in the map
- **D.** Provision only in a `CreateFunc` event handler so the bucket is created once, when the object is first added

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Controllers are level-triggered: `Reconcile` can run any number of times for the same state, so it must observe the real world before acting. A stable external identifier derived from the object (for example `sb-<uid>`) lets every run check whether the bucket already exists, adopt it if it does, and only create it if it does not. A crash after the create is then harmless, because the next run finds the bucket and records it in status.

#### Distractor Analysis
- **Why A is incorrect**: The predicate reduces how often reconciles run, but after a failover the new leader still reconciles every object with an empty status and creates another random bucket.
- **Why C is incorrect**: In-memory state disappears on restart and is not shared with the new leader, which is exactly when the duplicates occur.
- **Why D is incorrect**: Edge-triggered logic is fragile: the initial list after a restart delivers create events for every object again, and failed or missed events are never retried.
</details>

---

### Question 4: Tenants Editing Status Fields

An operator's `Tenant` CRD (`apiextensions.k8s.io/v1`) defines no subresources. The operator writes `status.phase` and `status.conditions` with a normal update. Tenant admins, who have `update` on `tenants`, have started setting `status.phase: Ready` themselves to bypass onboarding checks, and every status write by the operator increments `metadata.generation`, which triggers yet another reconcile.

The platform team wants tenant admins to edit `spec` only, wants operator status writes to leave `metadata.generation` unchanged, and wants to use built-in API mechanisms rather than admission policies.

**Which change meets all three goals?**

- **A.** Add a root `x-kubernetes-validations` rule `self.status == oldSelf.status` so status can no longer change
- **B.** Mark `status` with `x-kubernetes-preserve-unknown-fields: true` so status writes skip schema validation
- **C.** Grant tenant admins `patch` instead of `update` on `tenants` so they cannot replace the status block
- **D.** Enable `subresources.status` and grant `update` on `tenants/status` only to the operator's ServiceAccount

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
With the status subresource enabled, writes to the main resource ignore changes to `status`, and writes to `/status` ignore changes to everything except `status`. `metadata.generation` then increments only for spec changes, so status writes no longer retrigger work. RBAC on the separate `tenants/status` resource lets only the operator write status, while tenant admins keep `update` on `tenants` for the spec.

#### Distractor Analysis
- **Why A is incorrect**: The rule blocks every status change made through the main resource, including the operator's own writes, and generation still increments because there is no subresource.
- **Why B is incorrect**: Preserving unknown fields only affects schema pruning; it changes neither who may write status nor how generation is computed.
- **Why C is incorrect**: A patch can modify status fields just as well as an update when no status subresource exists.
</details>

---

### Question 5: Self-Service Requests That Need Review

Developers request PostgreSQL databases through a Backstage Software Template. Today the template runs `fetch:template` to render a `Database` manifest and then a custom action that runs `kubectl apply` with a platform ServiceAccount token. Security now requires that every request be reviewed in the platform GitOps repository before any infrastructure is created; after the merge, Argo CD applies the `Database` XR.

**Which change to the template meets the review requirement?**

- **A.** Replace the custom action with `publish:github` so the rendered files go to a new repository per request
- **B.** Replace the custom action with `publish:github:pull-request` targeting the platform GitOps repository
- **C.** Replace the custom action with `catalog:register` so the rendered database is recorded in the catalog
- **D.** Keep the custom action but switch it to `kubectl create` so an existing database is never overwritten

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`publish:github:pull-request` opens a pull request with the rendered `Database` manifest against an existing repository. Reviewers approve or reject it there, and only after the merge does Argo CD apply the XR, so the GitOps repository stays the single path to production and the template no longer needs a cluster token.

#### Distractor Analysis
- **Why A is incorrect**: `publish:github` creates a brand-new repository, which nothing reconciles and nobody reviews as part of the platform repository.
- **Why C is incorrect**: `catalog:register` adds an entity to the software catalog; it neither provisions infrastructure nor introduces a review.
- **Why D is incorrect**: Infrastructure is still created directly by the template without any review, and the template keeps holding a cluster credential.
</details>

---

### Question 6: Cloud Credentials for Providers on Crossplane v2

Crossplane v2 runs on Amazon EKS with the Upbound AWS provider family packages for RDS and S3. Security forbids static AWS access keys anywhere in the cluster. An IAM role trusts the cluster's OIDC issuer, and the `ProviderConfig` will use `credentials.source: IRSA`, so the providers' ServiceAccount must carry the annotation `eks.amazonaws.com/role-arn`. An older internal runbook tells engineers to create a `ControllerConfig` for this.

**How should the annotation be attached declaratively on Crossplane v2?**

- **A.** A `DeploymentRuntimeConfig` with the annotation in `serviceAccountTemplate`, set as each Provider's `runtimeConfigRef`
- **B.** A `ControllerConfig` with the annotation in its metadata, set as each Provider's `controllerConfigRef`
- **C.** A `kubectl annotate` of each provider's generated ServiceAccount after its package revision becomes healthy
- **D.** An access key stored in a Secret, with the ProviderConfig's `credentials.source` set to `Secret` during bootstrap

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`DeploymentRuntimeConfig` (`pkg.crossplane.io/v1beta1`) is how Crossplane customises the Deployment and ServiceAccount that the package manager creates for providers and functions:

```yaml
apiVersion: pkg.crossplane.io/v1beta1
kind: DeploymentRuntimeConfig
metadata:
  name: aws-irsa
spec:
  serviceAccountTemplate:
    metadata:
      annotations:
        eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/crossplane-aws
```

Each Provider references it with `spec.runtimeConfigRef.name: aws-irsa`, so every package revision gets the annotated ServiceAccount and pods obtain short-lived credentials through IRSA.

#### Distractor Analysis
- **Why B is incorrect**: `ControllerConfig` was deprecated in Crossplane 1.x and removed in v2, so the runbook no longer applies.
- **Why C is incorrect**: The package manager owns that ServiceAccount; manual annotations are not declarative and are lost when a new revision recreates it.
- **Why D is incorrect**: A static access key in a Secret is exactly what security forbids.
</details>

---

### Question 7: External DNS Records Left Behind

A custom operator manages `DNSRecord` resources by creating records at an external DNS provider. When users delete a `DNSRecord` while the operator is scaled to zero (for example during an upgrade), the API server removes the object immediately and the record stays at the provider forever. The external record must always be removed before the object disappears from the API, even if the operator is down at the moment of deletion.

**Which design guarantees this?**

- **A.** Mirror each record into a ConfigMap whose ownerReference points to the `DNSRecord`, so deletion cascades
- **B.** Add a `preStop` hook to the operator Pod that deletes records for objects removed in its final minutes
- **C.** Set `blockOwnerDeletion: true` on the ownerReferences of the in-cluster objects created for each record
- **D.** Add a finalizer at creation, and on `deletionTimestamp` delete the record before removing the finalizer

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
A finalizer tells the API server not to remove the object until the finalizer is cleared. A deletion request only sets `deletionTimestamp`; the object stays in the API, however long the operator is down. When the operator runs again, it sees the timestamp, deletes the external record, and then removes its finalizer, after which the API server deletes the object.

#### Distractor Analysis
- **Why A is incorrect**: Garbage collection only deletes in-cluster objects; it never calls the external DNS provider.
- **Why B is incorrect**: A `preStop` hook runs when the operator itself stops; it cannot react to deletions that happen while the operator is not running.
- **Why C is incorrect**: `blockOwnerDeletion` only affects foreground deletion of owners with in-cluster dependents; it does nothing for external resources.
</details>

---

### Question 8: Rolling Out a Composition Change Team by Team

There are 120 namespaced `Database` XRs that use the Composition `database-aws`. The platform team has changed the Composition to enable storage encryption and a new parameter group; applying it to every XR at once would modify all databases during business hours. Existing XRs must keep reconciling (drift correction and deletion) with today's behaviour, new XRs should get the new behaviour, and each team must opt in individually.

**Which approach meets these requirements?**

- **A.** Edit `database-aws` in place and rely on the default `Automatic` update policy to pace the rollout
- **B.** Create `database-aws-v2` and update `compositionRef` on all 120 XRs in a single GitOps commit
- **C.** Pin existing XRs with `spec.crossplane.compositionUpdatePolicy: Manual`, then update the Composition
- **D.** Annotate the existing XRs with `crossplane.io/paused: "true"` until each team is ready for the change

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Every change to a Composition creates a new CompositionRevision. An XR with `compositionUpdatePolicy: Manual` stays on the revision named in `spec.crossplane.compositionRevisionRef` and keeps reconciling with it, while XRs using the default `Automatic` policy (including newly created ones) move to the latest revision. Each team opts in by updating its XR's revision reference or switching it back to `Automatic`. In v2, these fields live under `spec.crossplane`.

#### Distractor Analysis
- **Why A is incorrect**: With `Automatic`, every XR adopts the new revision as soon as it exists, so all 120 databases change at once.
- **Why B is incorrect**: Changing `compositionRef` on every XR in one commit migrates all databases simultaneously, which is the outcome to avoid.
- **Why D is incorrect**: Paused XRs stop reconciling altogether, so drift is no longer corrected, which violates the requirement.
</details>

---

### Question 9: A Variable Number of Subnets per Team

A `Network` XR has `spec.subnets`, a list of `{cidr, zone}` entries whose length varies per team from 1 to 12. The Composition must create one Subnet managed resource and one route table association per entry. Today it uses function-patch-and-transform with three hard-coded Subnet resources, and the XRD limits the list with `maxItems: 3`. The platform team wants exactly one Subnet per entry for any list length, without writing and maintaining its own function code.

**Which Composition change meets the requirement?**

- **A.** Switch the Composition to the native `Resources` mode so the subnet list can be iterated in plain YAML
- **B.** Add `x-kubernetes-validations` rules to the XRD so every subnet entry is validated before composition
- **C.** Add a function-go-templating step that ranges over `.observed.composite.resource.spec.subnets`
- **D.** Write a Go composition function with the function SDK that loops over the subnets to emit resources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
function-go-templating renders composed resources from Go templates that can loop with `range` over the observed XR, emitting one Subnet and one association per entry, each with a unique `gotemplating.fn.crossplane.io/composition-resource-name` annotation. It is a published, reusable function, so the team only maintains templates, not function code. Patch-and-transform cannot vary the number of composed resources by list length.

#### Distractor Analysis
- **Why A is incorrect**: Native patch-and-transform (`Resources` mode) was removed in Crossplane v2, and it never supported iteration either.
- **Why B is incorrect**: CEL validation rules reject bad input; they cannot generate composed resources.
- **Why D is incorrect**: A custom SDK function would work, but it means writing, building and maintaining function code, which the requirement rules out.
</details>

---

### Question 10: Observing a Hand-Built Production Database

The payments team's production PostgreSQL instance `pay-prod-db` was created by hand years ago. The platform team wants Crossplane to surface its endpoint and engine version on platform dashboards through the managed resource's `status.atProvider`, but Crossplane must never modify or delete the instance, even if someone edits the managed resource spec or deletes the managed resource.

**Which managed resource configuration meets the requirement?**

- **A.** `crossplane.io/external-name: pay-prod-db` with `managementPolicies: ["Observe"]` only
- **B.** `crossplane.io/external-name: pay-prod-db` plus the annotation `crossplane.io/paused: "true"`
- **C.** `crossplane.io/external-name: pay-prod-db` with `managementPolicies: ["*"]` and an empty spec
- **D.** `crossplane.io/external-name: pay-prod-db` with `["Create", "Update", "Observe", "LateInitialize"]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The external-name annotation tells the provider which existing cloud resource the managed resource refers to. With `managementPolicies: ["Observe"]`, the provider only reads that resource and populates `status.atProvider`; it never creates, updates or deletes it, regardless of spec edits or deletion of the managed resource.

#### Distractor Analysis
- **Why B is incorrect**: A paused managed resource is not reconciled at all, so `status.atProvider` is never populated or refreshed.
- **Why C is incorrect**: `"*"` grants full management: Crossplane reconciles the instance toward the spec and deletes it when the managed resource is deleted.
- **Why D is incorrect**: Omitting `Delete` orphans the instance on deletion, but `Update` still lets Crossplane change the live database whenever the spec is edited.
</details>

---
