# AGENTS.md

## Project Context

- Repository: `saas-boilerplate-svelte5`
- Primary spec: `docs/spec.md`
- Goal: build a production-ready SaaS boilerplate with Svelte 5/SvelteKit frontend and Go/Gin BFF backend.

## NO_WEB

- `NO_WEB=true` by default for this project.
- Use local repository context plus local Chroma RAG.
- If internet knowledge would help, state the limitation and proceed with local sources.

## Pre-Flight Checklist (Mandatory)

- [ ] RAG search complete via MCP Chroma with explicit keywords and follow-up queries
- [ ] Authority order honored: RAG docs -> repo patterns -> local context -> general knowledge
- [ ] Existing patterns reviewed (modules, errors, tests, naming)
- [ ] Impact analysis done (modules, data, risks, observability)
- [ ] Tests-first plan written (acceptance + integration + property/invariant)
- [ ] Security and performance budgets captured
- [ ] Change record planned (`docs/DEVELOPMENT_STATUS.md`, optional ADR)

## Authority Order

1. Local RAG (Chroma) is primary context.
2. Repository docs and code patterns are second authority.
3. Local task context is third.
4. General knowledge is last-resort fallback.

## RAG Autopilot (Always First)

1. Locate Chroma MCP tool and relevant collections.
2. Build 2-4 focused queries from the task (domain terms, routes, modules, constraints).
3. Retrieve top-k results per query.
4. If results are weak, run at least one follow-up query pass.
5. Produce a concise evidence bundle with citations in the form `[RAG:<id>|<score>]`.
6. Map findings into requirements, design, tests, and implementation.

## RAG Persistence

- Preferred project collection: `rag-saas-boilerplate-svelte5`.
- Save durable, non-sensitive artifacts:
  - decisions/assumptions
  - mini-ADRs
  - runbooks and verified commands
  - API contract summaries
  - change/risk summaries
- Never store secrets, tokens, or personal data.
- Include metadata: `source`, `tags`, `date`, `author`, `topic`, `origin`.

## Spec-Derived Non-Negotiables

- Canonical authenticated route is `/profile` (not `/secure`).
- Browser only calls same-origin `/api/v1/*` endpoints through backend BFF.
- Feature flags default enabled and are independently toggleable:
  - auth
  - billing
  - posthog
- Backend remains source of truth when frontend/backend flags diverge.
- API envelope format must stay `{data,error,requestId}`.
- Cookie auth + CSRF + origin checks are mandatory on mutating flows.

## Coding Style and Implementation

- If `CODE_STYLE.md` exists, it overrides generic conventions.
- If not present, follow existing repository style and spec constraints.
- Go code guidelines:
  - early returns
  - wrapped errors (`%w`)
  - explicit parameter and return types
  - table-driven tests
  - thin transport handlers, domain logic in services

## Security, Performance, Observability Budgets

- Security:
  - validate all boundary inputs
  - never log secrets/tokens/credentials
  - verify webhook signatures
  - enforce CSRF/origin checks
- Performance (from spec):
  - public pages p95 < 2.0s
  - `/api/v1/healthz` p95 < 150ms
  - `/api/v1/me` p95 < 300ms
  - checkout p95 < 800ms (excluding external UI)
- Observability:
  - structured request logs with `request_id`, method/path/status/latency
  - include `user_id` where available
  - propagate and surface `requestId` in failures

## Test-First Policy

- Define tests before implementation:
  - acceptance tests (journeys, route protections, feature-flag modes)
  - integration tests (handlers, middleware, DB, stores)
  - property/invariant tests (CSRF/auth/plan mapping invariants)
- Quality gates:
  - `go test ./...`
  - `golangci-lint run`
  - frontend lint/typecheck/tests

## Output Contract for Agent Work

- Each major step should include:
  - `RAG Findings` bullet list (3-7 bullets)
  - citations using `[RAG:<doc_id>|<score>]`
  - JSON summary block

### JSON block: RAG

```json
{
  "stage": "rag",
  "queries": [],
  "top_ids": [],
  "notes": []
}
```

### JSON block: Persist (when used)

```json
{
  "stage": "persist",
  "collection": "",
  "ids": [],
  "tags": [],
  "topic": ""
}
```

## Dependency Policy

- Do not add new dependencies unless explicitly requested or justified with:
  - problem
  - options
  - trade-offs
  - risk
  - rollback plan

## Commit Policy (Conventional Commits)

Format:

```text
<type>[optional scope][!]: <short imperative subject>

[WHY] <problem/context>
[WHAT] <high-level change>
[HOW]  <approach/trade-offs>
[TEST] <validation>
[RISK] <user or ops risk>
[RAG]  <source ids>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

## Stop/Resume Gates

- Stop for confirmation after:
  - Requirements
  - Design
  - Test Plan
- Continue once user replies `CONTINUE`.
