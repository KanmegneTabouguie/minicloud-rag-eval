# minicloud — RAG evaluation harness

[![CI](https://github.com/KanmegneTabouguie/minicloud-rag-eval/actions/workflows/ci.yml/badge.svg)](https://github.com/KanmegneTabouguie/minicloud-rag-eval/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-%E2%89%A53.11-blue)](https://www.python.org)

> Reusable **RAG evaluation framework** for a self-hosted k3s AI platform — scores retrieval and
> generation quality with **RAGAS**, over both a curated offline golden set and live production
> traces sampled from **Langfuse**. Lets a RAG product (e.g. Retrieva) measure answer quality as a
> tracked metric instead of a vibe.

## Modes

Selected via the `EVAL_MODE` env var (`rag-eval` entrypoint):

| Mode | What it does |
|---|---|
| `offline` | Run RAGAS over a curated golden question/answer set — the regression baseline |
| `online` | Sample live production traces from Langfuse and score them (drift / real-world quality) |
| `generate-dataset` | Build/refresh the evaluation dataset |
| `harvest-negatives` | Harvest 👎-rated chat-RAG traces from Langfuse into a dataset (failure mining) |
| `score-negatives` | RAGAS `answer_relevancy` baseline over the harvested negatives |

## Metrics

RAGAS (faithfulness, answer relevancy, context precision/recall) + ROUGE, with results pushed back
to **Langfuse** for tracking over time.

## Stack

Python ≥3.11 · **RAGAS** · LangChain (OpenAI/core/community) · Langfuse · pandas · psycopg2
(pgvector retrieval). Packaged as a container run as a Job/CronJob on the platform.

## Run locally

```bash
pip install -e .
EVAL_MODE=offline rag-eval          # needs LLM + Langfuse + retrieval env (see rag_eval/*.py)
```

## CI

- **This repo (GitHub):** a standalone L0 lint — Dockerfile (hadolint) + Python compile check.
- **`.gitlab-ci.yml`:** the image build/push variant from the platform's image-sovereignty work
  (GitLab CI → GitLab registry → mirror), kept for reference.

## License

[MIT](LICENSE) © André Yvan Kanmegne Tabouguie
