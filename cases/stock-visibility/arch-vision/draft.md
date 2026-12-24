---
title: "Architecture Vision: Unified Commerce"
subtitle: "One view of stock, one orchestration of all orders, consistent journeys across channels"
doc_type: arch-vision
initiative: "Unified commerce programme"
sponsor: "Chief operating officer"
version: "1.1.0"
status: "Approved"
language: en
date: "2024-02-23"
diagram_style: classic
data:
  stakeholders: "data/stakeholders.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Executive team"
    - "Domain architects (commerce, merchandising, supply chain)"
  approvers:
    - "Chief operating officer"
  history:
    - version: "1.0.0"
      date: "2024-02-09"
      author: "Chief architect"
      changes: "First draft for the executive review in week 4"
    - version: "1.1.0"
      date: "2024-02-23"
      author: "Chief architect"
      changes: "Definition of unified commerce and an out-of-scope list after the finance review; transition steps with exit measures; approved in week 6"
---

# Problem and Opportunity {#sec-problem_and_opportunity}

Quillmere's board approved a three-year strategy that competes on delivery reliability and stock availability and builds only where the retailer differentiates [@stock-handbook-7-6]. Its first goal is to double online sales. The company cannot yet keep the promise that goal depends on: stock is mastered in the ERP and updated from stores once a day, three channels calculate available stock in three ways, and the sourcing stage of order fulfilment receives correct stock data only 72% of the time [@stock-handbook-10-8].

The cost is visible to customers. 6.5% of online orders are cancelled because the stock promised was not there, and a ship-from-store order takes about 52 hours from placement to delivery [@stock-handbook-17-6]. Four applications capture orders, each with its own validation rules, and the sourcing logic that decides where an order is fulfilled sits inside an ERP that reaches end of support within four years [@stock-handbook-8-6].

Why now: the budget for the strategy's first year is decided in week 8, and whatever is funded now either reduces the company's dependence on the ERP or deepens it [@stock-handbook-7-6].

**What "unified commerce" means in this vision.** One view of stock that every channel promises from; one orchestration of all orders, whatever channel captures them; and customer journeys that behave the same across store, web, app, call centre and marketplace. It does **not** mean one e-commerce platform for Quillmere and the company it is negotiating to buy, a storefront replacement or a new ERP. The definition was added after the first review, in which "unified commerce" was read as a single platform with a much larger budget [@stock-handbook-7-6].

<!-- standards -->

# Business Goals and Drivers {#sec-business_goals_and_drivers}

Executive interviews turned the strategy into two guiding choices: **compete on delivery reliability and stock availability**, and **build only where we differentiate** [@stock-handbook-7-6]. Six drivers, three goals and nine measurable outcomes are modelled in the architecture repository and linked to the capability map; the three outcomes that shape this vision are:

| Goal | Outcome | Baseline | Target |
| :--- | :--- | :--- | :--- |
| Grow online | Online sales | 2023 baseline | Twice the baseline by the end of 2026 |
| Keep the promise | Share of online orders promised from one stock view | 0% | 80% by the end of 2025 |
| Run efficiently | Technology cost per order | 2023 baseline | 20% lower by the end of 2026 |

