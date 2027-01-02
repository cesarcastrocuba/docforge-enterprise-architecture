# One view of stock, from strategy to code

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 7.6)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is a mid-size omnichannel retailer of food and everyday
goods *(assumed)*. It sells through about 180 own stores, a web shop, a
mobile app, a call centre and a marketplace channel *(handbook A.1)*. Revenue is
about EUR 2.6 billion a year, of which about 14% was online when the strategy
started; the group employs about 7,200 people, about 380 of them in technology
*(assumed; technology staff, handbook 20.6)*.

At the start of its three-year strategy, which runs from 2024 to 2026 *(assumed)*,
Quillmere ran about 150 applications, a legacy ERP reaching end of support, an owned
primary data centre with a colocated secondary site and a growing cloud estate
*(handbook A.1)*. The online checkout of the *Solutions* and *Software Architecture*
case sites belongs to a separate example company, not to Quillmere. Its architecture
practice is federated: a core team of three, with domain architects for commerce,
merchandising and supply chain *(handbook 2.6)*.

## 2. Business context and drivers

- **The board chose where to compete.** The strategy competes on delivery reliability
  and stock availability and builds only where the retailer differentiates
  *(handbook 7.6)*.
- **Online growth is the first goal.** The board wants online sales doubled within
  the strategy, 80% of online orders promised from a single view of stock and
  technology cost per order down 20% *(handbook 7.6)*.
- **Orders are lost between channels and the ERP.** Stock is mastered in the ERP and
  updated from stores once a day; three channels calculate available stock in three
  ways; the sourcing stage of the "Fulfil order" value stream receives correct stock
  data only 72% of the time *(handbook 10.8)*.
- **Customers feel it.** 6.5% of online orders are cancelled for lack of stock, and a
  ship-from-store order takes about 52 hours from placement to delivery *(handbook 9.6, 17.6)*.
