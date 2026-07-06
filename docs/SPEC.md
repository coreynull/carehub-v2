# CareHub v2 — Implementation Spec (v2.0-draft)

*Successor to CareHub v1 (`coreynull/carehub`, live at carehub.nullfamily.us). v1 is frozen as
maintenance-only; v2 is a new repo with a ported domain core. Platform decision: see
`docs/adr/ADR-0001-platform.md` (accepted). Working name "CareHub" is provisional pending a
trademark/collision check (§16). Drafted 2026-07-06 from the approved recommendation set;
open items are in §16, not silently decided.*

---

## 1. Problem & goal

Managing medical information for yourself or a dependent is fragmented across proprietary
doctor, hospital, and SNF portals that share nothing with each other — and the family members
jointly responsible for that person have no shared, current, trustworthy picture. At every
care transition the family manually re-assembles the record. (Evidence: three years of
operating v1 for one patient across a PCP clinic, hospital, and SNF; the manual 3-source
medication reconciliation that preceded it; recurring intake errors caught only by family
review — e.g. a 70× dose transcription error.)

**Goal:** an open-source, self-hostable *or* cheaply-hostable caregiver coordination record:
one curated, portable, offline-capable picture of a person's care that a family co-maintains —
fed by portal APIs where they exist, by document ingestion where they don't, and always
gated by human review.

## 2. Who it is for

- **Primary:** adult-child / spousal / self caregivers coordinating care for a dependent
  (or themselves) across ≥2 unconnected providers; small trusted family groups (2–6 people).
- **Secondary:** a read-only **viewer** role for clinicians or extended family.
- **Operators:** (a) self-hosters (single Docker container); (b) anyone deploying the hosted
  target (Cloudflare) for their own family; (c) potentially a community/hosted instance later.
- **Not for:** providers/facilities as users; billing; telehealth; the general "quantified
  self" market.

## 3. Positioning & prior art (why this and not Fasten/Mere)

Fasten Health and Mere Medical already do open-source *portal aggregation*. CareHub v2 does
not compete on connector count. Its differentiation is the **curated caregiver layer**:
human-reviewed companion record, Care Snapshot ("show any clinician in <30s"), medication
reconciliation, multi-caregiver roles + audit, and first-class ingestion of the paper/PDF/fax
world (SNFs) that aggregators handle poorly. Portal sync is *one connector among several*,
and integrating with an aggregator (e.g. Fasten Connect) is an explicit connector option,
not a rival to out-build.

## 4. Success criteria

1. **Snapshot:** any caregiver, any phone, <30s, offline-capable, opens an accurate Care
   Snapshot. (Carries over from v1 — it remains the anchor.)
2. **Deploy:** a stranger gets a working instance from the README in <30 min on either
   target (`wrangler deploy` or `docker run`), verified in CI by scripted deploy tests.
3. **Sync:** a caregiver connects one Epic-based portal via SMART standalone launch and sees
   staged medication/appointment candidates within one sync cycle — nothing auto-applied.
4. **Ingest:** an uploaded discharge PDF/photo/spreadsheet becomes searchable text and
   produces staged candidates through the same review pipeline.
5. **Tenancy:** two families on one instance can never see each other's data — enforced
   server-side on every query and proven by adversarial tests.
6. **AI is optional:** the app is fully functional at AI Tier 0; no medical data leaves the
   instance unless an operator/caregiver explicitly enables a higher tier.
7. **Portability:** both official targets pass the same conformance suite on every commit;
   export produces a complete, documented archive (data + files).
8. **v1 parity + migration:** the founding family's v1 instance migrates via a scripted
   PocketBase-export → v2 import with verified record/file counts.

## 5. Scope

**In (v2.0):** everything v1 has (Main/demographics, Care Snapshot, Appointments, Medications,
Diagnoses, Allergies, Immunizations, Documents, registry-driven extensibility, offline PWA,
extract→review→apply) **plus** multi-tenancy (families, invites, roles), the connector
framework with the SMART-on-FHIR connector (Epic sandbox first), provenance on every record,
CSV/XLSX ingestion, tiered AI, dual deploy targets, export.

