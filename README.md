<div align="center">

# Fernando Ortiz

**Software Engineer · Full-Stack, Google Cloud Platform (GCP) & Applied AI**

I build typed web apps on the edge, manage GCP infrastructure with Python Pulumi, write BigQuery CI/CD pipelines, design custom multi-agent AI setups, and mod Unity games in C#.

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-fortiz.dev-E0522D?style=for-the-badge)](https://fortiz.dev/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernando-o-b44571427/)
[![Fontis Live](https://img.shields.io/badge/LIVE_PROJECT-fontisfisio.me-3B7167?style=for-the-badge)](https://fontisfisio.me/)
![Location](https://img.shields.io/badge/GUATEMALA-333333?style=for-the-badge)
![Timezone](https://img.shields.io/badge/UTC--6-1E3A8A?style=for-the-badge)

</div>

---

Most of what I build starts from a messy real problem: spreadsheets teams outgrew, manual Google Cloud setups, or data nobody can trace. I like owning the full path from infrastructure and SQL pipelines down to the UI people actually click.

### Google Cloud Platform (GCP) & Pulumi IaC

I write reusable **Python Pulumi Component Resources (`pulumi-gcp`)** to stand up and govern secure, multi-product data apps on GCP:

- **Compute & Zero-Trust Access:** Cloud Run v2 (with optional per-product service isolation), Identity-Aware Proxy (IAP) with `/p/<product>/` path-prefix route isolation and 24-hour re-authentication, and VPC subnetwork integration.
- **Data & Catalog:** BigQuery (datasets, delete-before-replace authorized views, serialized dataset ACL chains), Dataplex Data Products / Knowledge Catalog, GCS ingestion pipelines, and Cloud Jobs / Serving.
- **Security & Testing:** Secret Manager mounted as volume files (never environment variables), dedicated runtime Service Accounts with least-privilege IAM, keyless **GitHub Actions** deploys via **Workload Identity Federation (OIDC)**, `mypy`, `black`, `pytest`, **Hypothesis** property-based fuzz testing, and machine-checked spec parity tests.

---

### Core Focus

- **Full-Stack Edge Web Apps** — React 19, Vue 3, TypeScript, Hono, Cloudflare Workers, Cloudflare D1, Drizzle ORM, and Zod—with RBAC, HMAC signing, rate limiting, cron triggers, and `HTTP 409` roster-shrink safety guards.
- **Google Cloud & CI/CD** — Declarative Pulumi Python components, ephemeral PR staging deploy/teardown, YAML policy checks, automated SemVer release tagging, and keyless GCP OIDC workflows.
- **Data Engineering & BigQuery SQL** — Multi-CTE BigQuery Standard SQL (`QUALIFY ROW_NUMBER()`, `UNNEST(ARRAY<STRUCT<>>)`, `SAFE_CAST`), Python ETL, dual-runtime Python/JS Levenshtein reconciliation, Erlang-C queuing models, and interactive BI data-lineage graphs.
- **Applied & Multi-Agent AI** — Custom OpenCode multi-agent orchestration (tiered routing, `Trivial / Fast / Strict` risk gates, independent cross-model verification), least-privilege Node/ESM MCP wrappers, zero-exposure `.env` tooling, deterministic KPI guardrails, RAG/KB assistants, batch LLM pipelines, and Call RCA.
- **C# Runtime Tooling & Client Web** — BepInEx 5 + HarmonyLib runtime patches with .NET reflection and `F8` Unity IMGUI overlays, Electron desktop utilities, PowerShell VPN/proxy automation, and live client builds like [Fontis Fisioterapia](https://fontisfisio.me/).

---

### Featured Public Work

- **[Portfolio (`fortiz.dev`)](https://fortiz.dev/)** — Bilingual (`EN`/`ES`) portfolio set in Archivo, Bodoni Moda, and IBM Plex with interactive architecture simulations, a custom WebGL GLSL hero, strict CSP, a DevTools console easter egg (`ortiz.help()`), and a Cloudflare Worker contact backend hardened against Gemini-in-Gmail prompt injection.
- **[Fontis Fisioterapia (`fontisfisio.me`)](https://fontisfisio.me/)** — Home-visit physiotherapy site in Guatemala built with React 19, TypeScript, Tailwind CSS v4, Motion, liquid SVG reveals, an interactive body-zone explorer, 4-step WhatsApp + `.ics` booking flow, and Firefox Mobile/GeckoView tuning.

---

### Tech Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-1F2428?style=flat-square&logo=typescript&logoColor=3178C6) ![JavaScript](https://img.shields.io/badge/JavaScript-1F2428?style=flat-square&logo=javascript&logoColor=F7DF1E) ![Python](https://img.shields.io/badge/Python_3.10+-1F2428?style=flat-square&logo=python&logoColor=3776AB) ![SQL](https://img.shields.io/badge/BigQuery_SQL-1F2428?style=flat-square&logo=google-bigquery&logoColor=669DF6) ![C#](https://img.shields.io/badge/C%23-1F2428?style=flat-square&logo=dotnet&logoColor=512BD4) ![PowerShell](https://img.shields.io/badge/PowerShell-1F2428?style=flat-square) ![HTML5](https://img.shields.io/badge/HTML5-1F2428?style=flat-square&logo=html5&logoColor=E34F26) ![CSS3](https://img.shields.io/badge/CSS3-1F2428?style=flat-square&logo=css3&logoColor=1572B6) ![YAML](https://img.shields.io/badge/YAML-1F2428?style=flat-square) |
| **Google Cloud (GCP) & IaC** | ![GCP](https://img.shields.io/badge/Google_Cloud-1F2428?style=flat-square&logo=google-cloud&logoColor=4285F4) ![Pulumi](https://img.shields.io/badge/Pulumi_Python-1F2428?style=flat-square&logo=pulumi&logoColor=8A3391) ![Cloud Run](https://img.shields.io/badge/Cloud_Run_v2-1F2428?style=flat-square&logo=google-cloud&logoColor=4285F4) ![IAP](https://img.shields.io/badge/Identity--Aware_Proxy-1F2428?style=flat-square) ![BigQuery](https://img.shields.io/badge/BigQuery-1F2428?style=flat-square&logo=google-bigquery&logoColor=669DF6) ![Dataplex](https://img.shields.io/badge/Dataplex-1F2428?style=flat-square) ![Secret Manager](https://img.shields.io/badge/Secret_Manager-1F2428?style=flat-square) ![IAM](https://img.shields.io/badge/Least--Privilege_IAM-1F2428?style=flat-square) ![GCS](https://img.shields.io/badge/Cloud_Storage-1F2428?style=flat-square) |
| **Frontend & Data Viz** | ![React](https://img.shields.io/badge/React_19-1F2428?style=flat-square&logo=react&logoColor=61DAFB) ![Vue](https://img.shields.io/badge/Vue_3-1F2428?style=flat-square&logo=vuedotjs&logoColor=4FC08D) ![Vite](https://img.shields.io/badge/Vite-1F2428?style=flat-square&logo=vite&logoColor=646CFF) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-1F2428?style=flat-square&logo=tailwindcss&logoColor=06B6D4) ![Motion](https://img.shields.io/badge/Motion-1F2428?style=flat-square&logo=framer&logoColor=white) ![TanStack](https://img.shields.io/badge/TanStack_Query_&_Table-1F2428?style=flat-square) ![ECharts](https://img.shields.io/badge/ECharts-1F2428?style=flat-square) ![DuckDB-Wasm](https://img.shields.io/badge/DuckDB--Wasm-1F2428?style=flat-square) ![Perspective](https://img.shields.io/badge/Perspective-1F2428?style=flat-square) |
| **Backend & Edge** | ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-1F2428?style=flat-square&logo=cloudflare&logoColor=F38020) ![Hono](https://img.shields.io/badge/Hono-1F2428?style=flat-square) ![Cloudflare D1](https://img.shields.io/badge/Cloudflare_D1-1F2428?style=flat-square) ![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-1F2428?style=flat-square) ![Zod](https://img.shields.io/badge/Zod-1F2428?style=flat-square) ![RBAC & HMAC](https://img.shields.io/badge/RBAC_&_HMAC-1F2428?style=flat-square) ![Apps Script](https://img.shields.io/badge/Google_Apps_Script_&_Clasp-1F2428?style=flat-square) ![Twilio](https://img.shields.io/badge/Twilio_WhatsApp/SMS-1F2428?style=flat-square) ![Gmail API](https://img.shields.io/badge/Gmail_API-1F2428?style=flat-square) |
| **Applied AI & Agents** | ![OpenCode](https://img.shields.io/badge/OpenCode_Multi--Agent-1F2428?style=flat-square) ![MCP](https://img.shields.io/badge/Custom_MCP_Wrappers-1F2428?style=flat-square) ![RAG](https://img.shields.io/badge/RAG_&_Knowledge_Bases-1F2428?style=flat-square) ![Deterministic AI](https://img.shields.io/badge/Deterministic_Guardrails-1F2428?style=flat-square) ![Prompt Security](https://img.shields.io/badge/Prompt--Injection_Defense-1F2428?style=flat-square) |
| **CI/CD, Testing & Runtime** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions_OIDC-1F2428?style=flat-square&logo=githubactions&logoColor=2088FF) ![Git](https://img.shields.io/badge/Git-1F2428?style=flat-square&logo=git&logoColor=F05032) ![Vitest](https://img.shields.io/badge/Vitest-1F2428?style=flat-square) ![Pytest](https://img.shields.io/badge/Pytest-1F2428?style=flat-square) ![Hypothesis](https://img.shields.io/badge/Hypothesis_Fuzz-1F2428?style=flat-square) ![Mypy](https://img.shields.io/badge/Mypy-1F2428?style=flat-square) ![BepInEx](https://img.shields.io/badge/BepInEx_5_&_Harmony-1F2428?style=flat-square) ![Electron](https://img.shields.io/badge/Electron-1F2428?style=flat-square) |

---

<div align="center">
  <sub>Open to Senior Full-Stack, Cloud IaC & Applied AI roles · <a href="https://fortiz.dev/">fortiz.dev</a> · <a href="https://www.linkedin.com/in/fernando-o-b44571427/">Connect on LinkedIn</a></sub>
</div>
