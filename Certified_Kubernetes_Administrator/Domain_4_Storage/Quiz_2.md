# Domain 4 — Quiz 2: StorageClasses, CSI & Dynamic Provisioning

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 10% (Storage)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Disks created in the wrong zone

StorageClass `zonal-ssd` uses a CSI driver that creates zonal disks and has `volumeBindingMode: Immediate`. Pods that use new claims from this class often stay `Pending` with `1 node(s) had volume node affinity conflict`: the disk was created in zone `eu-1a`, while the Pod's nodeSelector requires `eu-1b`. New claims must get their disk in whichever zone the scheduler picks for the Pod.

**What should you do?**

- **A.** Create a class with the same provisioner and parameters but `volumeBindingMode: WaitForFirstConsumer` for new claims
- **B.** Patch `zonal-ssd` to `volumeBindingMode: WaitForFirstConsumer`, so that the existing class delays provisioning
- **C.** Add `allowedTopologies` for zone `eu-1a` to `zonal-ssd`, so that every disk and every Pod land in the same zone
- **D.** Add a `nodeAffinity` for zone `eu-1a` to every new PVC, so that each claim pins its disk to that zone

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
When does an `Immediate` class create the disk? As soon as the claim exists — before the scheduler has chosen a node, so the zone is picked blindly. `WaitForFirstConsumer` delays provisioning until a Pod using the claim is scheduled, and the provisioner then creates the disk in the selected node's zone. Because `volumeBindingMode` is immutable, this needs a new class.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: zonal-ssd-wffc
provisioner: disk.csi.example.com
parameters:
  type: ssd
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```
Until a Pod uses it, a claim from this class stays `Pending` with the event `waiting for first consumer to be created before binding` — that is expected.

#### Distractor Analysis
- **Why B is incorrect**: `volumeBindingMode` — like `provisioner`, `parameters` and `reclaimPolicy` — is immutable, so the API server rejects the patch.
- **Why C is incorrect**: All disks would land in `eu-1a`, but Pods that must run in `eu-1b` would still conflict; it restricts the zone instead of following the scheduler.
- **Why D is incorrect**: PVCs have no `nodeAffinity` field; topology comes from the class's binding mode and `allowedTopologies`.
</details>

---

### Question 2: Changing the default StorageClass

Class `standard` is currently annotated as the cluster default. New claims without a class must use `csi-ssd` instead, and `kubectl get storageclass` must afterwards show exactly one `(default)` class. Some teams still create claims that name `standard` explicitly, and existing claims must not change.

**Which change achieves this?**

- **A.** Annotate `csi-ssd` with `storageclass.kubernetes.io/is-default-class=true` and leave the annotation on `standard` as it is
- **B.** Delete class `standard`, then annotate `csi-ssd` with `storageclass.kubernetes.io/is-default-class=true`
- **C.** Annotate `standard` with `storageclass.kubernetes.io/is-default-class=false` (`--overwrite`) and `csi-ssd` with `=true`
- **D.** Label `csi-ssd` with `storageclass.kubernetes.io/is-default-class=true` and label `standard` with `=false`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does "default" come from? The `storageclass.kubernetes.io/is-default-class` **annotation**. If several classes carry it, new claims get the most recently created one and `kubectl get storageclass` lists all of them as `(default)` — so the old default must be switched off explicitly.

```bash
kubectl annotate storageclass standard storageclass.kubernetes.io/is-default-class=false --overwrite
kubectl annotate storageclass csi-ssd storageclass.kubernetes.io/is-default-class=true --overwrite
kubectl get storageclass
```

#### Distractor Analysis
- **Why A is incorrect**: Two classes would carry the default annotation, and `kubectl get storageclass` would show two defaults.
- **Why B is incorrect**: Claims that still name `standard` would stay `Pending` once the class is gone.
- **Why D is incorrect**: The default is read from annotations; labels with that key have no effect, so `standard` remains the only default.
</details>

---

### Question 3: A resize request that is rejected

PVC `pg-data` (namespace `db`, 10Gi) was provisioned from StorageClass `csi-ssd`, whose CSI driver supports online expansion. Running `kubectl -n db patch pvc pg-data -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'` fails with: `only dynamically provisioned pvc can be resized and the storageclass that provisions the pvc must support resize`.

**What must you do so that the claim can grow to 20Gi without losing data?**

