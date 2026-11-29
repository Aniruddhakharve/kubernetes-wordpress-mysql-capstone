<div align="center">

# Kubernetes WordPress + MySQL Capstone

### Production-Style Stateful & Stateless Workload Architecture on Local KIND

A hands-on Kubernetes capstone that deploys a horizontally scalable **WordPress** frontend and stateful **MySQL 8.0** database on **KIND (Kubernetes v1.37.0)**, hardened with **ReadWriteMany NFS-Ganesha shared media storage**, **Metrics Server v0.8.0 + CPU-based HPA autoscaling**, and **least-privilege Headlamp RBAC**.

<p>
  <a href="#implementation--verification"><img src="https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge" alt="Status: Verified Lab" /></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/Kubernetes-v1.37.0-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes v1.37.0" /></a>
  <a href="#screenshots--demonstration"><img src="https://img.shields.io/badge/Demo-Validation%20%26%20Outputs-6e5494?style=for-the-badge" alt="Demo and Validation" /></a>
  <a href="#security-cleanup--operational-notes"><img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/KIND-Local%20Cluster-4B5563?style=flat-square&logo=kubernetes&logoColor=white" alt="KIND" />
  <img src="https://img.shields.io/badge/MySQL-8.0%20StatefulSet-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL 8.0" />
  <img src="https://img.shields.io/badge/NFS--Ganesha-NFSv4.1%20RWX-2EA043?style=flat-square&logo=linux&logoColor=white" alt="NFS-Ganesha" />
  <img src="https://img.shields.io/badge/Helm-Headlamp%20RBAC-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm" />
</p>

**Deploy. Persist. Autoscale. Secure.**

<br />

<img src="assets/diagrams/architecture-overview.svg" alt="Kubernetes WordPress + MySQL Capstone Architecture" width="90%" />

<br /><br />

<p>
  <a href="#overview">Overview</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#repository-structure">Repository Structure</a> •
  <a href="#implementation--verification">Implementation</a> •
  <a href="#screenshots--demonstration">Screenshots</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#roadmap">Roadmap</a>
</p>

</div>

---

## Overview

Running a multi-replica CMS like WordPress in Kubernetes exposes real operational challenges that single-container tutorials skip: **database durability**, **shared file uploads across scaled Pods**, **safe startup ordering**, **metric-driven autoscaling**, and **least-privilege cluster visibility**.

This repository documents a complete, CLI-driven implementation on a pinned **KIND (`kindest/node:v1.37.0`)** cluster running on Docker Desktop, solving each layer with production-aligned patterns:

- **Decoupled Stateless & Stateful Tiers:** Runs WordPress as a stateless `Deployment` (`RollingUpdate` with `maxUnavailable: 1`, `maxSurge: 1`) and MySQL `8.0` as a single-replica `StatefulSet` fronted by a headless `Service` (`clusterIP: None`) for deterministic DNS (`mysql-0.mysql.capstone.svc.cluster.local:3306`).
- **Authenticated Startup Gate (`initContainer`):** Blocks WordPress container boot until a dedicated `wait-for-mysql` initContainer confirms MySQL is accepting authenticated `SELECT 1` queries—eliminating cold-start crash loops.
- **User-Space NFSv4.1 Shared Storage (`RWX`):** Solves multi-replica `wp-content/uploads` consistency via an **NFS-Ganesha** container (`172.19.0.10`) backed by an `ext4` Docker named volume (`nfs-data`), bypassing kernel-NFS restrictions inside KIND and Windows 9P VFS file-handle limitations.
- **HPA-Owned Horizontal Autoscaling:** Omits `spec.replicas` from `manifests/wordpress-deployment.yml` so `autoscaling/v2` HPA cleanly owns replica counts (`2` to `5` Pods at `50%` CPU utilization) with immediate scale-out (`0s` window, `+2 Pods / 15s`) and anti-thrashing scale-in (`300s` stabilization, `-1 Pod / 30s`).
- **Least-Privilege Dashboard RBAC:** Installs **Headlamp** via Helm with its default broad `cluster-admin` binding disabled, enforcing separated `headlamp-viewer` (read-only, zero `Secrets` access) and `headlamp-admin` ServiceAccounts verified through `kubectl auth whoami` and `kubectl auth can-i`.

---

## Tech Stack

<div align="center">

