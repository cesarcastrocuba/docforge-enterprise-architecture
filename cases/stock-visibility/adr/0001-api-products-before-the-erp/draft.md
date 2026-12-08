---
title: "Expose orders and stock as API products in front of the ERP"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2024-04-12"
decision_makers:
  - "Design authority"
  - "Chief information officer"
consulted:
  - "Commerce and supply chain domain architects"
  - "ERP team lead"
  - "Integration enablement team"
  - "Head of marketplace"
informed:
  - "Checkout, storefront and app teams"
  - "Marketplace and carrier partners"
tags:
  - "integration"
  - "api"
  - "erp"
language: "en"
---

# Context and Problem Statement {#sec-context}

The unified commerce vision needs every channel to promise from one view of stock and every order to pass through one orchestration [@stock-handbook-7-6]. Today the channels reach orders and stock in whatever way each project chose: the ERP has 96 interfaces, 38% of Quillmere's 469 interfaces are batch files, and three channels compute available stock three ways [@stock-handbook-12-7]. The ERP reaches end of support within four years. How should new consumers — the order orchestration service, the storefront and app, marketplaces and carriers — read and create orders and stock, so that the ERP's retirement does not break them?

The forces:

- **Strategy.** Order Orchestration and stock visibility are differentiating capabilities, so Quillmere builds them [@stock-handbook-8-6].
- **ERP end of support.** Every new direct dependency on the ERP is work the ERP replacement will have to redo.
- **Consumers multiply.** Marketplaces and carriers are being added before the next peak; each new point-to-point interface adds to 469.
- **Ownership.** Orders belong to Commerce and stock to Supply Chain; one owner per business object is an enterprise principle [@stock-handbook-a2].

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- Consumers survive the ERP's replacement without change.
- One owner per exposed capability, in the domain that owns the data [@stock-handbook-12-3].
- Stock freshness of 60 seconds from a store sale [@stock-handbook-10-8].
- Time to connect a new consumer, today about six weeks [@stock-handbook-12-7].
- Cost and capacity of the teams in the first year.

# Considered Options {#sec-considered_options}

- Extend the ERP's interfaces for each new consumer
- Publish the ERP's system APIs through the gateway
- Expose orders and stock as domain API products in front of the ERP
- Buy a SaaS order management system with its own stock service

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Expose orders and stock as domain API products in front of the ERP", because it is the only option in which consumers depend on the enterprise's own model rather than on a system that is going away, and it puts ownership where the principles put it. Orders and Stock Availability become API products owned by Commerce and Supply Chain, published in the developer portal; the ERP stays behind them as one source among several, read by change data capture for stock and wrapped by the Orders API for orders, until it is replaced [@stock-handbook-12-3].

From this decision on, **no new consumer reads orders or stock from the ERP directly**. Existing direct interfaces are moved to the API products as the roadmap reaches them.

## Consequences {#sec-consequences}

- Good, because the storefront, the app, marketplaces and the orchestration service are untouched when the ERP is replaced: only what sits behind the API changes.
- Good, because stock gets one owner and one definition, and three channel calculations can be retired.
- Good, because a new consumer subscribes to a product in the portal instead of commissioning an interface.
- Bad, because the API products and the stock data product must be built and run as products, with teams that did not exist; the first year funds them [@stock-handbook-17-6].
- Bad, because change data capture from the ERP needs a licensed connector and the ERP team's time.
- Neutral, because the ERP's 96 interfaces do not disappear by this decision; they are retired as the ERP is, slice by slice.

## Confirmation {#sec-confirmation}

The design authority checks conformance in the tier-1 review of every initiative that touches orders or stock, through the architecture brief [@stock-handbook-a2]. Evidence:

| Evidence | When | Expected |
| :--- | :--- | :--- |
| New interfaces to the ERP for order or stock consumers | Every design authority review | None |
| Consumers registered on the Orders and Stock Availability APIs | Quarterly | Orchestration, storefront, app and marketplaces by the end of 2025 |
| Online orders promised from the single stock view | Monthly | 80% by the end of 2025 |
| Lead time to connect a new consumer | Quarterly | About two weeks |

Review trigger: the ERP replacement selects a product whose own stock service could replace the data product, or a consumer cannot meet its objectives through the API.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Extend the ERP's interfaces for each new consumer

Add an interface, a report or a file to the ERP for every new consumer, as projects have done so far.

- Good, because each project knows how to do it, and nothing new has to be run.
- Bad, because it deepens dependence on a system reaching end of support; every interface is rebuilt when the ERP goes.
- Bad, because the ERP updates store stock once a day; raising the frequency would still miss 60 seconds [@stock-handbook-10-8].
- Bad, because the integration landscape keeps growing one interface at a time.

## Publish the ERP's system APIs through the gateway

Expose the ERP's own APIs as they are, with security and rate limits from the gateway.

- Good, because it is fast and adds management to what exists.
- Bad, because consumers learn the ERP's internal model; the handbook names this as a pitfall: system APIs exposed as enterprise APIs [@stock-handbook-12-3].
- Bad, because every consumer breaks when the ERP is replaced.

## Expose orders and stock as domain API products in front of the ERP

Build Orders and Stock Availability as products in the domain language, owned by Commerce and Supply Chain, with the ERP behind them.

- Good, because consumers depend on stable products and the ERP can be replaced behind them.
- Good, because each capability has one owner, aligned with the data domains [@stock-handbook-12-3].
- Bad, because it needs new product teams, a stock data product and change data capture.

## Buy a SaaS order management system with its own stock service

Replace order orchestration and stock with a SaaS product.

- Good, because it has the lowest acquisition cost of the options [@stock-handbook-17-6].
- Bad, because its five-year cost is the highest once integration and per-order fees are included [@stock-handbook-17-6].
- Bad, because Order Orchestration is differentiating, and the strategy builds where it differentiates.
- Neutral, because it remains an option for order capture capabilities that are not differentiating.

# More Information {#sec-more_information}

The architecture vision sets the target this decision serves; the data architecture specifies the stock data product; the interface specification specifies the Stock Availability API. The checkout of the *Solutions Architecture Handbook* builds within this decision: it calls Inventory and Payments, and the Order service owns orders [@stock-handbook-a2].