: Goals and the outcomes this vision answers to {#tbl-vision-goals}

The drivers behind them:

- **Customers choose on availability.** A customer who is told an item is available expects it, in a store or at the door.
- **Online is where growth comes from.** Store sales are flat; online growth depends on promising stock held anywhere in the network, stores included.
- **Marketplaces bypass the core.** Marketplace orders skip the main orchestration, and last-mile partners receive orders through three different channels [@stock-handbook-7-6].
- **The ERP is ending.** Every new dependency on its internals is a cost the ERP replacement will pay again.

# Scope {#sec-scope}

**In scope:** order capture and order orchestration for every channel; the definition, ownership and publication of available stock; the APIs through which channels, marketplaces and partners read orders and stock; and the changes to store processes that ship from store and click and collect require.

**Out of scope:** a storefront replacement, which moves to a later transition and is reconsidered against the checkout's evolution [@stock-handbook-7-6]; the replacement of the ERP, which has its own programme; the integration of the regional competitor whose acquisition is being negotiated, which gets its own roadmap if the deal is signed; and pricing, assortment and loyalty, which are differentiating but not part of this programme.

# Stakeholders and Concerns {#sec-stakeholders_and_concerns}

Thirty-four stakeholders were mapped; the twelve below decide or are most affected by this vision [@stock-handbook-7-6]. Three business scenarios were walked through with store, e-commerce and supply chain managers: click and collect, ship from store and return in store.

<!-- vision-stakeholder-map -->

# Constraints {#sec-constraints}

- The vision is approved in week 6 and funded in the budget of week 8 [@stock-handbook-7-6].
- No new consumer reads stock or orders from the ERP; its interfaces are not extended.
- The operating model is coordination: customer, product, order and stock data are shared across channels, while each channel keeps its own processes [@stock-handbook-a1].
- Store replenishment keeps running from the ERP until the ERP programme moves it.
- Two architects are available for the vision; the domain teams carry the design.

# Principles That Apply {#sec-principles_that_apply}

Three of the ten enterprise principles shape this vision [@stock-handbook-a2]:

| Principle | What it means here |
| :--- | :--- |
| One system of record per business object | Orders are owned by commerce; stock by supply chain. Channels hold derived copies, labelled as such. |
| Buy for parity, build for differentiation | Order Orchestration and stock visibility are differentiating, so they are built; order capture for non-differentiating channels may be bought. |
| Consumers depend on published products | Channels, marketplaces and partners read stock and orders through API products, never from another system's tables. |

: Principles that decide this vision {#tbl-vision-principles}

# Baseline Architecture Summary {#sec-baseline_architecture}

Four applications capture orders: the checkout, the store point of sale, a marketplace connector and a call-centre tool [@stock-handbook-8-6]. The checkout and the call-centre tool pass orders to the ERP, which decides sourcing and sends picking instructions to the warehouse management system or to stores; the marketplace connector bypasses that path. Stores send their stock movements to the ERP in a nightly file. The web shop, the store systems and the marketplace connector each compute available stock from a different copy, with their own buffers. Last-mile carriers receive orders by EDI, a nightly file or an API [@stock-handbook-12-7].

# Target Architecture Vision {#sec-target_vision}

@fig-vision-context shows unified commerce as the business will see it at the end of the strategy. Every channel captures orders into one order orchestration, which promises from one view of stock and routes each order to a distribution centre, a store or, for marketplace sellers, the seller. Stock is a data product owned by supply chain, fed by events from the store systems and by change data capture from the ERP, so that it survives the ERP's replacement [@stock-handbook-10-8]. Channels and partners read it through the Stock Availability API product.

```diagram
type: c4-context
id: fig-vision-context
title: "Unified commerce at the end of the strategy"
alt: "Customers order through the channels, which capture orders into unified commerce. Unified commerce promises from the stock data product, routes picking to the warehouse system and to stores, posts financial results to the ERP; the ERP sends distribution-centre (DC) stock by change data capture (CDC) and books carriers. Marketplaces send orders and read stock through the API products."
elements:
  - {id: customer, kind: person, label: "Customer", description: "Orders in store, online, by phone or on a marketplace", at: [0, 0]}
  - {id: staff, kind: person, label: "Store staff", description: "Pick, pack and hand over orders", at: [3, 0]}
  - {id: commerce, kind: system, label: "Unified commerce", description: "Order capture APIs, order orchestration, stock data product", at: [1, 1]}
  - {id: stores, kind: system, label: "Store systems", description: "Point of sale and store stock", at: [2, 0]}
  - {id: wms, kind: system, label: "Warehouse management", description: "Three distribution centres", at: [2, 1]}
  - {id: erp, kind: system, label: "ERP", description: "Finance, purchasing, stock ledger until replaced", at: [2, 2]}
  - {id: marketplace, kind: system, external: true, label: "Marketplaces", description: "Third-party sales channels", at: [0, 1]}
  - {id: carriers, kind: system, external: true, label: "Last-mile carriers", description: "Deliver parcels", at: [0, 2]}
relations:
  - {from: customer, to: commerce, label: "Places orders", technology: "All channels"}
  - {from: staff, to: stores, label: "Picks and hands over", technology: "Handheld"}
  - {from: stores, to: commerce, label: "Stock events", technology: "Events"}
  - {from: commerce, to: wms, label: "Picking", technology: "API"}
  - {from: commerce, to: stores, label: "Store picking", technology: "API"}
  - {from: erp, to: commerce, label: "DC stock", technology: "CDC"}
  - {from: commerce, to: erp, label: "Postings", technology: "API"}
  - {from: marketplace, to: commerce, label: "Orders, stock reads", technology: "APIs"}
  - {from: commerce, to: carriers, label: "Shipments", technology: "Shipments API"}
```

The target runs on the retailer's primary cloud, Azure, in a West Europe region (illustrative), behind the API management gateway; the store systems stay at the store edge. The landscape changes in three steps, each one a state the business can stay in:

| Step | When | What changes | Exit measure |
| :--- | :--- | :--- | :--- |
| 1 One view of stock | 2024 | Stock data product and Stock Availability API; the orchestration service promises from it in one region of 30 stores | 70% of the region's online orders promised from the single view |
| 2 One orchestration | 2025 | Orchestration outside the ERP for every channel; rollout to all stores, with ship from store at every store; marketplace orders through the Orders API | 80% of online orders promised from the single view; ship from store in 24 hours; marketplace connector retired |
| 3 One capture rule set | 2026 | Order capture consolidated from four applications to two | Two capture applications |

: Transition steps {#tbl-vision-steps}

# Value Proposition and KPIs {#sec-value_proposition_and_kpis}

| KPI | Baseline | Target | Verification |
| :--- | :--- | :--- | :--- |
| Online orders promised from the single stock view | 0% | 80% by the end of 2025 | Orchestration service, monthly |
| Online orders cancelled for lack of stock | 6.5% | Below 3% (illustrative) | Order data, monthly |
| Ship-from-store lead time | About 52 hours | 24 hours | Value stream measure, quarterly |
| Store sale visible in the stock view | About 24 hours | 60 seconds | Data product freshness monitor |
| Applications capturing orders | 4 | 2 | Application portfolio |
| Technology cost per order | 2023 baseline | 20% lower by 2026 | Cost allocation per order, quarterly |

The cancellation, lead-time and freshness baselines are the first measurements of the value stream and data work, taken from system timestamps in January 2024 [@stock-handbook-9-6] [@stock-handbook-10-8]. Lead time always runs from placement to delivery, so the figure includes the carrier's part.

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| "Unified commerce" is read as a single platform with a larger budget | Definition and out-of-scope list in the vision; the finance director reviews them before the budget meeting |
| Store staff do not trust system stock and keep their own buffers | Store operations take part in the minimum viable product, which shows whether staff give up their buffers |
| Stock events arrive late and orders are promised from sold stock | A 60-second freshness objective in the data contract, monitored from the first day of the minimum viable product; the region runs for eight weeks before the rollout is released |
| The ERP team is asked to extend the ERP for new consumers | A decision record, due in April 2024, forbids new direct consumers; change data capture is the only new read path |
| The head of e-commerce wants the storefront replaced first | The storefront is in a later transition; the outcome analysis shows the constraint is orchestration and stock |
| The acquisition under negotiation draws the same teams away | If the deal is signed, the executive team decides again which of the first year's three items keeps its people before anyone moves |

# Transition and Investment {#sec-transition}

The first year's funding goes to three items: the Order Orchestration increment, stock visibility and marketplace integration [@stock-handbook-7-6]. The commitment is about EUR 7.4 million: about EUR 3.6 million for orchestration, about EUR 2.4 million for the stock data product and its API, and about EUR 1.4 million for marketplace integration [@stock-assumptions]. Stock visibility is funded as an epic with a lean business case: a minimum viable product in one region of 30 stores, and a full rollout released on its evidence [@stock-handbook-17-6].

# Decision Requested {#sec-decision_requested}

The chief operating officer is asked to approve this vision as the target for unified commerce, and the first year's three items for the budget meeting in week 8. The design authority decides the API products in front of the ERP; the supply chain director accepts ownership of the stock data product.

# Next Steps {#sec-next_steps}

1. Load the capability map, with all 150 applications classified, into the repository as the baseline for planning.
2. Record the decision to expose orders and stock as API products in front of the ERP.
3. Specify the stock data product's contract and the Stock Availability API.
4. Start the minimum viable product in one region of 30 stores in September 2024.
5. Report the outcome measures quarterly against this vision.
