# RegPulse project context

## Document control

| Field | Value |
| --- | --- |
| Last updated | 2027-01-01 |
| Baseline commit | `560904b` |
| Active phase | Phase 3 — Repository and local development environment setup |
| Active task | Task 3.1 — Repository Hygiene, Scaffold & Read-Only Host Diagnostic |
| Status | IN PROGRESS |

## Summary

RegPulse is a self-hosted engine for detecting changes in regulatory guidance, vendor policies and API notices. A deterministic Python service compares clauses and identifies affected internal controls. n8n Community Edition schedules polls, pauses for human decisions, escalates overdue reviews and coordinates recovery. The BYO-n8n model pairs workflow templates with an independent core so operators retain their data and credentials. Development, testing and demonstration have an INR 0 ($0) budget.

## Milestones and commit history

[Verified Baseline] The five commit entries match the history of `main` at the baseline. The README records the original bootstrap phase. This overview tracks the current task.

| Phase | Task | Milestone | Commit or status |
| --- | --- | --- | --- |
| 0 | 0.1 | Project discovery and selection | RegPulse selected |
| 0 | 0.2 | Repository setup | `d11ce9c` Initialize RegPulse repository with starter README and gitignore |
| 1 | 1.1 | Product Requirements Document | `c8c7586` Add the RegPulse product requirements document |
| 1 | 1.2 | Project context overview | `46b67d9` Add the RegPulse project context overview and phase roadmap |
| 2 | 2.1 | Architecture Decision Records & Zero-Cost Technology Stack | `a98b798` Add architecture decision records and zero-cost technology stack |
| 2 | 2.2 | System Architecture & Mermaid Diagrams | `560904b` Document RegPulse system architecture and recovery flows |
| 3 | 3.1 | Repository Hygiene, Scaffold & Read-Only Host Diagnostic | PENDING MANUAL COMMIT |

## Repository document index

