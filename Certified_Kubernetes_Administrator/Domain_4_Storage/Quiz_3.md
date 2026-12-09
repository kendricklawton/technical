# Domain 4 — Quiz 3: StatefulSet Storage, Mount Permissions & Storage Troubleshooting

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 10% (Storage)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Cleaning up claims on scale-down

StatefulSet `kafka` in namespace `stream` has a `volumeClaimTemplates` entry named `data`. Operators want two behaviors: when the StatefulSet is scaled down, the claims of the removed replicas are deleted automatically; when the StatefulSet itself is deleted, all claims must remain.

**Which StatefulSet setting implements this?**

- **A.** `persistentVolumeClaimRetentionPolicy: {whenDeleted: Delete, whenScaled: Retain}`
- **B.** `persistentVolumeClaimRetentionPolicy: {whenDeleted: Retain, whenScaled: Delete}`
- **C.** `reclaimPolicy: Delete` on the StorageClass used by the `data` template, with the StatefulSet unchanged
- **D.** The default policy, because a StatefulSet already deletes the claims of replicas that it removes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which field covers which event? `whenScaled` applies to replicas removed by a scale-down; `whenDeleted` applies when the StatefulSet object is deleted. Both default to `Retain`, so you only need to switch `whenScaled`.

```bash
kubectl -n stream patch statefulset kafka -p '{"spec":{"persistentVolumeClaimRetentionPolicy":{"whenDeleted":"Retain","whenScaled":"Delete"}}}'
kubectl -n stream scale statefulset kafka --replicas=2
kubectl -n stream get pvc   # data-kafka-2 and higher ordinals are removed
```

#### Distractor Analysis
- **Why A is incorrect**: It is reversed: scale-down would keep the claims, and deleting the StatefulSet would delete them all.
- **Why C is incorrect**: A class's reclaim policy decides what happens to the disk *after* a claim is deleted; it never deletes claims.
- **Why D is incorrect**: With the default (`Retain` for both), a StatefulSet never deletes its claims — neither on scale-down nor on deletion.
</details>

---

### Question 2: Seeding a new replica's volume

StatefulSet `web` in namespace `shop` has a `volumeClaimTemplates` entry named `content` (class `csi-ssd`, 10Gi, `ReadWriteOnce`) and runs replicas `web-0` and `web-1`. Before scaling to three replicas, you must make `web-2` start with data restored from VolumeSnapshot `content-seed`, by creating its claim from the snapshot in advance.

**Which name must the pre-created PVC have?**

- **A.** `web-2-content`, built as the Pod name followed by the template name
- **B.** `content-2`, built as the template name followed by the new Pod's ordinal
- **C.** `web-content-2`, built as the StatefulSet name, template name and ordinal
- **D.** `content-web-2`, built as the template name followed by the Pod name `web-2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does the StatefulSet controller find a replica's claim? By name: `<template>-<statefulset>-<ordinal>`. If a claim with that name already exists, the controller uses it instead of creating one from the template — so a claim restored under that name gives `web-2` the seeded data.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: content-web-2
  namespace: shop
spec:
  storageClassName: csi-ssd
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: content-seed
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```
Then run `kubectl -n shop scale statefulset web --replicas=3`.

#### Distractor Analysis
- **Why A is incorrect**: The controller looks for `content-web-2`; a claim named `web-2-content` is ignored and an empty claim is created.
- **Why B is incorrect**: Without the StatefulSet name the claim does not match, so the controller creates a fresh, empty `content-web-2`.
- **Why C is incorrect**: The parts are in the wrong order; the controller again creates its own empty claim.
</details>

---

### Question 3: Permission denied on a new volume

Pod `reports` runs its container as UID 1000 (`runAsUser: 1000`, `runAsNonRoot: true`). Its CSI volume, mounted at `/data`, is a freshly formatted ext4 filesystem whose root directory is owned by `root:root` with mode 0755. The application fails with `open /data/report.db: permission denied`. The container must keep running as a non-root user.

**Which Pod change fixes this?**

- **A.** Add `runAsGroup: 0` to the container's `securityContext`, so the process joins the root group that owns `/data`
- **B.** Add an init container running as UID 1000 that runs `chmod 0777 /data` before the application starts
- **C.** Add `fsGroup: 2000` to the Pod's `securityContext`, so the kubelet makes the volume group-writable for GID 2000
- **D.** Set `readOnly: false` explicitly on the `/data` volume mount, so that the kubelet mounts the volume read-write

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `fsGroup` do for volumes that support ownership management? Before the containers start, the kubelet changes the volume's group to the `fsGroup`, adds group write permission and sets the setgid bit on directories; every container process also gets GID 2000 as a supplementary group.

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsNonRoot: true
    fsGroup: 2000
