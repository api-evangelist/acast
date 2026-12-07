# Acast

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

Acast is a global podcast monetization platform that empowers creators to publish, distribute, and earn from their audio content. Through its suite of tools, podcasters can host shows, reach listeners on major platforms, and generate revenue via dynamic ad insertion, sponsorships, and subscription models. The company offers a public Publishing API that lets developers programmatically manage shows and episodes, place ad markers, and receive webhook notifications for events such as new episode releases. While the API documentation is openly available at developers.acast.com, access requires an API key provided by Acast’s customer success team for eligible accounts.

**Areas:** Podcasts · Podcast Hosting · Publishing · Advertising · Monetization · Media · Audio

## Acast on APIs.io

Everything profiled for Acast is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/acast/](https://apis.io/providers/acast/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Acast Webhooks](https://apis.io/apis/acast/acast-webhooks-api/) — Register HTTP callback URLs to receive real-time notifications when events occur on your account - for example when a new episode is published. Webhooks are…
- [Acast Ad Markers API](https://apis.io/apis/acast/acast-ad-markers-api/) — Place or update ad markers on an episode for dynamic ad insertion.
- [Acast Episodes API](https://apis.io/apis/acast/acast-episodes-api/) — Create, read, update, and delete episodes within a show.
- [Acast Shows API](https://apis.io/apis/acast/acast-shows-api/) — Read podcast show metadata assigned to the API key's user.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Acast Webhooks](https://apis.io/asyncapis/acast/acast-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Acast Agentic Access](https://apis.io/agentic-access/acast/acast-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [AdMarkers](https://apis.io/schemas/acast/acast-ad-markers/)
- [Episode](https://apis.io/schemas/acast/acast-episode/)
- [EpisodeCreate](https://apis.io/schemas/acast/acast-episode-create/)
- [EpisodeUpdate](https://apis.io/schemas/acast/acast-episode-update/)
- [Show](https://apis.io/schemas/acast/acast-show/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Acast Context](https://apis.io/jsonld/acast/acast-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [Acast Publishing Ad Markers API](https://apis.io/collections/acast/open-acast-ad-markers-api/)
- [Acast Publishing Ad Markers Episodes API](https://apis.io/collections/acast/open-acast-episodes-api/)
- [Acast Publishing Ad Markers Shows API](https://apis.io/collections/acast/open-acast-shows-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Acast API Rules](https://apis.io/rules/acast/acast-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Acast Authentication](https://apis.io/security/acast/acast-authentication/)
- [Acast Domain Security](https://apis.io/security/acast/acast-domain-security/)
- [Acast Vulnerability Disclosure](https://apis.io/security/acast/acast-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Acast Plans Pricing](https://apis.io/plans/acast/acast-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Acast Rate Limits](https://apis.io/rate-limits/acast/acast-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Acast Finops](https://apis.io/finops/acast/acast-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.acast.com)
- [Documentation](https://developers.acast.com/)
- [Getting started](https://learn.acast.com/en/articles/5823479-getting-started-with-headliner)
- [API reference](https://learn.acast.com/)
- [Pricing](https://www.acast.com/en/pricing)
- [Blog](https://www.acast.com/en/blog)
- [Security](https://security.acast.com)
- [Terms of service](https://www.acast.com/en/legal/terms-and-conditions-for-studio-rental-at-acast-studios-london)
- [Privacy policy](https://www.acast.com/en/privacy)

## API Evangelist rating

**Kin Score 28.2** — thin · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 47.1 |
| Contract governance | 0.0 |
| Operational transparency | 18.4 |
| Developer ergonomics | 31.0 |
| Access clarity | 7.9 |

**Agent readiness 19.0** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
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
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |

**Regulatory alignment 17.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/acast/](https://apis.io/providers/acast/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Acast: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/acast/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
