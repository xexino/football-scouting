# GitHub Repository Scorecard

> Audit date 2026-11-30. Scores reflect **what the repository shows today**, not your ability.

## Scoring rubric (0–5 each; total /40)

| Dimension | 0 | 3 | 5 |
|---|---|---|---|
| **Arch** — architecture | single script | clear modules/layers | explicit boundaries, documented decisions |
| **Code** — code quality | broken / copied | readable, consistent | idiomatic, typed, linted, small units |
| **Test** — testing | none | unit tests | unit + integration + CI-enforced |
| **Docs** — documentation | none | setup README | problem, architecture, ops, limitations |
| **Deploy** — delivery | none | Dockerfile or hosted | reproducible env + CI/CD + IaC |
| **Sec** — security hygiene | secrets committed | no secrets, basic auth | threat-modelled, audited, least privilege |
| **Rel** — relevance to target roles | none | partial | core evidence for target roles |
| **Own** — interview defensibility | not your code | AI-heavy or tutorial | clearly yours, explainable end-to-end |

**Own** is a risk indicator rather than a quality score. AI-assisted repos score 2 until you have verifiably owned them (README note, self-authored ADRs, hand-built component).

## Scores

| Repository | Arch | Code | Test | Docs | Deploy | Sec | Rel | Own | **Total** | Class |
|---|---|---|---|---|---|---|---|---|---|---|
| football-scouting | 5 | 4 | 5 | 5 | 4 | 4 | 3 | 2 | **32** | **Showcase** (reframe as SaaS engineering) |
| football-prediction-agent | 4 | 4 | 5 | 5 | 3 | 3 | 3 | 3 | **30** | **Showcase / Improve** (move ops off CI runners; soften betting framing) |
| AI-Project | 4 | 3 | 4 | 3 | 2 | 3 | 3 | 2 | **24** | **Improve** (rename, split HMSBridge out, AI-engineering README) |
| DirectoryFileGuidChanger | 1 | 2 | 0 | 0 | 0 | 1 | 4 | 5 | **13** | **Reuse** (concept) → clean up first (see audit §6) |
| FileChangerGuid | 1 | 2 | 0 | 0 | 0 | 2 | 3 | 5 | **13** | Reuse (merge with above) → private |
| salma (MQTT/TLS) | 1 | 2 | 0 | 0 | 0 | 0 | 4 | 3 | **10** | **Reuse** (concept) → clean up first |
| projectHased-sfe- | 3 | 2 | 0 | 0 | 2 | 0 | 1 | 3 | **11** | Deprioritize; clean up first |
| RegistraionAndLoginServiceUsingSpringBoot | 3 | 3 | 1 | 0 | 0 | 2 | 1 | 2 | **12** | Deprioritize |
| CustomerOverview | 2 | 2 | 0 | 0 | 0 | 0 | 1 | 3 | **8** | Archive recommendation; clean up first |
| DesignPatternsCsharp | 2 | 3 | 0 | 0 | 0 | 3 | 1 | 3 | **12** | Archive recommendation |
| LinqExercices | 1 | 3 | 0 | 0 | 0 | 3 | 1 | 3 | **11** | Archive recommendation |
| ListBucketsAWS | 1 | 2 | 0 | 0 | 0 | 3 | 2 | 5 | **13** | Archive recommendation (superseded by Flagship 02) |
| cgmSpringBoot | 1 | 2 | 1 | 0 | 0 | 3 | 1 | 4 | **12** | Archive recommendation |
| aymanElhamoussi (portfolio 2022) | 2 | 2 | 0 | 0 | 3 | 3 | 1 | 2 | **13** | Archive rec. once the new site ships |
| MyOldPortfolio | 2 | 2 | 0 | 0 | 0 | 3 | 0 | 3 | **10** | Archive recommendation |
| dashboard | 2 | 2 | 0 | 0 | 0 | 3 | 0 | 3 | **10** | Archive recommendation |
| todo-backend / todo-front-end | 2 | 2 | 1 | 0 | 0 | 3 | 0 | 2 | **10** | Archive recommendation |
| aahproshop | 3 | 3 | 1 | 0 | 0 | 2 | 0 | **0** | **9** | **Archive recommendation (tutorial copy, 20/24 commits by original author)** |
| MovieApp, TodoList, TodoListRedux, shareitBack, Challenge-Back, client-ChallengeApp, mongo-db-challennge | 1–2 | 1–2 | 0 | 0–1 | 0 | 3 | 0 | 2–3 | **≤ 10** | Archive recommendation |
| dashboardcss, tailwinddashboard, frontend-mentor-*, frontendchallenge1, chalenge2, portrait, WEELITE-SEVINY, coursera_project_1 | 1 | 1–2 | 0 | 0–1 | 0–2 | 3 | 0 | 3 | **≤ 10** | Archive recommendation |
| react-lvl1, reactcours3, FirstProjectReactjs, Dom-js, Es-6-cours, css-layout-gomycode | 0–1 | 1 | 0 | 0 | 0 | 3 | 0 | 2 | **≤ 7** | Archive recommendation |
| football-scout (README only) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | — | — | Deprioritize (duplicate of football-scouting) |
| hms-bridge, salma_project, sharitFront, react-1, react-router, layout-num1, css-layout, checkpoint-react, test (empty) | — | — | — | — | — | — | — | — | — | Deprioritize (empty) |
| xexino (profile repo, empty) | — | — | — | — | — | — | — | — | — | **Improve** → profile README (M2) |
| 7 forks | — | — | — | — | — | — | — | — | — | Deprioritize (hide or archive) |
| 9 private repos | — | — | — | — | — | — | — | — | ≤ 10 | Audited: keep private; `cassanova-dashboard` and `investments` are empty (see audit §4.12) |

## Classification summary

| Class | Repositories |
|---|---|
| **Showcase** | football-scouting, football-prediction-agent |
| **Improve** | AI-Project, xexino (profile) |
| **Reuse** | DirectoryFileGuidChanger + FileChangerGuid (→ generic Opcenter-style model tooling idea, synthetic data), salma (→ MQTT/TLS ingestion), football-scouting patterns (auth/RBAC/tenancy/audit/migrations/backup/MCP), prediction-agent ops patterns (watchdog, runbooks, immutable audit) |
| **Archive recommendation** | aahproshop, CustomerOverview, the .NET/Java exercise repos, both old portfolios (after the new site), all bootcamp-era front-end repos |
| **Deprioritize** | projectHased-sfe-, RegistraionAndLogin…, football-scout, 10 empty repos, 7 forks |

Nothing has been archived, deleted, made private or modified. All of the above are recommendations awaiting your decision.

## Pinning recommendation

**Today** (before any new work, after the clean-up):
1. football-scouting
2. football-prediction-agent
3. AI-Project (after renaming, e.g. `ai-media-pipeline`)
4. xexino profile README (not pinnable; it shows at the top automatically)

Pin only these three. Six pins padded with weak repos look worse than three strong ones.

**Target end state** (after Milestones 3–6):
1. industrial-ai-operations-platform (created 2026-11-30; design phase)
2. cloud-native-platform-infrastructure
3. production-ai-knowledge-platform
4. football-scouting (multi-tenant SaaS evidence)
5. football-prediction-agent (ML validation + reliability evidence)
6. One small, clean **C#/.NET industrial component**, e.g. an OPC UA → MQTT edge adapter built for Flagship 01 and extracted as its own repo. It turns your real .NET + MES background into visible evidence.
