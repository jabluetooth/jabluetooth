# Hey there! I'm Fil Heinz 👋

### `Automation & AI Solutions Engineer` · `n8n / REST / Webhooks` · `TypeScript & Python`

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://www.filheinzrelatorre.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://ph.linkedin.com/in/filheinzrelatorre)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:filheinz27@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jabluetooth)

---

```yaml
name: Fil Heinz O. Re La Torre
location: Silay City, Negros Occidental 🇵🇭 (Remote)
education: BS Computer Engineering @ TUP-Visayas
focus: Building automations & integrations that go live in days, not months
superpower: Wiring CRMs, APIs, databases, and LLMs into reliable end-to-end workflows
```

---

## ⚡ What I Do

I build **practical automation and integration solutions** - connecting CRMs, ops platforms, AI services, and databases into workflows that just run. I work in **n8n, Python, and TypeScript**, design **REST/webhook/OAuth integrations**, and put **LLMs to work on real business processes** (content generation, document tailoring, support triage, semantic dedup). I care about systems that don't block, don't lose state, and degrade gracefully when an upstream API misbehaves.

> *"Automate what a computer should do, surface what a human needs to see."*

---

## 🔥 Featured Projects

### 🎯 [Match](https://github.com/jabluetooth/match) - AI Job-Matching SaaS with an n8n Automation Backend &nbsp; · &nbsp; [live ↗](https://matchby.filheinzrelatorre.com)

A thin Next.js app talking to a **6-webhook n8n backend over signed (`x-webhook-secret`) calls**. Long-running work - scraping, LLM scoring, resume tailoring, PDF rendering - runs **asynchronously** in n8n while the app polls Postgres for completion, so the UI never blocks or loses state. Integrates JSearch, RSS feeds, NewsData.io, Groq, PDFShift, and Gmail; defensive LLM-JSON parsing degrades visibly instead of breaking.

`n8n` · `Webhooks` · `Next.js` · `TypeScript` · `PostgreSQL / Prisma` · `Groq` · `Clerk` · `Vercel`

### 📰 [ZeroPress](https://github.com/jabluetooth/zeropress) - Zero-Touch AI Content Pipeline &nbsp; · &nbsp; [live ↗](https://zeropressby.filheinzrelatorre.com)

A **37-node n8n pipeline** that runs every 6 hours (or on demand): scans 4 trend sources, dedupes and ranks, selects a topic with an LLM + brand-safety gate, researches it via parallel Google Search queries, writes a 1,500-2,500 word SEO article, generates a cover image, publishes via an authenticated REST API, emails subscribers, and logs every run. **Fully autonomous, $0/month infra.**

`n8n` · `Groq` · `Hugging Face FLUX` · `SerpAPI` · `Supabase` · `Brevo` · `REST API` · `Next.js`

### 🔍 [Mimo](https://github.com/jabluetooth/mimo) - RAG-Powered Internal Knowledge Assistant &nbsp; · &nbsp; [live ↗](https://mimoby.filheinzrelatorre.com)

Retrieval → reranking → confidence-gated generation, with per-claim citations and an explicit refusal path instead of hallucinated answers. Measured against the live system, not a local mock: **100% retrieval accuracy (25/25)** and **100% prompt-injection resistance (12/12)** on its eval suite, with a documented before/after threshold tuning pass.

`n8n` · `Groq` · `Qdrant` · `HuggingFace` · `JWT / RBAC` · `Postgres`

### 🩺 [Insight](https://github.com/jabluetooth/insight) - AI Root-Cause Copilot for n8n Failures &nbsp; · &nbsp; [live ↗](https://insightby.filheinzrelatorre.com)

Paste a failed n8n execution and get a plain-English diagnosis of which node broke and why, instead of reading raw execution JSON by hand. Can auto-install its own error-monitoring workflow onto a connected n8n instance via a narrowly-scoped, disclosed write-access model.

`n8n` · `Groq` · `Next.js` · `PostgreSQL` · `Webhooks`

### 💪 [Se7en](https://github.com/jabluetooth/se7en) - AI-Coached Fitness App (RAG)

An offline-first React Native app whose **AI coach uses retrieval-augmented generation**: HuggingFace embeddings stored in **Neon pgvector**, retrieved per query and fed to Groq Llama 3.3 70B. Typed schema, custom chart library, state machines over booleans.

`React Native` · `Expo` · `TypeScript` · `Firebase` · `Neon (pgvector)` · `Groq` · `RAG`

### 🤖 Help Scout → AI Knowledge-Base Automation *(client project, private repo)*

A **35-node n8n workflow** that turns resolved support tickets into reviewed KB articles: webhook intake → conversation extraction → LLM-drafted article + summary → **human review in Airtable** → auto-publish to Help Scout Docs API → Slack notify. Uses **Gemini embeddings + Pinecone** for semantic de-duplication so it never publishes redundant articles.

`n8n` · `Webhooks` · `Groq` · `Gemini Embeddings` · `Pinecone` · `Airtable` · `Help Scout API` · `Slack`

---

## 🛠️ Tech Stack

| | |
| --- | --- |
| **Automation** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) |
| **Integrations** | ![REST](https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![Webhooks](https://img.shields.io/badge/Webhooks-1A73E8?style=for-the-badge&logo=webhooks&logoColor=white) ![OAuth](https://img.shields.io/badge/OAuth_2.0-3C4043?style=for-the-badge&logo=auth0&logoColor=white) |
| **Languages** | ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=postgresql&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) |
| **AI / LLM** | ![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logo=groq&logoColor=white) ![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white) |
| **Data & Backend** | ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black) ![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) |
| **Frameworks** | ![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![React Native](https://img.shields.io/badge/React_Native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) |
| **Cloud & DevOps** | ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) |

---

<p align="center">
<a href="https://github.com/jabluetooth"><img height="195" src="https://github-readme-stats-lake-six-42.vercel.app/api?username=jabluetooth&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub Stats" /></a>
<a href="https://github.com/jabluetooth"><img height="195" src="https://github-readme-stats-lake-six-42.vercel.app/api/top-langs/?username=jabluetooth&layout=compact&theme=tokyonight&hide_border=true" alt="Most Used Languages" /></a>
</p>

---

## 🧭 How I Work

- ⚡ **Ship fast, ship live** - I scope, build, and deploy solutions that go into production in days, not quarters.
- 🔌 **Integration-first** - REST, webhooks, OAuth, and signed server-to-server callbacks; I make systems talk to each other reliably.
- 🛡️ **Resilient by design** - async orchestration, defensive parsing, auth & secrets handling, and graceful failure over silent breakage.
- 📝 **Documented & adoptable** - I leave behind clear docs so the next person (or client) can run and extend the work.

---

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=jabluetooth&style=for-the-badge&color=blueviolet)

*Built with caffeine, curiosity, and a habit of automating the boring parts* ☕⚙️

</div>
