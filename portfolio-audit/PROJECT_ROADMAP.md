# Project Roadmap

> Updated after every milestone. Status key: ✅ done · 🔄 in progress · ⏸ awaiting approval · ⬜ not started.

## 0. Status board

| Milestone | Status | Gate |
|---|---|---|
| M1 Audit & skill mapping | ✅ (this delivery) | Your review |
| M2 Positioning, security clean-up, GitHub profile | ⏸ | Approval + inputs (CV, decisions below) |
| M3 Flagship 01: industrial-ai-operations-platform | 🔄 step 3.1 done (design); repo created **private** | Your review of the design → make public; approve 3.2 |
| M4 Flagship 02: cloud-native-platform-infrastructure | ⬜ | M3 MVP (needs a workload to deploy) |
| M5 Flagship 03: production-ai-knowledge-platform | ⬜ | M2 (can overlap M4) |
| M6 Integration, reliability & testing | ⬜ | M3 + M4 + M5 |
| M7 Personal portfolio | ⬜ | M3 (first case study); finalised after M6 |
| M8 LinkedIn & CV | ⬜ | CV; posts run continuously from M3 |
| M9 Job search preparation | ⬜ | M2 positioning; best after M6 |

## 1. Target architecture: three repos, one system

```
            ┌──────────────── cloud-native-platform-infrastructure (F02) ────────────────┐
            │  Terraform (AWS: VPC, EKS, ECR, IAM/OIDC, KMS, Secrets Manager, S3, Budgets)│
            │  local: kind/k3d · Helm charts · Argo CD (GitOps) · Prometheus · Grafana   │
            │  Loki · OpenTelemetry collector · Trivy/Checkov scans · backups · Infracost│
            └──────────────┬──────────────────────────────────────────┬──────────────────┘
                           │ deploys                                   │ deploys
  ┌────────────── industrial-ai-operations-platform (F01) ───┐   ┌── production-ai-knowledge-platform (F03) ──┐
  │ OPC UA simulator ─► edge adapter (C#/.NET) ─► MQTT (TLS) │   │ ingest ► extract ► chunk ► embed ► pgvector  │
  │ MQTT ─► ingestion service ─► TimescaleDB                 │   │ hybrid retrieval ► RAG w/ citations          │
  │ equipment API · alert engine · anomaly service           │◄──┤ eval sets · faithfulness · injection tests   │
  │ RBAC/auth · React dashboard (live via WebSocket/SSE)     │   │ rate limits · token/cost metrics             │
  │ READ-ONLY operations tools exposed to the assistant (F06)│──►│ provider-agnostic LLM interface              │
  └──────────────────────────────────────────────────────────┘   └──────────────────────────────────────────────┘
```

**Key decision:** F03 is a standalone, reusable service, and F01 consumes it over a documented API. That gives clean service boundaries, avoids duplicating RAG code, and F06 then becomes an integration milestone rather than a fourth project. F02 deploys both and holds no application code.

## 2. Milestones in detail

Estimates are **focused working hours with AI pair-programming and you in the loop** (reviewing, deciding, hand-implementing one component per milestone). They are planning estimates, not measurements. Ranges reflect uncertainty.

### M2: Positioning, security clean-up, GitHub profile (8–12 h)
**Your actions, which I can only recommend:**
- Execute the security/confidentiality clean-up shared privately (rotation, visibility, history).
- Set your git author identity for future commits.

**My deliverables, after approval:**
- Profile README for `xexino/xexino`.
- Reframed READMEs for football-scouting, football-prediction-agent and AI-Project, including a transparent AI-assisted-development note and a corrected test count (prediction-agent README says 110; actual 213).
- Pin plan.
- Archive checklist for you to execute.

Other items:
- **Decision:** whether to replace the prediction-agent "dispatcher" (a GitHub runner held continuously) with on-demand scheduling now, or in M4.
- **Needs:** CV; employer/naming rules; degree confirmation; the live portfolio's source location.
- **Repo access:** I can only write to `football-scouting` in this session. Writing to `xexino/xexino` and the other repos needs them added to the session with push access, and pushing to them is a public change, so it needs your approval.

