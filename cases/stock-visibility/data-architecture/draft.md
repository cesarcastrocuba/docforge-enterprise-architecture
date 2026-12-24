---
title: "Data Architecture: Stock Data Product"
doc_type: data-architecture
subtitle: "One view of available stock: ownership, contract, flows, quality and lifecycle"
organisation: "Quillmere Retail Group, Supply Chain domain"
language: en
date: "2025-01-17"
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data architect, supply chain"
  reviewers:
    - "Order orchestration team"
    - "ERP team"
    - "Data governance council"
  approvers:
    - "Supply chain director"
  history:
    - version: "1.0.0"
      date: "2024-05-24"
      author: "Data architect, supply chain"
      changes: "First approved version: definition, ownership, contract and event-driven sourcing"
    - version: "1.1.0"
      date: "2025-01-17"
      author: "Data architect, supply chain"
      changes: "Heartbeat and freshness monitor per location, stale locations excluded, after the first busy weekend; cycle counts as a source after the minimum viable product; adoption status"
---

# Scope {#sec-scope}

This document describes the stock data product: Quillmere's single view of available stock, and the first data product in the enterprise catalogue [@stock-handbook-10-8]. It covers what available stock means, who owns it, where it comes from, what it promises its consumers and how it is kept correct. The design of the order orchestration service that consumes it, and of the Stock Availability API that exposes it, are covered elsewhere.

Before the data product, stock was mastered in the ERP and updated from stores once a day, three channels calculated available stock three ways, and the sourcing stage of order fulfilment received correct stock data only 72% of the time [@stock-handbook-10-8]. The ERP is to be replaced within four years, so the design must not depend on ERP-specific structures.

The network is about 180 stores and three distribution centres, about 40,000 active products and about 3.2 million active product-location pairs [@stock-assumptions].

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Quillmere organizes its data in four domains: Commerce, Merchandising, Supply Chain and Finance [@stock-handbook-10-8]. Available stock belongs to **Supply Chain**: the supply chain director confirmed the definition and is the owner of the data product, accountable for what it means and for its contract. The stock data product team runs it day to day. Products belong to Merchandising, reservations and orders to Commerce, and the financial stock ledger to Finance, which keeps it in the ERP until the ERP is replaced.

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

**Available stock** is the quantity of a **product** at a **location** that can be promised to a customer now. The product keeps a position for each **stock type** (sellable, reserved, damaged, in transit), built from **stock movements** (sales, receipts, transfers, adjustments and **stock counts**). Available stock is the sellable position less open **reservations**; damaged stock and stock in transit are visible but never promised. The definition comes from the enterprise information model, which has 42 concepts in 8 subject areas [@stock-handbook-10-8].

Channel views are **derived rules, not separate calculations** [@stock-handbook-10-8]. Stock available for click and collect, for ship from store or for a marketplace is the same available stock filtered by a **channel stock rule**, such as "exclude display items" or "keep two units for walk-in customers in small stores". Rules are versioned in a rule registry owned by Commerce; changing a rule never changes the underlying figure.

## Volumes {#sec-volumes}

| Flow or store | Volume | Peak |
| :--- | :--- | :--- |
| Store sales and movements | About 2.1 million stock events a day | About 250 a second on Saturday afternoon |
| Distribution-centre movements, by change data capture | About 300,000 a day | Overnight receiving |
| Active product-location pairs | About 3.2 million | Grows with range and stores |
| Daily snapshots kept | 2 years | For forecasting and audit |

