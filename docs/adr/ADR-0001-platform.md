# ADR-0001: Hosting/runtime platform and portability architecture

**Status:** Accepted
**Date:** 2026-07-06
**Deciders:** Corey Null (project owner)
**Relates to:** `docs/SPEC.md` §6 (architecture), §14 (build plan)

## Context

CareHub v1 is a single-family, self-hosted record: React PWA → Hono/Node BFF → PocketBase
(SQLite + files + FTS5), all on one Proxmox VM. v2's goals invalidate that backend:

1. **Open-source distribution** — strangers must be able to deploy it cheaply and safely.
   The deploy story is a feature; "clone, one command, running" decides adoption.
2. **Hosted-cheap option** — run on a serverless/edge platform (Vercel or Cloudflare
   Workers) at ~$0 for a family-sized tenant.
3. **Self-host must survive** — the project's audience skews privacy-sensitive; many will
   refuse any cloud. The current Proxmox-class deployment must remain a first-class target.
4. **PocketBase cannot follow** — a long-running binary with local SQLite and local file
   storage cannot run on Workers or Vercel functions. The data layer is the rewrite.

Forces: the v1 BFF is already **Hono**, which runs natively on Cloudflare Workers — a major
port asymmetry in Cloudflare's favor. The domain layer (`packages/core`: Zod schemas,
EntityConfig registry, snapshot composer) is pure TS and platform-agnostic. Medical data
raises the cost of platform lock-in: users must always be able to take their data and run
the same code elsewhere.

Constraints: one primarily-solo maintainer; TypeScript end-to-end; SQLite-shaped data model
(ports 1:1 from v1); background jobs required for portal sync (cron + queue); PHI-free repo.

## Decision

**Cloudflare Workers is the primary hosted target, behind a ports-and-adapters (hexagonal)
boundary, with a single-container Docker/Node build as the co-equal self-host target.**

The application core (domain logic + Hono routes) depends only on port interfaces:

| Port | Cloudflare adapter | Self-host adapter |
|---|---|---|
| `DB` (Drizzle ORM, one SQLite-dialect schema) | D1 | better-sqlite3 / libSQL |
| `Blob` (documents/files) | R2 | filesystem (or any S3-compatible) |
| `Queue` (sync jobs) | Cloudflare Queues + cron triggers | in-process scheduler (node-cron + p-queue) |
| `Auth` | WorkOS AuthKit (default) behind an `AuthProvider` port | same, or self-host-friendly provider |
| `AI` | tiered: off / rules-only / BYO endpoint / hosted-minimized (SPEC §10) | same; Tier 2 targets local inference (e.g. Ollama) |
| `Search` | SQLite FTS5 (D1 supports FTS5) | SQLite FTS5 |

CI builds and tests **both targets on every commit**; an adapter-conformance test suite runs
the same contract tests against each adapter pair. Anything that works on only one target
is a build failure, not a docs footnote.

## Options Considered

### Option A: Cloudflare-first + ports/adapters + Docker target (CHOSEN)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — the adapter layer is upfront design cost; each individual adapter is thin |
| Cost | Lowest — generous free tier, free egress on R2; family-sized tenant ≈ $0 |
| Scalability | High for this workload (read-heavy, small rows, per-tenant isolation) |
| Team familiarity | High — Hono BFF ports nearly as-is; SQLite model ports 1:1 to D1 |
| OSS deploy story | Best of the hosted options: `wrangler deploy` + `docker run` |

**Pros:** Hono runs natively (largest code-reuse win); D1 is SQLite so the v1 schema, FTS5
search, and query shapes carry over; R2/Queues/cron cover files and sync jobs without
third-party infra; the Docker target drops out of the same ports for near-zero marginal cost;
no platform can hold the data hostage.
**Cons:** D1 per-database size limits require a database-per-tenant or growth plan; Workers
CPU-time limits constrain in-request OCR/PDF parsing (push to Queues/containers); adapter
discipline must be enforced by CI or it erodes; two targets = two test matrices.

