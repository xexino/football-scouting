# Skill Gap Analysis

> "Current" levels come from VERIFIED_SKILLS.md (E0–E4). "Target" is what a mid-to-senior European Industrial/Cloud/Platform/Applied-AI candidate should be able to show. Priority: **P1** = blocks the positioning, **P2** = strongly expected, **P3** = differentiator / later.

## 1. Gap matrix

### Cloud (primary provider: AWS; see §2)
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| AWS fundamentals (accounts, regions, Organizations basics) | E1 / E4c | E3 | Medium | P1 | F02 |
| IAM: roles, policies, least privilege, GitHub OIDC, EKS Pod Identity/IRSA | E4c (IAM listed) / E0 code | E3 | Large (depth) | P1 | F02 |
| Networking: VPC, subnets, route tables, NAT, security groups, load balancers | E0 | E3 | Large | P1 | F02 |
| Compute: EKS, EC2 | E4c (EC2) / E0 code | E3 | Medium–large | P1 | F02 |
| Storage & data: S3, EBS, RDS (and the TimescaleDB placement question) | E1 | E3 | Medium | P2 | F02 + F01 ADR-0004 |
| Cloud security: KMS, Secrets Manager, CloudTrail, GuardDuty basics | E0 | E2–E3 | Large | P2 | F02 |
| Cost management: Budgets, Cost Explorer, tagging, Infracost | E0 | E3 | Large | P2 | F02 |
| Azure literacy (second cloud, common in EU manufacturing) | E1 (Azure DevOps boards) | E2 | Medium | P3 | later |

### DevOps / platform
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| Linux administration | E2 | E3 | Small–medium | P2 | F02 (nodes, troubleshooting runbooks) |
| Docker | E3 (AI) | E3 (owned) | Ownership | P1 | F01 (multi-stage, non-root, scanning) |
| Kubernetes | E4c (Rancher, multi-tenant) / E0 code | E3 public | Visibility | P1 | F02 (kind/k3d first, then EKS) |
| Terraform | E0 | E3 | Large | P1 | F02 (modules, remote state, plan in CI) |
| GitHub Actions / GitLab CI | E3 (AI) + E4c (GitLab) | E3 (owned) | Ownership | P2 | F01–F03 (OIDC to AWS, reusable workflows) |
| Helm | E4c / E0 code | E3 public | Visibility | P1 | F02 |
| GitOps / Argo CD | E4c / E0 code | E3 public | Visibility | P1 | F02 |
| Ansible | E0 | E2 | Medium | P3 | optional: edge-node provisioning in F01/F02 |

### Observability
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| Prometheus metrics & instrumentation | E0 | E3 | Large | P1 | F01 + F02 |
| Grafana dashboards | E0 | E3 | Large | P1 | F02 |
| Centralised logging (Loki or Azure Monitor) | E0 | E3 | Large | P2 | F02 |
| Distributed tracing (OpenTelemetry) | E0 | E2–E3 | Large | P2 | F01 + F03 |
| Alerting (Alertmanager rules, routing) | E1 (GH-issue watchdog) | E3 | Medium | P2 | F02 |
| SLI/SLO/error budgets, SLA concepts | E0 | E3 | Large | P2 | F06 |

### Industrial
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| MQTT (QoS, retained, LWT, TLS, ACLs, Sparkplug B awareness) | E2 | E3 | Medium | P1 | F01 |
| OPC UA (information model, subscriptions, security modes) | E0 | E3 | Large | P1 | F01 (simulator + adapter, ideally C#) |
| Industrial telemetry modelling (ISA-95 hierarchy, tags, units, quality codes) | E2–E4 (MES, claimed) | E3 visible | Visibility | P1 | F01 |
| Time-series DB (TimescaleDB hypertables, continuous aggregates, retention) | E0 | E3 | Large | P1 | F01 |
| Edge computing (store-and-forward, offline buffering) | E0 | E2–E3 | Large | P2 | F01 edge gateway |
| MES / IT-OT integration patterns | E4 claimed, E2 code | E3 visible | Visibility | P1 | F01 docs + .NET component |
| OT security awareness (IEC 62443 zones/conduits) | E0 | E2 | Medium | P3 | F01 threat model |

### Applied AI
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| Python | E3 (AI) / E2 (H) | E3 owned | Ownership | P1 | all |
| FastAPI | E3 (AI) | E3 owned | Ownership | P1 | F01, F03 |
| LLM APIs, provider abstraction | E2–E3 | E3 | Small | P2 | F03 |
| Embeddings | E0 | E3 | Large | P1 | F03 |
| RAG + citations | E4c (internal docs RAG) / E0 code | E3 public, measured | Visibility + evaluation depth | P1 | F03 |
| Vector DB (pgvector, HNSW, hybrid search) | E0 | E3 | Large | P1 | F03 |
| Agents / tool calling | E2 | E3 | Medium | P2 | F03 + F06 (read-only tools) |
| Evaluation (retrieval metrics, answer faithfulness) | E0 (E3 for statistical models) | E3 | Large | P1 | F03 |
| MLOps (versioning, drift, retraining) | E1 | E2–E3 | Medium | P2 | F01 anomaly model + F03 eval in CI |
| AI security (prompt injection, data leakage, OWASP LLM Top 10) | E0 | E3 | Large | P1 | F03 |

## 2. Primary cloud provider: **AWS** (decided by owner, 2026-11-30)

The first draft of this analysis recommended Azure, based only on code evidence. CV v2 and the owner's decision change that:
1. AWS (EC2, S3, IAM) is listed as professional experience, so there is existing context to build on.
2. The industrial IoT ecosystem in the owner's current role is offered on AWS, so AWS evidence is directly relevant.
3. AWS has the largest share of general Cloud/DevOps/Platform postings, which keeps all target roles open.

Trade-offs, and how they are handled:
- **Amazon RDS does not support TimescaleDB.** Flagship 01's ADR-0004 makes the placement explicit (in-cluster for demos; managed Timescale or self-managed for production).
- Part of European manufacturing standardises on Azure (Azure IoT Operations). Mitigation: Terraform and Kubernetes keep the design portable; Azure literacy is a P3 item.
- Certification path, after Flagship 02 and only if useful for applications: AWS Solutions Architect Associate, then DevOps Engineer Professional, or CKA for Kubernetes.

## 3. Priority order (what to learn, in sequence)

1. **Industrial data core:** MQTT (deepen), OPC UA, TimescaleDB, telemetry modelling → Flagship 01 (your differentiator, builds on real experience)
2. **Container platform:** Docker (owned) → Kubernetes → Helm → Argo CD → Flagship 02 (local)
3. **Observability:** Prometheus, Grafana, OpenTelemetry, Loki, alerting → woven into F01/F02
4. **AWS + Terraform:** VPC networking, IAM (OIDC, Pod Identity), EKS, ECR, KMS/Secrets Manager, Budgets → Flagship 02 (cloud)
5. **Applied AI:** embeddings, pgvector, RAG, evaluation, AI security → Flagship 03
6. **SRE practice:** SLOs, load testing, incident drills → Milestone 6
7. **Later/optional:** Ansible, Sparkplug B, IEC 62443, AWS translation, certifications

## 4. Learning-by-building rule

Every new technology is introduced in a flagship with:
- (a) one ADR you write;
- (b) one component you implement by hand;
- (c) one test or drill proving it works;
- (d) one short post about what you learned.

That turns every gap closed into evidence you can defend.
