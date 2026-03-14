# 🚀 GitOps Workflow with ArgoCD on Kubernetes

> **Implementing GitOps by syncing Kubernetes deployment states directly from a Git repository using ArgoCD.**

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture Diagram](#architecture-diagram)
- [Prerequisites](#prerequisites)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Step-by-Step Setup Guide](#step-by-step-setup-guide)
  - [Phase 1: Environment Setup](#phase-1-environment-setup)
  - [Phase 2: Install ArgoCD on Kubernetes](#phase-2-install-argocd-on-kubernetes)
  - [Phase 3: Prepare GitHub Repository](#phase-3-prepare-github-repository)
  - [Phase 4: Configure ArgoCD Application](#phase-4-configure-argocd-application)
  - [Phase 5: Enable Auto-Sync](#phase-5-enable-auto-sync)
  - [Phase 6: Deploy & Test GitOps Flow](#phase-6-deploy--test-gitops-flow)
- [GitOps Flow Explained](#gitops-flow-explained)
- [Updating Deployments via Git](#updating-deployments-via-git)
- [Verification & Screenshots Guide](#verification--screenshots-guide)
- [Troubleshooting](#troubleshooting)
- [Deliverables Checklist](#deliverables-checklist)

---

## Project Overview

This project demonstrates a **GitOps pipeline** where:
- A **Git repository** serves as the single source of truth for all Kubernetes manifests
- **ArgoCD** continuously monitors the Git repo and auto-syncs the cluster state
- Any change pushed to Git is **automatically reflected** in the Kubernetes cluster
- Rollbacks are as simple as `git revert`

---

## Architecture Diagram

```
Developer
    │
    │  git push (update manifest)
    ▼
┌─────────────┐
│   GitHub    │  ← Single Source of Truth
│   Repo      │    (YAML Manifests)
└──────┬──────┘
       │  Watches & Pulls (every 3 min)
       ▼
┌─────────────────────────────────────┐
│         Kubernetes Cluster          │
│                                     │
│   ┌──────────────┐                  │
│   │   ArgoCD     │ ← Auto-Sync      │
│   │  (argocd ns) │                  │
│   └──────┬───────┘                  │
│          │  Applies manifests       │
│          ▼                          │
│   ┌──────────────┐                  │
│   │  App Pods    │                  │
│   │ (default ns) │                  │
│   └──────────────┘                  │
└─────────────────────────────────────┘
```

---

## Prerequisites

| Requirement | Minimum Version | Check Command |
|-------------|----------------|---------------|
| Docker Desktop | 24.x | `docker --version` |
| kubectl | 1.28+ | `kubectl version --client` |
| Minikube **OR** K3s | Latest | `minikube version` |
| Git | 2.x | `git --version` |
| GitHub Account | — | — |

---

## Tools & Technologies

| Tool | Purpose | Cost |
|------|---------|------|
| **Minikube / K3s** | Local Kubernetes cluster | Free |
| **ArgoCD** | GitOps continuous delivery | Free / Open Source |
| **GitHub** | Git repository hosting | Free |
| **Docker** | Container runtime | Free |
| **kubectl** | Kubernetes CLI | Free |

---

## Project Structure

```
gitops-argocd-demo/
├── README.md
├── apps/
│   └── nginx-app/
│       ├── deployment.yaml       # App Deployment manifest
│       ├── service.yaml          # Service manifest
│       └── namespace.yaml        # Namespace definition
├── argocd/
│   └── application.yaml         # ArgoCD Application CRD
└── scripts/
    ├── setup-minikube.sh        # Cluster setup script
    └── install-argocd.sh        # ArgoCD install script
```

---

## Step-by-Step Setup Guide

---

### Phase 1: Environment Setup

#### Option A — Minikube (Recommended for Local Dev)

```bash
# 1. Install Minikube (macOS)
brew install minikube

# Install Minikube (Linux)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Install Minikube (Windows — use PowerShell as Admin)
winget install minikube

# 2. Start Minikube with adequate resources
minikube start --cpus=2 --memory=4096 --driver=docker

# 3. Verify cluster is running
kubectl cluster-info
kubectl get nodes
# Expected output: minikube   Ready   control-plane   ...
```

#### Option B — K3s (Lightweight, Linux Only)

```bash
# Install K3s in one command
curl -sfL https://get.k3s.io | sh -

# Set kubeconfig
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

# Verify
kubectl get nodes
# Expected: NAME   STATUS   ROLES                  AGE
#           ...    Ready    control-plane,master   ...
```

---

### Phase 2: Install ArgoCD on Kubernetes

```bash
# 1. Create ArgoCD namespace
kubectl create namespace argocd

# 2. Apply the official ArgoCD installation manifest
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. Wait for all ArgoCD pods to be Running (takes ~2-3 minutes)
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

# 4. Verify all pods are running
kubectl get pods -n argocd
# Expected output:
# argocd-application-controller-0      1/1   Running
# argocd-dex-server-xxx                1/1   Running
# argocd-redis-xxx                     1/1   Running
# argocd-repo-server-xxx               1/1   Running
# argocd-server-xxx                    1/1   Running

# 5. Expose ArgoCD UI (port-forward method)
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
# ArgoCD UI is now at: https://localhost:8080

# 6. Get the initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
# Copy this password — you'll need it to log in

# 7. Log in to ArgoCD CLI (optional but useful)
# Install argocd CLI:
# macOS: brew install argocd
# Linux: curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64 && chmod +x /usr/local/bin/argocd

argocd login localhost:8080 \
  --username admin \
  --password <PASTE_PASSWORD_HERE> \
  --insecure

# 8. Change the default password (recommended)
argocd account update-password
```

> 🌐 **Open browser**: Navigate to `https://localhost:8080`  
> Login with **username:** `admin` and the password from Step 6.

---

### Phase 3: Prepare GitHub Repository

#### 3.1 — Create GitHub Repository

```bash
# On GitHub: Create a new public repo named "gitops-argocd-demo"
# Then clone it locally:

git clone https://github.com/<YOUR_USERNAME>/gitops-argocd-demo.git
cd gitops-argocd-demo
```

#### 3.2 — Create Kubernetes Manifests

**Create directory structure:**
```bash
mkdir -p apps/nginx-app argocd scripts
```

**File: `apps/nginx-app/namespace.yaml`**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo-app
  labels:
    managed-by: argocd
```

**File: `apps/nginx-app/deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: demo-app
  labels:
    app: nginx
    version: "1.0"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
        version: "1.0"
    spec:
      containers:
      - name: nginx
        image: nginx:1.25.3         # ← This is what we'll update via Git
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

**File: `apps/nginx-app/service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: demo-app
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

#### 3.3 — Push to GitHub

```bash
git add .
git commit -m "feat: add initial nginx deployment manifests"
git push origin main
```

---

### Phase 4: Configure ArgoCD Application

**File: `argocd/application.yaml`**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-gitops-app
  namespace: argocd
  labels:
    project: gitops-demo
spec:
  project: default

  source:
    repoURL: https://github.com/<YOUR_USERNAME>/gitops-argocd-demo.git
    targetRevision: HEAD
    path: apps/nginx-app           # Path inside the repo with manifests

  destination:
    server: https://kubernetes.default.svc
    namespace: demo-app

  syncPolicy:
    automated:
      prune: true                  # Delete resources removed from Git
      selfHeal: true               # Auto-revert manual cluster changes
    syncOptions:
    - CreateNamespace=true         # Auto-create namespace if missing
    - PrunePropagationPolicy=foreground
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

> ⚠️ **Replace** `<YOUR_USERNAME>` with your actual GitHub username.

```bash
# Apply the ArgoCD application to the cluster
kubectl apply -f argocd/application.yaml

# Verify the application was created
kubectl get applications -n argocd
# Expected:
# NAME               SYNC STATUS   HEALTH STATUS
# nginx-gitops-app   Synced        Healthy
```

---

### Phase 5: Enable Auto-Sync

Auto-sync is already enabled via the `syncPolicy.automated` block in the YAML above. To verify:

```bash
# Check application status via CLI
argocd app get nginx-gitops-app

# Force a manual sync (optional, to test immediately)
argocd app sync nginx-gitops-app

# Watch sync status live
argocd app wait nginx-gitops-app --sync --health --timeout 120
```

**Via ArgoCD UI:**
1. Open `https://localhost:8080`
2. Click on **nginx-gitops-app**
3. Verify **Sync Status: Synced** and **Health: Healthy**
4. Click **APP DETAILS** → **SYNC POLICY** → Confirm **Auto-Sync: Enabled**

---

### Phase 6: Deploy & Test GitOps Flow

#### 6.1 — Verify Initial Deployment

```bash
# Check pods are running
kubectl get pods -n demo-app
# Expected:
# NAME                                READY   STATUS    RESTARTS
# nginx-deployment-xxxx-yyyy          1/1     Running   0
# nginx-deployment-xxxx-zzzz          1/1     Running   0

# Check the service
kubectl get svc -n demo-app

# Access the app (Minikube)
minikube service nginx-service -n demo-app --url
# Then open the URL in your browser
```

#### 6.2 — Test GitOps: Update Version via Git Commit

```bash
# Edit deployment.yaml — change nginx version from 1.25.3 to 1.27.0
# In apps/nginx-app/deployment.yaml, update:
#   image: nginx:1.25.3  →  image: nginx:1.27.0

# Also update replicas from 2 to 3 to show scaling via Git

# Commit and push the change
git add apps/nginx-app/deployment.yaml
git commit -m "feat: upgrade nginx to 1.27.0 and scale to 3 replicas"
git push origin main

# Watch ArgoCD detect the change and sync (within ~3 minutes)
watch kubectl get pods -n demo-app

# Or force immediate sync via CLI
argocd app sync nginx-gitops-app

# Verify new pods are running with updated image
kubectl describe pod -n demo-app | grep "Image:"
# Expected: Image: nginx:1.27.0
```

#### 6.3 — Test Self-Healing (GitOps Enforcement)

```bash
# Manually delete a pod — ArgoCD should recreate it
kubectl delete pod -n demo-app -l app=nginx --all

# Watch pods being recreated automatically
kubectl get pods -n demo-app -w

# Try manually scaling (ArgoCD will revert it back to Git state)
kubectl scale deployment nginx-deployment -n demo-app --replicas=1

# Wait ~1 minute — ArgoCD will auto-heal back to 3 replicas (from Git)
kubectl get pods -n demo-app
```

#### 6.4 — Rollback via Git

```bash
# To rollback: revert the last commit
git revert HEAD
git push origin main

# ArgoCD detects the revert and re-deploys the previous version
# Monitor in UI or:
argocd app history nginx-gitops-app
argocd app rollback nginx-gitops-app <REVISION_NUMBER>
```

---

## GitOps Flow Explained

```
┌─────────────────────────────────────────────────────────┐
│                    GITOPS LIFECYCLE                      │
│                                                          │
│  1. DEV PUSHES CODE                                      │
│     git commit -m "upgrade nginx" && git push           │
│                          │                               │
│  2. ARGOCD DETECTS DRIFT │                               │
│     Polls GitHub every 3 │ minutes                       │
│     Compares: Git State ≠ Cluster State                  │
│                          │                               │
│  3. AUTO-SYNC TRIGGERED  │                               │
│     kubectl apply <manifests>                            │
│                          │                               │
│  4. CLUSTER UPDATED      │                               │
│     New pods rolled out  │                               │
│     Old pods terminated  │                               │
│                          │                               │
│  5. STATUS: SYNCED ✅     │                               │
│     Git State = Cluster  │ State                         │
└─────────────────────────────────────────────────────────┘
```

**Key GitOps Principles Demonstrated:**
- **Declarative**: All desired states defined in YAML files
- **Versioned**: Every change tracked in Git with full history
- **Automated**: No manual `kubectl apply` needed after initial setup
- **Self-healing**: Cluster drifts are automatically corrected

---

## Updating Deployments via Git

| Change Type | What to Edit | Git Action |
|-------------|-------------|------------|
| Update image version | `image: nginx:X.X.X` in deployment.yaml | commit + push |
| Scale replicas | `replicas: N` in deployment.yaml | commit + push |
| Add environment variable | `env:` block in deployment.yaml | commit + push |
| Expose new port | `service.yaml` ports section | commit + push |
| Rollback | `git revert HEAD` | push |

---

## Verification & Screenshots Guide

Take screenshots at these key milestones for your deliverables:

1. **ArgoCD Dashboard** — `https://localhost:8080` showing the app tile
2. **App Details View** — Showing Sync Status: Synced, Health: Healthy
3. **Resource Tree** — The visual tree showing Deployment → ReplicaSet → Pods
4. **Sync History** — Timeline of all sync events
5. **After Git Push** — ArgoCD showing "OutOfSync" then transitioning to "Synced"
6. **Self-Heal Demo** — Terminal showing pods being recreated

```bash
# Quick status commands for screenshots
kubectl get all -n demo-app
kubectl get application -n argocd -o wide
argocd app get nginx-gitops-app
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| ArgoCD pods not starting | Insufficient memory | Increase Minikube memory: `minikube start --memory=4096` |
| App shows "Unknown" health | Namespace doesn't exist | Add `CreateNamespace=true` to syncOptions |
| Auto-sync not triggering | Repo URL mismatch | Double-check `repoURL` in application.yaml |
| Image pull error | Wrong image tag | Verify image name on Docker Hub |
| port-forward disconnects | Terminal closed | Re-run: `kubectl port-forward svc/argocd-server -n argocd 8080:443 &` |
| Permission denied on K3s | Wrong kubeconfig | `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml` |

```bash
# Debug commands
kubectl describe application nginx-gitops-app -n argocd
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-server
argocd app get nginx-gitops-app --show-operation
```

---

## Deliverables Checklist

- [x] 📁 Git repository with all manifest files (`apps/`, `argocd/`)
- [x] 📸 ArgoCD screenshots showing sync in action
- [x] 📝 This README explaining the full GitOps flow
- [x] 🔄 Demonstrated auto-sync via Git commit
- [x] 🛡️ Demonstrated self-healing capability
- [x] ⏪ Demonstrated rollback via Git revert

---

## Author Notes

> **"Implemented GitOps pipeline using ArgoCD and Kubernetes"**  
> This project demonstrates how Git becomes the single source of truth for infrastructure,  
> eliminating manual deployments and enabling full audit trails, rollbacks, and team collaboration  
> through standard Git workflows.

---

*Built with ❤️ using ArgoCD | Kubernetes | GitHub*
