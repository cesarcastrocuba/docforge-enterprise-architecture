---
title: "Value Stream: Fulfil Order"
doc_type: "value-stream"
subtitle: "Ship-from-store orders, from placement to delivery"
value_stream: "Fulfil Order"
stakeholder: "Online customer"
value: "Order received as promised"
version: "1.1.0"
status: "Approved"
owner: "Head of customer operations"
language: "en"
date: "2025-06-13"
data:
  stages: "data/stages.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of customer operations"
  reviewers:
    - "Business architect"
    - "Commerce domain architect"
    - "Store operations"
  approvers:
    - "Chief operating officer"
  history:
    - version: "0.9.0"
      date: "2024-01-26"
      author: "Business architect"
      changes: "First baseline of lead time, picking time, handoffs, sourcing accuracy and cancellations from system timestamps and order events, for the unified commerce vision"
    - version: "1.0.0"
      date: "2024-09-27"
      author: "Business architect"
      changes: "Baseline confirmed by walking the flow and by process mining; current-state map, root causes and future state for ship-from-store orders"
    - version: "1.1.0"
      date: "2025-06-13"
      author: "Business architect"
      changes: "Measured three months after the first Order Orchestration increment; store opening hours added after the first week"
---

# Value Stream Overview {#sec-overview}

Fulfil Order is one of Quillmere Retail Group's six value streams [@stock-handbook-9-6]. It starts when an online customer places an order and ends when the customer has the product as promised and the order is closed. This document covers one instance of it: a ship-from-store online order, from placement to delivery, for the retailer's own 180 stores; the acquired company's stores were out of scope [@stock-handbook-9-6].

The chief operating officer asked why ship-from-store orders took two days to reach customers when store staff said picking took minutes [@stock-handbook-9-6].

<!-- standards -->

# Value Stream Diagram {#sec-diagram}

The stream has five stages [@stock-handbook-9-6]; the capabilities of the level 1 and 2 capability map that enable each stage hang below it.

<!-- value-stream-diagram -->

# Value Stream Stages {#sec-stages}

<!-- value-stream-stages -->

# Capability Cross-Mapping {#sec-cross_map}

Inventory Management enables two stages, so a wrong stock figure is felt twice: the order goes to a store that cannot fill it, and the associate finds the shelf empty. Order Orchestration enables only Promise and Source, but that is where most of the lead time was lost. It was at maturity 1, with sourcing embedded in the ERP [@stock-handbook-9-6].

<!-- capability-cross-map -->

# Assessment and Opportunities {#sec-assessment}

The team walked the flow in two stores and the e-commerce operations centre, took times from systems, and confirmed the map with process mining on three months of order events [@stock-handbook-9-6].

| Measure | Current state | Future state, measured | Source |
| :--- | ---: | ---: | :--- |
| Lead time, placement to delivery | about 52 h | 24 h | [@stock-handbook-9-6] |
| Process time | 21 min | — | [@stock-handbook-9-6] |
| Handoffs | 11 | 6 | [@stock-handbook-9-6] |
| Sourcing %C&A | 72% | 94% | [@stock-handbook-9-6] |
| Orders needing manual sourcing correction | 14% | — | [@stock-handbook-9-6] |
| Cancellations for unavailable stock | 6.5% | 2.1% | [@stock-handbook-9-6] |

: Fulfil Order measures, ship-from-store orders {#tbl-measures}

The future state was measured in June 2025 on ship-from-store orders only. The figure for all online orders, which includes those sent from the distribution centres, is reported with the epic's results six months after the full rollout.

Three causes accounted for most of the lead time [@stock-handbook-9-6]:

- **Nightly batch to the ERP for sourcing**, in Promise and Source. Orders waited for the night before a store was chosen.
- **Store stock updated once a day**, in Promise and Source and Pick and Pack. Orders were sourced to stock that had already been sold.
- **Carrier pick-up booked only after packing**, in Deliver or Hand Over. Packed parcels waited for the next collection.

The future state routes orders through the orchestration service instead of the batch, uses the 60-second stock data product, and books carrier collection at sourcing time [@stock-handbook-9-6]. The changes form the first Order Orchestration increment, with a new store picking process owned by the head of customer operations.

Adding staff for online picking in the largest stores was rejected: picking was 12 minutes of a 52-hour lead time [@stock-handbook-9-6]. An hourly batch was used for six weeks as an interim measure and kept off the roadmap.

In the first week after go-live, orders sourced to stores that had just closed waited until the next morning: the sourcing rules did not know store opening hours. The hours, which a separate store system holds, were added to the stock data product, and orchestration now excludes stores within an hour of closing [@stock-handbook-9-6]. Version 1.3 of the Stock Availability API carries each store's next closing time [@stock-assumptions].
