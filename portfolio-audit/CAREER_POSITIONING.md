# Career Positioning

> Draft for discussion. No public profile is changed until you approve.

## 1. Positioning statement (draft)

> **Industrial Cloud & AI Software Engineer.** I build software that connects industrial data to the cloud. My professional work covers integration, DevOps and applied AI: Kubernetes/Rancher operations, GitLab CI/CD and Helm, telemetry integration, documentation RAG and MCP-based agentic tooling. I build cloud-native platforms that ingest industrial telemetry (MQTT, OPC UA), run reliably on Kubernetes on AWS, and apply AI that engineers can trust, with evidence, citations and measured quality.
>
> *(Electrical-engineering background removed until it is documented; CV v2 lists a BSc in Web Application & Mobile Technologies Development.)*

Why this works:
- **Rare intersection.** Many cloud engineers lack OT/industrial context, and many automation engineers lack cloud-native and AI skills. You have the domain half; the flagships add the visible cloud and AI half.
- **Defensible.** It is anchored in real work (industrial integration, MQTT/TLS) rather than invented experience.
- **It keeps six target titles coherent.** Industrial Software Engineer and Platform/Cloud/DevOps share the infrastructure evidence (F02), and Applied AI/MLOps share the AI evidence (F03), all tied together by one industrial story (F01 + F06).

## 2. Target role priority

| Priority | Role | Why | Main evidence |
|---|---|---|---|
| 1 | **Industrial Software Engineer / IIoT Engineer** | Strongest fit with real experience; Europe has dense demand (DACH, Italy, Nordics, Benelux) | F01, .NET component, MES background |
| 2 | **Platform / Cloud Engineer (manufacturing or energy)** | Pays well; F02 provides evidence | F02 + F01 deployment |
| 3 | **DevOps Engineer** | Overlaps with Platform | F02 |
| 4 | **Applied AI Engineer (industrial)** | Strong growth; F03 + F06 | F03, F06 |
| 5 | **MLOps Engineer** | Needs more ML-platform depth; later | F01 anomaly model lifecycle, F03 eval pipeline |

Avoid applying as a generic "Full-stack React developer". That is where the old repos point, and it is the most crowded, lowest-leverage market.

## 3. Seniority: honest framing

- About 2+ years of professional experience is typically **mid-level** in European hiring. "Senior" titles usually expect 5+ years, unless you have strong evidence of ownership.
- The realistic goal is **"mid-level now, visibly operating at senior scope"**: design ownership, ADRs, threat models, on-call-style runbooks, cost awareness. Target **mid-to-senior** or **"Engineer II / Senior I"** bands, and let the flagships justify the upper end of the salary band.
- Never inflate years or titles. Let the quality of the flagships make the case.

## 4. What to emphasise and what to de-emphasise

| Emphasise | De-emphasise |
|---|---|
| Industrial integration experience (generic wording; no employer, client or product names) | Football and betting domains (keep the engineering, reframe the README) |
| Cloud-native operations, IaC, observability | YouTube/brand content generation |
| Measured AI quality (eval metrics, citations, injection tests) | Bootcamp-era front-end exercises |
| Reliability practice (SLOs, incidents, DR drills) | Tutorial clones (aahproshop) |
| Transparent AI-assisted engineering ("I direct and verify AI agents") | Commit volume / activity graphs |

### How to present the existing 2026 projects
- **football-scouting:** "Multi-tenant SaaS with enforced tenant isolation, RBAC, audited workflows, migrations and DR scripts; domain: sports recruitment." Lead with the isolation crawler and the security audit.
- **football-prediction-agent:** "Autonomous data pipeline with walk-forward-validated statistical models and self-healing scheduled operations; domain: sports analytics (simulation only)." Put the honest negative result ("does not beat the market") up front, because it signals scientific integrity. Move the betting vocabulary out of the headline.
- **AI-Project:** "Resumable multi-stage generative-AI pipeline with provider abstraction and automated QC." Rename the repo.

## 5. Consistency across surfaces

One source of truth (your CV) → GitHub profile → portfolio → LinkedIn. Items to reconcile first:
1. Degree: CV v2 = BSc Web Application & Mobile Technologies Development (2022); old portfolio = "bachelor in computer science" (2021); brief = Electrical Engineering. Align all three.
2. ✅ Rule (2026-11-30): no employer, client or employer-product names in any public code or document.
3. Years of experience and exact titles.
4. Location: Italy (CV v2); Italian at professional level. Work authorisation for other EU countries still to confirm.

## 6. Narrative arc for LinkedIn and interviews

1. **Origin:** web/mobile engineering degree → freelance full-stack → integration, DevOps and applied AI in industrial software.
2. **Problem seen:** shop-floor data is siloed; cloud and AI projects fail on data quality and trust.
3. **What I built:** an industrial data platform, the cloud platform to run it, and an AI assistant that cites its evidence and refuses to control equipment.
4. **Proof:** tests, SLOs, load tests, incident drills, cost reports, all reproducible from the repos.
5. **How I work:** AI-assisted, review-heavy, evidence-first.
