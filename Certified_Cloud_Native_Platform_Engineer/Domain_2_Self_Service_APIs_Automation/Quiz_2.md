# Domain 2 — Quiz 2: Platform APIs and Self-Service Capabilities — Control Plane and Operator Design

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Cross-Field and Immutable Rules in a CRD

An operator's CRD `PostgresCluster` (`platform.acme.io/v1`) has `spec.highAvailability` (boolean), `spec.replicas` (integer) and `spec.region` (string). Two rules must hold: when `highAvailability` is true, `replicas` must be at least 3, and `region` can never change after creation. The rules must be enforced by the API server at admission, without running a webhook and without creating any API object other than the CRD itself.

**Which change enforces both rules?**

- **A.** Add OpenAPI `minimum: 3` to `replicas` and an `enum` to `region` in the CRD's structural schema
- **B.** Add `x-kubernetes-validations`: `!self.highAvailability || self.replicas >= 3` and `self == oldSelf` on `region`
- **C.** Write a ValidatingAdmissionPolicy holding the same two CEL expressions and bind it to the `postgresclusters` type
- **D.** Serve a validating admission webhook from the operator for CREATE and UPDATE on `postgresclusters`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
CRD validation rules (CEL in `x-kubernetes-validations`) are evaluated by the API server as part of schema validation. A rule on the `spec` object can reference several fields, so `!self.highAvailability || self.replicas >= 3` expresses the conditional minimum. A transition rule using `oldSelf` is only evaluated on updates, so `self == oldSelf` on `region` makes the field immutable. Everything lives inside the CRD, with no webhook and no extra objects.

#### Distractor Analysis
- **Why A is incorrect**: Plain OpenAPI keywords validate one field at a time; they cannot make the minimum depend on `highAvailability`, and they cannot compare old and new values to enforce immutability.
- **Why C is incorrect**: A ValidatingAdmissionPolicy can express both rules without a webhook, but it requires a policy object plus a ValidatingAdmissionPolicyBinding, which the requirement rules out.
- **Why D is incorrect**: A webhook can enforce both rules, but it means running and securing a webhook service, which the requirement forbids.
</details>

---

### Question 2: Periodic Drift Checks Without Hot Loops

An operator manages `CDNDistribution` resources in an external CDN. It must re-check each distribution for drift every 5 minutes even when nothing changes in Kubernetes, and when the CDN API returns HTTP 429 or 5xx errors, retries must back off exponentially. Today the code returns `ctrl.Result{Requeue: true}, nil` after every successful reconcile and hides API errors by returning `ctrl.Result{RequeueAfter: 5 * time.Minute}, nil`.

**Which return pattern meets both requirements in controller-runtime?**

- **A.** On success return `ctrl.Result{RequeueAfter: 5 * time.Minute}, nil`; on an API error return `ctrl.Result{}, err`
- **B.** On success return `ctrl.Result{Requeue: true}, nil`; on an API error return `ctrl.Result{RequeueAfter: time.Minute}, nil`
- **C.** On success call `time.Sleep(5 * time.Minute)` and return `ctrl.Result{}, nil`; on an API error return `ctrl.Result{}, err`
- **D.** On success return `ctrl.Result{RequeueAfter: 5 * time.Minute}, nil`; on an API error return the same result and `nil`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`RequeueAfter` on success schedules the next drift check for that object in 5 minutes without involving the failure rate limiter. Returning a non-nil error makes controller-runtime requeue the item through the workqueue's rate limiter, whose per-item exponential backoff grows from milliseconds up to minutes on repeated failures, and the error is also surfaced in logs and reconcile error metrics. A successful reconcile resets the backoff for that item.

#### Distractor Analysis
- **Why B is incorrect**: `Requeue: true` on success re-enqueues the object immediately, creating a near-continuous loop against the CDN API, and errors are retried at a fixed one-minute interval without exponential backoff.
- **Why C is incorrect**: Sleeping inside `Reconcile` blocks a worker goroutine for five minutes per object, so a handful of objects exhausts all workers and stalls the controller.
- **Why D is incorrect**: Errors are retried on a fixed 5-minute schedule with no backoff, and returning `nil` hides failures from error metrics.
</details>

---

### Question 3: XRs Cannot Find a Composition

