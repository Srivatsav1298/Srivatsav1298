# Hi, I'm Srivatsav Saravanan

### AI Engineer in Norway building reliable, verifiable AI systems

I build AI that has to prove itself: **RAG with citations checked against the
source, agents that act behind approval gates, and evaluations that can fail
the build.** Anyone can wire up an LLM. My work is about what happens after
that — grounding, permissions, failure handling, and measurement.

**Proof, not adjectives:**

- **4+ years** of production software engineering — at Orion Innovation I
  built public-facing Tennis Australia features (profile registration,
  tournaments, search, MyTennis) for a platform serving **300,000+ players**,
  led production deployments, helped grow customers by **35%** after a full UI
  redesign, and supported a data-centre migration that cut operational costs
  by **25%**
- **MSc Data Science**, Norwegian University of Life Sciences (NMBU)
- At Agela AS I build **LLM / AI-agent / MCP delivery pipelines** (Claude
  agents with Figma and Jira) that compressed work from **weekly cycles to
  hours**, and redesigned the public face of
  [bravoTolk.no](https://bravotolk.no) and [agela.no](https://agela.no)
- Flagship project below: a Norwegian employment-law copilot whose citations
  are verified verbatim against Lovdata, with **47 automated tests** and a
  **41-question bilingual evaluation suite**

📍 Based in Asker / Oslo, Norway · Open to AI Engineer roles in **Norway,
Denmark, Sweden** and wider Europe (English-speaking teams)
🔗 [LinkedIn](https://www.linkedin.com/in/srivatsav-s/)

`Python` · `FastAPI` · `LLMs` · `RAG` · `AI Agents` · `MCP` · `Tool Calling`
· `SQL / PostgreSQL` · `AWS` · `Docker` · `GitHub Actions` · `React /
TypeScript`

---

## Selected projects

### ⚖️ [Regelverk-Copilot](https://github.com/Srivatsav1298/Regelverk-Copilot) — AI you can check against the law

Norwegian employment-law decision support where **every citation is verified
against the official Lovdata text** — zero fabricated references by design.
Deterministic calculators handle notice periods, holiday pay and overtime, so
the model never estimates what arithmetic can prove.

- Hybrid retrieval (SQLite FTS5 BM25 + Cohere embeddings, rank fusion),
  cross-lingual Norwegian/English queries
- Citation verification, deterministic safety checks, graceful provider failure
- **47 pytest tests · 41 bilingual eval questions · CI source-freshness gate**
- 🔗 [Live demo](https://regelverk-copilot.onrender.com)
- `Python` · `FastAPI` · `React` · `TypeScript` · `Cohere` · `Ollama / OpenRouter` · `Docker`

### 🛰️ [atlas](https://github.com/Srivatsav1298/atlas) — permission-aware internal AI platform

A prototype enterprise AI platform where **access control lives in SQL, not in
the prompt**: Keycloak OIDC roles, per-team knowledge bases with the permission
filter inside the query, MCP tools that act under the end user's own identity,
and evals that specifically hunt for permission leaks.

- **0 permission leaks** across boundary and outsider eval cases; citation
  validity 100% in the measured local-model run
- Model gateway (Claude + local open-weight), per-team allowlists, audit log
- Honest limitations section — what it does not solve, stated plainly
- `Python` · `FastAPI` · `PostgreSQL / pgvector` · `Keycloak` · `MCP` · `Docker`

### 🏠 [HomeOps-AI](https://github.com/Srivatsav1298/HomeOps-AI) — agents behind approval gates

Multi-tenant property-operations platform: AI triages resident requests, but
**no tool executes without human approval**, and every decision is auditable.

- Provider-neutral AI gateway (OpenAI / Anthropic / Gemini), Langfuse tracing
- Role-aware access, organisation isolation, deterministic triage evals
- Terraform + AKS deployment artifacts, CI with real PostgreSQL round-trips
- `Python` · `FastAPI` · `Next.js` · `PostgreSQL` · `Qdrant` · `Terraform`

### 📊 [Financial_AI_ReAct_Agent](https://github.com/Srivatsav1298/Financial_AI_ReAct_Agent) — transparent agents over official data

Baseline vs ReAct agents answering Norwegian household-economics questions from
**Statistics Norway (SSB)** data, with full reasoning traces so every answer can
be audited.

- Dual-agent comparison: speed vs transparency, measured not asserted
- 20-question benchmark + 50-task robustness evaluation
- `Python` · `LangChain` · `Flask` · `Ollama` · `SSB API` · `Docker`

### 🦾 [Everyday-Bot](https://github.com/Srivatsav1298/Everyday-Bot) — local-first voice assistant

A personal AI operating system: low-latency voice (Faster Whisper + Kokoro),
four-tier memory, and a capability registry so the model never gets direct OS
access.

- WebSocket realtime sync, modular service layer, glassmorphic React dashboard
- `Python` · `FastAPI` · `React` · `TypeScript` · `SQLite` · `Docker`

### ♻️ [WasteWise-AI](https://github.com/Srivatsav1298/WasteWise-AI) — numbers with a trust state

Food-waste intelligence built on one rule: **a number without a trust state is
not a number you can act on.** The data-trust engine refuses to publish figures
the pipeline cannot support.

- dbt + DuckDB warehouse, Airflow orchestration, publish gate with lineage
- 127 Python tests, browser and accessibility checks, blocked-gate proof
- `Python` · `dbt` · `DuckDB` · `Airflow` · `SQL`

---

## How I work

Understand the problem → design the workflow → build the core system → connect
models, tools and APIs → handle failures and edge cases → **test and evaluate**
→ deploy → observe and improve.

The pattern across everything above: deterministic code where correctness
matters, models where judgement matters, and measurement over vibes.

## Also here

[PakkBevis](https://github.com/Srivatsav1298/PakkBevis) (verified 3D box
packing, Norwegian/English) ·
[UseFirst](https://github.com/Srivatsav1298/UseFirst) (privacy-first food
inventory, EN/Norsk) ·
[PayFlow](https://github.com/Srivatsav1298/PayFlow) (payment reconciliation,
137 tests) ·
[Grocery-Price-Platform](https://github.com/Srivatsav1298/Grocery-Price-Platform)
(Norwegian grocery price comparison)
