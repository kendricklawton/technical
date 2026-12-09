# Certified Cloud Native Platform Engineer (CNPE) — DigitalOcean Droplet Lab Provisioning Guide

> **Architecture:** 3-Node Kubernetes v1.37 Cluster on DigitalOcean Droplets  
> **Host OS:** Ubuntu 24.04 LTS (x86_64)  
> **Droplet Spec:** `s-2vcpu-4gb` ($24/mo per node, ~$0.036/hr — under $0.50 for a full 4-hour practice exam!)  
> **Platform Stack:** Cilium CNI, Argo CD 3.x, Argo Rollouts, Crossplane v2, Kyverno 1.20 (`policies.kyverno.io/v1`), External Secrets Operator 2.x, OpenTelemetry Operator (contrib collector image), and KEDA.

---

## 1. Automated Provisioning with `doctl` & `cloud-init`

### Step 1: Create the Cloud-Init Automation Script (`cloud-init-cnpe.yaml`)
Save the following configuration as `/tmp/cloud-init-cnpe.yaml`:

```yaml
#cloud-config
package_update: true
package_upgrade: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
  - jq
  - git
  - socat
  - conntrack

runcmd:
  # 1. Disable Swap
  - swapoff -a
  - sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

  # 2. Kernel modules & sysctl for Kubernetes networking
  - modprobe overlay
  - modprobe br_netfilter
  # printf, not echo -e: cloud-init runs runcmd with /bin/sh (dash), whose echo would write a literal "-e"
  - printf 'overlay\nbr_netfilter\n' > /etc/modules-load.d/k8s.conf
  - printf 'net.bridge.bridge-nf-call-iptables = 1\nnet.bridge.bridge-nf-call-ip6tables = 1\nnet.ipv4.ip_forward = 1\n' > /etc/sysctl.d/k8s.conf
  - sysctl --system

  # 3. Install containerd 2.x runtime (Kubernetes v1.36+ dropped containerd 1.x support)
  - install -m 0755 -d /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
  - chmod a+r /etc/apt/keyrings/docker.asc
  - echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
  - apt-get update
  - apt-get install -y containerd.io
  - mkdir -p /etc/containerd
  - containerd config default > /etc/containerd/config.toml
  - |
    # containerd 2.x config (version 3): runc options live under io.containerd.cri.v1.runtime
    if grep -q 'SystemdCgroup' /etc/containerd/config.toml; then
      sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
    else
      sed -i "/\[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options\]/a\            SystemdCgroup = true" /etc/containerd/config.toml
    fi
  - systemctl restart containerd
  - systemctl enable containerd

  # 4. Install kubeadm, kubelet, kubectl (v1.37 channel) and Helm (Buildkite apt repo)
  - curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /" > /etc/apt/sources.list.d/kubernetes.list
  - curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey -o /etc/apt/keyrings/helm.asc
  - echo "deb [signed-by=/etc/apt/keyrings/helm.asc] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" > /etc/apt/sources.list.d/helm-stable-debian.list
  - apt-get update
  - apt-get install -y kubelet=1.37.2-1.1 kubeadm=1.37.2-1.1 kubectl=1.37.2-1.1 helm
  - apt-mark hold kubelet kubeadm kubectl containerd.io

  # 5. Bind Kubelet to DigitalOcean VPC Private IP (eth1)
  - VPC_IP=$(ip -4 addr show eth1 | awk '/inet / {print $2}' | cut -d/ -f1)
  - echo "KUBELET_EXTRA_ARGS=--node-ip=${VPC_IP}" > /etc/default/kubelet
  - systemctl daemon-reload
  - systemctl restart kubelet
```

### Step 2: Spin Up the 3 Droplets via `doctl`
```bash
# Set your DigitalOcean SSH Key ID
SSH_KEY_ID=$(doctl compute ssh-key list --format ID --no-header | head -n 1)

# Provision Control Plane
doctl compute droplet create cnpe-cp1 \
  --region nyc3 \
  --size s-2vcpu-4gb \
  --image ubuntu-24-04-x64 \
  --enable-private-networking \
  --ssh-keys "${SSH_KEY_ID}" \
  --user-data-file /tmp/cloud-init-cnpe.yaml \
  --tag-name cnpe-lab \
  --wait

# Provision Worker Droplets
doctl compute droplet create cnpe-worker1 cnpe-worker2 \
  --region nyc3 \
  --size s-2vcpu-4gb \
  --image ubuntu-24-04-x64 \
  --enable-private-networking \
  --ssh-keys "${SSH_KEY_ID}" \
  --user-data-file /tmp/cloud-init-cnpe.yaml \
  --tag-name cnpe-lab \
  --wait
```

---

## 2. Cluster Initialization & Platform Bootstrap

### Step 3: Initialize Control Plane & Install Cilium CNI on `eth1`
SSH into `cnpe-cp1`:
```bash
# 1. Grab Private VPC IP on eth1
CP_VPC_IP=$(ip -4 addr show eth1 | awk '/inet / {print $2}' | cut -d/ -f1)

# 2. Initialize kubeadm
sudo kubeadm init \
  --apiserver-advertise-address="${CP_VPC_IP}" \
  --apiserver-cert-extra-sans="${CP_VPC_IP}" \
  --control-plane-endpoint="${CP_VPC_IP}:6443" \
  --pod-network-cidr=192.168.0.0/16 \
  --kubernetes-version=v1.37.2

# Configure kubectl
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 3. Install Cilium bound to eth1
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -L --fail --remote-name-all "https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz"
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin
rm cilium-linux-amd64.tar.gz

# ipam.mode=kubernetes uses the kubeadm --pod-network-cidr; Cilium's default 10.0.0.0/8
# cluster pool would overlap the DigitalOcean VPC (10.116.0.0/20)
cilium install --set devices=eth1 --set ipam.mode=kubernetes
cilium status --wait
```

### Step 4: Join Worker Droplets
Run the `kubeadm join` command printed by `kubeadm init` on `cnpe-worker1` and `cnpe-worker2`.

---

## 3. Install the Complete CNPE Platform Stack

Execute these Helm commands on `cnpe-cp1` to prepare your lab for all 5 exam domains:

```bash
# 1. Install Argo CD 3.x & Argo Rollouts (server-side apply: the ApplicationSet CRD is too large
#    for the client-side last-applied-configuration annotation)
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml

kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# 2. Install Crossplane
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update
helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace

# 3. Install Kyverno (Policy as Code)
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace

# 4. Install External Secrets Operator (ESO)
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace

# 5. Install KEDA (Event-Driven Autoscaling)
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda --namespace keda --create-namespace

# 6. Install the OpenTelemetry Operator with the contrib collector image (tail_sampling, spanmetrics,
#    prometheus exporter) and self-generated webhook certificates (no cert-manager needed)
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm install opentelemetry-operator open-telemetry/opentelemetry-operator \
  -n opentelemetry-operator-system --create-namespace \
  --set manager.collectorImage.repository=otel/opentelemetry-collector-contrib \
  --set admissionWebhooks.certManager.enabled=false \
  --set admissionWebhooks.autoGenerateCert.enabled=true

# 7. Crossplane v2 composition functions used by the Domain 2 labs
kubectl apply -f - <<'EOF'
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
```

---

## 4. One-Command Teardown
When you finish your practice session:
```bash
doctl compute droplet delete --tag-name cnpe-lab -f
```
