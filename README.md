# Hi, I'm Srivatsav Saravanan

### AI Engineer in Norway building reliable, verifiable AI systems

I build AI that has to prove itself. Retrieval with citations checked against
the source. Agents that act only with human approval. Evaluations that can
fail the build. Anyone can wire up a model. My work is about what happens
after that. Grounding, permissions, failure handling and measurement.

**Proof, not adjectives:**

- **4+ years** of production software engineering. At Orion Innovation I
  built public facing Tennis Australia features covering profile registration,
  tournaments, search and MyTennis for a platform serving **300,000+ players**.
  I led production deployments, helped grow customers by **35%** after a full
  redesign of the interface, and supported a data centre migration that cut
  operational costs by **25%**.
- **MSc Data Science**, Norwegian University of Life Sciences (NMBU)
- At Agela AS I build delivery pipelines with LLM agents and MCP tools,
  using Claude agents with Figma and Jira. Work that took **weekly cycles now
  takes hours**. I also redesigned the public face of
  [bravoTolk.no](https://bravotolk.no) and [agela.no](https://agela.no).
- My flagship project below is a Norwegian employment law copilot whose
  citations are verified word for word against Lovdata, backed by
  **47 automated tests** and a **41 question bilingual evaluation suite**.

📍 Based in Asker / Oslo, Norway · Open to AI Engineer roles in **Norway,
Denmark, Sweden** and wider Europe with English speaking teams
🔗 [LinkedIn](https://www.linkedin.com/in/srivatsav-s/)

`Python` · `FastAPI` · `LLMs` · `RAG` · `AI Agents` · `MCP` · `Tool Calling`
· `SQL / PostgreSQL` · `AWS` · `Docker` · `GitHub Actions` · `React /
TypeScript`

---

## Selected projects

### ⚖️ [Regelverk-Copilot](https://github.com/Srivatsav1298/Regelverk-Copilot): AI you can check against the law

Norwegian employment law decision support where **every citation is verified
against the official Lovdata text**. Fabricated references are impossible by
design. Deterministic calculators handle notice periods, holiday pay and
overtime, so the model never estimates what arithmetic can prove.

- Hybrid retrieval with SQLite FTS5 BM25 and Cohere embeddings, with rank
  fusion and queries in Norwegian and English
- Citation verification, deterministic safety checks and graceful handling
  when a provider fails
- **47 pytest tests · 41 bilingual eval questions · CI gate on source
  freshness**
- 🔗 [Live demo](https://regelverk-copilot.onrender.com)
- `Python` · `FastAPI` · `React` · `TypeScript` · `Cohere` · `Ollama /
  OpenRouter` · `Docker`

### 🛰️ [atlas](https://github.com/Srivatsav1298/atlas): internal AI platform built around permissions

A prototype enterprise AI platform where **access control lives in SQL, not in
the prompt**. Keycloak OIDC roles decide what each team can see. The
permission filter sits inside the query itself. MCP tools act under the
identity of the person using them, and the evals specifically hunt for
permission leaks.

- **0 permission leaks** across boundary and outsider eval cases, with
  citation validity at 100% in the measured local model run
- Model gateway covering Claude and local open weight models, with allowlists
  per team and a full audit log
- An honest limitations section that states plainly what it does not solve
- `Python` · `FastAPI` · `PostgreSQL / pgvector` · `Keycloak` · `MCP` ·
  `Docker`

### 🏠 [HomeOps-AI](https://github.com/Srivatsav1298/HomeOps-AI): agents that wait for approval

Property operations platform serving multiple organisations. AI triages
resident requests, but **no tool executes without human approval**, and every
decision can be audited afterwards.

- One gateway across OpenAI, Anthropic and Gemini, with Langfuse tracing
- Access based on role, isolation between organisations and deterministic
  triage evals
- Terraform and AKS deployment artifacts, with CI running real PostgreSQL
  round trips
- `Python` · `FastAPI` · `Next.js` · `PostgreSQL` · `Qdrant` · `Terraform`

### 📊 [Financial_AI_ReAct_Agent](https://github.com/Srivatsav1298/Financial_AI_ReAct_Agent): transparent agents over official data

A plain baseline agent and a ReAct agent answering Norwegian household
economics questions from **Statistics Norway (SSB)** data. Full reasoning
traces mean every answer can be audited.

- The two agents compared on speed and transparency, measured rather than
  asserted
- 20 question benchmark plus a 50 task robustness evaluation
- `Python` · `LangChain` · `Flask` · `Ollama` · `SSB API` · `Docker`

### 🦾 [Everyday-Bot](https://github.com/Srivatsav1298/Everyday-Bot): voice assistant that stays on your machine

A personal AI operating system with voice that responds quickly through
Faster Whisper and Kokoro, layered memory, and a capability registry so the
model never gets direct access to the operating system.

- Realtime sync over WebSocket, a modular service layer and a React
  dashboard
- `Python` · `FastAPI` · `React` · `TypeScript` · `SQLite` · `Docker`

### ♻️ [WasteWise-AI](https://github.com/Srivatsav1298/WasteWise-AI): numbers with a trust state

Food waste intelligence built on one rule. **A number without a trust state
is not a number you can act on.** The engine refuses to publish figures the
pipeline cannot support.

- dbt and DuckDB warehouse with Airflow orchestration and a publish gate
  that keeps lineage
- 127 Python tests, browser and accessibility checks, and proof that the
  gate blocks bad data
- `Python` · `dbt` · `DuckDB` · `Airflow` · `SQL`

---

## How I work

Understand the problem → design the workflow → build the core system → connect
models, tools and APIs → handle failures and edge cases → **test and
evaluate** → deploy → observe and improve.

The pattern across everything above is simple. Deterministic code where
correctness matters. Models where judgement matters. Measurement over vibes.

## Also here

[PakkBevis](https://github.com/Srivatsav1298/PakkBevis) (verified 3D box
packing in Norwegian and English) ·
[UseFirst](https://github.com/Srivatsav1298/UseFirst) (household food
inventory in English and Norwegian) ·
[PayFlow](https://github.com/Srivatsav1298/PayFlow) (payment reconciliation
with 137 tests) ·
[Grocery-Price-Platform](https://github.com/Srivatsav1298/Grocery-Price-Platform)
(Norwegian grocery price comparison)
