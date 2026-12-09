# Domain 1 — Quiz 3: Helm, Kustomize, Custom Resource Definitions (CRDs) & Operators

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 25% (Cluster Architecture, Installation & Configuration)
**Format:** 12 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A release stuck in pending-install

A CI job running `helm install payment-gateway ./charts/payment-gateway -n payments` was killed mid-run an hour ago. Every retry now fails with `Error: INSTALLATION FAILED: cannot re-use a name that is still in use`. With Helm 4, `helm list -n payments` shows:

```text
NAME             NAMESPACE  REVISION  STATUS           CHART                  APP VERSION
payment-gateway  payments   1         pending-install  payment-gateway-2.4.0  2.4.0
```

**Which recovery leads to a clean install without leaving orphaned resources or editing Helm's storage by hand?**

- **A.** Re-run the install with `--replace`, which lets Helm reuse the name of a release that never finished installing
- **B.** Run `helm upgrade --install payment-gateway ./charts/payment-gateway -n payments` to finish the interrupted install
- **C.** Run `helm rollback payment-gateway -n payments`, which returns the release to its last good state before retrying
- **D.** Run `helm uninstall payment-gateway -n payments` to remove the stuck revision and its objects, then install again

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What is actually holding the name? A release record (revision 1) frozen in `pending-install`, plus whatever objects the killed run managed to create. `helm uninstall` deletes the objects listed in that revision's manifest and removes the release record, so the next `helm install` starts from a clean slate. (Helm 4's `helm list` shows releases in every status by default, which is why the stuck release is visible without extra flags.)

```bash
helm uninstall payment-gateway -n payments
helm install payment-gateway ./charts/payment-gateway -n payments
helm list -n payments   # STATUS: deployed
```

#### Distractor Analysis
- **Why A is incorrect**: `--replace` only reuses the name of a *deleted* release that remains in history; a `pending-install` release is not deleted, so the name is still in use.
- **Why B is incorrect**: Helm refuses to act on a release with a pending operation and fails with `another operation (install/upgrade/rollback) is in progress`.
- **Why C is incorrect**: Revision 1 is the only revision, so there is no earlier good state to roll back to; the rollback fails.
</details>

---

### Question 2: Rolling back a Helm release

Release `web` in namespace `shop` was upgraded three times. `helm history web -n shop` shows revisions 1–4; revision 4 (deployed today) breaks checkout, and revision 3 is the last known good configuration. The incident commander wants Helm's history to remain an accurate audit trail of what ran in production.

**Which command restores revision 3 in a way that Helm itself tracks?**

- **A.** `helm rollback web 3 -n shop`, which deletes revision 4 and marks revision 3 as the deployed revision again
- **B.** `helm rollback web 3 -n shop`, which records the restored configuration as a new revision 5 in the history
- **C.** `helm upgrade web ./web -n shop --version 3`, which reinstalls the chart exactly as it was at revision 3
- **D.** `kubectl rollout undo deployment/web -n shop`, which Helm then adopts as the release's current state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does Helm keep history? Each revision is stored as a Secret in the release namespace, and a rollback never rewrites the past: it re-applies revision 3's manifest and values as a **new** revision. `helm history web -n shop` then shows revision 4 as `superseded` and revision 5 as `deployed` with the description `Rollback to 3`, preserving the audit trail.

#### Distractor Analysis
- **Why A is incorrect**: Rollback does not delete revision 4 or re-mark revision 3; it appends revision 5 and keeps the full history.
- **Why C is incorrect**: `--version` selects a *chart* version, not a release revision, and the values used at revision 3 would not be restored.
- **Why D is incorrect**: Deployment revisions are unrelated to Helm revisions; Helm never adopts the change, so its stored release state silently diverges from the cluster.
</details>

---

### Question 3: Rendering a chart without touching the cluster

A task asks you to render the manifests of the local chart `/opt/charts/webapp` with release name `prod-web`, namespace `production`, and values file `/opt/charts/prod-values.yaml`, saving **only** the rendered Kubernetes YAML to `/root/webapp.yaml`. The command must not contact the API server or create a release.

**Which command satisfies the task?**

