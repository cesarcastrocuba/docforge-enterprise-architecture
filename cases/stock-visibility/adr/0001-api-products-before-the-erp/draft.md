# Expose orders and stock as API products in front of the ERP

2024-04-12
<a id="sec-context"></a>

# Context and Problem Statement

The unified commerce vision needs every channel to promise from one view of stock and every order to pass through one orchestration [1]. Today the channels reach orders and stock in whatever way each project chose: the ERP has 96 interfaces, 38% of Quillmere's 469 interfaces are batch files, and three channels compute available stock three ways [2]. The ERP reaches end of support within four years. How should new consumers — the order orchestration service, the storefront and app, marketplaces and carriers — read and create orders and stock, so that the ERP's retirement does not break them?

The forces:

- **Strategy.** Order Orchestration and stock visibility are differentiating capabilities, so Quillmere builds them [3].
- **ERP end of support.** Every new direct dependency on the ERP is work the ERP replacement will have to redo.
- **Consumers multiply.** Marketplaces and carriers are being added before the next peak; each new point-to-point interface adds to 469.
- **Ownership.** Orders belong to Commerce and stock to Supply Chain; one owner per business object is an enterprise principle [4].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- Consumers survive the ERP's replacement without change.
- One owner per exposed capability, in the domain that owns the data [5].
- Stock freshness of 60 seconds from a store sale [6].
- Time to connect a new consumer, today about six weeks [2].
- Cost and capacity of the teams in the first year.

<a id="sec-considered_options"></a>

# Considered Options

- Extend the ERP's interfaces for each new consumer
- Publish the ERP's system APIs through the gateway
- Expose orders and stock as domain API products in front of the ERP
- Buy a SaaS order management system with its own stock service

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Expose orders and stock as domain API products in front of the ERP", because it is the only option in which consumers depend on the enterprise's own model rather than on a system that is going away, and it puts ownership where the principles put it. Orders and Stock Availability become API products owned by Commerce and Supply Chain, published in the developer portal; the ERP stays behind them as one source among several, read by change data capture for stock and wrapped by the Orders API for orders, until it is replaced [5].

From this decision on, **no new consumer reads orders or stock from the ERP directly**. Existing direct interfaces are moved to the API products as the roadmap reaches them.

<a id="sec-consequences"></a>

## Consequences

- Good, because the storefront, the app, marketplaces and the orchestration service are untouched when the ERP is replaced: only what sits behind the API changes.
- Good, because stock gets one owner and one definition, and three channel calculations can be retired.
- Good, because a new consumer subscribes to a product in the portal instead of commissioning an interface.
- Bad, because the API products and the stock data product must be built and run as products, with teams that did not exist; the first year funds them [7].
- Bad, because change data capture from the ERP needs a licensed connector and the ERP team's time.
- Neutral, because the ERP's 96 interfaces do not disappear by this decision; they are retired as the ERP is, slice by slice.

<a id="sec-confirmation"></a>

## Confirmation

The design authority checks conformance in the tier-1 review of every initiative that touches orders or stock, through the architecture brief [4]. Evidence:

| Evidence | When | Expected |
| :--- | :--- | :--- |
| New interfaces to the ERP for order or stock consumers | Every design authority review | None |
| Consumers registered on the Orders and Stock Availability APIs | Quarterly | Orchestration, storefront, app and marketplaces by the end of 2025 |
| Online orders promised from the single stock view | Monthly | 80% by the end of 2025 |
| Lead time to connect a new consumer | Quarterly | About two weeks |

Review trigger: the ERP replacement selects a product whose own stock service could replace the data product, or a consumer cannot meet its objectives through the API.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Extend the ERP's interfaces for each new consumer

Add an interface, a report or a file to the ERP for every new consumer, as projects have done so far.

- Good, because each project knows how to do it, and nothing new has to be run.
- Bad, because it deepens dependence on a system reaching end of support; every interface is rebuilt when the ERP goes.
- Bad, because the ERP updates store stock once a day; raising the frequency would still miss 60 seconds [6].
- Bad, because the integration landscape keeps growing one interface at a time.

## Publish the ERP's system APIs through the gateway

Expose the ERP's own APIs as they are, with security and rate limits from the gateway.

- Good, because it is fast and adds management to what exists.
- Bad, because consumers learn the ERP's internal model; the handbook names this as a pitfall: system APIs exposed as enterprise APIs [5].
- Bad, because every consumer breaks when the ERP is replaced.

## Expose orders and stock as domain API products in front of the ERP

Build Orders and Stock Availability as products in the domain language, owned by Commerce and Supply Chain, with the ERP behind them.

- Good, because consumers depend on stable products and the ERP can be replaced behind them.
- Good, because each capability has one owner, aligned with the data domains [5].
- Bad, because it needs new product teams, a stock data product and change data capture.

## Buy a SaaS order management system with its own stock service

Replace order orchestration and stock with a SaaS product.

- Good, because it has the lowest acquisition cost of the options [7].
- Bad, because its five-year cost is the highest once integration and per-order fees are included [7].
- Bad, because Order Orchestration is differentiating, and the strategy builds where it differentiates.
- Neutral, because it remains an option for order capture capabilities that are not differentiating.

<a id="sec-more_information"></a>

# More Information

The architecture vision sets the target this decision serves; the data architecture specifies the stock data product; the interface specification specifies the Stock Availability API. The checkout of the *Solutions Architecture Handbook* builds within this decision: it calls Inventory and Payments, and the Order service owns orders [4].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 7.6: From Strategy to Architecture Vision at the Reference Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch07-strategy-and-business-motivation.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.7: Opening the Fulfilment Ecosystem to Carriers and Marketplaces*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 8.6: Building the Retailer's Capability Map*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch08-business-capability-modelling.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.2: Following One Decision from Strategy to Code*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.6: Funding and Tracking the Single Stock View*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