- **A.** Delete the PVC and recreate it with a 20Gi request, because a claim's requested size is fixed for life
- **B.** Set `allowVolumeExpansion: true` on StorageClass `csi-ssd` (a mutable field), then run the same PVC patch again
- **C.** Patch the bound PV's `spec.capacity.storage` to `20Gi`, so that the claim reports the larger size afterwards
- **D.** Create a class with `allowVolumeExpansion: true` and patch the PVC's `storageClassName` to point at that class

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which object gates expansion? The StorageClass: the `PersistentVolumeClaimResize` admission plugin rejects size increases unless the claim's class sets `allowVolumeExpansion: true`. Unlike `parameters` or `reclaimPolicy`, that field can be changed on an existing class.

```bash
kubectl patch storageclass csi-ssd -p '{"allowVolumeExpansion":true}'
kubectl -n db patch pvc pg-data -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'
kubectl -n db get pvc pg-data -o jsonpath='{.status.capacity.storage}'   # 20Gi once resized
```
Claims can only grow; a smaller request is rejected.

#### Distractor Analysis
- **Why A is incorrect**: Deleting the claim under the class's `Delete` policy destroys the disk and its data.
- **Why C is incorrect**: Editing the PV object changes only its API record; the disk and the filesystem stay at 10Gi.
- **Why D is incorrect**: A claim's `storageClassName` cannot be changed once it is set, so the patch is rejected.
</details>

---

### Question 4: FileSystemResizePending

After expanding PVC `media` from 50Gi to 100Gi, the backing disk is 100Gi, but `kubectl get pvc media` still reports 50Gi and the claim shows condition `FileSystemResizePending` with the message `Waiting for user to (re-)start a pod to finish file system resize of volume on node.` The CSI driver supports offline node expansion only. A single-replica Deployment, `media`, uses the claim.

**How do you complete the resize?**

- **A.** Run `resize2fs` on the device from a privileged debug Pod on the node, then annotate the PVC to clear the condition
- **B.** Patch the PVC's request to 100Gi again, so that the external resizer retries the expansion on the node
- **C.** Restart the CSI node plugin Pod on that node, so that it calls `NodeExpandVolume` for the volume immediately
- **D.** Scale the Deployment to 0 and back to 1, so that the kubelet grows the filesystem when it mounts the volume again

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who grows the filesystem? The controller side (the external resizer) has already enlarged the disk; the node side runs when the kubelet mounts the volume for a Pod. With offline-only node expansion that happens only on a fresh mount, so the Pod must stop and start again.

```bash
kubectl scale deployment media --replicas=0
kubectl scale deployment media --replicas=1
kubectl get pvc media -o jsonpath='{.status.capacity.storage}'   # 100Gi
```

#### Distractor Analysis
- **Why A is incorrect**: A manual `resize2fs` bypasses the kubelet, so the claim's status and condition are never updated — annotations do not clear conditions.
- **Why B is incorrect**: The controller-side expansion is already complete; repeating the patch changes nothing until the volume is mounted again.
- **Why C is incorrect**: The node plugin expands only when the kubelet asks it to, which happens while mounting the volume for a starting Pod.
</details>

---

### Question 5: Handing a raw device to a database

A database engine manages its own on-disk format and must receive a 200Gi CSI volume as a raw block device at `/dev/xvdb` inside its container, with no filesystem created by Kubernetes.

**Which combination achieves this?**

- **A.** PVC with `volumeMode: Filesystem`, plus a `volumeMounts` entry with `mountPath: /dev/xvdb` in the container
- **B.** PVC with `volumeMode: Block`, plus a `volumeMounts` entry with `mountPath: /dev/xvdb` in the container
- **C.** PVC with `volumeMode: Block`, plus a `volumeDevices` entry with `devicePath: /dev/xvdb` in the container
- **D.** PVC with `volumeMode: Filesystem`, plus `securityContext.privileged: true` so the container sees `/dev/xvdb`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Two halves must agree: the claim requests a block-mode volume, and the container consumes it as a device through `volumeDevices`, not as a directory through `volumeMounts`.

```yaml
spec:
  volumeMode: Block
  accessModes:
  - ReadWriteOnce
  storageClassName: csi-ssd
  resources:
    requests:
      storage: 200Gi
```

```yaml
containers:
- name: db
  image: registry.example.com/db-engine:4.2
  volumeDevices:
  - name: raw
    devicePath: /dev/xvdb
```

#### Distractor Analysis
- **Why A is incorrect**: A filesystem-mode volume is formatted and mounted, so the engine gets a directory, not a device.
- **Why B is incorrect**: A block-mode volume cannot be mounted as a directory; the kubelet refuses it because it is listed under `volumeMounts`.
- **Why D is incorrect**: Privileged mode exposes all host devices, which is unsafe, and the claim would still be formatted and mounted as a filesystem.
</details>

