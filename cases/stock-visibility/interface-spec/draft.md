# STOCK-AVAILABILITY-v1: Stock Availability API Product

*Interface control document for reading available stock by product, location and channel*

2025-01-24
<a id="sec-overview"></a>

# Overview and Parties

STOCK-AVAILABILITY-v1 is the API product through which every channel and partner reads Quillmere's available stock. It exposes the stock data product of the Supply Chain domain to the order orchestration service, the storefront and app, the store systems and marketplace partners [1]. It is one of the twelve API products of the first year, among them Orders, Products, Prices, Customers, Stores and Shipments, each owned by a team in its domain and published in the developer portal [1].

This document is the interface control document between the provider and its consumers. It is written for the teams that build consumers, and for the provider's team, who commit to what it states. Where the developer portal and this document differ, the OpenAPI contract decides.

- **Provider:** the stock data product team; the product owner is accountable for the contract, the supply chain director for the data.
- **Consumers:** registered by name in the API catalogue. Order orchestration is the critical consumer; its availability objective sets this product's.
- **Contract:** the OpenAPI specification at `contracts/stock-availability.yaml`.
- **Version:** 1.2.0, following Semantic Versioning 2.0.0.

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope"></a>

## Scope and purpose

The interface answers one question: how many units of a product can be promised now at a location, for a given channel. It does not reserve stock: reservations belong to order orchestration in the Commerce domain. It does not expose movements, the stock ledger or the quantities hidden by a channel rule.

The API is designed in the language of the information model, not of the systems behind it. Product and location identifiers are the enterprise identifiers; no ERP code, warehouse bin or store system key appears in it, so that consumers are untouched when the ERP is replaced [1].

<a id="sec-interaction"></a>

# Interaction Diagram

[Figure 1](#fig-promise) shows the order orchestration service promising a ship-from-store basket. One store's data is older than five minutes, so the API returns it as STALE and orchestration sources from another location [2].

<a id="fig-promise"></a>

![Order orchestration posts an availability query for two products at three locations; the gateway checks the token and forwards it; the stock data product answers with one store available, one out of stock and one stale; orchestration reserves at the available store.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Basket promise that skips a stale store

<a id="sec-operations"></a>

# Operations or Messages

The table is generated from the OpenAPI contract named in the front matter.

<a id="tbl-operations"></a>**Table 1.** Interface operations

| Method | Path | Summary | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| GET | /products/{product_id}/availability | Available stock of one product, by location, for one channel | 200 | 404, 422, 429 |
| POST | /availability-queries | Available stock of up to 50 products at up to 20 locations, for promising a basket | 200 | 422, 429 |

<a id="sec-op-product"></a>

## Read the availability of one product

`GET /products/{product_id}/availability?channel=click-and-collect` returns, for each location of the channel or for up to 20 named ones, the units available under the channel's rule, a status and the age of the location's data. The storefront calls it on product pages; store systems call it for click and collect.

```json
{ "product_id": "P-104233", "channel": "click-and-collect", "rule_version": "cc-7",
  "locations": [ { "location_id": "S-0412", "available": 6, "status": "AVAILABLE", "data_age_seconds": 21 },
                 { "location_id": "S-0102", "available": 3, "status": "STALE", "data_age_seconds": 412 } ] }
```

<a id="sec-op-query"></a>

## Query availability for a basket

`POST /availability-queries` returns availability for up to 50 products at up to 20 locations in one call. Order orchestration uses it to promise and source a whole basket; marketplaces use it to refresh their listings.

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
| `data_age_seconds` | integer | Age of the newest event from the location |
| `rule_version` | string | Version of the channel stock rule applied |

A consumer must treat `STALE` as not promisable, whatever `available` says; the figure is returned for diagnosis only. A consumer must ignore fields it does not know, and treat an unknown `status` as `STALE`.

<a id="sec-errors"></a>

# Errors

Errors are returned as RFC 9457 problem details (`application/problem+json`).

<a id="tbl-stock-errors"></a>**Table 3.** Errors and consumer actions

| Status | Meaning | Consumer action |
| :--- | :--- | :--- |
| 404 | The product is not in the PIM or not sold in the channel | Do not show availability; do not retry |
| 422 | The request failed validation, for example more than 50 products | Fix the request |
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

The handbook requires availability matching the orchestration service, and freshness of 60 seconds from a store sale [3]; the figures below are illustrative [2].

<a id="tbl-stock-sla"></a>**Table 4.** Service levels

| Requirement | Target | Measured by |
| :--- | :--- | :--- |
| Availability | 99.9% per month | Gateway success rate, per consumer |
| Latency | p95 150 ms for a product, 400 ms for a 50-product query | Gateway histogram per operation |
| Throughput | 1,500 requests per second at peak | Load test before each peak season |
| Freshness | A store sale changes `available` within 60 seconds | Data product freshness monitor |
| Rate limit | Storefront 1,000/s; orchestration 400/s; each partner 20/s | Gateway quota reports |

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
| 1.2.0 | 2025-01-24 | STALE status and data age per location, after the first busy weekend; rule version in every response |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API strategy and API products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
2. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A single view of stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
