# Changelog

## [0.1] — 2026-05-29

### Added

- Initial schema with 12-state lifecycle (incl. `executive-order-signed`, `memorandum-issued`, `regulation-proposed`, `rescinded` for EO susceptibility) + 11-vehicle taxonomy (federal EO / OMB memo / agency policy / statute / CFR / OSTP blueprint / state EO / statute / agency policy / local ordinance / mayoral action plan).
- 12-decision covered_decisions taxonomy + 9-actor covered_actors + 17-doctrine obligation_kinds (incl. federal-ai-use-case-inventory-publication-required + agency-ai-officer-designation-required + safety-vs-rights-impacting-minimum-practices + ai-procurement-contract-clause-required + waiver-process-documented).
- Jurisdiction supports federal (`US`), state (`US-XX`), local (`US-XX-CITY`).
- Conditional schema requirements (effective_date / sunset_date / supersedes_event_id).
- Node verifier — schema (exit 1) / state-machine (exit 2) / supersedes-reference (exit 3) gates.
- Seed: US (OMB M-24-10 effective), US (EO 14110 rescinded by EO 14179 Jan 2025), US-CT (Public Act 23-16 — first state AI policy officer law), US-NY-NYC (AI Mayoral Action Plan 2023).
- Multi-instrument-per-jurisdiction convention documented: OMB M-24-10 remains effective even after EO 14110 rescission because they live in separate lifecycle streams.
- CI workflow.

### Not yet

- Federal EO 14179 (Jan 2025) full coverage + agency-level rescissions traced.
- More state coverage (CA AB 2930, IL HB 3773 state-agency-AI provisions, MA, NJ).
- Local coverage (San Jose AI policy, Boston AI policy, Seattle AI policy).
- NIST AI RMF GenAI Profile (2024) entry.
- Tribal + territorial coverage.
