# Tech Stack — VoiceFlow Calendar

## Chosen Stack

| Layer                   | Technology                        | Version  | Notes                                           |
|-------------------------|-----------------------------------|----------|-------------------------------------------------|
| Mobile Frontend         | React Native (Expo)               | SDK 51+  | iOS + Android from single codebase              |
| Web Frontend            | Next.js                           | 14.x     | SSR, App Router, shared UI components           |
| UI Components           | React Native Web + NativeWind     | latest   | Shared component layer across mobile/web        |
| Backend API             | Python / FastAPI                  | 3.12 / 0.111 | Async, OpenAPI docs, ML-friendly ecosystem |
| Speech-to-Text          | OpenAI Whisper API                | v1       | Best-in-class accuracy, multi-language          |
| NLP / Intent Parsing    | OpenAI GPT-4o mini                | latest   | Structured output for calendar intents          |
| Calendar Integration    | Google Calendar API + CalDAV      | v3       | Primary + open standard for other providers     |
| Database                | PostgreSQL                        | 16.x     | Relational; events, users, preferences          |
| ORM                     | SQLAlchemy + Alembic              | 2.x      | Async ORM + migrations                          |
| Session / Voice Context | Redis                             | 7.x      | Short-lived conversation state                  |
| Object Storage          | AWS S3 (or compatible)            | —        | Audio file storage for async transcription      |
| CI/CD                   | GitHub Actions                    | —        | Test, lint, build, deploy on push               |
| Backend Hosting         | Railway                           | —        | Simple deploy, managed PostgreSQL + Redis       |
| Frontend Hosting (web)  | Vercel                            | —        | CDN-backed Next.js deployment                   |
| Auth                    | Clerk                             | latest   | OAuth (Google), magic link, multi-device        |
| Monitoring              | Sentry + Logfire                  | latest   | Error tracking + structured logging             |

---

## Rationale

### React Native (Expo) for Mobile
Voice interaction is fundamentally mobile-first — users speak to their calendar while commuting, cooking, or in meetings. React Native with Expo gives us iOS and Android from a single codebase without sacrificing native audio APIs (microphone access, background audio). Expo's managed workflow accelerates early development; we can eject later if needed.

### Next.js for Web
Web is a secondary surface but needed for desktop power users and as the fallback visual interface for complex scheduling operations. Next.js App Router gives SSR for fast initial loads, and React components can share logic and UI primitives with the mobile app via a shared package.

### Python / FastAPI for Backend
Python has the best ecosystem for ML and audio processing workloads. FastAPI is async-native, auto-generates OpenAPI docs, and performs competitively with Node for I/O-bound workloads. When we eventually add on-device voice model fine-tuning or custom NLP, Python removes friction. FastAPI also has first-class support for streaming responses (useful for real-time voice feedback).

### OpenAI Whisper API for Speech Recognition
Whisper is the most accurate general-purpose STT model available via API. It handles accents, background noise, and technical vocabulary (calendar terms like "standup", "1:1", "EOD") better than alternatives. API-based means no model hosting burden at early stage. We can switch to on-device Whisper (via whisper.cpp / Core ML) for latency/privacy if needed post-MVP.

### OpenAI GPT-4o mini for Intent Parsing
After transcription, we need to extract structured intent: action (create/query/update/delete), entities (time, people, location, recurrence). GPT-4o mini with structured output (JSON mode) is cost-effective for this high-frequency operation. A system prompt with calendar-specific schema gives consistent output without training custom models at this stage.

### Google Calendar API + CalDAV
Google Calendar is the dominant calendar service. We start with Google Calendar API for direct integration with the largest user segment. CalDAV adds compatibility with Apple Calendar, Outlook (via Exchange/CalDAV bridge), and self-hosted solutions. This covers ~90%+ of target users without requiring native Exchange/Graph API integration in v1.

### PostgreSQL
Relational model fits calendar data well: events have clear foreign keys (user, calendar, attendees), temporal queries are first-class (date range filters), and complex scheduling logic benefits from transactional guarantees. PostgreSQL's native JSON support also handles flexible metadata without a separate document store.

### Redis for Conversation State
Voice interactions are multi-turn: "Schedule a meeting with Sarah" → "When?" → "Tomorrow at 2pm." Redis stores the short-lived conversation context (current intent, unresolved entities) keyed by session ID with automatic TTL expiry. Not persisted to PostgreSQL — this is ephemeral dialogue state.

