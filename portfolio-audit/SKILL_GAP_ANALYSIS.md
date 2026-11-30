# Skill Gap Analysis

> "Current" levels come from VERIFIED_SKILLS.md (E0–E4). "Target" is what a mid-to-senior European Industrial/Cloud/Platform/Applied-AI candidate should be able to show. Priority: **P1** = blocks the positioning, **P2** = strongly expected, **P3** = differentiator / later.

## 1. Gap matrix

### Cloud (primary provider: Azure; see §2)
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| Azure fundamentals (subscriptions, resource groups, regions) | E0 | E3 | Large | P1 | F02 |
| IAM: Entra ID, RBAC, managed identities, workload identity | E0 | E3 | Large | P1 | F02 |
| Networking: VNet, subnets, NSG, private endpoints, ingress | E0 | E3 | Large | P1 | F02 |
| Compute: AKS, Container Apps | E0 | E3 | Large | P1 | F02 |
| Storage: Blob, PostgreSQL Flexible Server, backups | E0 | E3 | Large | P2 | F02 |
| Cloud security: Key Vault, Defender basics, policy | E0 | E2–E3 | Large | P2 | F02 |
| Cost management: budgets, alerts, tagging, Infracost | E0 | E3 | Large | P2 | F02 |
| AWS literacy (second cloud) | E1 | E2 | Medium | P3 | later; reading/translation table in F02 docs |

### DevOps / platform
| Topic | Current | Target | Gap | Priority | Closed by |
|---|---|---|---|---|---|
| Linux administration | E2 | E3 | Small–medium | P2 | F02 (nodes, troubleshooting runbooks) |
| Docker | E3 (AI) | E3 (owned) | Ownership | P1 | F01 (multi-stage, non-root, scanning) |
| Kubernetes | E0 | E3 | Large | P1 | F02 (kind/k3d first, then AKS) |
| Terraform | E0 | E3 | Large | P1 | F02 (modules, remote state, plan in CI) |
| GitHub Actions | E3 (AI) | E3 (owned) | Ownership | P2 | F01–F03 (OIDC to Azure, reusable workflows) |
| Helm | E0 | E3 | Large | P1 | F02 |
| GitOps / Argo CD | E0 | E3 | Large | P1 | F02 |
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
| RAG + citations | E0 | E3 | Large | P1 | F03 |
| Vector DB (pgvector, HNSW, hybrid search) | E0 | E3 | Large | P1 | F03 |
| Agents / tool calling | E2 | E3 | Medium | P2 | F03 + F06 (read-only tools) |
| Evaluation (retrieval metrics, answer faithfulness) | E0 (E3 for statistical models) | E3 | Large | P1 | F03 |
| MLOps (versioning, drift, retraining) | E1 | E2–E3 | Medium | P2 | F01 anomaly model + F03 eval in CI |
| AI security (prompt injection, data leakage, OWASP LLM Top 10) | E0 | E3 | Large | P1 | F03 |

## 2. Primary cloud provider recommendation: **Microsoft Azure**

**Decision:** Azure as the primary cloud; AWS as second-cloud literacy only. Terraform and Kubernetes keep the infrastructure portable, so the choice is reversible.

**Evidence for Azure in your case**
1. **Your industrial background is Siemens Opcenter (MES).** Siemens publishes reference architectures that pair Industrial Edge with **Azure IoT Operations**, and lists Insights Hub and Senseye on the Azure Marketplace. Siemens also documents Opcenter Execution on AWS, so this is a lean, not exclusivity.
2. **Your hand-written professional-era code is C#/.NET.** That is Microsoft's ecosystem, and the OPC Foundation's reference OPC UA stack is .NET.
3. **A sample of European IIoT job postings** (GEA, DACH-region Azure IoT roles, GlobalLogic, Lingaro, FERCHAU) asks for OPC UA + MQTT with **Azure IoT Hub / IoT Edge / Azure Functions**, Kubernetes (AKS/EKS) and Terraform/Bicep. This is a small, non-systematic sample; Milestone 9 will analyse real job descriptions properly.
4. **Your AWS evidence is minimal** (26 lines), so choosing AWS gives no head start.

**Counter-arguments (trade-offs)**
- AWS has the larger overall cloud job market, especially for pure Cloud/DevOps roles outside manufacturing.
- Azure free credits are time-limited, and AKS plus managed PostgreSQL can cost money quickly. Mitigation: local Kubernetes first, short-lived Azure environments, budgets and teardown runbooks.
- Certification path: AZ-104 (administrator), then AZ-400 (DevOps), are worth considering *after* Flagship 02, not before. Hands-on evidence first.

## 3. Priority order (what to learn, in sequence)

1. **Industrial data core:** MQTT (deepen), OPC UA, TimescaleDB, telemetry modelling → Flagship 01 (your differentiator, builds on real experience)
2. **Container platform:** Docker (owned) → Kubernetes → Helm → Argo CD → Flagship 02 (local)
3. **Observability:** Prometheus, Grafana, OpenTelemetry, Loki, alerting → woven into F01/F02
4. **Azure + Terraform:** networking, IAM, AKS, Key Vault, cost controls → Flagship 02 (cloud)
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
