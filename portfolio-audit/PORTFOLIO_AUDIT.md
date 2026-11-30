# Portfolio Audit — Milestone 1

> Career and portfolio audit, Milestone 1. Audit date: 2026-11-30. Security specifics are intentionally omitted (see §6).

## 1. Scope and method

| Item | Covered | How |
|---|---|---|
| GitHub account `xexino` | 69 repositories (61 own, 7 forks, 1 profile repo) | Listed via the session's GitHub access; every non-fork repo shallow-cloned (last 30 commits) |
| Public, non-empty own repos | 43 inspected | File inventory, languages, LOC, tests, CI, Docker, README, commit authorship, secret scan |
| Empty repos | 10 | Confirmed no commits on any branch |
| Private repos | 9 audited (update 2026-11-30) | See §4.12 |
| Live portfolio `aymanelhamoussi.vercel.app` | **Not reached** | This session's network blocks `*.vercel.app`. Its source code is not in any repository I can see (see §5) |
| CV / LinkedIn | CV v2 received (update 2026-11-30); LinkedIn not reachable | CV claims are recorded as *claimed* (E4c) in VERIFIED_SKILLS.md; code evidence is kept separate |
| Tests executed | 3 repos | `football-scouting`, `AI-Project`, `football-prediction-agent` (results in §3) |

## 2. Executive summary

1. **The account currently tells two disconnected stories.** 2021–2024: bootcamp-era MERN/React exercises, C#/.NET and Java/Spring learning projects, one tiny AWS SDK call, one MQTT-over-TLS client. Nov 2026: three large, well-engineered Python systems (football scouting SaaS, football prediction lab, AI video pipeline) built in days. Nothing yet tells the *Industrial Cloud & AI* story, apart from two small C# utilities for Siemens Opcenter EX (MES) model files and one MQTT client.
2. **The real differentiator is hidden.** Hands-on industrial-software work (MES tooling, telemetry integration, DevOps on an industrial platform) is rare and well paid in European manufacturing. GitHub shows it in exactly one 2024 console app, which needs clean-up before it can be shown (§6).
3. **The 2026 repositories are the strongest engineering evidence on the account**, with multi-tenancy, RBAC, Alembic migrations, CI with PostgreSQL, a security audit, backup/restore, walk-forward model validation, runbooks and a watchdog. But **they were authored almost entirely through Claude** (commit author "Claude", or a Claude co-author trailer). That is legitimate and increasingly normal, but it changes what the code proves. It proves you can **direct, specify, review and ship** systems with AI. On its own it does not prove you can write or debug them by hand, and senior interviews probe exactly that. The roadmap addresses this (§8).
4. **Domain fit is weak for the target roles.** Football scouting and betting simulation (prediction lab) and YouTube content generation (AI-Project) read as hobby domains. Betting can be an outright negative signal for some employers. Their *engineering* transfers; their *domain* should be de-emphasised.
5. **Some older public repos need security and confidentiality clean-up before any profile promotion** (§6).
6. **There is no GitHub profile README** (the `xexino/xexino` repo is empty), and 10 repositories are empty, which hurts first impressions.

## 3. Test results (executed in this session)

| Repository | Command | Result |
|---|---|---|
| `football-scouting` | `cd backend && pytest -q` (SQLite) | **155 passed, 3 skipped** in 115 s. The 3 skips are the PostgreSQL/Alembic tests, which need `TEST_DATABASE_URL`; CI runs them against a Postgres 16 service. |
| `AI-Project` | `pytest -q tests` | **48 passed** in 18 s (mock end-to-end; no AI models downloaded) |
| `football-prediction-agent` | `cd backend && pytest -q` | **213 passed**, 1 deprecation warning, in 129 s (README says "110 backend tests" — out of date) |

Static analysis (`ruff`, rules E,F,B,S,UP) found no serious defects in any of the three. Most findings are long lines; `B008` is FastAPI's idiomatic `Depends()`. Minor items: unused imports, `datetime.timezone.utc` modernisation, MD5/SHA1 used for non-security hashing in the prediction lab (`S324`, acceptable if not used for security).

## 4. Repository-by-repository analysis