The XRD `buckets.storage.acme.io` serves two versions: `v1alpha1` (`referenceable: false`) and `v1` (`referenceable: true`). The only Composition, `bucket-gcp`, declares `compositeTypeRef: {apiVersion: storage.acme.io/v1alpha1, kind: Bucket}`. New `Bucket` XRs never become ready, and their events report that no compatible Composition could be selected. The Composition's labels do match the XRs' composition selector.

**Which change lets the XRs select `bucket-gcp`?**

- **A.** Add `crossplane.io/composition-resource-name` annotations to every composed resource in the Composition
- **B.** Set `defaultCompositionRef: {name: bucket-gcp}` on the XRD so XRs without a selector fall back to it
- **C.** Mark `v1alpha1` as `referenceable: true` as well so Compositions may reference either served version
- **D.** Change the Composition's `compositeTypeRef.apiVersion` to `storage.acme.io/v1`, the referenceable version

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
A Composition is only compatible with an XR type when its `compositeTypeRef` names the XRD's referenceable version. Exactly one version of an XRD can be referenceable, and here it is `v1`, so a Composition that references `v1alpha1` is never considered, no matter how well its labels match. Pointing `compositeTypeRef` at `storage.acme.io/v1` makes `bucket-gcp` selectable.

#### Distractor Analysis
- **Why A is incorrect**: That annotation names composed resources for composition functions; it plays no part in matching a Composition to an XR type.
- **Why B is incorrect**: The default Composition must also be compatible with the XR type, so the mismatch remains.
- **Why C is incorrect**: An XRD may have only one referenceable version, so the XRD update is rejected.
</details>

---

### Question 4: Retiring an Old CRD Version

An operator's CRD `queues.messaging.acme.io` originally stored `v1alpha1`. A later release added `v1` as the storage version, with a conversion webhook between the two. About 4,000 `Queue` objects were written while `v1alpha1` was the storage version. When the team now removes `v1alpha1` from `spec.versions`, the API server rejects the CRD update because `v1alpha1` is still listed in `status.storedVersions`.

**Which sequence removes `v1alpha1` safely?**

- **A.** Set `served: false` on `v1alpha1`, wait one release, and then delete that version from `spec.versions`
- **B.** Patch `status.storedVersions` to `["v1"]` through the status subresource, then delete `v1alpha1`
- **C.** Rewrite every `Queue` so etcd holds `v1`, set `status.storedVersions` to `["v1"]`, then drop `v1alpha1`
- **D.** Set `spec.conversion.strategy: None` so the stored `v1alpha1` objects are served as `v1` directly

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
`status.storedVersions` records every version that may still exist in etcd, and the API server refuses to drop a version listed there. The safe procedure is to migrate the data first: read and write back every object (a no-op update, or a storage version migration tool) so each one is re-encoded in the `v1` storage version. Only then remove `v1alpha1` from `status.storedVersions` with `kubectl patch crd queues.messaging.acme.io --subresource=status --type=merge -p '{"status":{"storedVersions":["v1"]}}'` and delete the version from the spec.

#### Distractor Analysis
- **Why A is incorrect**: Not serving a version does not rewrite stored objects; `v1alpha1` stays in `status.storedVersions`, so the removal is still rejected.
- **Why B is incorrect**: Editing the status only removes the safety check; objects still encoded as `v1alpha1` in etcd can no longer be decoded once that version is gone.
- **Why D is incorrect**: The `None` strategy only rewrites `apiVersion` without converting fields, so schema differences between the versions corrupt the objects, and nothing in etcd is migrated.
</details>

---

### Question 5: Capping Self-Service Databases per Team

Developers create namespaced `Database` XRs (group `platform.acme.io`) directly in their team namespaces, and each one provisions a paid cloud database. Finance wants at most 3 databases per team namespace, enforced at admission even when teams bypass the developer portal, and the platform team does not want to add another policy engine.

**Which built-in mechanism enforces the limit?**

- **A.** A `ResourceQuota` in each team namespace with `count/databases.platform.acme.io: "3"`
- **B.** A `LimitRange` in each team namespace that sets `max` to 3 for the `Database` resource type
- **C.** `maxItems: 3` on the `spec` of the XRD schema so a namespace cannot define more databases
- **D.** A composition function step that fails rendering once a namespace holds three `Database` XRs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
ResourceQuota supports object-count quotas for any namespaced resource, including custom resources, using the syntax `count/<resource>.<group>`. The quota admission plugin rejects the fourth `Database` create request in the namespace, whether it comes from the portal, `kubectl` or a GitOps controller.

