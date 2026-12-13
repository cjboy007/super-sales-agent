# Changelog

All notable changes to Super Sales Agent (SSA) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-07-06

First public open-source release under Apache-2.0.

### Added

- Inbox processing pipeline: read-only mailbox scanning with per-message intent classification (inquiry / order progress / exception / general) and automatic archiving into per-customer activity timelines.
- Customer dossiers: one timeline per customer aggregating email history, past quotations, order records and sales memory, used as context for drafting and analysis.
- Reply drafting with a server-side approval gate and recipient verification; nothing reaches a real customer without human confirmation.
- Quotation drafting: line items generated from product cost, price memory and customer context, with margin reference, stated assumptions and a list of missing information.
- Prospecting: ICP fit scoring, outreach angle suggestions and next-step recommendations; all outreach requests are queued for approval instead of being sent.
- Order tracking: payment, shipment, after-sales and exception signals aggregated from customer activity into recommended next actions.
- Human-in-the-loop policy: every real-world action requires human review, a recorded approval decision, an explicit `SSA_ENABLE_REAL_*` switch, success/failure logging and workspace permission checks. All switches ship disabled, so a fresh clone is a safe local sandbox.
- Local-first assistant router and an optional hosted trial path; the app runs on synthetic demo data plus a mock LLM out of the box and needs only an API key to talk to a real model.
- SQLite-backed task queue and a company-scoped runtime manifest, so runtime state lives outside the repository.
- Runtime boundary guardrails: `scripts/check-repo-boundary.sh` keeps mailbox scans, generated documents, logs and local experiments under `~/.ssa`.
- Battle Station operator cockpit frontend (Next.js) with task progress, operations status indicator and growth navigation.

### Changed

- Repository boundary and storage layout reworked so SSA runs standalone, without OpenClaw, Hermes, Codex or any other agent framework as a runtime dependency.
- README rewritten around the approval-gate model, the default safety boundary and the runtime boundary.
- Test suite cleaned up: all reported TypeScript errors in test files resolved.

### Security

- Pre-release scrub of personally identifiable information, credentials and internal audit documents.
- `SECRETS.md` folded into `SECURITY.md`; the project ships an issue template for bug reports and feature requests.

[0.1.0]: https://github.com/cjboy007/super-sales-agent/releases/tag/v0.1.0
