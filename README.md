# Multi-Agent Research System (homework-lesson-8)

Extends the hw5 Research Agent into a multi-agent system with a Supervisor coordinating three specialized sub-agents: **Planner → Researcher → Critic**, with Human-in-the-Loop approval for saving reports.

## Architecture

```
User (REPL)
  │
  ▼
Supervisor Agent
  ├── plan(request)      → Planner Agent   → ResearchPlan
  ├── research(plan)     → Research Agent  → findings (markdown)
  ├── critique(findings) → Critic Agent    → CritiqueResult (APPROVE / REVISE)
  │       └── REVISE → back to research (max 2 rounds)
  └── save_report(...)   → HITL approval → output/
```

## Project Structure

```
homework-lesson-8/
├── main.py          # REPL with HITL interrupt/resume loop
├── supervisor.py    # Supervisor agent + sub-agent tool wrappers
├── agents/
│   ├── planner.py   # Planner Agent → ResearchPlan
│   ├── research.py  # Research Agent (reuses hw5 tools)
│   └── critic.py    # Critic Agent → CritiqueResult
├── schemas.py       # Pydantic models: ResearchPlan, CritiqueResult
├── tools.py         # web_search, read_url, knowledge_search, save_report
├── retriever.py     # Hybrid FAISS + BM25 + reranker (from hw5)
├── ingest.py        # PDF ingestion pipeline (from hw5)
├── config.py        # Settings + system prompts
├── requirements.txt
├── data/            # PDF documents for RAG
└── .env             # API keys (do not commit)
```

## Setup

### 1. Install dependencies

```bash
cd homework-lesson-8
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in your API keys:

```env
GOOGLE_API_KEY=your-google-gemini-api-key
OPENAI_API_KEY=your-openai-api-key
MODEL_NAME=gemini-2.5-flash
```

- `GOOGLE_API_KEY` — used by all agents (Gemini model)
- `OPENAI_API_KEY` — used only for embeddings (`text-embedding-3-small`)

### 3. Add documents and build the RAG index

Copy PDF files into the `data/` directory, then run:

```bash
python ingest.py
```

This builds a FAISS vector index in `vector_db/`. You only need to run this once (or when you add new documents).

> The `data/` directory already contains PDFs from hw5 (langchain, LLM, RAG papers) if you copy them over.

### 4. Run the system

```bash
python main.py
```

## Usage

Type a research question at the prompt:

```
You: Compare RAG approaches: naive, sentence-window, and parent-child. Write a report.
```

The system will:
1. Plan the research
2. Execute research (with possible revision rounds)
3. Critique the findings
4. Ask for your approval before saving the report

### HITL Approval

When the Supervisor is ready to save a report, you'll see:

```
============================================================
⏸️  ACTION REQUIRES APPROVAL
============================================================
  Tool:  save_report
  File:  rag_comparison.md

--- Report Preview ---
# Comparison of RAG Approaches
...
----------------------

👉 approve / edit / reject:
```

- `approve` — saves the report as-is to `output/`
- `edit` — enter feedback; the Supervisor revises and asks again
- `reject` — cancels saving

## Configuration

All settings are in `config.py` / `.env`:

| Setting | Default | Description |
|---|---|---|
| `MODEL_NAME` | `gemini-2.5-flash` | Gemini model for all agents |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | OpenAI embedding model |
| `MAX_SEARCH_RESULTS` | `5` | Web search results per query |
| `TOP_K_RETRIEVAL` | `10` | RAG candidates before reranking |
| `TOP_K_RERANK` | `3` | Final RAG results after reranking |
| `OUTPUT_DIR` | `output` | Where reports are saved |
