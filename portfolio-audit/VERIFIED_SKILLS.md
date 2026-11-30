# Verified Skills Inventory

> Built **only from code in your repositories**. Professional experience can't be verified until you provide your CV. Nothing here should be published as a claim without your confirmation.

## Evidence levels

| Level | Meaning |
|---|---|
| **E0** | No evidence found |
| **E1** | Exercise, course or tutorial follow-along |
| **E2** | Small own project / working utility |
| **E3** | Substantial project with tests, CI or deployment |
| **E4c** | Claimed on CV v2 for professional use; plausible and consistent, but not independently verifiable from code |

**Authorship flag:** `H` = hand-written by you (pre-2025 commits, your author name, no AI trailer); `AI` = delivered mainly through an AI coding agent (author "Claude" or Claude co-author). An `AI` item proves you specified, reviewed and shipped it. It still has to be personally defended in interviews.

## Languages

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| Python | E3 | AI | football-scouting (FastAPI SaaS), football-prediction-agent (statistical models, pipelines), AI-Project (media pipeline) |
| Python | E2 | H | salma (paho-mqtt + Tkinter), projectHased-sfe- (Django REST) |
| C# / .NET | E2 | H | DirectoryFileGuidChanger, FileChangerGuid (Opcenter EX model tooling); WPF/MVVM, ADO.NET, LINQ, design patterns (E1) |
| Java / Spring Boot | E1–E2 | H | Spring Security registration with email tokens, JPA/PostgreSQL; AWS SDK v2 S3 listing |
| JavaScript / React | E2 | H | MERN apps, Redux, Next.js 12 portfolio, Tailwind dashboards (2021–2023) |
| TypeScript / React + Vite | E3 | AI | football-prediction-agent dashboard (8 pages, TS tests) |
| SQL | E2–E3 | H + AI | SQL Server (ADO.NET), PostgreSQL (Spring, FastAPI + Alembic), SQLite triggers, MongoDB (E1) |

## Back-end and architecture

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| REST API design (FastAPI) | E3 | AI | ~15 routers, OpenAPI docs, Pydantic schemas |
| Django REST Framework | E2 | H (tutorial-based) | projectHased-sfe- |
| AuthN/AuthZ (JWT, bcrypt, RBAC) | E3 | AI | 6 roles, field-level redaction, throttling, access-matrix tests |
| Multi-tenancy & isolation | E3 | AI | tenancy layer + cross-tenant isolation crawler tests |
| Database migrations (Alembic) | E3 | AI | 4 migrations, migration tests on PostgreSQL in CI |
| Audit logging / immutability | E3 | AI | audit log; SQLite immutability triggers |
| MCP (Model Context Protocol) server | E3 | AI | read-only Raja Scout MCP tools + tests |
| Pipeline / job orchestration | E3 | AI | resumable staged media pipeline; scheduled data jobs |

## DevOps and cloud

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| Docker / docker-compose | E3 | AI | Dockerfiles + compose in two repos, devcontainer |
| GitHub Actions | E3 | AI | CI with Postgres service; autopilot/dispatcher/watchdog/release workflows |
| PaaS deployment | E2 | AI / H | Render blueprint; Vercel (several front-ends, H) |
| Backup / restore | E3 | AI | `pg_dump` backup, restore and verify scripts; integrity-checked SQLite snapshots |
| Linux / shell | E2 | AI | install/start/backup scripts |
| AWS | **E1** | H | 26-line S3 bucket listing (2023) |
| Azure / GCP | **E0** | — | — |
| Terraform / IaC | **E0** | — | — |
| Kubernetes / Helm / GitOps | **E0** | — | — |
| Ansible | **E0** | — | — |

## Observability and reliability

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| Health checks | E3 | AI | `/api/health` |
| Structured logging | E1 | AI | standard `logging`; not structured/JSON |
| Incident detection & runbooks | E3 | AI | GitHub-Actions watchdog opening/closing incidents; autopilot runbook |
| Prometheus / Grafana / tracing / alerting / SLOs | **E0** | — | — |

