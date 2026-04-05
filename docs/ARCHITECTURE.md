# Architecture — VoiceFlow Calendar

_Last updated: 2026-04-05 by Engineer agent._

---

## System Overview

VoiceFlow Calendar is a voice-first calendar application with a React Native mobile app, a Next.js web app, and a Python/FastAPI backend. Voice input is captured on-device, processed server-side via OpenAI Whisper (STT) and GPT-4o mini (intent parsing), and then executed against the user's connected calendar accounts.

```
┌───────────────────────────┐   ┌───────────────────────────┐
│   Mobile App (Expo RN)    │   │    Web App (Next.js)       │
│   iOS + Android           │   │    Desktop / Browser       │
└────────────┬──────────────┘   └────────────┬──────────────┘
             │  HTTPS/REST + WebSocket        │  HTTPS/REST
             └─────────────┬──────────────────┘
                           │
                  ┌────────┴────────┐
                  │  Clerk Auth     │  (JWT validation, OAuth)
                  └────────┬────────┘
                           │
              ┌────────────▼────────────────┐
              │   FastAPI Backend (Railway)  │
              │                             │
              │  ┌──────────┐ ┌──────────┐  │
              │  │  Voice   │ │ Calendar │  │
              │  │ Service  │ │ Service  │  │
              │  └────┬─────┘ └────┬─────┘  │
              └───────┼────────────┼─────────┘
                      │            │
        ┌─────────────┼────────────┼──────────────┐
        │             │            │               │
   ┌────▼────┐  ┌─────▼──┐  ┌────▼────┐  ┌──────▼──────┐
   │OpenAI   │  │Postgres │  │  Redis  │  │  AWS S3     │
   │Whisper  │  │   DB    │  │(session)│  │(audio files)│
   │+ GPT-4o │  │         │  │         │  │             │
   └─────────┘  └─────────┘  └─────────┘  └─────────────┘
                      │
              ┌───────▼──────────────┐
              │ Google Calendar API  │
              │ CalDAV (others)      │
              └──────────────────────┘
```

---

## Component Structure

### Monorepo Layout

```
voiceflow-calendar/
├── apps/
│   ├── mobile/          # Expo React Native app
│   └── web/             # Next.js web app
├── packages/
│   └── shared/          # Shared TypeScript types and utilities
├── services/
│   └── api/             # Python FastAPI backend
├── docs/
│   ├── TECH-STACK.md
│   └── ARCHITECTURE.md
└── .github/
    └── workflows/       # GitHub Actions CI/CD
```

### Mobile App (`apps/mobile/`)

```
apps/mobile/
├── app/                      # Expo Router file-based navigation
│   ├── (auth)/               # Login, onboarding screens
│   ├── (tabs)/               # Main tab navigation
│   │   ├── index.tsx         # Calendar view
│   │   ├── voice.tsx         # Voice input screen
│   │   └── settings.tsx      # User preferences
│   └── _layout.tsx
├── components/
│   ├── VoiceButton.tsx       # Mic press-and-hold trigger
│   ├── CalendarGrid.tsx      # Month/week/day views
│   ├── EventCard.tsx         # Event display
│   └── TranscriptBubble.tsx  # Voice feedback overlay
├── hooks/
│   ├── useVoiceRecorder.ts   # expo-av microphone + recording
│   ├── useVoiceSession.ts    # Session state (intent accumulation)
│   └── useCalendar.ts        # Event fetching via react-query
└── services/
    └── api.ts                # Typed API client (fetch wrapper)
```

### Web App (`apps/web/`)

```
apps/web/
├── app/                      # Next.js App Router
│   ├── (auth)/               # Clerk sign-in/sign-up pages
│   ├── dashboard/            # Main calendar dashboard
│   │   ├── page.tsx
│   │   └── layout.tsx
│   ├── api/                  # Next.js API routes (thin proxies + webhooks)
│   │   └── webhooks/
│   │       └── clerk/route.ts
│   └── layout.tsx
├── components/
│   ├── CalendarView.tsx      # Full calendar component
│   ├── VoiceBar.tsx          # Web voice input (browser mic)
│   └── EventModal.tsx        # Create/edit event modal
└── lib/
    ├── api.ts                # Backend API client
    └── auth.ts               # Clerk auth helpers
```

### Backend API (`services/api/`)

