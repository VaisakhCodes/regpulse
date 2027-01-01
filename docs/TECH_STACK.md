# RegPulse zero-cost technology audit

## Document control

Version `1.0.0-draft` · 2027-01-01 · Baseline `46b67d9` · Phase 2, Task 2.1

[Verified Baseline] [PRD §18](PRD.md#section-18) requires INR 0 ($0) incremental spend for development, tests and demos. [Assumption] Existing licensed hardware, connectivity and power remain available. Confirm before setup.

[Target] The local path requires zero paid APIs, payment cards, trials or hosted services. The [decisions](DECISIONS.md) distinguish proposals from accepted constraints. This inventory records eligibility checks, not account approvals or installation results.

## License and pricing categories

[Target] Classify software rights separately from the cost of running a service. [Verify Live] Review exact versions, dependencies and account terms before use.

| Category | Decision rule |
| --- | --- |
| OSI Open Source | Check the approved license and preserve required notices. Hosting is separate. |
| Source-Available | Inspect use and distribution restrictions even where code is visible. Applies to n8n CE. |
| Proprietary Free-for-Eligible-Use | Check user and organization eligibility before installation and renewal. |
| Free-Tier Hosted Service | Require a no-card, non-billable path and a local exit. |
| Temporarily Free / Trial | Excluded. **0 required items**. |

[Verified Baseline] SQLite identifies its engine as [public domain](https://sqlite.org/copyright.html). Track this separately from OSI licenses. Existing Windows rights are a prerequisite for the target laptop.

## Ten-point verification matrix

[Target] Each table covers one component group. Usage and retention rows include operator safeguards. [Verify Live] applies throughout to upstream licensing, release support, service availability, quotas, commercial eligibility, card rules and provider retention. Unknown terms block adoption. Links are review starting points.

### 1. n8n Community Edition

**Source-Available**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [CE features](https://docs.n8n.io/hosting/community-edition-features/) · [npm install](https://docs.n8n.io/hosting/installation/npm/) · [releases](https://github.com/n8n-io/n8n/releases) |
| 2. Free-Plan Availability | Self-host CE. [Verified Baseline] PRD §18 selected 3.7.9 at discovery. [Verify Live] Confirm availability and optional free Registered Community Edition key. |
| 3. Usage Limits | Local RAM, disk and edition features. Keep required workflows registration-free. |
| 4. Commercial Usage Restrictions | Internal use under the Sustainable Use License. See license review below. |
| 5. Credit Card Requirement | None for local unregistered operation. Skip cloud signup. |
| 6. Data Retention Policy | Operator controls execution pruning. Redact sensitive data and preserve outstanding waits independently of log cleanup. |
| 7. Hosting & Infrastructure Limitations | Check Node.js/npm, PostgreSQL, Wait persistence and credential bindings for the exact build. |
| 8. Risk of Unexpected Charges | Cloud signup, paid nodes or expanded licensing. Block all three. |
| 9. Completely Free Alternative | Another reviewed self-hosted CE release. No approved substitute if CE rights lapse. |
| 10. Migration Strategy if Unavailable | Back up state and encryption material privately. Reimport pinned credential-free JSON, rebind credentials and reconcile waits. If rights fail, suspend orchestration pending a new ADR. |

### 2. Python 3.12+ backend and parsers

**OSI Open Source**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Python](https://docs.python.org/3/) · [FastAPI](https://fastapi.tiangolo.com/) · [httpx](https://www.python-httpx.org/) · [Pydantic v2](https://docs.pydantic.dev/latest/) · [SQLAlchemy 2.x](https://docs.sqlalchemy.org/en/20/) · [Alembic](https://alembic.sqlalchemy.org/) · [XML](https://docs.python.org/3/library/xml.html) |
| 2. Free-Plan Availability | Local packages, no hosted plan. |
| 3. Usage Limits | One worker initially. Enforce PRD NFR-02 byte and time limits. |
| 4. Commercial Usage Restrictions | Review each license, notices and transitive redistribution rights. |
| 5. Credit Card Requirement | None locally. |
| 6. Data Retention Policy | Keep snapshots in operator storage. Omit bodies, queries and review notes from logs. |
| 7. Hosting & Infrastructure Limitations | Verify Windows wheels and exact HTML, Markdown and hardened RSS/Atom XML packages in Phase 3. Use standard JSON. |
| 8. Risk of Unexpected Charges | No local meter. Exclude managed scraping and browser services. |
| 9. Completely Free Alternative | Standard-library HTML and JSON plus reviewed free Markdown and XML implementations. |
| 10. Migration Strategy if Unavailable | Keep parser interfaces, swap one dependency at a time and compare fixture hashes, offsets, OpenAPI and migrations before cutover. |

### 3. PostgreSQL 17 or 18

**OSI Open Source**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Versions](https://www.postgresql.org/support/versioning/) · [license](https://www.postgresql.org/about/licence/) · [n8n pairing](https://docs.n8n.io/hosting/configuration/supported-databases-settings/) |
| 2. Free-Plan Availability | Both local majors are candidates. ADR-004 proposes 17 with 18 as alternate. |
| 3. Usage Limits | Bound connections, caches, WAL and disk on one server. |
| 4. Commercial Usage Restrictions | Preserve PostgreSQL license notices on redistribution. |
| 5. Credit Card Requirement | None locally. |
| 6. Data Retention Policy | Operator defines snapshot, WAL and backup windows. Store independent ledger checkpoints separately. |
| 7. Hosting & Infrastructure Limitations | Separate n8n and RegPulse databases and roles. Recheck moving support window before pinning either major. |
| 8. Risk of Unexpected Charges | No local meter. Reject managed autoscaling, storage and backup charges. |
| 9. Completely Free Alternative | Switch to the other supported local major. |
| 10. Migration Strategy if Unavailable | Restore both databases in isolation, rehearse application-specific upgrades, verify chain and resume a test Wait before switching. Retain rollback copies. |

### 4. SQLite reference only

**Public Domain**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Copyright](https://sqlite.org/copyright.html) · [when to use](https://sqlite.org/whentouse.html) |
| 2. Free-Plan Availability | Local public-domain engine, separate from OSI-licensed packages. |
| 3. Usage Limits | One writer per database. Callback contention and different JSONB/index semantics exclude it as primary. |
| 4. Commercial Usage Restrictions | Review wrapper and extension licenses independently. |
| 5. Credit Card Requirement | None locally. |
| 6. Data Retention Policy | Local file, journals and backups persist until operator cleanup. |
| 7. Hosting & Infrastructure Limitations | Isolated development comparisons only. Cannot validate PostgreSQL claims or concurrency. |
| 8. Risk of Unexpected Charges | No local meter. Omit paid extensions. |
| 9. Completely Free Alternative | Local PostgreSQL test database. |
| 10. Migration Strategy if Unavailable | Recreate fixtures through Alembic and rerun concurrent claims and Wait actions on the target major. |

### 5. React, Vite, TypeScript and plain CSS design tokens

**OSI Open Source**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [React](https://react.dev/) · [Vite](https://vite.dev/guide/) · [TypeScript](https://www.typescriptlang.org/docs/) · [CSS variables](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) · [Tailwind CSS](https://tailwindcss.com/docs/) |
| 2. Free-Plan Availability | Build locally with free packages and native CSS. Tailwind optional. |
| 3. Usage Limits | Budget one console tab and static server. Test mobile wrapping and print. |
| 4. Commercial Usage Restrictions | Review package notices, fonts and assets. CSS is a web standard. |
| 5. Credit Card Requirement | None locally. |
| 6. Data Retention Policy | No evidence in persistent browser storage. Delete superseded synthetic exports and caches. |
| 7. Hosting & Infrastructure Limitations | Node.js needed for builds. Serve compiled assets locally without a build server. |
| 8. Risk of Unexpected Charges | Avoid hosted builds, commercial kits and remote fonts. |
| 9. Completely Free Alternative | Static HTML, CSS and browser JavaScript for read-only evidence. |
| 10. Migration Strategy if Unavailable | Retain API and snapshot contracts. Replace rendering incrementally and repeat keyboard, print and narrow-screen checks. |

### 6. Native Windows, Podman and Docker Desktop WSL2

**Mixed runtime**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Windows](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) · [Node.js](https://nodejs.org/) · [Podman](https://docs.podman.io/en/latest/markdown/podman-machine.1.html) · [Docker Desktop](https://docs.docker.com/subscription/desktop-license/) |
| 2. Free-Plan Availability | Existing licensed Windows plus native tools first. Podman engine is OSI Open Source. Docker Desktop is Proprietary Free-for-Eligible-Use. |
| 3. Usage Limits | Native shares host RAM. Cap WSL2 and check actual host headroom for both container options. |
| 4. Commercial Usage Restrictions | [Verify Live] Docker small-business guidance requires fewer than 250 employees AND annual revenue below US$10 million. Recheck exclusions, Windows entitlement and image licenses. |
| 5. Credit Card Requirement | No new card for native or local Podman. Reject Desktop if billing is required. |
| 6. Data Retention Policy | Local services, volumes and VM disks persist. Back up before reset and check telemetry settings. |
| 7. Hosting & Infrastructure Limitations | Windows container paths require virtualization and guest resources. Verify Compose behavior and mounts. |
| 8. Risk of Unexpected Charges | Eligibility changes, registry plans or paid extensions. Avoid subscriptions. |
| 9. Completely Free Alternative | Native tools on the existing host or Podman with local images. |
| 10. Migration Strategy if Unavailable | Use logical database backups, equivalent configuration and private credential rebinding. Recheck imports, service connectivity and RAM. |

### 7. QA, lint and security tooling

**OSI Open Source**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [pytest](https://docs.pytest.org/) · [Vitest](https://vitest.dev/) · [Ruff](https://docs.astral.sh/ruff/) · [ESLint](https://eslint.org/) · [Bandit](https://bandit.readthedocs.io/) · [pip-audit](https://github.com/pypa/pip-audit) · [npm audit](https://docs.npmjs.com/cli/commands/npm-audit/) |
| 2. Free-Plan Availability | Use local CLIs. Advisory endpoints are separate external dependencies. |
| 3. Usage Limits | Run serially. Advisory freshness and registry throttling limit coverage. |
| 4. Commercial Usage Restrictions | Verify license per pin, plugin and advisory feed. |
| 5. Credit Card Requirement | No card for local CLIs. Skip gated feeds. |
| 6. Data Retention Policy | Keep redacted results locally. Check registry metadata disclosure and retention before transmitting dependency details. |
| 7. Hosting & Infrastructure Limitations | Cache test dependencies. Fresh vulnerability lookups may require network access. |
| 8. Risk of Unexpected Charges | No paid scanner or hosted runner required. |
| 9. Completely Free Alternative | Standard unittest, Node test runner and local review against dated public advisories. |
| 10. Migration Strategy if Unavailable | Keep fixture assertions portable. Record stale or unavailable scans as incomplete and rerun before release. |

### 8. GitHub Free and GitHub Actions

**Free-Tier Hosted Service**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) · [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) · [retention](https://docs.github.com/en/actions/administration-of-github-actions/usage-limits-billing-and-administration) |
| 2. Free-Plan Availability | Optional public repository with eligible standard runners only. |
| 3. Usage Limits | Verify runner class, job time, concurrency, storage and artifact limits. |
| 4. Commercial Usage Restrictions | Review acceptable use and rights to all published material. |
| 5. Credit Card Requirement | Require no payment method. Use local Git if prompted. |
| 6. Data Retention Policy | Public history can be copied permanently. Check log and artifact expiry separately. |
| 7. Hosting & Infrastructure Limitations | Hosted runners cannot reach private services. Use synthetic fixtures. |
| 8. Risk of Unexpected Charges | Larger runners, private workloads, caches and artifact storage can change billing. Disable billable paths. |
| 9. Completely Free Alternative | Local Git and serial CLI checks. |
| 10. Migration Strategy if Unavailable | Maintain a local clone and run the same commands offline. Keep release evidence locally. |

### 9. Strategy B static demo

**Free-Tier Hosted Service**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Cloudflare Pages](https://developers.cloudflare.com/pages/platform/limits/) · [terms](https://www.cloudflare.com/terms/) · [Vercel Hobby](https://vercel.com/docs/plans/hobby) · [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) |
| 2. Free-Plan Availability | Pages Free candidate for synthetic files only. |
| 3. Usage Limits | Recheck builds, asset count, size, traffic and deployment limits. |
| 4. Commercial Usage Restrictions | Verify Cloudflare commercial eligibility. Treat Vercel Hobby as personal/non-commercial. GitHub Pages restricts online business, transaction and commercial SaaS hosting. Clear portfolio use separately. |
| 5. Credit Card Requirement | Publish only if no card or paid domain is needed. |
| 6. Data Retention Policy | Treat public copies as permanent. Check preview, cache, deletion and log retention. |
| 7. Hosting & Infrastructure Limitations | Only static assets. Exclude Functions, credentials, live links to actions and backend requests. |
| 8. Risk of Unexpected Charges | Avoid metered add-ons, domain purchases and upgrades. |
| 9. Completely Free Alternative | Local static server serving the same bundle. |
| 10. Migration Strategy if Unavailable | Remove hosted previews and deployment, request cache purge and open the reviewed bundle offline. |

### 10. Optional Cloudflare Quick Tunnel

**OSI Open Source CLI + Free Ephemeral Service**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [cloudflared](https://github.com/cloudflare/cloudflared) · [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) |
| 2. Free-Plan Availability | Temporary testing candidate only. |
| 3. Usage Limits | Check concurrency, protocol limits, availability and lifetime. No uptime reliance. |
| 4. Commercial Usage Restrictions | Confirm supervised demo eligibility. Exclude production and customer traffic. |
| 5. Credit Card Requirement | Reject any account or setup requiring payment. |
| 6. Data Retention Policy | Check provider request logs and retention. Send only synthetic data and redact local logs. |
| 7. Hosting & Infrastructure Limitations | Public ingress requires TLS, authentication and a dedicated route allowlist. Random URLs provide no authorization. |
| 8. Risk of Unexpected Charges | Avoid paid networking or access add-ons. Stop if protection depends on billing. |
| 9. Completely Free Alternative | Loopback-only demo with local synthetic webhook sender. |
| 10. Migration Strategy if Unavailable | Terminate the tunnel, verify access is closed and restore local demo routing. |

### 11. Optional FR-19 summarization

**Mixed optional service**

| Check | Finding or required control |
| --- | --- |
| 1. Official Website & Docs | [Google AI Studio](https://aistudio.google.com/) · [Gemini API terms](https://aistudio.google.com/docs/terms) · [limits](https://aistudio.google.com/docs/docs/rate-limits) · [Ollama](https://docs.ollama.com/) |
| 2. Free-Plan Availability | Default deterministic/none. Post-MVP candidates are Gemini API Free Tier or a tiny local Ollama 1B–3B model. |
| 3. Usage Limits | Quotas vary by model, region and time. Hard stop before exhaustion. Test local memory separately. |
| 4. Commercial Usage Restrictions | Review provider region, acceptable use, runtime and separate model weight rights. |
| 5. Credit Card Requirement | No account by default. Reject billing-enabled projects or card prompts. |
| 6. Data Retention Policy | Free-tier prompts and responses may be logged, reviewed or reused. Verify duration, deletion and regional exceptions. Check local logs too. |
| 7. Hosting & Infrastructure Limitations | GTX 1050 Ti has 4 GB VRAM. Fit and acceleration are uncertain. Keep inference outside the core. |
| 8. Risk of Unexpected Charges | No paid fallback or automatic tier change. Disable on uncertain quota or privacy. |
| 9. Completely Free Alternative | Exact changed spans with deterministic diff and control mapping. |
| 10. Migration Strategy if Unavailable | Disable adapter, revoke provider access and drop annotations. Preserve original evidence and human decisions. |

## n8n Sustainable Use License review

[Verified Baseline] ADR-001 sets a narrow BYO-n8n boundary. Keep the independent engine and original credential-free workflow templates separate from the operator's CE installation. Operators run internal workflows and own their accounts, data and secrets. Personal and non-commercial operation also fall within the intended scope.

[Target] Limit consulting to configuration and support on client-owned instances. Do not redistribute n8n for resale, white-label it, offer multi-tenant access or charge for hosting customer workflows or credentials. Stop for separate licensing review before embedding, expanded distribution or hosting. Obtain appropriate written Embed/Enterprise rights covering the actual offer before proceeding.

[Verify Live] Check the [license guide](https://docs.n8n.io/sustainable-use-license/) and [upstream license](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) against the selected tag. The guide returned a missing page during review. Confirm consulting and branding directly if unclear. Verify Folders, Debug in editor and Custom execution data separately. Prove the workflow imports without registration.

<a id="memory"></a>
## 8 GB RAM budget

[Verified Baseline] Windows 11, Intel Core i5-8300H, 8 GB RAM. The deterministic core requires no GPU or model. [Target] [NFR-01](PRD.md#section-13) sets these peak working-set ceilings.

| Component | Ceiling (MiB) |
| --- | ---: |
| FastAPI | 512 |
| PostgreSQL | 768 |
| n8n | 1,024 |
| Static server and one console tab | 512 |
| Total | **2,816** |

[Estimate] With roughly 7.8 GiB usable (about 7,987 MiB), subtract 2,816 MiB and reserve 1,024 MiB available. The remainder must cover Windows, editor, other browser tabs, drivers and background apps. The VM range is a sensitivity allowance for guest and engine overhead beyond app memory. Actual hardware reservation and cache use can change it.

| Runtime | Extra VM allowance | Maximum left for OS and other apps |
| --- | ---: | ---: |
| Native Windows | 0 MiB | 4,147 MiB |
| Memory-capped WSL2 with Podman or eligible Docker Desktop | 1,024–2,048 MiB | 2,099–3,123 MiB |

[Target] Phase 3 ADR-003 checkpoint before final sign-off

1. Record OS build, usable RAM, versions, worker count, VM cap and editor/browser workload. Compare native and eligible container paths one at a time with identical cached fixtures.
2. Record host available memory before launch and at settled idle. Sample process working sets, guest overhead, host available memory and paging during 30 minutes with one active fetch at a time. Use guest counters for container processes and avoid counting the whole VM twice.
3. Report peaks, host minimum, interval and sample count per run. Require all ceilings and ≥1 GiB available throughout. If paging persists or limits fail, reduce workers and batches, close extra apps and retest native. Leave unresolved failures open. Repeat for Phase 15 AC-11.

## Zero-cost guardrails

[Target] Never attach billing cards, enable paid fallback, start trials or provision autoscaling cloud databases. Reject services with possible overage charges even if alerts exist. Cache reviewed dependencies and synthetic fixtures. Keep backups and local build, QA, orchestration and both demo paths independent of hosted plans. Disable optional integrations on term changes or uncertainty. Record mandatory charges and dependency evidence for AC-12 before release.

## Pre-Phase-3 [Verify Live] browser checklist

[Estimate] Allow 15 minutes for initial screening. Record date, URL, version, finding and any blocker. Defer unresolved choices for review.

- [ ] 4 min — Check CE 3.7.9 release, tag license, registration, Node.js range, [Wait authentication](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait/), pruning and import notes.
- [ ] 3 min — Compare n8n database support with PostgreSQL 17/18 maintenance, Windows installers and driver support.
- [ ] 3 min — Check native packages, XML parser security, Podman machine requirements, WSL2 limits and Desktop eligibility.
- [ ] 3 min — Check public runner eligibility, artifact expiry, Pages terms and Quick Tunnel access constraints. Leave hosting off if uncertain.
- [ ] 2 min — Confirm no billing or trials, verify local fallback plans and leave FR-19 disabled. Schedule the separate memory and recovery exercises.
