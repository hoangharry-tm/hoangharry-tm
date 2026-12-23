# Minh Hoang Ton

**Computing & Mathematics @ Queen's University** · I build backend systems, developer tooling, and agentic AI — in Go and Zig, with LLMs where they actually help.

Looking for **Summer 2027 software / AI engineering internships**. Available from **May 2027** for 4-month roles or 12–16-month placements (Queen's QUIP). Based in Kingston, ON; open to anywhere in Canada.

[LinkedIn](https://www.linkedin.com/in/minh-hoang-ton) · [minhhoang.ton@queensu.ca](mailto:minhhoang.ton@queensu.ca)

## Currently building

- **[ZeroTrust.sh](https://github.com/hoangharry-tm/ZeroTrust.sh) — a white-box agentic web-app pentester.** It boots a target from source in an isolated Docker sandbox, lets an LLM agent team attack it, and reports a vulnerability only when a deterministic oracle confirms the exploit on a reset target — "no exploit, no report." First benchmark (285 cells): across 142 patched-twin cells, 0 true false positives (1 confirm adjudicated as owner access) and 18 wrong claims actively refuted on patched code; optional capability plugins showed no gain over baseline. [Full results →](https://hoangharry-tm.github.io/ZeroTrust.sh/benchmarks/)
- **[Agentry](https://github.com/hoangharry-tm/agentry) — a multi-agent orchestration platform that puts teams of specialized AI agents on real, multi-step work.** Its first team runs my job search: scouting postings across ATS boards, scoring fit, drafting tailored résumés and outreach, and tracking every contact and application in a private dashboard for me to review and send. Self-hosted, security-first, built on Nous Research's Hermes Agent, and managed as infrastructure-as-code.

## Experience

**Researcher, Medevi**, Kingston · Oct 2026–Present<br>
Leading a 3-person team building a pre-registered benchmark that tests whether small extraction models paired with deterministic calculator code can match GPT-4o agents on clinical calculations. Co-wrote the study protocol; building the Python/Bash evaluation harness and infrastructure that host and score every model. Prototyping researcher-facing tools in SolidJS and React, and presenting progress to the lab weekly.

**Full-Stack Developer, Medevi**, Kingston · Nov 2025–Mar 2026<br>
Built the first version of Medevi's web platform end to end (Next.js, TypeScript, FastAPI), working directly with the VP to turn early product ideas into features; the product still runs on this foundation. Added client-side caching with TanStack Query and moved the Python backend to uv and uvicorn for reproducible deploys.

**AI Intern, VNG Group (ZingPlay Studio)**, Ho Chi Minh City · Jun–Aug 2026<br>
Designed and built, with Claude Code, an AI-assisted security scanner: static code-graph analysis (Joern, OpenGrep, Trivy) paired with an LLM reviewer (OpenAI SDK, Ollama) making capped, logged queries, with PostgreSQL scan history, an opt-in Docker sandbox, and an OWASP Benchmark scoring harness. Demoed to the studio's engineers.

**Software Engineer Intern, Bravo Software**, Ho Chi Minh City · May–Jun 2026<br>
Adapted an open-source WebRTC tool for internal screen sharing — built the UI and room features (numeric room IDs and session teardown); used by about 200 employees after a separate team integrated it into the company's office app. Built the Aethel Workspace reception app (Go + PostgreSQL backend, ~50 REST endpoints over 22 migrations, Nuxt/Vue frontend): document intake and department routing, live (SSE) notifications, role-based access control, JWT + Argon2id auth, and a hash-chained audit log — a prototype demoed to management.

**Teaching Assistant, CISC 235 (Data Structures), Queen's University** · Dean's Honours List

## Toolbox

- **Languages:** Go, Zig, Python, TypeScript, Java, C/C++, SQL, Bash
- **Backend & data:** Postgres, SQLite / libSQL (Turso), DuckDB, FastAPI, REST, OAuth2/JWT, WebRTC, database internals (OLTP/OLAP/HTAP — MySQL, Vitess, TigerBeetle, Snowflake), storage-engine design
- **Frontend:** React, Next.js, Vue/Nuxt, SolidJS, TanStack Query, HTML/CSS
- **Security & analysis:** static analysis (CPG, taint), Joern, Semgrep/OpenGrep, Trivy, Sigstore; Google Cybersecurity Certificate
- **Infra:** Linux, Docker, systemd, Tailscale, Nix, GitHub Actions

---

Outside of code I play guitar and sing. I'm from Vietnam 🇻🇳 and studying in Canada.
