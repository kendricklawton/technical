# Domain 4 — Quiz 1: Volumes, PersistentVolumes, Claims & Access Modes

**Exam:** Certified Kubernetes Administrator (CKA) — Kubernetes v1.37
**Domain weight:** 10% (Storage)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: One writer in the whole cluster

A license server keeps its lock database on a new 1Gi volume from StorageClass `csi-ssd` (a CSI driver). During a drain test, a replacement Pod landed on the same node and mounted the existing `ReadWriteOnce` claim while the old Pod was still running, corrupting the lock file. Kubernetes itself must refuse to start any second Pod that uses the volume, however that Pod is created.

**How should the new PVC's access modes be defined?**

- **A.** `accessModes: [ReadWriteOnce]`, plus changing the Deployment's update strategy to `Recreate`
- **B.** `accessModes: [ReadOnlyMany]`, with the license server's volume mount set to `readOnly: true`
- **C.** `accessModes: [ReadWriteOnce, ReadWriteOncePod]`, so that the claim offers both access modes
- **D.** `accessModes: [ReadWriteOncePod]`, which CSI-backed classes such as `csi-ssd` support

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does `ReadWriteOnce` actually limit? The **node**: any number of Pods on the node where the volume is attached may mount it. `ReadWriteOncePod` (a stable access mode for CSI volumes) limits the claim to a single Pod across the cluster; a second Pod that uses it stays `Pending` with a scheduling event about the `ReadWriteOncePod` claim already in use.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: license-db
spec:
  accessModes:
  - ReadWriteOncePod
  storageClassName: csi-ssd
  resources:
    requests:
      storage: 1Gi
```

#### Distractor Analysis
- **Why A is incorrect**: `Recreate` avoids overlap only during rollouts; any other Pod on that node — a debug Pod, a second replica — can still mount an RWO volume.
- **Why B is incorrect**: A lock database must be written; read-only access breaks the application.
- **Why C is incorrect**: The API server rejects `ReadWriteOncePod` combined with any other access mode.
</details>

---

### Question 2: Keeping a dynamically provisioned disk

PVC `ledger-data` in namespace `fin` was dynamically provisioned from StorageClass `csi-ssd` (`reclaimPolicy: Delete`) and is bound to PV `pvc-6f1c2a9e`. The team will delete and recreate the namespace next week and must keep this disk and its data. Other volumes from `csi-ssd` must keep their current behavior.

**Which command protects this disk?**

- **A.** `kubectl patch storageclass csi-ssd -p '{"reclaimPolicy":"Retain"}'`
- **B.** `kubectl patch pv pvc-6f1c2a9e -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`
- **C.** `kubectl -n fin patch pvc ledger-data -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`
- **D.** `kubectl patch pv pvc-6f1c2a9e -p '{"spec":{"persistentVolumeReclaimPolicy":"Recycle"}}'`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where does the reclaim policy live once a volume exists? On the **PV**: dynamic provisioning copies the class's `reclaimPolicy` into `spec.persistentVolumeReclaimPolicy`, and that PV field can be changed at any time. With `Retain`, deleting the claim (or the namespace) leaves the PV `Released` and the disk untouched.

```bash
kubectl get pv pvc-6f1c2a9e -o jsonpath='{.spec.persistentVolumeReclaimPolicy}'   # Retain
```

#### Distractor Analysis
- **Why A is incorrect**: A StorageClass's `reclaimPolicy` cannot be updated, and a class only stamps its policy onto PVs it provisions later.
- **Why C is incorrect**: Claims have no reclaim-policy field; the setting exists only on the PV (and as a default on the StorageClass).
- **Why D is incorrect**: `Recycle` is deprecated, works only for NFS and hostPath, and scrubs the data on release instead of keeping it.
</details>

---

### Question 3: Reusing a Released volume

PV `pv-ledger` (10Gi, `ReadWriteOnce`, `persistentVolumeReclaimPolicy: Retain`, no StorageClass) was bound to PVC `ledger/data`, which has been deleted. `kubectl get pv pv-ledger` now shows `STATUS Released` and `CLAIM ledger/data`. The cluster has no default StorageClass. A new claim, `ledger/data-v2`, must bind to this exact PV and see the existing files.

**Which procedure achieves this?**

- **A.** Remove `spec.claimRef` from the PV with a JSON patch, then create `data-v2` with `volumeName: pv-ledger`
- **B.** Create `data-v2` with `volumeName: pv-ledger`, because the binder re-binds Released PVs that a claim names
- **C.** Recreate a claim named `data` in `ledger`, because the binder matches the name stored in the PV's `claimRef`
- **D.** Change the PV's reclaim policy to `Delete` and back to `Retain`, which resets the PV's phase to `Available`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why does a Released PV refuse new claims? Its `claimRef` still holds the deleted claim's namespace, name **and UID**, so the binder treats the PV as reserved. Removing `claimRef` returns it to `Available` with the data untouched; the new claim then pre-binds by name.

```bash
kubectl patch pv pv-ledger --type=json -p='[{"op":"remove","path":"/spec/claimRef"}]'
kubectl get pv pv-ledger -o jsonpath='{.status.phase}'   # Available
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-v2
  namespace: ledger
