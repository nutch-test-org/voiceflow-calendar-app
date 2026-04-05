# VoiceFlow Calendar — Backend

FastAPI backend for the VoiceFlow Calendar voice-interactive calendar application.

## Tech Stack

- **Python 3.12+**
- **FastAPI 0.111** — async web framework
- **uv** — fast Python package manager
- **Pydantic v2** — data validation
- **Ruff** — linter + formatter
- **Mypy** — static type checking
- **Pytest** — testing
- **Railway** — deployment

## Local Setup

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

### Install dependencies

```bash
cd backend

# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment and install dependencies
uv venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
uv pip install ".[dev]"
```

### Configure environment

```bash
cp .env.example .env
# Edit .env and fill in your API keys / connection strings
```

### Run the development server

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`.

Health check: `http://localhost:8000/health`

### Run tests

```bash
pytest -v
```

### Lint and type check

```bash
# Lint
ruff check .

# Format
ruff format .

# Type check
mypy app
```

## Project Structure

```
backend/
├── app/
│   ├── api/          # Route handlers (future)
│   ├── core/         # Config, dependencies, security
│   ├── models/       # SQLAlchemy models (future)
│   ├── schemas/      # Pydantic schemas (future)
│   ├── services/     # Business logic (future)
│   └── main.py       # FastAPI app entry point
├── tests/            # Unit and integration tests
├── .env.example      # Environment variable template
├── pyproject.toml    # Project metadata and dependencies
└── railway.toml      # Railway deployment config
```

## Endpoints

| Method | Path      | Description   |
|--------|-----------|---------------|
| GET    | `/health` | Health check  |

## CI/CD

GitHub Actions runs on every PR targeting `develop` or `main`:

1. **Lint** — `ruff check` + `ruff format --check`
2. **Type check** — `mypy app`
3. **Unit tests** — `pytest -v`

See `.github/workflows/backend-ci.yml`.

## Deployment

The backend is deployed on **Railway** using the `railway.toml` config in this directory.

1. Connect the repo to Railway
2. Set environment variables from `.env.example` in the Railway dashboard
3. Railway auto-deploys on push to `main`
