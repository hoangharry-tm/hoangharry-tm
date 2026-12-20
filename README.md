# Minh Hoang Ton

**Computing & Mathematics @ Queen's University** · I build backend systems, developer tooling, and agentic AI — in Go and Zig, with LLMs where they actually help.

Looking for **Summer 2027 software / AI engineering internships**. Available from **May 2027** for 4-month roles or 12–16-month placements (Queen's QUIP). Based in Kingston, ON; open to anywhere in Canada.

[LinkedIn](https://www.linkedin.com/in/minh-hoang-ton) · [minhhoang.ton@queensu.ca](mailto:minhhoang.ton@queensu.ca)

## Currently building

- **[ZeroTrust.sh](https://github.com/hoangharry-tm/ZeroTrust.sh) — a white-box agentic penetration tester for web apps.** It boots the target from its own source and compose file in an isolated Docker sandbox, lets an LLM agent team attack it, and reports only the vulnerabilities whose exploit a deterministic oracle confirmed on a freshly reset target — "no exploit, no report." I designed the architecture and the agent team and built it with Claude Code; it's a from-scratch Go rewrite with a reproducible benchmark apparatus. A benchmark scorecard is coming.
- **[Agentry](https://github.com/hoangharry-tm/agentry) — a self-hosted multi-agent "company," run entirely as infrastructure-as-code.** Tiered agents (an HQ chief-of-staff over team executives, managers, and cheap worker models) run on a server with no inbound ports, every tool executing inside rootless, capability-dropped sandboxes it can't break out of, and a quota governor tiers each model by usage to keep cost in line. Personas, config, host hardening, tested backups, and a one-command rebuild all live in git, so every change is a reviewable diff. Built on Nous Research's Hermes Agent.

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
