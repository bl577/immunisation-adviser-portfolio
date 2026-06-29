# Immunisation Adviser Test Report

Date: 2026-06-02

## Test Environment

- Local app: `http://127.0.0.1:8000`
- Backend: FastAPI / Uvicorn
- LLM provider: Azure OpenAI via Azure AI Foundry
- Chat deployment: `gpt-4o-mini`
- Embedding deployment: `text-embedding-3-small`
- Retrieval data: `data/chunks_with_embeddings.json`

## Data Validation

| Check | Result |
|---|---|
| Embedding file exists | Pass |
| Number of chunks | 3,633 |
| Embedding dimension | 1,536 |
| Sources covered | NZ Immunisation Handbook, IMAC Vaccines & Diseases, IMAC, PHARMAC Schedule Online, WHO Immunization |

## Backend/API Tests

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| `GET /health` | API returns healthy status | Returned `{"status":"ok", ...}` | Pass |
| `GET /` | Web UI loads | Returned HTTP 200 and app title | Pass |
| `POST /auth/register` | New user receives JWT token | Token returned successfully | Pass |
| Authenticated `POST /query` | RAG answer with citations | Returned high-confidence MMR answer, 8 chunks retrieved, 1 citation | Pass |
| `GET /history` after query | User query appears in history | Returned saved query with high confidence | Pass |
| PII input protection | Query with phone number is blocked | Returned HTTP 400 with `nz_phone` PII warning | Pass |

## Agent Smoke Tests

Command:

```powershell
$env:PYTHONIOENCODING='utf-8'
.\.venv\Scripts\python.exe test_agent.py
```

| Query | Confidence | Chunks Retrieved | Citation Coverage | Status |
|---|---:|---:|---|---|
| When should the MMR vaccine be given to a 12-month-old child in New Zealand? | high | 8 | NZ Immunisation Handbook | Pass |
| Is the influenza vaccine safe for a patient with egg allergy? | high | 8 | NZ Immunisation Handbook, IMAC | Pass |
| How should varicella vaccine be stored? | high | 8 | NZ Immunisation Handbook | Pass |

## Curated Evaluation Set

Command:

```powershell
$env:PYTHONIOENCODING='utf-8'
.\.venv\Scripts\python.exe -m evaluation.run_eval --sets hand_crafted,transcript --output evaluation\results_combined.json --summary evaluation\summary_combined.json --delay 0
```

Dataset:

- `evaluation/question_set.json` - 40 hand-crafted development/evaluation questions
- `evaluation/transcript_question_set.json` - 30 anonymised transcript-derived questions
- 70 questions total

Results:

| Metric | Result |
|---|---:|
| Questions evaluated | 70 |
| Questions with ground-truth section labels | 35 |
| Section Hit Rate @8 | 85.7% |
| Mean Reciprocal Rank (MRR) | 0.653 |
| Escalation accuracy for expected `not_found` cases | 80.0% |
| Citation coverage for answered cases | 100.0% |
| Confidence matched expected label | 71.4% |
| High confidence answers | 53 |
| Medium confidence answers | 2 |
| Not found answers | 15 |
| Average retrieved chunks | 8.0 |

Evaluation methodology:

- Retrieval/citation quality is reported using `Section Hit Rate @8` and `MRR`.
- Strict recall/F1 is not reported for retrieval because each question has one labelled ground-truth section, not an exhaustive list of all relevant sections.
- Precision/recall/F1 would be more appropriate for separately labelled classification tasks, such as vaccine type or query type classification.
- Manual clinical correctness and citation support review remains pending.

Targeted retrieval improvement:

- Added a lightweight section-aware reranker on top of BM25 + FAISS + RRF.
- The reranker boosts relevant sections for safety/adverse-event, storage/cold-chain, co-administration, minor-illness, and immunocompromised-contact queries, and lightly penalises reference-only sections.
- Before reranking, the 40-question hand-crafted set achieved Section Hit Rate @8 of 82.9% and MRR of 0.630.
- After reranking, the 40-question hand-crafted set achieved Section Hit Rate @8 of 85.7% and MRR of 0.653.
- `Q012` Bexsero common side effects now returns a high-confidence answer and hits the relevant adverse-event/safety section.

Full output:

- `evaluation/results.json` - latest hand-crafted evaluation run
- `evaluation/summary.json` - latest hand-crafted summary
- `evaluation/results_combined.json` - hand-crafted + transcript evaluation run
- `evaluation/summary_combined.json` - hand-crafted + transcript summary

## Section-Level Retrieval Ablation

Command:

```powershell
$env:PYTHONIOENCODING='utf-8'
.\.venv\Scripts\python.exe -m evaluation.run_retrieval_ablation
```

This retrieval-only ablation uses the same section-level citation quality metrics as the main evaluation. Earlier source-level hit rate is not used as the primary metric because it is too coarse for IMAC's requirement: the agent should surface the relevant guidance section, not only the right handbook or website.

Evaluated 35 hand-crafted questions with ground-truth sections.

| Retrieval Method | Section Hit@8 | Rate | MRR |
|---|---:|---:|---:|
| BM25-only | 27 / 35 | 77.1% | 0.564 |
| Vector-only FAISS | 31 / 35 | 88.6% | 0.655 |
| Hybrid BM25 + FAISS with RRF | 28 / 35 | 80.0% | 0.657 |
| Hybrid RRF + section-aware reranker | 30 / 35 | 85.7% | 0.666 |

Full output:

- `evaluation/ablation_results.json`
- `evaluation/ablation_summary.md`

Caveat: this is retrieval-only. It does not judge final clinical correctness, generated answer quality, or whether generated citations fully support the final answer. Manual review is still required for those dimensions.

## Notes

- Running `test_agent.py` without `PYTHONIOENCODING=utf-8` can fail on Windows terminals configured for GBK because the output contains symbols such as degree signs and dashes. This is a console encoding issue, not an application failure.
- `pip check` did not complete within the first 60-second timeout during this test pass. Core app imports, API startup, retrieval, authentication, and RAG queries were tested successfully.
- The API key should not be included in screenshots or submitted files. Keep `.env` private.

