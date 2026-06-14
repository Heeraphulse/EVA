# EVA – Emotional Vigilance & Assistance System

A Human-AI hybrid mental health support web application that detects emotional distress using sentiment analysis and provides emergency support through trusted contact alerts. Final Year MCA Project.

---

## Quick Start

### 1. Install dependencies
```bash
pnpm install
```

### 2. Set up environment variables
```bash
cp .env.example .env
# Edit .env and fill in your DATABASE_URL and SESSION_SECRET at minimum
```

### 3. Push database schema
```bash
pnpm --filter @workspace/db run push
```

### 4. Run the API server
```bash
pnpm --filter @workspace/api-server run dev
# Runs on port 8080 at /api
```

### 5. Run the frontend
```bash
pnpm --filter @workspace/eva run dev
# Runs on port 5173 at /
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `SESSION_SECRET` | ✅ | JWT signing secret (use a long random string in production) |
| `PORT` | ✅ | API server port (e.g. 8080) |
| `ALLOWED_ORIGIN` | ✅ | Frontend origin for CORS (e.g. http://localhost:5173) |
| `TWILIO_ACCOUNT_SID` | Optional | Twilio Account SID for SMS/call alerts |
| `TWILIO_AUTH_TOKEN` | Optional | Twilio Auth Token |
| `TWILIO_FROM_NUMBER` | Optional | Twilio phone number in E.164 format |

> Without Twilio credentials, emergency alerts are logged to console only. The app works fully without them.

---

## Scripts

| Command | Description |
|---|---|
| `pnpm --filter @workspace/api-server run dev` | Run API server (port 8080) |
| `pnpm --filter @workspace/eva run dev` | Run frontend (port 5173) |
| `pnpm run typecheck` | Full typecheck across all packages |
| `pnpm run build` | Typecheck + build all packages |
| `pnpm --filter @workspace/api-spec run codegen` | Regenerate API hooks from OpenAPI spec |
| `pnpm --filter @workspace/db run push` | Push DB schema changes (dev only) |

---

## Demo Accounts

Use the Register page (`/register`) to create accounts with any role.

| Role | What they can do |
|---|---|
| **User** | Chat with EVA, manage trusted contacts, view own alerts |
| **Counselor** | View all high-risk users, all chat logs, review alerts |
| **Admin** | All counselor access + platform stats, user management (role change, delete) |

---

## Stack

- **Monorepo**: pnpm workspaces, Node.js 24, TypeScript 5.9
- **Frontend**: React 19 + Vite + Tailwind CSS v4 + shadcn/ui
- **Backend**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod v4, drizzle-zod
- **Sentiment**: `sentiment` npm package (AFINN-165 lexicon)
- **Auth**: JWT (jsonwebtoken) + bcryptjs (12 rounds)
- **Emergency Alerts**: Twilio SMS + Voice Call
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild

---

## Project Structure

```
├── artifacts/
│   ├── api-server/          # Express backend
│   │   └── src/
│   │       ├── lib/
│   │       │   ├── auth.ts          # JWT auth + middleware
│   │       │   ├── sentiment.ts     # AFINN sentiment + crisis keywords
│   │       │   └── emergency.ts     # Twilio SMS + voice call
│   │       ├── middlewares/
│   │       │   ├── errorHandler.ts  # Global error handler
│   │       │   └── rateLimiter.ts   # In-memory rate limiting
│   │       └── routes/
│   │           ├── auth.ts          # Register, login, logout, me
│   │           ├── chat.ts          # Chat history, send message, summary
│   │           ├── contacts.ts      # Trusted contacts CRUD
│   │           ├── alerts.ts        # User alerts + counselor all-alerts
│   │           ├── counselor.ts     # High-risk users, chat logs
│   │           └── admin.ts         # Stats, user management
│   └── eva/                 # React frontend
│       └── src/
│           ├── contexts/
│           │   └── AuthContext.tsx  # JWT auth with expiry detection
│           ├── components/
│           │   ├── ErrorBoundary.tsx # Global React error boundary
│           │   ├── Layout.tsx        # Sidebar navigation
│           │   └── RiskBadge.tsx     # Color-coded risk indicator
│           └── pages/
│               ├── Home.tsx, Login.tsx, Register.tsx
│               ├── Dashboard.tsx, Chat.tsx, Contacts.tsx, Alerts.tsx
│               ├── Counselor.tsx, Admin.tsx
│               └── not-found.tsx
├── lib/
│   ├── db/                  # Drizzle ORM schema + connection
│   ├── api-spec/            # OpenAPI 3.1 spec (source of truth)
│   ├── api-client-react/    # Auto-generated React Query hooks
│   └── api-zod/             # Auto-generated Zod validators
└── .env.example             # Environment variable template
```

---

## Architecture Decisions

- **JWT in localStorage** — attached via `setAuthTokenGetter()`. Token expiry is validated on every API call and on app load; expired tokens are cleared automatically.
- **Sentiment engine** — AFINN-165 lexicon via `sentiment` npm package. Crisis keywords layered on top: negative score alone → MEDIUM, keyword + negative → HIGH.
- **Emergency alerts** — Twilio SMS + voice call sent to all trusted contacts on HIGH risk. Deduplication prevents multiple alerts for rapid messages. Gracefully degrades to console logging without Twilio credentials.
- **EVA bot replies** — Contextual empathetic responses generated server-side based on risk level, returned in the `evaReply` field of each chat message.
- **Rate limiting** — In-memory limiter: 30 chat messages/min per user, 10 auth attempts/min per IP.
- **CORS** — Restricted to `ALLOWED_ORIGIN` env var (not open to all origins).
- **Error handling** — Global Express error handler catches all unhandled DB/route errors. React ErrorBoundary catches render errors.
- **Role-based access** — Users → /dashboard, Counselors → /counselor, Admins → /admin. Admin can change roles and delete users (cannot delete own account).

---

## Gotchas

- Run `pnpm run typecheck:libs` before `pnpm --filter @workspace/api-server run typecheck` when schema files change
- Sentiment package emits a glob warning during esbuild — harmless, language packs are optional
- JWT secret defaults to a dev value if `SESSION_SECRET` is not set — always set it in production
- `alertTriggered` is now a proper boolean column (was text "true"/"false") — run `pnpm --filter @workspace/db run push` after pulling this update