## Industrial

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| Siemens Opcenter EX (MES) model files | E2 code / **E4 claimed** | H | GUID/reference tooling for Opcenter model files; professional use to be confirmed by CV |
| MQTT (incl. TLS) | E2 | H | paho-mqtt client and GUI over TLS 8883 |
| OPC UA | **E0** | — | — |
| Time-series databases | **E0** | — | — |
| Edge computing | **E0** | — | — |
| Electrical engineering | **unverified** | — | Stated in your brief; CV v2 lists a BSc in Web Application & Mobile Technologies Development only |

## Applied AI and data

| Skill | Level | Auth. | Evidence |
|---|---|---|---|
| Statistical modelling (Dixon-Coles, Elo, calibration) | E3 | AI | prediction engine + walk-forward backtests |
| Model validation / honest evaluation | E3 | AI | walk-forward, baseline vs market comparison, published negative result |
| LLM API integration & provider abstraction | E2–E3 | AI | AI-Project `providers/llm.py`, TTS, alignment |
| Output QC / automated quality gates | E3 | AI | AI-Project QC stage and reports |
| Embeddings / RAG / vector DB | **E0** | — | — |
| Agents / tool use | E2 | AI | MCP server exposing tools; Claude agent/skill configs |
| LLM evaluation, hallucination testing, prompt-injection defence | **E0** | — | — |
| MLOps (model registry, drift, deployment) | E1 | AI | retraining job; no registry/drift monitoring |

## Professional practices visible in the repos

- Honest status reporting and limitation tables (both 2026 Python repos).
- Data-licensing and personal-data governance (GDPR, Moroccan Law 09-08 register).
- Security audits with tracked remediation.
- Weaknesses: committed build output, IDE files and secrets in older repos; minimal READMEs before 2026; commit messages like "update" / "new try".

## CV v2 claims vs code evidence (update 2026-11-30)

| Area | CV v2 claim (professional) | Public code evidence | Gap type |
|---|---|---|---|
| Kubernetes / Rancher / Helm / Argo CD / Harbor | Supported multi-tenant clusters; Helm packaging; zero-downtime deploys | E0 | **Visibility**: F02 shows it publicly |
| GitLab CI/CD, SonarQube quality gates | Modular pipelines; frontend gate compliance 78% → 93% (self-reported) | GitHub Actions E3 (AI) | Visibility |
| AWS (EC2, S3, IAM) | Listed | E1 | Depth + visibility: F02 |
| RAG, MCP, LLM-assisted testing | Documentation RAG, MCP agentic UI generation, bug-history risk warnings | MCP server E3 (AI); RAG E0 | Visibility: F03 |
| Python | Data-pipeline components | E3 (AI) / E2 (H) | Ownership |
| Node.js / Express / React / TypeScript | Freelance + current role | E2 (H) / E3 (AI) | OK |
| Integration bridge & telemetry pipeline | "High-throughput … zero-loss synchronization" | E0 public | **Needs a measurable, non-confidential description**, and F01 as public proof |
| Test automation | 8 h manual → sub-minute (self-reported) | — | Keep as a CV claim; be ready to explain it in interviews |
| Mendix, OData | Listed | E0 | Not needed for target roles |
| Education | BSc Web Application & Mobile Technologies Development, ESTC, 2022 | — | Conflicts with the "Electrical Engineering background" in the brief |

Implication: for DevOps/Kubernetes the gap is mostly **public evidence**, not learning from zero. Real learning gaps remain Terraform, AWS networking/IAM depth, observability, OPC UA, TimescaleDB, LLM evaluation and AI security.

## Inputs needed to complete verification

1. ✅ CV v2 received. Open question: electrical-engineering background (no EE qualification on the CV).
2. Which professional technologies you may name publicly (e.g. "Siemens Opcenter EX", SQL Server, .NET versions) and what must stay confidential.
3. Certifications, if any.
4. Access decision for the 8 private repositories.
