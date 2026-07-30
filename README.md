# Hybrid Log Classification

A cost-aware log classification experiment that routes messages through regular
expressions, a sentence-embedding classifier, or an LLM fallback. The project
explores how deterministic rules and learned models can be combined for
operational log triage.

## Classification flow

```text
Log message
  -> regex rules
     -> confident match: return category
     -> no match:
        -> trained embedding classifier when data is sufficient
        -> LLM fallback for low-data categories
```

## Features

- Regex classification for recurring patterns
- Sentence-transformer embeddings
- Logistic-regression classifier
- LLM fallback through Groq
- Persisted model artifact
- Notebook-based data exploration and training
- HTTP server entry point

## Tech stack

- Python
- pandas and scikit-learn
- Sentence Transformers
- FastAPI/Flask experimentation
- Groq API
- Jupyter

## Setup

```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

Create a local `.env` only if using the LLM fallback. Never commit credentials.

## Usage

Review `classify.py` for orchestration and the three processor modules for each
classification path. The notebooks under `Training/` document model
experimentation.

## Project status

**Work in progress.** Python syntax validation passes, but the repository does
not contain an automated test suite. It also tracks IDE metadata, notebook
checkpoints, and a local project database that should be removed.

## Screenshot / demo

Add a small table showing sanitized input logs, selected routing path, predicted
category, latency, and whether an LLM call was required.

## Future improvements

- Add a single documented API framework and remove unused server code
- Add evaluation metrics and a held-out dataset
- Add unit tests for routing and regex precedence
- Remove `.idea`, checkpoints, and local database artifacts
- Replace the fully pinned environment dump with direct dependencies
- Add model-card and dataset provenance documentation