```
services/api/
├── app/
│   ├── main.py               # FastAPI app factory
│   ├── config.py             # Settings (Pydantic BaseSettings)
│   ├── deps.py               # Dependency injection (DB, Redis, auth)
│   │
│   ├── routers/
│   │   ├── voice.py          # POST /voice/transcribe, /voice/stream
│   │   ├── calendar.py       # CRUD: events, availability, accounts
│   │   ├── users.py          # GET/PATCH /users/me
│   │   └── webhooks.py       # Clerk + Google Calendar push webhooks
│   │
│   ├── services/
│   │   ├── transcription.py  # Whisper API call, audio preprocessing
│   │   ├── intent_parser.py  # GPT-4o mini structured intent extraction
│   │   ├── conversation.py   # Redis session: accumulate multi-turn context
│   │   ├── calendar_sync.py  # Google Calendar API + CalDAV adapter
│   │   └── storage.py        # S3 audio upload / presigned URLs
│   │
│   ├── models/               # SQLAlchemy ORM models
│   │   ├── user.py
│   │   ├── calendar_account.py
│   │   ├── event.py
│   │   └── voice_session.py
│   │
│   └── schemas/              # Pydantic request/response schemas
│       ├── voice.py
│       ├── calendar.py
│       └── user.py
│
├── alembic/                  # Database migrations
├── tests/
│   ├── unit/
│   └── integration/
├── Dockerfile
└── pyproject.toml
```

### Shared Package (`packages/shared/`)

```
packages/shared/
├── types/
│   ├── calendar.ts           # Event, CalendarAccount, Attendee types
│   ├── voice.ts              # TranscriptResult, Intent, Entity types
│   └── user.ts               # UserProfile, Preferences types
└── utils/
    └── dateHelpers.ts        # Date formatting utilities (shared)
```

---

## Data Flow

### Voice Input → Calendar Action

```
1. User presses VoiceButton (mobile) or VoiceBar (web)
2. expo-av / Web MediaRecorder captures audio
3. Audio blob sent: POST /api/voice/transcribe
   Headers: Authorization: Bearer <clerk-jwt>
   Body: multipart/form-data { audio, session_id }

4. Backend (voice.py router):
   a. Validate JWT → extract user_id
   b. Upload audio to S3 asynchronously (non-blocking)
   c. Send audio to OpenAI Whisper API → raw text transcript
   d. Load conversation context from Redis (key: session:{user_id}:{session_id})
   e. Send [context + transcript] to GPT-4o mini with calendar intent schema
   f. Receive structured intent: { action, entities, confidence, needs_clarification }

5. If needs_clarification:
   - Update Redis context (partial intent stored)
   - Return clarification prompt to client
   - Client renders follow-up prompt; user responds (loop back to step 2)

6. If intent is complete:
   - Execute calendar action via calendar_sync.py
   - Google Calendar API call or CalDAV write
   - Persist result to PostgreSQL events table
   - Clear Redis session context
   - Return structured response to client

7. Client updates UI (react-query cache invalidation → re-fetch events)
```

### Calendar Sync Flow

```
1. User connects Google Calendar:
   - Clerk OAuth flow (Google scope: calendar.readonly + calendar.events)
   - Backend receives access + refresh tokens via webhook
   - Tokens stored encrypted in calendar_accounts table

2. Initial sync:
   - Backend fetches events for past 30 days + next 90 days
   - Events written to PostgreSQL events table (source_id, source_provider)

3. Ongoing sync:
   - Google push notifications (webhook) trigger incremental sync
   - Backend processes delta, upserts events in PostgreSQL
   - Frontend reads from PostgreSQL cache (low latency, no rate limit pressure)

4. Write-through:
   - Frontend creates/updates/deletes → API → PostgreSQL + Google Calendar API
   - On failure, operation is queued for retry (simple DB-backed queue)
```

### Authentication Flow

```
1. User signs in via Clerk (Google OAuth or magic link)
2. Clerk issues JWT
3. Mobile/Web attaches JWT to all API requests
4. FastAPI deps.py validates JWT with Clerk JWKS endpoint
5. user_id extracted from JWT sub claim
6. User row created/upserted in PostgreSQL on first login (Clerk webhook)
```

---

## API Boundaries

### REST API (FastAPI)

