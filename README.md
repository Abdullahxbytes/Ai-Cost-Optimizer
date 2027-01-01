<p align="center">
  <img src="./public/images/star_tab_large.png" alt="CostFlow logo" width="180">
</p>

<h1 align="center">CostFlow</h1>

CostFlow is a multi-tenant AI API cost-control platform. Applications send
requests through an authenticated proxy, while organization users manage
agents, teams, budgets, provider keys, alerts, audits, and usage analytics
from a React dashboard.

The backend supports OpenAI, Anthropic, and Gemini proxy requests. It records
usage and cost estimates, enforces budget and rate-limit controls, and can
apply prompt-optimization settings and opt-in exact or semantic response
caching. Caching is disabled until an authorized agent owner saves an eligible
policy; it should be treated as an optimization with workload-specific
validation, not as a guarantee of answer equivalence or net savings.

## Features

- **Provider proxy:** forwards supported provider API requests with agent-key
  authentication and records success, error, timeout, and cache-hit usage.
- **Cost and usage analytics:** reports costs, token usage, cache hit rate,
  optimization savings, provider comparison, and cost per agent/task.
- **Budgets and alerts:** supports organization, team, and agent limits,
  budget increase requests, scheduled alert checks, and notification history.
- **Agent lifecycle:** supports registration, approval, pause/resume,
  pending-deletion exports, and confirmation workflows.
- **Tenant administration:** separates organization admins, team leads,
  developers, finance users, auditors, and super admins.
- **Security:** uses JWT dashboard sessions, TOTP where required, HMAC-derived
  agent-key lookup, AES-GCM secret handling, Redis rate limits, tenant scoping,
  Helmet, CORS allowlists, and structured audit logs.
- **Optional caching:** provides exact-first and approved semantic cache
  policies, signed per-user context, cache diagnostics, purge controls, and
  response guards. The runtime and deployment constraints are documented in
  [Cache Stage 2](docs/CACHE_STAGE_TWO.md).

## Stack

| Area | Technology |
| --- | --- |
| API | Node.js, TypeScript, Fastify |
| Database | PostgreSQL with Drizzle ORM and pgvector support |
| Cache and queues | Redis, BullMQ |
| Frontend | React, Vite, Tailwind CSS, TanStack, Recharts, Zustand |
| Tests | Jest, Supertest |

## Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- Docker with Docker Compose

The Compose configuration starts PostgreSQL and Redis only. The API and frontend
run as separate Node.js processes.

## Local setup

1. Copy the environment template and generate secure values for the secrets:

   ```bash
   cp .env.example .env
   ```

   Never commit `.env` or real provider keys.

2. Start PostgreSQL and Redis:

   ```bash
   docker compose up -d postgres redis
   ```

3. Install dependencies and create a fresh local database schema:

   ```bash
   npm install
   npm run db:push
   ```

   Use `db:push` only for a new development database. Do not use it as an
   application migration tool for existing or customer data.

4. Start the API:

   ```bash
   npm run dev
   ```

   The API is available at `http://localhost:3000`; `/health` reports service
   readiness.

5. Configure and start the dashboard in another terminal:

   ```bash
   echo "VITE_API_URL=http://localhost:3000" > frontend/.env
   cd frontend
   npm install
   npm run dev
   ```

   The dashboard is available at `http://localhost:5173`.

## Configuration

The most important variables are listed in `.env.example`.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection URL |
| `REDIS_URL` | Redis connection URL |
| `JWT_SECRET` | Signs dashboard JWT sessions |
| `AGENT_KEY_HMAC_SECRET` | HMACs agent credentials before database lookup |
| `PROVIDER_KEY_ENCRYPTION_SECRET` | Encrypts organization provider keys at rest |
| `TOTP_ENCRYPTION_SECRET` | Encrypts TOTP secrets; use a secret distinct from provider-key encryption |
| `CACHE_CONTEXT_SIGNING_SECRET` | Signs optional per-user cache context tokens |
| `CORS_ORIGINS` | Comma-separated browser origins allowed to call the API |
| `TRUST_PROXY_HOPS` | Limits trusted reverse-proxy forwarding information |
| `EMBEDDING_API_KEY` | Organization credential used for approved Gemini semantic caching |
| `PLATFORM_URL` | Public API/platform origin |

SMTP variables enable notification emails. The proxy provider keys are normally
stored per organization through the provider-key API; environment variables
such as `GEMINI_API_KEY` or `GROQ_API_KEY` are optional integration inputs,
not replacements for the provider-key model.

## Using the proxy

The proxy route is:

```text
POST /proxy/:provider/*
X-Agent-Key: <active-agent-key>
```

Supported `provider` values are `openai`, `anthropic`, and `gemini`. Example:

```bash
curl http://localhost:3000/proxy/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Agent-Key: $COSTFLOW_AGENT_KEY" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Reply with OK"}]
  }'
```

The provider response is forwarded with the original status and JSON body.
CostFlow also adds `X-CostFlow-Cache`, which reports the cache outcome, and
`X-CostFlow-Cache-Reason` when a cache decision is available.

Provider keys, agents, teams, budgets, optimization settings, cache policies,
and analytics are available through the dashboard and the corresponding API
routes.

## Database migrations

The repository includes additive cache migrations for existing databases.
Review and back up the target database before applying anything:

```bash
npm run migrate:cache-stage-one
npm run migrate:cache-stage-one -- --apply
npm run migrate:cache-stage-two
npm run migrate:cache-stage-two -- --apply
```

The first command in each pair is a dry run; the second applies only the
targeted migration. Migrations are not run automatically by application startup.
See [Cache Stage 2](docs/CACHE_STAGE_TWO.md) for the complete rollout and
rollback guidance.

## Optional administration

```bash
npm run seed
npm run bootstrap:superadmin -- admin@example.com <password>
npm run db:studio
```

`seed` populates development demo organizations and users. Its generated
password hashes are development placeholders and are not valid login credentials.
Use `bootstrap:superadmin` to create or repair a real platform-level account.

## Tests

Copy the test environment template:

```bash
cp .env.test.example .env.test
npm test -- --runInBand
```

Jest uses a dedicated PostgreSQL test database and Redis DB 1. Read
[tests/README.md](tests/README.md) before running it, and never point test URLs
at the development database or Redis DB 0.

Useful checks:

```bash
npm run format:check
npm run build
npm test -- --runInBand
npm run build --prefix frontend
```

Automated provider calls are mocked. Passing tests verify application behavior
but do not establish live-provider compatibility, cache correctness, or actual
net savings.

## Project documentation

- [Cache policy and eligibility](docs/CACHE_SAFETY.md)
- [Cache runtime and migration](docs/CACHE_STAGE_TWO.md)
- [Implemented security controls and known gaps](docs/SECURITY_CONTROLS.md)
- [Customer-readiness plan](COSTFLOW_CUSTOMER_READINESS_PLAN.md)