spec:
  volumeName: pv-ledger
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

#### Distractor Analysis
- **Why B is incorrect**: The PV's `claimRef` still points to the old claim, so `data-v2` stays `Pending` despite naming the PV.
- **Why C is incorrect**: `claimRef` also stores the deleted claim's UID; a new claim with the same name has a new UID and is not accepted.
- **Why D is incorrect**: Setting `Delete` on a Released PV makes the controller try to delete the volume — and the storage behind it, where the plugin supports deletion; the phase never returns to `Available`.
</details>

---

### Question 4: Fast, bounded scratch space

A rendering Pod needs a 256Mi scratch area for temporary tiles. Disk I/O on the nodes is slow, the data must disappear when the Pod is deleted, and the scratch area must never be able to grow beyond 256Mi. The container has `resources.limits.memory: 1Gi`.

**Which volume definition meets these requirements?**

- **A.** `hostPath: {path: /dev/shm/render, type: DirectoryOrCreate}`, mounted at `/scratch` in the container
- **B.** `emptyDir: {sizeLimit: 256Mi}` mounted at `/scratch`, which keeps the files in node memory
- **C.** `emptyDir: {medium: Memory, sizeLimit: 256Mi}`, mounted at `/scratch` in the container
- **D.** A generic ephemeral volume from StorageClass `csi-ssd` requesting `256Mi`, mounted at `/scratch`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What backs an `emptyDir`? By default the node's disk; with `medium: Memory` the kubelet mounts a **tmpfs** sized to `sizeLimit`, so writes beyond 256Mi fail immediately and the contents vanish with the Pod. Files in that tmpfs count toward the container's memory limit (1Gi here), so size the limit to cover both.

```yaml
volumes:
- name: scratch
  emptyDir:
    medium: Memory
    sizeLimit: 256Mi
```

#### Distractor Analysis
- **Why A is incorrect**: The host's `/dev/shm` is shared by all Pods and host processes, has no per-Pod limit, and the files survive Pod deletion.
- **Why B is incorrect**: Without `medium: Memory` the emptyDir lives on the slow disk, and `sizeLimit` there only triggers eviction after the kubelet notices the overrun.
- **Why D is incorrect**: That volume is provisioned on the CSI disk — exactly the slow I/O path the requirement avoids — even though it is deleted with the Pod.
</details>

---

### Question 5: Binding to a pre-created PV

An administrator pre-created PV `pv-archive` (500Gi, `ReadWriteOnce`, no `storageClassName`). The cluster also has a default StorageClass, `csi-ssd`. PVC `archive` must bind to `pv-archive` and must not trigger dynamic provisioning.

**Which PVC setting ensures that?**