```

```bash
kubectl exec reports -- ls -ld /data   # group 2000 with the setgid bit (drwxrwsr-x)
```

#### Distractor Analysis
- **Why A is incorrect**: On a 0755 directory the group has only read and execute permission, so writes still fail.
- **Why B is incorrect**: UID 1000 does not own `/data`, so its `chmod` fails with `Operation not permitted`.
- **Why D is incorrect**: Volume mounts are read-write by default; the failure comes from file ownership, not from the mount mode.
</details>

---

### Question 4: Slow restarts on a huge volume

Pod `archive` uses `fsGroup: 2000` with a 2Ti volume that the application writes to; it holds about 40 million files, all already owned by GID 2000. Every restart now spends over 20 minutes in `ContainerCreating`, and the kubelet log shows the volume's ownership being changed recursively. Permissions must stay correct for new volumes.

**Which change shortens the restart?**

- **A.** Set `fsGroupChangePolicy: OnRootMismatch` in the Pod's `securityContext`, keeping `fsGroup: 2000`
- **B.** Remove `fsGroup` and add an init container that runs `chown -R :2000 /data` on every start
- **C.** Set `fsGroupChangePolicy: Always` in the Pod's `securityContext`, so that ownership is cached
- **D.** Mount the volume with `readOnly: true`, so that the kubelet skips the ownership change on every start

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why does each restart walk 40 million files? The default policy, `Always`, changes ownership recursively on every mount. `OnRootMismatch` checks only the volume's root directory: if its owner and permissions already match, the walk is skipped, while a new, empty volume still gets fixed.

```yaml
spec:
  securityContext:
    fsGroup: 2000
    fsGroupChangePolicy: OnRootMismatch
```

#### Distractor Analysis
- **Why B is incorrect**: A recursive `chown` in an init container walks the same 40 million files — the delay just moves — and it needs root or `CAP_CHOWN`.
- **Why C is incorrect**: `Always` is the current default behavior that causes the slow walk; nothing is cached.
- **Why D is incorrect**: The application writes to the volume, so a read-only mount breaks it.
</details>

---

### Question 5: A node that died with a volume attached

Node `worker-3` lost power and will not return for hours; `kubectl get node worker-3` shows `NotReady`, and you have confirmed that the machine is off. The StatefulSet Pod `pg-0` that ran there has been `Terminating` for 20 minutes, no replacement has been created, and `kubectl get volumeattachment` still shows its `ReadWriteOnce` CSI volume attached to `worker-3`. The volume must be detached without waiting for any timeout.

**What is the supported way to move `pg-0` and its volume to a healthy node?**

- **A.** Run `kubectl delete pod pg-0 --grace-period=0 --force`, which also detaches the volume from `worker-3` at once
- **B.** Run `kubectl drain worker-3 --ignore-daemonsets --delete-emptydir-data`, so that `pg-0` is evicted elsewhere
- **C.** Delete the VolumeAttachment for the volume, then restart the CSI controller so that it attaches the volume elsewhere
- **D.** Taint the node: `kubectl taint nodes worker-3 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why is `pg-0` stuck? Only the kubelet on `worker-3` can confirm that the Pod has stopped, and that kubelet is gone; the StatefulSet will never run two `pg-0` Pods, and the volume stays attached. The `out-of-service` taint (non-graceful node shutdown) declares the node really down: Pods without a matching toleration are force-deleted and their volumes are detached immediately.

```bash
kubectl taint nodes worker-3 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
kubectl get pod pg-0 -o wide -w
# once worker-3 has been repaired and rejoins:
kubectl taint nodes worker-3 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-
```

#### Distractor Analysis
- **Why A is incorrect**: Force deletion removes only the API object; the VolumeAttachment to `worker-3` remains, so the new `pg-0` hangs in `ContainerCreating` until a detach timeout.
- **Why B is incorrect**: Drain uses evictions that the unreachable kubelet can never complete, so `pg-0` stays `Terminating`.
- **Why C is incorrect**: The old `pg-0` still exists, so no replacement is created, and the attach-detach controller restores the attachment that the old Pod still claims.
</details>

---

### Question 6: A claim stuck in Terminating

