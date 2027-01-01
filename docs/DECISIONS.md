# RegPulse architecture decision records

## Document control

Version `1.0.0-draft` · 2027-01-01 · Baseline `46b67d9` · Phase 2, Task 2.1

[Verified Baseline] Accepted records carry forward the [PRD](PRD.md) and Phase 2 design constraints. Proposed records require owner approval. Superseded records point to replacements. Deprecated records no longer guide new work.

[Target] Context, options, rationale and consequences describe design intent, including future checks. Acceptance establishes direction only. [Assumption] identifies a hypothesis to validate. [Estimate] marks planning allowances. [Verify Live] flags external facts or decisions still open. See the [technology audit](TECH_STACK.md) for eligibility and fallback paths.

## ADR summary index

| ID | Title | Status | Scope | Revisit trigger |
| --- | --- | --- | --- | --- |
| [ADR-001](#adr-001) | Product positioning and n8n Sustainable Use License | Accepted | Distribution | Customer hosting or bundling |
| [ADR-002](#adr-002) | Modular monolith and n8n orchestration | Accepted | Ownership | Sustained contention or independent scaling needs |
| [ADR-003](#adr-003) | Local execution on 8 GB Windows 11 | Proposed | Runtime | Phase 3 memory spike or licensing change |
| [ADR-004](#adr-004) | Database engine and major version | Proposed | Persistence | Support window shifts or failed recovery drill |
| [ADR-005](#adr-005) | Backend framework and lightweight parsing | Accepted | Core | Parser fidelity or latency misses |
| [ADR-006](#adr-006) | Frontend console and styling | Proposed | Console | Repeated styling defects or accessibility gaps |
| [ADR-007](#adr-007) | Private Wait URLs and signed review actions | Accepted | Authorization | Wait authentication or replay semantics change |
| [ADR-008](#adr-008) | Reversion-safe deduplication and fixture isolation | Accepted | Observations | Profile change or missed reversion |
| [ADR-009](#adr-009) | Tamper-evident SHA-256 ledger and checkpoints | Accepted | Evidence | Canonicalization changes or custody failure |
| [ADR-010](#adr-010) | Deterministic core and isolated SummarizerAdapter | Accepted | FR-19 | Approved post-MVP privacy review |
| [ADR-011](#adr-011) | RegPulse code and workflow template license | Proposed | Original work | Owner selection or distribution change |
| [ADR-012](#adr-012) | Zero-cost deployment strategies | Accepted | Hosting | Continuous uptime becomes necessary |

<a id="adr-001"></a>
## ADR-001 — Product positioning and n8n Sustainable Use License

**Status** Accepted · **Date** 2027-01-01

**Context** — PRD §18 limits operation to a single organization.

**Options considered** — Sell hosted workflows, bundle n8n, or distribute original templates and a separate engine.

**Decision** — Use self-hosted BYO-n8n Community Edition (CE). Clients install and control their instance and credentials. Limit consulting to their internal workflows. Treat the Sustainable Use License as source-available, outside OSI open source.

**Rationale** — This keeps the engine independently usable and limits distribution to work we own.

**Consequences**

- Positive — Clients retain operational control.
- Negative — Each installation needs support.
- Tradeoffs — Exclude multi-tenant resale, white-labeling and paid hosting of customer workflows or credentials. Require licensing review and appropriate written Embed/Enterprise rights before expansion.

**[Verify Live] items** — Review the [license](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) at the selected tag and confirm consulting terms. Check optional free Registered Community Edition features (Folders, Debug in editor, Custom execution data). Require none.

**Revisit trigger** — Customer hosting or bundling.

<a id="adr-002"></a>
## ADR-002 — Modular monolith and n8n orchestration

**Status** Accepted · **Date** 2027-01-01

**Context** — PRD §5 requires readable evidence even during orchestration outages.

**Options considered** — An all-workflow implementation, microservices with Kafka and Kubernetes, or one modular API plus n8n.

**Decision** — One Python FastAPI service owns bounded SSRF-safe fetches, CPU work, parsing, clause diffs, control graph, scoring, cryptography and ledger. Commit business changes, evidence and pending deliveries together in PostgreSQL. n8n isolates workflow credentials and owns triggers, routing, retries, Wait pauses for human review, separate SLA sweeps, escalation and dead-letter queue (DLQ) recovery.

**Rationale** — One transaction boundary avoids distributed commits. A second scheduler would compete for claims. Extra infrastructure consumes scarce memory.

**Consequences**

- Positive — The API can serve evidence during downtime.
- Negative — Delivery stalls when n8n stops.
- Tradeoffs — On restart reclaim expired leases and reconcile within two sweeps. Honor cooldowns and longer Retry-After delays over 1/5/15-minute retries. Exhaustion requires authorized manual replay.

**[Verify Live] items** — Check persistence, pruning and credential-free template reimport on the chosen release. Validate restart during receipt delivery (AC-05).

**Revisit trigger** — Sustained contention or independent scaling needs.

<a id="adr-003"></a>
## ADR-003 — Local execution on 8 GB Windows 11

**Status** Proposed · **Date** 2027-01-01

**Context** — NFR-01 reserves 1 GiB of available host memory on the i5-8300H laptop.

**Options considered** — A. Native Python venv, Node.js/npm n8n and Windows PostgreSQL service avoid VM overhead. B. Podman offers an OSI open-source, rootless, daemonless Linux engine but uses a VM on Windows. C. Docker Desktop adds proprietary terms and a WSL2 VM, memory-capped via `.wslconfig`. [Estimate] Allow 1–2 GiB extra for either WSL2 path pending measurement.

**Recommended default** — Start native for development. Also supply portable `Dockerfile` and `compose.yaml` definitions compatible with Podman and Docker Desktop in later setup work (NFR-10).

**Rationale** — Native services leave the largest planning allowance for Windows and the editor.

**Consequences**

- Positive — No guest OS on the daily path.
- Negative — Maintain two startup paths.
- Tradeoffs — Use containers for rebuild checks when headroom allows. Keep native setup reproducible with pinned versions.

**[Verify Live] items** — Obtain owner sign-off and run the [memory protocol](TECH_STACK.md#memory) before finalizing. Recheck Docker Desktop employee and revenue eligibility and Podman Compose support.

**Revisit trigger** — Phase 3 memory spike or licensing change.

<a id="adr-004"></a>
## ADR-004 — Database engine and major version

**Status** Proposed · **Date** 2027-01-01

**Context** — FR-08 through FR-14 require concurrent polling, callbacks and serialized ledger writes.

**Options considered** — PostgreSQL 17 offers a mature baseline. PostgreSQL 18 offers a newer upgrade path. SQLite simplifies isolated development but serializes writes per file and differs in JSONB and indexing semantics.

**Recommended default** — Prefer PostgreSQL 17 on one server. Isolate `n8n` and `regpulse` databases with distinct least-privilege roles, revoke cross-access and separate migration privileges. Use Alembic only for RegPulse. Leave n8n migrations to n8n.

**Rationale** — Both PostgreSQL options support transactional claims. Prefer the established pairing if supported. Separate SQLite files limit cross-service contention but concurrent polling and Wait callbacks can still contend inside each store.

**Consequences**

- Positive — One server limits overhead and preserves production query semantics.
- Negative — Both databases share an outage domain.
- Tradeoffs — Keep SQLite for isolated reference tests only. Rehearse backup, restore and Alembic upgrades on 18 before migration. Any later free hosted PostgreSQL needs a fresh cost and privacy review.

**[Verify Live] items** — The [n8n guide](https://docs.n8n.io/hosting/configuration/supported-databases-settings/) names 17/18 as its latest two maintained majors as of July 2026. Recheck the moving window, driver and exact build. Prefer 18 if 17 falls outside support, subject to approval.

**Revisit trigger** — Support window shifts or failed recovery drill.

<a id="adr-005"></a>
## ADR-005 — Backend framework and lightweight parsing

**Status** Accepted · **Date** 2027-01-01

**Context** — FR-04–07 require repeatable structural comparison across five formats.

**Options considered** — Node.js/Fastify shares the UI language. Go `net/http` offers compact deployment. Python combines structured parsing, text diffs and fixture testing in one environment.

**Decision** — Use Python 3.12+, FastAPI, `httpx`, Pydantic v2, SQLAlchemy 2.x and Alembic. Use lightweight HTML, Markdown, RSS/Atom XML and JSON parsers. Disable external entities. Keep headless Chromium outside the core path.

**Rationale** — Explicit models and injectable transports support OpenAPI contracts, canonicalization and offline tests.

**Consequences**

- Positive — One test harness covers extraction and scoring.
- Negative — Script-only sources may yield no usable content.
- Tradeoffs — Fail closed on missing expected text. Preserve code, numbers, negation, effective dates and array order. Flag uncertain feed disappearances.

**[Verify Live] items** — Phase 3 must verify parser licenses, Windows wheels, XML hardening and transport control over DNS, TLS and peer checks.

**Revisit trigger** — Parser fidelity or latency misses.

<a id="adr-006"></a>
## ADR-006 — Frontend console and styling

**Status** Proposed · **Date** 2027-01-01

**Context** — PRD §2 and NFR-06/07 prioritize readable evidence and keyboard review.

**Options considered** — Plain CSS custom properties provide design tokens without another plugin. Tailwind CSS is a viable utility alternative. Full component libraries supply widgets but add theming and dependency work.

**Recommended default** — Build a static React, Vite and TypeScript SPA with plain CSS. Use graphite `#0d0e11`, raised `#151518`, amber `#e09f3e`, light reading and clean print modes. Set hashes and diffs in tabular monospace. Avoid blue-purple gradients and sparkle icons.

**Rationale** — A small theme needs few primitives. Native CSS avoids extra build plugin churn.

**Consequences**

- Positive — The snapshot can share rendering without a live API.
- Negative — The team owns focus and widget behavior.
- Tradeoffs — Render untrusted text inertly. Pair color with labels, wrap hashes and stack spans at 360 CSS px. Consider Tailwind if the owner prefers it.

**[Verify Live] items** — Confirm toolchain compatibility and owner preference. Check contrast, print, keyboard flow and 360/1280 px layouts against AC-09.

**Revisit trigger** — Repeated styling defects or accessibility gaps.

<a id="adr-007"></a>
## ADR-007 — Private Wait URLs and signed review actions

**Status** Accepted · **Date** 2027-01-01

**Context** — FR-09/10/18 require one authorized decision per pending round.

**Options considered** — Direct browser resume links, unsigned callbacks or a backend-mediated signed receipt.

**Decision** — Keep `$execution.resumeUrl` private and out of logs. After authentication, CSRF and assigned REVIEWER checks, FastAPI signs a five-minute intent binding actor, event, round, action, reason digest, defer time, nonce and expiry. POST only. Recheck assignment, pending state, expiry, signature and reason (required except APPROVE). Require future UTC for DEFER_WITH_DATE. Consume the single-use nonce atomically with decision, ledger append and pending receipt.

**Rationale** — Separate HMAC-SHA256 keys for actions and internal webhooks prevent key reuse. Verify signatures in constant time and reject stale timestamps and reused nonces. A service account cannot approve.

**Consequences**

- Positive — Concurrent submissions commit once.
- Negative — The private Wait delivery may lose its acknowledgement.
- Tradeoffs — FastAPI sends a signed receipt through an authenticated private verifier to n8n. Verify before resume. Reconcile by decision ID before retrying only the receipt. Block ambiguous delivery for operator review. Deferral opens a fresh round on wake.

**[Verify Live] items** — Confirm [Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait/) authentication, verifier placement, persistence and replay behavior. Validate AC-03/05/09.

**Revisit trigger** — Wait authentication or replay semantics change.

<a id="adr-008"></a>
## ADR-008 — Reversion-safe deduplication and fixture isolation

**Status** Accepted · **Date** 2027-01-01

**Context** — FR-04/08/15/16 separate reusable content from change occurrences.

**Options considered** — Global seen-hash suppression loses reversions. A single canonical gate parses every body. Two gates use the current observation.

**Decision** — Serialize by source and reject stale completions. Seed the first valid body silently. Compare raw SHA-256 only to the latest valid active snapshot under the same profile. On mismatch remove configured noise and hash ordered canonical clauses without volatile offsets. Record equal-content suppression. Advance valid observations even during review, preserving frozen pairs. Never advance on failure.

**Rationale** — Reuse `(source_id, canonical_hash)` content. Include predecessor observation ID in transition identity so A → B → A creates a new occurrence and the same retry returns its prior result.

**Consequences**

- Positive — Identical bytes skip parsing.
- Negative — Profiles can hide relevant edits.
- Tradeoffs — Preview exclusions before audited rebaseline on the stored body. Inject a fixed local synthetic server and clock only in fixture mode with no arbitrary URL input or external egress. Never exempt loopback in production.

**[Verify Live] items** — Before activation verify source terms, robots rules, selectors and cooldown. Apply NFR-02/12 to previews, polls and replay. Allowlist HTTP(S) hosts and ports, reject userinfo and all non-public addresses, validate every DNS answer, connected peer and redirect (maximum three). Bound wire and decoded bodies to 2 MiB each and connect/read idle/total to 5/10/30 seconds.

**Revisit trigger** — Profile change or missed reversion.

<a id="adr-009"></a>
## ADR-009 — Tamper-evident SHA-256 ledger and checkpoints

**Status** Accepted · **Date** 2027-01-01

**Context** — FR-13/14 require reproducible verification and detection of missing history.

**Options considered** — [RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785) defines cross-runtime serialization. A custom sorted-key UTF-8 format must separately specify ordering, number rendering, escaping and newline rules.

**Decision** — Use JCS for canonical UTF-8 JSON without a trailing newline. Serialize append by sequence from a 64-zero hex genesis. Hash sequence, UTC timestamp, type, actor ID, correlation ID, payload and `prev_hash` together with SHA-256, excluding `entry_hash`. Reject duplicate keys and unsafe numeric inputs. Deny application updates/deletes. Append linked corrections.

**Rationale** — A standard eases independent verification. Phase 2 vector for key ordering and LF escaping maps `{"b":2, "a":"x\u000a"}` to `{"a":"x\n","b":2}`. Freeze full entry vectors before Phase 2 closes.

**Consequences**

- Positive — Recompute contiguous entries from genesis and report head, count and first invalid or missing ID.
- Negative — A database writer can rewrite the chain or truncate its tail. The chain alone cannot prove immutability.
- Tradeoffs — Export head and count to independent custody. Report incomplete assurance without a trusted checkpoint. Later entries remain unanchored until the next export. Roll back business writes on append failure.

**[Verify Live] items** — Assign retention and checkpoint custody before live use. Verify the exact Phase 4 library against frozen vectors and AC-06 corruption cases.

**Revisit trigger** — Canonicalization changes or custody failure.

<a id="adr-010"></a>
## ADR-010 — Deterministic core and isolated SummarizerAdapter

**Status** Accepted · **Date** 2027-01-01

**Context** — FR-01–FR-18 and FR-20 must work offline on fixtures with zero AI calls.

**Options considered** — Required inference, optional isolated annotations or deterministic evidence alone.

**Decision** — Ship deterministic evidence with zero LLM dependencies. Disable the post-MVP `SummarizerAdapter` by default. Only verified changed plain-text spans enter as untrusted inert data. Require strict JSON with summary, span ID, Unicode code-point offsets (exclusive end) and a matching verbatim quote for each statement.

**Rationale** — Quotations allow inspection while human reviewers retain interpretation and remediation.

**Consequences**

- Positive — No provider outage can block review.
- Negative — Reviewers must read source text.
- Tradeoffs — Reject extra fields, invalid ranges, injection, tool requests and mismatches. Grant no tools or write rights. Discard failures without changing severity, closing findings or mutating workflow state.

**[Verify Live] items** — Defer provider region, quota, logging, retention, license and no-card review to post-MVP. Run AC-08 with egress denied.

**Revisit trigger** — Approved post-MVP privacy review.

<a id="adr-011"></a>
## ADR-011 — RegPulse code and workflow template license

**Status** Proposed · **Date** 2027-01-01

**Context** — Original code and templates need terms separate from n8n and third-party dependencies.

**Options considered** — [MIT](https://opensource.org/license/mit) is short and permissive for portfolio adoption but lacks an express patent grant. [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) adds explicit contributor patent terms and notice duties. [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) allows commercial use and requires corresponding source offers for modified versions used interactively over a network, increasing adoption review.

**Recommended default** — Recommend Apache-2.0 for original code and templates pending human owner selection before adding `LICENSE` in Phase 3.

**Rationale** — Clear contribution and patent terms support commercial reuse and portfolio distribution.

**Consequences**

- Positive — Integrators can reuse the work permissively.
- Negative — Hosted forks may keep changes private.
- Tradeoffs — Accept SaaS free-riding risk for easier adoption. Preserve applicable notices. No rights to n8n or branding follow from this choice.

**[Verify Live] items** — Review contributor rights, dependency redistribution, workflow content and notices. Defer trademark classes, domain and repository name clearance until before publication.

**Revisit trigger** — Owner selection or distribution change.

<a id="adr-012"></a>
## ADR-012 — Zero-cost deployment strategies

**Status** Accepted · **Date** 2027-01-01

**Context** — PRD §18 sets INR 0 for development, testing and demos. [Assumption] No dependable 24/7 stateful free host with persistent disk and no card is assumed.

**Options considered** — A local live stack, a static snapshot or paid infrastructure.

**Decision** — Strategy A runs locally during operator uptime. Permit an ephemeral Cloudflare Quick Tunnel only for supervised synthetic testing after access review. Strategy B serves an allowlisted read-only synthetic snapshot locally with optional Cloudflare Pages Free publication. Strategy C reserves a future paid VPS outside ₹0.

**Rationale** — Local state avoids dependence on hosted persistence or billing.

**Consequences**

- Positive — A disconnected demo remains possible.
- Negative — Sleep interrupts polling and reminders.
- Tradeoffs — Show last success and record gaps without inferring missed changes. Back up before migration, restore privately and verify checkpoints before switching. Exclude tokens, live calls and mutations from B.

**[Verify Live] items** — Before exposure verify terms, quotas, TLS, authentication and artifact review. Never expose editor, database or raw Wait endpoints. Keep both demos local on uncertainty.

**Revisit trigger** — Continuous uptime becomes necessary.

## Outstanding operating decisions

[Verify Live] Keep the eight [PRD §22 questions](PRD.md#section-22) open until evidence is recorded. ADR-003/004 cover runtime and build checks, ADR-001/011 cover licensing and naming, and ADR-010/012 defer optional services. Before enabling real sources under ADR-008, document DPDP, EU, vendor and release feed permissions including storage and excerpts. Default to daily polls, one request in flight per host and at least 60 seconds between attempts or longer by policy. Pause on uncertainty.

[Target] Before live review under ADR-007/009, assign snapshot retention, checkpoint custody, reviewers and deferral limits. Validate magnitude plus control weight and LOW/MEDIUM/HIGH/CRITICAL deadlines of 72/48/24/4 hours with reviewers. Remind halfway and escalate once at deadline without deciding. Show “Not legal advice” on findings and exports.
