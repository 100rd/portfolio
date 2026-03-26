# Igor Gerasimov

**Principal DevOps / Platform Engineer**

- **Email:** rrd308510@gmail.com
- **Location:** Remote (EU/US)
- **Languages:** English · Ukrainian · Russian

[GitHub](https://github.com/IgorGerasimow) | [LinkedIn](https://www.linkedin.com/in/igor-gerasimov-a0bb6b26b/) | [Platform Design](https://github.com/IgorGerasimow/platform-design)

---

## Summary

Principal-level infrastructure engineer with 13+ years of experience building and operating high-load distributed systems across AI, blockchain, HFT, and AdTech. Specialize in transforming complex infrastructure into stable, scalable platforms — Kubernetes clusters scaled to 3,000+ nodes, multi-account AWS organizations, and GitOps pipelines serving hundreds of microservices. Led teams of up to 12 engineers, drove org-wide platform strategy, and built developer experience that makes the right thing the easy thing.

**AWS Solutions Architect — Professional**

---

## Experience

### Principal Platform Engineer — bolt.com
*March 2023 – Present · Remote · Team: 12 engineers*

- Designed Kubernetes clusters (EKS & bare-metal) for AI inference, HFT, and high-throughput services
- Architected GitOps pipelines (GitHub Actions → ArgoCD → Kargo) for code, config, and AI model delivery
- Unified infrastructure covering 13 internal subprojects under single platform setup
- Designed multi-account AWS Organization with SCPs, SSO, GuardDuty, Transit Gateway networking
- Multi-region deployment (4 EU regions) using Terraform & Terragrunt (Gruntwork Reference Architecture)
- Built application templates with 12-Factor principles and unified delivery documentation
- Reduced compute costs by ~20% through Karpenter/KEDA autoscaling and workload profiling
- Multi-layer observability: Grafana, Loki, Tempo, Mimir, OpenTelemetry, Pyroscope with SLO-based alerting
- SOC2/ISO27001 compliance (Vault, External Secrets, SOPS, OPA/Gatekeeper, Checkov)
- Integrated agentic AI workflows (LangGraph/Langfuse) into platform tooling
- Built custom Go controllers for DNS monitoring and automated failover
- Established RFC process, ADRs, blameless post-mortems, and platform engineering standards

---

### Senior DevOps Engineer / Team Lead — Celsius Network
*December 2021 – February 2023 · Tel Aviv, Israel · Team: 6 engineers*

- Migrated ~30 AWS accounts to 4, reducing costs and operational complexity significantly
- Implemented multi-region failover achieving 99.9% uptime
- Reduced Terraform and CI execution time by 80% through modularization and caching
- Managed Solana and Ethereum blockchain nodes in Kubernetes
- Hardened IAM, network policies, Vault-based secrets, Checkov scanning
- Led incident response, established blameless post-mortem culture

---

### Senior DevOps Engineer / Team Lead — Hivecell
*February 2018 – November 2021 · Remote · Team: 4 engineers*

- Architected Kubernetes infrastructure with Cilium networking and Istio service mesh
- Built CI/CD with ArgoCD & Helm: preview environments, blue-green testing, hundreds of services
- Implemented SLO-based monitoring with Prometheus/Grafana and RCA frameworks
- Mentored engineers, created personalized growth plans

---

### Senior DevOps Engineer — StrikeAd → Sizmek → Amazon
*July 2013 – January 2018 · Kraków, Poland*

- Scaled Kubernetes clusters up to 250 nodes avg (peaks 3,000+) for AdTech serving billions of requests
- Implemented zero-downtime blue-green deployments
- Reduced build times from 20 to 3 minutes (85% improvement), cut operational costs by 25%

---

### DevOps Engineer — Dataxu
*2011 – 2013 · Remote*

- Migrated from Puppet to Ansible; early Docker/Kubernetes adoption (2012)
- Built log analytics (Elasticsearch, Kibana, Graylog), deployed GitLab CI

---

## Technical Stack

| Category | Technologies |
|---|---|
| **Orchestration** | Kubernetes (EKS, GKE, AKS, bare-metal, kubespray) — up to 3,000+ nodes |
| **Autoscaling** | Karpenter, KEDA, WPA (Watermark Pod Autoscaler), HPA |
| **Networking** | Cilium, Istio, Transit Gateway, custom DNS failover (Go) |
| **IaC** | Terraform, Terragrunt (6yr daily), AWS CDK |
| **Cloud** | AWS (~10yr), GCP (~5yr), Azure (~5yr), Cloudflare, OVH |
| **CI/CD** | GitHub Actions, ArgoCD, Kargo, Flux, Jenkins, GitLab CI |
| **Observability** | Grafana, Prometheus, Loki, Tempo, Mimir, Datadog, OpenTelemetry, Pyroscope |
| **Security** | Vault, External Secrets, SOPS, OPA/Gatekeeper, Checkov, GuardDuty |
| **Data** | PostgreSQL, MySQL, MongoDB, Aerospike · Kafka, Pulsar |
| **AI/ML** | LangGraph, Langfuse |
| **Languages** | Python, Go, Bash |
| **Compliance** | SOC2, ISO27001 |

---

## Portfolio

- [Platform Design](https://github.com/IgorGerasimow/platform-design) — Production-grade multi-account AWS: 22 TF modules, EKS, Karpenter, GitOps, Kargo, observability
- [Portfolio](https://github.com/IgorGerasimow) — Detailed technical experience and architecture examples