**Out (v2.0):** provider-facing anything; billing/claims workflows; push-notification
infrastructure (device-calendar offload carries over); live device/vitals feeds; a hosted
multi-family SaaS run by the project (architecture allows it; operating it is a separate
decision); non-US portal ecosystems; FHIR *write-back* to providers.

## 6. Architecture

Per **ADR-0001**: application core behind ports-and-adapters; two co-equal targets.

```
            PWA (React/Vite/TS, offline-first, write outbox)
                             │  (only ever talks to the API)
            ┌────────────────▼─────────────────┐
            │        API / BFF  (Hono, TS)      │  holds ALL secrets
            │  authn (AuthProvider port)        │  tenancy gate on EVERY query
            │  role gate · audit · CRUD proxy   │  connector orchestration
            │  ingest · review pipeline · AI    │  (Tier gates, context contracts)
            └──┬──────┬──────┬──────┬──────┬───┘
               │DB    │Blob  │Queue │Auth  │AI        ← ports (interfaces)
   Cloudflare: D1     R2     Queues WorkOS  tiered    ← adapters, target 1
   Self-host:  SQLite fs/S3  node-cron WorkOS/alt  tiered ← adapters, target 2
```

- **`packages/core`** (ported from v1): Zod schemas, EntityConfig registry, snapshot
  composer, extraction/schedule/match logic. Pure TS; no port may leak into it.
- **Registry contract carries over:** a new record type = one EntityConfig + one migration.
- **Search:** SQLite FTS5 on both targets (D1 supports FTS5).
- **Heavy work (OCR, PDF parse, sync runs) is queued**, never in-request — Workers CPU
  limits make this structural, not stylistic (ADR-0001).

## 7. Tenancy & identity

- **Family** (tenant) → **Patients** (≥1) → records. **Members** belong to a family with a
  role: `caregiver` (read/write) or `viewer` (read-only). Invites are email-based,
  role-scoped, expiring, and auditable.
- Every table carries `family_id`; every API query is tenant-scoped server-side from the
  validated session — never from client input (v1 invariant, generalized).
- **Isolation strategy:** logical (`family_id` + mandatory scoped query helpers) in v2.0;
  the `DB` port keeps database-per-tenant available as a scaling/paranoia upgrade path
  (ADR-0001 "revisit when").
- **Auth:** WorkOS AuthKit as default `AuthProvider` adapter (free tier is OSS-friendly);
  the port exists so self-hosters aren't bound to it. Sealed httpOnly sessions; MFA
  supported. **Assumption to validate in Phase A:** AuthKit multi-tenant org mapping fits
  the family model without per-family config.
- **Audit:** append-only, per-family, on every write: actor, action, entity, before/after,
  source (human | connector | import), timestamp.

## 8. Data model: curated entities + provenance (decided — not FHIR-native)

- The **curated Zod entity model is the system of record** — caregiver-shaped, not
  provider-shaped. Full FHIR-native storage was considered and rejected (complexity and UX
  cost; see session analysis 2026-07-06).
- New alongside it:
  - **`raw_resources`** — verbatim payloads from connectors (FHIR JSON, parsed CSV rows),
    keyed by connector + source id; retained for re-mapping and dispute resolution.
  - **`staged_candidates`** — the *single* review queue. Every non-human source (FHIR sync,
    PDF extraction, CSV import) emits candidates: proposed entity, field values, source
    quote/reference, confidence, dedup match against existing records (computed locally).
  - **Provenance columns on every applied record:** source type, connector id, raw_resource
    ref, applied-by (human actor), applied-at.
- **Invariant (carried from v1, now project-defining): nothing writes to the record without
  a human applying it.** Sync does not auto-update the Medications page; it stages a
  candidate, the page shows a review badge, a caregiver applies/dismisses. This is the
  answer to "when new data is ingested the app must update the relevant pages" — pages
  update *through* review, preserving trust in the curated record.

## 9. Connector framework

```ts
interface Connector {
  id: string;                      // "smart-fhir", "doc-ingest", "csv-import", "fasten-connect"
  discover?(query): SourceEndpoint[];        // e.g. Epic endpoint directory search
  authorize?(ctx): AuthorizationFlow;        // e.g. SMART standalone launch (PKCE)
  sync(ctx): AsyncIterable<StagedCandidate>; // always emits candidates, never writes
}
```

