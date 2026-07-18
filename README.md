# Immunisation Guidelines Adviser

> Sanitised public portfolio version of a COMPSCI 714 group hackathon proof of concept. API keys, `.env`, generated embeddings, local user databases, private team materials, and large generated artifacts are intentionally excluded.

A retrieval-augmented generation (RAG) assistant for answering New Zealand immunisation guidance questions with source citations, confidence labels, authentication, audit logging, and privacy-oriented PII controls.

Built for the University of Auckland COMPSCI 714 Hackathon in partnership with Microsoft and the University of Auckland Research and Innovation Office.

## Portfolio Highlights

My contribution focused on:

- Configuring and running the project locally with Azure OpenAI / Azure AI Foundry.
- Generating local RAG embeddings for a 3,633-chunk immunisation guidance knowledge base.
- Validating the FastAPI + web UI workflow, including authentication, RAG answers, citations, confidence labels, query history, and PII blocking.
- Adding a lightweight retrieval ablation workflow comparing BM25-only, vector-only FAISS, and hybrid BM25 + FAISS retrieval.
- Producing smoke-test and evaluation documentation for report/demo readiness.

## What This Demonstrates

- **RAG architecture:** chunk ingestion, embedding generation, hybrid retrieval, answer generation, and source-grounded output.
- **Backend/API engineering:** FastAPI endpoints for auth, querying, history, health checks, reports, and CRM-style case workflows.
- **Retrieval engineering:** BM25 keyword retrieval, FAISS vector search, Reciprocal Rank Fusion, and section-aware reranking.
- **Responsible AI controls:** PII input blocking, output redaction, citations, confidence labels, audit logging, and clinical-use disclaimers.
- **Evaluation practice:** curated evaluation set, smoke tests, retrieval-only ablation, and documented limitations.

## System Architecture

```text
User question
  -> PII input filter
  -> FastAPI backend
  -> Rule-based query classification
  -> Hybrid retrieval
       - BM25 keyword search
       - FAISS vector search over Azure OpenAI embeddings
       - Reciprocal Rank Fusion
       - section-aware reranking
  -> Azure OpenAI answer generation
  -> Citation and confidence formatting
  -> Output PII redaction
  -> SQLite audit/history logging
  -> Bootstrap web UI
```

## Evaluation Summary

Curated evaluation used the repository's included `evaluation/question_set.json` with 30 development/evaluation questions.

| Metric | Result |
|---|---:|
| Questions evaluated | 30 |
| High-confidence answers | 29 / 30 |
| Answers with citations | 29 / 30 |
| Average retrieved chunks | 8.0 |
| Confidence matched expected label | 25 / 30 |

Retrieval-only ablation measured `source_hit@8`, meaning whether the expected source appeared in the top 8 retrieved chunks.

| Retrieval Method | Source hit@8 |
|---|---:|
| BM25-only | 30 / 30 |
| Vector-only FAISS | 30 / 30 |
| Hybrid BM25 + FAISS with RRF | 29 / 30 |

These numbers are a proof-of-concept evaluation signal, not a clinical validation. Final answer correctness still requires expert review.

## Tech Stack

- Python
- FastAPI
- LangGraph / LangChain
- Azure OpenAI / Azure AI Foundry
- FAISS
- BM25
- SQLite
- Bootstrap web UI
- Gradio demo UI

## Repository Scope

Included:

- Application code, API, UI, ingestion scripts, and evaluation scripts.
- Source CSV and curated question sets from the project structure.
- Test and evaluation summary documentation.

Excluded:

- `.env`
- API keys and Azure credentials
- Generated embeddings (`data/chunks_with_embeddings.json`)
- Generated raw chunks (`data/chunks_raw.json`)
- Local user databases
- Private team files
- Large generated evaluation artifacts

## Project Structure

```text
agent/        RAG pipeline, classifier, retriever, generator, formatter
api/          FastAPI app, auth, JWT, PII filter, audit logging
config/       Azure/OpenAI configuration helpers
data/         Sanitised source data included for reproducibility
evaluation/   Curated question sets, evaluation runner, retrieval ablation
ingestion/    CSV conversion, embedding generation, scraping utilities
ui/           Bootstrap and Gradio interfaces
```

## Quick Start

```bash
git clone https://github.com/bl577/immunisation-adviser-portfolio.git
cd immunisation-adviser-portfolio

python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

Create `.env` from `.env.example` and provide either Azure OpenAI or OpenAI credentials.

```env
LLM_PROVIDER=azure
SEARCH_PROVIDER=local

AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_KEY=<your-key>
AZURE_OPENAI_API_VERSION=2024-02-01
AZURE_OPENAI_DEPLOYMENT_GPT4O=gpt-4o-mini
AZURE_OPENAI_DEPLOYMENT_EMBEDDING=text-embedding-3-small

LOCAL_CHUNKS_FILE=data/chunks_with_embeddings.json
```

Build the local knowledge base:

```bash
python -m ingestion.csv_to_chunks
python -m ingestion.embed_and_index data/chunks_raw.json --local
```

Start the app:

```bash
python start.py
```

Open:

```text
http://127.0.0.1:8000
```

## Evaluation

Run the curated evaluation:

```bash
python -m evaluation.run_eval --output evaluation/results.json
```

Run retrieval ablation:

```bash
python -m evaluation.run_retrieval_ablation
```

## Safety Note

This is a proof of concept for clinical advisor support only. It is not a medical device and should not be used for final clinical decision-making without qualified human review.