[![Tech Stack Icons](https://skillicons.dev/icons?i=kubernetes,docker,linux,mysql,wordpress,bash,git,github)](https://skillicons.dev)

</div>

| Component | Version / Config | Architectural Role |
|---|---|---|
| **KIND & Kubernetes** | `kindest/node:v1.37.0` | Local 2-node cluster (`1` control-plane + `1` worker) via `kind-config.yml` |
| **Docker Desktop** | Linux Containers (`kind` bridge) | Hosts KIND nodes, isolated `172.19.0.0/16` subnet, and `nfs-data` ext4 volume |
| **WordPress** | `wordpress:latest` | Stateless frontend Deployment (`100m`–`500m` CPU, `128Mi`–`512Mi` RAM) with HTTP probes on `/wp-login.php` |
| **MySQL** | `mysql:8.0` | StatefulSet (`250m`–`500m` CPU, `512Mi`–`1Gi` RAM) backed by `1Gi` `ReadWriteOnce` PVC (`standard`) |
| **NFS-Ganesha** | NFSv4.1 / TCP `2049` | User-space NFS server exporting `/exports` as `/wordpress-uploads` (`Root_Squash`, `AUTH_SYS`, `FSAL=VFS`) |
| **Metrics Server** | `v0.8.0` (`--kubelet-insecure-tls`) | Scrapes kubelet cAdvisor stats every `15s` and exposes `v1beta1.metrics.k8s.io` |
| **HPA** | `autoscaling/v2` | Scales `Deployment/wordpress` between `2` and `5` replicas targeting `50%` average CPU |
| **Helm & Headlamp** | Namespace `headlamp` | In-cluster Kubernetes UI deployed with custom least-privilege RBAC |

---

## Architecture

### 1. Cluster Topology, Database & Shared NFS Storage

<div align="center">
  <img src="assets/diagrams/architecture-overview.svg" alt="Cluster Topology and Data Paths" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram — Cluster Topology & Storage</summary>

```mermaid
flowchart TB
  User["Browser / Client (:30080 -> :80)"]

  subgraph Cluster["KIND Cluster: my-cluster (v1.37.0)"]
    subgraph Capstone["Namespace: capstone"]
      SVC["Service: wordpress-service (NodePort 30080)"]
      WP1["WordPress Pod 1"]
      WP2["WordPress Pod 2"]
      CM["ConfigMap: wordpress-config"]
      SEC["Secret: mysql-secret (gitignored)"]
      MYSQLSVC["Headless Service: mysql (:3306)"]
      MYSQL["StatefulSet: mysql-0 (mysql:8.0)"]
      DBPVC[("PVC: mysql-storage / 1Gi RWO")]
      NFSPVC[("PVC: wordpress-nfs-pvc / 1Gi RWX")]
      NFSPV["PV: wordpress-nfs-pv (nfs-manual / Retain)"]

      SVC --> WP1
      SVC --> WP2
      CM -.-> WP1
      CM -.-> WP2
      SEC -.-> WP1
      SEC -.-> MYSQL
      WP1 --> MYSQLSVC
      WP2 --> MYSQLSVC
      MYSQLSVC --> MYSQL
      MYSQL --> DBPVC
      WP1 --> NFSPVC
      WP2 --> NFSPVC
      NFSPVC --- NFSPV
    end
  end

  subgraph DockerNet["Docker Network: kind (172.19.0.0/16)"]
    NFS["NFS-Ganesha Container (172.19.0.10:2049)"]
    VOL[("Docker Volume: nfs-data (ext4)")]
    NFS --- VOL
  end

  User --> SVC
  NFSPV -->|"NFSv4.1 TCP /wordpress-uploads"| NFS
```

</details>

---

### 2. Metrics Server & Horizontal Pod Autoscaler (HPA) Loop

<div align="center">
  <img src="assets/diagrams/autoscaling-metrics-flow.svg" alt="Metrics Server and HPA Control Loop" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram — Metrics Server & HPA Loop</summary>

```mermaid
flowchart LR
  KUB["KIND Node Kubelet :10250\ncAdvisor CPU/RAM Stats"] -->|"--kubelet-insecure-tls\n15s scrape"| MS["Metrics Server v0.8.0\n(kube-system)"]
  MS -->|"v1beta1.metrics.k8s.io"| HPA["wordpress-hpa (autoscaling/v2)\nTarget: 50% CPU | 2-5 Pods"]
  HPA -->|"ScaleUp: 0s (+2/15s)\nScaleDown: 300s (-1/30s)"| DEP["Deployment: wordpress\nValidated: 2->3->5->4->3->2"]
```

</details>

---

### 3. Headlamp Dashboard & Least-Privilege RBAC Authorization

<div align="center">
  <img src="assets/diagrams/headlamp-rbac-security.svg" alt="Headlamp RBAC Security Architecture" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram — Headlamp RBAC Flow</summary>

```mermaid
flowchart LR
  VSA["SA: headlamp-viewer\n(Short-lived Token)"] --> HL["Headlamp UI\n(Helm, default admin disabled)"]
  ASA["SA: headlamp-admin\n(Short-lived Token)"] --> HL
  HL -->|"Bearer Token"| API["kube-apiserver\nTokenReview + RBAC"]
  API -->|"headlamp-viewer-binding"| VROLE["ClusterRole: headlamp-viewer\nALLOW: get/list/watch\nDENY: secrets & writes"]
  API -->|"headlamp-admin-binding"| AROLE["ClusterRole: cluster-admin\nFull Lab Admin Access"]
```

</details>

---

## Repository Structure

```text
kubernetes-wordpress-mysql-capstone/
├── assets/
│   └── diagrams/
│       ├── architecture-overview.svg
│       ├── autoscaling-metrics-flow.svg
│       └── headlamp-rbac-security.svg
├── docs/
│   ├── headlamp-kubernetes-rbac.md
│   ├── local-nfs-server-docker-kind.md
│   └── metrics-server-hpa.md
├── manifests/
│   ├── headlamp-admin.yml
│   ├── headlamp-viewer-binding.yml
│   ├── headlamp-viewer-role.yml
│   ├── headlamp-viewer-sa.yml
│   ├── mysql-secret.yml                 # Local only (excluded via .gitignore)
│   ├── mysql-service.yml
│   ├── mysql-statefulset.yml
│   ├── namespaces.yml
│   ├── nfs-pv.yml
│   ├── nfs-pvc.yml
│   ├── wordpress-configmap.yml
│   ├── wordpress-deployment.yml
│   ├── wordpress-hpa.yml
│   └── wordpress-service.yml
├── metrics-server/
│   ├── components.yaml
│   └── components-kind.yaml
├── nfs-server/
│   ├── config/
│   │   └── ganesha.conf
│   ├── data/                            # Local learning artifact (gitignored)
│   └── logs/                            # Local runtime logs (gitignored)
├── .gitignore
├── Day-60-Kubernetes-Capstone-Complete-Guide.md
├── day-60-capstone.md
├── kind-config.yml
└── README.md
```

---

## Implementation & Verification

### Prerequisites

- **Docker Desktop** running Linux containers
- **KIND**, **kubectl**, and **Helm** installed in your shell (`Git Bash` / Linux / macOS)

<details>
<summary><b>Environment Variables & Configuration Parameters</b></summary>

> **Security Warning:** Never commit `manifests/mysql-secret.yml`, real credentials, or ServiceAccount tokens to Git. Create the Secret locally before applying the StatefulSet and Deployment.

```bash
# Local Secret creation (replaces committing manifests/mysql-secret.yml)
kubectl create secret generic mysql-secret \
  --namespace capstone \
  --from-literal=MYSQL_ROOT_PASSWORD='<STRONG_ROOT_PASSWORD>' \
  --from-literal=MYSQL_DATABASE='wordpress' \
  --from-literal=MYSQL_USER='wp_user' \
  --from-literal=MYSQL_PASSWORD='<STRONG_WP_DB_PASSWORD>'
```

| Parameter | Value / Path | Source |
|---|---|---|
| Cluster Name | `my-cluster` (`v1.37.0`) | `kind-config.yml` |
| App Namespace | `capstone` | `manifests/namespaces.yml` |
| DB Hostname | `mysql-0.mysql.capstone.svc.cluster.local:3306` | `manifests/wordpress-configmap.yml` |
| NFS Server Endpoint | `172.19.0.10:/wordpress-uploads` (`TCP 2049`) | `manifests/nfs-pv.yml` & `nfs-server/config/ganesha.conf` |
| WordPress Mount Path | `/var/www/html/wp-content/uploads` | `manifests/wordpress-deployment.yml` |
| HPA Target & Bounds | `50%` CPU, `minReplicas: 2`, `maxReplicas: 5` | `manifests/wordpress-hpa.yml` |

</details>

### Step 1: Provision the KIND Cluster

```bash
kind create cluster --config kind-config.yml
kubectl cluster-info --context kind-my-cluster
kubectl get nodes -o wide
```

### Step 2: Start NFS-Ganesha & Deploy Core Storage

Follow [docs/local-nfs-server-docker-kind.md](docs/local-nfs-server-docker-kind.md) to attach the NFS-Ganesha container (`172.19.0.10`) and `nfs-data` Docker named volume onto the `kind` Docker network, then bind the static PV and PVC:

```bash
kubectl apply -f manifests/namespaces.yml
kubectl apply -f manifests/nfs-pv.yml
kubectl apply -f manifests/nfs-pvc.yml
kubectl get pv,pvc -n capstone
```

### Step 3: Deploy MySQL StatefulSet & WordPress Deployment

```bash
# 1. Create mysql-secret locally (see collapsible configuration block above)
# 2. Deploy database tier
kubectl apply -f manifests/mysql-service.yml
kubectl apply -f manifests/mysql-statefulset.yml
kubectl rollout status statefulset/mysql -n capstone

# 3. Deploy WordPress tier
kubectl apply -f manifests/wordpress-configmap.yml
kubectl apply -f manifests/wordpress-deployment.yml
kubectl apply -f manifests/wordpress-service.yml
kubectl rollout status deployment/wordpress -n capstone
```

### Step 4: Enable Metrics Server & HPA Autoscaling

```bash
kubectl apply -f metrics-server/components-kind.yaml
kubectl apply -f manifests/wordpress-hpa.yml

# Verify Metrics API & HPA status
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
kubectl top pods -n capstone
kubectl get hpa wordpress-hpa -n capstone
```

### Step 5: Deploy Headlamp & Validate Least-Privilege RBAC

Install Headlamp into the `headlamp` namespace via Helm with default `cluster-admin` creation disabled (full steps in [docs/headlamp-kubernetes-rbac.md](docs/headlamp-kubernetes-rbac.md)), then apply and verify RBAC:

```bash
kubectl apply -f manifests/headlamp-viewer-sa.yml
kubectl apply -f manifests/headlamp-viewer-role.yml
kubectl apply -f manifests/headlamp-viewer-binding.yml
kubectl apply -f manifests/headlamp-admin.yml

# Verify least-privilege boundaries
kubectl auth can-i get pods -n capstone --as=system:serviceaccount:headlamp:headlamp-viewer
# Expected: yes

kubectl auth can-i get secrets -n capstone --as=system:serviceaccount:headlamp:headlamp-viewer
# Expected: no

kubectl auth can-i delete pods -n capstone --as=system:serviceaccount:headlamp:headlamp-viewer
# Expected: no
```

---

## Screenshots & Demonstration

All core platform capabilities were verified end-to-end from the CLI and WordPress Admin Dashboard:

```text
# 1. Cross-Replica Shared NFS Validation
Pod 1 write  -> /var/www/html/wp-content/uploads/test-file
Pod 2 read   -> VERIFIED (identical file visible across scaled replicas)
WP Dashboard -> Media upload visible on both Pods and inside NFS-Ganesha /exports

# 2. HPA CPU Load-Test Trajectory (Target: 50% CPU)
Scale-Out    -> 2 -> 3 -> 5 WordPress Pods (+2 pods / 15s, 0s stabilization)
Scale-In     -> 5 -> 4 -> 3 -> 2 WordPress Pods (-1 pod / 30s, 300s stabilization)

# 3. RBAC Identity & Authorization Checks
kubectl auth whoami (viewer token) -> system:serviceaccount:headlamp:headlamp-viewer
kubectl auth can-i get pods        -> yes
kubectl auth can-i get secrets     -> no
```

> **Detailed Walkthroughs & Runbooks:**
> - [Complete Day-60 Capstone Guide](Day-60-Kubernetes-Capstone-Complete-Guide.md)
> - [Day-60 Executive Notes](day-60-capstone.md)
> - [Local NFS-Ganesha on Docker + KIND](docs/local-nfs-server-docker-kind.md)
> - [Metrics Server & HPA Deep Dive](docs/metrics-server-hpa.md)
> - [Headlamp & Kubernetes RBAC Deep Dive](docs/headlamp-kubernetes-rbac.md)

---

## Skills Demonstrated

- **Kubernetes Workload Orchestration:** Production-style separation of stateless `Deployments` (`RollingUpdate`, `initContainers`, `startup/liveness/readiness` probes) and stateful `StatefulSets` with headless DNS and `volumeClaimTemplates`.
- **Distributed Storage Engineering:** Diagnosed kernel NFS and Windows 9P bind-mount limitations under Docker Desktop, implementing user-space **NFS-Ganesha** (`NFSv4.1`, `FSAL=VFS`, `Root_Squash`) backed by an `ext4` Docker volume for true `ReadWriteMany` media sharing.
- **Autoscaling & Resource Governance:** Configured resource requests/limits, patched Metrics Server `v0.8.0` for local kubelet TLS, and tuned `autoscaling/v2` HPA stabilization windows to prevent replica flapping.
- **Kubernetes Security & RBAC:** Hardened Helm dashboard deployment by disabling default cluster-admin bindings, crafting granular read-only `ClusterRoles` that exclude `Secrets`, and validating identity/permissions with `kubectl auth whoami` and `kubectl auth can-i`.

---

## Troubleshooting

| Symptom | Root Cause | Resolution & Reference |
|---|---|---|
| Kernel NFS server fails to start inside KIND worker | Containerized KIND node lacks kernel `nfsd` module support under Docker Desktop | Run **NFS-Ganesha** in user space on the `kind` Docker network ([NFS Guide](docs/local-nfs-server-docker-kind.md)) |
| Ganesha VFS export fails on Windows host bind mount | Windows bind mounts present as `9P`, lacking required VFS file-handle operations | Back `/exports` with a Linux `ext4` Docker named volume (`nfs-data`) ([NFS Guide](docs/local-nfs-server-docker-kind.md)) |
| `kubectl top` returns `Metrics API not available` | KIND kubelets use self-signed certificates rejected by default Metrics Server | Deploy `metrics-server/components-kind.yaml` with `--kubelet-insecure-tls` ([HPA Guide](docs/metrics-server-hpa.md)) |
| HPA shows `<unknown>/50%` for CPU utilization | Target Deployment containers missing `resources.requests.cpu` | Define explicit CPU requests (`100m`) and remove manual `spec.replicas` from Deployment ([HPA Guide](docs/metrics-server-hpa.md)) |
| WordPress Pods crash-loop on cold cluster boot | WordPress attempts DB connection before MySQL finishes initializing | Gate startup with `initContainer: wait-for-mysql` polling authenticated `SELECT 1` |

---

## Security, Cleanup & Operational Notes

### Security Posture
- **Zero Committed Secrets:** `manifests/mysql-secret.yml`, ServiceAccount tokens, and temporary kubeconfigs are excluded via `.gitignore`.
- **Lab-Only Exceptions Documented:** `--kubelet-insecure-tls` (Metrics Server), `AUTH_SYS` + subnet allow-list (`172.19.0.0/16` on NFS), and the `headlamp-admin` `cluster-admin` binding are strictly scoped for local learning and should be replaced with proper PKI, Kerberos/managed storage, and OIDC/namespace-scoped RBAC in production.
- **Storage Quota Awareness:** The `1Gi` capacity in `manifests/nfs-pv.yml` is Kubernetes scheduling metadata, not an enforced filesystem quota on the underlying Docker volume.

### Safe Teardown & Resource Cleanup

```bash
# Delete the KIND cluster
kind delete cluster --name my-cluster

# Remove the NFS-Ganesha container and runtime volume selectively
docker rm -f nfs-ganesha
docker volume rm nfs-data
```

> Avoid running broad `docker volume prune` or `docker network prune` commands on shared workstations so unrelated local projects and cached base images (`kindest/node`, `mysql:8.0`) remain intact.

---

## Roadmap

- [x] Provision multi-node local KIND cluster (`v1.37.0`) via declarative `kind-config.yml`
- [x] Deploy MySQL `8.0` StatefulSet with headless Service, probes, and isolated `RWO` PVC
- [x] Deploy WordPress Deployment with `wait-for-mysql` initContainer and HTTP health probes
- [x] Implement user-space NFS-Ganesha (`NFSv4.1`) `RWX` shared storage and verify cross-replica media persistence
- [x] Deploy Metrics Server `v0.8.0` and validate CPU HPA scale-out (`2 -> 5`) and scale-in (`5 -> 2`)
- [x] Install Headlamp via Helm with custom least-privilege `headlamp-viewer` and `headlamp-admin` RBAC
- [ ] Add Kubernetes `NetworkPolicy` manifests restricting MySQL (`TCP 3306`) strictly to WordPress Pods
- [ ] Introduce an Ingress Controller (NGINX / Gateway API) with TLS termination via `cert-manager`
- [ ] Package the `capstone` stack as a reusable Helm Chart with `values-dev.yaml` and `values-prod.yaml`
- [ ] Add GitHub Actions CI workflow for `kubeconform` YAML validation and `Trivy` manifest security scanning