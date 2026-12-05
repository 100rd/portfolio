# Igor Gerasimov — Technical Portfolio & Experience Deep Dive

**Platform Engineering Manager · Principal Platform Engineer**

- **Location:** Kraków, Poland (CET/CEST) · Remote (EU/US)
- **Email:** rrd308510@gmail.com
- **Certification:** AWS Solutions Architect — Professional (Active)
- **Languages:** English (Fluent) · Ukrainian (Native) · Russian (Native)

[GitHub](https://github.com/100rd) | [LinkedIn](https://www.linkedin.com/in/gigor123/) | [Platform Design](https://github.com/100rd/platform-design) | [Trading Platform IaC](https://github.com/100rd/aws-trading-platform)

---

## Summary

Platform Engineering Manager and Principal Infrastructure Engineer with 14+ years of experience building, scaling, and leading cloud and bare-metal platforms across fintech, low-latency trading, crypto, edge computing, and AdTech.

I operate at the intersection of hands-on architecture and engineering leadership — leading teams of up to 12 engineers while setting org-wide platform strategy, governance, and developer experience. This repository serves as the **technical companion** to my CV and LinkedIn, linking outcomes directly to architecture artifacts, IaC modules, Kubernetes operators, and GitOps pipelines.

---

## Technical Showcase & Code Index

### Featured Repositories
- [**platform-design**](https://github.com/100rd/platform-design) — Three-tier transaction analytics & platform reference architecture (AWS control plane across 4 EU regions + UK bare-metal + edge): 143 Terraform modules, 158 Terragrunt catalog units, 57 ADRs, 35 CI/CD & policy workflows, `platform-contracts/`, agentic `ai-sre/`, and custom Go DNS failover controllers.
- [**aws-trading-platform**](https://github.com/100rd/aws-trading-platform) — Cell-based multi-region AWS trading infrastructure scaffold: Terragrunt, EKS, Transit Gateway peering, Global Accelerator, Aurora Global DB, NATS JetStream, and ArgoCD App-of-Apps.
- [**advanced-gitops-experiments**](https://github.com/100rd/advanced-gitops-experiments) — Multi-stage GitOps and progressive delivery patterns using ArgoCD and Kargo.
- [**shared-actions**](https://github.com/100rd/shared-actions) — Reusable GitHub Actions workflows for standardized platform delivery.

### Hands-On Examples in This Repository

| Area | Path | What’s Inside |
|------|------|---------------|
| **GitOps (ArgoCD & Flux)** | [`ciCd/argocd/`](ciCd/argocd/) · [`ciCd/flux/`](ciCd/flux/) | Multi-region ArgoCD application layouts (`eu-central-1`, `ca-central-1`, `sa-east-1`), Helm charts, Flux GitOps config |
| **CI Workflows** | [`ciCd/github/`](ciCd/github/) | GitHub Actions delivery and validation pipelines |
| **Terraform & Terragrunt** | [`terraform/terragrunt/`](terraform/terragrunt/) · [`terraform/`](terraform/) | Multi-environment Terragrunt structures and microservices platform IaC |
| **Custom K8s Operator** | [`kubernetes/gaming-operator/`](kubernetes/gaming-operator/) | Kubernetes operator architecture and manifests |
| **Observability Design** | [`design/casino-observability/`](design/casino-observability/) | High-throughput observability architecture design |
| **Platform Engineering Notes** | [`docs/platform-engineering.md`](docs/platform-engineering.md) | Platform engineering patterns and practices |

---

## Experience (Outcomes + Technical Depth)

### Principal Platform Engineer / Platform Engineering Lead — Bolt Financial
*Mar 2023 – Present · Kraków, Poland (Remote) · Team: 12 engineers*

Leading platform engineering for Bolt’s internal investment and low-latency trading division (non-public product line alongside core checkout fintech) as well as AI inference workloads.

- **Platform unification:** Consolidated 13 internal subprojects onto a single multi-account AWS Organization (`Management`, `Network`, `NonProd`, `Prod`, `DR`) deployed across 4 EU regions with SCPs, SSO, GuardDuty, and Transit Gateway networking.
- **Hybrid compute & reliability:** Architected EKS and bare-metal Kubernetes platforms for AI inference, low-latency trading analytics, and high-throughput services, complemented by custom Go controllers for DNS monitoring and automated failover.
- **FinOps & autoscaling:** Cut compute spend by ~20% via Karpenter/KEDA autoscaling, Spot/Graviton profiling, and workload right-sizing.
- **GitOps & DevEx:** Built multi-stage GitOps delivery (`GitHub Actions → ArgoCD → Kargo`) and 12-Factor service templates covering application code, config, and AI model promotion.
- **Security & observability:** Achieved SOC2/ISO27001 platform readiness (`Vault`, `External Secrets`, `SOPS`, `OPA/Gatekeeper`, `Checkov`) and deployed multi-layer SLO-based observability (`Grafana`, `Loki`, `Tempo`, `Mimir`, `OpenTelemetry`, `Pyroscope`).
- **Leadership & AI tooling:** Led 12 engineers (hiring, mentoring, RFC/ADR governance, blameless post-mortems) and integrated agentic AI workflows (`LangGraph`/`Langfuse`) into platform operations.

*Deep technical stack:* AWS, Bare-Metal, Kubernetes (EKS), Terraform, Terragrunt (Gruntwork patterns), Karpenter, KEDA, ArgoCD, Kargo, GitHub Actions, Cilium, Istio, Vault, OPA/Gatekeeper, Grafana/Loki/Tempo/Mimir/OTel/Pyroscope, Go, Python, LangGraph, Langfuse.

---

### Senior DevOps Engineer / Team Lead — Celsius Network
*Jan 2021 – Feb 2023 · Remote · Team: 6 engineers*

Led a 6-engineer infrastructure team operating a high-load crypto-finance platform through peak growth and operational wind-down.

- **Large-scale Kubernetes:** Scaled Kubernetes clusters up to **3,000+ nodes** for peak trading, staking, and blockchain workloads, including Solana and Ethereum validator and RPC nodes.
- **Account consolidation:** Migrated **~30 fragmented AWS accounts into 10** structured accounts, reducing operational complexity, blast radius, and cloud overhead.
- **CI & IaC velocity:** Reduced Terraform and CI execution times by **80%** through state/module decomposition and caching.
- **Resilience & security:** Implemented multi-region failover, incident response procedures, blameless post-mortems, IAM least-privilege hardening, network policies, Vault-managed secrets, and Checkov CI gates; owned the 1.5-year platform roadmap.

*Deep technical stack:* AWS, GCP, Kubernetes (EKS), Terraform, ArgoCD, Vault, Prometheus, Grafana, Kafka, Checkov.

---

### Principal Cloud & Migration Advisor — Cloud & Platform Advisory (Independent)
*Jan 2020 – Apr 2025 · Remote · Part-time / Advisory*

Independent cloud migration and platform architecture advisory for high-growth fintech and Web3 teams, including **Rarible** and **TheGuarantors**.

- Guided AWS/EKS cloud migrations, environment standardization, and 12-Factor microservices onboarding.
- Designed GitOps CI/CD workflows (`ArgoCD`, `Tekton`, `GitHub Actions`) and modular Terraform/Terragrunt structures with isolated state boundaries.
- Advised engineering leadership on platform team topology, hiring, and operational readiness.

---

### Senior DevOps Engineer / Team Lead — Hivecell
*Feb 2018 – Dec 2020 · Remote · Team: 4 engineers*

Led a 4-engineer DevOps team building multi-cloud and bare-metal/ARM64 edge-computing infrastructure.

- Architected Kubernetes clusters across AWS, IBM Cloud, and bare-metal/ARM64 nodes with Cilium networking and Istio service mesh.
- Built GitOps/Helm delivery pipelines with ephemeral preview environments and blue-green testing across microservices.
- Implemented SLO-based monitoring (`Prometheus`/`Grafana`), structured RCA frameworks, and personalized engineer growth plans.

---

### Senior DevOps Engineer — StrikeAd by Sizmek
*Jul 2014 – Jan 2018 · Kraków, Poland*

Core infrastructure engineer for a high-throughput mobile AdTech/RTB platform serving billions of daily ad requests (acquired by Sizmek in 2015).

- Operated and scaled AWS and Kubernetes infrastructure (~250-node baseline with elastic peak scaling) under strict RTB latency budgets.
- Implemented zero-downtime blue-green deployment pipelines.
- Reduced build times from 20 to 3 minutes (**85% improvement**) and cut operational infrastructure costs by **25%**.

---

### DevOps Engineer — Dataxu
*Jan 2012 – Jun 2014 · Remote*

Infrastructure modernization for a programmatic advertising platform on AWS and bare-metal.

- Migrated configuration management from Puppet to Ansible and led early containerization initiatives (LXC / early Docker adoption from 2013).
- Built centralized log analytics (`Elasticsearch`, `Graylog`, `Kibana`) and deployed `GitLab CI` with optimized runners.

---

## Core Technical Stack

| Category | Technologies |
|---|---|
| **Cloud & Compute** | AWS (10+ yrs: Organizations, EKS, EC2, RDS, TGW, IAM/SSO, GuardDuty), Bare-Metal (Talos Linux, Cluster API, ARM64), GCP (working), Cloudflare |
| **Orchestration & Scaling** | Kubernetes (EKS, bare-metal, Kubespray — up to 3,000+ nodes), Karpenter, KEDA, HPA, WPA |
| **IaC & Policy** | Terraform, Terragrunt, OPA/Gatekeeper, Kyverno, Checkov, Conftest, Infracost |
| **GitOps & CI/CD** | GitHub Actions, ArgoCD, Kargo, Flux, Helm, Tekton, GitLab CI, Ansible |
| **Networking & Reliability** | Cilium, Istio, Transit Gateway, Route53/Cloudflare, Custom Go DNS Failover Controllers |
| **Observability & Security** | Prometheus, Grafana, Loki, Tempo, Mimir, OpenTelemetry, Pyroscope · Vault, External Secrets, SOPS, Cosign · SOC2 / ISO27001 |
| **AI & Languages** | Go, Python, Bash, HCL · vLLM, TensorRT-LLM, LangGraph, Langfuse |