- **A.** Leave `storageClassName` out of the PVC, because a claim without a class binds only to PVs without one
- **B.** Set `storageClassName: ""` in the PVC, so no default class is applied and only class-less PVs can match
- **C.** Set `storageClassName: csi-ssd` with `volumeName: pv-archive`, so that the claim names the PV explicitly
- **D.** Set `volumeName: pv-archive` and leave `storageClassName` out, so pre-binding overrides class matching

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What happens to a claim with no `storageClassName` when a default class exists? The `DefaultStorageClass` admission plugin fills in `csi-ssd`, and a new volume is provisioned. An explicit empty string means "no class": the claim can bind only to PVs without a class. Adding `volumeName` pins the exact PV.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: archive
spec:
  storageClassName: ""
  volumeName: pv-archive
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Gi
```

#### Distractor Analysis
- **Why A is incorrect**: Admission injects the default class `csi-ssd`, so dynamic provisioning creates a new volume instead.
- **Why C is incorrect**: Binding still requires the PV's class to equal the claim's; `pv-archive` has no class, so the claim stays `Pending`.
- **Why D is incorrect**: Admission injects `csi-ssd` before the binder sees the claim, so the named PV fails the class check and the claim stays `Pending`.
</details>

---

### Question 6: A hostPath that does not exist yet

DaemonSet `log-shipper` mounts the node directory `/var/log/app` with `hostPath: {path: /var/log/app, type: Directory}`. On newly added nodes, where nothing has created that directory yet, the shipper Pods stay in `ContainerCreating` with the event `hostPath type check failed: /var/log/app is not a directory`. The shipper must start on every node and read the files that node services write to that directory later.

**Which change fixes this?**

- **A.** Add an init container that runs `mkdir -p /var/log/app` and mounts the same hostPath volume before the shipper starts
- **B.** Replace the hostPath volume with `emptyDir: {}`, mounted at `/var/log/app` inside the shipper container
- **C.** Change the volume type to `FileOrCreate`, so that the kubelet creates the missing path on the node
- **D.** Change the volume type to `DirectoryOrCreate`, so that the kubelet creates the missing directory on the node

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
When is the hostPath type checked? During volume setup — before any container, including init containers, starts. `DirectoryOrCreate` creates an empty directory (mode 0755) when the path is missing and otherwise mounts the existing one.

```yaml
volumes:
- name: applogs
  hostPath:
    path: /var/log/app
    type: DirectoryOrCreate
```

#### Distractor Analysis
- **Why A is incorrect**: The type check fails during volume setup, so the Pod never reaches its init container.
- **Why B is incorrect**: An emptyDir is a fresh per-Pod directory; the shipper would never see the files that node services write to `/var/log/app`.
- **Why C is incorrect**: `FileOrCreate` creates an empty *file* at that path, which node services then cannot use as a directory.
</details>

---

### Question 7: An audience-bound token next to a CA bundle

A Pod running as ServiceAccount `reporter` must authenticate to an external Vault server that accepts only tokens with audience `vault` and a lifetime of one hour, rotated automatically. The token file and the Vault CA bundle (key `ca.crt` of ConfigMap `vault-ca`) must appear together in `/var/run/secrets/vault`.

**Which volume provides this?**

- **A.** A `projected` volume with sources `serviceAccountToken` (audience `vault`, `expirationSeconds: 3600`, path `token`) and `configMap` `vault-ca`
- **B.** A Secret of type `kubernetes.io/service-account-token` for `reporter`, mounted next to ConfigMap `vault-ca` by `subPath`
- **C.** The default token mounted through `automountServiceAccountToken: true`, plus `vault-ca` mounted as a separate volume
- **D.** The output of `kubectl create token reporter --audience=vault --duration=1h`, stored in a Secret and mounted with `vault-ca`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Who can issue audience-bound, expiring tokens and rotate them? The kubelet, through the TokenRequest API, for `serviceAccountToken` projections: it refreshes the file once 80% of the TTL has passed. A projected volume merges that token and the ConfigMap key into one directory.

```yaml
volumes:
- name: vault
  projected:
    sources:
    - serviceAccountToken:
        audience: vault
        expirationSeconds: 3600
        path: token
    - configMap:
        name: vault-ca
        items:
        - key: ca.crt
          path: ca.crt