You ran `kubectl -n ci delete pvc build-cache`, and the claim has shown `Terminating` for an hour. `kubectl -n ci get pvc build-cache -o jsonpath='{.metadata.finalizers}'` prints `["kubernetes.io/pvc-protection"]`, and Pod `builder-7d9f` in `ci` still mounts the claim.

**What is the correct way to complete the deletion?**

- **A.** Remove the `kubernetes.io/pvc-protection` finalizer with `kubectl patch`, so that the claim is deleted at once
- **B.** Delete Pod `builder-7d9f` (or scale its controller to 0); the protection controller then drops the finalizer
- **C.** Delete the bound PV first, so that the claim loses its volume and the protection finalizer is released automatically
- **D.** Run `kubectl -n ci delete pvc build-cache --grace-period=0 --force`, which bypasses finalizers on stuck objects

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does the claim wait? The `pvc-protection` finalizer keeps a claim alive while any Pod uses it, so storage is never pulled from under a running workload. Once no Pod references the claim, the controller removes the finalizer and the deletion completes.

```bash
kubectl -n ci describe pvc build-cache | grep 'Used By'   # builder-7d9f
kubectl -n ci delete pod builder-7d9f
kubectl -n ci get pvc build-cache   # NotFound shortly afterwards
```

#### Distractor Analysis
- **Why A is incorrect**: Stripping the finalizer deletes the claim under a running Pod; with a `Delete` policy the disk can be destroyed while still in use.
- **Why C is incorrect**: The PV carries its own `pv-protection` finalizer and waits for the claim, so nothing changes.
- **Why D is incorrect**: `--force --grace-period=0` only changes how Pods terminate; finalizers still block the claim's deletion.
</details>

---

### Question 7: Per-Pod scratch volumes for a Deployment

Each replica of Deployment `transcoder` needs its own 50Gi scratch volume from StorageClass `csi-ssd` (for speed and snapshot support), created automatically with the Pod and deleted with it. An `emptyDir` is not allowed because node root disks are small.

**Which volume source should the Pod template use?**

- **A.** `persistentVolumeClaim: {claimName: transcoder-scratch}`, one PVC created in advance for the Deployment
- **B.** `volumeClaimTemplates` with a 50Gi request from `csi-ssd`, added under the Deployment's own `spec`
- **C.** `ephemeral.volumeClaimTemplate` with a 50Gi `ReadWriteOnce` request from class `csi-ssd` in the Pod template
- **D.** `emptyDir: {medium: csi-ssd, sizeLimit: 50Gi}`, which places the scratch directory on the CSI class

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which volume type creates one claim per Pod and ties its lifetime to the Pod? A **generic ephemeral volume**: the ephemeral volume controller creates a claim named `<pod>-<volume>` owned by the Pod, so it is garbage-collected together with the Pod.

```yaml
volumes:
- name: scratch
  ephemeral:
    volumeClaimTemplate:
      spec:
        accessModes:
        - ReadWriteOnce
        storageClassName: csi-ssd
        resources:
          requests:
            storage: 50Gi
```

#### Distractor Analysis
- **Why A is incorrect**: One claim is shared by every replica; replicas on other nodes cannot attach an RWO volume, and the claim outlives the Pods.
- **Why B is incorrect**: `volumeClaimTemplates` exists only on StatefulSets, and those claims are kept after their Pods by default.
- **Why D is incorrect**: `emptyDir.medium` accepts only the default (node disk), `Memory` or huge pages; it cannot name a StorageClass.
</details>

---

### Question 8: Volume node affinity conflict after maintenance

After a maintenance window, StatefulSet Pod `pg-0` is `Pending` with the event `0/4 nodes are available: 1 node(s) were unschedulable, 3 node(s) had volume node affinity conflict.` Its bound PV `pvc-77aa` requires `topology.kubernetes.io/zone=eu-1c`, and `kubectl get nodes -L topology.kubernetes.io/zone` shows that the only `eu-1c` node, `worker-5`, is `Ready,SchedulingDisabled`. Maintenance on `worker-5` is finished, and the workload's manifests must not change.

**What is the most direct fix?**

- **A.** Run `kubectl uncordon worker-5`, so that the only node in the volume's zone accepts new Pods again
- **B.** Delete PVC `data-pg-0`, so that the StatefulSet provisions a new volume in a zone that has capacity
- **C.** Edit the PV's `nodeAffinity` to allow every zone, so that the Pod can run on any of the other nodes
- **D.** Add a toleration for `node.kubernetes.io/unschedulable` to the StatefulSet's Pod template

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does each part of the event say? Three nodes are in the wrong zone for the PV; the fourth, `worker-5`, is the only node in `eu-1c` and is still cordoned from the maintenance. Uncordoning it lets the scheduler place `pg-0` next to its disk.

