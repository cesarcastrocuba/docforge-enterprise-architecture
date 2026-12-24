---
title: "Business Capability Map: Quillmere Retail Group"
subtitle: "What the retailer must be able to do, how mature each ability is, and where online growth needs investment"
doc_type: capability-map
scope: "Quillmere Retail Group, all channels and functions; the acquired retailer is mapped after the deal closes"
heat: "maturity"
language: en
date: "2024-02-02"
data:
  capabilities: "data/capabilities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Commerce, supply chain, finance and technology leadership"
    - "Domain architects"
  approvers:
    - "Executive team"
  history:
    - version: "1.0.0"
      date: "2024-01-19"
      author: "Enterprise architecture team"
      changes: "Map approved after four workshops: 12 level-1 and 64 level-2 capabilities"
    - version: "1.1.0"
      date: "2024-02-02"
      author: "Enterprise architecture team"
      changes: "First assessment with all 150 applications classified; target maturity for the capabilities the online goal depends on"
---

# Purpose and Scope {#sec-purpose_and_scope}

The board asked where the goal of doubling online sales would need investment, and nobody could answer with evidence: the strategy spoke of unified commerce, the application inventory listed about 150 systems by name, and the organization chart had separate store, online and marketplace divisions [@stock-handbook-8-6]. This map gives the three views one structure. It lists what Quillmere must be able to do, regardless of which division or system does it, and rates how well it does each one today.

The map covers the whole retailer, the marketplace business included. The regional competitor being acquired is out of scope until the deal closes; it will be mapped onto the same structure afterwards [@stock-handbook-8-6]. Level 3 is used only under Order Orchestration, because the coming ERP retirement moves sourcing decisions out of the ERP and they need to be named.

**How the map was built.** A draft of 14 level-1 and 71 level-2 capabilities came from a generic cross-industry model and the annual report. Four workshops with the leaders of commerce, supply chain, finance and technology renamed 18 capabilities into Quillmere's language, merged eight duplicates and split "Sales" into Order Management and Customer Management. "E-commerce" and "Stores" were rejected as level-1 boxes, because they are channels, not abilities; their content went to Customer Management, Order Management and Fulfilment and Logistics [@stock-handbook-8-6].

**Maturity scale.** Ratings use the CMMI level names with a written meaning for this map, with evidence, a date and an assessor recorded in the repository. The level-2 names outside Order Management, the scores and the owners are illustrative [@stock-assumptions].

| Level | Meaning in this map |
| :--- | :--- |
| 1 Initial | Done by hand, inside another system's logic, or differently by each channel |
| 2 Managed | Documented and supported by systems, but not measured end to end |
| 3 Defined | One way of doing it across channels, with an owner and a measure |
| 4 Quantitatively managed | Measured against a target and reported to its owner |
| 5 Optimizing | Improved from its measures as a routine |

