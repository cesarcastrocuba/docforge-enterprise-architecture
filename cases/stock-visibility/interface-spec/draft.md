# STOCK-AVAILABILITY-v1: Stock Availability API Product

*Interface control document for reading available stock by product, location and channel*

2025-03-28
<a id="sec-overview"></a>

# Overview and Parties

STOCK-AVAILABILITY-v1 is the API product through which every channel and partner reads Quillmere's available stock. It exposes the stock data product of the Supply Chain domain to the order orchestration service, the storefront and app, the store systems and marketplace partners [1]. It is one of the twelve API products of the first year, among them Orders, Products, Prices, Customers, Stores and Shipments, each owned by a team in its domain and published in the developer portal [1].

This document is the interface control document between the provider and its consumers. It is written for the teams that build consumers, and for the provider's team, who commit to what it states. Where the developer portal and this document differ, the OpenAPI contract decides.

- **Provider:** the stock data product team; the product owner is accountable for the contract, the supply chain director for the data.
- **Consumers:** registered by name in the API catalogue. Order orchestration is the critical consumer; its availability objective sets this product's.
- **Contract:** the OpenAPI specification at `contracts/stock-availability.yaml`.
- **Version:** 1.3.0, following Semantic Versioning 2.0.0.

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope"></a>

## Scope and purpose

The interface answers one question: how many units of a product can be promised now at a location, for a given channel. It does not reserve stock: order orchestration in the Commerce domain owns reservations, and the figures returned here already have them subtracted. It does not expose movements, the stock ledger or the quantities hidden by a channel rule.

The API is designed in the language of the information model, not of the systems behind it. Product and location identifiers are the enterprise identifiers; no ERP code, warehouse bin or store system key appears in it, so that consumers are untouched when the ERP is replaced [1].

<a id="sec-interaction"></a>

# Interaction Diagram