| Path | State | Purpose |
| --- | --- | --- |
| [README.md](../README.md) | Tracked | Product introduction and bootstrap status |
| [.gitignore](../.gitignore) | Tracked | Environment, dependency, build and runtime exclusions |
| [.gitattributes](../.gitattributes) | Pending manual commit | Text line endings and binary file handling |
| [.env.example](../.env.example) | Pending manual commit | Local configuration defaults and empty secret fields |
| [docs/PRD.md](PRD.md) | Tracked | Product requirements, scope and release gates |
| [docs/PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Tracked | Current project overview and roadmap |
| [docs/DECISIONS.md](DECISIONS.md) | Tracked | Architecture decisions and rationale |
| [docs/TECH_STACK.md](TECH_STACK.md) | Tracked | Zero-cost audit and runtime compatibility |
| [docs/ARCHITECTURE.md](ARCHITECTURE.md) | Tracked | Component boundaries and execution flows |
| `backend/` | Pending manual commit | FastAPI core and domain modules |
| `frontend/` | Pending manual commit | React operations console |
| `n8n/workflows/` | Pending manual commit | Credential-free workflow exports |
| `fixtures/` | Pending manual commit | Synthetic inputs for isolated transport |
| `scripts/` | Pending manual commit | Operator checks and snapshot export |
| `infra/` | Pending manual commit | Local deployment configuration |

### Planned files

[Target] These documents are planned.

| Path | Intended coverage |
| --- | --- |
| `docs/ROADMAP.md` | Phase names, dependencies and approval gates |
| `docs/PROGRESS.md` | Task status and evidence |
| `docs/DATABASE.md` | Data model, migrations and constraints |
| `docs/API_SPEC.md` | Endpoints, authorization and errors |
| `docs/N8N_WORKFLOWS.md` | Triggers, waits, retries and replay |
| `docs/SECURITY.md` | Threats, controls and trust boundaries |
| `docs/TESTING.md` | Fixtures, acceptance cases and benchmarks |
| `docs/DEPLOYMENT.md` | Local installation, recovery and static demos |
| `docs/COST_TRACKER.md` | Dependency terms and incremental spend |
| `docs/KNOWN_ISSUES.md` | Reproduction steps and workarounds |
| `docs/CHANGELOG.md` | Release changes |

## PRD snapshot

[Verified Baseline] The PRD is version `1.0.0-draft` with 22 sections. Its requirements and benchmarks describe proposed behavior. The [evidence legend](PRD.md#section-1) defines the status tags.

| Category | Count | Range | PRD |
| --- | ---: | --- | --- |
| Use cases | 6 | UC-01–UC-06 | [§11](PRD.md#section-11) |
| Functional requirements | 20 | FR-01–FR-20 | [§12](PRD.md#section-12) |
| Non-functional requirements | 12 | NFR-01–NFR-12 | [§13](PRD.md#section-13) |
| MVP acceptance gates | 12 | AC-01–AC-12 | [§19](PRD.md#section-19) |
| Risks | 10 | RSK-01–RSK-10 | [§20](PRD.md#section-20) |

### Core pipeline

[Target] The [proposed solution](PRD.md#section-5) assigns orchestration to n8n and persistent business state to PostgreSQL.

1. n8n triggers scheduled or manual checks. FastAPI validates the source and fetches bounded content.
2. A SHA-256 digest skips identical bytes. Normalization strips configured noise and a canonical clause digest suppresses cosmetic edits.
3. Structural comparison identifies additions, modifications, removals and moves. The control graph maps both versions to owners.
4. Change magnitude and control criticality determine severity. Material findings enter the review inbox.
5. n8n waits for the signed decision. Separate executions handle reminders, escalation, deferrals and dead-letter recovery.
6. The console displays the evidence chain, decisions and exportable records.

### Design invariants

- Compare against the latest valid active snapshot. Preserve the baseline on failure.
- Reuse content by source and hash. Use predecessor identity to distinguish a genuine A → B → A reversion from a retry.
- Keep n8n Wait URLs private. The backend verifies signed callbacks, reviewer authority, expiry and single-use nonces.
- Isolate synthetic transport from public fetches. Apply network restrictions to every production redirect and replay.
- Verify the SHA-256 chain against an independent checkpoint to detect tail truncation or a privileged rewrite.
- Require zero AI calls for the core pipeline. Optional summaries use verified spans, verbatim quote checks and no state mutation.

### Branding and UI timing

[Target] Use a calm, utilitarian console with graphite `#0d0e11`, raised surfaces `#151518` and amber `#e09f3e` or `#D4A017`. Use high-contrast monospace for hashes, clause IDs and diffs. Consider a light reading and print theme. Avoid blue-purple gradients and sparkle icons.

[Verified Baseline] [PRD section 2, line 56](PRD.md#L56) assigns UI direction to Phase 10. The roadmap places the console in Phase 9. Reconcile the reference when drafting `docs/ROADMAP.md`.

### Scope boundaries

[Target] The [scope definition](PRD.md#section-17) sets the following release boundaries.

- **First slice** — One synthetic HTML source, a mapped retention change, both hash gates, a signed decision, Wait resumption and a ledger receipt.
- **MVP** — FR-01 through FR-18 and FR-20. Cover five formats, watchlists, control mappings, previews, roles, review, escalation, recovery, verification, JSON and CSV exports, responsive inbox, fixtures, benchmarks, runbook and static snapshot generation.
- **Post-MVP** — FR-19 summaries, multilingual comparison, semantic fallback, Slack, Discord and email connectors, optional browser plugin, signed PDF dossiers, enterprise isolation, rule marketplace and third-party inbound signatures.
- **Excluded** — Legal advice, compliance guarantees, autonomous ticket closure or contract acceptance, access-control evasion, multi-tenant resale of n8n Community Edition, mandatory paid services, required real PII or PHI and native mobile apps.

## Phase roadmap

[Verified Baseline] The canonical roadmap covers Phases 0 through 18.

| Phase | Name | Current status |
| --- | --- | --- |
| 0 | Project research and validation | APPROVED |
| 1 | Requirements and technical specifications | APPROVED |
| 2 | System architecture and technology selection | APPROVED |
| 3 | Repository and local development environment setup | IN PROGRESS |
| 4 | Database design and implementation | NOT STARTED |
| 5 | Authentication, authorization, and security foundations | NOT STARTED |
| 6 | n8n infrastructure setup | NOT STARTED |
| 7 | Core n8n workflow implementation | NOT STARTED |
| 8 | Backend and API implementation | NOT STARTED |
| 9 | Frontend implementation | NOT STARTED |
| 10 | Advanced automation and AI capabilities | NOT STARTED |
| 11 | External integrations | NOT STARTED |
| 12 | End-to-end integration | NOT STARTED |
| 13 | Testing and quality assurance | NOT STARTED |
| 14 | Security and privacy auditing | NOT STARTED |
| 15 | Performance optimization | NOT STARTED |
| 16 | Zero-cost deployment | NOT STARTED |
| 17 | Documentation and portfolio preparation | NOT STARTED |
| 18 | Maintenance and future scalability | NOT STARTED |

## Hardware, budget and hosting

[Verified Baseline] The [technical constraints](PRD.md#section-18) apply to all development and demos.

- Windows 11, Intel Core i5-8300H, 8 GB RAM and NVIDIA GTX 1050 Ti with 4 GB VRAM.
- INR 0 ($0) incremental spend. Exclude paid APIs, mandatory cards, trials and overage exposure.
- Keep heavy models and headless Chromium outside the core path.
- Use n8n Community Edition under the source-available Sustainable Use License, outside OSI open source. Keep deployment self-hosted and avoid resale or white-label hosting.
- Phase 0 selected n8n 3.7.9, PostgreSQL 17 or 18, Python 3.12+, FastAPI and a static React, Vite and TypeScript bundle. [Verify Live] Confirm the build and database compatibility before pinning versions.
- **Strategy A** — Run locally during operator uptime. Sleep interrupts polling. [Verify Live] Review Quick Tunnel access before supervised synthetic demos.
- **Strategy B** — Export a read-only synthetic snapshot. [Verify Live] Check Cloudflare Pages Free eligibility before optional publication.
- **Strategy C** — Future paid VPS migration outside the current budget.

[Estimate] The [feasibility analysis](PRD.md#section-21) budgets 89–128 hours at 10–14 hours per week. At roughly 12 hours per week the first slice takes 4–5 weeks and the full effort 8–11 weeks.

## Open questions carried forward from Phase 2

[Verify Live] The architecture decisions carry forward the **8 open questions** from [PRD section 22](PRD.md#section-22).

1. Which Windows runtime fits memory and licensing constraints? Compare native execution, Podman and Docker Desktop at idle and during a poll.
2. Is n8n 3.7.9 available under the reviewed terms? Confirm PostgreSQL 17/18 compatibility, Wait authentication, persistence, pruning and template imports.
3. Which license covers the core and templates? Evaluate MIT, Apache-2.0 and AGPL-3.0 alongside redistribution, consulting and branding rules.
4. Is RegPulse available for the intended trademark classes, domain and repository name?
5. Which DPDP, EU guidance, vendor and release feeds permit polling, storage and excerpts? Record URLs, selectors, terms, robots policies and cooldowns.
6. Who owns retention, checkpoint custody, canonical JSON, reviewer assignment and deferral limits? Validate severity and SLA defaults.
7. Can an optional provider meet privacy, retention, quota, regional and no-card requirements? Keep the adapter disabled pending review.
8. Do Cloudflare Pages Free and Quick Tunnel permit the proposed demo? Verify limits, public artifact review and access controls.

## Pending decisions and blockers

[Target] Four [architecture decisions](DECISIONS.md) remain Proposed pending human sign-off. ADR-003 recommends native Windows first, ADR-004 PostgreSQL 17 subject to compatibility, ADR-006 plain CSS custom properties and ADR-011 Apache-2.0 for original work. Runtime confirmation also requires the Phase 3 memory check.

[Target] Canonical JCS audit-ledger test vectors are deferred to Phase 4 for `docs/DATABASE.md` under ADR-009.
