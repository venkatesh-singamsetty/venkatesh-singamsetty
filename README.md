# Hi there, I'm Venkatesh Singamsetty 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/venkatesh-singamsetty-471687a3)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:singamsetty.venkatesh7@gmail.com)

---

### 👨‍💻 About Me

Senior **Platform & DevOps Engineer** with **15+ years of experience** specializing in enterprise CI/CD platforms, Kubernetes/OpenShift operations, and cloud infrastructure in regulated financial environments.

- ⚡ Migrating **20,000+ repositories and Jenkins jobs** from GitHub Enterprise Server (GHES) to GitHub Enterprise Cloud (GHEC) using custom Probot automation.
- 🏗️ Operating **600+ Jenkins controllers** on **Red Hat OpenShift & Kubernetes** with **Jenkins Configuration as Code (JCasC)** and **Argo CD**.
- ⚙️ Automating infrastructure provisioning and lifecycle management across Linux fleets using **Terraform**, **Ansible**, and **Chef**.
- 📦 Provisioned multi-region **JFrog Artifactory SaaS** (AWS US-East & US-West) with **Terraform**.
- 💡 Built standardized declarative CI/CD shared libraries, self-service developer tooling, and security guardrails to accelerate safe enterprise delivery.
- 📈 Implemented observability, alerting, and FinOps guardrails with **Datadog** and **AWS CloudWatch** to improve reliability and optimize cloud spend.
- 💬 Ask me about: **Enterprise CI/CD & Jenkins at scale, GitOps, Kubernetes/OpenShift governance, DevSecOps, Cloud FinOps, and Observability**.

---

### 🛠️ Tech Stack & Tooling

```text
CI/CD & GitOps         : Enterprise Jenkins (JCasC, Shared Libraries), GitHub Actions, Argo CD, Probot
Cloud & IaC            : AWS, Terraform, Ansible, Chef
Containers & Platform  : Kubernetes, Red Hat OpenShift, Docker, Helm
Artifacts & Registries : JFrog Artifactory SaaS (Multi-Region), Sonatype Nexus, Nginx
Security & DevSecOps   : HashiCorp Vault, Cycode, JFrog Xray, Nexus Lifecycle, CodeQL, OWASP ZAP, Trivy, GitLeaks, Syft SBOM
Observability & FinOps : Datadog, AWS CloudWatch, X-Ray, ELK Stack, AWS Budgets
Languages              : Groovy (Jenkins DSL), Python, Bash/Shell, Go, TypeScript, Node.js, SQL
AI & MLOps             : Model Context Protocol (MCP), LangGraph, pgvector, XGBoost, MLflow, DVC
```

<p align="left">
  <img src="https://skillicons.dev/icons?i=jenkins,aws,terraform,kubernetes,openshift,argocd,docker,githubactions" alt="CI/CD and Cloud" /><br/>
  <img src="https://skillicons.dev/icons?i=python,bash,go,nodejs,ts,postgres,ansible,linux" alt="Languages and Systems" />
</p>

---

### 🚀 Featured Open-Source Project

#### 🏏 [CricScore — Real-Time Cricket Match Engine](https://github.com/venkatesh-singamsetty/cricscore) · [Live App](https://cricscore.venkateshsingamsetty.com)

A cloud-native, real-time cricket scoring and match analytics platform engineered with **AWS Serverless**, **Aiven PostgreSQL 16 (`pgvector`)**, **Agentic AI (MCP + RAG)**, and **Serverless MLOps**, running both `dev` and `prod` environments for **~$1/month** on AWS.

- **⚡ Real-Time Dual-Path Fan-Out:** 9 AWS Lambdas (`Node.js 24` + Python 3.12 container) decouple sub-second spectator WebSocket pushes (**SNS → `broadcaster` → API Gateway WS**) from ordered ACID persistence (**SQS FIFO → `storage-worker` → PostgreSQL**).
- **🤖 Agentic AI & Vector RAG (In-Memory MCP):** Coordinates 4 specialist tools over `InMemoryTransport` (read-only match SQL, `pgvector` HNSW tournament rulebook RAG with citations, Open-Meteo hourly weather & DLS advisories, and 2-step GitHub issue filing) alongside deterministic Player of the Match scoring.
- **🧠 Serverless MLOps & Live Win Probability:** DVC-tracked Cricsheet archives (`786K+` deliveries) and an 8-model MLflow benchmark promoting **XGBoost `v2.2.0`** blended with Markov Chain DP & DLS par targets — serving from a decoupled S3 model registry (~5s rollbacks) and a single `~309 MB` `xgboost-cpu` ECR container.
- **🛡️ Immutable DevSecOps & FinOps (`~$1/mo`):** Keyless GitHub Actions OIDC, build-once SHA-256 `dev` → manual `prod` promotion with ~60s tag-based rollback, **409 unit + 15 Playwright E2E tests**, 7 automated security scanners (GitLeaks, Checkov, Trivy, CodeQL, `npm audit`, OWASP ZAP, Syft SBOM), and tiered S3/ECR/7-day CloudWatch cost guardrails.

---

### 📜 Certifications & Training

- **Generative AI & Agentic AI with Python** — Naresh IT
- **AWS Certified AI Practitioner**
- **AWS Certified Solutions Architect – Associate**
- **HashiCorp Certified Terraform Associate**
- **Jenkins Certified Administrator (CJA)**
- **Certified Kubernetes Administrator (CKA)**