- **`smart-fhir`** (v2.0, Epic sandbox first — reuse the `epic-fhir` skill's auth/resource
  mappings): standalone patient launch; patient- or proxy-authorized; scheduled re-sync via
  Queue/cron; token refresh handled per endpoint. **Known variance:** proxy access to a
  dependent's record differs by health system — surfaced in UI as a per-connection
  capability, not assumed.
- **`doc-ingest`** (port of v1): PDF/photo/Word/CSV/XLSX upload → queued text extraction/OCR
  → FTS5 index → optional structured extraction to candidates.
- **`fasten-connect` / aggregator** (post-2.0, interface reserved): for users who want
  connection breadth without per-vendor registration.
- **The client-ID problem (open, must be documented in README from day one):** production
  SMART client IDs are registered per vendor per app (Epic review ≈ 2–4 months). Options:
  each self-hoster registers their own (documented walkthrough) vs. project-shared client
  IDs (Mere's model — carries stewardship obligations). **Decision deferred to §16;
  sandbox-only until resolved.**

## 10. AI: tiered capability, minimization by design

Per-family setting; hosted operators can cap the maximum tier instance-wide.

| Tier | What runs | Egress |
|---|---|---|
| **0 — Off (default)** | Nothing. App fully functional. | None |
| **1 — Rules, no LLM** | RxNorm normalization + openFDA interaction data for deterministic drug-interaction checks | Drug names/codes only, to public NIH/FDA endpoints |
| **2 — BYO endpoint** | Ask/extraction against the family's own key or local inference (e.g. Ollama) | To the endpoint *they* chose |
| **3 — Hosted, minimized** | Ask + extraction via project-configured provider (Anthropic), zero-retention | Per **context contract** only |

- **Context contracts:** every AI feature declares, in code and in docs, exactly which
  fields it may transmit (interaction check = active med list + candidate drug, no
  identifiers; extraction = one document's text + title/date/facility; Ask = question +
  retrieved snippets). Contracts are unit-tested: the egress payload builder is a pure
  function whose output is asserted to contain no fields outside the contract.
- A redaction pass strips direct identifiers before Tier-3 egress. **We do not claim
  "anonymized"** — a med list plus rare conditions can be re-identifying; the claim is
  *minimized + no direct identifiers + zero-retention*.
- All AI answers carry citations and the not-medical-advice disclaimer; Ask remains
  read-only; extraction remains stage-only.

## 11. Security & privacy posture

Carried invariants: all secrets server-side; browser talks only to the API; every write
tenant-scoped and audited; no third-party analytics/telemetry; repo PHI-free.

New for v2:
- **Tenancy isolation is the top new risk.** Adversarial cross-tenant tests (user A probing
  family B's ids) are part of the standard suite; security-relevant code (auth, tenancy
  gate, connectors, egress, storage) gets an adversarial-subagent review before merge —
  never self-certified (v1 working agreement, now project policy).
- **Connector tokens** (SMART refresh tokens) are secrets of the highest class: encrypted
  at rest via the platform's secret mechanism per adapter; never logged; revocable in UI.
- **Compliance framing (not legal advice, reviewed wording pending §16):** a family
  instance is not a HIPAA-covered entity. Operators offering it to *others* likely fall
  under the **FTC Health Breach Notification Rule** as PHR vendors — SECURITY.md will say
  so plainly and describe the export/breach-notification duties that follow.
- **E2EE considered, rejected for v2.0:** client-side encryption would defeat server-side
  search, sync mapping, and review tooling; the threat model (§SECURITY.md) states hosted
  operators can technically read data, and self-hosting is the mitigation for those who
  can't accept that.
- **Backups/export:** scheduled encrypted export archives (data + files) per target
  (R2-to-R2 with lifecycle vs. filesystem); restore-verify scripted, as in v1.

## 12. Offline / PWA

v1's strategy carries over: Workbox precache (shell + snapshot), stale-while-revalidate
data, IndexedDB write outbox with replay, last-write-wins + full audit history as the
conflict story. A CRDT/sync-engine approach was considered and rejected for v2.0 —
family-scale concurrency doesn't justify the complexity; the outbox is proven in production.
Cached snapshot remains viewable with an expired session; re-auth required to sync writes.

## 13. Tech stack (locked by ADR-0001 unless noted)

| Layer | Choice |
|---|---|
| Client | React + Vite + TS + Tailwind, Workbox PWA, Dexie (IndexedDB) — ported |
| API | Hono (TS) on Workers *and* Node — ported and re-homed |
| ORM/schema | Drizzle, SQLite dialect, migrations-as-code |
| Ports | DB · Blob · Queue · Auth · AI · Search (contract-tested) |
| Targets | Cloudflare (D1/R2/Queues/cron) · single Docker container (SQLite/fs/node-cron) |
| Repo | pnpm workspaces monorepo; `packages/{core,ports,adapters-*}`, `apps/{web,api}` |
| Tests | Vitest (unit + adapter conformance), Playwright (PWA/e2e), adversarial tenancy suite |
| License | **AGPL-3.0 (default per recommendation)** — final call gated in §16 before first public release |

## 14. Build plan

**Phase A — Port & walking skeleton.** Monorepo scaffold; port `packages/core` (tests
green untouched); Drizzle schema = v1 collections + `family_id` + provenance; ports +
both adapter sets; auth + tenancy gate; registry-driven CRUD; conformance suite in CI on
both targets. *Exit:* login → create family/patient → CRUD meds → snapshot renders,
offline, on both targets. **Success criterion 2 verified here, before features.**

**Phase B — Ingestion parity + review pipeline.** Port doc-ingest as queued jobs;
`staged_candidates` + unified review UI; CSV/XLSX import. *Exit:* success criterion 4.

**Phase C — SMART connector.** Epic sandbox: standalone launch, token lifecycle, resource
mapping → candidates; scheduled re-sync; per-connection capability UI. *Exit:* success
criterion 3 against the Epic sandbox.

**Phase D — Tenancy hardening + sharing.** Invites, viewer role, per-family audit UI,
adversarial cross-tenant suite, adversarial review of auth/tenancy/connector code.
*Exit:* success criterion 5.

**Phase E — AI tiers.** Tier 1 rules; Tier 2/3 with context contracts + contract tests;
per-family settings. *Exit:* success criterion 6.

**Phase F — Migration + release readiness.** v1 export→import script (counts verified);
docs (DEPLOY, SECURITY, CONTRIBUTING, connector registration walkthrough); license file;
history-clean public release. *Exit:* success criteria 7, 8.

## 15. Verification plan

Every success criterion maps to an automated or scripted check (v1 discipline): conformance
suite both targets per commit; scripted deploy test per target; adversarial tenancy suite;
context-contract unit tests on every AI egress builder; seeded-document Ask test (known Q →
cited answer; out-of-corpus → fallback); migration count verification; restore-verify.
Security-relevant merges require the adversarial-subagent review recorded in the PR.

## 16. Open questions (owners, not guesses)

| # | Question | Owner / gate |
|---|---|---|
| 1 | Project name — "CareHub" collision/trademark check; rename before public release? | Corey, before repo goes public |
| 2 | License final call (AGPL-3.0 default vs Apache-2/MIT) | Corey, before first release |
| 3 | SMART client-ID distribution: per-self-hoster registration docs vs project-shared IDs | Corey, before Phase C exits sandbox |
| 4 | WorkOS AuthKit fit for family-tenant mapping (validate Phase A); fallback provider if not | Build, Phase A |
| 5 | FTC HBNR / disclaimer wording in SECURITY.md — get a real legal read? | Corey, before public release |
| 6 | Hosted community instance: ever operated by the project? | Corey, post-2.0 |
| 7 | D1 tenant-size threshold that triggers DB-per-tenant | Build, revisit per ADR-0001 |

## 17. Decisions log

**2026-07-06 (Corey — "GO with all recommendations"):** new repo + ported core (v1 frozen
maintenance-only) · Cloudflare-first + ports/adapters + Docker co-target (ADR-0001) ·
curated entities + FHIR staging/provenance, not FHIR-native · direct SMART connectors with
registration burden documented, aggregator optional · human-review-before-apply retained as
the project-defining invariant · outbox+LWW sync retained · AI as tiers 0–3 with context
contracts · AGPL-3.0 as working default (final call open, §16).
