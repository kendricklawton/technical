# Domain 2 — Quiz 3: Platform APIs and Self-Service Capabilities — Troubleshooting and Lifecycle

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 25%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Storage Autoscaling Fights Crossplane

A `Database` XR composes a namespaced RDS `Instance` with `allocatedStorage: 100` and `maxAllocatedStorage: 500`, so AWS storage autoscaling is enabled. AWS grew the volume to 180 GiB; on the next reconcile the provider tried to set it back to 100, AWS rejected the shrink, and the managed resource now reports `Synced=False`. Other spec changes, such as a new backup window, are no longer applied. The team wants 100 GiB as the size at creation, AWS to manage storage afterwards, and Crossplane to keep managing every other field.

**Which change to the composed `Instance` meets these goals?**

- **A.** Set `managementPolicies: ["Observe"]` so Crossplane stops issuing any updates to the instance
- **B.** Add `crossplane.io/paused: "true"` whenever AWS has grown the storage beyond the spec value
- **C.** Move `allocatedStorage` from `spec.forProvider` to `spec.initProvider` in the composed resource
- **D.** Remove `LateInitialize` from the management policies so observed values are not copied into spec

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Fields under `spec.initProvider` are only used when the external resource is created and are ignored by later updates, whereas fields under `spec.forProvider` are continuously enforced. Moving `allocatedStorage` to `initProvider` gives the instance its initial 100 GiB, lets AWS autoscaling own the value afterwards, and keeps every other `forProvider` field (such as the backup window) under active management.

#### Distractor Analysis
- **Why A is incorrect**: Observe-only stops Crossplane from updating every field, so the backup window change and all future changes would never be applied.
- **Why B is incorrect**: Pausing stops reconciliation of the whole resource, including drift correction for unrelated fields, and it requires manual toggling.
- **Why D is incorrect**: Late initialization only fills fields left empty in the spec; `allocatedStorage` is set explicitly, so Crossplane would still try to revert it to 100.
</details>

---

### Question 2: Autoscaling a Custom Resource

An operator's CRD `QueueWorker` (`workers.acme.io/v1`) has `spec.replicas`, and the operator writes `status.replicas` and a label selector string to `status.selector`. The platform team wants an `autoscaling/v2` HorizontalPodAutoscaler whose `scaleTargetRef` is `kind: QueueWorker`, and also wants `kubectl scale queueworker/orders --replicas=5` to work. Today the HPA reports `FailedGetScale`.

**Which CRD change makes both work?**

- **A.** Add `additionalPrinterColumns` for `.spec.replicas` and `.status.replicas` so the HPA can read both
- **B.** Enable only `subresources.status` so the HPA can read `status.replicas` without touching the spec
- **C.** Let the operator create a Deployment per `QueueWorker` and point the HPA at that Deployment instead
- **D.** Enable `subresources.scale` with `specReplicasPath`, `statusReplicasPath` and `labelSelectorPath`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
The HPA and `kubectl scale` both work through the `/scale` subresource. Declaring `subresources.scale` with `specReplicasPath: .spec.replicas`, `statusReplicasPath: .status.replicas` and `labelSelectorPath: .status.selector` exposes a standard Scale object for the custom resource; the label selector path is what lets the HPA find the pods whose CPU usage it averages.

#### Distractor Analysis
- **Why A is incorrect**: Printer columns only change `kubectl get` output; they create no API that the HPA can read or write.
- **Why B is incorrect**: The status subresource separates status writes, but the HPA requires the scale subresource and still fails with `FailedGetScale`.
- **Why C is incorrect**: The operator owns the Deployment's replica count, so it would fight the HPA, and `kubectl scale queueworker` would still not work.
</details>

---

### Question 3: Healthy Before the Operator Has Acted

Argo CD reports a custom `MessageBus` resource as Healthy immediately after a spec change, although the operator has not processed the change yet; a custom Lua health check only looks for a `Ready` condition with status `True`, which is still left over from the previous version of the spec. Health checks and `kubectl wait` must report Ready only after the operator has processed the latest spec.

**Which convention makes this possible?**