| Method | Path                              | Description                              |
|--------|-----------------------------------|------------------------------------------|
| POST   | `/voice/transcribe`               | Upload audio → transcript + intent       |
| GET    | `/calendar/events`                | List events (date range, account filter) |
| POST   | `/calendar/events`                | Create event                             |
| PATCH  | `/calendar/events/{id}`           | Update event                             |
| DELETE | `/calendar/events/{id}`           | Delete event                             |
| GET    | `/calendar/availability`          | Free/busy check for time range           |
| POST   | `/calendar/accounts/google/connect` | Initiate Google Calendar OAuth         |
| DELETE | `/calendar/accounts/{id}`         | Disconnect calendar account              |
| GET    | `/users/me`                       | Current user profile + preferences       |
| PATCH  | `/users/me/preferences`           | Update notification, voice preferences   |
| POST   | `/webhooks/clerk`                 | Clerk user lifecycle events              |
| POST   | `/webhooks/google-calendar`       | Google push notification receiver        |

All endpoints require `Authorization: Bearer <clerk-jwt>` except webhook routes (HMAC-verified).

### Internal Contracts

**Redis session key schema:**
```
session:{user_id}:{session_id}
TTL: 5 minutes (voice conversations are short)
Value: JSON { intent_so_far, missing_entities, turn_count, last_transcript }
```

**S3 audio path schema:**
```
s3://voiceflow-audio/{user_id}/{YYYY-MM-DD}/{session_id}.webm
```

**Intent schema (GPT-4o mini structured output):**
```json
{
  "action": "create | query | update | delete | check_availability",
  "entities": {
    "title": "string | null",
    "start_time": "ISO 8601 | null",
    "end_time": "ISO 8601 | null",
    "attendees": ["email list | null"],
    "location": "string | null",
    "recurrence": "string | null"
  },
  "confidence": 0.0-1.0,
  "needs_clarification": true | false,
  "clarification_prompt": "string | null"
}
```

---

## Database Schema

### Key Tables

```sql
-- Users (synced from Clerk)
CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  clerk_id    TEXT UNIQUE NOT NULL,
  email       TEXT NOT NULL,
  name        TEXT,
  preferences JSONB DEFAULT '{}',
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);

-- Connected calendar accounts
CREATE TABLE calendar_accounts (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
  provider         TEXT NOT NULL,        -- 'google', 'caldav'
  provider_account TEXT NOT NULL,        -- email address
  access_token     TEXT,                 -- encrypted
  refresh_token    TEXT,                 -- encrypted
  token_expires_at TIMESTAMPTZ,
  caldav_url       TEXT,                 -- for CalDAV providers
  sync_token       TEXT,                 -- Google incremental sync token
  is_primary       BOOLEAN DEFAULT false,
  created_at       TIMESTAMPTZ DEFAULT now()
);

-- Cached calendar events
CREATE TABLE events (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID REFERENCES users(id) ON DELETE CASCADE,
  account_id   UUID REFERENCES calendar_accounts(id) ON DELETE CASCADE,
  source_id    TEXT NOT NULL,            -- provider event ID
  title        TEXT NOT NULL,
  start_time   TIMESTAMPTZ NOT NULL,
  end_time     TIMESTAMPTZ NOT NULL,
  all_day      BOOLEAN DEFAULT false,
  location     TEXT,
  description  TEXT,
  attendees    JSONB DEFAULT '[]',
  recurrence   TEXT,                     -- RRULE string
  status       TEXT DEFAULT 'confirmed', -- confirmed, tentative, cancelled
  metadata     JSONB DEFAULT '{}',
  created_at   TIMESTAMPTZ DEFAULT now(),
  updated_at   TIMESTAMPTZ DEFAULT now(),
  UNIQUE(account_id, source_id)
);

-- Voice interaction audit log
CREATE TABLE voice_sessions (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID REFERENCES users(id) ON DELETE SET NULL,
  session_id    TEXT NOT NULL,
  transcript    TEXT,
  intent        JSONB,
  action_taken  TEXT,
  event_id      UUID REFERENCES events(id) ON DELETE SET NULL,
  audio_s3_key  TEXT,
  latency_ms    INTEGER,
  created_at    TIMESTAMPTZ DEFAULT now()
);

-- Indexes
CREATE INDEX events_user_time ON events(user_id, start_time, end_time);
CREATE INDEX events_account ON events(account_id);
```

