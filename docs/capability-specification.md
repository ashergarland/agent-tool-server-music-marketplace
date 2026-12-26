# Music Marketplace capability specification

This is an inventory of observed behavior, not an approved product decision or a released
dependency. It follows the advisory
[Platform documentation pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
and uses the
[capability example](https://github.com/ashergarland/agent-tool-server-template/blob/ea7c240097b54c395f0da9812bcf33a639d2bf28/docs/capability-specification.md)
for structure. The Music Marketplace maintainers own these local rules; Discogs owns its API and
terms. Reviewed base: `3e6537bedbf83d4885890b8d0d64ccf9c33523bb`; package metadata says `0.1.0`.
Neither establishes a released or deployed version.

All rules below have **lifecycle: unassigned**: no owner approval of intended status is established.
Lifecycle (`unassigned`, `proposed`, `supported`, `deprecated`, `retired`) is independent of
evidence (`verified`, `partial`, `missing`). All evidence here is **partial**: source and
representative tests exist, but tests use fakes or mocks and do not prove live Discogs behavior,
deployment, permission, or owner intent. Only the owner can approve intent and lifecycle. Keep IDs
stable; for a breaking replacement retain the old rule and status, assign a new ID and link both.
All examples below are synthetic and offline; IDs and prices are illustrative.

## Coverage map

| Surface                                                             | Rule and controlling contract                                                                                                                                      | Representative evidence and gap                                                                                                                                                                   |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Four searches, four exact getters, master versions; normalized data | [MUSIC-CATALOG-001](#music-catalog-001--search-and-retrieve-catalog-data); [tool schemas](../src/tools/definitions.ts), [provider types](../src/provider/types.ts) | [Provider tests](../tests/unit/discogs.test.ts), [registry tests](../tests/unit/registry.test.ts); no live provider evidence                                                                      |
| Barcode and catalogue-number/label identification                   | [MUSIC-MATCH-001](#music-match-001--identify-a-release); [tool schema](../src/tools/definitions.ts)                                                                | [Service tests](../tests/unit/services.test.ts); incomplete scoring and transport boundary coverage                                                                                               |
| Compare explicit pressings                                          | [MUSIC-COMPARE-001](#music-compare-001--compare-pressings); [tool schema](../src/tools/definitions.ts)                                                             | [Service tests](../tests/unit/services.test.ts); incomplete boundary coverage                                                                                                                     |
| Marketplace statistics and known listings                           | [MUSIC-MARKET-001](#music-market-001--read-gated-marketplace-data); [tool schemas](../src/tools/definitions.ts)                                                    | [Provider](../tests/unit/discogs.test.ts), [service](../tests/unit/services.test.ts), [HTTP](../tests/integration/http.test.ts) tests; no live data or permission evidence                        |
| HTTP, MCP, configuration, failures and read-only boundary           | [MUSIC-ACCESS-001](#music-access-001--transport-and-operating-boundaries); [configuration schema](../src/config/index.ts), [registry](../src/tools/registry.ts)    | [HTTP](../tests/integration/http.test.ts), [MCP](../tests/unit/mcp.test.ts), [config](../tests/unit/config.test.ts), [guardrails](../tests/unit/guardrails.test.ts); no deployed end-to-end proof |
| Local metadata and discovery                                        | [MUSIC-DISCOVERY-001](#music-discovery-001--metadata-and-discovery-boundaries); [local validator](../scripts/validate-metadata.ts)                                 | Validation checks local shapes only; no catalog submission or registry registration verified                                                                                                      |

Unless stated otherwise, each rule's owner, lifecycle, evidence and revision are as above. The
[definitions](../src/tools/definitions.ts) are the controlling machine-readable tool contracts;
the generated schemas exposed by `/tools` and OpenAPI derive from them. Tests are evidence rather
than independent authority. Observed effects include outbound Discogs reads; none of the current
tools performs a marketplace or collection write.

## MUSIC-CATALOG-001 — Search and retrieve catalog data

**Scope and prerequisites:** All IDs below are positive integers. Search `query` and optional text
filters are trimmed, nonempty strings of at most 200 characters. `page` and `perPage` each default
to 1 and 25 respectively and must be integers from 1 to 100. Optional `year` is an integer from
1800 to 2200. Calls need the provider configuration in
[MUSIC-ACCESS-001](#music-access-001--transport-and-operating-boundaries).

| Tool                                              | Input beyond pagination                                                                                 | Observed result                                      |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `discogs_search_artists`, `discogs_search_labels` | `query`                                                                                                 | Artist or label candidates                           |
| `discogs_search_masters`                          | `query`; optional `artist`, `title`, `country`, `year`, `format`                                        | Master candidates                                    |
| `discogs_search_releases`                         | `query`; optional `artist`, `title`, `label`, `catalogueNumber`, `barcode`, `country`, `year`, `format` | Release candidates, not an identified pressing       |
| `discogs_get_artist`, `discogs_get_label`         | `artistId` or `labelId`                                                                                 | Artist with aliases or label with optional parent    |
| `discogs_get_master`                              | `masterId`                                                                                              | Master with `mainReleaseId`, artists and tracklist   |
| `discogs_list_master_versions`                    | `masterId`; optional `country`, `label`, `format`, `released` (trimmed, 1–20 characters)                | Paginated release candidates belonging to the master |
| `discogs_get_release`                             | `releaseId`                                                                                             | Pressing-level release metadata                      |

A master groups versions; its main release reference does not identify a caller's physical pressing.
Release details include artists, label credits and catalogue numbers, format details, identifiers
(including barcodes), tracklist and optional community information. Search and version pages have
items, pagination and source metadata. Exact objects have source metadata; individual summary
items have resource URLs. The provider normalizes source URL, retrieval time and attribution,
omits some unavailable optional fields, and does not return images. Compare the
[schemas](../src/tools/definitions.ts), [provider mappings](../src/provider/discogs.ts) and
[catalog service](../src/services/catalog.ts). The README's “every normalized result” attribution
statement should be read at the source-bearing object or page level: comparison wraps releases and
does not itself have a top-level `source`.

**Effects, failure and recovery:** Reads can reach Discogs. Invalid inputs are rejected by the
registry; correct them and retry. A missing resource or upstream failure does not establish that
another candidate is the correct release; use the failure guidance in MUSIC-ACCESS-001.

**Acceptance examples:**

- `discogs_search_releases` with `{ "query": "Synthetic Album" }` requests page 1 with 25
  results; an empty page is valid and does not select a pressing.
- `discogs_get_master` with `{ "masterId": 10 }` can return `mainReleaseId: 1`; this is not proof
  that a physical item is release 1. `discogs_get_release` with `{ "releaseId": 0 }` is
  `bad_request`, not a master lookup.

**Gaps / decisions:** [Mock provider tests](../tests/unit/discogs.test.ts) cover representative
mapping, not all optional and malformed fields or live provider semantics. Maintainers must decide
whether to approve these observed semantics and how broadly source attribution is required.

## MUSIC-MATCH-001 — Identify a release

**Scope and prerequisites:** `discogs_identify_release` accepts the optional search filters above
but requires a barcode, or both `catalogueNumber` and `label`. It searches page 1 for at most ten
results and fetches at most ten release details; it does not search masters or prove completeness.
[Identification source](../src/services/identification.ts) and the
[tool schema](../src/tools/definitions.ts) control the observation.

**Observable result:** Supplied and actual values are NFKD-normalized, lowercased and stripped of
non-letter/non-number characters for equality. Barcode contributes +70, catalogue number +45,
label +30, and each of country, year, format, artist and title +10; a conflict subtracts the same
weight, while missing data is recorded without a penalty. Nonpositive candidates are removed.
Candidates are sorted by descending score then ascending release ID. A single conflict-free
candidate scoring at least 70 and ahead of the next is `unique_match`; otherwise a credible
candidate or more than one positive candidate is `ambiguous`, and remaining cases are `no_match`.
The result includes scores, confidence, matched/conflicting/missing fields, reason codes, source
and a disclaimer. A `unique_match` is a metadata result, not authentication, ownership,
completeness or value.

**Effects, failures and recovery:** One search plus bounded detail reads can reach the provider.
Missing prerequisite evidence is `bad_request`; supply barcode or catalogue number **and** label.
Upstream failures propagate instead of returning a partial identification; retry as appropriate.
For ambiguous or no-match results, collect better evidence rather than treating a candidate as
confirmed.

**Acceptance examples:**

- Given one synthetic candidate with barcode `111` and no other positive candidates, input
  `{ "barcode": "111" }` yields `unique_match` with a score of 70.
- Two candidates with barcode `111` yield `ambiguous`; a single barcode match with conflicting
  supplied country yields `no_match`, not a unique match. `{ "title": "Synthetic Album" }`
  is rejected as `bad_request`.

**Gaps / decisions:** [Service tests](../tests/unit/services.test.ts) cover barcode unique, tied,
conflicting and no-match cases; they do not establish all weights, catalogue/label combinations,
ten-result truncation or live recall. Owner approval of thresholds, conflict handling and the
meaning of `unique_match` remains open. Missing fields are not conflicts; high confidence is not
proof of a physical pressing.

## MUSIC-COMPARE-001 — Compare pressings

**Scope and result:** `discogs_compare_pressings` takes two to five distinct positive `releaseIds`,
fetches each exact release, and compares catalogue numbers, barcodes, country, year, labels,
formats and identifiers. Arrays compare after sorting; if any value is null or an empty array,
`equal` is null (unknown), not false. Other values compare exactly. See
[comparison source](../src/services/comparison.ts) and the [schema](../src/tools/definitions.ts).
The result contains releases, differences and a disclaimer; it does not authenticate or value items.

**Effects, failures and recovery:** Each ID can cause a provider read. Invalid count, duplicates
or invalid IDs produce `bad_request` at the registry; supply distinct release IDs. A failed
detail read fails the comparison rather than producing a partial result.

**Acceptance examples:**

- Synthetic releases 1 and 2 with countries `US` and `UK` produce a country difference with
  `equal: false`.
- If release 2 has no country, `equal: null`; `{ "releaseIds": [1, 1] }` is rejected rather
  than compared.

**Gaps / decisions:** [Service tests](../tests/unit/services.test.ts) cover a country difference
and unknown fields. Array ordering, duplicate IDs and all count bounds need explicit domain or
registry boundary tests; owner approval of equality semantics remains open.

## MUSIC-MARKET-001 — Read gated marketplace data

**Scope and prerequisites:** `discogs_get_marketplace_stats` takes a positive `releaseId` and
optional three-uppercase-letter `currency`; `discogs_get_marketplace_listing` takes a positive
known `listingId`, not a search query. `DISCOGS_MARKETPLACE_STATS_ENABLED` and
`DISCOGS_MARKETPLACE_LISTINGS_ENABLED` independently default to false. With the appropriate flag
enabled, stats return `numberForSale`, optional `lowestPrice`, source and disclaimer; a listing
returns its release, condition, price, source and disclaimer. See
[schemas](../src/tools/definitions.ts), [service](../src/services/marketplace.ts) and
[provider](../src/provider/discogs.ts).

**Effects, failures and recovery:** Enabled calls read Discogs; disabled calls return
`feature_disabled` without a marketplace provider call. Do not enable a flag merely to recover:
obtain the required permission first, as described in the [deployment runbook](deployment.md).
An invalid ID or currency is `bad_request`; correct the input. Listings and asking prices can
change or disappear. They are not completed sales, historical sales or valuations.

**Acceptance examples:**

- With stats enabled and a synthetic upstream response of two offers with lowest price USD 12.50,
  `{ "releaseId": 1, "currency": "USD" }` can return `numberForSale: 2` and that asking price.
- With listings disabled, `{ "listingId": 5 }` returns `feature_disabled`, not a listing;
  lowercase `usd` is invalid for stats even if its flag is enabled.

**Gaps / decisions:** [Mock provider tests](../tests/unit/discogs.test.ts) cover mappings;
[service tests](../tests/unit/services.test.ts) and [HTTP tests](../tests/integration/http.test.ts)
cover the disabled stats path. Listing-disabled, currency boundaries, live availability and
redistribution permission are not established by those tests. Owner and Discogs decisions remain
open; flags do not themselves grant permission.

## MUSIC-ACCESS-001 — Transport and operating boundaries

**Scope and prerequisites:** [HTTP](../src/server/http.ts) exposes public `GET /health`,
`/version` and `/openapi.json`; `GET /tools`, `POST /tools/:toolName` and GET/POST/DELETE `/mcp`
are authenticated and rate-limited. OpenAPI is a description, not a separate transport. MCP also
has a [stdio launcher](../src/mcp/stdio.ts), which forces development and disabled caller auth;
it still requires Discogs configuration. Do not infer hosted authentication from stdio.

The [configuration schema](../src/config/index.ts) requires `DISCOGS_TOKEN` and a User-Agent of
at least ten characters. Caller API-key auth defaults on and requires keys of at least 32
characters; production disallows disabled auth and requires the official Discogs API origin.
Discogs timeout defaults to 10 seconds, retries to 2, outbound budget to 60, and both cache TTLs
to zero. HTTP rate limit defaults to 120 per 60 seconds. Marketplace flags default off.
[Deployment guidance](deployment.md) describes approval and operational prerequisites; defaults
and bounds are controlled by the linked schema, not this summary.

**Observable results and effects:** HTTP tool success wraps `tool`, `requestId`, and `result`;
MCP returns text and structured content. HTTP errors carry code, message, retryability and request
ID; MCP tool errors return `isError` and a code/message. Invalid input is `bad_request`; unknown
tool/resource is `not_found`; unauthorized caller is `unauthorized`; quota exhaustion is
`rate_limited`; provider failures can be `upstream_error`. Correct input or credentials, wait
for quota/reset and retry retryable failures, or inspect provider configuration; do not assume a
failed read is a negative catalog match. See [errors](../src/errors.ts),
[HTTP error handling](../src/server/errors.ts), and [provider](../src/provider/discogs.ts).
Reads can use outbound requests and optional in-process caching; they do not change Discogs data.

The current registry exposes only read tools. The separate
[mutation guardrail](../src/services/guardrails.ts) permits dry-run and otherwise checks
enablement and, when configured, confirmation; it does not make any current tool a write tool.
[Guardrail tests](../tests/unit/guardrails.test.ts) exercise that helper, not an end-to-end write.

**Acceptance examples:**

- With valid caller authorization and a fake provider, HTTP `POST /tools/discogs_get_release`
  with `{ "releaseId": 1 }` returns a result containing release 1.
- With no caller key, `GET /tools` returns 401 in API-key mode; in production, disabled auth
  fails configuration rather than opening the endpoint.

**Gaps / decisions:** [HTTP tests](../tests/integration/http.test.ts),
[MCP tests](../tests/unit/mcp.test.ts), [OpenAPI tests](../tests/unit/openapi.test.ts) and
[configuration tests](../tests/unit/config.test.ts) cover samples, not complete transport parity,
live authentication, distributed quotas or deployment. The stdio override and MCP error
presentation warrant owner review. Permissions and release readiness remain unverified.

## MUSIC-DISCOVERY-001 — Metadata and discovery boundaries

**Scope and result:** The local [validator](../scripts/validate-metadata.ts) checks selected shapes
in [`server.json`](../server.json) and the
[legacy wrapper example](../examples/central-registry-entry.json). Passing it does not prove a
package exists, a remote is running, external schema conformance, registration or publication.
The [standalone source catalog](https://github.com/ashergarland/agent-tool-server-registry/blob/6fa7d51c1b4186688255905ac7ad3f08c0f377fa/CONTRIBUTING.md)
has its own owner and discovery-only entry contract; it is distinct from the Platform Registry.
The legacy wrapper is not a direct submission to either catalog.

**Effects, failures and recovery:** The local validator reads local JSON and reports invalid shapes;
it does not submit or register anything. Correct local metadata and independently follow the
appropriate owner's current contract and review process.

**Acceptance examples:**

- A locally valid synthetic wrapper with an ID, repository URL, `serverMetadata` and categories
  can pass the local shape check; that is not evidence of catalog registration.
- A wrapper missing `serverMetadata` fails this local validator; adding that field does not make
  it a valid standalone source-catalog submission.

**Gaps / decisions:** The validator checks a local subset, not the standalone catalog or Platform
Registry contract. No external registration, released package, version pin or readiness is verified;
cross-repository owners must decide any future migration.