```
Mount the `vault` volume at `/var/run/secrets/vault`.

#### Distractor Analysis
- **Why B is incorrect**: Legacy token Secrets hold non-expiring tokens for the API server's audience, and `subPath` mounts never receive updates.
- **Why C is incorrect**: The default token is issued for the API server's audience and lives in `/var/run/secrets/kubernetes.io/serviceaccount`, not next to the CA bundle.
- **Why D is incorrect**: A token created once is never refreshed; it stops working after one hour.
</details>

---

### Question 8: A claim that never binds

PVC `reports` in namespace `bi` has been `Pending` for an hour with the event `no persistent volumes available for this claim and no storage class is set`. The only candidate PV, `pv-reports`, is `Available`:

```text
PV  pv-reports : capacity 20Gi, accessModes [ReadWriteOnce], storageClassName "", backed by an iSCSI LUN
PVC reports    : request 10Gi,  accessModes [ReadWriteMany], storageClassName ""
```

Only one Pod will ever use the volume.

**What makes the claim bind correctly?**

- **A.** Raise the PVC's request to exactly `20Gi`, because a PV only binds to claims that request its full capacity
- **B.** Add `ReadWriteMany` to the PV's `accessModes`, so that the PV advertises the mode the claim requests
- **C.** Recreate the PVC with `accessModes: [ReadWriteOnce]`, because a PV binds only to claims whose modes it offers
- **D.** Set `storageClassName: standard` on both the PV and the PVC, because claims without a class are never bound

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which properties must match for static binding? The PV must offer **every access mode** the claim requests, provide **at least** the requested capacity, and carry the **same class** (here both empty). 20Gi ≥ 10Gi is fine; RWX versus RWO is the mismatch. Access modes of an existing claim are immutable, so recreate it.

```bash
kubectl -n bi get pvc reports -o yaml > reports.yaml
kubectl -n bi delete pvc reports
# in reports.yaml set accessModes to [ReadWriteOnce] and drop status, uid and resourceVersion
kubectl -n bi apply -f reports.yaml
kubectl -n bi get pvc reports   # Bound to pv-reports, capacity 20Gi
```

#### Distractor Analysis
- **Why A is incorrect**: Claims bind to any PV with at least the requested capacity; 20Gi already satisfies 10Gi.
- **Why B is incorrect**: A PV's access modes describe what the storage can do; an iSCSI LUN cannot safely be mounted read-write on several nodes, and one Pod needs only RWO.
- **Why D is incorrect**: Class-less claims bind to class-less PVs; the event merely notes that dynamic provisioning is unavailable.
</details>

---

### Question 9: Sharing part of a volume with a sidecar

Pod `api` has two containers: `app` writes to `/data` on PVC `api-data` (`ReadWriteOnce`), and a `log-tailer` sidecar must read only the `logs/` subdirectory of that volume, mounted at `/logs`, without seeing the rest of the data.

**How should the sidecar get access?**

- **A.** Create a second PVC, bound to the same PV, and mount that claim in the sidecar at `/logs`
- **B.** Change the PVC to `ReadWriteMany`, because two containers cannot mount a `ReadWriteOnce` volume
- **C.** Mount the same volume in the sidecar at `/logs` with `readOnly: true` and without any `subPath`
- **D.** Mount the same volume in the sidecar at `/logs` with `subPath: logs` and `readOnly: true`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What do access modes restrict — containers or nodes? Nodes. Containers in one Pod always share the Pod's volumes, so the sidecar mounts the same volume, and `subPath` exposes just one directory of it.

```yaml
- name: log-tailer
  image: busybox:1.37
  command: ["sh", "-c", "tail -F /logs/app.log"]
  volumeMounts:
  - name: data
    mountPath: /logs
    subPath: logs
    readOnly: true
```

#### Distractor Analysis
- **Why A is incorrect**: A PV binds to exactly one claim; the second PVC stays `Pending`.
- **Why B is incorrect**: Access modes govern nodes, not containers; both containers already run on the same node in the same Pod.
- **Why C is incorrect**: Without `subPath` the sidecar sees the whole volume, which the requirement forbids.
</details>

---

### Question 10: Mount options for an NFS PersistentVolume

You are creating a static PV for the NFS export `10.0.0.20:/exports/shared` (50Gi, `ReadWriteMany`, `Retain`). Clients must mount it with NFS version 4.1 and the `hard` option, because the default negotiated options cause stale-handle errors.

**Where do these options go?**

- **A.** In the PV's `spec.mountOptions` list, as `nfsvers=4.1` and `hard`, which the kubelet applies when mounting
- **B.** In each Pod's `volumeMounts[].mountPropagation` field, set to `nfsvers=4.1,hard` for that NFS mount
- **C.** In the PVC's `spec.mountOptions` list, so that every claim can choose its own NFS version and flags
- **D.** In the PV's `nfs.readOnly` field, which accepts a comma-separated string of NFS mount flags

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which object describes *how* storage is mounted? The **PV** (or, for dynamically provisioned volumes, the StorageClass's `mountOptions`, which are copied into each PV). The kubelet passes the list to `mount -o`, and the node needs the NFS client utilities installed (`nfs-common` on Ubuntu).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-shared
spec:
  capacity:
    storage: 50Gi
  accessModes:
  - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  mountOptions:
  - nfsvers=4.1
  - hard
  nfs:
    server: 10.0.0.20
    path: /exports/shared
```
On the node, `findmnt -t nfs4` shows the options in effect.

#### Distractor Analysis
- **Why B is incorrect**: `mountPropagation` only accepts `None`, `HostToContainer` or `Bidirectional`; it controls mount sharing, not NFS options.
- **Why C is incorrect**: Claims have no `mountOptions` field; mount behavior belongs to the PV or StorageClass.
- **Why D is incorrect**: `nfs.readOnly` is a boolean that forces a read-only mount; it cannot carry mount flags.
</details>

---