Detailed scores are in GITHUB_REPOSITORY_SCORECARD.md. Here are the narrative findings for repos that matter.

### 4.1 `football-scouting` — "Raja Scout Intelligence" (Python, 2026-11-27 → 28)
- **Purpose:** multi-tenant B2B SaaS for football recruitment. Player database, per-90 analytics, comparison, video notes, evidence-tagged reports, governed recruitment pipeline.
- **Stack:** FastAPI 0.165, SQLAlchemy 2.1, Alembic (4 migrations), PostgreSQL/psycopg 3, Pydantic 2, PyJWT, bcrypt, MCP server (read-only tools), vanilla-JS frontend, Docker, docker-compose, devcontainer, Render blueprint, GitHub Actions (SQLite + PostgreSQL jobs), `pg_dump` backup/restore/verify scripts.
- **Architecture:** modular monolith, with routers per bounded area, a `tenancy.py` isolation layer and an audit log. It has a tenant-isolation "crawler" test that hits every endpoint across tenants. That is a strong, uncommon practice.
- **Quality:** 155 tests passing; docs cover architecture audit, stage records, security audit (2 high / 10 medium / 5 low fixed), data licensing register, API and deployment.
- **Security:** bcrypt, JWT, 6 roles, field-level redaction, login throttling, audit log. Demo password published in README (acceptable for fictional demo mode only; flagged in docs).
- **Relevance:** **high for engineering patterns** (multi-tenancy, RBAC, migrations, audit, MCP, backup/DR), low for domain.
- **Authorship:** 17/17 commits authored as "Claude".
- **Reuse:** auth/RBAC/tenancy/audit/migration/backup patterns are the best starting template for Flagship 01. The MCP server pattern carries over to the AI assistant's tool layer.

### 4.2 `football-prediction-agent` — "Football Intelligence Lab" (Python + React/TS, 2026-11-25 → 30)
- **Purpose:** autonomous data collection, statistical match prediction (Dixon-Coles + Elo ensemble, calibration), walk-forward backtests and **simulated** value betting, plus a dashboard.
- **Stack:** Python, SQLite with immutability triggers, APScheduler, React + TypeScript + Vite, Docker, 6 GitHub Actions workflows (CI, autopilot, dispatcher, watchdog, release, discussion publishing).
- **Strengths:** honest status table ("does not beat the market"), walk-forward validation, immutable audit of predictions, incident watchdog that opens and closes GitHub issues, runbooks. These are real SRE-style artefacts.
- **Risks:**
  1. The **dispatcher keeps a GitHub-hosted runner busy continuously** to run an application. That uses CI minutes as production compute, may conflict with GitHub's Actions acceptable-use terms, and is not a pattern to showcase to platform engineers. Migrate the scheduling to real infrastructure (Flagship 02) or to an on-demand cron.
  2. **Betting optics** for corporate recruiters.
- **Authorship:** 39 commits shown; 8 by you alone, 22 by you with a Claude co-author, 9 by Claude.
- **Relevance:** medium-high (data pipelines, ML validation, reliability engineering).

### 4.3 `AI-Project` — AI media production engine (Python + three.js, 2026-11-15 → 22)
- **Purpose:** resumable pipeline producing short documentary videos. Script, LLM, TTS, alignment, captions, 3D scenes rendered with headless three.js, assembly with ffmpeg, then automated QC.
- **Strengths:** staged, resumable pipeline with persisted state; provider abstraction (LLM/TTS/media); QC gates; CI validates JSON and runs mock end-to-end tests (48 pass).
- **Weaknesses:** generic name; content/brand-strategy docs dominate the README; `HMSBridge/` is an unrelated Android prototype (README only) that should be moved out.
- **Authorship:** 7 of 10 commits by Claude.
- **Relevance:** medium for Applied AI (orchestration, provider abstraction, evaluation/QC mindset); low domain fit.

