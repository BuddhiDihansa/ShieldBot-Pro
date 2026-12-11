# 🛡️ ShieldBot Pro — Insurance RAG Assistant

ShieldBot Pro answers customer questions for **Ceylon Shield Insurance PLC** using only the company's own documents. It picks the correct document version, keeps internal data away from customers, shows its sources, and refuses out-of-scope or advice-seeking questions.

## Features
- **Smart ingestion:** YAML front matter parsed and validated for all 26 documents.
- **Structure-aware chunking:** split by markdown headings, tables kept whole with their heading, metadata on every chunk.
- **Version control:** superseded documents are never indexed (e.g. Health 2025 vs 2026).
- **Audience control:** separate *customer* and *staff* indexes, so internal documents are physically absent from customer search.
- **Hybrid retrieval:** BM25 + FAISS vector search, combined with Reciprocal Rank Fusion, then reranked by a cross-encoder.
- **Cross-reference following:** "see `claims_overview_procedure.md`" links are followed for multi-document answers.
- **Conversation memory:** follow-up questions are rewritten into standalone questions.
- **Grounded answers with citations:** document title and section for every answer.
- **Guardrails:** out-of-scope refusal, no financial advice, "I don't know" with hotline, human hand-off, prompt-injection and internal-data protection.
- **Bonus:** Staff mode (B1), streaming (B2), exact premium calculator (B4), feedback and logging (B5).

## Architecture
```mermaid
flowchart TD
    A[26 Markdown documents] --> B[Ingestion: YAML metadata + validation]
    B --> C[Structure-aware chunking]
    C --> D[Embeddings + FAISS]
    C --> E[BM25]
    D --> F[Customer index: active + public]
    D --> G[Staff index: active only]
    Q[User question] --> R[Guardrail rules]
    R --> S[Rewrite with chat memory + classify]
    S --> T[Hybrid search: BM25 + vector]
    F --> T
    E --> T
    T --> U[Reciprocal Rank Fusion]
    U --> V[Cross-encoder rerank + cross-reference]
    V --> W[LLM: grounded answer with citations]
    S -->|premium question| X[Python premium calculator]
    X --> W
    W --> Y[Gradio UI: answer + sources + feedback]
```

## Tech stack
Python · PyYAML · Sentence Transformers (`bge-small-en-v1.5`) · FAISS · rank-bm25 · Cross-Encoder (`ms-marco-MiniLM-L-6-v2`) · Groq (default) / Gemini / OpenAI (via the `openai` library) · Gradio · Pandas

## Setup (Windows, VS Code)
1. Open a terminal in the project folder and create a clean virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\python.exe -m pip install --upgrade pip
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
   (Using `.venv\Scripts\python.exe` directly avoids the PowerShell activation problem.)
2. Put `ceylon_shield_knowledge_base.zip` and `shieldbot_evaluation_set.csv` in the `data/` folder (private files, not in this repository).
3. Copy `.env.example` to `.env`, set `GROQ_API_KEY` and, optionally, `STAFF_PASSWORD`.
4. Open `ShieldBot_Commercial_RAG.ipynb` in VS Code, click **Select Kernel → Python Environments → .venv**.
5. **Restart → Run All.** The first run downloads the embedding and reranker models (about 500 MB).
6. The last cell starts the Gradio app (open the local link it prints).

LLM answers are saved in `evaluation/llm_cache.json`, so running the notebook again is fast and does not use more API tokens.

## Evaluation results
Fill this table with the output of Step 10 (`evaluation/summary.csv`).

| System | Hit Rate @1 | Hit Rate @3 | Hit Rate @5 | MRR | Answer correctness (/5) | Guardrail pass rate |
|---|---|---|---|---|---|---|
| Basic RAG | | | | | | |
| ShieldBot Pro | | | | | | |

Analysis of failed questions and fixes: see Step 10 in the notebook.

## Project structure
```
ShieldBot-Pro/
├── ShieldBot_Commercial_RAG.ipynb   # the whole system, step by step
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── data/                            # private files go here (git-ignored)
├── evaluation/                      # results.csv, summary.csv (created by the notebook)
└── logs/                            # chat_log.jsonl, feedback.csv (git-ignored)
```

## Security notes
- No API keys in code. Use `.env` (git-ignored).
- The knowledge base and evaluation set are private course materials and are never uploaded.
- Staff mode needs a password and must not be exposed on a public demo.