: Volumes (illustrative) {#tbl-stock-volumes}

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

@fig-stock-flow shows the flows. Store systems publish every sale and stock movement as an event; distribution-centre movements are captured from the ERP's stock tables through change data capture, so the data product does not depend on the ERP's internal design and can survive its replacement [@stock-handbook-10-8]. The stock data product combines both with open reservations from order orchestration and publishes available stock to its consumers through the Stock Availability API and a stock-changed event stream.

```diagram
type: dataflow
id: fig-stock-flow
title: "Stock data flow"
alt: "Store systems publish sales, movements and a heartbeat as events; the ERP's distribution-centre movements are captured by change data capture. Both feed the stock data product, which also reads its copy of the reservations that order orchestration publishes as events. The data product writes daily snapshots to the data platform and serves available stock through the Stock Availability API to the storefront and app, to order orchestration and to marketplaces."
orientation: landscape
elements:
  - {id: stores, kind: external, label: "Store systems", at: [0, 0]}
  - {id: erp, kind: external, label: "ERP", at: [2, 0]}
  - {id: product, kind: process, label: "1. Stock data product", at: [1, 1]}
  - {id: reservations, kind: store, label: "D1 Reservations (copy)", at: [0, 1]}
  - {id: snapshots, kind: store, label: "D2 Daily snapshots", at: [2, 1]}
  - {id: api, kind: process, label: "2. Stock API", at: [1, 2]}
  - {id: channels, kind: external, label: "Storefront and app", at: [1, 3]}
  - {id: orchestration, kind: external, label: "Order orchestration", at: [0, 3]}
  - {id: marketplaces, kind: external, label: "Marketplaces", at: [2, 3]}
relations:
  - {from: orchestration, to: reservations, label: "reservation events"}
  - {from: stores, to: product, label: "stock events, heartbeat"}
  - {from: erp, to: product, label: "DC changes (CDC)"}
  - {from: reservations, to: product, label: "open reservations"}
  - {from: product, to: snapshots, label: "daily"}
  - {from: product, to: api, label: "available stock"}
  - {from: api, to: channels, label: "availability"}
  - {from: api, to: orchestration, label: "availability"}
  - {from: api, to: marketplaces, label: "availability"}
```

Order orchestration owns reservations and publishes each change; the data product keeps a copy only to subtract them.

**Heartbeats.** Every store publisher sends a heartbeat each 60 seconds through the same outbox and the same topic as its stock events, with the sequence number of the last movement it published. The change data capture connector does the same for each distribution centre. A heartbeat counts as complete when the product has applied every movement up to that number, and the age of a location's data is the age of its newest complete heartbeat. A store that is closed or sells nothing for an hour therefore stays fresh, while a stalled publisher or a lost event makes the store stale after five minutes [@stock-assumptions]. The age of the newest movement was considered first and rejected: every store would have become stale each night, and small stores several times a day.

Lineage runs from the identifiers every movement carries: the product identifier from the PIM, the location identifier from the location master and the source system's movement identifier. An available-stock figure can be traced to the movements and reservations it was computed from, and a snapshot to the figures of that day.

# Master and Reference Data {#sec-master_and_reference_data}

The global data rules require the product and location identifiers of the information model [@stock-handbook-10-8]. A movement with an unknown product or location is rejected to a quarantine stream with the reason, never silently mapped. Product data is mastered in the PIM in coexistence style; locations in the location master owned by Supply Chain. Stock types and channel stock rules are reference data, versioned and published with the data product.

# Data Quality {#sec-data_quality}

Available stock is a critical data element with a steward and a published quality measure; it is one of 26 critical data elements with quality targets [@stock-handbook-10-8].

| Dimension | Measure | Threshold | Owner |
| :--- | :--- | :--- | :--- |
| Timeliness | Time from a store sale to the change in available stock | 60 seconds | Stock data product team |
| Timeliness, per location | Age of the newest complete heartbeat of each location | Under 5 minutes, or the location is excluded from promising | Stock data product team |
| Completeness | Active product-location pairs present | At least 99.5% | Stock data product team |
| Accuracy | Difference between system stock and cycle counts, by store | Reported weekly; under 2% of counted lines (illustrative) | Store operations team |
| Validity | Movements rejected to quarantine | Under 0.1% a day | Source system owners |
| Uniqueness | Movements applied twice | Zero; movement identifiers are deduplicated | Stock data product team |

: Quality measures of the stock data product {#tbl-stock-quality}

The freshness and completeness thresholds are the data contract's [@stock-handbook-10-8]; the five-minute rule was added after the first busy weekend, when a store's event publisher stalled for 40 minutes after a network fault and online orders were promised from stock already sold [@stock-handbook-10-8]. Version 1.0 measured the newest event of the whole product, and 29 healthy stores kept that figure fresh while one was silent [@stock-assumptions]. Orchestration now excludes a location whose data is older than five minutes.

# Metadata {#sec-metadata}

The data product is registered in the data catalogue with its owner, its contract, its consumers, its quality measures and their current values. The contract specifies the schema by product, location and stock type, the freshness objective of 60 seconds from a store sale, completeness of at least 99.5% of active product-location pairs, availability matching the orchestration service, and versioning rules [@stock-handbook-10-8]. Consumers are registered by name, so that a breaking change reaches each of them.

# Security and Classification {#sec-security_and_classification}

Available stock, movements and reservations are internal; they hold no personal data. The financial stock ledger is confidential and stays in Finance's domain. Reservations carry an order identifier but no customer data; a consumer that needs the customer reads the order from Commerce. Marketplaces see availability only for the products they list and only through the API, never the quantities behind a channel rule.

| Role | Available stock | Movements | Snapshots | Stock ledger |
| :--- | :--- | :--- | :--- | :--- |
| Storefront, app, marketplaces | Read through the API | — | — | — |
| Order orchestration | Read through the API and events | — | — | — |
| Forecasting team | — | — | Read | — |
| Stock data product team | Administer | Administer | Administer | — |
| Finance | — | — | Read | Own |

: Access by role {#tbl-stock-access}

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Available stock is current state; its history lives in daily snapshots, kept for two years for forecasting and audit. Movements stay 30 days on the event stream. The current state is rebuilt from the latest daily snapshot and a replay of the movements after it, so 30 days leave room to go back to an earlier snapshot when a rule or a movement was wrong; the rebuild is rehearsed every quarter. The financial record of a movement stays in the stock ledger for ten years. Reservations are held as a copy, which leaves the active set when order orchestration reports the order fulfilled or cancelled.

# Integration and Interoperability {#sec-integration_and_interoperability}

Consumers moved to the data product one by one: the orchestration service first, then the storefront and app, and the old channel-specific calculations are retired as their last consumer leaves [@stock-handbook-10-8]. The state at the date of this version [@stock-assumptions]:

| Consumer | State in January 2025 | Next step |
| :--- | :--- | :--- |
| Order orchestration | Reads the product in about 100 stores; 70% of the first region's online orders promised from the single view [@stock-handbook-17-6] | All 180 stores by the end of March 2025 |
| Storefront and app | Product pages of the same stores read the API | Web shop calculation retired in March 2025 |
| Store systems, click and collect | First region only | Store calculation retired in March 2025, store by store |
| Marketplace connector | Reads distribution-centre stock through the API since October 2024 | Connector's own calculation retired in March 2025 |

: Consumers of the stock data product {#tbl-stock-adoption}

The product is measured against the target of 80% of online orders promised from the single view by the end of 2025.

Two alternatives were considered and rejected. Increasing the frequency of store updates to the ERP would have kept the ERP as the single source, tied stock visibility to a system due for replacement and still missed 60 seconds. A vendor inventory visibility product met most needs but required its own identifiers; the decision was deferred to the ERP replacement [@stock-handbook-10-8].

When the ERP is replaced, only the change data capture source changes: the data product's contract, identifiers and consumers stay as they are.
