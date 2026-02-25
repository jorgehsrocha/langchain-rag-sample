# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a Python RAG (Retrieval-Augmented Generation) CLI application that processes PDFs, stores vector embeddings in PostgreSQL (pgvector), and provides interactive Q&A using OpenAI. Single-service app with a Docker-based database dependency.

### Services

| Service | How to run | Notes |
|---|---|---|
| PostgreSQL + pgvector | `docker compose up -d` | Port 5432, db `rag`, user/pass `postgres/postgres` |
| Python CLI app | `source venv/bin/activate && python main.py` | Interactive Q&A; requires valid `OPENAI_API_KEY` |

### Non-obvious gotchas

- **pgvector extension bootstrap is broken**: The `bootstrap_vector_ext_challenge_1` service in `docker-compose.yaml` fails because the `PGPASSWORD=postgres` env var is part of the command string instead of the environment block. After `docker compose up -d`, manually run: `docker exec postgres-vector-challenge-1 psql -U postgres -d rag -c "CREATE EXTENSION IF NOT EXISTS vector;"`
- **Missing pip dependencies**: `pymupdf` and `psycopg2-binary` are required at runtime by `langchain_community` (PyMuPDFLoader) and `langchain_postgres` (PGVector) respectively, but are not listed in `requirements.txt`. Install them alongside the listed deps.
- **`.env` file required**: Must contain `OPENAI_API_KEY`, `OPENAI_EMBEDDING_MODEL_NAME`, `PGVECTOR_URL`, and `PGVECTOR_TABLE_NAME`. See README for details.
- **No linter or test framework is configured** in the repo. Use `ruff` for linting. The two E402 warnings in `main.py` are expected (intentional `dotenv.load_dotenv()` before imports).
- **Python version**: `.python-version` says 3.14, but Python 3.12 works fine. README says 3.9+.

### Lint / check

```bash
source venv/bin/activate
ruff check .
```

### Run the app

```bash
source venv/bin/activate
python main.py
```