- **A.** `helm template prod-web /opt/charts/webapp -n production -f /opt/charts/prod-values.yaml > /root/webapp.yaml`
- **B.** `helm install prod-web /opt/charts/webapp -n production -f /opt/charts/prod-values.yaml --dry-run=server > /root/webapp.yaml`
- **C.** `helm get manifest prod-web -n production > /root/webapp.yaml`, after a temporary install that you uninstall again
- **D.** `helm show all /opt/charts/webapp > /root/webapp.yaml`, which prints the chart's rendered templates with values

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which Helm command renders templates purely on the client? `helm template` combines the chart, the values file, and the release/namespace context locally and writes plain multi-document YAML to stdout — no API calls and no release record.

```bash
helm template prod-web /opt/charts/webapp -n production -f /opt/charts/prod-values.yaml > /root/webapp.yaml
grep -c '^kind:' /root/webapp.yaml
```

#### Distractor Analysis
- **Why B is incorrect**: `--dry-run=server` contacts the API server by design, and the output also includes release metadata and notes, so the file is not pure YAML.
- **Why C is incorrect**: It requires actually installing the release into the cluster, which the task forbids.
- **Why D is incorrect**: `helm show all` prints `Chart.yaml`, the default `values.yaml`, and the README — it never renders templates.
</details>

---

### Question 4: Upgrading a chart while keeping custom values

Release `redis-cache` (namespace `caching`) was installed from chart version 20.1.0 with `--set auth.enabled=true --set replica.replicaCount=3`. You must upgrade to chart version 20.6.0 and change only `image.tag=7.4.2`. A colleague's attempt with `--reuse-values` failed during rendering with `nil pointer evaluating interface {}.resources`, because 20.6.0's templates reference a value that only exists in the **new** chart's defaults.

**Which upgrade keeps your two custom settings, picks up the new chart defaults, and applies the tag change?**

