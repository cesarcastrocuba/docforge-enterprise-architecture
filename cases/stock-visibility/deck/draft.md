---
title: "Promise only stock that exists"
subtitle: "Unified commerce: one view of stock, one orchestration of all orders"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2024-02-27"
topic: "Unified commerce"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Budget meeting · unified commerce
# Promise only stock that exists
One view of stock, one orchestration of all orders

Note:
The strategy competes on delivery reliability and stock availability [@stock-handbook-7-6]. Three parts: where we lose orders today, what we build first, and what we ask the budget to fund.

---

<!-- layout: section -->
# Where we lose orders today
Not in the storefront: in stock and orchestration

---

<!-- layout: cards -->
Kicker: 1 · The problem in numbers
# One in sixteen online orders is cancelled for stock we did not have

## 6.5%
- Online orders cancelled for lack of stock
- Promised from a nightly file with buffers

## 72%
- Of sourcing decisions get correct stock data
- Three channels, three calculations

## 52 hours
- For a ship-from-store order to leave the store
- Stores do not trust system stock

Source: [@stock-handbook-9-6]

Note:
Stock is mastered in the ERP and stores report once a day. The ERP reaches end of support within four years.

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 1 · Value stream
# Ship from store takes 52 hours across five stages and eleven handoffs

```diagram
type: value-stream
id: fig-deck-fulfil-order
title: "Fulfil Order value stream"
alt: "Five stages left to right from the customer to the order closed as promised: Capture Order, Promise and Source, Pick and Pack, Deliver or Hand Over, Confirm and Settle, each with the main capability that enables it."
trigger: Customer
value_item: Order closed as promised
min_text: 9
stages:
  - {id: capture, label: Capture Order, stakeholder: Customer, capabilities: [Order Capture]}
  - {id: source, label: Promise and Source, stakeholder: Operations, capabilities: [Order Orchestration]}
  - {id: pick, label: Pick and Pack, stakeholder: Store associate, capabilities: [Store Fulfilment]}
  - {id: deliver, label: Deliver or Hand Over, stakeholder: Carrier, capabilities: [Last-Mile Fulfilment]}
  - {id: settle, label: Confirm and Settle, stakeholder: Customer service, capabilities: [Customer Order Service]}
```

Note:
Promise and Source is where stale stock turns into cancellations; the target is 24 hours and six handoffs [@stock-handbook-9-6].

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 1 · Capabilities
# The online goal runs through the two weakest capabilities

```diagram
type: capability-map
id: fig-deck-capabilities
title: "Order and inventory capabilities by maturity"
alt: "Two columns. Order Management: Order Capture at 2, Order Orchestration at 1, Order Payment Handling at 4. Inventory Management: Stock Visibility at 1, Replenishment at 3, Stock Counting at 2."
heat_scale: maturity
legend: auto
min_text: 9
capabilities:
  - {id: order-management, name: Order Management, level: 1, heat: 2}
  - {id: order-capture, name: Order Capture, level: 2, parent: order-management, heat: 2}
  - {id: order-orchestration, name: Order Orchestration, level: 2, parent: order-management, heat: 1}
  - {id: order-payment, name: Order Payment Handling, level: 2, parent: order-management, heat: 4}
  - {id: inventory-management, name: Inventory Management, level: 1, heat: 2}
  - {id: stock-visibility, name: Stock Visibility, level: 2, parent: inventory-management, heat: 1}
  - {id: replenishment, name: Replenishment, level: 2, parent: inventory-management, heat: 3}
  - {id: stock-control, name: Stock Counting, level: 2, parent: inventory-management, heat: 2}
```

Note:
Four applications capture orders, each with its own rules; orchestration sits inside the ERP at maturity 1 [@stock-handbook-8-6].

---

<!-- layout: section -->
# What we build first
Stock as a product, then one orchestration

---

<!-- layout: comparison -->
Kicker: 2 · Options for stock visibility
# Build the stock data product; do not extend the ERP

| Option | Freshness | Survives the ERP | Five-year cost |
| :--- | :--- | :--- | :--- |
| Nightly files with buffers | A day | Yes | Lowest, but cancellations stay |
| Extend the ERP's stock module | Hours | No | Medium |
| SaaS order management | Minutes | Yes | Highest, with per-order fees |
| Stock data product {.highlight} | 60 seconds | Yes | Medium |

Source: [@stock-handbook-17-6]

Note:
Stock visibility is differentiating, so we build. The SaaS option stays open for non-differentiating order capture.

---

<!-- layout: cards -->
Kicker: 2 · The design in three rules
# Every channel reads one stock figure through one product

## One owner
- Supply chain owns available stock
- Channel views are rules, not copies

## No new ERP consumers
- Store events and change data capture
- Survives the ERP's replacement

## Never promise stale stock
- Freshness measured per location
- Older than five minutes: excluded

Source: [@stock-handbook-10-8]

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Rollout
# A region first, then every store, on evidence

```diagram
type: units
id: fig-deck-rollout
title: "Stores promising from the single view"
alt: "In September 2024 the 30 stores of the first region promise from the single view and 150 do not; by December 2024 about 100 do and 80 do not; by March 2025 all 180 do."
unit: "fifteen stores"
note: "illustrative"
steps: ["Sep 2024 region", "Dec 2024", "Mar 2025 all"]
series:
  - {label: "On the single view", counts: [2, 7, 12]}
  - {label: "Not yet", counts: [10, 5, 0]}
```

Note:
The full rollout is released on the evidence of the minimum viable product: share of orders promised from the single view, freshness, cancellations [@stock-handbook-17-6].

---

<!-- layout: section -->
# What we ask the budget to fund
Three items in the first year

---

<!-- layout: cards -->
Kicker: 3 · First year
# EUR 7.4 million for three items that reduce the ERP's role

## Order orchestration
- About EUR 3.6 million [@stock-assumptions]
- Every channel's orders outside the ERP

## Stock data product and API
- About EUR 2.4 million [@stock-assumptions]
- An epic: region first, then all stores

## Marketplace integration
- About EUR 1.4 million [@stock-assumptions]
- Marketplace orders through the Orders API

Source: [@stock-assumptions]

Note:
The split is illustrative. Each item is measured against the vision's outcomes quarterly.

---

<!-- layout: closing -->
# Most online orders promised from one view of stock by the end of next year
Next: the stock data product contract and the first region in September
