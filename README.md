# 🛍️ EasyShop: E-commerce Platform with an End-to-End DevOps Pipeline

![Next.js](https://img.shields.io/badge/Next.js-14.1.0-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat-square&logo=typescript)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-green?style=flat-square&logo=mongodb)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white)

EasyShop is a full-stack e-commerce app built with **Next.js 14, TypeScript and MongoDB**. This repository also contains everything needed to ship it: **Dockerfiles, a Docker Compose stack, Terraform for AWS (VPC + EKS + a Jenkins server), a Jenkins CI pipeline, Kubernetes manifests, and an Argo CD GitOps workflow with HTTPS via cert-manager.**

![EasyShop deployed](./public/Deployed.png)

---

## 📑 Table of Contents

- [Features](#-features)
- [Application Architecture](#-application-architecture)
- [DevOps Architecture](#-devops-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start with Docker Compose](#-quick-start-with-docker-compose)
- [Environment Variables](#-environment-variables)
- [Docker Images](#-docker-images)
- [Infrastructure with Terraform](#-infrastructure-with-terraform)
- [CI: Jenkins Pipeline](#-ci-jenkins-pipeline)
- [CD: Argo CD and Kubernetes](#-cd-argo-cd-and-kubernetes)
- [Ingress and HTTPS](#-ingress-and-https)
- [Local Development](#-local-development)
- [Before You Deploy](#-before-you-deploy)

---

## ✨ Features

- **9 shop categories:** gadgets, grocery, bakery, clothing, makeup, bags, furniture, books, medicine
- **Product browsing:** category pages, filters (price, colors), sorting, search, pagination, featured products and offers
- **Authentication:** register, login and logout with JWT; middleware protects `/checkout`, `/profile` and `/admin`
- **Cart:** managed with Redux Toolkit and backed by API routes
- **Checkout and orders:** checkout flow, order history and order details
- **User profile:** profile form, change password and wishlist
- **Dark and light theme**, responsive layout with a mobile menu and bottom navigation
- **Seed data:** 516 products and 4 users, loaded into MongoDB by a migration script (`.db/db.json`)

---

## 🏗️ Application Architecture

EasyShop is a three-tier app, and the frontend and backend live in the same Next.js project.

```mermaid
flowchart LR
    U[Browser] --> N[Next.js App Router<br/>React + Redux]
    N --> A[Next.js API Routes<br/>auth, cart, orders, products]
    A --> M[Mongoose models<br/>user, product, cart, order]
    M --> DB[(MongoDB)]
```

| API route | Purpose |
|-----------|---------|
| `/api/auth/register`, `login`, `logout`, `me`, `check` | Authentication |
| `/api/products`, `/api/products/[productId]` | Product listing and detail |
| `/api/products/featured`, `/api/products/books` | Featured products and books |
| `/api/singleProduct/[slug]` | Single product by slug |
| `/api/cart`, `/api/cart/[productId]` | Cart operations |
| `/api/orders`, `/api/orders/[orderId]` | Orders |

---

## 🔄 DevOps Architecture

```mermaid
flowchart LR
    DEV[Developer push] --> J

    subgraph CI[CI: Jenkins on EC2]
        direction TB
        J[Clone repo] --> B[Build app and migration images<br/>in parallel]
        B --> T[Unit tests]
        T --> S[Trivy security scan]
        S --> P[Push to Docker Hub<br/>in parallel]
        P --> U[Update image tags in<br/>kubernetes/ manifests]
    end

    U --> G[(GitHub repo)]
    G --> AC[Argo CD<br/>automatic sync]

    subgraph EKS[AWS EKS cluster]
        AC --> D[easyshop Deployment<br/>+ HPA]
        D --> MG[(MongoDB StatefulSet)]
        ING[NGINX Ingress<br/>+ cert-manager TLS] --> D
    end

    USER[Users] --> ING
```

The flow is GitOps: Jenkins never touches the cluster. It builds and pushes images, then commits the new image tag to `kubernetes/`. Argo CD watches that folder and syncs the cluster.

---

## 🧰 Tech Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Radix UI, Framer Motion, React Hook Form + Zod |
| State | Redux Toolkit, React Redux |
| Backend | Next.js API routes, Mongoose, bcryptjs, jsonwebtoken, jose, next-auth |
| Database | MongoDB |
| Containers | Docker (multi-stage builds), Docker Compose |
| CI | Jenkins (declarative pipeline + shared library), Trivy |
| CD | Argo CD, Kubernetes manifests |
| Infrastructure | Terraform, AWS (VPC, EKS, EC2) |
| Networking and TLS | NGINX Ingress Controller, cert-manager, Let's Encrypt |

---

## 📁 Project Structure

```
.
├── src/
│   ├── app/                    # Pages and API routes (App Router)
│   │   ├── api/                  # auth, cart, orders, products
│   │   ├── (auth)/               # login, register
│   │   ├── checkout/ · profile/ · shops/ · products/ · offers/ · contact/
│   ├── components/             # UI, cards, filters, forms, sliders, profile
│   ├── lib/                    # db connection, auth utils, Mongoose models, Redux store
│   ├── data/                   # categories, colors, shops
│   └── middleware.ts           # route protection
├── public/                     # product, banner and category images
├── scripts/
│   ├── migrate-data.ts         # seeds MongoDB from .db/db.json
│   └── Dockerfile.migration    # image that runs the migration
├── .db/db.json                 # seed data: 516 products, 4 users
│
├── Dockerfile                  # production image (multi-stage)
├── Dockerfile.dev              # alternative multi-stage image with extra env settings
├── docker-compose.yml          # mongodb + migration + app
├── ecosystem.config.cjs        # PM2 cluster config
├── Jenkinsfile                 # CI pipeline
├── JENKINS.md                  # Jenkins setup guide
│
├── kubernetes/                 # manifests applied by Argo CD
│   ├── 00-cluster-issur.yaml     # Let's Encrypt ClusterIssuer
│   ├── 01-namespace.yml
│   ├── 02-mongodb-pv.yaml · 03-mongodb-pvc.yml
│   ├── 04-configmap.yml · 05-secrets.yml
│   ├── 06-mongodb-service.yml · 07-mongodb-statefulsets.yml
│   ├── 08-easyshop-deployment.yml · 09-easyshop-service.yml
│   ├── 10-ingress.yml · 11-hpa-yml
│   └── 12-migration-job.yml
│
└── terraform/
    ├── provider.tf · versions.tf · variables.tf · outputs.tf
    ├── vpc.tf                  # VPC with public, private and intra subnets
    ├── eks.tf                  # EKS cluster and managed node group
    ├── ec2.tf                  # Jenkins / bastion EC2 instance
    └── install_tools.sh        # EC2 user data: Jenkins, Docker, Trivy, AWS CLI, Helm, kubectl
```

---

## 🚀 Quick Start with Docker Compose

**Requirement:** Docker. You don't need Node.js or MongoDB installed.

**1. Clone the repository**

```bash
git clone https://github.com/imVikash-ai/e-commerce-app.git
cd e-commerce-app
```

**2. Create `.env.local`** in the project root (see [Environment Variables](#-environment-variables)):

```env
MONGODB_URI=mongodb://easyshop-mongodb:27017/easyshop
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXTAUTH_SECRET=<output of: openssl rand -base64 32>
JWT_SECRET=<output of: openssl rand -hex 32>
```

**3. Start everything**

```bash
docker compose up -d        # start
docker compose logs -f      # follow logs
docker compose down         # stop
```

Open **http://localhost:3000**.

Compose starts three services in order:

| Service | Image / build | Role |
|---------|---------------|------|
| `mongodb` | `mongo:latest` | Database, with a `mongosh` ping healthcheck and the `mongodb_data` volume |
| `migration` | `scripts/Dockerfile.migration` | Seeds the database. Starts only after MongoDB is **healthy** |
| `app` | `Dockerfile` | The Next.js app on port 3000. Starts only after the migration **completes successfully** |

<details>
<summary><b>Run the containers manually instead of Compose</b></summary>

```bash
docker network create easyshop-network

docker run -d --name easyshop-mongodb --network easyshop-network \
  -p 27017:27017 -v mongodb_data:/data/db mongo:latest

docker build -t easyshop .
docker build -t easyshop-migration -f scripts/Dockerfile.migration .

docker run --rm --network easyshop-network --env-file .env.local easyshop-migration

docker run -d --name easyshop --network easyshop-network \
  -p 3000:3000 --env-file .env.local easyshop:latest
```
</details>

---

## 🔐 Environment Variables

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB connection string (`mongodb://easyshop-mongodb:27017/easyshop` in Compose, `mongodb://mongodb-service:27017/easyshop` in Kubernetes) |
| `NEXTAUTH_URL` | Public URL of the app |
| `NEXT_PUBLIC_API_URL` | Public URL of the API, for example `http://localhost:3000/api` |
| `NEXTAUTH_SECRET` | NextAuth secret: `openssl rand -base64 32` |
| `JWT_SECRET` | JWT signing secret: `openssl rand -hex 32` |

---

## 🐳 Docker Images

| File | What it builds |
|------|----------------|
| `Dockerfile` | **Multi-stage** production image on `node:18-alpine`. The `builder` stage runs `npm ci` and `npm run build`. The `runner` stage copies only the Next.js **standalone** output, static files and `public/`, and runs `node server.js` on port 3000. |
| `Dockerfile.dev` | A similar multi-stage image that disables Next.js telemetry, sets `NEXT_PUBLIC_API_URL` at build time and binds to `0.0.0.0`. |
| `scripts/Dockerfile.migration` | Runs `scripts/migrate-data.ts` with `ts-node` to seed MongoDB. Also used as the Kubernetes migration Job image. |

`next.config.js` sets `output: 'standalone'`, which is what keeps the runtime image small. `.dockerignore` excludes `node_modules`, `.next`, env files, `.git` and markdown files from the build context.

---

## ☁️ Infrastructure with Terraform

The `terraform/` folder creates the AWS infrastructure in **us-east-2**.

| File | Resources |
|------|-----------|
| `vpc.tf` | VPC `10.0.0.0/16` across 2 AZs with public, private and intra subnets and a NAT gateway. Subnets are tagged for load balancers. |
| `eks.tf` | EKS cluster (`terraform-aws-modules/eks` v19.15.1) with CoreDNS, kube-proxy and VPC CNI add-ons, and a managed node group of **SPOT** `t3.large` nodes (desired 2, min 1, max 3, 35 GB disk) |
| `ec2.tf` | Ubuntu 24.04 `t3.medium` instance (25 GB gp3) named `Jenkins-Automate`, with a key pair and a security group for ports 22, 80, 443 and 8080 |
| `install_tools.sh` | EC2 user data that installs **Java 21, Jenkins, Docker, Trivy, AWS CLI, Helm and kubectl**, and adds the `jenkins` user to the `docker` group |
| `outputs.tf` | Region, VPC ID, EKS cluster name and endpoint, EC2 public IP, EKS node public IPs |

**Prerequisites:** [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.3 and the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured with `aws configure` (an IAM user with programmatic access).

```bash
cd terraform

ssh-keygen -f terra-key          # creates terra-key and terra-key.pub (ec2.tf reads terra-key.pub)
chmod 400 terra-key

terraform init
terraform plan
terraform apply                  # type "yes" to confirm
```

Connect to the server and the cluster:

```bash
ssh -i terra-key ubuntu@<public-ip>

aws eks --region <region> update-kubeconfig --name <eks-cluster-name>
kubectl get nodes
```

Use the region and cluster name that Terraform prints in its outputs.

---

## 🔧 CI: Jenkins Pipeline

Jenkins runs on the EC2 instance that Terraform creates. The full setup guide is in [`JENKINS.md`](./JENKINS.md). The pipeline is the [`Jenkinsfile`](./Jenkinsfile), which uses a **Jenkins shared library** for its steps.

| # | Stage | What happens |
|---|-------|--------------|
| 1 | Cleanup Workspace | Cleans the Jenkins workspace |
| 2 | Clone Repository | Checks out this repo |
| 3 | Build Docker Images | Builds the **app** and **migration** images **in parallel** |
| 4 | Run Unit Tests | Calls the shared library's `run_tests` step |
| 5 | Security Scan with Trivy | Scans the images with Trivy |
| 6 | Push Docker Images | Pushes both images to Docker Hub **in parallel**, tagged with the Jenkins `BUILD_NUMBER` |
| 7 | Update Kubernetes Manifests | Writes the new image tag into `kubernetes/` and commits it back to GitHub |

**Jenkins setup, in short**

1. Open `http://<public-ip>:8080` and unlock Jenkins with `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`.
2. Install the **Docker Pipeline** and **Pipeline View** plugins.
3. Add two *Username with password* credentials under **Manage Jenkins → Credentials**: `github-credentials` and `docker-hub-credentials`.
4. Add the shared library under **Manage Jenkins → System → Global Pipeline Libraries** (name `Shared`, default version `main`, pointing at your `Jenkins-shared-libs` repo).
5. Create a **Pipeline** job named `EasyShop` using *Pipeline script from SCM* with script path `Jenkinsfile`, and enable *GitHub hook trigger for GITScm polling*.
6. In the `Jenkinsfile`, change `DOCKER_IMAGE_NAME` and `DOCKER_MIGRATION_IMAGE_NAME` to your Docker Hub username.
7. Add a GitHub webhook pointing to `http://<jenkins-url>:8080/github-webhook/`.

---

## 🚢 CD: Argo CD and Kubernetes

### Install Argo CD (from the bastion or any machine with `kubectl` access to the cluster)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd

# expose the UI
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
kubectl port-forward svc/argocd-server -n argocd <local-port>:443 --address=0.0.0.0 &

# initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Log in as `admin`, then click **New App** and use:

| Field | Value |
|-------|-------|
| Project | `default` |
| Sync policy | `Automatic` |
| Repository URL | this repo |
| Path | `kubernetes` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `easyshop` |

### Kubernetes manifests

| Manifest | What it defines |
|----------|-----------------|
| `01-namespace.yml` | `easyshop` namespace |
| `02-mongodb-pv.yaml` / `03-mongodb-pvc.yml` | 5 Gi persistent volume and claim for MongoDB |
| `04-configmap.yml` / `05-secrets.yml` | App configuration and secrets |
| `06-mongodb-service.yml` / `07-mongodb-statefulsets.yml` | MongoDB StatefulSet with CPU and memory requests and limits |
| `08-easyshop-deployment.yml` | App Deployment with **2 replicas**, resource limits, and **startup, readiness and liveness probes** on port 3000 |
| `09-easyshop-service.yml` | NodePort Service (80 → 3000, node port 30000) |
| `10-ingress.yml` | NGINX Ingress with TLS and SSL redirect |
| `11-hpa-yml` | **HorizontalPodAutoscaler**: 2 to 5 replicas at 70% average CPU |
| `12-migration-job.yml` | One-time Job that seeds the database |
| `00-cluster-issur.yaml` | cert-manager `ClusterIssuer` for Let's Encrypt (`letsencrypt-prod`) |

---

## 🔒 Ingress and HTTPS

**1. Install the NGINX Ingress Controller**

```bash
kubectl create namespace ingress-nginx
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install nginx-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --set controller.service.type=LoadBalancer
kubectl get svc -n ingress-nginx
```

**2. Install cert-manager**

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --version v1.12.0 --set installCRDs=true
kubectl get pods -n cert-manager
```

**3. Point your domain at the load balancer**

```bash
kubectl get svc nginx-ingress-ingress-nginx-controller -n ingress-nginx \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Create a **CNAME** record for your domain pointing to that hostname.

**4. Enable HTTPS**

- In `04-configmap.yml`, set `NEXT_PUBLIC_API_URL` and `NEXTAUTH_URL` to your `https://` domain.
- In `10-ingress.yml`, add the annotation `cert-manager.io/cluster-issuer: "letsencrypt-prod"`, set your hostname, and set the TLS `secretName` to `easyshop-tls`.

```bash
kubectl apply -f kubernetes/00-cluster-issuer.yaml    # file in the repo: 00-cluster-issur.yaml
kubectl apply -f kubernetes/04-configmap.yml
kubectl apply -f kubernetes/10-ingress.yml
```

**5. Check the certificate**

```bash
kubectl get certificate -n easyshop
kubectl describe certificate easyshop-tls -n easyshop
kubectl get challenges -n easyshop
kubectl logs -n cert-manager -l app=cert-manager
```

---

## 💻 Local Development

Requires Node.js 18+ and a running MongoDB.

```bash
npm install
# create .env.local as shown above, with MONGODB_URI pointing to your local MongoDB
npm run migrate      # seed the database
npm run dev          # http://localhost:3000
```

| Script | Command |
|--------|---------|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build (standalone output) |
| `npm run start` | Start the production build |
| `npm run lint` | Run ESLint |
| `npm run migrate` | Seed MongoDB from `.db/db.json` |

---

## ⚠️ Before You Deploy

- **Use your own secrets.** Generate fresh `NEXTAUTH_SECRET` and `JWT_SECRET` values with the `openssl` commands above. Don't reuse example values, and don't commit real secrets to `04-configmap.yml`, `05-secrets.yml` or `.env`.
- **Use your own images.** Update the image names in `08-easyshop-deployment.yml` and `12-migration-job.yml`, and in the `Jenkinsfile`, to your Docker Hub username.
- **Use your own domain** in `04-configmap.yml`, `10-ingress.yml` and `00-cluster-issur.yaml` (the Let's Encrypt contact email).
- **Restrict the security group** in `terraform/ec2.tf`. Ports 22 and 8080 are open to `0.0.0.0/0` by default.
- **Match the region and cluster name** in your `aws eks update-kubeconfig` command to the values Terraform outputs (`us-east-2` and `eks-cluster` by default).