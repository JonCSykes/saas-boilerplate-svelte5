# SaaS Boilerplate Application Specification (Svelte 5 + SvelteKit Frontend)

## 1. Document Purpose
This specification defines how to build the same SaaS boilerplate behavior using:
- Frontend: Svelte 5 + SvelteKit + TypeScript + Tailwind + shadcn-svelte
- Backend: Go + Gin BFF API
- Auth/Billing/AI/Analytics contracts: defined in this document
- Feature controls: Auth, Billing, and PostHog toggleable via environment flags

This spec is function-first for UX and intentionally avoids detailed visual design prescriptions.

## 2. High-Level Product Description
Build a production-ready SaaS boilerplate app that can be copied and used as the baseline for future products. The template must provide a complete vertical slice of common SaaS needs:
- Public marketing pages
- Authentication and protected account area
- Subscription billing
- AI capability hooks
- Analytics and observability
- Security baseline (cookie auth + CSRF + BFF boundary)

The deliverable is not a one-off product; it is a repeatable starter foundation intended to accelerate new project creation.

## 3. Product Scope
### In Scope
- Public shell pages (`/`, `/pricing`)
- Auth pages (`/login`, `/signup`)
- Authenticated account page (`/profile`)
- Billing plans + checkout trigger using Paddle.js
- AI API usage capability (sync + stream endpoints)
- Same security model (cookie auth + CSRF + origin checks)

### Authenticated Route Requirement
- `/profile` is the canonical authenticated route.
- Navigation and post-auth redirects must target `/profile`.
- `/secure` is not a canonical route in this specification.
- Optional backward-compatibility strategy: add a redirect from `/secure` to `/profile`.

### Feature Toggle Requirement
- Auth, Billing, and PostHog must each be independently enableable/disableable via environment configuration.
- Default mode: enabled (`true`) for all three features.
- Backend is the source of truth when frontend and backend flags diverge.
- Frontend must handle `feature_disabled` API responses gracefully.

## 4. Core Architecture
### BFF Boundary (Non-Negotiable)
- Browser network calls allowed only to same-origin `/api/v1/...` backend API paths.
- No direct browser calls to Supabase auth endpoints.
- No direct browser calls to Paddle billing API.
- Backend remains the only external-service integration point.

### Runtime Components
- `frontend` service: SvelteKit app
- `backend` service: Go Gin API
- Postgres/Supabase
- Paddle webhooks to backend

### Toolchain Standardization
- Backend Go toolchain is standardized on **Go 1.26.x**.
- `go.mod` must declare `go 1.26` (or `1.26.x` patch-level equivalent).
- CI, local development, and container builds must all use Go 1.26.

### API Routing Strategy
- Preserve same-origin `/api/*` behavior.
- Development: configure Vite dev proxy for `/api` to `${BACKEND_API_URL}`.
- Production: configure reverse proxy/ingress rewrite `/api/*` -> backend.

### Containerization and Compose Requirements
- Containerization is required in the deliverable.
- Required container files:
- `backend/Dockerfile` (production build/runtime)
- `backend/Dockerfile.dev` (development workflow image)
- `frontend/Dockerfile` (SvelteKit frontend container)
- Required orchestration file:
- `docker-compose.yaml` at repository root
- Compose minimum services:
- `backend`
- `frontend`
- Compose behavior requirements:
- frontend depends on backend
- local development ports are exposed
- env files/variables are wired per service
- feature flags for Auth/Billing/PostHog can be set via compose env
- Backend production Dockerfile requirement:
- multi-stage build
- Go 1.26 base image family for build stage
- minimal non-root runtime image

## 5. Functional Requirements (User Journeys)
### Anonymous User
1. Access `/`, `/pricing`, `/login`, `/signup`.
2. Access to `/profile` redirects to login with `next=/profile`.
3. Can view plans on pricing page.

### Signup/Login
1. Submit email/password.
2. Backend sets auth cookies and rotates CSRF token.
3. Frontend refreshes auth state using `/api/v1/me`.
4. Redirect to `next` target or `/profile`.