### Option B: Vercel + Neon Postgres (+ blob store + cron)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium-high — three vendors (compute, DB, blobs) instead of one |
| Cost | Higher at every scale; per-seat pricing; DB and blob bills are separate |
| Scalability | High |
| Team familiarity | Medium — Postgres migration of a SQLite-shaped model; Hono runs but is not the native idiom |
| OSS deploy story | Weakest — "create three accounts, wire env vars" is a real adoption tax |

**Pros:** best-in-class DX for Next.js (which we don't use); Postgres is the safer choice if
the data model were to grow relational-complex.
**Cons:** no native DB/blob/queue primitives; loses the SQLite 1:1 port; the self-host story
still has to be built separately, so the adapter layer is needed anyway — at which point
Option A dominates.

### Option C: Supabase-centric (Postgres + RLS + Storage + Auth)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — one vendor covers DB/auth/storage; RLS becomes the tenancy mechanism |
| Cost | Moderate; self-host Supabase exists but is a heavy multi-container stack |
| Scalability | High |
| Team familiarity | Medium (Corey knows RLS from grc-generator); still a Postgres migration |
| OSS deploy story | Hosted: good. Self-host: poor — the Supabase stack is far heavier than one container |

**Pros:** RLS gives database-enforced tenant isolation (genuinely attractive for PHI);
integrated auth.
**Cons:** couples the project to one vendor's platform shape; self-hosting Supabase
contradicts "one container, low ops"; BFF-enforced tenancy + adapter tests achieve the
isolation goal with less lock-in.

### Option D: Stay VM-only (evolve v1 in place)

**Pros:** zero rearchitecture; proven.
**Cons:** fails two of the three v2 goals (hosted-cheap, easy OSS deploy); PocketBase's
admin-UI/binary model is awkward to multi-tenant; rejected as not answering the mandate.

## Trade-off Analysis

The decisive observations: (1) **the self-host target is non-negotiable**, so a portability
boundary must exist under every option — Options B/C pay their vendor costs *and* still need
the adapter layer; Option A gets the second target nearly free once the boundary exists.
(2) **Hono + SQLite continuity** makes Cloudflare the lowest-risk port of the existing,
working codebase. (3) The workload (family-scale tenants, read-heavy, documents) fits D1/R2
limits comfortably; the known edges (CPU-heavy OCR, D1 size caps) have in-platform escape
valves (Queues, DB-per-tenant). The main real cost of A is adapter discipline — mitigated by
contract tests in CI rather than convention.

## Consequences

- **Easier:** cheap hosted deployment; `docker run` self-hosting; testing (core logic runs
  in plain Node); credible "your data is portable" claim in the README; future third target
  (e.g. Deno Deploy, Bun) is another adapter set, not a rewrite.
- **Harder:** every new capability must be expressed as a port with ≥2 adapters (design tax
  on each feature); OCR/PDF extraction must be architected as queued jobs from day one;
  two-target CI matrix to keep green.
- **Revisit when:** a tenant's D1 database approaches platform size limits (move that tenant
  to libSQL/Turso or self-host via the same `DB` port); if Workers pricing/limits shift
  materially; if the community demands a Postgres adapter (the port makes it possible; not
  committed).

## Action Items

1. [ ] Scaffold monorepo with `packages/core` (ported), `packages/ports`, `packages/adapters-cloudflare`, `packages/adapters-node`, `apps/web`, `apps/api`
2. [ ] Drizzle schema (SQLite dialect) ported from v1 collections + tenancy columns
3. [ ] Adapter-conformance contract test suite; wire into CI for both targets
4. [ ] Prove the walking skeleton on both targets: login → create patient → upload document → snapshot renders
5. [ ] Document both deploy paths in `docs/DEPLOY.md` before any feature work beyond parity