---

### Question 6: Claims waiting for an external provisioner

New PVCs from class `csi-ssd` (provisioner `disk.csi.example.com`) stay `Pending`. The only event on each claim is `ExternalProvisioning`, saying it is waiting for the external provisioner `disk.csi.example.com` to create the volume. The driver's controller Pod `csi-disk-controller-0` in `kube-system` runs the containers `csi-provisioner`, `csi-attacher`, `csi-resizer` and `disk-plugin`.

**Where should you look first?**

- **A.** `kubectl -n kube-system logs csi-disk-controller-0 -c csi-provisioner`, the sidecar that watches claims and calls `CreateVolume`
- **B.** `kubectl -n kube-system logs csi-disk-controller-0 -c csi-attacher`, the sidecar that provisions a new volume for every claim
- **C.** `kubectl get volumeattachments`, because a claim cannot bind until its VolumeAttachment object reports `attached: true`
- **D.** `journalctl -u kubelet` on a worker node, because the kubelet provisions new volumes through the CSI node plugin

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which component turns a claim into a volume? The **external-provisioner** sidecar (`csi-provisioner`): it watches claims whose class names its driver, calls the driver's `CreateVolume`, and creates the PV. Bad class parameters, cloud quota errors and permission problems appear in its log.

```bash
kubectl -n kube-system logs csi-disk-controller-0 -c csi-provisioner --tail=50
```
The other sidecars act later: `csi-attacher` handles VolumeAttachment objects after a Pod is scheduled, and `csi-resizer` handles expansions.

#### Distractor Analysis
- **Why B is incorrect**: `csi-attacher` attaches existing volumes to nodes after scheduling; it never creates volumes.
- **Why C is incorrect**: VolumeAttachments appear only after the claim is bound and a Pod is scheduled; a `Pending` claim has nothing to attach.
- **Why D is incorrect**: The kubelet mounts volumes that already exist; provisioning happens in the controller-side sidecar.
</details>

---

### Question 7: Taking a CSI snapshot

The snapshot CRDs and the snapshot controller are installed, and VolumeSnapshotClass `csi-snap` exists for driver `disk.csi.example.com`. Before an upgrade you must take a point-in-time snapshot of PVC `pg-data` in namespace `db`.

**Which object do you create?**

- **A.** `kind: VolumeSnapshotContent` in `db`, with `source.persistentVolumeClaimName: pg-data` and `volumeSnapshotClassName: csi-snap`
- **B.** `kind: VolumeSnapshotClass` named `pg-data-snap`, with `driver: disk.csi.example.com` and `deletionPolicy: Retain`
- **C.** `kind: VolumeSnapshot` in `kube-system`, with `source.persistentVolumeClaimName: db/pg-data` and class `csi-snap`
- **D.** `kind: VolumeSnapshot` in `db`, with `source.persistentVolumeClaimName: pg-data` and `volumeSnapshotClassName: csi-snap`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which object is the user's request for a snapshot? A namespaced **VolumeSnapshot** in the same namespace as the claim; the snapshot controller then creates the cluster-scoped VolumeSnapshotContent that represents the real snapshot.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: pg-data-pre-upgrade
  namespace: db
spec:
  volumeSnapshotClassName: csi-snap
  source:
    persistentVolumeClaimName: pg-data
```

```bash
kubectl -n db get volumesnapshot pg-data-pre-upgrade -o jsonpath='{.status.readyToUse}'   # true
```

#### Distractor Analysis
- **Why A is incorrect**: VolumeSnapshotContent is cluster-scoped and is created by the controller (or pre-created for an existing snapshot); it does not take a claim as its source.
- **Why B is incorrect**: A VolumeSnapshotClass only describes how snapshots are taken; creating one snapshots nothing.
- **Why C is incorrect**: The snapshot must live in the claim's namespace, and `persistentVolumeClaimName` takes a plain name, not `namespace/name`.
</details>

---

### Question 8: Restoring a snapshot into a new claim

VolumeSnapshot `pg-data-pre-upgrade` in namespace `db` reports `readyToUse: true` and `restoreSize: 50Gi`. You must create PVC `pg-data-restored` in `db` from it, using class `csi-ssd` (the same CSI driver).

**Which `spec` fragment restores the data?**

- **A.** `dataSource: {kind: PersistentVolumeClaim, name: pg-data-pre-upgrade}` with a `50Gi` request
- **B.** `dataSource: {apiGroup: snapshot.storage.k8s.io, kind: VolumeSnapshot, name: pg-data-pre-upgrade}` with a `50Gi` request
- **C.** `dataSource: {apiGroup: snapshot.storage.k8s.io, kind: VolumeSnapshot, name: pg-data-pre-upgrade}` with a `20Gi` request
- **D.** `volumeName: pg-data-pre-upgrade` with a `50Gi` request, so that the claim binds to the snapshot directly

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does a snapshot become a volume? Through a new claim whose `dataSource` names the VolumeSnapshot — including `apiGroup`, because it is not a core kind — with a request of at least `restoreSize`.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pg-data-restored
  namespace: db
spec:
  storageClassName: csi-ssd
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: pg-data-pre-upgrade
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
```

