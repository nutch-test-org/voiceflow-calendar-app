# VoiceFlow Calendar

A voice-interactive calendar application that lets you manage your schedule through natural speech. Built for mobile-first users who want to create, query, and update calendar events hands-free.

## Overview

VoiceFlow Calendar combines speech recognition (OpenAI Whisper), intent parsing (GPT-4o mini), and calendar integrations (Google Calendar, CalDAV) into a seamless voice-driven experience across mobile and web.

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile | React Native (Expo SDK 51+) |
| Web | Next.js 14 (App Router) |
| Backend API | Python / FastAPI 0.111 |
| Speech-to-Text | OpenAI Whisper API |
| NLP / Intent | OpenAI GPT-4o mini |
| Calendar | Google Calendar API v3 + CalDAV |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy 2.x + Alembic |
| Cache / State | Redis 7 |
| Storage | AWS S3 |
| Auth | Clerk |
| CI/CD | GitHub Actions |
| Hosting (API) | Railway |
| Hosting (Web) | Vercel |
| Monitoring | Sentry + Logfire |

## Repository Structure

```
voiceflow-calendar-app/
├── apps/
│   ├── mobile/          # React Native (Expo) app
│   └── web/             # Next.js web app
├── packages/
│   ├── ui/              # Shared UI components
│   └── shared/          # Shared types, utilities
├── backend/             # FastAPI backend
│   ├── app/
│   │   ├── api/         # Route handlers
│   │   ├── core/        # Config, deps, security
│   │   ├── models/      # SQLAlchemy models
│   │   ├── schemas/     # Pydantic schemas
│   │   └── services/    # Business logic (voice, calendar, NLP)
│   └── alembic/         # Database migrations
├── docs/                # Architecture, tech stack, market analysis
└── .github/
    └── workflows/       # CI/CD pipelines
```

## Getting Started

### Prerequisites

- Node.js 20+
- Python 3.12+
- PostgreSQL 16
- Redis 7
- [Expo CLI](https://docs.expo.dev/get-started/installation/)

### Setup

```bash
# Clone the repository
git clone https://github.com/nutch-test-org/voiceflow-calendar-app.git
cd voiceflow-calendar-app

# Install dependencies
npm install

# Backend setup
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # Fill in your API keys

# Run database migrations
alembic upgrade head

# Start development
npm run dev
```

## Development Workflow

- `main` — production-ready code; protected branch
- `develop` — integration branch for features
- Feature branches: `feat/<short-description>`
- Bug fixes: `fix/<short-description>`

All PRs target `develop`. Only release merges go to `main`.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Tech Stack](docs/TECH-STACK.md)
- [Market Analysis](docs/MARKET-ANALYSIS.md)

## License

Proprietary — All rights reserved.