### 4.4 Industrial evidence — `DirectoryFileGuidChanger`, `FileChangerGuid` (C#, Feb 2024)
- **Purpose:** console tool that regenerates GUIDs and references in **Siemens Opcenter EX** model files (`Type.ul` / `Command.ul`) when cloning functional blocks, replacing a manual task.
- **Quality:** single `Program.cs`, no tests or README; `.vs/`, `bin/` and `obj/` committed; the commit message admits a known bug ("run the program 2 times").
- **Value:** this is the **only code evidence of MES/industrial work**, and it is real, hand-written and solves an actual workflow problem.
- **Problem:** it needs confidentiality clean-up before it can be shown (§6).

### 4.5 `salma` — MQTT over TLS client + Tkinter GUI (Python, Sep 2024, with a collaborator)
- Real MQTT evidence: paho-mqtt, TLS on port 8883, topic subscription/publishing, a GUI.
- Needs security clean-up (§6). French comments, no README.
- **Reuse:** concept only. A clean MQTT/TLS ingestion service in Flagship 01 supersedes it.

### 4.6 .NET learning set — `CustomerOverview`, `LinqExercices`, `DesignPatternsCsharp` (Feb 2024)
- WPF/MVVM, ADO.NET to SQL Server, LINQ, design patterns, an Excel report emailer. These look like course/onboarding exercises (single commit each, `bin/obj/.vs` and DLLs committed).
- Evidence of C#/.NET fundamentals; not showcase material.

### 4.7 Java — `RegistraionAndLoginServiceUsingSpringBoot`, `cgmSpringBoot`, `ListBucketsAWS` (2023)
- Spring Boot + Spring Security + JPA/PostgreSQL + email confirmation tokens (tutorial-pattern); a minimal Spring MVC app; 26 lines using AWS SDK v2 to list S3 buckets ("10 hours of debugging", per its description).
- `target/` and IDE files committed.
- Evidence: Java/Spring basics; **AWS evidence is minimal**.

### 4.8 Web — `projectHased-sfe-` (Django REST + React, Nov 2023, deployed on Vercel)
- Likely an end-of-studies project ("SFE"), built on the well-known *ProShop* Django/React structure, with 8 migrations and order/product/user APIs.
- A whole virtualenv and build output are committed (10k files); needs security clean-up (§6).
- Improve-or-deprioritise candidate; not core to target roles.

### 4.9 `aahproshop` (2021–22)
- **20 of 24 commits are by the original tutorial author (`divanov11`)**; it is a copy of a public course project. Keeping it public, unlabelled, invites the question "is this your work?". **Archive recommendation** (or label clearly as a course follow-along).

### 4.10 Bootcamp-era front-end (2021–2023)
`MovieApp`, `TodoList`, `TodoListRedux`, `todo-backend`, `todo-front-end`, `shareitBack`, `Challenge-Back`, `client-ChallengeApp`, `mongo-db-challennge`, `dashboard`, `dashboardcss`, `tailwinddashboard`, `frontend-mentor-challenge-3-hours`, `frontendchallenge1`, `chalenge2`, `react-lvl1`, `reactcours3`, `FirstProjectReactjs`, `Dom-js`, `Es-6-cours`, `css-layout-gomycode`, `portrait`, `WEELITE-SEVINY`, `coursera_project_1`, `MyOldPortfolio`, `aymanElhamoussi`.
These are learning exercises, mostly with CRA default READMEs, and several committed `node_modules`-sized trees or unknown commit authors. Together they show growth but dilute the profile. **Archive recommendation** for most (archiving keeps them readable; it deletes nothing).

### 4.12 Private repositories (audited after access was granted)
| Repo | Content | Assessment |
|---|---|---|
| `CassanovaDashboard` | React 18 + Vite + Tailwind + Firebase/Firestore business dashboard (KPIs, transactions, leaderboard), Apr 2026, 3 commits | Small real-world app. Firebase web config is committed: that is normal for Firebase, but security then depends entirely on Firestore rules, which are not in the repo. Verify them. Keep private |
| `prediction-forest-model` | 147 lines of Python (Premier League prediction) next to a vendored SFML C++ SDK (~1,000 files of binaries/docs), Feb 2025 | Early prototype of the football-prediction idea; superseded. Keep private |
| `e-commerce` | Vercel Next.js Commerce starter, single commit (2023) | Template copy. Keep private |
| `templateDailyNooker` | Tailwind landing template with `node_modules` committed (2023) | Keep private |
| `react-test` | Create React App test (2024) | Keep private |
| `WEELITE-SEVINY1`, `hiba` | Small static HTML pages (2022) | Keep private |
| `cassanova-dashboard`, `investments` | Empty | Candidates for deletion (your call) |