: Maturity scale {#tbl-maturity-scale}

<!-- standards -->

# Capability Map {#sec-capability_map}

@fig-capability-map shows the twelve level-1 capabilities, coloured by the average maturity of their level-2 children, rounded to the nearest level with halves rounded down; the definitions table lists all 64 level-2 capabilities. Five level-2 capabilities are differentiating, agreed with the executive team: Assortment Planning, Pricing and Promotion Planning, Order Orchestration, Customer Insight and Last-Mile Fulfilment [@stock-handbook-a1]. Stock Visibility is not on that list because customers never see it directly; they see the promise that Order Orchestration makes from it. The executive team treats the two as one investment, so stock visibility is also built rather than bought.

```diagram
type: capability-map
id: fig-capability-map
title: "Level-1 capabilities by maturity"
alt: "Twelve level-1 capabilities in three rows of four, coloured by maturity: Brand and Marketing, Order Management and Finance and Accounting at level 3, the other nine at level 2."
heat_scale: maturity
legend: auto
wrap: 4
capabilities:
  - {id: strategy-risk, name: "Strategy, Risk and Compliance", level: 1, heat: 2}
  - {id: brand-marketing, name: "Brand and Marketing", level: 1, heat: 3}
  - {id: customer-management, name: "Customer Management", level: 1, heat: 2}
  - {id: product-assortment, name: "Product and Assortment", level: 1, heat: 2}
  - {id: pricing-promotion, name: "Pricing and Promotion", level: 1, heat: 2}
  - {id: order-management, name: "Order Management", level: 1, heat: 3}
  - {id: inventory-management, name: "Inventory Management", level: 1, heat: 2}
  - {id: fulfilment-logistics, name: "Fulfilment and Logistics", level: 1, heat: 2}
  - {id: finance-accounting, name: "Finance and Accounting", level: 1, heat: 3}
  - {id: workforce-management, name: "Workforce Management", level: 1, heat: 2}
  - {id: supplier-partner, name: "Supplier and Partner Management", level: 1, heat: 2}
  - {id: it-management, name: "Information and Technology Management", level: 1, heat: 2}
```

@fig-capability-core opens the three level-1 capabilities that the online goal runs through, with their level-2 children; the level-3 capabilities of Order Orchestration (Order Sourcing, Order Promising and Order Routing, all at level 1) are in the definitions table.

```diagram
type: capability-map
id: fig-capability-core
title: "Order, inventory and fulfilment capabilities by maturity"
alt: "Three columns. Order Management: Order Capture at 2; Order Orchestration at 1; Returns Management at 3; Order Payment Handling at 4; Customer Order Service at 3. Inventory Management: Stock Visibility at 1, Demand Forecasting 2, Replenishment 3, Stock Counting 2, Stock Allocation 2. Fulfilment and Logistics: Warehouse Operations 3, Store Fulfilment 1, Last-Mile Fulfilment 2, Transport Management 3, Carrier Management 2, Inbound Logistics 3."
heat_scale: maturity
legend: auto
capabilities:
  - {id: order-management, name: "Order Management", level: 1, heat: 3}
  - {id: order-capture, name: "Order Capture", level: 2, parent: order-management, heat: 2}
  - {id: order-orchestration, name: "Order Orchestration", level: 2, parent: order-management, heat: 1}
  - {id: returns-management, name: "Returns Management", level: 2, parent: order-management, heat: 3}
  - {id: order-payment, name: "Order Payment Handling", level: 2, parent: order-management, heat: 4}
  - {id: customer-order-service, name: "Customer Order Service", level: 2, parent: order-management, heat: 3}
  - {id: inventory-management, name: "Inventory Management", level: 1, heat: 2}
  - {id: stock-visibility, name: "Stock Visibility", level: 2, parent: inventory-management, heat: 1}
  - {id: demand-forecasting, name: "Demand Forecasting", level: 2, parent: inventory-management, heat: 2}
  - {id: replenishment, name: "Replenishment", level: 2, parent: inventory-management, heat: 3}
  - {id: stock-control, name: "Stock Counting", level: 2, parent: inventory-management, heat: 2}
  - {id: stock-allocation, name: "Stock Allocation", level: 2, parent: inventory-management, heat: 2}
  - {id: fulfilment-logistics, name: "Fulfilment and Logistics", level: 1, heat: 2}
  - {id: warehouse-operations, name: "Warehouse Operations", level: 2, parent: fulfilment-logistics, heat: 3}
  - {id: store-fulfilment, name: "Store Fulfilment", level: 2, parent: fulfilment-logistics, heat: 1}
  - {id: last-mile, name: "Last-Mile Fulfilment", level: 2, parent: fulfilment-logistics, heat: 2}
  - {id: transport-management, name: "Transport Management", level: 2, parent: fulfilment-logistics, heat: 3}
  - {id: carrier-management, name: "Carrier Management", level: 2, parent: fulfilment-logistics, heat: 2}
  - {id: inbound-logistics, name: "Inbound Logistics", level: 2, parent: fulfilment-logistics, heat: 3}
```

# Capability Definitions {#sec-capability_definitions}

Each capability has a stable identifier, a named business owner and a one-sentence definition in the repository; the table lists identifiers, owners and the applications that realize each one.

<!-- capability-definitions -->

# Heat Map Analysis {#sec-heat_map_analysis}

**Order Management decides the online goal, and its average hides it.** The five children average 2.6, which shows as level 3 on the first map and would suggest a healthy capability. Order Payment Handling is the most mature capability in the column, at level 4. The two capabilities the online goal depends on most are the weakest. Order Capture is at level 2 because four applications realize it, each with its own validation rules: the checkout, the store point of sale, a marketplace connector and a call-centre tool. 22% of Order Management application spend goes on those four [@stock-handbook-8-6]. Order Orchestration is at level 1, because its sourcing logic is embedded in the ERP and cannot be changed without the ERP's vendor.

**Stock is not visible.** Stock Visibility is at level 1: the ERP holds distribution-centre stock, stores send movements once a day, and three channels compute available stock three ways [@stock-handbook-10-8]. Store Fulfilment is at level 1 for the same reason: a store cannot be trusted to ship an order whose stock the system does not know.

**Classification found what workshops did not.** Classifying the first 50 applications found that marketplace orders were captured by a connector that no capability owned end to end, and that three applications were assigned to two capabilities each; that sharpened the boundary between Order Capture and Order Orchestration [@stock-handbook-8-6].

**What the map does not say.** Low maturity is not a reason to invest by itself. Supplier Collaboration and Operational Resilience are also at level 1; the first waits for the supplier portal's future to be decided in the application portfolio, and the second is about to be made mandatory by regulation. Neither is on the online goal's path.

**The weak capabilities meet in the middle of the order.** @fig-fulfil-order lays the capabilities under the stages of the "Fulfil Order" value stream; the number is today's maturity. Every stage is enabled by at least one capability [@stock-handbook-9-6]. The three at level 1 all sit in Promise and Source and in Pick and Pack. Payment at either end is mature, so improving the checkout or the payment step would not help an order that has been promised from stock the store no longer has.

```diagram
type: value-stream
id: fig-fulfil-order
title: "Fulfil Order, with the maturity of the capabilities that enable it"
alt: "The Fulfil Order value stream starts with the online customer and ends with the order received as promised. Capture Order is enabled by Order Capture at 2 and Order Payment Handling at 4; Promise and Source by Order Orchestration at 1 and Stock Visibility at 1; Pick and Pack by Store Fulfilment at 1 and Stock Visibility at 1; Deliver or Hand Over by Last-Mile Fulfilment at 2; Confirm and Settle by Order Payment Handling at 4 and Customer Order Service at 3."
trigger: Online customer
value_item: Order received as promised
stages:
  - {id: capture, label: Capture Order, stakeholder: Customer, capabilities: ["Order Capture: 2", "Order Payment Handling: 4"]}
  - {id: source, label: Promise and Source, stakeholder: E-commerce operations, capabilities: ["Order Orchestration: 1", "Stock Visibility: 1"]}
  - {id: pick, label: Pick and Pack, stakeholder: Store associate, capabilities: ["Store Fulfilment: 1", "Stock Visibility: 1"]}
  - {id: deliver, label: Deliver or Hand Over, stakeholder: Carrier, capabilities: ["Last-Mile Fulfilment: 2"]}
  - {id: settle, label: Confirm and Settle, stakeholder: Customer service agent, capabilities: ["Order Payment Handling: 4", "Customer Order Service: 3"]}
```

## Target maturity {#sec-target_maturity}

Targets are set only for the capabilities the online goal depends on, each with a date and a measure [@stock-handbook-7-6]:

| Capability | Today | Target | Why the target | Measure that shows it |
| :--- | ---: | ---: | :--- | :--- |
| Order Orchestration | 1 | 3 by mid-2025 | Every channel's orders orchestrated outside the ERP | Orders sourced by the orchestration service, by channel |
| Stock Visibility | 1 | 4 by 2025 | Promise from one view of stock | Share of online orders promised from the single view; freshness per location |
| Order Capture | 2 | 3 by 2026 | One capture rule set across channels | Applications realizing Order Capture: 4 to 2 |
| Store Fulfilment | 1 | 3 by 2025 | Ship from store at every store | Ship-from-store lead time: about 52 to 24 hours |
| Last-Mile Fulfilment | 2 | 3 by 2025 | One way to reach carriers | Carriers on the Shipments API; carrier onboarding time |

: Target maturity for the online goal {#tbl-target-maturity}

The Order Orchestration target, level 1 to 3 within 18 months, comes from the handbook's assessment [@stock-handbook-8-6]; the other dates are illustrative.

# Application Mapping {#sec-application_mapping}

All 150 applications are classified against level-2 capabilities in the repository, and business cases, application fact sheets and roadmaps cite capability identifiers. The mapping shows three things the portfolio work will act on: four applications realize Order Capture; the ERP realizes 18 level-2 and level-3 capabilities, from Financial Accounting to Order Sourcing, which is why its retirement is a programme of its own; and Stock Visibility has no application of its own, only copies inside three others.

# Recommendations {#sec-recommendations}

1. **Make stock a data product first.** Stock Visibility is the precondition of every other increment: orchestration cannot promise from stock it cannot see. Fund the stock data product and its API in the first year.
2. **Move orchestration out of the ERP.** Build Order Orchestration as a differentiating capability, with sourcing, promising and routing named at level 3, so they leave the ERP before it is retired.
3. **Consolidate Order Capture after orchestration.** Reducing capture from four applications to two is easier once every channel hands orders to the same orchestration.
4. **Raise Store Fulfilment with store operations, not only systems.** Store staff must trust system stock; cycle counting is part of the increment.
5. **Map the acquired retailer onto this structure after Day 1**, and review the choice of a generic model over a retail reference model then, when comparison between the two companies matters [@stock-handbook-8-6].

The map changes only through a change request and is versioned; the assessment is repeated each year before the portfolio cycle.