### M3: Flagship 01, industrial-ai-operations-platform (70–100 h)
| Step | Content | Est. |
|---|---|---|
| 3.1 | Repo skeleton, ADRs, ISA-95-style equipment model (site/area/line/asset/tag), synthetic dataset spec | 6–8 h |
| 3.2 | Equipment API: FastAPI, PostgreSQL + **TimescaleDB**, Alembic, auth/RBAC (reuse football-scouting patterns: JWT, roles, audit log), validation, error model, structured JSON logging, `/health` + `/ready` | 14–18 h |
| 3.3 | **Telemetry simulator** (physics-plausible signals: pump/motor/compressor with drift, faults and noise; seeded and reproducible) | 6–8 h |
| 3.4 | **MQTT ingestion** (Mosquitto with TLS + ACLs, QoS 1, LWT for equipment status, batching writes, dead-letter topic, idempotency) | 10–14 h |
| 3.5 | **OPC UA**: simulator server + **C#/.NET adapter** (OPC Foundation .NET stack) bridging OPC UA subscriptions → MQTT, with store-and-forward buffer. *Your hand-built component candidate* | 12–18 h |
| 3.6 | Alerts: threshold rules with hysteresis/debounce, alert lifecycle (open/ack/resolve) | 6–8 h |
| 3.7 | Anomaly detection: rolling z-score/EWMA baseline → Isolation Forest, evaluated on injected faults with precision/recall reported from the simulator's ground truth | 8–10 h |
| 3.8 | React (Vite + TS) dashboard: equipment tree, live charts (WebSocket/SSE), history, alerts, role-aware UI | 12–16 h |
| 3.9 | Tests (unit + integration with Testcontainers: Postgres/Timescale, Mosquitto), CI, Docker Compose dev stack, OpenAPI docs, architecture diagram | 8–10 h |

**Deliverable:** `docker compose up` brings up the full stack with simulated plant data, plus a measured anomaly-detection report. The AI documentation assistant (FR 10) arrives in M6 via F03.

### M4: Flagship 02, cloud-native-platform-infrastructure (60–90 h)
| Step | Content | Est. |
|---|---|---|
| 4.1 | **Local first:** kind/k3d cluster, ingress-nginx, cert-manager, Helm charts for F01 services | 12–16 h |
| 4.2 | Argo CD app-of-apps GitOps; environment overlays (dev/demo) | 6–8 h |
| 4.3 | kube-prometheus-stack, Grafana dashboards as code, Loki, OpenTelemetry collector, alert rules | 10–14 h |
| 4.4 | HPA autoscaling (+ KEDA on MQTT/queue lag as a stretch goal), PodDisruptionBudgets, resource limits, NetworkPolicies | 6–8 h |
| 4.5 | Security: Trivy image scan, Checkov/tfsec IaC scan, gitleaks, SBOM, signed images (cosign) in GitHub Actions | 6–8 h |
| 4.6 | Backup/DR: Velero or DB-native backups, documented restore drill with measured RTO/RPO | 6–8 h |
| 4.7 | **Terraform for AWS** (written and `plan`-validated in CI *without* applying): VPC/subnets/security groups, EKS with Pod Identity, ECR, KMS, Secrets Manager, S3 (remote state + backups), Budgets/alerts; GitHub OIDC (no static secrets); TimescaleDB placement per F01 ADR-0004 | 14–20 h |
| 4.8 | Cost estimation (Infracost + AWS Pricing Calculator) + teardown runbook | 3–4 h |
| 4.9 | ⏸ **Optional, approval required:** short-lived real `apply` to AWS for a demo and screenshots, then verified `destroy` | 4–6 h + cloud cost |

**No cloud resource is created without your explicit approval of a cost estimate.** Real figures come from Infracost and the AWS Pricing Calculator in step 4.8.

