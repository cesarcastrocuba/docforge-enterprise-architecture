---
title: "Order and Stock Platform Architecture Document"
subtitle: "The first ERP slice: order orchestration and the stock data product"
doc_type: "sad"
system: "Order and stock platform"
version: "1.1.0"
status: "approved"
owner: "Commerce domain architect"
language: "en"
date: "2026-03-20"
diagram_style: "classic"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Commerce domain architect"
  reviewers:
    - "Supply chain domain architect"
    - "Head of cloud platform"
    - "Finance systems lead"
    - "Security architecture"
  approvers:
    - "Programme design authority"
  history:
    - version: "1.0.0"
      date: "2025-12-12"
      author: "Commerce domain architect"
      changes: "Baseline for the order and stock slice after decision record 0003"
    - version: "1.1.0"
      date: "2026-03-20"
      author: "Commerce domain architect"
      changes: "Finance postings during the transition; quality scenarios; runtime view of the peak; risks with owners"
---

# Introduction and Goals {#sec-introduction_and_goals}

The order and stock platform replaces the legacy ERP's order and stock functions. It is the first of three slices into which Quillmere Retail Group divides the ERP's retirement: order and stock are built, because they are differentiating capabilities; finance, procurement and merchandise planning are bought as SaaS [@erp-handbook-19-6]. The platform goes live in September 2026, before peak [@erp-assumptions].

The platform sits behind the Orders and Stock Availability API products that consumers already use, so the storefront, the app, the stores and the marketplaces do not change when it replaces the ERP behind those products [@erp-handbook-12-3]. This document is for the programme design authority, the commerce and supply chain teams that build and run the platform, and the finance systems team that receives its postings.

<!-- standards -->

## Requirements Overview {#sec-requirements_overview}

| Requirement | Source |
| :--- | :--- |
| Accept orders from every channel through the Orders API and orchestrate them to fulfilment | Decision record 0003 |
| Keep one view of stock per product and location, fed by store sales, distribution centre movements and receipts | Stock visibility case |
| Post the financial effect of every order to finance: to the ERP until the finance slice, then to the SaaS ERP | Decision record 0003 |
| Run in the multi-region tier, outside the primary data centre | Data centre exit, wave 1 |
| Keep an exit plan with a daily export of orders and stock positions | Primary provider posture [@erp-handbook-14-6] |