#### Distractor Analysis
- **Why B is incorrect**: LimitRange constrains compute and storage requests for Pods, Containers and PersistentVolumeClaims; it cannot count objects of a custom resource type.
- **Why C is incorrect**: `maxItems` limits the length of an array inside a single object; it says nothing about how many objects exist in a namespace (and does not apply to an object field).
- **Why D is incorrect**: The fourth XR is still admitted and stored; failing later during composition is not admission-time enforcement and leaves a broken object behind.
</details>

---

### Question 6: Objects Stuck Terminating After an Operator Uninstall

During a cleanup, an engineer uninstalled the `cache-operator` Helm release. The operator added the finalizer `cache.acme.io/cleanup` to every `RedisCache` object and was the only component that knew how to delete the matching cloud Redis instances. Now `kubectl delete rediscache --all -n shop` hangs and the objects stay `Terminating`, while the cloud instances keep running and incurring cost. Both the objects and their cloud instances must be removed, with nothing orphaned.

**Which action achieves this?**

- **A.** Clear the finalizer with `kubectl patch rediscache <name> --type=merge -p '{"metadata":{"finalizers":null}}'`
- **B.** Run `kubectl delete rediscache --all -n shop --force --grace-period=0` to bypass the stuck finalizer
- **C.** Delete the `rediscaches.cache.acme.io` CRD so the API server garbage-collects all of its objects
- **D.** Reinstall the operator so it processes the pending deletions, runs its cleanup and clears the finalizer

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
The objects are waiting for the component that owns the finalizer. Once the operator runs again, it sees objects with a `deletionTimestamp`, executes its cleanup logic to delete the cloud Redis instances, and removes `cache.acme.io/cleanup`, after which the API server finishes the deletions. This is the only option that removes both the objects and the external resources.

#### Distractor Analysis
- **Why A is incorrect**: Clearing the finalizer lets the objects disappear immediately, but nothing deletes the cloud instances, which become orphans that keep costing money.
- **Why B is incorrect**: `--force --grace-period=0` affects graceful termination of Pods; it does not bypass finalizers, so the objects remain `Terminating`.
- **Why C is incorrect**: Deleting a CRD deletes its objects, but each object still waits for its finalizer, so the CRD itself hangs in deletion and no cleanup runs.
</details>

---

### Question 7: An XR That Is Ready Too Early or Never

A Composition pipeline uses function-go-templating to render a Deployment, a Service and a namespaced RDS `Instance`. The resulting `App` XR stayed `Ready=False` forever, so Argo CD showed the application as `Progressing`. An engineer then annotated every template with `gotemplating.fn.crossplane.io/ready: "True"`; the XR now turns Ready while the database is still being created, and the applications crash on start-up. The XR must become Ready exactly when every composed resource reports a `Ready` condition of `True`.

**Which change meets the requirement?**

- **A.** Keep the `gotemplating.fn.crossplane.io/ready: "True"` annotations so readiness is explicit
- **B.** Remove those annotations and append a function-auto-ready step to the end of the pipeline
- **C.** Add a patch-and-transform step that copies each resource's `status.conditions` to XR status
- **D.** Lower Crossplane's `--poll-interval` flag so composed resource readiness is checked more often

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Crossplane derives the XR's `Ready` condition from the readiness that composition functions report for each desired composed resource. function-auto-ready, placed last in the pipeline, marks a composed resource ready only when its observed `Ready` condition is `True`, so the XR becomes Ready exactly when the Deployment, Service and database are all ready.

#### Distractor Analysis
- **Why A is incorrect**: The annotation declares readiness statically; it is set as soon as the template renders, which is precisely why the XR turned Ready before the database existed.
- **Why C is incorrect**: Copying conditions into XR status fields only mirrors data; Crossplane does not compute the XR's Ready condition from those copied fields.
- **Why D is incorrect**: Polling more often does not help when no function reports readiness; the XR would stay `Ready=False` forever, only re-checked faster.
</details>

---

### Question 8: A Tenant Onboarding API on Crossplane v2

Platform administrators want a single `Tenant` object per team that creates a Namespace `team-<name>`, plus a ResourceQuota, a LimitRange and RoleBindings inside that new Namespace. Their first attempt used an `apiextensions.crossplane.io/v2` XRD with the default scope and created `Tenant` objects in the `platform-admin` namespace, but composition fails for the Namespace and for every object inside it. The design must use the v2 model without legacy constructs.