### M5: Flagship 03, production-ai-knowledge-platform (70–100 h)
| Step | Content | Est. |
|---|---|---|
| 5.1 | Ingestion pipeline (PDF/Markdown/HTML), text extraction, structure-aware chunking, document versioning | 10–12 h |
| 5.2 | Embeddings behind an interface (local model for CI/offline + hosted provider), pgvector with HNSW, hybrid search (BM25 + vector) + reranking | 12–16 h |
| 5.3 | RAG with mandatory citations, "insufficient evidence" refusals, conversation history | 10–12 h |
| 5.4 | Interchangeable LLM provider layer (Claude by default, plus one other, plus a deterministic fake for tests) | 4–6 h |
| 5.5 | **Evaluation harness:** labelled Q/A set on synthetic docs; retrieval recall@k, MRR, nDCG; answer faithfulness/citation accuracy; regression gate in CI | 14–18 h |
| 5.6 | **AI security:** prompt-injection test suite (direct + indirect via documents), output filtering, tool-permission model, data-leak tests, OWASP LLM Top 10 mapping | 8–12 h |
| 5.7 | Rate limiting, token and cost metrics (Prometheus), per-request trace spans | 5–7 h |
| 5.8 | Agentic workflow (bounded, read-only tools, step budget, audit of every tool call) + minimal React UI | 8–12 h |

### M6: Integration, reliability and testing (35–50 h)
- F01 exposes **read-only** operational tools (equipment info, measurement history, alert records) to F03; there is **no write or control path**, enforced by a test.
- Answers label **Retrieved facts** (with source IDs) separately from **Generated explanation**.
- SLOs, e.g. ingestion freshness, API availability/latency and assistant latency/faithfulness, with error budgets and Grafana burn-rate alerts.
- k6 load tests (API + MQTT publishers); results reported as measured.
- Incident scenarios + runbooks (broker down, DB failover, LLM provider outage, cost spike, poisoned document) with recorded drills.
- Phase 7 evidence pack per flagship: ADRs, threat model (STRIDE), security doc, testing strategy, cost analysis, scaling strategy, deployment guide, known limitations.

### M7: Personal portfolio (20–30 h)
Rebuild: Next.js (App Router) or Astro static site on the existing Vercel project. Case-study pages per flagship with diagrams, verified experience, CV download, contact, WCAG 2.2 AA checks, Lighthouse/axe results reported as measured. **Needs:** the current site's source. **Deploy needs approval.**

### M8: LinkedIn & CV (8–12 h, plus ~1 h/week for posts)
Three headline options, About section, experience rewrite, Featured strategy, 8–10 weeks of drafted technical posts tied to real milestones. Nothing is published by me.

### M9: Job search preparation (12–20 h)
Analysis of 30–50 real EU job descriptions → ATS keywords; skill-gap matrix per title; CV tailoring; interview prep (system design around the flagships, behavioural stories); application tracker; salary research from public sources (country-specific) and negotiation prep.

## 3. Dependencies and critical path

```
M1 ─► M2 ─► M3 ─► M4 ─► M6 ─► M7(final) ─► M9(applications)
             │           ▲
             └─► M5 ─────┘          M8 posts: continuous from M3
```
- **Critical path:** M2 → M3 → M4 → M6.
- M5 can run in parallel with M4 if you have the hours; otherwise run it after M4.
- Start applying for **Industrial Software / IIoT roles after M3 + M4-local**. You don't need to wait for everything.

## 4. Totals

| | Low | High |
|---|---|---|
| Focused hours, M2–M9 | ~285 h | ~415 h |
| At 15 h/week | ~19 weeks | ~28 weeks |
| At 25 h/week | ~12 weeks | ~17 weeks |

These are estimates. I will track actual hours per milestone and correct the plan.

## 5. Decisions needed from you before M2

1. ✅ **AWS** chosen (2026-11-30).
2. ✅ Decided: these documents are committed to `football-scouting` (branch `claude/portfolio-audit-roadmap-a1h93d`), with security specifics removed.
3. 🔄 Email credentials rotated (owner, 2026-11-30); remaining clean-up items still to confirm.
4. ✅ CV v2 received. Still open: naming rules for employer/clients, and the electrical-engineering question.
5. ✅ Private repos audited (9). Still open: live portfolio source location.
6. Weekly hours available, which sets the calendar.
7. ✅ Approved. Note: this session can only create **private** repos, so flip visibility to public yourself after review.

## 6. Change log

| Date | Change |
|---|---|
| 2026-11-30 | M1 completed: audit, scorecard, skills, gaps, positioning, roadmap |
| 2026-11-30 | CV v2 integrated; AWS chosen; 9 private repos audited; `industrial-ai-operations-platform` created (private) with architecture, 9 ADRs and specs (step 3.1) |
