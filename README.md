# Improvado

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

Improvado is a marketing intelligence and AI-agent platform that connects, extracts, transforms, and loads data from 876+ marketing, advertising, sales, and analytics sources into governed data pipelines, warehouses, and BI tools. Its Embedded API v3 (base https://embedded.improvado.io, all paths under /api/v3/) gives agencies and platforms programmatic, workspace-scoped control over data sources, connections and accounts, extraction templates and extracts, destinations, data tables, loads, automated recipes, custom roles, and webhook endpoints for load, transformation, and extraction lifecycle events. Authentication is HTTP Basic for workspace management and short-lived Bearer tokens for workspace-scoped resources. The platform maintains a SOC 2 / HIPAA / GDPR trust center, a public status page, a dated API changelog, and a responsible-disclosure security program.

**Areas:** Company · Marketing · Marketing Intelligence · Marketing Analytics · Data Pipeline · ETL · Advertising Data · Business Intelligence · Data Integration · AI Agents · MCP · Agent Readiness

## Improvado on APIs.io

Everything profiled for Improvado is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/improvado/](https://apis.io/providers/improvado/)** — or go straight to one of the APIs or properties below.

### APIs (18)

- [Improvado Customer MCP](https://apis.io/apis/improvado/improvado-customer-mcp/) — Hosted, remote Model Context Protocol server exposing Improvado's marketing data platform to any MCP client (Claude, ChatGPT/Codex, Gemini CLI, Antigravity,…
- [Improvado Accounts API](https://apis.io/apis/improvado/improvado-accounts-api/) — Manage connection accounts from which data is extracted. Accounts represent specific accounts within a data source platform. Each account is associated with…
- [Improvado Authentication API](https://apis.io/apis/improvado/improvado-authentication-api/) — Authentication and authorization endpoints for the Improvado Embedded API. Authentication supports Basic Auth (username:password) for initial token…
- [Improvado Automated Recipes API](https://apis.io/apis/improvado/improvado-automated-recipes-api/) — Deploy and operate automated recipes through the v3.1 API. An automated recipe turns a template into a SQL view in your workspace destination, built from…
- [Improvado Data source connections API](https://apis.io/apis/improvado/improvado-data-source-connections-api/) — Manage connections to data sources for authentication and data access. Connections handle authentication with data sources and maintain the credentials…
- [Improvado Data sources API](https://apis.io/apis/improvado/improvado-data-sources-api/) — Browse and configure available data sources for extraction. Data sources represent the marketing platforms, advertising networks, analytics tools, and other…
- [Improvado Data tables API](https://apis.io/apis/improvado/improvado-data-tables-api/) — Manage data tables where extracted data is stored and organized. Data tables serve as centralized storage for extracted data. All extractions created from…
- [Improvado Destination connections API](https://apis.io/apis/improvado/improvado-destination-connections-api/) — Configure and manage connections to destinations for data loading. Destination connections define how and where data should be loaded within a destination…
- [Improvado Destinations API](https://apis.io/apis/improvado/improvado-destinations-api/) — Manage available destination options where Improvado can load your data. Destinations represent the target systems where extracted and transformed data is…
- [Improvado Extraction templates API](https://apis.io/apis/improvado/improvado-extraction-templates-api/) — Work with predefined templates that define what data to extract from a data source. Extract templates are blueprints that specify: - Available fields from a…
- [Improvado Extracts API](https://apis.io/apis/improvado/improvado-extracts-api/) — Create and manage data extraction orders that pull data from connected sources. An extract represents a configured instance of data extraction with specific…
- [Improvado Iframe API](https://apis.io/apis/improvado/improvado-iframe-api/) — Generate secure iframe URLs for embedded UI components. iframe endpoints provide secure, embeddable UI components for: - Creating and managing data source…
- [Improvado Loads API](https://apis.io/apis/improvado/improvado-loads-api/) — Configure and manage data loading from data tables to destinations. Load orders define the rules and settings for how data moves from Improvado's data…
- [Improvado Recipes API](https://apis.io/apis/improvado/improvado-recipes-api/) — Work with pre-built recipes that automate common data pipeline workflows. Recipes are templated workflows that combine multiple API operations into reusable…
- [Improvado Roles API](https://apis.io/apis/improvado/improvado-roles-api/) — Manage custom workspace roles and inspect the available permission catalog. Each agency ships with a fixed set of system roles (Workspace Admin, Editor,…
- [Improvado Webhooks API](https://apis.io/apis/improvado/improvado-webhooks-api/) — Manage webhook endpoints that receive event notifications from Improvado. Webhooks let your application react to platform events (extraction completion,…
- [Improvado Workspaces API](https://apis.io/apis/improvado/improvado-workspaces-api/) — Manage workspaces that provide isolated environments for organizing resources. Workspaces are fundamental to multi-tenancy in Improvado's Embedded API. Each…
- [Improvado Dashboards API](https://apis.io/apis/improvado/improvado-dashboards-api/) — List published Dashboard templates, create Dashboards from them in a workspace, and issue temporary, read-only URLs for embedding Dashboards on external…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Improvado Webhooks](https://apis.io/asyncapis/improvado/improvado-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [Improvado Customer MCP](https://apis.io/servers/improvado/improvado-customer/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Improvado Agentic Access](https://apis.io/agentic-access/improvado/improvado-agentic-access/)

#### JSON Schema (52)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/improvado/improvado-account/)
- [AutomatedRecipeCreateResponse](https://apis.io/schemas/improvado/improvado-automated-recipe-create-response/)
- [AutomatedRecipeDetail](https://apis.io/schemas/improvado/improvado-automated-recipe-detail/)
- [AutomatedRecipeExtractions](https://apis.io/schemas/improvado/improvado-automated-recipe-extractions/)
- [AutomatedRecipeTemplateDetail](https://apis.io/schemas/improvado/improvado-automated-recipe-template-detail/)
- [AutomatedRecipeUpdateRequest](https://apis.io/schemas/improvado/improvado-automated-recipe-update-request/)
- [Connection](https://apis.io/schemas/improvado/improvado-connection/)
- [ConnectionAccountPageV31](https://apis.io/schemas/improvado/improvado-connection-account-page-v31/)
- [CustomSettingOptionsRequest](https://apis.io/schemas/improvado/improvado-custom-setting-options-request/)
- [Dashboard](https://apis.io/schemas/improvado/improvado-dashboard/)
- [DataTableDetail](https://apis.io/schemas/improvado/improvado-data-table-detail/)
- [DeleteRoleResponse](https://apis.io/schemas/improvado/improvado-delete-role-response/)
- [DestinationConnection](https://apis.io/schemas/improvado/improvado-destination-connection/)
- [ExternalAuthLinkListItem](https://apis.io/schemas/improvado/improvado-external-auth-link-list-item/)
- [ExternalAuthLinksCreateRequest](https://apis.io/schemas/improvado/improvado-external-auth-links-create-request/)
- [ExternalAuthLinksCreateResponse](https://apis.io/schemas/improvado/improvado-external-auth-links-create-response/)
- [Extract](https://apis.io/schemas/improvado/improvado-extract/)
- [ExtractTemplate](https://apis.io/schemas/improvado/improvado-extract-template/)
- [ExtractTemplateCreateRequest](https://apis.io/schemas/improvado/improvado-extract-template-create-request/)
- [ExtractTemplatePreviewRequest](https://apis.io/schemas/improvado/improvado-extract-template-preview-request/)
- [ExtractTemplateValidationRequest](https://apis.io/schemas/improvado/improvado-extract-template-validation-request/)
- [Load](https://apis.io/schemas/improvado/improvado-load/)
- [MigrateWideExtractRequest](https://apis.io/schemas/improvado/improvado-migrate-wide-extract-request/)
- [PaginatedAccountList](https://apis.io/schemas/improvado/improvado-paginated-account-list/)
- [PaginatedAutomatedRecipeTemplateList](https://apis.io/schemas/improvado/improvado-paginated-automated-recipe-template-list/)
- …and 27 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Improvado Context](https://apis.io/jsonld/improvado/improvado-context/)

#### Overlays (17)

OpenAPI overlays, including conversational phrasing for each operation.

- [Improvado Accounts Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-accounts-api-phrasing-overlay/)
- [Improvado Agent Ask Overlay](https://apis.io/overlays/improvado/improvado-agent-ask-overlay/)
- [Improvado Authentication Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-authentication-api-phrasing-overlay/)
- [Improvado Automated Recipes Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-automated-recipes-api-phrasing-overlay/)
- [Improvado Data Source Connections Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-data-source-connections-api-phrasing-overlay/)
- [Improvado Data Sources Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-data-sources-api-phrasing-overlay/)
- [Improvado Data Tables Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-data-tables-api-phrasing-overlay/)
- [Improvado Destination Connections Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-destination-connections-api-phrasing-overlay/)
- [Improvado Destinations Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-destinations-api-phrasing-overlay/)
- [Improvado Extraction Templates Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-extraction-templates-api-phrasing-overlay/)
- [Improvado Extracts Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-extracts-api-phrasing-overlay/)
- [Improvado Iframe Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-iframe-api-phrasing-overlay/)
- [Improvado Loads Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-loads-api-phrasing-overlay/)
- [Improvado Recipes Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-recipes-api-phrasing-overlay/)
- [Improvado Roles Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-roles-api-phrasing-overlay/)
- [Improvado Webhooks Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-webhooks-api-phrasing-overlay/)
- [Improvado Workspaces Api Phrasing Overlay](https://apis.io/overlays/improvado/improvado-workspaces-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Improvado API Rules](https://apis.io/rules/improvado/improvado-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Improvado Authentication](https://apis.io/security/improvado/improvado-authentication/)
- [Improvado Domain Security](https://apis.io/security/improvado/improvado-domain-security/)
- [Improvado Trust Center](https://apis.io/security/improvado/improvado-trust-center/)
- [Improvado Vulnerability Disclosure](https://apis.io/security/improvado/improvado-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Improvado Scopes](https://apis.io/scopes/improvado/improvado-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Improvado Plans Pricing](https://apis.io/plans/improvado/improvado-plans-pricing/)
- [Improvado Price Estimates](https://apis.io/plans/improvado/improvado-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Improvado Rate Limits](https://apis.io/rate-limits/improvado/improvado-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Improvado Finops](https://apis.io/finops/improvado/improvado-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://improvado.io)
- [Documentation](https://developers.improvado.io/api)
- [Getting started](https://developers.improvado.io/introduction)
- [API reference](https://developers.improvado.io/api)
- [Pricing](https://improvado.io/pricing)
- [Sign up](https://improvado.io/register/talk-to-an-expert)
- [Support](https://improvado.io/help)
- [Changelog](https://developers.improvado.io/changelog)
- [Blog](https://improvado.io/blog)
- [Security](https://improvado.io/company-legal/responsible-disclosure-policy)
- [Compliance](https://trust.improvado.io)
- [Terms of service](https://improvado.io/legal/terms-of-use)
- [Privacy policy](https://improvado.io/company-legal/privacy-policy)
- [Status](https://status.improvado.io)

## API Evangelist rating

**Kin Score 67.0** — exemplar · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 59.3 |
| Contract governance | 18.2 |
| Operational transparency | 47.4 |
| Developer ergonomics | 71.4 |
| Access clarity | 92.1 |

**Agent readiness 56.5** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | yes |
| Agent Skills | yes |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | mostly (partial credit) |

**Regulatory alignment 45.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/improvado/](https://apis.io/providers/improvado/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Improvado: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/improvado/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
