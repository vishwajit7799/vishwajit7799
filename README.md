<div align="center">

# Vishwajit Tipara

**Senior Manager, Customer Support · AI Systems Builder · AllCloud Enterprise Solutions**

*Hyderabad, India*

[![GitHub](https://img.shields.io/badge/GitHub-vishwajit7799-181717?style=flat-square&logo=github)](https://github.com/vishwajit7799)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vishwajit_Tipara-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/vishwajit-tipara)

</div>

---

## About me

I lead customer support operations at **AllCloud Enterprise Solutions** — a SaaS lending management platform used by NBFCs, MFIs, cooperative banks, and finance companies across India. My team handles the full support lifecycle for lenders running loan origination, CIBIL bureau integrations, disbursement, E-NACH, collections, and MIS reporting on the platform.

But my day job is only half the story. I spend the other half building the AI infrastructure that makes the team run: a self-learning knowledge base that has cut inbound ticket volume by **68%**, a multi-channel AI agent deployed on Telegram and WhatsApp for customer-facing support, a developer productivity digest that surfaces backlog risks before they become delays, and a voice agent that handles calls before a human ever picks up.

Our team has achieved **98% CSAT YTD** — not by throwing headcount at the problem, but by building systems that make every agent 10x more effective.

---

## 🧠 The AllCloud AI Support Stack

### KB RAG Engine — v5 (Smart Multi-Vector RAG)
> `kb-engine.js` · `pgvector` · `OpenAI text-embedding-3-small` · `GPT-4o-mini` · `Vectra`

The knowledge base is the backbone of the entire support stack. It doesn't just do keyword search — it runs a five-stage retrieval pipeline on every query to ensure the most accurate, contextually relevant answer from the document corpus.

**How it works:**

1. **Query Expansion** — GPT-4o-mini rewrites the user's question into multiple semantically distinct search queries, capturing different angles of the same intent
2. **HyDE (Hypothetical Document Embedding)** — a hypothetical ideal answer is generated and embedded alongside the real queries; this "pulls" results toward the answer space rather than just the question space
3. **Multi-vector parallel search** — all expanded query vectors and the HyDE vector are embedded via `text-embedding-3-small` and searched simultaneously across the Vectra local index
4. **Keyword fallback** — for AllCloud-specific terminology (UMRN, NACH, LPC, BBPS, IMD Tasks) that semantic search may not surface, exact keyword matching supplements the vector results
5. **GPT-4o-mini batch re-ranking** — all candidate chunks are scored in a single LLM call (replacing the old sequential per-chunk approach that took ~45 seconds); 30 Ollama calls → 1 GPT-4o-mini call in ~2 seconds

The result: **68% reduction in inbound ticket volume** as agents and customers find answers without raising tickets. The system handles DOCX, CSV, PDF (including visual SOP screenshots via Poppler/Gemini Vision), and plain text — with schema-aware chunking so tabular data is preserved with full column context.

**Tech:** Node.js · OpenAI `text-embedding-3-small` · `gpt-4o-mini` · Vectra local index · pgvector · LangChain.js · `node-fetch`

---

### AIS — AllCloud Intelligence Search
> `ais.js` · Triggered by `!AIS` in ZOHO Desk comments

AIS is the agent-facing assistant embedded directly in ZOHO Desk. When a support agent types `!AIS` on any open ticket, the system:

1. Reads the ticket subject and first 300 characters of the customer description
2. Runs a multi-vector KB search against the full document corpus
3. Assesses confidence by tier — **>65%** generates a full draft reply, **45–65%** generates a cautious partial draft, **<45%** surfaces the best match with a clear warning
4. Posts a formatted draft email as a private ZOHO comment — warm, professional, customer-addressed — ready for the agent to review and send in one click

The draft generation uses GPT-4o with strict KB grounding rules: no hallucination, no outside knowledge, no invented navigation paths. Every statement in the draft is sourced from the indexed documentation.

**Tech:** Node.js · ZOHO Desk API · OpenAI `gpt-4o` · KB Engine · `node-fetch`

---

### KB Writer & Self-Learning KB Ingester
> `orchestrator.js` · `kb-writer/index.js` · `kb-writer/openai.js` · `approver.js`

The KB doesn't just serve answers — it grows automatically from resolved tickets. The pipeline is:

**`!Agent` trigger** (agent types `!Agent` on a ticket):
- Orchestrator fires the **Resolver** (drafts the customer reply) and **KB Writer** in parallel
- KB Writer first validates via GPT-4o whether a real resolution exists — distinguishing genuine fixes from "we're investigating" threads
- If a resolution exists, GPT-4o generates a structured KB article covering: symptoms, root cause, what was fixed (agent perspective), what the lender should do (customer perspective), and prevention tips
- The article is posted as a private `📚 KB ARTICLE DRAFT` comment on the ticket — the agent can edit it before approval

**`!KB` trigger** (agent types `!KB` to approve):
- KB Approver scans all ticket comments for the most recent draft
- Extracts and validates the article content
- Ingests it into pgvector + writes to `kb-uploads/` as a markdown file
- Posts a confirmation comment so the agent knows it's live and searchable

This creates a **flywheel**: every resolved ticket is a potential new KB entry, reviewed by a human before ingestion, with zero manual writing required.

**Tech:** Node.js · ZOHO Desk Webhooks · OpenAI `gpt-4o` · pgvector · `kb-connector.js`

---

### MCP Server — KB as a Tool for AI Agents
> `kb-mcp-server.js` · `kb-mcp-stdio.js` · Model Context Protocol

The KB engine is exposed as an MCP (Model Context Protocol) server so any connected AI agent (Hermes, Claude, custom bots) can use it as a tool. Two transport modes:

- **HTTP mode** (`kb-mcp-server.js`) — Express server on port 3001, used by Hermes and WhatsApp/Telegram integrations
- **stdio mode** (`kb-mcp-stdio.js`) — proper MCP protocol over stdin/stdout, used by Claude Desktop and other MCP-compatible clients

Tools exposed: `search_kb`, `create_ticket`, `get_kb_stats`, `get_ticket_status`

When a connected agent can't answer a question with sufficient confidence, it calls `create_ticket` to open a ZOHO Desk ticket automatically — complete with contact creation, customer phone mapping, and priority routing.

**Tech:** Node.js · Express · `@modelcontextprotocol/sdk` · ZOHO Desk API · OAuth2 token refresh

---

### Vision RAG — Reading Screenshots in SOPs
> `vision-engine.js` · Poppler · Gemini Vision

Most AllCloud SOPs are PDFs with screenshots of the actual platform UI — button names, navigation paths, form fields. Standard text extraction misses all of this. Vision RAG solves it:

- PDF pages are converted to JPEG images via Poppler at 150 DPI
- Relevant pages are identified from chunk metadata hints and passed to Gemini Vision
- Gemini literally reads the screenshot content — button labels, form fields, step-by-step UI flows — and answers from what it can see

This means the KB can answer questions like "where exactly is the NACH mandate approval button" from a screenshot SOP, not just from text that says "go to the mandates section."

**Tech:** Node.js · Poppler (`pdftoppm`) · Gemini Vision API · Page index JSON

---

### TFS Daily Digest — Developer Productivity Intelligence
> `tfs-digest.js` · Runs as standalone PM2 process

The TFS Digest runs as an independent process alongside the main server, sending automated reports to developers and managers twice a day — completely separate from the support stack.

**9:00 AM — Morning digest:**
- Fetches all open TFS work items across active support iterations (Support Active, Replication Pending, Clarification, Testing)
- Saves a morning snapshot of every developer's open ticket count and age
- Sends each developer a personal HTML email with their open items, age-coded badges (green → amber → red after 15 business days), and item links
- Sends managers an executive summary generated by GPT-4o highlighting overdue items and backlog risks

**7:00 PM — Evening digest:**
- Compares current state against the morning snapshot
- Calculates per-developer metrics: resolved, handed off, new tickets received, still pending
- GPT-4o generates a natural language EOD summary per developer
- Sends personal performance summaries and a team-wide manager report

This gave management **real-time visibility** into developer bandwidth and backlog age, which directly informed prioritisation decisions and reduced the average resolution-to-deployment gap.

**Tech:** Node.js · TFS REST API (`api-version=5.0`) · `node-cron` · `nodemailer` · OpenAI `gpt-4o` · PM2

---

### Hermes — Customer-Facing AI Agent (Telegram + WhatsApp)
> Multi-channel AI agent · Grafana integration · Customer notifications

Hermes is the customer-facing layer of the AI stack — an agent deployed simultaneously on **Telegram** and **WhatsApp Business** that serves lenders directly, 24/7. It uses the KB MCP server as its primary tool, following a strict resolution flow:

1. Customer sends a message on Telegram or WhatsApp
2. Hermes calls `search_kb` via MCP — if confidence is high, it replies directly with a grounded answer
3. If confidence is low, it calls `create_ticket` — the customer gets a ticket number and is informed the team will follow up

**Grafana integration for proactive notifications:** When Grafana alerts fire on AllCloud's infrastructure (API degradation, payment gateway issues, NACH processing delays), Hermes automatically pushes notification messages to affected lenders via WhatsApp — before they call support. This shift from reactive to proactive communication has been one of the biggest drivers of CSAT improvement.

**Tech:** Telegram Bot API · WhatsApp Business Cloud API · MCP · Grafana Webhook · ZOHO Desk API

---

### Sampark Voice Agent
> AI-powered inbound call handler · AllCloud telecalling platform

An AI voice agent integrated with AllCloud's internal Sampark telecalling platform (running on Tomcat 8.5). Handles the first level of every inbound support call autonomously — answers routine queries, creates ZOHO Desk tickets for escalations, and routes to human agents when needed. Goal: zero-touch resolution for the top 40% of call volume.

**Tech:** Voice AI · ZOHO Desk API · Node.js · Sampark API

---

### [Meetsense](https://github.com/vishwajit7799/Meetsense)
> AI bot that attends meetings on your behalf — public on GitHub

Captures meeting audio via **Groq Whisper** with no caption dependency, then processes and summarises. Features Google OAuth, Razorpay payments, an admin dashboard, and full Docker + GitHub Actions CI.

**Tech:** Groq Whisper · Node.js · Google OAuth · Razorpay · Docker

---

### Excel → TUDF Converter
> Credit bureau data formatter for CIBIL/TransUnion submission

Converts Excel-format loan and borrower data into TUDF (TransUnion Data Format) for CIBIL API submission. Includes schema mapping, field validation, and mTLS/P12 certificate authentication — built after resolving an 11-month TransUnion API integration challenge with OpenSSL compatibility on Windows.

**Tech:** Node.js · TUDF · mTLS · P12 certificates · CIBIL API

---

## 📊 Impact Numbers

| Metric | Result |
|--------|--------|
| Team CSAT (YTD) | **98%** |
| Inbound ticket reduction via KB RAG | **68%** |
| KB re-rank speed improvement | **45s → ~2s** (30 Ollama calls → 1 GPT-4o-mini call) |
| Support channels (AI-handled) | Telegram, WhatsApp, ZOHO Desk (AIS), Voice |
| Team size managed | 7 agents |
| KB article creation | Fully automated — resolved ticket → draft → human review → ingest |

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| **AI / LLMs** | OpenAI `gpt-4o`, `gpt-4o-mini`, `text-embedding-3-small` · Gemini Vision · Groq Whisper |
| **RAG / Vector** | Vectra local index · pgvector · LangChain.js · HyDE · Query expansion |
| **Backend** | Node.js · Express · Fastify · REST APIs · MCP protocol |
| **Integrations** | ZOHO Desk API · ZOHO Analytics · TFS REST API · Telegram Bot API · WhatsApp Business Cloud · Grafana Webhooks |
| **Auth / Security** | mTLS · P12 certificates · ZOHO OAuth2 · Google OAuth |
| **DevOps** | PM2 · Docker · GitHub Actions · Poppler |
| **Monitoring** | Grafana · TFS Digest (custom) |

---

## 📈 GitHub Stats

<div align="center">

![Vishwajit's GitHub Stats](https://github-readme-stats.vercel.app/api?username=vishwajit7799&show_icons=true&theme=default&hide_border=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=vishwajit7799&layout=compact&theme=default&hide_border=true)

</div>

---

## 📬 Get in touch

- **LinkedIn:** [linkedin.com/in/vishwajit-tipara](https://www.linkedin.com/in/vishwajit-tipara)
- **GitHub:** [github.com/vishwajit7799](https://github.com/vishwajit7799)
- **Location:** Hyderabad, Telangana, India

---

<div align="center">
<sub>Building AI that actually works in production. One commit at a time.</sub>
</div>