#### Distractor Analysis
- **Why A is incorrect**: A `PersistentVolumeClaim` data source clones an existing claim; no claim has that name, so nothing is restored.
- **Why C is incorrect**: A request smaller than the snapshot's `restoreSize` makes provisioning fail, so the claim never binds.
- **Why D is incorrect**: `volumeName` binds to an existing PV; a snapshot is not a PV.
</details>

---

### Question 9: Local NVMe disks as PersistentVolumes

Each of three worker nodes has a fast NVMe disk mounted at `/mnt/nvme0`. You must expose these disks as PersistentVolumes so that a Pod using a claim is scheduled onto the node holding its disk, and the claim binds only once that Pod is scheduled. No dynamic provisioner exists for these disks.

**Which StorageClass and PV design is correct?**

- **A.** Class with `provisioner: kubernetes.io/no-provisioner` and `WaitForFirstConsumer`; per-node `local` PVs with `nodeAffinity` on hostname
- **B.** Class with `provisioner: kubernetes.io/no-provisioner` and `Immediate` binding; per-node `local` PVs with `nodeAffinity` on hostname
- **C.** Class with `provisioner: kubernetes.io/no-provisioner` and `WaitForFirstConsumer`; per-node `local` PVs without any `nodeAffinity`
- **D.** Class with `provisioner: kubernetes.io/no-provisioner` and `WaitForFirstConsumer`; a single `hostPath` PV for `/mnt/nvme0` shared by all nodes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does the scheduler learn where a local disk lives? From the PV's required `nodeAffinity`, which is mandatory for `local` volumes. `WaitForFirstConsumer` delays binding until the Pod is scheduled, so the scheduler weighs the Pod's own constraints together with the nodes that still have a free local PV. With `no-provisioner`, you create one PV per node by hand.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-nvme
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nvme-worker-1
spec:
  capacity:
    storage: 900Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-nvme
  local:
    path: /mnt/nvme0
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker-1
```

#### Distractor Analysis
- **Why B is incorrect**: Immediate binding picks a PV before the Pod is scheduled, which can tie the claim to a node that fails the Pod's other constraints and leave the Pod unschedulable.
- **Why C is incorrect**: The API server rejects a `local` PV without `nodeAffinity`; the scheduler would otherwise not know where the disk is.
- **Why D is incorrect**: One PV binds to only one claim, and a hostPath PV has no node affinity, so Pods can land on nodes where their data is not.
</details>

---

### Question 10: Retaining disks for one team only

Volumes provisioned from `csi-ssd` (`reclaimPolicy: Delete`) are destroyed whenever their claim is deleted. Compliance now requires that every disk created for the `finance` team's new claims survives claim deletion, while other teams keep the current behavior. Existing finance volumes are already handled.

**What should you configure?**

- **A.** Patch `csi-ssd` to `reclaimPolicy: Retain`, which then applies only to the volumes it provisions from now on
- **B.** Add the annotation `volume.kubernetes.io/reclaim-policy: Retain` to every new finance PVC before it binds
- **C.** Create class `csi-ssd-retain` (same provisioner and parameters, `reclaimPolicy: Retain`) for finance claims
- **D.** Set `persistentVolumeReclaimPolicy: Retain` in each finance PVC's spec, which the provisioner copies to the PV

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does a dynamically provisioned PV get its reclaim policy? From its StorageClass, at creation time. A class's `reclaimPolicy` is immutable and applies to every claim of that class, so a separate class is the per-team switch.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-ssd-retain
provisioner: disk.csi.example.com
parameters:
  type: ssd
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```
Retained PVs keep consuming storage after their claims are deleted, so someone must clean them up deliberately.

#### Distractor Analysis
- **Why A is incorrect**: The API server rejects updates to a class's `reclaimPolicy` — and the change would affect every team anyway.
- **Why B is incorrect**: No such annotation exists; the provisioner ignores it and applies the class's `Delete` policy.
- **Why D is incorrect**: Claims have no reclaim-policy field; only PVs and StorageClasses carry it.
</details>

---