- **The ERP is running out of time.** It reaches end of support within four years, so
  anything built on its internal structures will have to be rebuilt *(handbook 10.8,
  17.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Stock master | The ERP holds distribution-centre stock and the stock ledger; stores send their movements once a day *(handbook 10.8)* |
| Available stock | Calculated three ways, by the web shop, the store systems and the marketplace connector *(handbook 10.8)* |
| Order capture | Four applications: the checkout, the store point of sale, a marketplace connector and a call-centre tool, each with its own validation rules *(handbook 8.6)* |
| Order orchestration | Sourcing rules embedded in the ERP; capability maturity 1 *(handbook 8.6)* |
| Integration | 469 interfaces, 38% of them batch files; 96 of them into the ERP *(handbook 12.7)* |
| Spend | 22% of Order Management application spend goes on the four capture applications *(handbook 8.6)* |
| Hosting | Owned data centre and a colocated secondary site; Azure for new commerce workloads *(assumed provider)* |

## 4. The problem

The strategy names stock availability as a reason customers choose Quillmere, but no
one in the company can say how much stock is available to promise at a given moment.
The storefront promises from a nightly file with safety buffers, store staff keep
their own buffers, and the ERP's sourcing logic cannot be changed without its
vendor. When the board asked where the online growth target would need investment,
nobody could answer with evidence *(handbook 8.6)*.

The chief operating officer's question: *what do we have to build, in what order, so
that an online customer is promised stock that exists, wherever it is, without making
the ERP we are about to retire even more central?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Promise from one view | Share of online orders promised from the single stock view | 0% | 80% by the end of year 2 *(handbook 7.6)* |
| Fresh stock | Age of a store sale in the stock view | About 24 hours | 60 seconds *(handbook 10.8)* |
| Fewer broken promises | Online orders cancelled for lack of stock | 6.5% | Below 3% *(assumed target; handbook 9.6 reports 2.1%)* |
| Faster ship from store | Order placement to delivery | About 52 hours | 24 hours *(handbook 9.6)* |
| One capture rule set | Applications realizing Order Capture | 4 | 2 *(handbook 11.7)* |
| Less ERP lock-in | New consumers that read stock from the ERP directly | All | None *(handbook 12.7)* |

## 6. Scope

**In scope:** the architecture vision for unified commerce; the capability map and
its assessment; the stock data product and its contract; the Stock Availability API
product; the decision to put API products in front of the ERP; and the stakeholder
deck for the budget meeting.

**Out of scope:** the design of the order orchestration service itself, which the
commerce domain owns; the replacement of the ERP, which a later case covers; and the
storefront, which the vision moves to a later transition *(handbook 7.6)*.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief operating officer (sponsor) | Delivery reliability, stock availability, a funded first year | Approves the vision (A) |
| Chief information officer | Technology cost per order, the ERP exit | Approves the ADR with the design authority (A) |
| Investment committee | Return on the epic, evidence before the full rollout | Approves the business case and releases the rollout (A) |
| Supply chain director | Owns stock; store replenishment | Owns the stock data product (A) |
| Head of e-commerce | Online sales, conversion | Consulted on the vision and the API (C) |
| Store operations director | Store staff trust in stock figures | Consulted on the rollout (C) |
| Finance director | Investment, cost per order | Consulted on the vision (C) |
| Chief architect | Coherence across domains | Writes the vision (R) |
| Domain architects (commerce, supply chain) | Ownership and interfaces | Write the data architecture and the interface specification (R) |
| ERP team | Stability of the ERP until its retirement | Consulted on change data capture (C) |

## 8. Requirements

**Functional *(handbook 10.8, 12.3)*:** one definition of available stock by product,
location and stock type; channel views (click and collect, ship from store,
marketplace) derived from it by rules, not recalculated; stock published to the
orchestration service, the storefront and app, the marketplace connector and the
forecasting team; an API product with an owner, a contract and service levels.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Correctness | An online order is promised only from stock data that is known to be current |
| 2 | Freshness | A store sale reaches the stock view within 60 seconds |
| 3 | Completeness | At least 99.5% of active product-location pairs are present |
| 4 | Independence | The stock view survives the ERP's replacement without redesign |
| 5 | Availability | The stock API is as available as the orchestration service that depends on it |

## 9. Constraints

- **Time:** the vision must be approved within six weeks, in time for the yearly
  budget, which is decided in week 8 *(handbook 7.6)*.
- **People:** two architects for the vision; one data architect for the data
  product *(handbook 7.6)*.
- **Technical:** the ERP's interfaces may not be extended for new consumers; its
  data is captured by change data capture, not by new custom reports *(handbook
  10.8)*.
- **Commercial:** the data product, the API and the orchestration changes are funded
  as one epic, with a minimum viable product in one region before full rollout
  *(handbook 17.6)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- About 3.2 million active product-location pairs across 180 stores and four
  distribution centres.
- Store sales and movements reach about 250 events a second at the Saturday peak.
- The storefront and app read stock at up to 1,500 requests a second at peak; with order orchestration, the store systems and the partners, the API is tested at 2,500.

Open questions:

1. Does the marketplace channel promise from store stock, or only from distribution
   centres, during the minimum viable product?
2. Who owns the click-and-collect reservation rule: commerce or supply chain?
3. When the ERP is replaced, does the stock ledger move to the new ERP or stay in the
   data product's domain?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Architecture vision | Chief operating officer, executive team | Approve the target and the first year's funding |
| Capability map | Board, executive team | Where online growth needs investment |
| Data architecture | Supply chain director, domain teams | What the stock data product promises and who owns it |
| Interface specification | Commerce and partner teams | How consumers read stock, and what they can rely on |
| Architecture decision record | Design authority | Why API products sit in front of the ERP |
| Value stream of Fulfil Order | Chief operating officer, store operations | Where ship from store loses time and which capabilities to fix first |
| Business case for the stock visibility epic | Investment committee | Fund the stock data product and order orchestration, and in which option |
| Stakeholder deck | Executive team, budget meeting | Approve the vision and the epic |

## How the documents answer the brief

1. **Make the strategy's choices explicit.** Interviews with the eight executives
   turned the strategy into two guiding choices, six drivers, three goals and nine
   measurable outcomes; the vision states the target in business terms: one view of
   stock, one orchestration of all orders, consistent journeys across channels
   *(handbook 7.6)*.
2. **Find the investment with evidence.** The capability map, 12 level-1 and 64
   level-2 capabilities with all 150 applications classified, shows that online
   growth depends first on one Order Capture capability across channels and on an
   Order Orchestration capability outside the ERP *(handbook 8.6)*.
3. **Make stock a data product.** Supply chain owns available stock as a data
   product with a contract: 60-second freshness from a store sale and at least 99.5%
   completeness. Store events and change data capture from the ERP feed it, so it
   does not depend on the ERP's internal design *(handbook 10.8)*.
4. **Expose it as an API product.** Stock Availability is one of twelve API products
   in the first year, owned by supply chain and published in the developer portal
   *(handbook 12.3)*.
5. **Record the decision where the next level finds it.** The ADR fixes that new
   consumers read orders and stock through API products, never from the ERP, and
   the solution and software designs of the checkout build within that constraint
   *(handbook A.2)*.

## Trade-offs accepted

- A data product and an API cost more to build than raising the frequency of store
  updates to the ERP; the cheaper option would have tied stock visibility to a system
  due for replacement and would not have met 60 seconds *(handbook 10.8)*.
- A vendor inventory visibility product met most needs but brought its own
  identifiers; the decision was deferred to the ERP replacement *(handbook 10.8)*.
- Replacing the storefront, the most visible step, waits: orders were lost in
  orchestration and stock visibility, not in the storefront *(handbook 7.6)*.

## What happened

The handbook follows the case through its first two years:

- **The first busy weekend.** A store's event publisher stalled for 40 minutes after a
  network fault, and online orders were promised from stock already sold. The
  monitor of the time watched the newest event of the whole product, which other
  stores kept fresh *(assumed)*. A freshness monitor per location was added, and the
  orchestration service now excludes a location whose data is older than five
  minutes *(handbook 10.8)*. The age is measured on a heartbeat that every location
  sends each minute, so a quiet or closed store does not look stale *(assumed)*.
- **The minimum viable product.** In one region of 30 stores the single view reached
  70%, but cancellations fell less than expected because store staff kept their own
  buffers. The benefits map had underestimated that change. Cycle counting and store
  dashboards were added, paid from the epic's contingency, before full rollout
  *(handbook 17.6)*.
- **The outcome.** Six months after full rollout, 84% of online orders were promised from the single view; cancellations fell from 6.5% to 2.1% of all online orders; ship from store fell from about 52 to 24 hours *(handbook 10.8, 17.6)*. Ship-from-store orders alone had reached 2.1% and 24 hours by June 2025, three months after the rollout *(handbook 9.6; dates assumed)*.

## Principles the design is reviewed against

Three of the retailer's ten principles decide this case *(handbook 6.6, A.2)*: one
system of record per business object; buy for parity, build for differentiation; and
consumers depend on published products, not on another system's internals.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Context | Unified commerce and the systems and partners around it | Architecture vision |
| Capability map | 12 level-1 capabilities and their children, coloured by maturity | Capability map, deck |
| Data flow | Store events and ERP change data into the stock data product and out to its consumers | Data architecture |
| Sequence | The orchestration service promising a basket while one store's data is stale | Interface specification |
| Value stream | Fulfil Order: five stages, stakeholders and enabling capabilities | Value stream; with maturity in the capability map |
| Units | Stores that promise from the single view, at three dates of the rollout | Stakeholder deck |

This is an enterprise-level case: it works from strategy to capabilities, data
ownership and API products, and hands the design of the services to the solution
and software levels.

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Store events | Store systems publish sales and movements to the event streaming platform | Data architecture |
| ERP capture | Change data capture from the ERP's stock tables, through a licensed connector | Data architecture, ADR |
| Stock view | A stock data product on the data platform, owned by supply chain | Data architecture |
| API product | Stock Availability API v1 behind the API management gateway, in the developer portal | Interface specification |
| Hosting | Azure, the retailer's primary cloud provider (illustrative) | Architecture vision |

## Provenance

Derived from Appendix A.2 and Sections 7.6, 8.6, 9.6, 10.8, 12.3 and 17.6 of the
*Enterprise Architecture Handbook* by Franz César Castro Cuba, release v1.11.0, under
CC BY-SA 4.0. Quillmere Retail Group, its people and every figure marked
*(assumed)* are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html)
- *Data architecture cases*: [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)

## Documents

- [Expose orders and stock as API products in front of the ERP](adr/0001-api-products-before-the-erp/draft.md)
- [Architecture Vision: Unified Commerce](arch-vision/draft.md)
- [Business Case: Single Stock View](business-case/draft.md)
- [Business Capability Map: Quillmere Retail Group](capability-map/draft.md)
- [Data Architecture: Stock Data Product](data-architecture/draft.md)
- [Promise only stock that exists](deck/draft.md)
- [STOCK-AVAILABILITY-v1: Stock Availability API Product](interface-spec/draft.md)
- [Value Stream: Fulfil Order](value-stream/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/appendices/appendix-a-worked-cases.html), section A.2.
