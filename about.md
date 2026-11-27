# 🛍️ EasyShop: Architecture Overview

EasyShop is a full-stack e-commerce app (**Next.js 14 + TypeScript + MongoDB**) packaged with the infrastructure and pipelines needed to run it on **AWS EKS**. This document explains how the pieces fit together: the application, the data model, the containers, the Kubernetes deployment, the AWS infrastructure and the CI/CD flow.

> Looking for setup commands? See [`README.md`](./README.md). For the Jenkins server setup, see [`JENKINS.md`](./JENKINS.md).

---

## 📑 Contents

1. [System at a Glance](#1-system-at-a-glance)
2. [Application Architecture](#2-application-architecture)
3. [Authentication Flow](#3-authentication-flow)
4. [Data Model](#4-data-model)
5. [State Management](#5-state-management)
6. [Container Architecture](#6-container-architecture)
7. [Kubernetes Architecture](#7-kubernetes-architecture)
8. [AWS Infrastructure](#8-aws-infrastructure)
9. [CI/CD Flow](#9-cicd-flow)
10. [Architecture Notes](#10-architecture-notes)
11. [Running Locally](#11-running-locally)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. System at a Glance

```mermaid
flowchart LR
    USER[Users] --> ING[NGINX Ingress<br/>TLS via cert-manager]

    subgraph AWS[AWS us-east-2]
        subgraph EKS[EKS cluster, namespace easyshop]
            ING --> SVC[easyshop-service<br/>NodePort 80 to 3000]
            SVC --> APP[easyshop pods x2 to 5<br/>Next.js standalone]
            APP --> MDB[(MongoDB<br/>StatefulSet)]
        end
        JK[Jenkins on EC2]
    end

    DEV[Developer] -->|git push| GH[(GitHub)]
    GH -->|webhook| JK
    JK -->|push images| DH[(Docker Hub)]
    JK -->|commit new image tag| GH
    GH -->|watched by| ARGO[Argo CD]
    ARGO -->|sync manifests| EKS
    DH -->|image pull| EKS
```

| Concern | How it is handled |
|---------|-------------------|
| Application | One Next.js project serves the UI and the API |
| Data | MongoDB, seeded by a migration job |
| Packaging | Multi-stage Docker images |
| Infrastructure | Terraform (VPC, EKS, Jenkins EC2) |
| Integration | Jenkins builds, tests, scans and pushes images |
| Delivery | Argo CD syncs the `kubernetes/` folder (GitOps) |
| Traffic and TLS | NGINX Ingress and cert-manager with Let's Encrypt |

---

## 2. Application Architecture

EasyShop follows a three-tier pattern, and the first two tiers live in the same Next.js codebase.

```mermaid
flowchart TB
    subgraph PT[Presentation tier, browser]
        direction TB
        PAGES[Pages and layouts<br/>App Router]
        COMP[Components<br/>cards, filters, forms, sliders]
        REDUX[Redux store<br/>auth, cart, sidebar]
        AX[Axios client<br/>fetchDataFromApi]
        PAGES --> COMP
        COMP --> REDUX
        COMP --> AX
    end

    subgraph AT[Application tier, Next.js server]
        direction TB
        MW[Middleware<br/>route protection]
        API[API routes<br/>auth, products, cart, orders]
        AUTHU[Auth utils<br/>JWT sign and verify]
        DBC[dbConnect<br/>cached connection]
        MODELS[Mongoose models<br/>User, Product, Cart, Order]
        MW --> API
        API --> AUTHU
        API --> DBC
        DBC --> MODELS
    end

    subgraph DT[Data tier]
        DB[(MongoDB)]
    end

    AX -->|HTTP /api| MW
    MODELS --> DB
```

### Layers and where they live

| Layer | Location | Responsibility |
|-------|----------|----------------|
| Pages | `src/app/**/page.tsx` | Routes: home, shops, products, checkout, profile, offers, contact, login, register |
| Components | `src/components/` | Reusable UI (cards, filters, forms, sliders, profile views) and shadcn-style `ui/` primitives |
| Client state | `src/lib/store.ts`, `src/lib/features/` | Redux Toolkit slices |
| API client | `src/lib/fetchDataFromApi.ts` | Axios instance that attaches the token and sends cookies |
| Middleware | `src/middleware.ts` | Redirects unauthenticated users away from `/checkout`, `/profile`, `/admin`, and non-admins away from `/admin` |
| API routes | `src/app/api/` | Business logic and validation |
| Auth utilities | `src/lib/auth/utils.ts` | Sign and verify JWTs (`jose`, HS256, 30-day expiry), `requireAuth`, `requireRole` |
| DB layer | `src/lib/db.ts`, `src/lib/models/` | Cached Mongoose connection and schemas |

### API surface

| Route | Purpose |
|-------|---------|
| `/api/auth/register`, `login`, `logout`, `me`, `check` | Account and session handling |
| `/api/products`, `/api/products/[productId]` | Product list and detail |
| `/api/products/featured`, `/api/products/books` | Featured products and books |
| `/api/singleProduct/[slug]` | Product by slug |
| `/api/cart`, `/api/cart/[productId]` | Server-side cart (requires login) |
| `/api/orders`, `/api/orders/[orderId]` | Orders (requires login) |

### Catalogue

Nine shop categories (gadgets, grocery, bakery, clothing, makeup, bags, furniture, books, medicine) are defined in `src/data/shops.json`. The seed file `.db/db.json` holds **516 products** and **4 users**, and `scripts/migrate-data.ts` loads it into MongoDB.

---

## 3. Authentication Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as Middleware
    participant L as /api/auth/login
    participant DB as MongoDB

    B->>L: POST email and password
    L->>DB: find user, select password
    DB-->>L: user with bcrypt hash
    L->>L: bcrypt compare
    L->>L: sign JWT with userId and role
    L-->>B: user, token, and HTTP-only cookie "token" (30 days)

    B->>M: GET /checkout or /profile
    M->>M: read token from Bearer header or cookie
    M->>M: verify JWT
    alt valid token
        M-->>B: allow request
    else missing or invalid
        M-->>B: redirect to /login?redirect=path
    end

    B->>M: POST /api/cart
    M->>M: verify JWT and pass user info on
    Note over M,DB: the route calls requireAuth, then reads or writes the cart for that user
```

- Passwords are hashed with **bcrypt** (salt rounds 10) and excluded from queries by default (`select: false`).
- Roles are `user` and `admin`; the middleware checks `role` for `/admin`.
- The token is accepted from an `Authorization: Bearer` header or the `token` cookie. The Axios client reads the cookie and adds the header.

---

## 4. Data Model

```mermaid
erDiagram
    USER ||--o| CART : has
    USER ||--o{ ORDER : places
    CART ||--o{ CART_ITEM : contains
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ CART_ITEM : "referenced by originalId"
    PRODUCT ||--o{ ORDER_ITEM : "referenced by id"

    USER {
        string name
        string email UK
        string password "bcrypt hash, hidden by default"
        string role "user or admin"
        string avatar
        array addresses
    }
    PRODUCT {
        string originalId UK
        string title
        string description
        number price
        number oldPrice
        array categories
        array image
        number rating
        number sales
        number amount
        string shop_category
        string unit_of_measure
        array colors
        array sizes
    }
    CART {
        string user UK
        number total "recalculated before save"
    }
    CART_ITEM {
        string product
        number quantity
        number price
    }
    ORDER {
        string user
        number total
        string status "pending to delivered or cancelled"
        object shippingAddress
        string paymentMethod
        string paymentStatus "pending, paid or failed"
    }
    ORDER_ITEM {
        string product
        number quantity
        number price
    }
```

Cart and order items are **embedded** in their parent documents. References to users and products are stored as strings rather than ObjectIds.

---

## 5. State Management

The Redux store (`src/lib/store.ts`) has three slices:

| Slice | Holds |
|-------|-------|
| `authSlice` | Current user and login state |
| `cartSlice` | `cartItems`, `wishlists`, cart-drawer open state, selected size, color and quantity |
| `sidebarSlice` | Sidebar and filter UI state |

`cartSlice` persists `cartItems` and `wishlists` to **`localStorage`**, so the cart survives a page refresh. A separate server-side cart exists behind `/api/cart` for logged-in users.

---

## 6. Container Architecture

### Image build (`Dockerfile`)

```mermaid
flowchart LR
    subgraph B[Stage 1: builder, node:18-alpine]
        B1[apk add python3 make g++] --> B2[npm ci] --> B3[copy source] --> B4[npm run build]
    end
    subgraph R[Stage 2: runner, node:18-alpine]
        R1[".next/standalone"] --> R2[".next/static"] --> R3["public/"] --> R4["node server.js on 3000"]
    end
    B4 -->|copy only build output| R1
```

`next.config.js` sets `output: 'standalone'`, so the runtime image contains the minimal server and no build tooling.

### Local stack (`docker-compose.yml`)

```mermaid
flowchart LR
    M[mongodb<br/>mongo:latest<br/>healthcheck] -->|service_healthy| G[migration<br/>seeds the database]
    G -->|service_completed_successfully| A[app<br/>Next.js on port 3000]
    V[(mongodb_data volume)] --- M
```

All three services share the `easyshop-network` network. The startup order is enforced with `depends_on` conditions, so the app never starts before the database is seeded.

---

## 7. Kubernetes Architecture

```mermaid
flowchart TB
    CI[ClusterIssuer<br/>letsencrypt-prod] -.->|issues TLS cert| ING

    subgraph NS[Namespace: easyshop]
        ING[Ingress<br/>NGINX, ssl-redirect] --> SVC[Service easyshop-service<br/>NodePort 80 to 3000]
        SVC --> DEP[Deployment easyshop<br/>2 replicas, probes, limits]
        HPA[HPA<br/>2 to 5 pods at 70 percent CPU] -.->|scales| DEP
        CM[ConfigMap easyshop-config] -.-> DEP
        SEC[Secret easyshop-secrets] -.-> DEP
        DEP --> MSVC[Service mongodb-service<br/>27017]
        MSVC --> STS[StatefulSet mongodb<br/>1 replica]
        STS --> PVC[PVC mongodb-pvc 5Gi]
        PVC --> PV[PV mongodb-pv<br/>hostPath]
        JOB[Job db-migration] -->|seeds data| MSVC
    end
```

| Manifest | Key settings |
|----------|--------------|
| `08-easyshop-deployment.yml` | 2 replicas, requests 256Mi / 200m CPU, limits 512Mi / 500m CPU, startup, readiness and liveness probes on `/` port 3000 |
| `11-hpa-yml` | Min 2, max 5 replicas, target 70% average CPU |
| `07-mongodb-statefulsets.yml` | 1 replica, requests 256Mi / 250m CPU, limits 512Mi / 500m CPU, data mounted at `/data/db` |
| `09-easyshop-service.yml` | NodePort 30000, port 80 to container port 3000 |
| `10-ingress.yml` | NGINX class, `proxy-body-size: 50m`, SSL redirect, TLS for the app host |
| `12-migration-job.yml` | One-time Job using the migration image, `restartPolicy: OnFailure` |

---

## 8. AWS Infrastructure

Provisioned by the Terraform files in `terraform/` (region **us-east-2**).

```mermaid
flowchart TB
    INET[Internet] --> IGW[Internet gateway]

    subgraph VPC[VPC 10.0.0.0/16, two AZs]
        subgraph PUB[Public subnets 10.0.1.0/24, 10.0.2.0/24]
            EC2[EC2 t3.medium Ubuntu 24.04<br/>Jenkins, Docker, Trivy,<br/>AWS CLI, Helm, kubectl]
            NAT[NAT gateway]
        end
        subgraph PRIV[Private subnets 10.0.3.0/24, 10.0.4.0/24]
            NODES[EKS managed node group<br/>SPOT t3.large, 1 to 3 nodes]
        end
        subgraph INTRA[Intra subnets 10.0.5.0/24, 10.0.6.0/24]
            CP[EKS control plane ENIs]
        end
    end

    IGW --> PUB
    NODES -->|outbound via| NAT
    CP --- NODES
    EC2 -.->|kubectl, aws eks| CP
```

| Terraform file | Creates |
|----------------|---------|
| `vpc.tf` | VPC, public, private and intra subnets, NAT gateway, load-balancer subnet tags |
| `eks.tf` | EKS cluster (module v19.15.1) with CoreDNS, kube-proxy, VPC CNI and one managed node group |
| `ec2.tf` | Key pair, security group (22, 80, 443, 8080), Jenkins EC2 instance with a 25 GB gp3 volume |
| `install_tools.sh` | User data that installs Java 21, Jenkins, Docker, Trivy, AWS CLI, Helm and kubectl |
| `outputs.tf` | Region, VPC ID, cluster name and endpoint, EC2 public IP, node public IPs |

---

## 9. CI/CD Flow

```mermaid
flowchart LR
    A[git push] --> B[GitHub webhook]
    B --> C[Jenkins pipeline]

    subgraph CI[Jenkinsfile stages]
        direction LR
        C1[Cleanup and clone] --> C2[Build app and<br/>migration images<br/>in parallel]
        C2 --> C3[Unit tests]
        C3 --> C4[Trivy scan]
        C4 --> C5[Push to Docker Hub<br/>tag = build number]
        C5 --> C6[Update image tag<br/>in kubernetes/]
    end

    C --> C1
    C6 --> D[(GitHub)]
    D --> E[Argo CD<br/>auto sync]
    E --> F[EKS cluster]
```

- **Continuous integration** is Jenkins: build, test, scan, push, then update the manifests.
- **Continuous delivery** is Argo CD: it watches the `kubernetes/` path and applies whatever Git says. Jenkins never connects to the cluster.
- Images are tagged with the Jenkins **build number**, so every deployment maps back to a specific pipeline run.

---

## 10. Architecture Notes

Design choices that shape how the system behaves:

- **Single deployable.** UI and API ship together as one standalone Next.js image, which keeps the pipeline and the Kubernetes setup simple.
- **GitOps delivery.** The cluster state is whatever is in `kubernetes/`, so rollbacks are a Git revert.
- **Ordered startup.** Compose uses health and completion conditions; Kubernetes uses a separate migration Job and health probes.
- **Autoscaling.** The HPA scales the app between 2 and 5 pods on CPU.

Things worth knowing about the current implementation:

- **`JWT_SECRET` has a fallback value** (`your-jwt-secret-key`) in `src/lib/auth/utils.ts` if the variable is unset. Always set it explicitly.
- **MongoDB runs as a single replica** with a `hostPath` volume, so its data lives on one node. It is fine for a demo, but not for production.
- **`src/lib/models/cart.ts` calls `drop()` on the `carts` collection** when the module loads. This can delete stored carts on a restart. Remove that line if you want carts to persist.
- **The cart exists in two places:** `localStorage` through Redux, and the server through `/api/cart`.
- **No automated tests are included.** The Jenkins "Run Unit Tests" stage calls the shared library, but this repository contains no test files.

---

## 11. Running Locally

```bash
git clone https://github.com/imVikash-ai/e-commerce-app.git
cd e-commerce-app
```

Create `.env.local`:

```env
MONGODB_URI=mongodb://easyshop-mongodb:27017/easyshop
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXTAUTH_SECRET=<openssl rand -base64 32>
JWT_SECRET=<openssl rand -hex 32>
```

```bash
docker compose up -d       # start mongodb, migration, app
docker compose logs -f     # follow logs
docker compose down        # stop
```

Open **http://localhost:3000**.

---

## 12. Troubleshooting

| Problem | What to check |
|---------|---------------|
| Can't reach MongoDB | `docker ps` to confirm the container is running, `docker logs easyshop-mongodb`, `docker network inspect easyshop-network` |
| App not reachable | `docker logs easyshop`, and make sure nothing else is using port 3000 |
| Migration fails | Confirm MongoDB is healthy and that `MONGODB_URI` in `.env.local` is correct (`docker logs easyshop-migration`) |
| "Dynamic server usage" warnings during build | Expected for dynamic routes and API endpoints; they don't affect the running app |
| Strange build errors | Delete the `.next` folder and rebuild |
| Docker build fails at `npm ci` | `npm ci` needs a lockfile named `package-lock.json`; this repo's file is currently named `package-locj.json` |
| Certificate not issued | `kubectl get certificate -n easyshop`, `kubectl get challenges -n easyshop`, `kubectl logs -n cert-manager -l app=cert-manager` |