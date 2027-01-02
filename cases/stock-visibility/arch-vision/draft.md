# Architecture Vision: Unified Commerce

*One view of stock, one orchestration of all orders, consistent journeys across channels*

2024-02-23
<a id="sec-problem_and_opportunity"></a>

# Problem and Opportunity

Quillmere's board approved a three-year strategy that competes on delivery reliability and stock availability and builds only where the retailer differentiates [1]. Its first goal is to double online sales. The company cannot yet keep the promise that goal depends on: stock is mastered in the ERP and updated from stores once a day, three channels calculate available stock in three ways, and the sourcing stage of order fulfilment receives correct stock data only 72% of the time [2].

The cost is visible to customers. 6.5% of online orders are cancelled because the stock promised was not there, and a ship-from-store order takes about 52 hours from placement to delivery [3]. Four applications capture orders, each with its own validation rules, and the sourcing logic that decides where an order is fulfilled sits inside an ERP that reaches end of support within four years [4].

Why now: the budget for the strategy's first year is decided in week 8, and whatever is funded now either reduces the company's dependence on the ERP or deepens it [1].

**What "unified commerce" means in this vision.** One view of stock that every channel promises from; one orchestration of all orders, whatever channel captures them; and customer journeys that behave the same across store, web, app, call centre and marketplace. It does **not** mean one e-commerce platform for Quillmere and the company it is negotiating to buy, a storefront replacement or a new ERP. The definition was added after the first review, in which "unified commerce" was read as a single platform with a much larger budget [1].