---

## Deployment Model

### Environments

| Environment | Backend             | Web Frontend   | Database                  |
|-------------|---------------------|----------------|---------------------------|
| Development | Local (uvicorn)     | Local (next dev)| Docker PostgreSQL + Redis |
| Staging     | Railway (staging)   | Vercel Preview | Railway managed DB        |
| Production  | Railway (prod)      | Vercel Prod    | Railway managed DB        |

### Build and Deploy Pipeline (GitHub Actions)

```
On push to main:
  └─ backend-ci.yml
       ├── pytest (unit + integration)
       ├── ruff lint + mypy type check
       ├── docker build
       └── railway deploy (production)

  └─ web-ci.yml
       ├── tsc type check
       ├── eslint
       ├── next build
       └── vercel deploy (via Vercel GitHub integration)

  └─ mobile-ci.yml
       ├── tsc type check
       ├── eslint
       └── eas build (preview channel; production on tagged release)
```

### Infrastructure Diagram

```
GitHub (source) ──► GitHub Actions (CI) ──► Railway (backend + DB + Redis)
                                        └──► Vercel (web)
                                        └──► EAS (mobile builds → app stores)

Runtime:
  Railway service (FastAPI, 1 container to start)
  Railway PostgreSQL (managed)
  Railway Redis (managed)
  Vercel Edge (Next.js SSR)
  AWS S3 (audio file storage)
  Sentry (error tracking, both backend + frontend)
  Logfire (structured logging, backend)
```

---

## Key Architectural Decisions

### ADR-1: Single FastAPI Backend (No BFF)
**Decision:** One FastAPI backend serves both mobile and web apps directly.
**Rationale:** The app is simple enough that a Backend-for-Frontend layer adds unnecessary complexity. Both clients need the same data. We can add a BFF if mobile and web diverge significantly.

### ADR-2: PostgreSQL as Calendar Cache (Not Real-Time API Passthrough)
**Decision:** Events are synced to PostgreSQL and served from there, not fetched directly from Google Calendar on each request.
**Rationale:** Reduces latency, avoids Google API rate limit pressure, and enables offline-capable queries. The trade-off is eventual consistency on sync — acceptable for a calendar app where a few seconds of lag is unnoticeable.

### ADR-3: Redis for Conversation Context, Not PostgreSQL
**Decision:** Voice session state (multi-turn context) stored in Redis with TTL, not in PostgreSQL.
**Rationale:** Conversation state is ephemeral — if a session expires or crashes, users restart the voice interaction with no loss of important data. PostgreSQL persistence would add write pressure and complexity for data with no long-term value. The `voice_sessions` table logs completed interactions for analytics/debugging only.

### ADR-4: Monorepo
**Decision:** Mobile, web, and backend in a single repository.
**Rationale:** At this stage, all three evolve together. A monorepo simplifies coordinated changes (e.g., API schema changes that touch frontend types and backend schemas simultaneously), shared CI/CD configuration, and issue tracking. We can extract packages if the team grows and ownership boundaries demand it.

### ADR-5: Whisper API First, On-Device Later
**Decision:** Use OpenAI Whisper API for STT, not on-device inference.
**Rationale:** See TECH-STACK.md trade-offs. On-device is a planned post-MVP optimization for latency and privacy.

---

## Security Considerations

- All API endpoints require Clerk JWT validation.
- Google OAuth refresh tokens stored encrypted at rest (AES-256 via application-level encryption).
- Audio files in S3 are private; access via presigned URLs with short TTL.
- Webhook endpoints validate HMAC signatures (Clerk, Google).
- No secrets in application code — all via environment variables (Railway + Vercel secrets management).
- CORS restricted to known frontend origins.
- Rate limiting on `/voice/transcribe` (per-user token bucket via Redis) to control OpenAI spend.

---

## Monitoring and Observability

| Signal  | Tool    | What We Track |
|---------|---------|---------------|
| Errors  | Sentry  | Backend exceptions, frontend JS errors |
| Logs    | Logfire | Structured request logs, voice pipeline latency, sync events |
| Metrics | Railway | Container CPU/memory, DB query time |
| Alerts  | Sentry  | Error rate spikes, P99 latency thresholds |

Voice pipeline latency target: < 3 seconds end-to-end (record → transcript → intent → calendar action → UI update).
