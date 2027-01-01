# RegPulse Product Requirements Document

<a id="section-1"></a>

## 1. Document Control Header

| Field | Value |
| --- | --- |
| Project | RegPulse |
| Version | 1.0.0-draft |
| Status | Draft — Awaiting Phase 1 Approval |
| Last updated | 2027-01-01 |
| Phase | Phase 1, Task 1.1 |
| Budget | INR 0 / $0 |
| License posture | BYO-n8n / Self-Hosted |

### Evidence legend

- [Verified Baseline] Approved Phase 0 input or observed repository state. Version references record the selection at discovery time and make no claim about today's latest release.
- [Assumption] Working hypothesis about a user, market or risk. Test before investing further.
- [Target] Proposed behavior, design constraint or unachieved threshold. Applies to all requirements, flows and gates within a marked block.
- [Estimate] Planning range subject to a time log and measurement.
- [Verify Live] Mutable external detail or outstanding check. Keep dependent functionality off until confirmed.

### Table of contents

1. [Document Control Header](#section-1)
2. [Project Name & Branding Direction](#section-2)
3. [Executive Summary](#section-3)
4. [Problem Statement](#section-4)
5. [Proposed Solution](#section-5)
6. [Product Vision](#section-6)
7. [Target Market](#section-7)
8. [User Personas](#section-8)
9. [User Pain Points](#section-9)
10. [User Journeys](#section-10)
11. [Concrete Use Cases](#section-11)
12. [Functional Requirements](#section-12)
13. [Non-Functional Requirements](#section-13)
14. [Core Features (MVP) vs. Advanced Features (Post-MVP)](#section-14)
15. [Unique Selling Proposition (USP) & Competitive Advantages](#section-15)
16. [Success Metrics](#section-16)
17. [Scope Boundaries](#section-17)
18. [Technical & Business Constraints](#section-18)
19. [Acceptance Criteria](#section-19)
20. [Risk Assessment](#section-20)
21. [Feasibility Analysis](#section-21)
22. [Open Questions & Items Before Phase 2](#section-22)

<a id="section-2"></a>

## 2. Project Name & Branding Direction

[Verified Baseline] RegPulse is the working name for the Regulatory, Vendor Policy & API Drift Enforcement Engine. [Verify Live] Check competing marks, domains and package names before publishing under this name.

[Target] Phase 10 should feel like a calm, utilitarian audit tool. Lead with the affected control, changed words and next decision. Use graphite `#0d0e11` behind elevated surfaces `#151518` and warm amber `#e09f3e` or `#D4A017` for the primary signal. Offer a light reading and print theme if capacity permits. Use high-contrast tabular monospace for clause IDs, hashes and diffs. Pair color with text. Avoid blue-and-purple gradients, decorative sparkles, hype and “magic AI” claims.

<a id="section-3"></a>

## 3. Executive Summary

[Assumption] A founder can miss a shorter retention window in a vendor agreement even while checking release emails. An operations reviewer needs the exact edit, the internal process it affects and a record of who decided what to do.

[Target] n8n Community Edition schedules checks, pauses each actionable change for human review and handles overdue or failed work. A deterministic Python service isolates changed clauses, maps them to controls and records evidence. The console lets a reviewer accept a finding, dispute it, defer it or identify noise. Approval acknowledges impact and leaves remediation with the control owner.

[Verified Baseline] The ₹0 path uses existing hardware, local storage, synthetic examples and no AI calls. Each operator runs their own n8n for internal use under the Sustainable Use License. RegPulse supplies its own engine and templates. [Verify Live] Review distribution and any paid service against the applicable [n8n license text](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) before release.

<a id="section-4"></a>

## 4. Problem Statement

[Assumption] A vendor can replace a sub-processor list in place. A REST API team can add a sunset date deep in a changelog. A regulator can revise public DPDP Act or GDPR guidance under an unchanged title. None of these edits necessarily reaches the person maintaining a deletion job or webhook.

For each source, a reviewer must find the last copy, compare it, locate dependent systems and chase a decision. Ten cosmetic edits can require ten inspections even when no control changes. A missed removal leaves no visible text to search on the latest page. Inbox threads can lose the reason for a deferral when staff change.

[Assumption] Raw DOM alerts can bury substantive changes in layout churn and leave remediation tracking and evidence to a spreadsheet. Enterprise GRC procurement, hosted-only deployment options, migration lock-in and cost can outweigh the needs of a small team. [Verify Live] Validate these gaps per product and plan in section 15. No industry loss or savings figure is assumed.

<a id="section-5"></a>

## 5. Proposed Solution

[Target] The normal path follows these stages. Evidence is written at each transition, including exits before review.

1. Allowlisted public sources enter the n8n scheduled poller. The core claims a due source, checks fetch policy and reads bounded bytes.
2. A SHA-256 raw byte skip gate exits on an identical successful body under the same profile. A deterministic noise stripper and clause segmenter produce a second canonical digest.
3. The structural clause diff engine compares the last valid observation. The internal control dependency graph mapper joins both sides to affected controls. The severity router records the explanation.
4. An optional sandboxed AI clause summarizer may annotate verified spans only. Failure or absence proceeds directly to review.
5. n8n opens a signed human-in-the-loop (HITL) approval pause using a Wait node. Separate scheduled executions issue SLA reminders, escalate and recover dead letters even while reviews wait.
6. The tamper-evident SHA-256 hash-chained audit ledger connects observations, actions and recovery. The React operations console reads the chain, inbox and evidence through FastAPI.

### State and ownership

[Target] PostgreSQL owns business state. FastAPI commits a change, its ledger record and any pending delivery together. n8n owns scheduling, branching, durable waits, timers, delivery retries and replay. No Python background scheduler substitutes for n8n. If n8n stops, evidence remains readable and pending deliveries accumulate. On restart a reconciliation run claims overdue work once, records gaps and suppresses duplicate deliveries. Never infer what changed between missed polls.

- Serialize observations per source. Save the first valid snapshot as a baseline without an alert. Advance the observed version on valid content even with an older decision pending. Preserve each review's immutable before and after pair. Never advance on failure.
- Maintain one content record per `(source_id, canonical_hash)`. Distinguish a real A → B → A reversion by its predecessor observation ID. Repeating the same transition from the same predecessor returns its existing result. Reject stale poll completions. Separate content reuse from occurrence history.
- A changed profile requires preview and an audited rebaseline on the same stored body before polling resumes. Show any differences introduced by configuration separately. Treat missing expected content as a parse failure.
- A material item starts PENDING. APPROVE, REJECT and MARK_NOISE are terminal decisions for this occurrence. DEFER_WITH_DATE closes the current wait and schedules a fresh PENDING round at the chosen UTC time. Escalation flags the item without deciding it. A correction appends a linked record.

<a id="section-6"></a>

## 6. Product Vision

- [Target] By month 12, publish a reproducible self-hosted MVP, labeled benchmark suite and community BYO-n8n pack with import, recovery and upgrade instructions. Demonstrate on a disconnected laptop.
- [Target] By month 24, test demand for an open-core engine with paid compliance rule packs, support and enterprise connectors. Keep customer credentials on customer infrastructure. [Verify Live] Multi-tenant SaaS requires appropriate n8n Embed/Enterprise rights or an orchestrator replacement before launch. Future revenue plans cannot fund an MVP dependency.

<a id="section-7"></a>

## 7. Target Market

[Assumption] Start with owner-operated SaaS teams integrating several external APIs, maintaining their own infrastructure and lacking dedicated policy analysts. Qualify prospects by asking them to reconstruct their last vendor change and name the affected control.

Secondary users include startup compliance coordinators, agencies configuring client-owned instances and maintainers tracking breaking releases. Exclude hospitals processing real PHI, banks requiring SOC 2 Type II certified SaaS today, teams needing guaranteed continuous monitoring and buyers expecting binding legal opinions.

<a id="section-8"></a>

## 8. User Personas

[Assumption] These are design personas pending interviews.

| Persona | Context and skill | Goal | Constraint and environment |
| --- | --- | --- | --- |
| Indie founder | Developer operating a SaaS with 5–15 API and vendor dependencies | Find sunset dates before an integration breaks | Works alone on a Windows laptop that sleeps overnight |
| Operations coordinator | Non-developer responsible for a startup's vendor register | Compare wording, record a reason and revisit deferred work | Uses a desktop browser and occasional mobile inbox without editor or shell access |
| Agency automation architect | Experienced with HTTP, n8n and client deployments | Reuse templates and demonstrate safe recovery | Installs on each client's own internal stack and hands off credentials without reselling hosted n8n |

<a id="section-9"></a>

## 9. User Pain Points

[Assumption] Validate each workaround by asking for the most recent actual example.

| Persona | Pain | Workaround | Failure mode |
| --- | --- | --- | --- |
| Founder | Sunset buried in release notes | Scan email weekly | Misses edited older entries |
| Founder | Cosmetic alerts dominate | Mute the monitor | Misses a retention change |
| Coordinator | Cannot connect wording to a process | Ask engineering in chat | Nobody owns follow-up |
| Coordinator | Deferred review disappears | Personal calendar reminder | Colleague cannot reconstruct why |
| Architect | Client imports duplicate workflows | Compare execution histories | Replay creates duplicate reviews |
| Architect | Needs a safe demonstration | Reuse production screenshots | Client identifiers leak or source changes mid-demo |

<a id="section-10"></a>

## 10. User Journeys

[Target] Each journey ends in a visible state with an evidence link.

### 1. Initial onboarding and first watchlist source

1. An admin starts the local stack, imports the pinned templates, binds local credentials and runs a connection check.
2. The admin registers a deletion control with owner and criticality, selects an allowed source, profile and cadence, then maps a retention heading to the control.
3. n8n handles “Check now”. FastAPI previews extracted clauses and matched controls. The admin confirms the baseline or corrects the selector.
4. Confirmation records the baseline hash and next due time. The inbox stays empty. A failed preview cannot activate the source.

### 2. Material drift and reviewer decision

1. A scheduled n8n poll finds a changed retention period. The service saves both spans, control matches, severity and deadline. n8n waits.
2. A reviewer compares the highlighted wording, checks the owner and submits a signed action. Approval accepts the finding. Rejection disputes applicability. Deferral needs a future date. Noise flags a false positive.
3. FastAPI validates role, reason, signature, nonce and current round before recording the decision. n8n resumes privately and routes the result to the owner queue or schedules the next review.
4. The reviewer sees the receipt. A stale second tab shows the recorded decision without overwriting it.

### 3. Cosmetic DOM suppression

1. A fixture author changes a banner timestamp. The n8n poll detects different raw bytes.
2. The normalizer removes the configured banner. Equal canonical hashes cause the workflow to exit before Wait.
3. The admin opens the suppression record, previews both versions and checks the rule. If it hid substantive text, pause and revise the profile. Otherwise retain it. No alert is sent.

### 4. Integrity and evidence review

1. A viewer selects a completed decision and requests verification. FastAPI checks the full ledger including linked n8n execution IDs.
2. Compare the head to a separately retained checkpoint. On mismatch display the first failing ID or missing range and withhold a clean verdict.
3. The viewer downloads scoped JSON and CSV with verification status and traces the decision back to both snapshots. No n8n execution or decision is triggered by reading.

### 5. Failed fetch and safe replay

1. A target returns HTTP 429. n8n honors Retry-After and retries within policy. Exhaustion records a DLQ item and preserves the prior baseline.
2. An admin checks the redacted error, source terms and next permitted time. Pause if access is prohibited or request one replay after recovery.
3. n8n rechecks policy, claims the failed operation and retries against current state. On success link the receipt and resolve the item. On failure keep it visible with the new attempt history.

<a id="section-11"></a>

## 11. Concrete Use Cases

[Target] Use synthetic inputs unless a source passes the access review.

| ID | Input and decision | Observable result | Trace |
| --- | --- | --- | --- |
| UC-01 | Vendor ToS or DPA changes retention from 30 to 14 days or adds a sub-processor | Route both spans to deletion or vendor review owner | FR-02, FR-06, AC-02 |
| UC-02 | REST changelog retires a webhook version | Show removal date and affected integration for approval | FR-07, FR-09, AC-03 |
| UC-03 | India DPDP or EU guidance circular replaces a paragraph | Flag for human interpretation, preserving publication date. [Verify Live] Portal URL, link format and permission | FR-01, FR-05, AC-07 |
| UC-04 | Open-source GitHub release feed announces a breaking payload change | Match release ID and map changed fields to consumer control. [Verify Live] Feed availability and terms | FR-05, FR-06, AC-02 |
| UC-05 | Local synthetic policy-revision server serves baseline, banner update, material edit and transient error | Reproduce one review, suppression and recovery offline | FR-16, AC-05, AC-10 |
| UC-06 | Reviewer opts into plain-language help on a changed span | Display only validated quotations with source offsets or discard the summary | FR-19, AC-08 |

<a id="section-12"></a>

## 12. Functional Requirements

[Target] MVP rows are release requirements. POST-MVP rows cannot block installation or change the deterministic result.

| ID | Requirement | Priority | Actor | n8n involvement | Rationale / verification hint |
| --- | --- | --- | --- | --- | --- |
| FR-01 | Create, list, edit and archive watches with URL, feed type, cadence, allowed host, selectors and normalization profile. Support pause and resume. | MVP | Admin | Claim active due watches only | Reject disallowed URLs and preserve archived history |
| FR-02 | Create, read, update and retire controls with owner, criticality and explicit many-to-many source or clause pattern edges | MVP | Admin | Route by returned control IDs | Test two matches, an orphan and a retired edge. Freeze mapping version per event |
| FR-03 | Run scheduled multi-source batches and manual checks through the same policy and source lock | MVP | Admin | Schedule and authenticated trigger | Concurrent triggers produce one fetch per claim |
| FR-04 | Compare raw SHA-256 first, then canonical clause SHA-256 after normalization | MVP | System | Branch on raw skip, suppression or change | Identical bytes bypass parsing. Cosmetic edits bypass review |
| FR-05 | Normalize HTML, Markdown, RSS, Atom and JSON using versioned profiles | MVP | System | Pass profile reference | Remove scripts, styles, navigation, footers, cookie banners, nonces and volatile timestamps while retaining effective dates |
| FR-06 | Align clauses and emit ADDED, MODIFIED, REMOVED or MOVED/UNCHANGED with unified and side-by-side spans | MVP | Reviewer | Route actionable results | Test reordered, duplicate and deleted headings |
| FR-07 | Compute INFO, LOW, MEDIUM, HIGH or CRITICAL from change magnitude and mapped criticality | MVP | System | Switch on returned severity | Display score inputs and rule version |
| FR-08 | Enforce idempotency by (source_id, canonical_hash) and transition history per section 5 | MVP | System | Propagate stable operation ID across retries | Race duplicate writes and test reversion |
| FR-09 | Pause in Wait and accept HMAC-SHA256 signed APPROVE, REJECT, DEFER_WITH_DATE or MARK_NOISE. Require nonblank reason except approval | MVP | Reviewer | Resume after committed action | Invalid input leaves review pending |
| FR-10 | Bind expiring single-use nonce to actor, action and review round | MVP | Reviewer | Accept authenticated internal resume only | Reject reused, expired and superseded tokens |
| FR-11 | Schedule reminders, deferral wakeups and escalation for pending work | MVP | Owner | Independent due-time sweep | Repeated sweep cannot duplicate notifications |
| FR-12 | Retry transient HTTP, parse and webhook failures, then dead-letter with manual replay and automatic recovery tracking | MVP | Admin | Retry, error and replay branches | Expose attempts, class, next eligible time and correlation ID |
| FR-13 | Append canonical payload, prev_hash and entry_hash for detections, skips, suppressions, all decisions, escalations and DLQ replay | MVP | System | Attach execution ID | Roll back transition on ledger failure |
| FR-14 | Expose GET /audit/verify and a console integrity check returning head, count and first failing row ID | MVP | Viewer | Read stored execution references | Distinguish incomplete history from verified continuity |
| FR-15 | Preview per-source noise rules against a fixture or prior snapshot with a dry-run diff | MVP | Admin | No live dispatch | Show excluded text and changed hashes without moving baseline |
| FR-16 | Provide offline synthetic revision server, fixed clock, seeded controls and isolated resettable runs | MVP | Operator | Execute same workflows with fixture transport | Compare normalized outputs across runs |
| FR-17 | Export filtered audit and drift evidence as JSON and CSV with hashes, timestamps, spans, control IDs, actions and verification scope | MVP | Viewer | Include workflow references | Escape spreadsheet formula prefixes and preserve exact text in JSON |
| FR-18 | Authenticate local accounts and enforce ADMIN, REVIEWER and VIEWER on every endpoint | MVP | Admin | Separate service identity | Test direct API denial as well as hidden buttons |
| FR-19 | Offer disabled-by-default SummarizerAdapter for verified changed spans via optional free-tier Gemini API or tiny local model | POST-MVP | Reviewer | Optional isolated branch | Discard unverifiable quotes. No tools, scoring or state mutation |
| FR-20 | Generate a static read-only Strategy B bundle from allowlisted synthetic fields | MVP | Operator | Export completed fixture results only | Open without API, tokens, resume links or working mutations |

### Deterministic comparison contract

[Target] Decode explicitly, normalize Unicode to NFC and line endings to LF, collapse presentation whitespace outside code and preserve punctuation, negation, units and numbers. Disable XML external entities. Preserve Markdown code blocks, sort JSON object keys while preserving array order and key feed entries by stable ID. A rolling feed window alone cannot prove a withdrawal. Flag uncertain disappearances for review. Reject malformed or unexpectedly empty extraction.

Represent a clause by stable ID where present, heading path, occurrence, text and original source locator. Hash ordered canonical records without volatile offsets. Match unique IDs first, then unique heading paths and exact text for moves. Ambiguous matches become flagged removal/addition pairs. Retain before and after Unicode code-point offsets with exclusive ends. Render untrusted text inertly. Pure reorder is INFO only for profiles explicitly declaring order irrelevant.

| Magnitude | Rule |
| --- | --- |
| 0 | Equal canonical content or allowed move alone |
| 1 | One ordinary changed clause or order-sensitive move |
| 2 | Multiple changed clauses, a removal or an edit to a configured date, quantity, obligation or deprecation pattern |

[Target] For magnitude zero record INFO and suppress. Otherwise add the highest matching control weight (ordinary 0, important 1, critical 2). Scores 1–4 map respectively to LOW, MEDIUM, HIGH and CRITICAL. Route unmapped edits to the admin assignment queue with weight zero and a visible unmapped flag. Evaluate before and after patterns so removals retain ownership. All nonzero results require human review. MARK_NOISE never edits rules automatically.

### Workflow contract and proposed defaults

- [Target] ADMIN manages configuration, users and replay. REVIEWER decides assigned items. VIEWER reads and exports permitted evidence. All roles have scoped read access. Combining roles requires explicit assignment. n8n service credentials cannot approve.
- [Target] After authentication and CSRF validation, FastAPI issues a five-minute signed intent over event, round, actor, action, reason digest, defer time, nonce and expiry. Submit by POST, never by link navigation. Recheck authorization and consume the nonce atomically with the pending-state transition. Return a conflict for a stale round. Keep the [Wait resume URL](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait/) private. Deliver signed receipts server-to-server and reconcile uncertain acknowledgments against the decision ID before retry.
- [Target] Use elapsed UTC time. CRITICAL is due in 4 hours, HIGH in 24, MEDIUM in 48 and LOW in 72. Remind halfway and escalate to the admin inbox once at deadline. Sweep every five minutes while running. Deferral requires a future UTC time and reason. Preserve the original due time and start a new round on wake. Record late recovery after downtime.
- [Target] Retry after 1, 5 and 15 minutes following the initial attempt, subject to any longer Retry-After or host cooldown. Retry transient transport failures, 429, 5xx and incomplete parses. Quarantine persistent invalid content. Block forbidden destinations and access denials immediately. Never auto-replay exhausted work. Replay of a failed callback redelivers only its receipt.
- [Target] Serialize ledger appends by sequence. Use a fixed genesis of 64 zero hex digits. Compute entry_hash as SHA-256 over canonical UTF-8 JSON containing sequence, UTC timestamp, type, actor ID, correlation ID, payload and prev_hash, excluding entry_hash. Pin canonicalization and test vectors in Phase 2. Deny application updates and deletes. Verify contiguous IDs and recomputed hashes from genesis. Retain a separate head and count at export. A chain alone cannot detect a privileged full rewrite or tail truncation without an independent checkpoint.

<a id="section-13"></a>

## 13. Non-Functional Requirements

[Target] Thresholds below are proposed acceptance conditions. Phase 15 must record actual resource and performance measurements.

| ID | Requirement | Metric / threshold | Status | Rationale |
| --- | --- | --- | --- | --- |
| NFR-01 | Memory | Peak working sets with one active fetch over 30 minutes on Windows 11. FastAPI ≤512 MiB, PostgreSQL ≤768 MiB, n8n ≤1024 MiB, static server and one console tab ≤512 MiB. Keep host available memory ≥1 GiB including virtualization overhead | [Target] | Fit 8 GB without model or GPU dependency |
| NFR-02 | Fetch isolation | Allow only approved HTTP/HTTPS hosts and ports. Reject userinfo, private, loopback, link-local, reserved and other non-public IPv4/IPv6. Validate all DNS answers, connect to validated addresses and check peer. Recheck every redirect, maximum 3. Cap wire and decoded body at 2 MiB each, connect 5 s, read idle 10 s, total 30 s | [Target] | Prevent SSRF and unbounded downloads. Follow [OWASP SSRF guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) |
| NFR-03 | AI isolation | Only untrusted changed spans as data. Require strict JSON with summary, span ID, offsets and verbatim quote for each statement. Reject extra fields, mismatches and invalid ranges. Zero tools or write privileges | [Target] | Quotes support inspection without guaranteeing interpretation |
| NFR-04 | Integrity | HMAC-SHA256 for internal webhooks and actions with separate keys, constant-time comparison, timestamp and nonce checks. SHA-256 ledger, Argon2id password hashes, zero embedded secrets | [Target] | Prevent forged actions and protect local accounts |
| NFR-05 | Reliability | Zero duplicate events on replay. Within two sweeps after restart reclaim expired leases and reconcile due work subject to rate limits | [Target] | Recover after n8n or source outage |
| NFR-06 | Accessibility | WCAG 2.1 AA goal. Semantic headings and tables, visible focus, complete keyboard review, text badges, contrast ≥4.5:1 normal and ≥3:1 large text and essential controls | [Target] | Support keyboard and low-vision reviewers |
| NFR-07 | Responsive console | Test 1280 and 360 CSS px. Stack spans on mobile, wrap hashes and keep all actions reachable without page-wide horizontal scroll | [Target] | Preserve evidence during mobile approval |
| NFR-08 | Latency | Local p95 over 30 warm runs on target host. From buffered body to persisted skip ≤150 ms or diff ≤2 s for 100 KiB, 100 clauses and five edits. Navigation to usable inbox ≤3 s for 100 items | [Target] | Isolate processing from remote network delay |
| NFR-09 | Observability | Structured JSON per operation with UTC, correlation, source, execution ID where applicable, elapsed time and result. Count skips, failures, queue age and retries. Redact tokens, URLs with queries, notes and bodies from logs and execution history | [Target] | Diagnose without exposing decisions or credentials |
| NFR-10 | Portability | One Docker/Podman-compatible stack plus documented native path. Test fresh Alembic migration, OpenAPI contract and reimport of version-pinned credential-free n8n workflow JSON | [Target] | Rebuild without hosted dependencies |
| NFR-11 | Cost | INR 0 upfront and recurring incremental service spend, zero mandatory cards, trials or paid APIs | [Target] | Keep development, testing and demo repeatable |
| NFR-12 | Privacy and access | Public permitted documents only, zero required customer PII/PHI. Check robots.txt and vendor ToS before activation. Default daily, one in-flight request per host, minimum 60 s between attempts or longer per policy. Pause on uncertain permission | [Target] | Limit collection and host load |

[Target] Apply the public-network policy to manual checks, previews, redirects and replay. Fixture mode uses an injected transport to a fixed local synthetic server, isolated from arbitrary URL input. Never add a loopback exception to the production fetcher. Bind local services privately, keep the editor and database inaccessible from public demos and require TLS beyond loopback.

<a id="section-14"></a>

## 14. Core Features (MVP) vs. Advanced Features (Post-MVP)

[Target] The MVP column defines the release boundary.

| Area | MVP essential | Post-MVP advanced |
| --- | --- | --- |
| Capture | Permitted static documents, five formats, local fixtures | Optional isolated browser for JS-only pages, authenticated inbound partner events |
| Detection | Two hash gates, structural alignment, explicit control edges and explainable scoring | Multilingual alignment, semantic fallback and curated rule packs |
| Decisions | Signed Wait, in-app reminders, escalation and DLQ replay | External messaging and optional cited summaries |
| Evidence | Hash chain, verifier, JSON and CSV, synthetic static snapshot | Signed PDF dossier and external anchoring |
| Deployment | Single organization, local accounts and BYO-n8n | Enterprise isolation subject to license review |

<a id="section-15"></a>

## 15. Unique Selling Proposition (USP) & Competitive Advantages

[Target] A reviewer can trace a changed sentence to a named control, decide it once and export the evidence from a stack the organization runs itself.

[Assumption] The comparison describes buying questions. [Verify Live] Confirm current pricing, tiers, deployment options and features for each named offering using plan documentation and a trial without a card before making comparative claims.

| Comparison set | Starting job hypothesis | Test with the same retention edit | Commercial evidence |
| --- | --- | --- | --- |
| Visualping, ChangeTower, Distill.io | Notice page changes | Can each suppress the banner, retain a deleted clause, identify the control and resume a signed review? | [Verify Live] Check per-monitor limits, export, workflow and self-hosting tiers individually |
| Vanta, Drata, OneTrust | Coordinate compliance and evidence | Can a solo operator configure source-level diffing, export the complete chain and run offline? | [Verify Live] Check contracts, modules, minimum spend and hosting individually |
| RegPulse | Resolve source drift against internal controls | Demonstrate AC-01 through AC-12 on synthetic data | [Target] ₹0 incremental spend on existing hardware. Operator owns maintenance |

[Assumption] Defensibility depends on accumulating tested suppression profiles for both gates, reusable control mappings and fixtures that prove signed decisions survive replay. A verifiable history and portable BYO-n8n templates let operators inspect and retain their work. Validate the value of that control against installation effort in interviews.

<a id="section-16"></a>

## 16. Success Metrics

[Target] All measures are unachieved goals. Freeze fixture revisions and labels before evaluating. Publish raw counts, failures, machine configuration and workflow versions with results. A zero denominator is inconclusive.

| Measure | Method and proposed threshold | Gate |
| --- | --- | --- |
| Cosmetic suppression | Cosmetic-only mutations producing no inbox item divided by 100 labeled cosmetic mutations ≥98%. Require zero alerts on the dedicated banner case | AC-01 |
| Alignment | On 100 labeled clause pairs across five formats, precision = correct predicted links / all predicted links and recall = correct predicted links / all expected links. Both ≥95%. No missed material sentinel edits | AC-02 |
| Duplicate rejection | Redeliver one transition 100 times. 100% create no additional event | AC-05 |
| Tamper detection | Detect 100% of the four defined corruption cases with a checkpoint and accept the untouched control | AC-06 |
| SSRF blocking | Block 100% of forbidden vectors before contact with prohibited destination. Allow safe control | AC-07 |
| First local demo | New operator reaches first signed decision within 30 minutes from prepared prerequisites and cached packages, recording setup time separately | AC-10 |
| Vertical slice clarity | At least 2 of 3 first-time viewers identify changed words, affected control and decision receipt without prompts after a five-minute demo | AC-10 |
| Cost | Sum mandatory incremental charges across build, test and demo = ₹0 | AC-12 |

[Target] Within 90 days of public release aim for five problem interviews, ten GitHub stars and two independent BYO-n8n installs confirmed voluntarily by operators. Record unique interviews and installs separately. Stars measure interest only. No telemetry is required.

<a id="section-17"></a>

## 17. Scope Boundaries

### MVP scope

[Target] First vertical slice in weeks 4–5 covers one synthetic HTML watch, mapped control, n8n poll, both gates, retention change, authenticated signed decision, Wait resumption and a visible ledger receipt. Demonstrate the cosmetic and material branches from the same baseline.

[Target] Full MVP requires FR-01 through FR-18 and FR-20. Complete the remaining formats, CRUD and preview, all roles and decisions, severity routing, overdue handling, recovery, verification, exports, responsive inbox, repeatable benchmarks, local runbook and Strategy B generator. Static publishing is optional. The slice alone cannot pass release review.

### Post-MVP scope

[Target] Keep Phase 2+ roadmap ideas outside release gates. Consider multilingual diffing, semantic clause similarity fallback, FR-19, Slack/Discord/email connectors, an optional headless browser plugin for permitted JS-only sites, signed PDF audit dossiers, multi-tenant enterprise isolation, a custom rule-pack marketplace and signature verification for third-party inbound events. Internal action and workflow signing is mandatory now.

### Out of scope

[Verified Baseline] Exclude legal advice, automated compliance guarantees, autonomous ticket closing, automatic vendor contract acceptance, CAPTCHA/paywall/anti-bot evasion, multi-tenant resale of n8n Community Edition, mandatory paid APIs or cloud infrastructure, required real PII/PHI storage and native mobile apps.

<a id="section-18"></a>

## 18. Technical & Business Constraints

| Constraint | Binding decision and implication |
| --- | --- |
| Budget | [Verified Baseline] ₹0 for development, test and demonstration. No card-required dependency, metered overage or assumed live search service |
| Hardware | [Verified Baseline] Windows 11, Intel Core i5-8300H, 8 GB RAM, NVIDIA GTX 1050 Ti with 4 GB VRAM. No heavy LLM or headless Chromium in the core path |
| Orchestration | [Verified Baseline] Phase 0 selected n8n Community Edition 3.7.9 in late December 2026. [Verify Live] Recheck exact build and optional free Registered Community Edition key for Folders, Debug in editor and Custom execution data. No required workflow may depend on them |
| Data and application | [Verified Baseline] PostgreSQL 17 or 18, Python 3.12+ and FastAPI, static React + Vite + TypeScript. [Verify Live] Check version compatibility before pinning. SQLite only as a justified Phase 2 development fallback |
| AI | [Verified Baseline] Zero AI calls required. Optional future 1B–3B local model or verified free allowance only with explicit opt-in, privacy review and hard stop at quota |
| Strategy A | [Verified Baseline] Local live stack during operator uptime. [Verify Live] Optional Cloudflare Quick Tunnel for supervised synthetic demos only after access review. No public editor, raw Wait endpoint or database |
| Strategy B | [Verified Baseline] Static, read-only sanitized fixture snapshot. [Verify Live] Confirm Cloudflare Pages Free terms, limits and card requirements before publishing. Retain local static delivery if unavailable |
| Strategy C | [Verified Baseline] Future paid VPS excluded from ₹0. [Assumption] No dependable always-on free stateful host without card, storage or sleep caveats is assumed |
| Licensing | [Verified Baseline] n8n Sustainable Use License is source-available, not OSI open source. Limit use to internal business, personal or non-commercial operation and workflow consulting on client-owned instances. No bundling for resale, white-labeling or paid hosting of customer workflows or credentials. [Verify Live] Confirm consulting terms and obtain appropriate Embed/Enterprise rights before any expanded use |
| Trust and privacy | [Target] Display “Not legal advice” on findings and exports. Human owners assess implications. Record permission checks, respect robots.txt, vendor terms and cooldowns. Keep secrets, live data and execution URLs out of public Git |
| Delivery | [Verified Baseline] Solo capacity 10–14 hours/week across research, architecture, implementation, testing and documentation. Maintain project context through repository Markdown only |

<a id="section-19"></a>

## 19. Acceptance Criteria

### A. Phase 1 PRD acceptance criteria

[Target] Reviewers check these before approval. Product implementation is a separate decision.

- [ ] Only docs/PRD.md is new. Git reports no tracked edits.
- [ ] All 22 sections, navigable contents, evidence labels and sequential ID families are present.
- [ ] Each use case maps to requirements and gates. Each metric has a denominator or test procedure.
- [ ] Phase 0 stack, license posture, ₹0, hardware and deterministic defaults remain explicit.
- [ ] Scope, risks, estimates and Phase 2 decisions are distinct. No benchmark result is claimed.
- [ ] UTF-8 without BOM, LF, placeholder and privacy scans are documented in the implementation report.
- [ ] Human reviewer approves the draft and separately authorizes the Git checkpoint.

### B. MVP product acceptance criteria

[Target] Gate each build on retained test evidence. Every row must pass. No product test is reported here.

| ID | Pass condition | Trace |
| --- | --- | --- |
| AC-01 | Identical bytes invoke no parser. Suppress at least 98 of 100 cosmetic cases including every banner-only case. Preview exposes removed text without changing state. Record suppression and zero Wait runs for suppressed items | FR-04, FR-05, FR-15 |
| AC-02 | Meet both 95% alignment thresholds in section 16. Verify all four diff classes, both views, all five severity levels and control matches. Detect every seeded retention, negation, date and removal sentinel | FR-02, FR-06, FR-07 |
| AC-03 | Exercise each valid action on a separate Wait. Reject modified payload, invalid HMAC, missing required reason, past deferral, expired intent and reused nonce. Two simultaneous submissions commit one decision and one logical resume | FR-09, FR-10, NFR-04 |
| AC-04 | Advance a fixture clock across midpoint, deadline and deferred wake. Within one five-minute sweep produce one reminder, one overdue escalation and one new deferred round on their respective cases. Closed items stay silent | FR-11 |
| AC-05 | Inject 429, incomplete parse and failed callback separately. Observe cooldown, three retries, one DLQ item per failure and resolution after authorized replay. Restart n8n mid-delivery. Accept one original event, zero duplicates in 100 retries and a distinct genuine reversion | FR-03, FR-08, FR-12, NFR-05 |
| AC-06 | Verify clean chain and reconcile JSON and CSV IDs. On separate copies alter a payload, delete an interior row, swap rows and truncate the tail. API and UI flag first invalid or missing ID against saved checkpoint in all four cases | FR-13, FR-14, FR-17 |
| AC-07 | With controlled DNS and transport doubles block private IPv4, IPv6 loopback, link-local, mapped private address, mixed DNS, rebinding, unsafe redirect, forbidden scheme and unlisted host. Allow approved public control. Abort oversize and stalled bodies. Denied crawl policy causes no content request | FR-01, NFR-02, NFR-12 |
| AC-08 | Run full suite with model credentials absent and external egress denied. Count zero AI attempts and identical scores and decisions for identical inputs. If FR-19 is later enabled, reject injected tool instructions and fabricated quotes without altering workflow state | FR-16, FR-19, NFR-03 |
| AC-09 | Deny anonymous access, viewer writes, reviewer configuration, unassigned decisions and admin-only account approvals through API and UI. Verify allowed actions, pause/resume, archive and preserved evidence. Complete keyboard review and mobile comparison at section 13 dimensions | FR-01, FR-18, NFR-06, NFR-07 |
| AC-10 | Two clean offline fixture runs yield matching clause hashes, scores and action histories excluding run IDs and secrets. Meet both demo targets in section 16. Static export has no live requests, private data or mutable actions | FR-16, FR-20 |
| AC-11 | Record Phase 15 memory and latency within NFR-01 and NFR-08 budgets. Rebuild from clean migrations and imported templates, validate OpenAPI and native startup. Trace one failed poll across logs with zero seeded secret matches | NFR-01, NFR-08, NFR-09, NFR-10 |
| AC-12 | Review dependency inventory and charge record for build, tests and both local demo modes. Total ₹0, zero required payment cards, expiring trials or hosted services. Confirm operator-owned n8n and synthetic public artifacts | NFR-11, NFR-12 |

<a id="section-20"></a>

## 20. Risk Assessment

[Assumption] Likelihood and impact are qualitative planning judgments. Severity is triage priority based on exposure and consequences. Mitigations are [Target] actions.

| ID | Category | Risk | Likelihood | Impact | Severity | Early mitigation | Fallback / contingency |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RSK-01 | Access | Anti-bot rules or ToS prohibit polling | High | High | High | Review permission before activation | Pause and use permitted feed or synthetic copy |
| RSK-02 | Quality | DOM churn floods inbox or broad rules hide obligations | High | High | High | Preview exclusions and test material sentinels | Disable profile, reprocess retained pair and flag uncertainty |
| RSK-03 | Security | SSRF reaches internal service | Medium | High | Critical | Enforce NFR-02 on every hop and restrict egress | Disable external fetches, inspect logs and rotate exposed credentials |
| RSK-04 | AI | Prompt injection distorts summary | Medium | High | High | Isolate data and validate schema and quotes | Drop annotation, display exact spans |
| RSK-05 | Licensing | License drift or hosted resale exceeds rights | Medium | High | High | Check pinned license and delivery model | Suspend affected distribution and seek licensing review |
| RSK-06 | Capacity | Virtualization saturates 8 GB host | High | High | High | Measure early with one worker and static build | Use native services, shrink batches and retest |
| RSK-07 | Hosting | Free hosting sleeps or loses state | High | Medium | High | Keep state local and back up before demos | Run disconnected Strategy A or static B |
| RSK-08 | Provider | Free AI terms change retention, quota or billing | High | Medium | High | No default provider, review before opt-in | Disable adapter and revoke credentials |
| RSK-09 | Legal reliance | Reviewer equates approval with compliance | Medium | High | High | Show exact text, scope and disclaimer | Route uncertain finding to qualified human review |
| RSK-10 | Delivery | Solo scope creep delays working slice | High | High | High | Timebox weekly demos and freeze MVP | Defer optional work and revise timeline before cutting gates |

<a id="section-21"></a>

## 21. Feasibility Analysis

### Technical feasibility

[Assumption] Bounded static inputs and explicit mappings make the first slice tractable. The greatest integration uncertainty is recovery between a committed decision and Wait acknowledgement. Prototype a restart at that boundary before expanding parsers. If delivery cannot be reconciled, surface a blocked item for operator intervention and keep AC-05 open.

### Zero-cost feasibility

[Assumption] Existing laptop, connectivity and power are available. ₹0 measures incremental project spend. Strategy A can run offline once dependencies are cached. Strategy B can be viewed locally if public hosting terms change. Strategy C incurs spend and is excluded. Sleep interrupts polling and reminders. Show last successful check and outstanding downtime on return.

### Legal and licensing feasibility

[Assumption] Separate client-owned operation and distribution of original templates keep the planned use narrow. [Verify Live] Review the selected n8n release license, dependency notices, source-specific reuse permissions and any paid consulting offer. Public readability alone does not establish permission to republish. Use synthetic material for public evidence.

### Hardware and local environment feasibility

[Estimate] Component ceilings total 2,816 MiB before OS, virtualization, editor and other apps. Measure host headroom with the actual runtime during the slice and again in Phase 15. Avoid parallel browser workers and model inference. If the host swaps heavily, test native PostgreSQL and n8n before adding features.

### Solo-developer schedule feasibility

[Estimate] Planning allocation in focused hours, including tests within each workstream.

| Workstream | Low | High |
| --- | ---: | ---: |
| Requirements, decisions and local setup | 8 | 12 |
| Fixture, first parser, diff and control mapping | 16 | 22 |
| n8n poll, signed Wait, basic inbox and ledger receipt | 18 | 24 |
| Additional formats, watchlist and profile preview | 12 | 18 |
| RBAC hardening, escalation, replay and integrity checks | 15 | 22 |
| Responsive console, evidence and static demo | 10 | 15 |
| Benchmarks, recovery exercises and runbook | 10 | 15 |
| Total | 89 | 128 |

[Estimate] The first three rows total 42–58 hours. At roughly 12 hours/week this supports a 4–5 week slice and roughly 8–11 weeks overall. Across 10–14 hours/week the full range rounds up to 7–13 working weeks. At 10 hours/week the high case needs 13 weeks. No allowance for extended access reviews or major rework. Reforecast after the first Wait recovery test.

<a id="section-22"></a>

## 22. Open Questions & [Verify Live] Items Before Phase 2

[Verify Live] Resolve or explicitly defer each decision in the Phase 2 architecture decision records. Unverified optional services stay disabled.

1. Which of native execution, Podman or Docker Desktop fits Windows 11 headroom and applicable no-cost license terms? Measure idle and single-poll usage.
2. Can the selected n8n 3.7.9 build be obtained and used under the reviewed terms? Confirm supported PostgreSQL 17/18 pairing, Wait authentication, persistence, execution pruning and template compatibility. Choose one database version.
3. Which license covers RegPulse's own code and templates, MIT, Apache-2.0 or AGPL-3.0? Check dependency redistribution, consulting boundaries and branding separately from n8n.
4. Is RegPulse available for the intended trademark classes, domain and repository naming?
5. Which DPDP, EU guidance, vendor and release RSS/HTML endpoints permit automated access, storage and excerpts? Record exact URLs, selectors, terms, robots policy and cooldowns before enabling.
6. What snapshot retention, checkpoint custody, canonical JSON convention, reviewer assignment and deferral limits should the operator own? Validate the proposed severity and SLA defaults with sample reviewers.
7. Would any optional AI provider meet privacy, retention, quota, geography and no-card constraints? If uncertain, keep the adapter absent.
8. Do Cloudflare Pages Free and Quick Tunnel permit the planned demo under current terms and limits? Confirm public artifact review and access controls before exposure.