- **A.** `helm upgrade redis-cache bitnami/redis -n caching --version 20.6.0 --reset-values --set image.tag=7.4.2`
- **B.** `helm upgrade redis-cache bitnami/redis -n caching --version 20.1.0 --reuse-values --set image.tag=7.4.2`
- **C.** `helm upgrade redis-cache bitnami/redis -n caching --version 20.6.0 --reset-then-reuse-values --set image.tag=7.4.2`
- **D.** `helm repo update`, then `helm upgrade redis-cache bitnami/redis -n caching --version 20.6.0 --reuse-values --set image.tag=7.4.2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
In what order are values merged? `--reuse-values` takes the *previous release's* values as the base, so values that only exist in the new chart's `values.yaml` are missing — hence the nil pointer. `--reset-then-reuse-values` starts from the **new chart's defaults**, layers the last release's user-supplied values (`auth.enabled`, `replica.replicaCount`) on top, and then applies the command-line override.

```bash
helm get values redis-cache -n caching   # shows auth.enabled, replica.replicaCount, image.tag
```

#### Distractor Analysis
- **Why A is incorrect**: `--reset-values` discards the previous release's values, so `auth.enabled=true` and `replica.replicaCount=3` revert to chart defaults.
- **Why B is incorrect**: Pinning 20.1.0 avoids the error only by skipping the required chart upgrade.
- **Why D is incorrect**: Refreshing the repository index does not change how `--reuse-values` merges values, so the same rendering error occurs.
</details>

---

### Question 5: Previewing and applying a Kustomize overlay

The repository at `/root/app` has `base/` (Deployment and Service) and `overlays/staging/kustomization.yaml`, which lists `resources: [../../base]`, sets `namespace: staging`, and patches the replica count. You must first preview exactly what the staging overlay produces, then apply it.

**Which pair of commands does this?**

- **A.** `kubectl apply -f /root/app/overlays/staging --dry-run=client -o yaml`, then the same command without `--dry-run`
- **B.** `kubectl kustomize /root/app/overlays/staging`, then `kubectl apply -k /root/app/overlays/staging`
- **C.** `kubectl kustomize /root/app/base`, then `kubectl apply -k /root/app/base -n staging` to target the namespace
- **D.** `kubectl apply -k /root/app/overlays/staging/kustomization.yaml --dry-run=client`, then without `--dry-run`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which flag invokes the built-in Kustomize engine? `-k` (for `apply`, `create`, `delete`, `diff`) and the `kubectl kustomize` subcommand, both pointed at the **kustomization directory**. `kubectl kustomize` prints the fully built overlay (base resources, namespace, patches) without applying anything; `kubectl apply -k` builds and applies the same output.

#### Distractor Analysis
- **Why A is incorrect**: `-f` treats the directory as plain manifests: it ignores `resources`, patches, and `namespace`, and chokes on `kustomization.yaml` itself.
- **Why C is incorrect**: It builds the base only, so the overlay's replica patch is never applied — the result is not what the staging overlay produces.
- **Why D is incorrect**: `-k` expects the kustomization directory (or a URL), not the path to the `kustomization.yaml` file, so the build fails.
</details>

---

### Question 6: Rolling Pods automatically on configuration changes

Deployment `checkout` reads its settings from a ConfigMap through `envFrom`. Today the team edits the ConfigMap and then remembers (or forgets) to run `kubectl rollout restart`. They are moving to Kustomize and want every configuration change to roll the Pods automatically, with no manual restart.

**Which Kustomize approach achieves this?**

- **A.** Use `configMapGenerator` with `generatorOptions: {disableNameSuffixHash: true}` so the Deployment's reference never needs to change
- **B.** Keep the ConfigMap as a plain manifest listed under `resources:` and reference it by name from the Deployment's `envFrom`
- **C.** Use `configMapGenerator`, but hard-code the hashed name (for example `checkout-config-9m4k2b7f8c`) in the Deployment's `envFrom`
- **D.** Use `configMapGenerator` with default settings and reference the base name `checkout-config` in the Deployment's `envFrom`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why does a ConfigMap edit not restart Pods? Because the Pod template does not change. By default, `configMapGenerator` appends a **content hash** to the ConfigMap name and rewrites every reference to the base name (`envFrom`, `configMapKeyRef`, `volumes`) to the hashed name. Any content change produces a new name, which changes the Pod template, which triggers a rolling update automatically.

```bash
kubectl kustomize overlays/prod | grep -E 'name: checkout-config-'
```

#### Distractor Analysis
- **Why A is incorrect**: Disabling the hash keeps the name constant, so the Pod template never changes and no rollout is triggered.
- **Why B is incorrect**: A plain manifest is updated in place under the same name; the Deployment is untouched, so Pods keep the old environment.
- **Why C is incorrect**: Kustomize only rewrites references to the generator's base name; the hard-coded hash goes stale after the next content change and breaks the reference.
</details>

---

### Question 7: Patching a single list element in an overlay

The base Deployment `api` (single container) has `args: ["--port=8080", "--log-level=info", "--cache=on"]`. The `debug` overlay must change **only the second argument** to `--log-level=debug`; the other arguments must keep coming from the base, which other teams may extend later.

**Which overlay patch meets the requirement?**

- **A.** A `patches` entry targeting `kind: Deployment, name: api` with JSON 6902 `op: replace` at `/spec/template/spec/containers/0/args/1`
- **B.** A strategic merge patch that lists container `api` with `args: ["--log-level=debug"]`, which merges that value into the base list
- **C.** A `patches` entry targeting `kind: Deployment, name: api` with JSON 6902 `op: add` at `/spec/template/spec/containers/0/args/-`
- **D.** A `patches` entry targeting `kind: Deployment, name: api` with JSON 6902 `op: replace` at `/spec/template/spec/containers/api/args/1`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do you address one element of a list that has no merge key? With an RFC 6902 JSON patch, whose path uses **numeric indices**:

```yaml
patches:
- target:
    kind: Deployment
    name: api
  patch: |-
    - op: replace
      path: /spec/template/spec/containers/0/args/1
      value: --log-level=debug