[Figure 1](#fig-promise) shows the order orchestration service promising a ship-from-store basket. Its sourcing rules first choose the candidate stores near the customer, 20 at most, and only those are queried. One store's data is older than five minutes, so the API returns it as STALE and orchestration sources from another location [2].

<a id="fig-promise"></a>

![Order orchestration posts an availability query for two products at three locations; the gateway checks the token and forwards it; the stock data product answers with one store available, one out of stock and one stale; orchestration reserves at the available store.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Basket promise that skips a stale store

<a id="sec-operations"></a>

# Operations or Messages

The table is generated from the OpenAPI contract named in the front matter.

<a id="tbl-operations"></a>**Table 1.** Interface operations

| Method | Path | Summary | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| GET | /products/{product_id}/availability | Available stock of one product, by location, for one channel | 200 | 401, 403, 404, 422, 429, 503 |
| POST | /availability-queries | Available stock of up to 50 products at up to 20 locations, for promising a basket | 200 | 401, 403, 422, 429, 503 |

<a id="sec-op-product"></a>

## Read the availability of one product

`GET /products/{product_id}/availability?channel=click-and-collect` returns, for each location of the channel or for up to 20 named ones, the units available under the channel's rule, a status and the age of the location's data. The storefront calls it on product pages; store systems call it for click and collect.

```json
{ "product_id": "P-104233", "channel": "click-and-collect",
  "rule_version": "cc-7",
  "locations": [
    { "location_id": "S-0412", "available": 6,
      "status": "AVAILABLE", "data_age_seconds": 21,
      "closes_at": "2025-03-28T20:00:00+01:00" },
    { "location_id": "S-0102", "available": 3,
      "status": "STALE", "data_age_seconds": 412 } ] }
```

<a id="sec-op-query"></a>

## Query availability for a basket

`POST /availability-queries` returns availability for up to 50 products at up to 20 locations in one call. Order orchestration uses it to promise and source a whole basket; marketplaces use it to refresh their listings. The caller must name the locations: a query over all 180 stores is refused with 422, because no basket is sourced from 180 stores and the answer would miss the latency objective. Both operations only read, so they are idempotent and a consumer may repeat them after a timeout; `POST` is used here because the query does not fit a URL.

<a id="sec-data_model"></a>

# Data Model

<a id="tbl-stock-fields"></a>**Table 2.** Response fields

| Field | Type | Rule |
| :--- | :--- | :--- |
| `product_id` | string | Enterprise product identifier from the PIM |
| `location_id` | string | Enterprise location identifier from the location master |
| `channel` | string | `web-delivery`, `click-and-collect`, `ship-from-store`, `marketplace` or `store` |
| `available` | integer | Units that can be promised now under the channel's rule; never negative |
| `status` | string | `AVAILABLE`, `OUT_OF_STOCK` or `STALE` |
| `data_age_seconds` | integer | Age of the newest complete heartbeat from the location |
| `closes_at` | string or null | Optional. The store's next closing time; null while it is closed, absent for a distribution centre |
| `rule_version` | string | Version of the channel stock rule applied |

A consumer must treat `STALE` as not promisable, whatever `available` says; the figure is returned for diagnosis only. Every location sends a heartbeat each 60 seconds with the sequence number of its last movement, so a closed store reports a low age and a stalled publisher becomes `STALE` after 300 seconds; a fresh answer is therefore no proof that the store is open. For that the consumer reads `closes_at`. The opening hours stay mastered in the store system and the data product publishes them; what to do with a store about to close is the consumer's rule, and order orchestration leaves out a store within an hour of closing [3] [2]. A consumer must ignore fields it does not know, and treat an unknown `status` as `STALE`.

<a id="sec-errors"></a>

# Errors

Errors are returned as RFC 9457 problem details (`application/problem+json`).

<a id="tbl-stock-errors"></a>**Table 3.** Errors and consumer actions

| Status | Meaning | Consumer action |
| :--- | :--- | :--- |
| 401 | No valid access token | Obtain a new token; alert when it repeats |
| 403 | The client lacks the scope or is not registered for the channel | Do not retry; ask the product owner for access |
| 404 | The product is not in the PIM or not sold in the channel | Do not show availability; do not retry |
| 422 | The request failed validation, for example more than 50 products or no location in a basket query | Fix the request |
| 429 | The client's rate limit is reached | Wait for `Retry-After` |
| 503 or timeout | The product cannot answer now | Orchestration: hold the order for retry, never promise from a cache older than five minutes; storefront: show "check availability in store" |

<a id="sec-security"></a>

# Security

- **Authentication.** OAuth 2.0 client credentials through the enterprise identity service; each consumer has its own client.
- **Authorization.** The `stock.read` scope, limited to the channels a client is registered for; a marketplace partner sees only the marketplace channel and the products it lists.
- **Transport.** TLS 1.2 or later; partners reach the API only through the partner edge of the API management gateway.
- **Data.** No personal data crosses this interface. Quantities hidden by a channel rule are never returned.

<a id="sec-nfr_sla"></a>

# Non-Functional Requirements and SLA

The handbook requires availability matching the orchestration service, and freshness of 60 seconds from a store sale [4]; the figures below are illustrative [2].

<a id="tbl-stock-sla"></a>**Table 4.** Service levels

| Requirement | Target | Measured by |
| :--- | :--- | :--- |
| Availability | 99.9% per month | Gateway success rate, per consumer |
| Latency | p95 150 ms for a product, 400 ms for a 50-product query | Gateway histogram per operation |
| Throughput | 2,500 requests per second at peak, the sum of all quotas; the storefront and app are expected to need 1,500 | Load test before each peak season |
| Freshness | A store sale changes `available` within 60 seconds | Data product freshness monitor |
| Rate limit | Storefront and app 1,800/s; orchestration 400/s; store systems 100/s; each partner 20/s, for up to ten partners | Gateway quota reports |

<a id="tbl-stock-ownership"></a>**Table 5.** Ownership

| Ownership | Provider | Consumer |
| :--- | :--- | :--- |
| Operational owner | Stock data product team, on call | Each consumer team |
| Change notification | 90 days before a breaking change | Contract tests in every build |
| Support | Developer portal, then the product team's channel | — |

<a id="sec-versioning"></a>

# Versioning and Deprecation

The major version is in the path (`/stock/v1`). Adding an optional field, a channel or a status is a minor change; consumers ignore unknown fields and treat unknown statuses as STALE. A breaking change is a new major version, run alongside the old one for at least six months, and announced 90 days ahead to every registered consumer [2].

<a id="sec-change_log"></a>

# Change Log

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2024-06-14 | Product availability by location for the minimum viable product region |
| 1.1.0 | 2024-10-04 | Batch query for basket promising; marketplace channel |
| 1.2.0 | 2025-01-24 | STALE status and data age per location, measured on heartbeats, after the first busy weekend; rule version in every response |
| 1.3.0 | 2025-03-28 | Optional field `closes_at` per store, after the first week of ship from store in every store |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
2. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
