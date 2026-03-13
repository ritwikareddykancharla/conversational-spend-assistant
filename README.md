# conversational-spend-agent

> A multi-turn AI assistant for expense management — query budgets, submit expenses, and enforce policy through natural conversation.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-FF6B35?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-Native-4285F4?style=flat-square&logo=google-cloud&logoColor=white)

**[Live Demo](https://conversational-spend-agent.web.app)** · **[Architecture](#architecture)**

---

## What it does

A conversational agent built on LangGraph that lets employees interact with their company's spend management system in plain English. Ask about budgets, submit expense claims, look up policy rules, and get flagged violations explained — all through a streaming chat interface.

Conversation history and semantic user preferences (preferred vendors, spending patterns) are stored in pgvector and retrieved at each turn, so the agent remembers context across sessions.

---

## Demo

<!-- Add a screen recording GIF here: docs/demo.gif -->
![Demo](./docs/demo.gif)

---

## Stack

| Layer | Service | Role |
|---|---|---|
| Frontend | Firebase Hosting + Next.js | Streaming chat UI |
| Backend | Cloud Run + FastAPI | Agent API, streaming responses |
| Agent | LangGraph | Multi-node graph with checkpointing |
| LLM | Vertex AI Gemini 1.5 Pro | Intent classification, tool calls, responses |
| Embeddings | Vertex AI `text-embedding-004` | Semantic memory retrieval |
| Database | Cloud SQL (PostgreSQL + pgvector) | Conversation history, user preferences, policy index |
| Storage | Cloud Storage | Attached receipts and documents |

---

## Architecture

![Architecture](./docs/architecture.svg)

### Agent graph

```
User message
    │
    ▼
┌─────────────────────────────────────────┐
│              LangGraph agent            │
│                                         │
│  intent_classifier                      │
│      │                                  │
│      ├── budget_query   → tool_call     │
│      ├── expense_submit → tool_call     │
│      ├── policy_lookup  → RAG retrieve  │
│      └── chitchat       → direct reply  │
│                                         │
│  memory_retriever  (pgvector similarity)│
│  response_generator (Gemini + Pydantic) │
│  checkpoint_writer (PostgreSQL)         │
└─────────────────────────────────────────┘
    │
    ▼
Streaming response to frontend
```

### Memory system

```python
# Semantic preference retrieval — runs at every turn
user_context = await memory.search(
    query=current_message,
    user_id=user_id,
    top_k=5,
    # returns: preferred_vendors, spending_patterns,
    #          past_violations, approval_history
)
```

---

## Local setup

```bash
git clone https://github.com/ritwikareddykancharla/conversational-spend-agent
cd conversational-spend-agent
```

**Backend**
```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export GCP_PROJECT_ID=your-project-id
export DATABASE_URL=postgresql+asyncpg://...

uvicorn app.main:app --reload
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

---

## Deploy to GCP

```bash
# Backend → Cloud Run
gcloud run deploy conversational-spend-agent \
  --source ./backend \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GCP_PROJECT_ID=your-project-id

# Frontend → Firebase Hosting
cd frontend && npm run build
firebase deploy
```

---

## Roadmap

- [ ] Async task processing with Cloud Tasks for long-running expense workflows
- [ ] Pub/Sub integration for real-time spend alerts
- [ ] Cloud Build CI/CD pipeline
- [ ] Secret Manager for API key rotation
- [ ] Cloud Monitoring spend anomaly dashboards
- [ ] Multi-user workspace support with org-level policy namespacing
