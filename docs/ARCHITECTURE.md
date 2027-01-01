# RegPulse system architecture

Version `1.0.0-draft` · 2027-01-01 · Baseline `a98b798` · Draft — Awaiting Phase 2 Approval

## Contents

1. [Document control and architecture principles](#section-1)
2. [System context and trust boundaries](#section-2)
3. [Component architecture](#section-3)
4. [Data ingestion, two-stage noise suppression and reversion-safe diff](#section-4)
5. [Event delivery, webhooks and human approval security](#section-5)
6. [API architecture and contract boundaries](#section-6)
7. [Background processing, queue strategy and caching](#section-7)
8. [Error handling, retries and dead-letter recovery](#section-8)
9. [Audit hash chain and checkpoint trust model](#section-9)
10. [Security by design](#section-10)
11. [Observability, logging and monitoring](#section-11)
12. [Deployment topologies for Strategies A, B and C](#section-12)
13. [Backup, recovery and disaster readiness](#section-13)
14. [Technology tradeoffs, resource profile and free-tier boundaries](#section-14)
15. [Future scalability and evolution](#section-15)
16. [Architecture risks and deferred details](#section-16)

<a id="section-1"></a>
## 1. Document control and architecture principles

[Verified Baseline] The [PRD](PRD.md) defines the product contract. The [project context](PROJECT_CONTEXT.md) places Task 2.2 in Phase 2. The [decision records](DECISIONS.md) distinguish approved direction from defaults awaiting owner review.

| Status | Decisions |
| --- | --- |
| Accepted | ADR-001 BYO-n8n, ADR-002 modular monolith, ADR-005 Python core, ADR-007 signed decisions, ADR-008 observation identity, ADR-009 ledger, ADR-010 isolated summaries, ADR-012 hosting |
| Proposed | ADR-003 native Windows first, ADR-004 PostgreSQL 17, ADR-006 plain CSS, ADR-011 Apache-2.0 for original code and templates |

[Target] Unless marked otherwise, the flows below specify intended behavior. One organization runs an independent deterministic engine alongside its own n8n Community Edition (CE). Keep development, tests and demos at ₹0 (INR 0, $0) on 8 GB RAM. Require zero AI calls, enforce authorization at the API, preserve genuine reversions and commit evidence with each transition. A human decides every material finding. Display “Not legal advice” on findings and exports (RSK-09).

Start with one synthetic HTML watch. Show a banner edit that stops before review, then a retention change from 30 to 14 days that reaches the deletion control owner. Trace one decision through Wait resumption to its ledger receipt. This slice exercises the highest-risk recovery boundary early (RSK-10).

<a id="section-2"></a>
## 2. System context and trust boundaries

**Diagram 1.** Arrows identify allowed interactions. Only the production fetch adapter may contact a public source.

```mermaid
flowchart TB
    subgraph internet["Public Internet"]
        Sources["Allowlisted public documents"]
    end
    subgraph browser["Browser client"]
        UI["React Operations Console · Phase 9"]
    end
    subgraph host["Private host / loopback control plane"]
        N["n8n Community Edition · private orchestration"]
        API["FastAPI Core Engine · deterministic trust boundary"]
        Guard["Egress guard · policy, DNS and peer"]
        subgraph pg["PostgreSQL · separate databases and roles"]
            ND["n8n · n8n_app"]
            RD["regpulse · regpulse_app"]
        end
        Blobs["Local compressed snapshots"]
        N --> ND
        N <-->|Signed messages| API
        API --> RD
        API --> Blobs
        API --> Guard
    end
    Guard --> Sources
    UI -->|Session| API
    Fixture["Isolated synthetic fixture server"] -->|Injected test transport only| API
    API -.-> Optional["SummarizerAdapter · FR-19 disabled · Post-MVP"]
    API -->|Export head and count| Offline["Independent offline checkpoint custody"]
```

n8n owns the execution that survives a human pause, plus independent executions for deadlines, retries and recovery. A Python cron trigger alone supplies no persisted review continuation, connector credential boundary or coordinated recovery history. Rebuilding those functions would duplicate the orchestration plane. Keep one scheduler. During its outage FastAPI can still serve evidence and commit decisions while deliveries accumulate (ADR-002).

<a id="section-3"></a>
## 3. Component architecture

### 3.1 Frontend architecture

[Target] Phase 9 ships a static React, Vite and TypeScript SPA. Watchlist & Controls configures watches and mappings. Dry-Run Preview shows exclusions and changed hashes. Drift Inbox & Side-by-Side Diff links the frozen pair to Pending Approvals. DLQ/Failures shows attempts and eligibility. Audit Integrity Verifier displays checkpoint coverage and the first failure.

Use a typed OpenAPI client with scoped reads and explicit mutations. Keep evidence out of persistent browser storage. Never send n8n credentials or Wait URLs to the browser. Strategy B substitutes a read-only adapter that hydrates the same views from synthetic JSON and omits mutation handlers.

ADR-006 (Proposed) uses plain CSS design tokens for graphite `#0d0e11`, raised `#151518` and warm amber `#e09f3e` or `#D4A017`. Provide light reading and print themes, tabular monospace hashes and diffs, text badges and visible keyboard focus. Avoid blue-purple gradients and sparkle icons. At 360 CSS px stack spans and wrap hashes. At 1280 px compare columns. Check 4.5:1 normal text and 3:1 large text and essential control contrast (NFR-06/07, AC-09).

### 3.2 FastAPI modular monolith

[Target] ADR-005 places Python 3.12+ adapters around application use cases. Dependencies point inward. Domain functions accept values and return comparisons, scores or transitions without FastAPI or SQLAlchemy imports. Inject a clock, transport and repositories for repeatable offline unit tests.

| Module boundary | Responsibility |
| --- | --- |
| Settings and HTTP adapters | Validate configuration and Pydantic v2 inputs, authenticate sessions and enforce RBAC and object scope |
| Acquisition | Wrap httpx in the production SSRF guard or inject the separate fixture transport at startup |
| Extraction and comparison | Parse formats, normalize, strip noise, segment clauses and align structural changes |
| Control graph and scoring | Resolve versioned edges on both sides and explain materiality and severity |
| HITL coordinator | Issue signed intents, enforce round transitions and authorize receipt delivery |
| Evidence and recovery | Serialize ledger writes, verify history, coordinate DLQ claims and replay through SQLAlchemy 2.x transactions |
| Output adapters | Export scoped evidence and static snapshots, leave SummarizerAdapter unbound |

### 3.3 n8n orchestration

[Target] Workflows exchange IDs and bounded results. FastAPI performs parsing, diffing and cryptography close to evidence. n8n keeps routing, connector credentials, timers and durable Wait state out of domain code.

| Workflow | Trigger and responsibility |
| --- | --- |
| WF-01 Source Poller | Schedule or authenticated Check now claims due work through FastAPI and branches on Stage 1 skip |
| WF-02 Normalize & Diff | Dispatch a sub-workflow for changed bytes and stop on baseline or canonical suppression |
| WF-03 Severity Router & Control Impact | Check returned control matches and route material findings by severity or missing assignment |
| WF-04 HITL Approval Wait | Register private resume webhook, persist Wait and link the verified decision receipt on resume |
| WF-05 SLA Escalation & Reminder | Sweep independently for reminders, overdue items and deferred wakes |
| WF-06 Dead-Letter & Retry Recovery | Handle errors, schedule eligible retries, reconcile receipts and dispatch authorized replay |

[Verified Baseline] CE 3.7.9 was the discovery selection. [Verify Live] In Phases 6–7 confirm exact release, node parameters, Wait authentication and persistence, pruning, restart behavior and credential-free template import without optional registration features.

### 3.4 Database and persistence

[Target] ADR-004 (Proposed) places two databases on one PostgreSQL 17 server. Revoke cross-access. Restrict `n8n_app` to `n8n` execution, Wait and credential state under n8n-managed migrations. Give `regpulse_app` scoped business access to `regpulse` with no schema changes. Use a separate migration role for reviewed Alembic revisions only there. [Verify Live] Check driver and selected n8n build compatibility before pinning.

Group application data into users/roles, sources/profiles, snapshots/clauses, controls/mappings, drift events/idempotency, approvals/nonces/pending receipts, DLQ/attempts and audit ledger/checkpoints. Phase 4 `docs/DATABASE.md` defines DDL. Keep compressed bodies in a size-capped local store, immutable by raw hash. Verify bytes and publish the blob before committing a reference. On storage failure preserve the prior snapshot. Reclaim orphaned blobs only after checking retained references and active writes.

### 3.5 AI and agent architecture

[Target] FR-19 is Post-MVP and disabled by default (ADR-010, NFR-03, AC-08). FR-01 through FR-18 and FR-20 run with 0 model calls. Test with credentials absent and external egress denied.

After separate opt-in and privacy review, wrap only verified changed plain-text spans as untrusted data. Grant the SummarizerAdapter no tools, database access or network write privileges. Require strict JSON with a summary and, for each statement, span ID, Unicode code-point offsets with exclusive end and a verbatim quote matching that exact slice. Discard the entire annotation on extra fields, invalid ranges, mismatch, injection, tool request, 429 or timeout. Fall back to exact spans. Label annotations “Human verification required / Not legal advice”. Never change severity, workflow state or closure.

<a id="section-4"></a>
## 4. Data ingestion, two-stage noise suppression and reversion-safe diff

[Target] FR-01–08, FR-15/16 and ADR-008 apply to scheduled and manual checks. An admin previews extracted clauses and control matches before confirming a silent first baseline. Pause a changed profile, dry-run it on the stored body, show excluded text and configuration-only differences, then require an audited rebaseline before resuming. Failed previews cannot activate a watch (RSK-02).

**Diagram 2.** Compare both hashes to the latest valid active snapshot under the same profile.

```mermaid
flowchart TD
    Public["Approved HTML, Markdown, JSON or RSS/Atom including GitHub releases"] --> Guard["SSRF guard on every hop"]
    Guard --> Get["Conditional GET with byte and time limits"]
    Get -->|Valid 304| Skip["Record skip"]
    Get -->|Successful body| Raw{"Stage 1 · same raw SHA-256?"}
    Fixture["Injected synthetic transport"] --> Raw
    Raw -->|Yes| Skip
    Raw -->|No or first| Parse["Parse, normalize and strip volatile noise"]
    Parse --> Segment["Segment ordered canonical clauses"]
    Segment --> Canon{"Stage 2 · canonical SHA-256"}
    Canon -->|First valid| Seed["Seed silently"]
    Canon -->|Equal| Suppress["Record cosmetic suppression"]
    Canon -->|Different| Diff["ADDED, MODIFIED, REMOVED, MOVED/UNCHANGED"]
    Diff --> Map["Look up both sides in control graph"]
    Map --> Score["INFO, LOW, MEDIUM, HIGH or CRITICAL"]
    Score --> Key["Key by source, canonical hash and predecessor snapshot ID"]
    Key --> Save["Commit result and ledger together"]
    Skip --> Save
    Seed --> Save
    Suppress --> Save
    Parse -->|Invalid| Fail["Record failure and preserve baseline"]
```

**Fetch policy (NFR-02/12, AC-07, RSK-01/03).** Check permission, terms, robots.txt, storage and excerpt rights before activation. Pause on doubt. Default daily, one in flight per host and ≥60 seconds between attempts or longer by policy. Apply the same guard to previews, polls and replay. Allow only explicit HTTP/HTTPS hosts and ports without userinfo. Reject any non-public IPv4/IPv6 answer including private, mapped private, loopback, link-local, reserved or mixed results. Connect to a validated address, preserve TLS hostname verification and check the actual peer. Revalidate each redirect before following, maximum 3. Cap wire and decoded bodies at 2 MiB each, connect at 5 s, read idle at 10 s and total at 30 s across hops. Fail closed on violations.

Production has zero loopback exceptions. Fixture mode injects a fixed local server and clock, seeded controls and resettable storage with no arbitrary URL input or external egress. Compare two offline runs excluding run IDs and secrets (AC-10).

**Skip and normalize (AC-01).** Scope `ETag` and `Last-Modified` validators to the active representation. Accept 304 only against a valid baseline. Equal raw bytes bypass parsing. Otherwise decode explicitly, normalize NFC and LF and collapse presentation whitespace outside code. Strip configured scripts, styles, navigation, banners, nonces and volatile timestamps. Preserve numbers, units, punctuation, negation, effective dates and Markdown code. Disable XML external entities. Key feed items by stable ID and flag rolling-window disappearances as uncertain. Sort JSON object keys while retaining array order. Reject malformed or unexpectedly empty extraction.

**Compare and route (AC-02).** Hash ordered records with stable ID where available, heading path, occurrence and text, excluding volatile offsets. Keep original locators and exclusive-end Unicode code-point ranges for unified and side-by-side views. Align unique IDs, then unique heading paths, then exact text for moves. Flag ambiguous removal/addition pairs. Freeze mapping and rule versions, owners and score inputs. Look up active many-to-many source and clause edges on both sides so removals retain ownership.

| Magnitude | Rule | Result |
| --- | --- | --- |
| 0 | Equal content or pure move explicitly allowed by profile | INFO, suppress without Wait |
| 1 | One ordinary edit or order-sensitive move | Add highest control weight |
| 2 | Multiple edits, removal or configured date, quantity, obligation or deprecation change | Add highest control weight |

Ordinary, important and critical controls weigh 0, 1 and 2 respectively. Scores 1–4 yield LOW, MEDIUM, HIGH and CRITICAL in order. All require review. Flag unmapped changes with weight zero and send to admin assignment.

**Commit identity (AC-05).** Serialize per source. Return the stored result for a repeated operation ID and reject stale completions before advancing. Reuse content by `(source_id, canonical_hash)`. Uniquely identify a transition by `(source_id, canonical_hash, predecessor_snapshot_id)` where the predecessor identifies an observation. In A → B → A the final A reuses bytes but follows B. Retrying that return from B yields the same event. Advance valid observations even on cosmetic updates or during pending review. Freeze each review pair. Never advance on failure.

<a id="section-5"></a>
## 5. Event delivery, webhooks and human approval security

[Target] FR-09–11/18, ADR-007 and AC-03 require one human decision per pending round. Create an expiring intent only once the actor, action and reason are known. ADMIN alone cannot approve. An admin must also have explicit REVIEWER membership and assignment (AC-09).

**Diagram 3.** The decision commits before any resume attempt.

```mermaid
sequenceDiagram
    participant UI as Assigned reviewer
    participant API as FastAPI
    participant DB as regpulse
    participant W as Private WF-04
    participant V as Private verifier
    API->>DB: Commit PENDING finding, ledger and dispatch
    W->>API: Claim dispatch and register private resume reference
    W->>W: Persist private URL and enter Wait
    UI->>API: Select APPROVE, REJECT, DEFER_WITH_DATE or MARK_NOISE
    API->>API: Check session, CSRF, assignment and action inputs
    API->>DB: Store single-use intent digest and expiry
    API-->>UI: Five-minute signed intent
    UI->>API: POST signed action
    API->>API: Verify HMAC and bound fields
    API->>DB: Lock round and recheck authority, expiry and nonce
    alt Valid and pending
        API->>DB: Consume nonce, commit decision, ledger and queued receipt atomically
        API-->>UI: Decision ID and evidence link
        API->>V: Signed timestamp, delivery nonce and receipt body
        V->>V: Verify freshness, nonce and HMAC before resume
        alt Confirmed delivery
            V->>W: Authenticated private resume
            W->>API: Link execution to decision receipt
            API->>DB: Mark delivery acknowledged
        else Unavailable or uncertain
            API->>DB: Retain receipt for WF-06 reconciliation
        end
    else Stale or invalid
        API-->>UI: Denial or conflict without mutation
    end
```

Use local Argon2id password hashes and short-lived HttpOnly, SameSite session cookies with Secure over TLS. Require TLS beyond loopback. Restrict CORS to approved origins, check Origin and CSRF proof on mutations and prohibit decisions by link navigation. Never expose `$execution.resumeUrl` to clients, exports or logs. Keep its mapping private to the resume path.

Sign event, round, actor, action, reason digest, defer time, nonce and expiry with the action key. Store only the token hash and validation metadata. Recheck all bindings at submission. Require a nonblank note except for APPROVE and a future UTC instant for DEFER_WITH_DATE. A stale tab gets a conflict and scoped access to the existing receipt. APPROVE, REJECT and MARK_NOISE terminate the occurrence. Noise never edits rules. Corrections append linked evidence.

Use a separate HMAC-SHA256 webhook key over unambiguously framed timestamp, delivery nonce and exact body. Compare both signature types in constant time. Reject stale timestamps and reused nonces. Authenticate the private verifier before allowing Wait resumption. Service identities cannot decide.

If n8n stops or Wait registration lags, the durable pending receipt survives. On recovery WF-06 invokes FastAPI reconciliation by decision ID. Link confirmed resumes, resend only proven undelivered receipts with fresh delivery signatures and block ambiguous results for operator review. Never consume the action nonce again or duplicate the decision entry. [Verify Live] Prove verifier placement and acknowledgement recovery before closing AC-05.

[Target] WF-05 sweeps every five minutes during uptime. LOW/MEDIUM/HIGH/CRITICAL are due in 72/48/24/4 elapsed UTC hours. Deduplicate by round and notification type. Remind halfway and escalate once to the admin inbox at deadline without deciding. Deferral ends the Wait, retains the original due time and opens a fresh PENDING round on wake. Record late recovery and skip closed rounds (AC-04).

<a id="section-6"></a>
## 6. API architecture and contract boundaries

[Target] Prefix business routes with `/api/v1`. Generate OpenAPI from FastAPI models and check client compatibility. Use one error envelope with stable code, safe message, field details and request ID. Validate or generate `X-Request-Id` and accept `X-Execution-Id` only from trusted workflow calls. Rate-limit authentication and manual checks independently.

| Surface | Access and contract |
| --- | --- |
| Public health | Minimal liveness and restricted readiness, no evidence |
| Auth and session | Local login, session inspection and logout, ADMIN manages users |
| Watchlist and profile preview | ADMIN creates, edits, pauses, resumes or archives watches and requests dry runs or checks |
| Controls and graph | ADMIN versions edges and retires controls while retaining history |
| Drift and diff review | Scoped reads for VIEWER, REVIEWER and ADMIN including frozen spans and owners |
| Signed HITL actions | Assigned REVIEWER requests intent then submits POST |
| Audit export and verify | Scoped readers verify and export JSON and CSV with IDs, hashes, UTC, spans, controls, actions, workflow references and verification scope (FR-17). Escape formula prefixes in CSV and preserve exact JSON text |
| DLQ and replay | ADMIN inspects redacted attempts and requests a single eligible replay |
| Internal n8n ↔ FastAPI | Private HMAC-authenticated claims, dispatches, receipts and acknowledgements |
| Strategy B snapshot export | Operator build step over completed synthetic runs only (FR-20) |

<a id="section-7"></a>
## 7. Background processing, queue strategy and caching

[Target] One active fetch globally and one API worker initially (NFR-01). n8n schedules batches and persists waits. FastAPI claims eligible work in short PostgreSQL transactions using `SELECT ... FOR UPDATE SKIP LOCKED` with a per-source lease and unique operation ID. Release locks before network I/O. Check lease generation and predecessor again on commit. Reclaim expired leases and reconcile overdue work within two sweeps after restart subject to rate limits (NFR-05).

Conditional requests, raw skips and immutable blobs avoid repeated work. Cache fingerprinted console assets with immutable headers, revalidate the entry page and use no-store for private evidence. Redis, Celery, RabbitMQ and Kafka would add processes or competing retry state to a single-organization workload already covered by Wait and transactional claims. Exclude them and cluster management from MVP.

<a id="section-8"></a>
## 8. Error handling, retries and dead-letter recovery

[Target] WF-06 owns recovery timing (FR-12, AC-05). Persist attempts, class, next eligible time, correlation ID and redacted cause through FastAPI.

**Diagram 4.** One failure key groups the operation and failed step across attempts.

```mermaid
flowchart TD
    Error["WF-06 error workflow"] --> Class{"Failure class"}
    Class -->|SSRF or denial| Block["Block and audit immediately"]
    Class -->|Persistent schema drift| Hold["Quarantine and preserve baseline"]
    Class -->|Network, 5xx, 429 or incomplete parse| Budget{"Retries left?"}
    Class -->|Callback| Check{"Reconcile decision ID"}
    Check -->|Confirmed| Done["Link receipt and resolve"]
    Check -->|Unknown| Review["Block for operator review"]
    Check -->|Undelivered| Budget
    Budget -->|Yes| Delay["Wait for backoff and cooldown"]
    Delay --> Policy{"Current policy permits operation?"}
    Budget -->|No| DLQ["Upsert one PostgreSQL DLQ item"]
    Hold --> DLQ
    DLQ --> Admin["ADMIN requests replay after correction"]
    Admin --> Policy
    Policy -->|No| Block
    Policy -->|Yes| Run["Claim current work or reconcile receipt only"]
    Run -->|Success| Done
    Run -->|Failure| Error
```

After the initial transient failure allow three retries with increasing backoff at 1, 5 and 15 minutes. Add bounded nonnegative jitter with a fixed fixture seed. Respect the later of that time, host cooldown and Retry-After, especially on 429. Persistent invalid content needs profile or schema review. Forbidden destinations and access denials receive no retry.

Never auto-replay exhaustion. Check current allowlist, permissions, cooldown and claim ownership before a fetch replay. For callback replay repeat the decision-ID check before sending. On failure keep the item visible and append attempt history. On success link the existing event or new valid transition to the recovery receipt. Exercise restart mid-delivery and require zero duplicate events in 100 retries.

<a id="section-9"></a>
## 9. Audit hash chain and checkpoint trust model

[Verified Baseline] ADR-009 selects RFC 8785 JCS over custom sorted-key UTF-8 JSON, which would require separate ordering, escaping and number rules. [Target] Freeze full entry vectors before Phase 2 closes. [Verify Live] Validate the Phase 4 implementation against those vectors (FR-13/14, AC-06).

**Diagram 5.** The operator retains an independent reference outside database administration.

```mermaid
flowchart LR
    G["genesis · 64 zero hex digits"] -->|prev_hash| A["entry_1"]
    A -->|prev_hash| B["entry_2"]
    B -->|via intervening hashes| N["entry_n"]
    N -->|Export head and count| C["Offline operator custody"]
    N --> V["GET /audit/verify · recompute from genesis"]
    C -->|Check anchored prefix| V
    V -->|Gap or mutation| Bad["First missing or invalid ID"]
    V -->|Consistent| Scope["Head, count and checkpoint coverage"]
```

[Target] Serialize appends by locking the head and allocating the next contiguous sequence in the business transaction. Include sequence, UTC timestamp, type, actor ID, correlation ID, payload with applicable execution reference and `prev_hash`. Compute `entry_hash = SHA-256(JCS(entry without entry_hash))` over UTF-8 bytes without trailing newline. Reject duplicate keys and unsafe numbers. Roll back on append failure. Cover skips, suppressions, detections, decisions, escalations and replay. Deny application updates and deletes.

Verify sequence, predecessor and recomputed hash at every row. Return head, count and first failing row ID or missing range. Compare the hash at the independently saved count and flag a shorter chain. A checkpoint mismatch after a consistent rewrite identifies a failed anchor, potentially without locating the original edit. Report later entries as unanchored. Without independent custody a privileged rewrite from genesis or tail truncation can escape detection. Report incomplete assurance. Exercise mutation, deletion, swaps and truncation on separate copies.

<a id="section-10"></a>
## 10. Security by design

[Target] Keep the n8n editor, raw Wait endpoints and PostgreSQL private on loopback or an isolated service network. Never publish them through demo ingress.

| Threat | Owner and control | Trace |
| --- | --- | --- |
| SSRF | Fetch adapter validates every resolution, peer and hop | NFR-02, RSK-03 |
| Wait URL leakage | WF-04 and verifier confine references and redact history | NFR-04/09 |
| Replay or CSRF | API checks origin, CSRF, expiry and atomic nonce use | NFR-04/05 |
| HMAC forgery | API and verifier isolate keys and compare in constant time | NFR-04 |
| SQL, command or XSS injection | Repositories bind parameters, adapters avoid shell interpolation, SPA renders inert text | NFR-04/12 |
| Prompt injection | FR-19 adapter rejects instructions and unverified quotes | NFR-03, RSK-04 |
| Secret leakage | Operator restricts key files, scrubs exports and logs | NFR-04/09 |
| DoS or oversized body | Ingress caps request sizes and rates, fetcher bounds decompression and time | NFR-01/02 |
| Unauthorized configuration | FastAPI enforces ADMIN on each write and records profile changes | NFR-04, RSK-02 |
| Audit tampering | Ledger writer restricts mutation, operator compares independent head | NFR-04 |

<a id="section-11"></a>
## 11. Observability, logging and monitoring

[Target] Propagate correlation from Console → FastAPI → n8n → database → audit ledger, linking execution IDs across retry attempts. Emit structured JSON to stdout with UTC, source ID, operation, correlation, execution ID when applicable, elapsed time and result. Exclude secrets, tokens, passwords, raw cookies, Wait URLs, queries, notes and bodies from logs and execution history (NFR-09).

`/health/live` reports process responsiveness. `/health/ready` checks database connectivity without exposing credentials or connection errors. A lightweight database summary shows execution counts, raw skips, suppressions, failures, retries, oldest pending delivery, DLQ backlog, last successful poll and latest audit status with checkpoint age. Distinguish a healthy API from stalled scheduling. Trace a failed poll and scan for seeded secrets in AC-11. Defer ELK and Prometheus with Grafana to preserve 8 GB headroom.

<a id="section-12"></a>
## 12. Deployment topologies for Strategies A, B and C

[Verified Baseline] ADR-012 separates live operation from public demonstration. [Assumption] No dependable 24/7 free stateful host with persistent disk and no card is assumed. Reassess only with documented terms and recovery evidence (RSK-07).

**Diagram 6.** Only sanitized files cross from the fixture build to static hosting.

```mermaid
flowchart TB
    subgraph A["A · local live during operator uptime"]
        Native["Windows native or compatible Compose"] --> Live["Private FastAPI, n8n and PostgreSQL"]
        Tunnel["Optional supervised Quick Tunnel"] -.-> Gate["Authenticated synthetic route only"]
        Gate --> Live
    end
    subgraph B["B · read-only demo"]
        Export["Completed fixtures"] --> Clean["Allowlisted drift, diff and audit JSON"]
        Clean --> Bundle["Static React bundle"]
        Bundle --> Local["Local static server"]
        Bundle -.-> Pages["Optional Cloudflare Pages Free"]
    end
    subgraph C["C · future paid VPS outside budget"]
        TLS["TLS reverse proxy"] --> Core["FastAPI on single VPS"]
        Core --> Private["Private n8n"]
        Core --> Data["Backed-up PostgreSQL"]
        Core -.-> Worker["Optional worker"]
    end
```

- **A · Primary local live.** [Target] ADR-003 (Proposed) starts with a Windows 11 Python virtual environment, Node.js/npm n8n and native PostgreSQL service. Pin reviewed versions and reproduce configuration and persistent volumes with Podman or eligible Docker Compose (NFR-10). Record missed polls on wake, show last success and avoid inferring unseen changes. [Verify Live] Before temporary synthetic demos or webhooks through `cloudflared`, verify TLS, authentication, route allowlist, terms and logging. Assume no SLA. Close and check ingress afterward.
- **B · Static public candidate.** [Target] Generate and inspect a synthetic bundle locally with no credentials, resume links, live API calls or writes. [Verify Live] Consider Cloudflare Pages Free for 24/7 browsing independent of laptop uptime only after checking current terms, limits, artifact retention and zero-card eligibility. Keep local serving on uncertainty.
- **C · Future paid reference.** [Target] After separate funding, restore privately to a single VPS behind TLS with private n8n, backed-up or managed PostgreSQL and an optional dedicated worker. Verify checkpoints before cutover. Excluded from ₹0.

<a id="section-13"></a>
## 13. Backup, recovery and disaster readiness

[Target] Quiesce new claims and record pending deliveries and waits. Take coordinated `pg_dump` backups of `regpulse` and `n8n`, compressed snapshots, versioned credential-free workflow JSON and a manifest of versions and hashes. Export independent checkpoints separately. Encrypt backups, restrict access and keep encrypted `.env` key backups outside Git with separate recovery custody. [Verify Live] Confirm `N8N_ENCRYPTION_KEY` behavior on the chosen build. Loss may make stored credentials unusable and require rebinding.

1. Restore both databases, roles, blobs and keys in an isolated scratch environment with schedules and public egress disabled. Check manifest and referenced blob hashes.
2. Run `GET /audit/verify` against the independent checkpoint. Stop on gaps or mismatches. Compare scoped JSON and CSV IDs.
3. Verify restored Wait references and pending decisions. Separately reimport scrubbed templates into a clean instance, bind test credentials and run a synthetic poll through approval and resume. Template import alone cannot recover running waits.
4. Reconcile deliveries by decision ID before restarting schedules. Retain rollback copies until verification succeeds. [Verify Live] Agree retention, restore frequency and acceptable recovery windows with the operator.

<a id="section-14"></a>
## 14. Technology tradeoffs, resource profile and free-tier boundaries

[Target] NFR-01 peak working sets on Windows 11, Intel Core i5-8300H, 8 GB RAM and GTX 1050 Ti with 4 GB VRAM. Keep heavy local models and headless Chromium outside the core path.

| Layer | Baseline | Alternative | Advantage | Disadvantage | Decision | Ceiling |
| --- | --- | --- | --- | --- | --- | ---: |
| Core | FastAPI | Fastify or Go | Shared parsing and validation | Script-only sources can fail | ADR-005 | ≤ 512 MiB |
| Storage | PostgreSQL 17 | 18 or isolated SQLite tests | Transactional claims | Shared outage domain | ADR-004 | ≤ 768 MiB |
| Orchestration | n8n CE | Custom scheduler | Durable review workflows | Build and license checks | ADR-001, ADR-002 | ≤ 1024 MiB |
| Static server and one console tab | React and CSS | Tailwind or static HTML | Shared evidence views | Own keyboard behavior | ADR-006 | ≤ 512 MiB |

[Estimate] 512 + 768 + 1024 + 512 = 2,816 MiB before OS, editor and optional WSL2. Allow 1–2 GiB extra for virtualization pending observation. Follow the [memory protocol](TECH_STACK.md#memory) at idle and over 30 minutes with one active fetch. Require ≥1 GiB available throughout Phase 3 screening and Phase 15 validation (RSK-06).

[Target] NFR-08 and AC-11 assess local p95 over 30 warm runs. From buffered 100 KiB body to persisted result allow ≤150 ms for skip or ≤2 s for 100 clauses and five edits. Allow ≤3 s to a usable 100-item inbox.

[Verify Live] Use the [technology audit](TECH_STACK.md) for license, runner, artifact, traffic and storage limits. Disable optional services on uncertain terms, card requests, trials or overage exposure. Fall back to local serial checks and demos. Record zero mandatory spend for AC-12 (NFR-11/12).

<a id="section-15"></a>
## 15. Future scalability and evolution

[Target] Expand only after evidence of a bottleneck and separate approval.

| Stage and trigger | Evolution | Gate |
| --- | --- | --- |
| Solo/local, one operator | Bound batches and keep local snapshots | Check queue age and host headroom |
| Small team VPS, continuous uptime required | Fund Strategy C, rehearse PostgreSQL 17 → 18 or managed restore | Verify compatibility, backups, rollback and access |
| High-volume multi-source, persistent backlog or disk pressure | Shard polls by source respecting shared host cooldowns. Evaluate n8n Queue mode, object storage and read replicas for reporting. Keep decisions on primary | [Verify Live] Confirm CE Queue mode inclusion and dependencies, capacity and cost |
| Commercial multi-tenant proposal | Review tenant isolation or replace orchestration behind the signed FastAPI webhook contract | Require licensing review and written n8n Embed/Enterprise rights before any paid n8n resale or hosting |

[Verified Baseline] ADR-001 treats the Sustainable Use License as source-available, outside OSI open source. Keep consulting on client-owned instances. Prohibit CE multi-tenant resale, white-labeling and paid hosting of customer workflows or credentials. ADR-011 (Proposed) covers original work only (RSK-05).

<a id="section-16"></a>
## 16. Architecture risks and deferred details

[Target] Preserve these handoffs until their owning phases.

| Phase | Future document | Decision or evidence to freeze |
| --- | --- | --- |
| 4 | `docs/DATABASE.md` | Constraints, indexes, lease races, migrations and JCS library vectors |
| 5 | `docs/SECURITY.md` | Session policy, key rotation, verifier trust and network controls |
| 7 | `docs/N8N_WORKFLOWS.md` | Pinned nodes, import, Wait reconciliation and retry branches |
| 8 | `docs/API_SPEC.md` | OpenAPI payloads, errors, limits and authorization matrix |
| 13 | `docs/TESTING.md` | Offline fixtures, sentinel edits, corruption cases and AC-01 through AC-12 procedures |
| 16 | `docs/DEPLOYMENT.md` | Startup, restore drill, public artifact review and rollback |

[Verify Live] Carry the [technology checklist](TECH_STACK.md) and [eight open questions](PRD.md#section-22) forward. Confirm runtime headroom and eligibility, CE and PostgreSQL pairing, licensing and branding clearance, and permissions for DPDP, EU, vendor and release sources. Assign retention, checkpoint custody, reviewers and deferral limits. Validate scoring and deadlines with reviewers. Keep optional providers disabled pending region, privacy, quota and billing review (RSK-08). Keep both demos local pending hosting and ingress review. Phase 2 remains IN PROGRESS pending human approval.