: Requirements overview {#tbl-requirements}

## Quality Goals {#sec-quality_goals}

| Priority | Quality | Goal |
| :--- | :--- | :--- |
| 1 | Reliability | No accepted order lost; online ordering recovers within its 4-hour tolerance |
| 2 | Performance | Peak of about 2,000 order events a second without falling behind [@erp-assumptions] |
| 3 | Correctness | Every order's financial postings reconcile with finance each night |
| 4 | Replaceability | Finance can change from the ERP to the SaaS ERP without changing the order services |

: Quality goals {#tbl-quality-goals}

## Stakeholders {#sec-stakeholders}

| Stakeholder | Expectation |
| :--- | :--- |
| Commerce and supply chain teams | A platform they can change weekly and run themselves |
| Finance systems | Postings that reconcile, in a format that survives the finance cutover |
| Store operations | Stock that is right on the shelf-edge and in the app |
| Risk function | Failover evidence for online ordering |
| Programme design authority | Conformance with decision records 0003 and 0004 |

: Stakeholders {#tbl-stakeholders}

# Architecture Constraints {#sec-architecture_constraints}

## Technical constraints {#sec-constraints_technical}

- Runs on the primary cloud through the developer platform's paved road for web services.
- The ERP remains the finance system until the finance slice cuts over in 2028 [@erp-assumptions].
- Consumers reach orders and stock only through the published API products [@erp-handbook-12-3].

## Organisational constraints {#sec-constraints_organisational}

- No cutover in peak trading or at financial year-end [@erp-handbook-19-6].
- The order orchestration team owns the order services; the stock data product team owns stock.

## Conventions {#sec-constraints_conventions}

- Events on the event backbone use the enterprise event envelope; amounts are integers in minor units.
- Architecture decisions are recorded in MADR and indexed in this document.

# Context and Scope {#sec-context_and_scope}

## Business Context {#sec-business_context}

@fig-context shows the platform as one system with its partners.

```diagram
type: c4-context
id: fig-context
title: "Order and stock platform"
alt: "Channels (storefront, app, stores and marketplaces) place orders and read stock through the order and stock platform. The platform exchanges fulfilment requests and stock movements with the warehouse management system over the event backbone, and posts the financial effect of orders to finance, first the legacy ERP and later the SaaS ERP."
elements:
  - {id: channels, kind: system, external: true, label: "Sales channels", description: "Storefront, app, stores, marketplaces"}
  - {id: platform, kind: system, label: "Order and stock platform", description: "Orchestrates orders; keeps one view of stock"}
  - {id: wms, kind: system, external: true, label: "Warehouse management", description: "Picks and ships in the distribution centres"}
  - {id: finance, kind: system, external: true, label: "Finance system", description: "Legacy ERP, then SaaS ERP"}
relations:
  - {from: channels, to: platform, label: "Places orders, reads stock", technology: "HTTPS"}
  - {from: platform, to: wms, label: "Fulfilment and stock events", technology: "Event backbone"}
  - {from: platform, to: finance, label: "Financial postings", technology: "Batch, then API"}
```

| Partner | Inputs to the platform | Outputs from the platform |
| :--- | :--- | :--- |
| Sales channels | Orders, cancellations, returns | Acknowledgments, order status, available stock |
| Warehouse management | Picks, shipments, receipts, adjustments | Fulfilment requests |
| Finance system | Posting acknowledgments | Revenue, refund and stock valuation postings |

: Partners of the platform {#tbl-partners}

## Technical Context {#sec-technical_context}

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Orders API and Stock Availability API | HTTPS with JSON, through the API gateway | Orders and stock queries |
| Event backbone | Partitioned log | Order, stock and fulfilment events |
| Finance postings | Nightly file to the ERP until the finance slice; then the SaaS ERP's posting API | Journal lines per order |

: Technical context {#tbl-technical-context}

# Solution Strategy {#sec-solution_strategy}

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Reliability | Orders written with an outbox; warm standby in a second region | @sec-deployment_view |
| Performance | Stock as an event-sourced projection, read from a cache; orders partitioned by order number | @sec-building_block_view |
| Correctness | Finance postings generated from order events, reconciled nightly | @sec-runtime_view |
| Replaceability | A posting adapter is the only component that knows the finance system | @sec-building_blocks_level_2 |

: Solution strategy {#tbl-strategy}

The ERP's order and stock functions are not copied. The platform reimplements the capabilities, and the ERP's data model stays behind: only open orders and current stock positions are migrated [@erp-handbook-19-6].

# Building Block View {#sec-building_block_view}

## Whitebox Overall System (Level 1) {#sec-building_blocks_level_1}

@fig-containers shows the containers and their owners.

```diagram
type: c4-container
id: fig-containers
title: "Order and stock platform"
orientation: landscape
alt: "Channels call the Orders API through the gateway (the Stock Availability API, below it, answers their stock queries). The Orders API passes orders to order orchestration, which stores them in the order database and publishes order events to the event backbone. The stock service consumes stock movements from the backbone and keeps positions in the stock store; it answers the Stock Availability API. The posting adapter consumes order events and sends financial postings to the finance system."
relation_labels: technology
elements:
  - {id: channels, kind: system, external: true, label: "Sales channels", description: "Storefront, app, stores", at: [0, 0]}
  - {id: ordersapi, kind: container, label: "Orders API", technology: "REST", description: "Accepts orders", at: [0, 1]}
  - {id: orch, kind: container, label: "Order orchestration", technology: "Service", description: "Sources and routes orders", at: [0, 2]}
  - {id: orderdb, kind: database, label: "Order database", technology: "PostgreSQL", description: "Orders and outbox", at: [0, 3]}
  - {id: stockapi, kind: container, label: "Stock Availability API", technology: "REST", description: "Answers stock queries", at: [2, 1]}
  - {id: backbone, kind: queue, label: "Event backbone", technology: "Partitioned log", description: "Order and stock events", at: [1, 2]}
  - {id: poster, kind: container, label: "Posting adapter", technology: "Service", description: "Finance postings", at: [1, 1]}
  - {id: stock, kind: container, label: "Stock service", technology: "Service", description: "One view of stock", at: [2, 2]}
  - {id: stockdb, kind: database, label: "Stock store", technology: "PostgreSQL, cache", description: "Positions", at: [2, 3]}
  - {id: finance, kind: system, external: true, label: "Finance system", description: "ERP, then SaaS ERP", at: [1, 0]}
boundaries:
  - {id: platform, label: "Order and stock platform", contains: [ordersapi, orch, orderdb, stockapi, backbone, poster, stock, stockdb]}
relations:
  - {from: channels, to: ordersapi, label: "Orders", technology: "HTTPS"}
  - {from: ordersapi, to: orch, label: "Place order", technology: "gRPC"}
  - {from: orch, to: orderdb, label: "Order, outbox", technology: "SQL"}
  - {from: orch, to: backbone, label: "Order events", technology: "Events"}
  - {from: stockapi, to: stock, label: "Reads", technology: "gRPC"}
  - {from: backbone, to: stock, label: "Movements", technology: "Events"}
  - {from: stock, to: stockdb, label: "Positions", technology: "SQL"}
  - {from: backbone, to: poster, label: "Order events", technology: "Events"}
  - {from: poster, to: finance, label: "Postings", technology: "Batch, then API"}
```

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Orders API | Published API product for every channel; validates and authenticates | Order orchestration team |
| Order orchestration | Sources each order from stock, routes it to a distribution centre or a store, follows it to completion | Order orchestration team |
| Order database | Orders, their outbox rows and orchestration state | Order orchestration team |
| Stock Availability API | Published API product for available stock | Stock data product team |
| Stock service | Keeps positions per product and location from movements; reserves stock for orders | Stock data product team |
| Stock store | Positions and reservations; a cache answers reads | Stock data product team |
| Event backbone | Carries order, stock and fulfilment events | Integration platform team |
| Posting adapter | Turns order events into finance postings for whichever finance system is current | Finance systems team |

: Building blocks at level 1 {#tbl-building-blocks}

## Level 2: Order orchestration {#sec-building_blocks_level_2}

@fig-components opens order orchestration.

```diagram
type: c4-component
id: fig-components
title: "Order orchestration"
orientation: landscape
alt: "The order intake accepts orders and writes them through the order repository; the sourcing engine asks the stock service for availability and reserves stock; the router chooses a distribution centre or a store; the order state machine drives each order through its states; the outbox relay publishes order events to the backbone."
elements:
  - {id: intake, kind: component, label: "Order intake", technology: "gRPC handler", description: "Accepts and validates", at: [0, 0]}
  - {id: repo, kind: component, label: "Order repository", technology: "SQL", description: "Order and outbox together", at: [1, 0]}
  - {id: machine, kind: component, label: "Order state machine", technology: "Durable workflow", description: "Drives each order", at: [0, 1]}
  - {id: sourcing, kind: component, label: "Sourcing engine", technology: "Rules", description: "Promises from stock", at: [0, 2]}
  - {id: router, kind: component, label: "Fulfilment router", technology: "Rules", description: "Store or distribution centre", at: [1, 2]}
  - {id: relay, kind: component, label: "Outbox relay", technology: "Poller", description: "Publishes at least once", at: [2, 0]}
  - {id: stock, kind: container, external: true, label: "Stock service", technology: "gRPC", description: "Reserves stock", at: [0, 3]}
  - {id: backbone, kind: queue, external: true, label: "Event backbone", technology: "Partitioned log", description: "Order events", at: [2, 1]}
relations:
  - {from: intake, to: repo, label: "Writes order"}
  - {from: intake, to: machine, label: "Starts"}
  - {from: machine, to: sourcing, label: "Source"}
  - {from: sourcing, to: stock, label: "Reserve", technology: "gRPC"}
  - {from: sourcing, to: router, label: "Route"}
  - {from: repo, to: relay, label: "Outbox rows"}
  - {from: relay, to: backbone, label: "Publishes", technology: "Events"}
```

| Component | Responsibility |
| :--- | :--- |
| Order intake | Accepts an order once per idempotency key; rejects a repeated key with a different payload |
| Order repository | Writes the order and its outbox row in one transaction |
| Order state machine | Moves each order through accepted, sourced, released, shipped or collected, and completed; compensates on cancellation |
| Sourcing engine | Promises from the stock service's available quantity and reserves it |
| Fulfilment router | Chooses a distribution centre or a store, by stock, distance and store capacity |
| Outbox relay | Publishes committed events in order, at least once |

: Components of order orchestration {#tbl-components}

# Runtime View {#sec-runtime_view}

## Scenario 1: An online order is promised, routed and posted {#sec-runtime_order}

@fig-order shows an online order from acceptance to its finance posting.

```diagram
type: sequence
id: fig-order
title: "Online order to finance posting"
alt: "The storefront places an order through the Orders API; order orchestration reserves stock with the stock service and routes the order; it publishes OrderReleased on the event backbone; the posting adapter consumes the event and adds the order's journal lines to the night's finance file."
participants:
  - id: shop
    kind: system
    label: Storefront
  - id: orch
    kind: container
    label: Order orchestration
  - id: stock
    kind: container
    label: Stock service
  - id: poster
    kind: container
    label: Posting adapter
messages:
  - from: shop
    to: orch
    label: Place order
  - from: orch
    to: shop
    label: Accepted
    kind: reply
  - from: orch
    to: stock
    label: Reserve stock
  - from: stock
    to: orch
    label: Reserved
    kind: reply
  - from: orch
    to: poster
    label: OrderReleased event
    kind: async
  - from: poster
    to: poster
    label: Journal lines to file
```

## Scenario 2: The nightly finance reconciliation {#sec-runtime_reconciliation}

Until the finance slice, the posting adapter writes a nightly file the ERP imports. Each morning a reconciliation compares order totals in the order database with the postings the ERP accepted, by day, channel and tax location; every difference has an owner by noon. The tax location is taken from the fulfilling store for click-and-collect orders and from the delivery address for delivered orders, the rule the first parallel close of the finance slice later had to correct in the new mapping [@erp-handbook-19-6].

## Failure behaviour {#sec-runtime_failures}

| Failure | Behaviour |
| :--- | :--- |
| Stock service unavailable | Orders are accepted and wait in the sourced state; sourcing resumes when it returns |
| Event backbone unavailable | Outbox rows wait; the relay publishes them when it returns |
| ERP import fails | The file is kept; the next night's file carries both days; reconciliation flags the gap |
| Region lost | Warm standby promoted in the second region (@sec-deployment_view) |

: Failure behaviour {#tbl-failures}

# Deployment View {#sec-deployment_view}

## Infrastructure Level 1 {#sec-infrastructure_level_1}

@fig-deployment shows the platform on the primary cloud, in the multi-region tier [@erp-handbook-14-6].

```diagram
type: deployment
id: fig-deployment
title: "Order and stock platform on the primary cloud"
orientation: landscape
alt: "In the primary region, the API gateway routes to the order and stock services on the Kubernetes cluster, which use the PostgreSQL databases and the event backbone. A warm standby in the secondary region holds scaled-down services and database replicas. The legacy ERP stays in the data centre and receives the nightly finance file over a private link."
relation_labels: technology
elements:
  - {id: gateway, kind: container, label: "API gateway", technology: "Managed gateway", description: "Publishes the APIs", at: [0, 0]}
  - {id: services, kind: container, label: "Order and stock services", technology: "Kubernetes", description: "All platform services", at: [0, 1]}
  - {id: db, kind: database, label: "Databases", technology: "Managed PostgreSQL", description: "Orders and stock", at: [0, 2]}
  - {id: log, kind: queue, label: "Event backbone", technology: "Managed log", description: "Events", at: [1, 1]}
  - {id: standby, kind: container, label: "Warm standby", technology: "Kubernetes, replicas", description: "Scaled down", at: [0, 3]}
  - {id: erp, kind: system, external: true, label: "Legacy ERP", description: "Primary data centre", at: [2, 0]}
nodes:
  - {id: primary, label: "Primary region", technology: "Azure, West Europe", contains: [gateway, services, db, log]}
  - {id: secondary, label: "Secondary region", technology: "Azure, North Europe", contains: [standby]}
relations:
  - {from: gateway, to: services, label: "Routes", technology: "HTTPS"}
  - {from: services, to: db, label: "SQL", technology: "PostgreSQL"}
  - {from: services, to: log, label: "Events", technology: "Kafka protocol"}
  - {from: db, to: standby, label: "Replicates", technology: "Async"}
  - {from: services, to: erp, label: "Nightly file", technology: "Private link"}
```

## Infrastructure Level 2 {#sec-infrastructure_level_2}

The services run on the paved road for web services. The order database replicates asynchronously to the secondary region; failover is tested before go-live in the presence of the risk function [@erp-handbook-14-6]. A daily export of orders and stock positions supports the exit plan described in the wave 1 migration plan.

# Cross-cutting Concepts {#sec-cross_cutting_concepts}

## Order states {#sec-concept_order_states}

Accepted, sourced, released, shipped or ready for collection, completed; cancelled and returned from any state that allows it. The state machine is the only writer of state.

## Consistency {#sec-concept_consistency}

Within the platform, the outbox makes an order and its event one commit. Between the platform and finance, consistency is reached each night by reconciliation, not by a distributed transaction.

## Data migration {#sec-concept_migration}

Only open orders and current stock positions are migrated; order history stays in the ERP's read-only archive [@erp-handbook-19-6]. The migration was rehearsed three times on production-sized copies; each rehearsal produced a reconciliation of record counts, control totals and sampled records signed by the business data owner.

## Security {#sec-concept_security}

Channels authenticate at the gateway; services use workload identities; the finance file is signed and sent over a private link.

## Observability {#sec-concept_observability}

Order age per state, stock event lag and reconciliation differences are the three signals on the operations dashboard.

# Architecture Decisions {#sec-architecture_decisions}

<!-- adr-index -->

# Quality Requirements {#sec-quality_requirements}

## Quality Requirements Overview {#sec-quality_requirements_overview}

The quality goals of @tbl-quality-goals are refined into scenarios.

## Quality Scenarios {#sec-quality_scenarios}

| Id | Scenario | Response measure |
| :--- | :--- | :--- |
| QS-1 | The primary region is lost at 11:00 on a Saturday | Online ordering served from the secondary region within 4 hours; no accepted order lost |
| QS-2 | Peak of 2,000 order events a second for an hour | Stock event lag under 60 seconds [@erp-assumptions] |
| QS-3 | The finance system changes from the ERP to the SaaS ERP | Only the posting adapter changes; order services unchanged |
| QS-4 | The ERP's import fails for a night | No posting lost; difference reported by noon |

: Quality scenarios {#tbl-quality-scenarios}

# Risks and Technical Debts {#sec-risks_and_technical_debt}

| Risk or debt | Owner | Treatment |
| :--- | :--- | :--- |
| The nightly file is a temporary bridge until the finance slice | Finance systems lead | Removed at the finance cutover; on the bridge register |
| Store replenishment still reads one ERP interface not yet encapsulated | Supply chain domain architect | Encapsulated in the next release; the extract moved to stock events |
| The posting rules encode tax locations | Finance systems lead | Tested in every parallel close |

: Risks and technical debt {#tbl-risks}

# Glossary {#sec-glossary}

| Term | Meaning |
| :--- | :--- |
| Slice | A part of the ERP's functions retired together, with one disposition |
| Sourcing | Choosing the stock that fulfils an order |
| Posting adapter | The component that turns order events into finance journal lines |

: Glossary {#tbl-glossary}

# References {#sec-references}

- Enterprise Architecture Handbook, Sections 12.3 [@erp-handbook-12-3], 14.6 [@erp-handbook-14-6] and 19.6 [@erp-handbook-19-6].