```
Only element 1 changes; elements 0 and 2 still come from the base.

#### Distractor Analysis
- **Why B is incorrect**: `args` is a plain string list with no merge key, so a strategic merge patch replaces the whole list, dropping `--port=8080` and `--cache=on`.
- **Why C is incorrect**: `add` with `/-` appends a fourth argument, leaving `--log-level=info` in place as a duplicate, conflicting flag.
- **Why D is incorrect**: JSON pointers cannot select list elements by name; `containers/api` is not a valid index, so the patch fails.
</details>

---

### Question 8: CRD naming and REST path

You are writing a CRD with `spec.group: networking.acme.io`, `spec.scope: Namespaced`, a single version `v1`, and names `kind: Firewall`, `singular: firewall`, `plural: firewalls`, `shortNames: ["fw"]`.

**Which `metadata.name` will the API server accept, and at which path will the resources be served?**

- **A.** Name `firewall.networking.acme.io`; objects served at `/apis/networking.acme.io/v1/namespaces/{ns}/firewall`
- **B.** Name `networking.acme.io.firewalls`; objects served at `/apis/networking.acme.io/v1/namespaces/{ns}/firewalls`
- **C.** Name `firewalls.networking.acme.io`; objects served at `/apis/networking.acme.io/v1/namespaces/{ns}/firewalls`
- **D.** Name `firewalls.networking.acme.io`; objects served at `/api/v1/namespaces/{ns}/firewalls` in the core API

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Two rules apply. The CRD object's name **must** be `<spec.names.plural>.<spec.group>`, otherwise validation rejects it. And every custom resource is served by a named API group under `/apis/<group>/<version>/`, with `namespaces/{ns}/<plural>` added for namespaced scope.

```bash
kubectl get --raw /apis/networking.acme.io/v1/namespaces/default/firewalls
kubectl get fw -A
```

#### Distractor Analysis
- **Why A is incorrect**: Both the name and the path use the singular form; the API server requires the plural in both.
- **Why B is incorrect**: The group comes after the plural, not before it, so this name fails validation.
- **Why D is incorrect**: `/api/v1` is reserved for the core (legacy) group; custom resources always live under `/apis/<group>`.
</details>

---

### Question 9: Serving two CRD versions

CRD `widgets.store.example.com` currently has one version, `v1beta1` (`served: true`, `storage: true`). You are introducing `v1` with an identical schema (`conversion.strategy: None`). Requirements: existing clients keep using `v1beta1`, new clients use `v1`, and newly written objects are persisted as `v1`.

**Which `spec.versions` configuration meets all three requirements?**

- **A.** `v1beta1`: `served: true`, `storage: false` — `v1`: `served: true`, `storage: true`
- **B.** `v1beta1`: `served: true`, `storage: true` — `v1`: `served: true`, `storage: true`
- **C.** `v1beta1`: `served: false`, `storage: false` — `v1`: `served: true`, `storage: true`
- **D.** `v1beta1`: `served: true`, `storage: false` — `v1`: `served: false`, `storage: true`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does each flag control? `served` exposes a version over REST — several versions can be served at once. `storage` selects the single encoding written to etcd — **exactly one** version may have `storage: true`. Serving both and storing `v1` satisfies all three requirements. Objects written earlier stay encoded as `v1beta1` until rewritten, which is why `status.storedVersions` lists both.

#### Distractor Analysis
- **Why B is incorrect**: Two storage versions fail CRD validation; the API server rejects the update.
- **Why C is incorrect**: `v1beta1` stops being served, so existing clients immediately get `404` errors.
- **Why D is incorrect**: `v1` is not served, so new clients cannot use it even though objects are stored in that version.
</details>

---

### Question 10: A CRD with nothing happening

A vendor's `backupjobs.ops.example.com` CRD was applied, and then a `BackupJob` named `nightly` was created. `kubectl get backupjobs` lists `nightly`, and `kubectl get backupjob nightly -o yaml` shows the spec exactly as submitted, but no backup ever runs, no events appear, and `status` is empty.

**Which statement explains the behavior and what must be added?**

- **A.** The API server holds custom objects inactive until a validating webhook is registered for the group; register the vendor's webhook
- **B.** kube-controller-manager runs a generic controller for every CRD, but it must be enabled with `--controllers=*,backupjob`
- **C.** Custom objects stay inactive until the CRD enables the `/status` subresource, so add `subresources.status` to the CRD
- **D.** A CRD only adds a validated, stored API; deploy the vendor's controller (the operator) that watches and reconciles `BackupJob`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What did applying the CRD actually give you? A new REST endpoint with schema validation and etcd storage — nothing more. The **operator pattern** pairs that API with a controller (usually a Deployment with a ServiceAccount and RBAC on `backupjobs`) that watches the objects and drives real-world actions, writing progress back to `status`.

```bash
kubectl get deploy -A | grep -i backup
kubectl auth can-i list backupjobs.ops.example.com --as=system:serviceaccount:backup-system:backup-operator -A
```

#### Distractor Analysis
- **Why A is incorrect**: Webhooks are optional; the object was clearly accepted and stored, so admission is not what is missing.
- **Why B is incorrect**: kube-controller-manager contains only built-in controllers; there is no generic per-CRD controller to enable.
- **Why C is incorrect**: The `/status` subresource only changes how `status` is written; without a controller nothing ever writes it or performs the backup.
</details>

---

### Question 11: Discovering a custom resource's schema in the terminal

During the exam you meet an unfamiliar `Certificate` resource (`cert-manager.io/v1`) and need the exact structure, types, and descriptions of the fields under `spec.issuerRef`. The cert-manager website is not among the allowed documentation sites.

**Which command shows that schema directly from the cluster's API server?**

- **A.** `kubectl api-resources --api-group=cert-manager.io -o wide`, which lists each resource's fields and verbs
- **B.** `helm show crds jetstack/cert-manager`, which prints the CRD definitions published with the chart
- **C.** `kubectl explain certificates.spec.issuerRef --api-version=cert-manager.io/v1`, or add `--recursive`
- **D.** `kubectl get certificate web-tls -o yaml`, which prints every supported field of the resource type

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does `kubectl explain` get its data? From the OpenAPI schema the API server publishes — and `apiextensions.k8s.io/v1` CRDs must include a structural `openAPIV3Schema`, so custom resources are explained exactly like built-in ones, with types, required fields, and descriptions.

```bash
kubectl explain certificates.spec.issuerRef --api-version=cert-manager.io/v1
kubectl explain certificates.spec --recursive --api-version=cert-manager.io/v1
```

#### Distractor Analysis
- **Why A is incorrect**: `api-resources` lists resource names, short names, kinds, and verbs — never fields.
- **Why B is incorrect**: It needs a configured chart repository and network access, and it prints the chart's published CRDs rather than the schema the cluster is actually serving.
- **Why D is incorrect**: It shows only the fields set on one existing object, without types, descriptions, or optional fields.
</details>

---

### Question 12: Operator upgrade with Helm-managed CRDs

An operator was installed from a Helm chart that ships its CRDs in the chart's `crds/` directory. After `helm upgrade` to the next chart version, the new operator logs `unknown field "spec.retention"` and the `BackupPolicy` objects it writes lose that field — the CRD `backuppolicies.ops.example.com` in the cluster is still the old version. Hundreds of existing custom resources must be preserved.

**Which fix brings the CRDs up to date without deleting any existing custom resource?**

- **A.** Re-run `helm upgrade` with `--skip-crds=false`, which forces Helm to re-apply the CRDs from the chart's `crds/` directory
- **B.** Apply the new chart's CRDs yourself, for example `helm show crds <chart> --version <new> | kubectl apply --server-side -f -`
- **C.** Run `helm uninstall` and then reinstall the release, which re-creates the CRDs from the new chart's `crds/` directory
- **D.** Re-run `helm upgrade` with `--force-replace`, which deletes and re-creates every chart resource, including its CRDs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does Helm do with `crds/`? It installs those CRDs on first install (skipping any that already exist) and **never upgrades or deletes them** — a deliberate choice to avoid data loss. CRD upgrades are therefore your job. Applying the updated definitions (server-side apply avoids the size limit of the last-applied annotation on large CRDs) updates the schema in place, and existing objects are kept.

```bash
kubectl explain backuppolicies.spec.retention --api-version=ops.example.com/v1   # field now exists
```

#### Distractor Analysis
- **Why A is incorrect**: `--skip-crds` only matters when an install happens; Helm never re-applies CRDs that already exist, whatever the flag's value.
- **Why C is incorrect**: Helm does not delete CRDs on uninstall, so the reinstall finds the old CRDs present and skips them with a warning — nothing changes.
- **Why D is incorrect**: `--force-replace` acts on templated resources, not `crds/`; and deleting a CRD would garbage-collect every custom resource of that type.
</details>

---
