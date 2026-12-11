# SimCorp Dimension

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

SimCorp Dimension is the investment management system at the core of SimCorp One, the front-to-back platform SimCorp A/S (Copenhagen; part of Deutsche Boerse Group) sells to asset managers, insurers, pension funds, sovereign wealth funds and central banks. Its integration surface is the SimCorp Integration Model (SIM), which SimCorp presents as three API families — Web APIs for synchronous HTTP access, Data Distribution APIs for bulk and channel-based data sharing, and Streaming APIs for real-time, event-driven delivery — spanning portfolio management, trading and compliance, risk and performance, accounting, operations, data management and regulatory reporting. The reference documentation, Swagger documentation, example code and standardized Message Format Models are published on the SimCorp Data Model Portal at thesim.dev, which is credential-gated: SimCorp employees sign in with corporate SSO, and clients, vendors and partners sign in with a portal account SimCorp issues. No OpenAPI, AsyncAPI, GraphQL SDL or WSDL is reachable anonymously, and there is no self-service sign-up, trial or published pricing — API access follows from a SimCorp One licence.

**Areas:** Accounting · Asset Management · Compliance · Data Distribution · Enterprise Software · Financial Data · Financial Technology · Investment Management · Portfolio Management · Risk Management · SimCorp One · Streaming

## SimCorp Dimension on APIs.io

Everything profiled for SimCorp Dimension is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/simcorp-dimension/](https://apis.io/providers/simcorp-dimension/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [SimCorp Dimension Web API](https://apis.io/apis/simcorp-dimension/simcorp-dimension-web-api/) — Web API providing HTTP-based interfaces for accessing and manipulating SimCorp Dimension data in real time, supporting stateless RESTful operations across…
- [SimCorp Dimension Data Distribution API](https://apis.io/apis/simcorp-dimension/simcorp-dimension-data-distribution-api/) — API for distributing and sharing investment data across integrated systems, supporting event streaming channels and direct data access from SimCorp…
- [SimCorp Dimension Streaming API](https://apis.io/apis/simcorp-dimension/simcorp-dimension-streaming-api/) — Real-time streaming API for delivering live investment data, market updates and event-driven notifications from SimCorp Dimension. Named by SimCorp on the…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (2)

The data models the API reads and writes.

- [SimCorp Dimension Instrument](https://apis.io/schemas/simcorp-dimension/simcorp-dimension-instrument/)
- [SimCorp Dimension Portfolio](https://apis.io/schemas/simcorp-dimension/simcorp-dimension-portfolio/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Simcorp Dimension Context](https://apis.io/jsonld/simcorp-dimension/simcorp-dimension-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SimCorp Dimension — jsonschema rules](https://apis.io/rules/simcorp-dimension/simcorp-dimension-jsonschema-spectral-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [SimCorp Dimension Domain Security](https://apis.io/security/simcorp-dimension/simcorp-dimension-domain-security/)
- [SimCorp Dimension Trust Center](https://apis.io/security/simcorp-dimension/simcorp-dimension-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [SimCorp Dimension Plans Pricing](https://apis.io/plans/simcorp-dimension/simcorp-dimension-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [SimCorp Dimension Rate Limits](https://apis.io/rate-limits/simcorp-dimension/simcorp-dimension-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [SimCorp Dimension Finops](https://apis.io/finops/simcorp-dimension/simcorp-dimension-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.simcorp.com/)
- [Documentation](https://thesim.dev/)
- [Getting started](https://thesim.dev/gettingstarted/)
- [Support](https://www.simcorp.com/about-us/contact)
- [Blog](https://www.simcorp.com/insights)
- [Terms of service](https://www.simcorp.com/legal/terms-of-use)
- [Privacy policy](https://www.simcorp.com/legal/privacy-policy)
- [GitHub](https://github.com/SimCorp)

## API Evangelist rating

**Kin Score 31.6** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 7.9 |
| Contract governance | 28.0 |
| Operational transparency | 11.9 |
| Developer ergonomics | 45.2 |
| Access clarity | 40.4 |

**Agent readiness 2.5** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 22.2** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/simcorp-dimension/](https://apis.io/providers/simcorp-dimension/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SimCorp Dimension: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/simcorp-dimension/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
