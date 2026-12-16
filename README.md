# Minh Hoang Ton

**Computing & Mathematics @ Queen's University** · I build backend and developer-security tooling in Go, with LLMs where they actually help.

Looking for **Summer 2027 software / AI engineering internships**. Available from **May 2027** for 4-month roles or 12–16-month placements (Queen's QUIP). Based in Kingston, ON; open to anywhere in Canada.

[LinkedIn](https://www.linkedin.com/in/minh-hoang-ton) · [minhhoang.ton@queensu.ca](mailto:minhhoang.ton@queensu.ca)

## Currently building

- **[ZeroTrust.sh](https://github.com/hoangharry-tm/ZeroTrust.sh) — a white-box agentic penetration tester for web apps.** It boots the target from its own source and compose file in an isolated Docker sandbox, lets an LLM agent team attack it, and reports only the vulnerabilities whose exploit a deterministic oracle confirmed on a freshly reset target — "no exploit, no report." I designed the architecture and the agent team and built it with Claude Code; it's a from-scratch Go rewrite with a reproducible benchmark apparatus. A benchmark scorecard is coming.
- **A self-hosted multi-agent system, run as infrastructure-as-code.** Specialized agents run in rootless, capability-dropped sandboxes on a server with no inbound ports. Backups are tested by an automated monthly restore. A write-up is coming.

## Experience

**AI Intern, VNG Group (ZingPlay Studio)**, Ho Chi Minh City · Jun–Aug 2026
Designed and built, with Claude Code, an AI-assisted security scanner: static code-graph analysis (Joern, OpenGrep, Trivy) paired with an LLM reviewer (OpenAI SDK, Ollama) making capped, logged queries, with PostgreSQL scan history, an opt-in Docker sandbox, and an OWASP Benchmark scoring harness. Demoed to the studio's engineers.

**Software Engineer Intern, Bravo Software**, Ho Chi Minh City · May–Jun 2026
Adapted an open-source WebRTC tool for internal screen sharing — built the UI and room features (numeric room IDs and session teardown); used by about 200 employees after a separate team integrated it into the company's office app. Built the Aethel Workspace reception app (Go + PostgreSQL backend, ~50 REST endpoints over 22 migrations, Nuxt/Vue frontend): document intake and department routing, live (SSE) notifications, role-based access control, JWT + Argon2id auth, and a hash-chained audit log — a prototype demoed to management.

**Full-Stack Developer, WebStraw — Medevi**, Kingston · Nov 2025–Mar 2026
Built a Next.js front end with TanStack Query caching for data fetching and mutations, on top of a FastAPI backend.

**Teaching Assistant, CISC 235 (Data Structures), Queen's University** · Dean's Honours List

## Toolbox

- **Languages:** Go, Python, TypeScript, Java, C/C++, SQL, Bash; learning Zig
- **Backend & data:** Postgres, FastAPI, REST, OAuth2/JWT, WebRTC
- **Frontend:** React, Next.js, Vue/Nuxt, TanStack Query, HTML/CSS
- **Security & analysis:** static analysis (CPG, taint), Joern, Semgrep/OpenGrep, Trivy, Sigstore; Google Cybersecurity Certificate
- **Infra:** Linux, Docker (rootless), systemd, Tailscale, Nix, GitHub Actions

---

Outside of code I play guitar and sing. I'm from Vietnam 🇻🇳 and studying in Canada.
