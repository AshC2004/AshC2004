<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Ashish%20Chhabra&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=AI/ML%20Engineer%20%E2%80%A2%20Retrieval%20%C2%B7%20Agents%20%C2%B7%20Production%20ML&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="header"/>

<a href="https://github.com/AshC2004"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=680&lines=RAG+pipelines+with+honest+evaluation;MCP+tools+agents+can+actually+reason+with;Every+benchmark+reproducible+from+the+repo;44.5%25+picking-distance+cut%2C+measured+%E2%80%94+not+claimed" alt="typing"/></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/chhabra-ashish-be)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ashchh2004@gmail.com)
![Views](https://komarev.com/ghpvc/?username=AshC2004&style=flat-square&color=2c5364&label=profile+views)

</div>

B.E. AI & Data Science, NMIT Bangalore (Class of 2026) · AI/ML Engineering Intern @ [Groww](https://groww.in). I build AI systems that work beyond the notebook — retrieval with measured groundedness, tools agents can call safely, and models that drive real decisions.

**My rule: every number in my READMEs is reproducible from the repo.** Benchmarks ship with the code that produces them; claims that can't be verified get deleted, not rounded up.

---

## 🚀 Flagship Projects

<table>
<tr>
<td width="50%" valign="top">

### 🏬 [DarkStore Analytics Platform](https://github.com/AshC2004/Dark-Store-Analytics-Platform)
Nine-service quick-commerce platform: five-model demand forecasting with rolling-origin validation, NN+2-opt picker routing (**44.5% mean distance cut, 200 routes, real shelf layout**), Isolation-Forest anomaly detection, market-basket co-location analysis, LangGraph chatbot, MCP server.
`FastAPI` `scikit-learn` `statsmodels` `React` `Docker` · **93 tests**

</td>
<td width="50%" valign="top">

### 📏 [LLM Eval Harness](https://github.com/AshC2004/llm-eval-harness)
Groundedness scoring and per-sentence hallucination detection for RAG/agent outputs, with cross-run regression tracking. Offline, deterministic, CI-gated. Cross-scorer study on 52 labeled drafts publishes where lexical scoring wins (100% easy) *and where every scorer fails* (status-flip fabrications) — the measured case for semantic review.
`Python` `TF-IDF` `CLI` · **72 tests**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗄 [Semantic SQL MCP](https://github.com/AshC2004/semantic-sql-mcp)
Postgres warehouse exposed to AI agents through three microservices: semantic column mapping with JOIN-path discovery, per-analyst row-level security, AST-validated SQL with table allowlists — fail-closed by design.
`FastMCP` `sqlglot` `PostgreSQL` · **58 tests · 16 tools**

</td>
<td width="50%" valign="top">

### 🔀 [LLM Gateway](https://github.com/AshC2004/llm-gateway)
Multi-provider request gateway: explicit/round-robin/fallback routing, jittered exponential-backoff retries, per-request cost tracking, SQLite request log. Providers are dependency-injected and transport-tested.
`FastAPI` `httpx` `SQLite` · **39 tests**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡 [fin-crm](https://github.com/AshC2004/fin-crm)
Fintech CRM where Postgres RLS — not application code — is the authorization backstop. Agent drafts pass a groundedness gate whose **limits are benchmarked and published** (easy fabrications: 0 served; hard status-flips: caught by the audit/review layer, not the gate). Ships its own **MCP server**; [live demo transcript](https://github.com/AshC2004/fin-crm/blob/main/docs/demo-transcript.txt) in-repo.
`FastAPI` `PostgreSQL RLS` `FastMCP` `JWT` · **33 tests**

</td>
<td width="50%" valign="top">

### 🔗 One design, many repos
Same discipline everywhere: evaluation before serving, least-privilege data access, typed tool contracts. Each repo stands alone — the map shows shared patterns, not runtime coupling.

</td>
</tr>
</table>

```mermaid
flowchart LR
    subgraph serving["Serving"]
        GW["LLM Gateway<br/>routing - retries - cost"]
        CONV["Conversation API<br/>SSE - rate limits"]
        DOC["Document Intelligence<br/>RAG + attribution"]
    end
    subgraph trust["Trust & access"]
        EVAL["LLM Eval Harness<br/>groundedness - regression"]
        SEM["Semantic SQL MCP<br/>RLS - AST-validated SQL"]
        CRM["fin-crm<br/>RLS - gated drafts - audit"]
    end
    subgraph agents["Agent surface (MCP)"]
        CRMMCP["fin-crm MCP<br/>5 typed tools"]
        TOOLS["financial - data-contract<br/>job-tracker - expense - reddit"]
    end
    CRMMCP == "wired: JWT + gated API" ==> CRM
    CONV -. "pattern: routing" .-> GW
    DOC -. "pattern: cost + retries" .-> GW
    DOC -. "pattern: groundedness" .-> EVAL
    CRM -. "pattern: serve-time gate" .-> EVAL
    SEM -. "pattern: RLS backstop" .-> CRM
    TOOLS -. "pattern: typed contracts" .-> SEM
```

*Bold edge = wired today (fin-crm MCP calls the fin-crm API). Dashed edges = shared design patterns, not runtime calls — every repo works standalone.*

## 🧰 The MCP Shelf — tools agents can call

| Server | What it gives an agent |
|---|---|
| [**fin-crm**](https://github.com/AshC2004/fin-crm) | Own customers CRUD + groundedness-gated outreach drafts — RLS and audit enforced server-side, no bypass path |
| [**financial-server**](https://github.com/AshC2004/mcp-financial-server) | Company profiles, financial reports, prices, analyst ratings over Supabase Postgres |
| [**data-contract MCP**](https://github.com/AshC2004/MCP) | Schema-change impact analysis — trace a column change through downstream consumers |
| [**job-tracker**](https://github.com/AshC2004/job-tracker-mcp-server) | Hiring pipeline with validated stage transitions and follow-up reminders |
| [**expense-tracker**](https://github.com/AshC2004/expense-tracker-mcp-server) | Integer-paise money math (exact sums), validated category taxonomy |
| [**reddit**](https://github.com/AshC2004/mcp-reddit) | Subreddit feeds and full comment trees — no API keys |

<details>
<summary><b>📦 More projects</b></summary>

| Project | Description |
|---------|-------------|
| [Conversation API](https://github.com/AshC2004/conversation-api) | SSE-streaming chat backend: per-user rate limits, token/cost accounting, ownership on every route |
| [Document Intelligence](https://github.com/AshC2004/document-intelligence) | LangChain + Pinecone RAG for technical Q&A with source attribution |
| [Email Service](https://github.com/AshC2004/Email_Service) | Transactional email API: RabbitMQ workers, Redis rate limiting, retry with dead-letter queues, containerized |
| [NSE Portfolio Analytics](https://github.com/AshC2004/Python_Projects/tree/main/NSE%20Portfolio%20Analytics) | Streamlit risk dashboard: VaR 95/99, Sharpe, correlations on live Yahoo Finance data |
| [TOON](https://github.com/AshC2004/TOON-Token-Object-Oriented-Notation-) | Experimental lossy code-summary notation for LLM context budgets — benchmark included, roundtrip in progress |
| [Streamr](https://github.com/AshC2004/Netflx_Clone_Streamr) | Netflix-style UI in pure HTML/CSS — zero JS, 370 KB of WebP, [live demo](https://melodious-dragon-63a3ee.netlify.app/) |
| [How to GitHub](https://github.com/AshC2004/How_to_Github) | Git workflow guide: branching, collaboration, automation, CI/CD |

</details>

---

## 💼 Industry Experience

**AI/ML Engineering Intern @ [Groww](https://groww.in)** — production ML and agent systems in Indian fintech. The internals stay at work; the open-source repos here are where I build the same problem classes on my own time:

| Production problem class | My public take |
|---|---|
| Grounding LLM answers in customer-facing data | [Document Intelligence](https://github.com/AshC2004/document-intelligence) · [LLM Eval Harness](https://github.com/AshC2004/llm-eval-harness) |
| Safe agent access to financial data | [MCP Financial Server](https://github.com/AshC2004/mcp-financial-server) · [Semantic SQL MCP](https://github.com/AshC2004/semantic-sql-mcp) (RLS, AST-validated queries) |
| Conversational backends at user scale | [Conversation API](https://github.com/AshC2004/conversation-api) (SSE, rate limits, cost accounting) |
| Reliable multi-provider LLM infrastructure | [LLM Gateway](https://github.com/AshC2004/llm-gateway) (routing, retries, per-request cost) |
| Multi-tenant customer data with agent assist | [fin-crm](https://github.com/AshC2004/fin-crm) (Postgres RLS backstop, groundedness-gated drafts, full audit trail) |

*All repos: personal time, personal code — no proprietary systems, data, or architecture.*

---

## 🛠 Stack

<div align="center">

![Skills](https://skillicons.dev/icons?i=python,fastapi,sklearn,postgres,sqlite,redis,rabbitmq,docker,react,js,git,github&perline=12)

</div>

```
AI/ML     LangChain · LangGraph · RAG · MCP · Pinecone · OpenAI API · Groq · Google AI
Data      Pandas · NumPy · statsmodels · Streamlit · ETL · Statistical Modeling
Backend   FastAPI · Supabase · PostgreSQL · SSE · REST · Docker Compose
```

---

## 📊 By the Numbers

<div align="center">

<a href="https://github.com/AshC2004">
<img height="160" src="https://streak-stats.demolab.com?user=AshC2004&theme=transparent&hide_border=true&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF" alt="streak"/>
</a>

</div>

<div align="center">

**421 automated tests across the portfolio** · every flagship repo CI-gated · every benchmark regenerable with one command

</div>

---

## 🎯 Currently

- 🎓 B.E. AI & Data Science @ NMIT Bangalore — 8.5 CGPA, Class of 2026
- 🔬 Building: serve-time groundedness gates (fin-crm) and agent-safe data access layers
- 📜 Deep Learning Specialization (Coursera) · Bloomberg Technology Program
- 🏛 VP @ AUGMENTiX (AI & DS society) · Secretary @ IEEE CIS

**Open to:** AI/ML Engineering · Data Science · Backend Engineering

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%" alt="footer"/>

</div>