**Which design works?**

- **A.** Keep the default scope and set `metadata.namespace: team-<name>` on each composed resource in the templates
- **B.** Keep the default scope and give Crossplane a ClusterRole to manage Namespaces and RoleBindings everywhere
- **C.** Recreate the XRD with `scope: Cluster` so each `Tenant` composes the Namespace and the objects inside it
- **D.** Recreate the XRD with `scope: LegacyCluster` so administrators create a namespaced claim for each tenant

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
In Crossplane v2, a namespaced XR may only compose namespaced resources in its own namespace, so it cannot create a Namespace or objects in other namespaces. A cluster-scoped XR (`scope: Cluster`) can compose cluster-scoped resources and namespaced resources in any namespace, which fits a platform-administrator API like tenant onboarding. Developer-facing APIs stay namespaced; administrator-facing ones that cross namespace boundaries use cluster scope.

#### Distractor Analysis
- **Why A is incorrect**: Setting another namespace on composed resources violates the namespaced-XR rule, so composition still fails.
- **Why B is incorrect**: The failure is not an RBAC problem; the namespaced-XR boundary applies regardless of Crossplane's permissions.
- **Why D is incorrect**: `LegacyCluster` exists only for backward compatibility and reintroduces claims, which the design rules out.
</details>

---

### Question 9: Two Operator Replicas Doing Everything Twice

An operator that reconciles `BackupPolicy` resources was scaled to 2 replicas for availability. Since then, every backup Job is created twice and the two pods overwrite each other's status updates. Only one replica may reconcile at any moment, and if that pod dies, the other must take over automatically within about 15 seconds.

**Which change meets this requirement?**

- **A.** Add a PodDisruptionBudget with `minAvailable: 1` so at least one operator replica always stays running
- **B.** Enable controller-runtime leader election so the replicas coordinate through a `Lease` object
- **C.** Run the operator as a StatefulSet so each replica gets a stable identity and an ordinal name
- **D.** Set `MaxConcurrentReconciles: 1` so each `BackupPolicy` is handled by a single worker at a time

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
With leader election enabled in the manager options, replicas compete for a `coordination.k8s.io/v1` Lease. Only the holder starts its controllers; the others stand by. With the default lease duration of 15 seconds, a standby replica acquires the Lease and starts reconciling shortly after the leader stops renewing it, giving active-passive high availability with no duplicate work.

#### Distractor Analysis
- **Why A is incorrect**: A PDB limits voluntary disruptions; it does not stop both running replicas from reconciling the same objects.
- **Why C is incorrect**: Stable names and ordinals do not provide mutual exclusion; both StatefulSet pods would still reconcile everything.
- **Why D is incorrect**: `MaxConcurrentReconciles` limits workers inside one process; two processes still each reconcile every object.
</details>

---

### Question 10: Forcing the Hardened Composition

Security mandates that every `Database` XR use the Composition `database-aws-hardened`, which enables encryption and deletion protection. Today developers can set `compositionRef` or `compositionSelector` under `spec.crossplane` on their XRs, and one team pointed its XRs at an unencrypted test Composition. The fix must apply to every existing and future XR of this type.

**Which XRD setting enforces the mandate?**

- **A.** `defaultCompositionRef: {name: database-aws-hardened}`, used whenever an XR names no Composition
- **B.** A `tier: secure` label on the hardened Composition plus a documented selector for every team
- **C.** Deleting every other `Database` Composition and recreating the test one only when it is needed
- **D.** `enforcedCompositionRef: {name: database-aws-hardened}`, so XRs cannot use any other Composition

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`enforcedCompositionRef` on the XRD makes Crossplane use the named Composition for every XR of that type and ignore any reference or selector set on the XR. It covers existing and future XRs alike, which is exactly the mandate.

#### Distractor Analysis
- **Why A is incorrect**: A default only applies when the XR does not choose a Composition; explicit references still override it, which is how the test Composition was selected.
- **Why B is incorrect**: Selectors are chosen by each XR's author, so the label is guidance, not enforcement.
- **Why C is incorrect**: Deleting Compositions is manual and temporary; as soon as the test Composition is recreated, XRs can select it again.
</details>

---
