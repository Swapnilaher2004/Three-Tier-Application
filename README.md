<div align="center">

<img src="docs/banner.svg" alt="Three-Tier Application on Amazon EKS" width="100%"/>

<br/>

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-17-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.4-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**A containerised MERN-style To-Do application deployed as three independent tiers on Amazon EKS,
exposed through an AWS Application Load Balancer and images served from Amazon ECR.**

[Architecture](#-architecture) •
[Proof](#-proof-of-work) •
[Tech Stack](#-tech-stack) •
[Kubernetes Design](#-kubernetes-design) •
[Deploy](#-deployment-guide) •
[API](#-rest-api) •
[Learnings](#-key-learnings) •
[Roadmap](#-roadmap)

</div>

---

## 📌 Overview

This project demonstrates how a classic **three-tier web application** is packaged, deployed and operated on **AWS** using cloud-native practices:

| Tier | Technology | Runs as | Exposed via |
|------|-----------|---------|-------------|
| 🎨 **Presentation** | React 17 + Material-UI | `Deployment` (frontend) | ALB → `/` |
| ⚙️ **Application** | Node.js + Express REST API | `Deployment` (2 replicas, health-checked) | ALB → `/api` |
| 🗄️ **Data** | MongoDB 4.4 | `Deployment` + `PersistentVolume` | `ClusterIP` only (private) |

Each tier is built into its own Docker image, pushed to a **private Amazon ECR** repository, and scheduled on an **EKS** cluster. A single **AWS Load Balancer Controller**–managed Ingress routes public traffic, while the database stays unreachable from the internet.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U([👤 User]) -->|HTTP :80| ALB[["⚖️ AWS Application<br/>Load Balancer"]]

    subgraph AWS["☁️ AWS Cloud"]
        ECR[("📦 Amazon ECR<br/>frontend / backend images")]
        ALB
        subgraph EKS["☸️ Amazon EKS Cluster — namespace: three-tier"]
            ING{{Ingress<br/>ingressClass: alb}}
            subgraph T1["Presentation tier"]
                FE[React Frontend<br/>:3000]
            end
            subgraph T2["Application tier"]
                API1[Express API<br/>replica 1 :3500]
                API2[Express API<br/>replica 2 :3500]
            end
            subgraph T3["Data tier"]
                DB[(MongoDB<br/>:27017)]
                PV[/PersistentVolume 1Gi/]
            end
            SEC[[🔐 Secret: mongo-sec]]
        end
    end

    ALB --> ING
    ING -->|"/"| FE
    ING -->|"/api"| API1 & API2
    API1 & API2 -->|mongodb-svc| DB
    DB --- PV
    SEC -.credentials.-> API1 & API2 & DB
    ECR -.image pull.-> FE & API1 & API2
```

**Request flow:** Browser → ALB → Ingress path rule → `frontend` Service (UI) or `api` Service (REST) → `mongodb-svc` → MongoDB pod backed by a persistent volume.

---

## 🧰 Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,react,nodejs,express,mongodb,materialui,linux,bash&perline=10" alt="tech stack icons"/>
</p>

| Category | Tools |
|----------|-------|
| **Cloud** | Amazon EKS, Amazon ECR, AWS Application Load Balancer, IAM (IRSA / OIDC), EC2 |
| **Orchestration** | Kubernetes — Deployments, Services, Ingress, Secrets, PV / PVC, Namespaces, Probes |
| **Containers** | Docker (multi-service images) |
| **Frontend** | React 17, Material-UI, Axios |
| **Backend** | Node.js, Express, Mongoose, CORS |
| **Database** | MongoDB 4.4 (WiredTiger) |
| **CLI tooling** | `aws`, `eksctl`, `kubectl`, `helm` |

---

## 📂 Project Structure

```text
Three-Tier-Application/
├── Application-Code/
│   ├── frontend/                 # React UI (Material-UI, Axios)
│   │   ├── src/
│   │   │   ├── App.js            # To-Do UI
│   │   │   ├── Tasks.js          # State + CRUD handlers
│   │   │   └── services/taskServices.js   # API client (REACT_APP_BACKEND_URL)
│   │   └── Dockerfile
│   └── backend/                  # Express REST API
│       ├── index.js              # App entry, /ok health endpoint
│       ├── db.js                 # Mongo connection (env-driven, optional auth)
│       ├── models/task.js        # Mongoose schema
│       ├── routes/tasks.js       # CRUD routes
│       └── Dockerfile
├── Kubernetes-Manifests-file/
│   ├── Frontend/                 # deployment.yaml, service.yaml
│   ├── Backend/                  # deployment.yaml, service.yaml
│   ├── Database/                 # deployment, service, secrets, pv, pvc
│   └── ingress.yaml              # ALB ingress with path-based routing
├── Screenshot-proof/             # console + kubectl screenshots from the live deployment
├── Video-proof/                  # screen recording walkthrough
└── docs/
    └── banner.svg
```

---

## 📸 Proof of Work

Deployed on my own AWS account in Mumbai (`ap-south-1`): images pushed to my private ECR, running on an EKS cluster, and exposed through an ALB created by the Ingress.

🎬 **Screen recording:** [Video-proof/Three-tier-app.mp4](Video-proof/Three-tier-app.mp4)

<table>
<tr><td align="center" width="50%"><a href="Screenshot-proof/01-ecr-private-repositories.png"><img src="Screenshot-proof/01-ecr-private-repositories.png" alt="Private Amazon ECR repositories for the frontend and backend images"/></a><br/><sub>Private Amazon ECR repositories for the frontend and backend images</sub></td><td align="center" width="50%"><a href="Screenshot-proof/02-eks-cluster-active.png"><img src="Screenshot-proof/02-eks-cluster-active.png" alt="EKS cluster <code>three-tier-cluster</code> active (Kubernetes 1.37)"/></a><br/><sub>EKS cluster <code>three-tier-cluster</code> active (Kubernetes 1.37)</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/03-kubectl-get-pods.png"><img src="Screenshot-proof/03-kubectl-get-pods.png" alt="All pods running in the <code>three-tier</code> namespace: 2× API, frontend, MongoDB"/></a><br/><sub>All pods running in the <code>three-tier</code> namespace: 2× API, frontend, MongoDB</sub></td><td align="center" width="50%"><a href="Screenshot-proof/04-kubectl-get-deployments.png"><img src="Screenshot-proof/04-kubectl-get-deployments.png" alt="Deployments ready: api 2/2, frontend 1/1, mongodb 1/1"/></a><br/><sub>Deployments ready: api 2/2, frontend 1/1, mongodb 1/1</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/05-kubectl-get-services.png"><img src="Screenshot-proof/05-kubectl-get-services.png" alt="ClusterIP services: api :3500, frontend :3000, mongodb-svc :27017"/></a><br/><sub>ClusterIP services: api :3500, frontend :3000, mongodb-svc :27017</sub></td><td align="center" width="50%"><a href="Screenshot-proof/06-kubectl-get-ingress.png"><img src="Screenshot-proof/06-kubectl-get-ingress.png" alt="Ingress <code>mainlb</code> (class <code>alb</code>) with its ALB address"/></a><br/><sub>Ingress <code>mainlb</code> (class <code>alb</code>) with its ALB address</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/07-alb-created-by-ingress.png"><img src="Screenshot-proof/07-alb-created-by-ingress.png" alt="Internet-facing ALB provisioned by the AWS Load Balancer Controller across 3 AZs"/></a><br/><sub>Internet-facing ALB provisioned by the AWS Load Balancer Controller across 3 AZs</sub></td><td align="center" width="50%"><a href="Screenshot-proof/08-alb-listeners-and-rules.png"><img src="Screenshot-proof/08-alb-listeners-and-rules.png" alt="ALB HTTP:80 listener with path-based routing rules"/></a><br/><sub>ALB HTTP:80 listener with path-based routing rules</sub></td></tr>
<tr><td align="center" width="50%"><a href="Screenshot-proof/09-alb-target-groups.png"><img src="Screenshot-proof/09-alb-target-groups.png" alt="IP-mode target groups for the API (3500) and frontend (3000)"/></a><br/><sub>IP-mode target groups for the API (3500) and frontend (3000)</sub></td><td align="center" width="50%"><a href="Screenshot-proof/10-todo-app-live.png"><img src="Screenshot-proof/10-todo-app-live.png" alt="The To-Do app live through the ALB"/></a><br/><sub>The To-Do app live through the ALB</sub></td></tr>
</table>

---

## ☸️ Kubernetes Design

Design decisions worth highlighting:

- **🧩 Namespace isolation:** all resources live in the `three-tier` namespace.
- **🔁 Zero-downtime rollouts:** frontend and API use `RollingUpdate` with `maxSurge: 1` / `maxUnavailable: 25%`.
- **❤️ Self-healing:** the API defines **liveness** and **readiness** probes on `GET /ok`, so Kubernetes restarts unhealthy pods and only sends traffic to ready ones.
- **📈 High availability:** the API tier runs **2 replicas** behind a `ClusterIP` Service.
- **🔐 Secret management:** MongoDB credentials are stored in a Kubernetes `Secret` and injected through `secretKeyRef`, not hard-coded in the images.
- **💾 Data persistence:** MongoDB mounts a `PersistentVolumeClaim`, so tasks survive pod restarts.
- **🔒 Private database:** MongoDB is reachable only inside the cluster (`ClusterIP`). Only the Ingress is public.
- **⚖️ Layer-7 routing:** one ALB with path rules (`/` → frontend, `/api` → backend) and `target-type: ip`, which sends traffic straight to pod IPs.
- **📦 Private registry:** images are pulled from **Amazon ECR** using an `imagePullSecret`.

---

## 🚀 Deployment Guide

> Replace `<REGION>`, `<ACCOUNT_ID>` and `<CLUSTER_NAME>` with your own values.

### 1️⃣ Prerequisites

| Tool | Purpose |
|------|---------|
| AWS account + IAM user/role | EKS, ECR, ALB permissions |
| `aws` CLI v2 | AWS authentication |
| `docker` | Build images |
| `kubectl` | Manage the cluster |
| `eksctl` | Create the EKS cluster |
| `helm` | Install the AWS Load Balancer Controller |

### 2️⃣ Build & push images to ECR

```bash
aws ecr create-repository --repository-name frontend --region <REGION>
aws ecr create-repository --repository-name backend  --region <REGION>

aws ecr get-login-password --region <REGION> | \
  docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com

docker build -t <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/frontend:latest Application-Code/frontend
docker build -t <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/backend:latest  Application-Code/backend
docker push <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/frontend:latest
docker push <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/backend:latest
```

> Update the `image:` fields in `Frontend/deployment.yaml` and `Backend/deployment.yaml` to point at your registry.

### 3️⃣ Create the EKS cluster

```bash
eksctl create cluster --name <CLUSTER_NAME> --region <REGION> \
  --node-type t3.medium --nodes-min 2 --nodes-max 2
aws eks update-kubeconfig --region <REGION> --name <CLUSTER_NAME>
kubectl get nodes
```

### 4️⃣ Install the AWS Load Balancer Controller

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json

eksctl utils associate-iam-oidc-provider --region <REGION> --cluster <CLUSTER_NAME> --approve
eksctl create iamserviceaccount --cluster <CLUSTER_NAME> --region <REGION> \
  --namespace kube-system --name aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy --approve

helm repo add eks https://aws.github.io/eks-charts && helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=<CLUSTER_NAME> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
kubectl get deployment -n kube-system aws-load-balancer-controller
```

### 5️⃣ Deploy the application

```bash
kubectl create namespace three-tier

kubectl create secret docker-registry ecr-registry-secret -n three-tier \
  --docker-server=<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region <REGION>)

cd Kubernetes-Manifests-file
kubectl apply -f Database/
kubectl apply -f Backend/
kubectl apply -f Frontend/
kubectl apply -f ingress.yaml

kubectl get pods,svc,ingress -n three-tier
```

Open the **ADDRESS** shown by `kubectl get ingress -n three-tier` (or point your domain's DNS record at it) and the To-Do app loads. 🎉

### 🧹 Cleanup (avoid AWS charges)

```bash
kubectl delete namespace three-tier
helm uninstall aws-load-balancer-controller -n kube-system
eksctl delete cluster --name <CLUSTER_NAME> --region <REGION>
```

---

## 🔌 REST API

Base path: `/api/tasks`

| Method | Endpoint | Description | Body |
|:------:|----------|-------------|------|
| `GET` | `/api/tasks` | List all tasks | — |
| `POST` | `/api/tasks` | Create a task | `{ "task": "Learn EKS" }` |
| `PUT` | `/api/tasks/:id` | Update a task | `{ "completed": true }` |
| `DELETE` | `/api/tasks/:id` | Delete a task | — |
| `GET` | `/ok` | Health check (used by K8s probes) | — |

**Environment variables (backend):** `MONGO_CONN_STR`, `USE_DB_AUTH`, `MONGO_USERNAME`, `MONGO_PASSWORD`, `PORT` (default `3500`)
**Environment variables (frontend):** `REACT_APP_BACKEND_URL`

---

## 💡 Key Learnings

- How **Ingress + AWS Load Balancer Controller** turn Kubernetes routing rules into a real AWS ALB, and why `target-type: ip` matters on EKS.
- Using **IRSA (IAM Roles for Service Accounts)** through an OIDC provider, so in-cluster controllers get AWS permissions without static keys.
- Why **readiness and liveness probes** are separate, and how they make rolling updates safe.
- Wiring **Secrets → environment variables** and keeping the database private behind a `ClusterIP` Service.
- Pulling from **private ECR** registries with `imagePullSecrets`.
- **Cost control:** cleaning up clusters, load balancers and volumes when you're done.

---

## 🗺️ Roadmap

- [ ] **Infrastructure as Code:** provision VPC + EKS with Terraform
- [ ] **CI/CD:** GitHub Actions / Jenkins pipeline to build, scan and push images
- [ ] **DevSecOps:** SonarQube, Trivy image scanning, OWASP dependency check
- [ ] **GitOps:** continuous delivery with ArgoCD
- [ ] **Observability:** Prometheus + Grafana via Helm
- [ ] **Hardening:** move secrets to AWS Secrets Manager (External Secrets), use EBS CSI `StorageClass` instead of `hostPath`, multi-stage Docker builds on a current Node LTS, HTTPS with ACM
- [ ] **Scaling:** Horizontal Pod Autoscaler for the API tier

---



<div align="center">

### 👨‍💻 Author

**Swapnil Aher**
*DevOps & Cloud Engineer*

[![GitHub](https://img.shields.io/badge/GitHub-Swapnilaher2004-181717?style=for-the-badge&logo=github)](https://github.com/Swapnilaher2004)

⭐ **If you found this project useful, consider giving it a star!** ⭐

</div>
