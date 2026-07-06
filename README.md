# CareHub v2 *(working name — see SPEC §16)*

Open-source caregiver coordination record: one curated, offline-capable picture of a
person's medical care that a family co-maintains — fed by portal APIs (SMART on FHIR)
where they exist, by document ingestion (PDF/photo/Word/CSV) where they don't, and
**always gated by human review**. Not the official medical record; a family-maintained
companion that always says so.

**Status: pre-alpha — spec and platform decision stage.** Nothing runnable yet.

- `docs/SPEC.md` — product + architecture source of truth (v2.0-draft)
- `docs/adr/ADR-0001-platform.md` — hosting/portability decision (accepted)

## Why not just Fasten Health or Mere Medical?

Those excellent projects aggregate portals. CareHub is the *curated caregiver layer*:
a human-reviewed record, a Care Snapshot you can show any clinician in under 30 seconds,
medication reconciliation, multi-caregiver roles with an audit trail, and first-class
ingestion of the paper/fax world (SNFs) that APIs don't reach. Portal sync is one
connector here, not the product.

## Design commitments

1. **Nothing writes to the record without a human applying it** — sync and extraction
   stage candidates; a caregiver reviews each one.
2. **Two co-equal deploy targets** — Cloudflare (`wrangler deploy`, ~$0 family-scale) and
   a single Docker container (self-host). Same code, contract-tested adapters.
3. **AI is optional and tiered** — fully functional with AI off; deterministic rules
   (RxNorm/openFDA) before any LLM; strict per-feature context contracts when enabled.
4. **Your data is portable** — SQLite everywhere, complete documented export.

## License

AGPL-3.0 (working default; final before first release — SPEC §16).

## Lineage

Successor to a private, single-family production system (2023–2026) that this design
generalizes. That instance becomes v2's first migrated user.