### Clerk for Auth
Clerk handles Google OAuth (users expect "Sign in with Google"), supports multi-device session management (same account on phone + web), and provides pre-built UI components for React Native and Next.js. Avoids building auth infrastructure from scratch at the startup stage.

---

## Trade-offs

### React Native vs Flutter
Flutter was considered for better performance consistency and a single codebase for all platforms including web. Rejected because: (1) Dart ecosystem is narrower, making it harder to hire; (2) sharing voice/NLP business logic with a Python backend is easier via JS/TypeScript; (3) the React component ecosystem is richer for calendar UI.

### Node.js / TypeScript backend vs Python FastAPI
Node.js (TypeScript) would give a fully unified language across frontend and backend. Rejected because the ML and audio processing ecosystem is significantly better in Python. At the point we add custom model inference or audio processing pipelines, Python's library coverage (librosa, soundfile, transformers, etc.) is unmatched.

### On-device Speech Recognition (Whisper.cpp / Apple Speech API)
On-device inference has lower latency and better privacy. Rejected for MVP because: (1) bundling Whisper models adds 100–300MB to app size; (2) accuracy is lower than API Whisper on edge hardware; (3) maintaining on-device and server-side code paths doubles engineering complexity. Planned as a future optimization post-product/market fit.

### Google Speech-to-Text vs OpenAI Whisper API
Google STT has lower per-minute cost at scale and tighter GCP integration. Rejected because Whisper consistently outperforms on accuracy benchmarks, especially for non-American English accents and domain-specific vocabulary. Cost difference is negligible at startup scale.

### Firebase / Firestore vs PostgreSQL
Firebase would reduce backend infrastructure complexity. Rejected because: (1) calendar data is highly relational; (2) complex temporal queries (find conflicts, free-busy, recurring events) are significantly harder in document stores; (3) vendor lock-in is high.

### Auth0 vs Clerk
Auth0 has broader enterprise features. Clerk was chosen for better React Native SDK, simpler pricing at startup scale, and faster integration path.

---

## Key Dependencies

| Package                  | Purpose                                          | License      |
|--------------------------|--------------------------------------------------|--------------|
| `fastapi`                | Python async web framework                       | MIT          |
| `sqlalchemy[asyncio]`    | Async ORM                                        | MIT          |
| `alembic`                | Database migrations                              | MIT          |
| `redis-py`               | Redis client for conversation state              | MIT          |
| `openai`                 | Whisper STT + GPT-4o mini intent parsing         | MIT          |
| `google-api-python-client` | Google Calendar API                           | Apache 2.0   |
| `caldav`                 | CalDAV client for other calendar providers       | Apache 2.0   |
| `pydantic`               | Request/response validation, structured outputs  | MIT          |
| `httpx`                  | Async HTTP client                                | BSD          |
| `pytest` + `httpx`       | Test framework + API testing                     | MIT          |
| `expo`                   | React Native build tooling + managed workflow    | MIT          |
| `expo-av`                | Microphone and audio recording on mobile         | MIT          |
| `@clerk/nextjs`          | Auth components for Next.js web                  | MIT          |
| `@clerk/clerk-expo`      | Auth components for Expo mobile                  | MIT          |
| `nativewind`             | Tailwind CSS for React Native                    | MIT          |
| `@tanstack/react-query`  | Server state management, caching                 | MIT          |
| `sentry-sdk`             | Error tracking (backend)                         | BSD          |
| `logfire`                | Structured logging + tracing (backend)           | MIT          |

---

## Decision Log

| Date       | Decision                                  | Made by   |
|------------|-------------------------------------------|-----------|
| 2026-04-05 | Python FastAPI over Node.js for backend   | Engineer  |
| 2026-04-05 | Whisper API for STT (on-device deferred)  | Engineer  |
| 2026-04-05 | Google Calendar + CalDAV (no Exchange v1) | Engineer  |
| 2026-04-05 | Clerk for auth over Auth0 / Firebase Auth | Engineer  |
| 2026-04-05 | Railway for backend hosting over AWS ECS  | Engineer  |

---

_Last updated: 2026-04-05 by Engineer agent._