This document follows [TOGAF Standard, 10th Edition, ADM Phase A: Architecture Vision](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_goals_and_drivers"></a>

# Business Goals and Drivers

Executive interviews turned the strategy into two guiding choices: **compete on delivery reliability and stock availability**, and **build only where we differentiate** [1]. Six drivers, three goals and nine measurable outcomes are modelled in the architecture repository and linked to the capability map; the three outcomes that shape this vision are:

<a id="tbl-vision-goals"></a>**Table 1.** Goals and the outcomes this vision answers to

| Goal | Outcome | Baseline | Target |
| :--- | :--- | :--- | :--- |
| Grow online | Online sales | 2023 baseline | Twice the baseline by the end of 2026 |
| Keep the promise | Share of online orders promised from one stock view | 0% | 80% by the end of 2025 |
| Run efficiently | Technology cost per order | 2023 baseline | 20% lower by the end of 2026 |

The drivers behind them:

- **Customers choose on availability.** A customer who is told an item is available expects it, in a store or at the door.
- **Online is where growth comes from.** Store sales are flat; online growth depends on promising stock held anywhere in the network, stores included.
- **Marketplaces bypass the core.** Marketplace orders skip the main orchestration, and last-mile partners receive orders through three different channels [1].
- **The ERP is ending.** Every new dependency on its internals is a cost the ERP replacement will pay again.

<a id="sec-scope"></a>

# Scope

**In scope:** order capture and order orchestration for every channel; the definition, ownership and publication of available stock; the APIs through which channels, marketplaces and partners read orders and stock; and the changes to store processes that ship from store and click and collect require.

**Out of scope:** a storefront replacement, which moves to a later transition and is reconsidered against the checkout's evolution [1]; the replacement of the ERP, which has its own programme; the integration of the regional competitor whose acquisition is being negotiated, which gets its own roadmap if the deal is signed; and pricing, assortment and loyalty, which are differentiating but not part of this programme.

<a id="sec-stakeholders_and_concerns"></a>

# Stakeholders and Concerns

Thirty-four stakeholders were mapped; the twelve below decide or are most affected by this vision [1]. Three business scenarios were walked through with store, e-commerce and supply chain managers: click and collect, ship from store and return in store.

<a id="tbl-stakeholder-map"></a>**Table 2.** Stakeholder power/interest matrix and engagement strategies

| Quadrant | Strategy | Stakeholder | Power | Interest | Key Concerns |
| :--- | :--- | :--- | :---: | :---: | :--- |
| Manage Closely (High Power, High Interest) | Manage closely | Chief information officer | High | High | Technology cost per order down 20%; the ERP exit; a funded sequence the teams can deliver. |
| Manage Closely (High Power, High Interest) | Manage closely | Chief operating officer (sponsor) | High | High | Delivery reliability and stock availability as the reasons customers choose us; a vision approved in time for the budget. |
| Manage Closely (High Power, High Interest) | Manage closely | Head of e-commerce | High | High | Conversion and online growth; a storefront replacement, which the vision defers. |
| Manage Closely (High Power, High Interest) | Manage closely | Supply chain director | High | High | Ownership of stock; store replenishment unaffected; a stock figure store staff trust. |
| Keep Satisfied (High Power, Low Interest) | Keep satisfied | Chief executive and board | High | Low | Online sales doubled within the strategy; a plan that does not grow the ERP's role. |
| Keep Satisfied (High Power, Low Interest) | Keep satisfied | Finance director | High | Low | What unified commerce costs and what it excludes; the size of the first year's commitment. |
| Keep Informed (Low Power, High Interest) | Keep informed | Domain architects | Low | High | Clear ownership of orders and stock; one definition of available stock. |
| Keep Informed (Low Power, High Interest) | Keep informed | ERP team | Low | High | No new load or custom interfaces on an ERP near end of support. |
| Keep Informed (Low Power, High Interest) | Keep informed | Head of marketplace | Low | High | Marketplace orders orchestrated like any other order; stock shared with marketplaces without overselling. |
| Keep Informed (Low Power, High Interest) | Keep informed | Store operations director | Low | High | Store staff time for ship from store and click and collect; trust in system stock. |
| Monitor (Low Power, Low Interest) | Monitor | Data protection officer | Low | Low | No customer data in the stock view; customer data in order flows kept to what fulfilment needs. |
| Monitor (Low Power, Low Interest) | Monitor | Last-mile carriers | Low | Low | One way of receiving orders instead of three. |

<a id="sec-constraints"></a>

# Constraints

- The vision is approved in week 6 and funded in the budget of week 8 [1].
- No new consumer reads stock or orders from the ERP; its interfaces are not extended.
- The operating model is coordination: customer, product, order and stock data are shared across channels, while each channel keeps its own processes [5].
- Store replenishment keeps running from the ERP until the ERP programme moves it.
- Two architects are available for the vision; the domain teams carry the design.

<a id="sec-principles_that_apply"></a>

# Principles That Apply

Three of the ten enterprise principles shape this vision [6]:

<a id="tbl-vision-principles"></a>**Table 3.** Principles that decide this vision

| Principle | What it means here |
| :--- | :--- |
| One system of record per business object | Orders are owned by commerce; stock by supply chain. Channels hold derived copies, labelled as such. |
| Buy for parity, build for differentiation | Order Orchestration and stock visibility are differentiating, so they are built; order capture for non-differentiating channels may be bought. |
| Consumers depend on published products | Channels, marketplaces and partners read stock and orders through API products, never from another system's tables. |

<a id="sec-baseline_architecture"></a>

# Baseline Architecture Summary

Four applications capture orders: the checkout, the store point of sale, a marketplace connector and a call-centre tool [4]. The checkout and the call-centre tool pass orders to the ERP, which decides sourcing and sends picking instructions to the warehouse management system or to stores; the marketplace connector bypasses that path. Stores send their stock movements to the ERP in a nightly file. The web shop, the store systems and the marketplace connector each compute available stock from a different copy, with their own buffers. Last-mile carriers receive orders by EDI, a nightly file or an API [7].

<a id="sec-target_vision"></a>

# Target Architecture Vision

[Figure 1](#fig-vision-context) shows unified commerce as the business will see it at the end of the strategy. Every channel captures orders into one order orchestration, which promises from one view of stock and routes each order to a distribution centre, a store or, for marketplace sellers, the seller. Stock is a data product owned by supply chain, fed by events from the store systems and by change data capture from the ERP, so that it survives the ERP's replacement [2]. Channels and partners read it through the Stock Availability API product.

<a id="fig-vision-context"></a>

![Customers order through the channels, which capture orders into unified commerce. Unified commerce promises from the stock data product, routes picking to the warehouse system and to stores, posts financial results to the ERP; the ERP sends distribution-centre (DC) stock by change data capture (CDC) and books carriers. Marketplaces send orders and read stock through the API products.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Unified commerce at the end of the strategy

The target runs on the retailer's primary cloud, Azure, in a West Europe region (illustrative), behind the API management gateway; the store systems stay at the store edge. The landscape changes in three steps, each one a state the business can stay in:

<a id="tbl-vision-steps"></a>**Table 4.** Transition steps

| Step | When | What changes | Exit measure |
| :--- | :--- | :--- | :--- |
| 1 One view of stock | 2024 | Stock data product and Stock Availability API; the orchestration service promises from it in one region of 30 stores | 70% of the region's online orders promised from the single view |
| 2 One orchestration | 2025 | Orchestration outside the ERP for every channel; rollout to all stores, with ship from store at every store; marketplace orders through the Orders API | 80% of online orders promised from the single view; ship from store in 24 hours; marketplace connector retired |
| 3 One capture rule set | 2026 | Order capture consolidated from four applications to two | Two capture applications |

<a id="sec-value_proposition_and_kpis"></a>

# Value Proposition and KPIs

| KPI | Baseline | Target | Verification |
| :--- | :--- | :--- | :--- |
| Online orders promised from the single stock view | 0% | 80% by the end of 2025 | Orchestration service, monthly |
| Online orders cancelled for lack of stock | 6.5% | Below 3% (illustrative) | Order data, monthly |
| Ship-from-store lead time | About 52 hours | 24 hours | Value stream measure, quarterly |
| Store sale visible in the stock view | About 24 hours | 60 seconds | Data product freshness monitor |
| Applications capturing orders | 4 | 2 | Application portfolio |
| Technology cost per order | 2023 baseline | 20% lower by 2026 | Cost allocation per order, quarterly |

The cancellation, lead-time and freshness baselines are the first measurements of the value stream and data work, taken from system timestamps in January 2024 [8] [2]. Lead time always runs from placement to delivery, so the figure includes the carrier's part.

<a id="sec-risks"></a>

# Risks and Mitigations

| Risk | Mitigation |
| :--- | :--- |
| "Unified commerce" is read as a single platform with a larger budget | Definition and out-of-scope list in the vision; the finance director reviews them before the budget meeting |
| Store staff do not trust system stock and keep their own buffers | Store operations take part in the minimum viable product, which shows whether staff give up their buffers |
| Stock events arrive late and orders are promised from sold stock | A 60-second freshness objective in the data contract, monitored from the first day of the minimum viable product; the region runs for eight weeks before the rollout is released |
| The ERP team is asked to extend the ERP for new consumers | A decision record, due in April 2024, forbids new direct consumers; change data capture is the only new read path |
| The head of e-commerce wants the storefront replaced first | The storefront is in a later transition; the outcome analysis shows the constraint is orchestration and stock |
| The acquisition under negotiation draws the same teams away | If the deal is signed, the executive team decides again which of the first year's three items keeps its people before anyone moves |

<a id="sec-transition"></a>

# Transition and Investment

The first year's funding goes to three items: the Order Orchestration increment, stock visibility and marketplace integration [1]. The commitment is about EUR 7.4 million: about EUR 3.6 million for orchestration, about EUR 2.4 million for the stock data product and its API, and about EUR 1.4 million for marketplace integration [9]. Stock visibility is funded as an epic with a lean business case: a minimum viable product in one region of 30 stores, and a full rollout released on its evidence [3].

<a id="sec-decision_requested"></a>

# Decision Requested

The chief operating officer is asked to approve this vision as the target for unified commerce, and the first year's three items for the budget meeting in week 8. The design authority decides the API products in front of the ERP; the supply chain director accepts ownership of the stock data product.

<a id="sec-next_steps"></a>

# Next Steps

1. Load the capability map, with all 150 applications classified, into the repository as the baseline for planning.
2. Record the decision to expose orders and stock as API products in front of the ERP.
3. Specify the stock data product's contract and the Stock Availability API.
4. Start the minimum viable product in one region of 30 stores in September 2024.
5. Report the outcome measures quarterly against this vision.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 7.6: From Strategy to Architecture Vision at the Reference Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch07-strategy-and-business-motivation.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.6: Funding and Tracking the Single Stock View*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 8.6: Building the Retailer's Capability Map*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch08-business-capability-modelling.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.1: The Reference Enterprise*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.2: Following One Decision from Strategy to Code*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.7: Opening the Fulfilment Ecosystem to Carriers and Marketplaces*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
9. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