### Authenticated Profile
1. Header shows authenticated user state.
2. `/profile` displays:
- user email
- user ID
- plan ID
- plan status
- refresh entitlement status action
3. Includes security/BFF posture information section.

### Pricing + Checkout
1. Fetch plans from `/api/v1/billing/plans`.
2. Free plan CTA routes to signup.
3. Paid plan CTA calls `/api/v1/billing/checkout`.
4. Open Paddle.js checkout using returned `transactionId`.

### AI API
- Support both:
- `POST /api/v1/flows/generate`
- `POST /api/v1/flows/generate/stream` (SSE)
- Entitlement rule: `thinking` requires active `pro`/`team`.

### Feature-Flagged Runtime Modes
1. Auth disabled mode:
- Auth navigation/actions are hidden or replaced with neutral messaging.
- Frontend auth store bootstrap is skipped.
- `/api/v1/auth/*` and `/api/v1/me` return `501` with `feature_disabled`.
2. Billing disabled mode:
- Pricing page remains accessible.
- Paid checkout actions are hidden/disabled.
- `/api/v1/billing/plans` returns free/non-billable plans only.
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` return `501 feature_disabled`.
3. PostHog disabled mode:
- Do not initialize analytics SDK.
- No identify or event capture calls.

## 6. UX Specification (Functionality-First)
### Global UI Contract
- Persistent header/footer shell.
- Header includes:
- brand/home
- nav links: `Home`, `Pricing`, `Profile`
- theme toggle
- user menu
- Responsive layout from mobile to desktop.

### Account Menu Contract
- `loading`: show placeholder/skeleton
- `unauthenticated`: show `Log in` and `Sign up`
- `authenticated`: show user dropdown
- Remove dead links or implement linked routes (`/settings` placeholder if kept)

### Required Pages
- `/`: marketing + API health status widget
- `/pricing`: plans, checkout actions, retry/error states
- `/login`: credentials form + error handling
- `/signup`: credentials form + password-strength feedback
- `/profile`: authenticated account details (replaces secure)

### UX State Requirements
- Every async data dependency must define:
- loading state
- empty/error fallback where applicable
- retry affordance for recoverable failures

## 7. SvelteKit Frontend Technical Specification
### Required Route/File Structure
- `src/routes/+layout.svelte` (global shell)
- `src/routes/+page.svelte` (home)
- `src/routes/pricing/+page.svelte`
- `src/routes/login/+page.svelte`
- `src/routes/signup/+page.svelte`
- `src/routes/profile/+page.svelte` (canonical auth page)
- Optional compatibility: `src/routes/secure/+page.ts` with redirect to `/profile`

### UI Component System Requirement
- `shadcn-svelte` is required for the Svelte implementation.
- Base UI components (button, input, card, dialog, dropdown, tabs, etc.) must come from `shadcn-svelte` generated components.
- Project setup must include the `shadcn-svelte` initialization/config process (for example, `components.json`, alias wiring, and Tailwind integration).
- Custom components should compose on top of `shadcn-svelte` primitives rather than replacing the system with a different UI kit.

### Recommended Support Structure
- `src/lib/api/client.ts` (request + envelope parsing + CSRF header helper)
- `src/lib/stores/auth.ts` (auth state store)
- `src/lib/services/auth.ts` and `src/lib/services/billing.ts`
- `src/lib/components/` for header/footer/user menu/health card

### Auth State Model
Store fields:
- `status`: `loading | authenticated | unauthenticated | error`
- `user`
- `entitlements`
- `error`
- methods: `refresh()`, `logout()`

Behavior:
- Load auth state on app bootstrap via `/api/v1/me`.
- On 401 set `unauthenticated`.
- On successful auth calls, refresh store and route to target.

### Route Protection
- Protect `/profile` using SvelteKit load guard:
- If unauthenticated, redirect to `/login?next=/profile`.
- Keep guard logic centralized and reusable.

### API Client Requirements
- All requests use `credentials: 'include'`.
- Parse backend envelope `{data,error,requestId}`.
- Mutating requests include `X-CSRF-Token` from `aa_csrf` cookie.
- On CSRF/unauthorized failures, redirect to login with `next`.

### Analytics
- Initialize PostHog only when configured.
- Capture route pageviews on navigation.
- Identify authenticated user with plan metadata.
- Capture pricing CTA event.

### Feature Flag Wiring (Frontend)
- `PUBLIC_FEATURE_AUTH_ENABLED` gates auth store bootstrap and auth UI/routes.
- `PUBLIC_FEATURE_BILLING_ENABLED` gates paid checkout interactions.
- `PUBLIC_FEATURE_POSTHOG_ENABLED` gates PostHog initialization/event capture.
- Unset frontend feature flags should default to enabled unless explicitly `false`.

## 8. Backend Architecture and API Contract (Go/Gin)
### Backend Architecture Blueprint
- Language/runtime: Go 1.26.x (standardized).
- HTTP framework: Gin.
- Logging: `log/slog` JSON logger as the default process logger.
- Persistence: Postgres via `pgx/v5` with `sqlc` generated data access layer.
- Schema evolution: Goose SQL migrations embedded in binary and applied on startup.
- Pattern: strict BFF API with separated layers (transport, domain services, data).
- Feature gating: env-driven runtime toggles for auth and billing modules.

### Canonical Backend Package Structure
- `backend/cmd/api/main.go`:
- startup pipeline, dependency wiring, server lifecycle, graceful shutdown
- `backend/internal/config`:
- env loading/parsing and typed config model
- `backend/internal/database`:
- DB pool management and migration orchestration
- `backend/internal/http/router`:
- route registration + middleware composition
- `backend/internal/http/handlers`:
- auth, me, billing, webhook, and AI endpoint handlers
- `backend/internal/http/middleware`:
- auth middleware + CSRF middleware
- `backend/internal/http/cookies`:
- auth/CSRF cookie semantics and rotation helpers
- `backend/internal/http/response`:
- standardized response envelope and context extractors
- `backend/internal/auth`:
- Supabase auth client + provider error mapping
- `backend/internal/billing`:
- catalog, Paddle client integration, checkout and webhook processors
- `backend/internal/ai`:
- Genkit client, provider registry, flow registry
- `backend/internal/data`:
- `sqlc` generated query code
- `backend/db/migrations`, `backend/db/queries`, `backend/db/embed.go`:
- schema/query source and migration embedding

### Startup and Runtime Lifecycle
1. Initialize structured JSON logger (`slog`).
2. Load environment config.
3. Validate dependencies conditionally:
- always-required core config
- Supabase config only when auth feature is enabled
- Paddle and price IDs only when billing feature is enabled
4. Construct plan catalog.
5. Run embedded goose migrations.
6. Open application DB pool.
7. Initialize auth, billing, webhook verifier/processor, and AI dependencies.
8. Build Gin router and start HTTP server.
9. Handle graceful shutdown with timeout.

### Logging Contract (`slog`)
- Request logs must include:
- `request_id`, `method`, `path`, `status`, `latency_ms`
- include `user_id` when available
- Error logs must include request id and domain context (auth, webhook, AI flow).
- Panic recovery must prevent process crash and return safe envelope response.

### Database, Migrations, and `sqlc`
- Migrations are authored as goose SQL files under `backend/db/migrations`.
- Migrations are embedded at compile time and run automatically at startup.
- Query contracts are authored in `backend/db/queries`.
- `sqlc` generates strongly-typed query code into `backend/internal/data`.
- Service layer consumes store interfaces backed by `sqlc` to enforce typed data boundaries.
- Required update workflow for persistence changes:
1. add/modify migration
2. update SQL query files
3. regenerate `sqlc` outputs
4. update services and tests

### Domain Service Boundaries
- Auth:
- backend-mediated Supabase interactions and stable error translation
- Billing:
- checkout transaction creation, customer mapping, webhook idempotency, subscription upsert
- propagate request id to Paddle correlation/transit fields when available
- AI:
- provider/tier model resolution, request validation, SSE/non-SSE generation, entitlement checks
- Handlers map HTTP requests/responses to domain operations and should stay thin.

### Backend Feature Gates (Auth and Billing)
- `BACKEND_FEATURE_AUTH_ENABLED=false`:
- skip Supabase dependency requirement
- `/api/v1/auth/*` and `/api/v1/me` return `501 feature_disabled`
- auth middleware bypasses token enforcement for non-auth features
- `BACKEND_FEATURE_BILLING_ENABLED=false`:
- skip Paddle dependency requirement
- `/api/v1/billing/plans` returns non-billable plan set
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` return `501 feature_disabled`
- paid AI entitlement checks fail closed when billing is disabled (unless explicitly overridden).

### Middleware and Envelope
- Middleware chain for `/api/v1`:
1. request ID
2. request logging
3. panic recovery
4. CSRF cookie ensure
5. auth requirement with allowlist exceptions
6. CSRF validation on mutating methods
- Webhook routes are mounted outside auth/CSRF middleware.
- API response envelope:
```json
{
  "data": {},
  "error": { "code": "", "message": "", "details": "" },
  "requestId": "..."
}
```

### Endpoint Contracts
| Method | Path | Auth Required | CSRF Required | Description |
|---|---|---:|---:|---|
| GET | `/api/v1/healthz` | No | No | Health status |
| GET | `/api/v1/version` | No | No | App version |
| POST | `/api/v1/auth/signup` | No | Yes | Signup |
| POST | `/api/v1/auth/login` | No | Yes | Login |
| POST | `/api/v1/auth/refresh` | No | Yes | Refresh session |
| POST | `/api/v1/auth/logout` | No | Yes | Logout |
| GET | `/api/v1/me` | Yes | No | User + entitlements |
| GET | `/api/v1/billing/plans` | No | No | Plan catalog |
| POST | `/api/v1/billing/checkout` | Yes | Yes | Paddle transaction |
| POST | `/api/v1/flows/generate` | Yes | Yes | AI generate |
| POST | `/api/v1/flows/generate/stream` | Yes | Yes | AI stream SSE |
| POST | `/api/v1/webhooks/paddle` | No | No | Webhook intake |

### Endpoint Feature Gating Rules
- `/api/v1/auth/*` and `/api/v1/me` require `BACKEND_FEATURE_AUTH_ENABLED=true`.
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` require `BACKEND_FEATURE_BILLING_ENABLED=true`.
- `/api/v1/billing/plans` remains available and returns non-billable plans when billing is disabled.
- Disabled endpoints must return HTTP `501` with error code `feature_disabled`.

### Cookie Model
- `aa_access` (HttpOnly)
- `aa_refresh` (HttpOnly)
- `aa_csrf` (JS-readable)
- `SameSite=Lax`, path `/`, secure in production.

## 9. Data and Billing Domain
### Plan IDs
- `free`, `pro`, `team`

### Persistence Tables
- `billing_customers`
- `billing_subscriptions`
- `billing_webhook_events`

### Webhook Rules
- Verify signature
- Parse event
- Idempotency by `paddle_event_id`
- Upsert subscription state by mapped customer

## 10. AI Domain
### Request Shape
```json
{
  "provider": "google",
  "tier": "fast|default|thinking",
  "prompt": "...",
  "system": "optional",
  "temperature": 0.7,
  "maxTokens": 1024,
  "topP": 0.95
}
```

### Validation
- required: provider, tier, prompt
- temperature: 0..2
- topP: 0..1
- maxTokens: >0

### Entitlements
- `thinking` tier denied unless active subscription on `pro` or `team`.

## 11. Security Requirements
- No secrets in repository.
- Keep tokens in HttpOnly cookies.
- Enforce CSRF + origin checks on mutation endpoints.
- Verify Paddle webhook signature.
- Validate all input payloads.
- Never log credentials, tokens, or API keys.

## 12. Performance Budgets
- Public pages p95 render < 2.0s.
- `/api/v1/healthz` p95 < 150ms.
- `/api/v1/me` p95 < 300ms.
- Checkout endpoint p95 < 800ms (excluding Paddle UI completion).
- Respect backend AI timeouts (60s sync, 120s stream).

## 13. Observability Requirements
- Backend logs: request ID, method/path/status/latency, optional user ID.
- Structured error logging for auth, AI, and webhook processing errors.
- Frontend analytics for pageview, identity, and pricing CTA events.
- Surface `requestId` from API errors where relevant.

## 14. Configuration
### Backend Core Required (Always)
- `PORT`, `APP_ENV`, `ALLOWED_ORIGINS`
- `DATABASE_URL`
- `GEMINI_API_KEY`

### Backend Feature Flags
- `BACKEND_FEATURE_AUTH_ENABLED` (`true|false`, default `true`)
- `BACKEND_FEATURE_BILLING_ENABLED` (`true|false`, default `true`)

### Backend Conditional Requirements
- If `BACKEND_FEATURE_AUTH_ENABLED=true`:
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`
- If `BACKEND_FEATURE_BILLING_ENABLED=true`:
- `PADDLE_API_KEY`, `PADDLE_ENV`, `PADDLE_WEBHOOK_SECRET_KEY`
- `PADDLE_PRICE_ID_PRO`, `PADDLE_PRICE_ID_TEAM`

### Frontend Core (SvelteKit)
- `PORT`
- `BACKEND_API_URL` (for dev proxy / deployment routing)

### Frontend Feature Flags (SvelteKit)
- `PUBLIC_FEATURE_AUTH_ENABLED` (`true|false`, default `true`)
- `PUBLIC_FEATURE_BILLING_ENABLED` (`true|false`, default `true`)
- `PUBLIC_FEATURE_POSTHOG_ENABLED` (`true|false`, default `true`)

### Frontend Conditional Requirements
- If `PUBLIC_FEATURE_POSTHOG_ENABLED=true`:
- `PUBLIC_POSTHOG_KEY`, `PUBLIC_POSTHOG_HOST`
- If `PUBLIC_FEATURE_BILLING_ENABLED=true`:
- `PUBLIC_PADDLE_CLIENT_TOKEN`, `PUBLIC_PADDLE_ENV`

## 15. Testing Strategy (Tests-First)
### Acceptance Tests
- Anonymous navigation and access control.
- Signup/login happy paths and failure states.
- Profile page entitlement rendering and refresh action.
- Pricing plan rendering and checkout transaction creation.
- `/secure` redirection behavior if compatibility route exists.
- Feature-flag modes:
- auth disabled returns `feature_disabled` and frontend avoids auth bootstrap
- billing disabled hides checkout and returns non-billable plans
- posthog disabled emits no analytics calls

### Integration Tests
- Backend handler/middleware tests (auth, CSRF, billing, webhook, AI).
- DB migration/query tests.
- Frontend store + API client tests for envelope/redirect behavior.

### Property/Invariant Tests
- CSRF token generation constraints.
- Auth error classification invariants.
- Plan mapping invariants for webhook/item-to-plan translation.

### Quality Gates
- `go test ./...`
- `golangci-lint run`
- frontend lint and typecheck
- frontend unit tests

### Backend Architecture Verification Checklist
- startup applies migrations before serving requests
- `sqlc` output is in sync with SQL sources
- request logs include required `slog` fields
- middleware ordering is preserved
- feature flags correctly gate auth and billing modules

## 16. Rebuild Delivery Checklist
1. `/profile` replaces `/secure` everywhere.
2. All account/nav links resolve to real routes.
3. Same backend API contracts and envelope behavior preserved.
4. Billing checkout + webhook synchronization operational.
5. AI endpoints operational with entitlement gating.
6. CSRF/cookie/origin security model preserved.
7. Tests and lint/type checks pass in CI.