- **A.** The operator records `status.observedGeneration` from `metadata.generation`, and checks require them equal
- **B.** The checks compare `metadata.resourceVersion` before and after the update to see that the operator acted
- **C.** The checks compare the newest `metadata.managedFields` timestamp with the time of the last spec change
- **D.** The operator stamps an `acme.io/reconciled-at` annotation each reconcile and checks require it to be recent

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
With the status subresource, `metadata.generation` increments on every spec change. When the operator finishes reconciling, it copies the generation it acted on into `status.observedGeneration` (and into each condition's `observedGeneration`). A check that requires `Ready=True` and `status.observedGeneration == metadata.generation` only passes once the latest spec has been processed; tools such as Flux's kstatus use the same convention.

#### Distractor Analysis
- **Why B is incorrect**: `resourceVersion` changes on any write, including unrelated status or metadata updates, so a change does not prove that the latest spec was processed.
- **Why C is incorrect**: Managed-field timestamps track when each manager last wrote some field; a status write for the old spec looks just as recent.
- **Why D is incorrect**: A recent timestamp only shows that a reconcile ran, not which generation it processed, and writing metadata on every reconcile triggers extra watch events.
</details>

---

### Question 4: A Deleted Secret Comes Back Hours Later

An operator creates a Secret with connection credentials for each `DatabaseUser` resource and sets a controller ownerReference on it. When an administrator deletes one of these Secrets by mistake, it is only recreated hours later at the manager's next cache resync. The Secret must be recreated within seconds of deletion, without any periodic polling.

**Which change meets the requirement?**

- **A.** Set the manager's `SyncPeriod` to 30 seconds so every cached object is resynced and reconciled often
- **B.** Add `Owns(&corev1.Secret{})` to the controller builder so owned Secret events enqueue their owner
- **C.** Return `ctrl.Result{RequeueAfter: 30 * time.Second}` from every reconcile so each user is rechecked
- **D.** Put a finalizer on each Secret so it cannot be deleted until the operator removes the finalizer

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
`Owns()` adds a watch on Secrets and maps every event on a Secret back to the owner named in its controller ownerReference. Deleting the Secret therefore immediately enqueues the owning `DatabaseUser`, whose reconcile sees the Secret missing and recreates it within seconds, with no polling involved.

#### Distractor Analysis
- **Why A is incorrect**: A short sync period is periodic polling of every cached object, which adds load across all controllers and still violates the requirement.
- **Why C is incorrect**: Requeuing every 30 seconds is polling, and recovery can still take up to 30 seconds.
- **Why D is incorrect**: A finalizer leaves the Secret stuck in `Terminating` and blocks legitimate deletion or rotation; it never recreates anything.
</details>

---

### Question 5: Invalid Names That Bypass the Portal

A Backstage Software Template validates the database name with the JSON Schema pattern `^[a-z][a-z0-9-]{2,29}$`. Some teams create `Database` XRs directly through GitOps instead, and invalid names (uppercase letters, 40 characters) are accepted, only to fail at the cloud provider after minutes of reconciliation, leaving broken XRs. Invalid names must be rejected at admission for every creation path, without adding admission webhooks or a policy engine.

**Which change meets the requirement?**

- **A.** Tighten the template's JSON Schema pattern and add `ui:help` text that explains the naming rules
- **B.** Add a composition pipeline step that marks the XR as failed when the requested name is invalid
- **C.** Add a Kyverno `ValidatingPolicy` that checks the name pattern on every `Database` CREATE request
- **D.** Add `pattern: '^[a-z][a-z0-9-]{2,29}$'` to the name field in the XRD's `openAPIV3Schema`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
The XRD's `openAPIV3Schema` becomes the schema of the generated CRD, so the API server validates every create and update against it, regardless of whether the request comes from Backstage, `kubectl` or a GitOps controller. A `pattern` (or a CEL rule) on the field rejects invalid names before the XR is stored, with no extra components.

#### Distractor Analysis
- **Why A is incorrect**: Form validation runs only in the portal; GitOps and `kubectl` requests never pass through it.
- **Why B is incorrect**: By the time a function runs, the XR has already been admitted and stored, so the broken object still exists.
- **Why C is incorrect**: It would work, but it adds a policy engine, which the requirement rules out.
</details>

---

### Question 6: Shipping the Platform API to Twelve Clusters

The platform API consists of 5 XRDs and 9 Compositions that depend on the RDS and S3 provider packages, function-patch-and-transform and function-auto-ready. The same version must be installed on 12 clusters, and when the platform team releases a new version, compatible provider and function versions must be resolved and installed automatically. The team wants the least custom tooling possible.

**Which distribution approach meets these requirements?**

- **A.** A Crossplane `Configuration` package whose `crossplane.yaml` lists the providers and functions in `dependsOn`
- **B.** A Helm chart that bundles the XRDs and Compositions and lists the providers and functions as chart dependencies
- **C.** The YAML kept in Git and applied by Argo CD, with Provider and Function objects pinned to fixed versions
- **D.** A custom operator that reads a ConfigMap of versions and applies the matching Providers and Functions

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A Configuration is an OCI package that contains XRDs and Compositions and declares its package dependencies with semantic version constraints. When a cluster installs or upgrades the Configuration, Crossplane's package manager resolves the constraints and installs or upgrades the required providers and functions, so each release is a single versioned artifact with no custom tooling.

#### Distractor Analysis
- **Why B is incorrect**: Helm chart dependencies are other Helm charts; Helm has no notion of Crossplane packages, so provider and function versions would not be resolved against each other.
- **Why C is incorrect**: It works, but someone must hand-maintain compatible versions for every provider and function, so nothing is resolved automatically.
- **Why D is incorrect**: A bespoke operator is the opposite of minimal custom tooling and re-implements what the package manager already does.
</details>

---

### Question 7: Operator CRDs Not Updated by Chart Upgrades

An operator's Helm chart ships its CRDs in the `crds/` directory and is installed through a Flux `HelmRelease` (`helm.toolkit.fluxcd.io/v2`). After the chart was upgraded from 2.3.0 to 2.4.0, the operator fails because `spec.retentionPolicy` disappears from every object it writes: the CRD in the cluster still has the old schema, so the API server prunes the new field.

**Which HelmRelease setting makes chart upgrades also update the CRDs shipped in `crds/`?**

- **A.** `spec.install.crds: CreateReplace`, so CRDs in `crds/` are created or replaced on each action
- **B.** `spec.upgrade.force: true`, so the upgrade recreates every resource rendered by the chart
- **C.** `spec.upgrade.crds: CreateReplace`, so CRDs in `crds/` are created or replaced on upgrade
- **D.** `spec.upgrade.disableHooks: true`, so upgrade hooks cannot block the new CRD schema

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Helm installs CRDs from `crds/` on first install but never upgrades them. helm-controller adds explicit policies: `spec.upgrade.crds` defaults to `Skip`, and `CreateReplace` makes every upgrade create new CRDs and replace existing ones from the chart, so the cluster receives the 2.4.0 schema along with the operator.

#### Distractor Analysis
- **Why A is incorrect**: The install policy applies only to the initial install action; upgrades still use the upgrade policy, which skips CRDs.
- **Why B is incorrect**: Forcing an upgrade replaces templated resources, but CRDs in the `crds/` directory are still not touched.
- **Why D is incorrect**: Hooks are unrelated; the CRDs are never applied on upgrade whether hooks run or not.
</details>

---

### Question 8: Per-Tenant Cloud Accounts

Crossplane v2 manages namespaced managed resources (`.m.` API groups) composed by tenant XRs. Each tenant must provision only into its own AWS account, using credentials that no other tenant can use. Today a single cluster-scoped `ClusterProviderConfig` named `default` serves everyone, and it will be deleted as part of this change.

**Which provider configuration layout isolates each tenant's cloud credentials?**

- **A.** One `ClusterProviderConfig` per tenant, named after it, referenced by that tenant's managed resources
- **B.** A namespaced `ProviderConfig` in each tenant namespace, referenced by managed resources in that namespace
- **C.** The shared `default` configuration kept, with a separate IAM permission boundary for every tenant team
- **D.** A `DeploymentRuntimeConfig` per tenant, so each tenant gets its own provider Deployment and credentials

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Namespaced managed resources reference `kind: ProviderConfig` by name within their own namespace. Placing each tenant's ProviderConfig (and its credential source) in that tenant's namespace means a managed resource can only resolve credentials from its own namespace, and with no ClusterProviderConfig left, there is nothing shared to reference.

#### Distractor Analysis
- **Why A is incorrect**: ClusterProviderConfigs are cluster-scoped, so a managed resource in any namespace can reference any tenant's configuration simply by name.
- **Why C is incorrect**: Every tenant still uses the same identity and account; permission boundaries do not give each tenant its own account.
- **Why D is incorrect**: A provider package runs as one Deployment per cluster; a DeploymentRuntimeConfig customises that Deployment but cannot create per-tenant copies.
</details>

---

### Question 9: Runbook Automation That Runs Arbitrary Code

The platform exposes self-service runbooks such as `restore-db` and `rotate-credentials` as Argo Workflows `WorkflowTemplate`s in the `self-service` namespace. Developers can create `workflows` there to trigger them, but security found that developers can also submit arbitrary Workflow specs (any image, any command) that run with the namespace's ServiceAccount, which holds database-admin permissions. Developers must be able to run only the approved templates, with parameters.

**Which change enforces this?**

- **A.** Remove `create` on `workflows` and grant `create` on `workflowtemplates` so developers instantiate templates
- **B.** Convert the runbooks to `CronWorkflow`s so they only run on schedules rather than on developer request
- **C.** Set `templateReferencing: Strict` under `workflowRestrictions` in the workflow controller's ConfigMap
- **D.** Move the runbooks to `ClusterWorkflowTemplate`s so their definitions cannot be edited in the namespace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
With `workflowRestrictions` set to `templateReferencing: Strict`, the workflow controller only runs Workflows that reference a `WorkflowTemplate` or `ClusterWorkflowTemplate` through `workflowTemplateRef`; inline templates are rejected. Developers can still pass parameters to the approved runbooks, but they can no longer submit their own steps. (`Secure` additionally pins the referenced template's spec for the lifetime of the run.)

#### Distractor Analysis
- **Why A is incorrect**: Permission to create WorkflowTemplates lets developers author their own templates with arbitrary steps, which reopens the hole.
- **Why B is incorrect**: Schedules remove on-demand self-service, which is the purpose of the runbooks.
- **Why D is incorrect**: Protecting template definitions does not stop developers from submitting arbitrary inline Workflows.
</details>

---

### Question 10: Day-2 Automation for Self-Service PostgreSQL

The platform offers self-service PostgreSQL clusters, currently deployed with a Helm chart that uses hooks. New requirements: when the primary fails, a replica must be promoted and the Service repointed within 30 seconds; backups must run every 6 hours with retention; and when developers change `spec.version`, minor upgrades must roll replicas first and the primary last.

**Which automation approach can meet all three requirements continuously?**

- **A.** An operator with a `PostgresCluster` CRD whose controller reconciles topology, failover and backups
- **B.** The Helm chart with `pre-upgrade` and `post-upgrade` hooks that run failover and backup scripts
- **C.** A CronJob that runs every minute to check the primary, promote a replica and trigger due backups
- **D.** A Kustomize base with a StatefulSet and backup CronJob, synced by Argo CD with self-heal enabled

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The operator pattern encodes operational knowledge in a controller that continuously reconciles the declared `PostgresCluster` against reality: it watches pod and replication health to promote replicas and update Service endpoints within seconds, schedules backups and enforces retention, and orchestrates version changes replica-first. All three requirements are continuous control loops, which is what operators provide.

#### Distractor Analysis
- **Why B is incorrect**: Helm hooks run only during install, upgrade or rollback; nothing runs when the primary fails at 3 a.m.
- **Why C is incorrect**: A one-minute schedule cannot guarantee 30-second failover, and independent script runs can race each other without any reconciled desired state.
- **Why D is incorrect**: GitOps restores the declared manifests, but it has no domain knowledge to promote a replica or order a rolling upgrade.
</details>

---
