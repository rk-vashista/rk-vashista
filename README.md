<div align="center">

# Hi 👋, I'm Roshan

**Full-stack and AI engineer · Bengaluru, India**

I build web products and LLM tooling, from the database to the deploy,
and I like work I can test, measure and explain.

</div>

---

## About

I'm an AI & ML engineering graduate (B.E.) and I work on AI-powered web products for business clients: multi-tenant SaaS, WhatsApp and voice integrations, and LLM features with guardrails. My home stack is SvelteKit, TypeScript, PostgreSQL and Cloudflare, with Python for the AI side.

## Experience

- **AI-powered web products for business clients** · 2026 to now. SvelteKit, PostgreSQL, LLM APIs, WhatsApp and voice integrations.
- **MathCo**, AI Data Scientist Intern · 2026
- **C4E**, Software Engineer Intern · 2025
- **ISRO**, Project Intern · 2025. NLP and dimensionality reduction on air-quality research data.
- **Fetch & Style**, Software Development Engineer Intern (remote) · 2024 to 2025. FastAPI backends, RAG pipelines, containerised services on Google Cloud Run.
- **Samsung Innovation Campus**, AI/ML programme · 2024 to 2025

## Selected work

**[Pitcrew](https://github.com/rk-vashista/pitcrew)** is a hands-free, fully offline voice assistant for drivers (Android, Kotlin, open source). It is built to read messages aloud, reply by voice after a read-back, answer or decline calls and control music, with speech recognition, the wake phrase and the voice all running on the phone (sherpa-onnx, llama.cpp). I measured each model choice on a 509-command test set and replaced the small-LLM command router with plain rules after the numbers favoured them.

**[DocSync](https://github.com/rk-vashista/docsync)** keeps documentation in step with code. A GitHub Action and CLI ([`docsync-ai`](https://pypi.org/project/docsync-ai/), [Marketplace](https://github.com/marketplace/actions/docsync-action)) that finds docs a pull request made wrong, opens a fix PR for simple high-confidence cases, and flags the rest for a human. Works with Anthropic, OpenAI, OpenRouter, Ollama or any OpenAI-compatible endpoint. On a small synthetic benchmark (22 cases, one run), model verification raised precision from 73% to 100% at full recall. Python, httpx, Docker, GitHub Actions.

**Earlier projects**

- **[pitch](https://github.com/rk-vashista/pitch)**: multi-agent analysis of pitch decks
- **[writer](https://github.com/rk-vashista/writer)**: multi-agent content generation
- **[GestureBind](https://github.com/rk-vashista/guess)**: hand-gesture desktop control
- **[UNet](https://github.com/rk-vashista/UNet)**: biomedical image segmentation

## More work

**[EpisodicRAG](https://github.com/rk-vashista/episodic-rag)**: retrieval that scores results on three signals: semantic similarity (pgvector), recency and context continuity, with weights adjustable at query time and the score breakdown shown for every result. FastAPI, PostgreSQL, a D3 knowledge graph.

**Finance Ledger** (private): a local-first Android finance tracker with no accounts and no cloud. SvelteKit and Capacitor over SQLite, with export and import through the local filesystem.

**[MCP Resume Server](https://github.com/rk-vashista/MCP-Resume-Server)**: an MCP server (FastMCP) that serves resume data and fetches web pages for AI clients.

## Stack

- **Frontend:** Svelte 5, SvelteKit, TypeScript, Tailwind
- **Backend:** PostgreSQL (Drizzle, row-level security), FastAPI, Node.js, SQLite and D1
- **AI:** LLM APIs, on-device models, RAG and hybrid search, MCP, evaluation harnesses, voice (LiveKit, Deepgram), WhatsApp Cloud API
- **Mobile:** Kotlin, Android, sherpa-onnx, llama.cpp
- **Infra:** Cloudflare Workers and R2, Docker, GitHub Actions, Google Cloud Run

---

<div align="center">

[LinkedIn](https://www.linkedin.com/in/rkvashista/)

</div>