```bash
kubectl get pv pvc-77aa -o jsonpath='{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions}'
kubectl uncordon worker-5
kubectl get pod pg-0 -o wide
```

#### Distractor Analysis
- **Why B is incorrect**: Deleting the claim discards the database's data, and the StatefulSet would start with an empty volume.
- **Why C is incorrect**: The disk physically lives in `eu-1c`; nodes in other zones cannot attach it, so the Pod would hang in `ContainerCreating`.
- **Why D is incorrect**: It changes the workload's manifest, which is forbidden, and leaves the node cordoned for every other workload.
</details>

---

### Question 9: NFS mounts failing on a new worker

Pods using an NFS-backed PV (`nfs.server: 10.0.0.20`) start fine on the existing workers but stay in `ContainerCreating` on a newly added Ubuntu 24.04 worker. `kubectl describe pod` shows:

```text
MountVolume.SetUp failed for volume "shared" : mount failed: exit status 32
Output: mount: /var/lib/kubelet/pods/3f2a/volumes/kubernetes.io~nfs/shared: bad option; for several filesystems (e.g. nfs, cifs) you might need a /sbin/mount.<type> helper program.
```

**What fixes the new worker?**

- **A.** Open TCP 2049 from the new worker to `10.0.0.20` in the VPC firewall, so that the NFS server becomes reachable
- **B.** Install the `nfs-common` package on the new worker, so that the kubelet's mount call finds `mount.nfs`
- **C.** Add `mountOptions: [nfsvers=4.1]` to the PV, so the mount uses a protocol version the node supports
- **D.** Load the `nfs` kernel module with `modprobe nfs` on the new worker, then restart the kubelet

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What is `mount` actually complaining about? It has no `/sbin/mount.nfs` helper — the NFS client utilities are missing. NFS volumes are mounted by the node's own tools, so every worker needs them.

```bash
sudo apt-get update && sudo apt-get install -y nfs-common
ls -l /sbin/mount.nfs
```
The kubelet retries the mount on its own; no restart is needed.

#### Distractor Analysis
- **Why A is incorrect**: A blocked port shows up as a timeout, not a missing-helper error; the mount never reached the network.
- **Why C is incorrect**: Mount options are passed to the helper, which does not exist, so every version fails the same way.
- **Why D is incorrect**: The kernel module loads on demand; the missing piece is the user-space helper `mount.nfs`.
</details>

---

### Question 10: Evicted for local storage

Pod `etl-5c7b` was evicted with the message `Pod ephemeral local storage usage exceeds the total limit of containers 2Gi.` Its single container writes about 6Gi of intermediate files to `/tmp` in its own filesystem during each run, and the files are not needed afterwards. Node disks have plenty of free space, and the team wants to keep a hard per-Pod bound on node disk use.

**Which change stops the evictions while keeping a per-Pod limit?**

- **A.** Remove `resources.limits.ephemeral-storage` from the container, so the kubelet stops measuring the Pod's disk use
- **B.** Mount an `emptyDir: {sizeLimit: 8Gi}` at `/tmp`, so that those files stop counting toward the containers' limit
- **C.** Set `resources.requests.ephemeral-storage: 8Gi` and keep the 2Gi limit, so the scheduler reserves enough disk
- **D.** Raise `resources.limits.ephemeral-storage` to 8Gi (with a matching request), keeping a bound above the 6Gi peak

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which check evicted the Pod? Not node pressure, but the per-Pod check: the kubelet adds up each container's writable layer and logs plus the Pod's disk-backed `emptyDir` volumes, and evicts the Pod when that total exceeds the sum of its containers' `ephemeral-storage` limits. A run needs about 6Gi, so the limit must be higher.

```yaml
resources:
  requests:
    ephemeral-storage: 8Gi
  limits:
    ephemeral-storage: 8Gi
```

#### Distractor Analysis
- **Why A is incorrect**: Without a limit the Pod's disk use is unbounded, which the team explicitly wants to avoid.
- **Why B is incorrect**: Disk-backed `emptyDir` usage counts toward the Pod's total, so the Pod is still evicted at 2Gi.
- **Why C is incorrect**: A request larger than the limit fails validation, so the API server rejects the Pod.
</details>

---