No secrets were found in the private repos (only `.env.template` files in the Commerce starter). None of them changes the showcase list.

### 4.11 Empty or placeholder
Empty: `hms-bridge`, `xexino` (profile repo!), `salma_project`, `sharitFront`, `react-1`, `react-router`, `layout-num1`, `css-layout`, `checkpoint-react`, `test`. README-only: `football-scout`.
**Deprioritise** them; consider deleting later (your decision, not mine). `xexino/xexino` becomes the profile README in Milestone 2.

## 5. Portfolio website

- **Live site** (`aymanelhamoussi.vercel.app`): not reachable from this session (network policy), and **its source is not in any accessible repository**. It may be in a private repo, another account, or deployed from a local folder. **Needed from you:** the source location.
- **Visible source** `aymanElhamoussi` (homepage `my-new-portfolio-murex.vercel.app`, last commit May 2022): Next.js 12 + styled-components, `next export`. It follows a widely used public portfolio template (component names such as `Acomplishments` and `BackgrooundAnimation`). It lists 4 projects (MovieApp, e-commerce dashboard, ShareIt, the portfolio itself), with placeholder "not available" stamp images as live links and a link to a non-existent `MyNewPortfolio` repo.
- **Claim to verify:** its timeline says *"2021 – bachelor in computer science"*, your brief says **Electrical Engineering background**, and CV v2 lists a **BSc in Web Application & Mobile Technologies Development (2022)** and no electrical-engineering qualification. Until an EE qualification or EE work is documented, public materials should not claim an EE background.
- **Assessment:** obsolete content, broken links, template look, no industrial/cloud/AI positioning, unknown accessibility/SEO. Milestone 7 should be a rebuild rather than a patch (see roadmap). Reuse the domain and Vercel project, not the code.

## 6. Security and confidentiality findings (public repositories)

Several older public repositories contain committed credentials, key material or employer-identifying details. **The specifics are deliberately not recorded in this public document.** They were shared with the repository owner privately, together with the remediation steps: rotate, make private, and purge history where needed.

General lessons applied to all new work:
- secrets only in environment variables or a secret manager, never in code;
- `.gitignore` for build output, IDE files, databases and virtualenvs;
- secret scanning (gitleaks) in CI;
- synthetic data only;
- no employer, client or internal system names.

## 7. Strengths to build on

1. **Industrial domain experience** (MES tooling; integration and DevOps on an industrial platform since 2024, per CV v2): rare and valuable. *Must be verified against your CV and kept generic.*
2. **Polyglot base:** C#/.NET, Java/Spring, Python, JavaScript/TypeScript/React, SQL (SQL Server, PostgreSQL, SQLite, MongoDB).
3. **Strong delivery discipline in 2026 work:** tests, migrations, CI, security audits, runbooks, honest status reporting ("does not beat the market"), data-licensing governance. This mindset is exactly what senior roles look for.
4. **MQTT/TLS basics** already touched, a natural bridge to industrial telemetry.
5. **Effective use of AI coding agents** at system scale. That is a marketable skill when presented transparently.

## 8. Key risk: authorship and interview defensibility

Recruiters often skim; hiring managers and senior interviewers probe. For each flagship you must be able to:
- explain every architectural decision and its alternatives without notes;
- live-code or debug a component of it;
- answer "what broke and how did you fix it?".

Recommendations (built into the roadmap):
- Commit as **yourself** (`git config user.name/email`), with AI co-author trailers where applicable. Today `football-scouting` shows Claude as the author of every commit.
- In each flagship README, state openly: *"Developed with AI pair-programming; architecture, decisions, reviews and operations are mine."*
- **You** write ADRs and runbooks in your own words; **you** hand-implement at least one non-trivial component per flagship (e.g. the MQTT ingestion consumer, the Terraform network module, the retrieval evaluator); **you** run each incident drill.
- Keep a short engineering journal per milestone. It becomes LinkedIn posts and interview stories.
