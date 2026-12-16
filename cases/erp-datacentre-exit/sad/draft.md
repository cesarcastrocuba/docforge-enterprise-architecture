# Order and Stock Platform Architecture Document

*The first ERP slice: order orchestration and the stock data product*

2026-03-20
<a id="sec-introduction_and_goals"></a>

# Introduction and Goals

The order and stock platform replaces the legacy ERP's order and stock functions. It is the first of three slices into which Quillmere Retail Group divides the ERP's retirement: order and stock are built, because they are differentiating capabilities; finance, procurement and merchandise planning are bought as SaaS [1]. The platform goes live in September 2026, before peak [2].

The platform sits behind the Orders and Stock Availability API products that consumers already use, so the storefront, the app, the stores and the marketplaces do not change when it replaces the ERP behind those products [3]. This document is for the programme design authority, the commerce and supply chain teams that build and run the platform, and the finance systems team that receives its postings.

This document follows [arc42 9.1](https://arc42.org), [C4 model](https://c4model.com) and ISO/IEC/IEEE 42010:2022 (viewpoints annex). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-requirements_overview"></a>

## Requirements Overview

<a id="tbl-requirements"></a>**Table 1.** Requirements overview

| Requirement | Source |
| :--- | :--- |
| Accept orders from every channel through the Orders API and orchestrate them to fulfilment | Decision record 0003 |
| Keep one view of stock per product and location, fed by store sales, distribution centre movements and receipts | Stock visibility case |
| Post the financial effect of every order to finance: to the ERP until the finance slice, then to the SaaS ERP | Decision record 0003 |
| Run in the multi-region tier, outside the primary data centre | Data centre exit, wave 1 |
| Keep an exit plan with a daily export of orders and stock positions | Primary provider posture [4] |

<a id="sec-quality_goals"></a>

## Quality Goals

<a id="tbl-quality-goals"></a>**Table 2.** Quality goals

| Priority | Quality | Goal |
| :--- | :--- | :--- |
| 1 | Reliability | No accepted order lost; online ordering recovers within its 4-hour tolerance |
| 2 | Performance | Peak of about 2,000 order events a second without falling behind [2] |
| 3 | Correctness | Every order's financial postings reconcile with finance each night |
| 4 | Replaceability | Finance can change from the ERP to the SaaS ERP without changing the order services |

<a id="sec-stakeholders"></a>

## Stakeholders

<a id="tbl-stakeholders"></a>**Table 3.** Stakeholders

| Stakeholder | Expectation |
| :--- | :--- |
| Commerce and supply chain teams | A platform they can change weekly and run themselves |
| Finance systems | Postings that reconcile, in a format that survives the finance cutover |
| Store operations | Stock that is right on the shelf-edge and in the app |
| Risk function | Failover evidence for online ordering |
| Programme design authority | Conformance with decision records 0003 and 0004 |

<a id="sec-architecture_constraints"></a>

# Architecture Constraints

<a id="sec-constraints_technical"></a>

## Technical constraints

- Runs on the primary cloud through the developer platform's paved road for web services.
- The ERP remains the finance system until the finance slice cuts over in 2028 [2].
- Consumers reach orders and stock only through the published API products [3].

<a id="sec-constraints_organisational"></a>

## Organisational constraints

- No cutover in peak trading or at financial year-end [1].
- The order orchestration team owns the order services; the stock data product team owns stock.

<a id="sec-constraints_conventions"></a>

## Conventions

- Events on the event backbone use the enterprise event envelope; amounts are integers in minor units.
- Architecture decisions are recorded in MADR and indexed in this document.

<a id="sec-context_and_scope"></a>

# Context and Scope

<a id="sec-business_context"></a>

## Business Context

[Figure 1](#fig-context) shows the platform as one system with its partners.

<a id="fig-context"></a>

![Channels (storefront, app, stores and marketplaces) place orders and read stock through the order and stock platform. The platform exchanges fulfilment requests and stock movements with the warehouse management system over the event backbone, and posts the financial effect of orders to finance, first the legacy ERP and later the SaaS ERP.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Order and stock platform

<a id="tbl-partners"></a>**Table 4.** Partners of the platform

| Partner | Inputs to the platform | Outputs from the platform |
| :--- | :--- | :--- |
| Sales channels | Orders, cancellations, returns | Acknowledgments, order status, available stock |
| Warehouse management | Picks, shipments, receipts, adjustments | Fulfilment requests |
| Finance system | Posting acknowledgments | Revenue, refund and stock valuation postings |

<a id="sec-technical_context"></a>

## Technical Context

<a id="tbl-technical-context"></a>**Table 5.** Technical context

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Orders API and Stock Availability API | HTTPS with JSON, through the API gateway | Orders and stock queries |
| Event backbone | Partitioned log | Order, stock and fulfilment events |
| Finance postings | Nightly file to the ERP until the finance slice; then the SaaS ERP's posting API | Journal lines per order |

<a id="sec-solution_strategy"></a>

# Solution Strategy

<a id="tbl-strategy"></a>**Table 6.** Solution strategy

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Reliability | Orders written with an outbox; warm standby in a second region | [Deployment View](#sec-deployment_view) |
| Performance | Stock as an event-sourced projection, read from a cache; orders partitioned by order number | [Building Block View](#sec-building_block_view) |
| Correctness | Finance postings generated from order events, reconciled nightly | [Runtime View](#sec-runtime_view) |
| Replaceability | A posting adapter is the only component that knows the finance system | [Level 2: Order orchestration](#sec-building_blocks_level_2) |

The ERP's order and stock functions are not copied. The platform reimplements the capabilities, and the ERP's data model stays behind: only open orders and current stock positions are migrated [1].

<a id="sec-building_block_view"></a>

# Building Block View

<a id="sec-building_blocks_level_1"></a>

## Whitebox Overall System (Level 1)

[Figure 2](#fig-containers) shows the containers and their owners.

<a id="fig-containers"></a>

![Channels call the Orders API through the gateway (the Stock Availability API, below it, answers their stock queries). The Orders API passes orders to order orchestration, which stores them in the order database and publishes order events to the event backbone. The stock service consumes stock movements from the backbone and keeps positions in the stock store; it answers the Stock Availability API. The posting adapter consumes order events and sends financial postings to the finance system.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Order and stock platform

<a id="tbl-building-blocks"></a>**Table 7.** Building blocks at level 1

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

<a id="sec-building_blocks_level_2"></a>

## Level 2: Order orchestration

[Figure 3](#fig-components) opens order orchestration.

<a id="fig-components"></a>

![The order intake accepts orders and writes them through the order repository; the sourcing engine asks the stock service for availability and reserves stock; the router chooses a distribution centre or a store; the order state machine drives each order through its states; the outbox relay publishes order events to the backbone.](draft_files/diagram-3.svg)

Figure 3. Component diagram: Order orchestration

<a id="tbl-components"></a>**Table 8.** Components of order orchestration

| Component | Responsibility |
| :--- | :--- |
| Order intake | Accepts an order once per idempotency key; rejects a repeated key with a different payload |
| Order repository | Writes the order and its outbox row in one transaction |
| Order state machine | Moves each order through accepted, sourced, released, shipped or collected, and completed; compensates on cancellation |
| Sourcing engine | Promises from the stock service's available quantity and reserves it |
| Fulfilment router | Chooses a distribution centre or a store, by stock, distance and store capacity |
| Outbox relay | Publishes committed events in order, at least once |

<a id="sec-runtime_view"></a>

# Runtime View

<a id="sec-runtime_order"></a>

## Scenario 1: An online order is promised, routed and posted

[Figure 4](#fig-order) shows an online order from acceptance to its finance posting.

<a id="fig-order"></a>

![The storefront places an order through the Orders API; order orchestration reserves stock with the stock service and routes the order; it publishes OrderReleased on the event backbone; the posting adapter consumes the event and adds the order's journal lines to the night's finance file.](draft_files/diagram-4.svg)

Figure 4. Sequence diagram: Online order to finance posting

<a id="sec-runtime_reconciliation"></a>

## Scenario 2: The nightly finance reconciliation

Until the finance slice, the posting adapter writes a nightly file the ERP imports. Each morning a reconciliation compares order totals in the order database with the postings the ERP accepted, by day, channel and tax location; every difference has an owner by noon. The tax location is taken from the fulfilling store for click-and-collect orders and from the delivery address for delivered orders, the rule the first parallel close of the finance slice later had to correct in the new mapping [1].

<a id="sec-runtime_failures"></a>

## Failure behaviour

<a id="tbl-failures"></a>**Table 9.** Failure behaviour

| Failure | Behaviour |
| :--- | :--- |
| Stock service unavailable | Orders are accepted and wait in the sourced state; sourcing resumes when it returns |
| Event backbone unavailable | Outbox rows wait; the relay publishes them when it returns |
| ERP import fails | The file is kept; the next night's file carries both days; reconciliation flags the gap |
| Region lost | Warm standby promoted in the second region ([Deployment View](#sec-deployment_view)) |

<a id="sec-deployment_view"></a>

# Deployment View

<a id="sec-infrastructure_level_1"></a>

## Infrastructure Level 1

[Figure 5](#fig-deployment) shows the platform on the primary cloud, in the multi-region tier [4].

<a id="fig-deployment"></a>

![In the primary region, the API gateway routes to the order and stock services on the Kubernetes cluster, which use the PostgreSQL databases and the event backbone. A warm standby in the secondary region holds scaled-down services and database replicas. The legacy ERP stays in the data centre and receives the nightly finance file over a private link.](draft_files/diagram-5.svg)

Figure 5. Deployment diagram: Order and stock platform on the primary cloud

<a id="sec-infrastructure_level_2"></a>

## Infrastructure Level 2

The services run on the paved road for web services. The order database replicates asynchronously to the secondary region; failover is tested before go-live in the presence of the risk function [4]. A daily export of orders and stock positions supports the exit plan described in the wave 1 migration plan.

<a id="sec-cross_cutting_concepts"></a>

# Cross-cutting Concepts

<a id="sec-concept_order_states"></a>

## Order states

Accepted, sourced, released, shipped or ready for collection, completed; cancelled and returned from any state that allows it. The state machine is the only writer of state.

<a id="sec-concept_consistency"></a>

## Consistency

Within the platform, the outbox makes an order and its event one commit. Between the platform and finance, consistency is reached each night by reconciliation, not by a distributed transaction.

<a id="sec-concept_migration"></a>

## Data migration

Only open orders and current stock positions are migrated; order history stays in the ERP's read-only archive [1]. The migration was rehearsed three times on production-sized copies; each rehearsal produced a reconciliation of record counts, control totals and sampled records signed by the business data owner.

<a id="sec-concept_security"></a>

## Security

Channels authenticate at the gateway; services use workload identities; the finance file is signed and sent over a private link.

<a id="sec-concept_observability"></a>

## Observability

Order age per state, stock event lag and reconciliation differences are the three signals on the operations dashboard.

<a id="sec-architecture_decisions"></a>

# Architecture Decisions

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| ADR-0003 | [Build order and stock, buy finance and merchandise planning](adr/0003-build-order-and-stock-buy-finance/draft.md) | accepted | 2025-09-19 |
| ADR-0004 | [Retire custom ERP reports opened by fewer than five people a year](adr/0004-retire-unused-custom-reports/draft.md) | accepted | 2026-02-13 |

<a id="sec-quality_requirements"></a>

# Quality Requirements

<a id="sec-quality_requirements_overview"></a>

## Quality Requirements Overview

The quality goals of [Table 2](#tbl-quality-goals) are refined into scenarios.

<a id="sec-quality_scenarios"></a>

## Quality Scenarios

<a id="tbl-quality-scenarios"></a>**Table 11.** Quality scenarios

| Id | Scenario | Response measure |
| :--- | :--- | :--- |
| QS-1 | The primary region is lost at 11:00 on a Saturday | Online ordering served from the secondary region within 4 hours; no accepted order lost |
| QS-2 | Peak of 2,000 order events a second for an hour | Stock event lag under 60 seconds [2] |
| QS-3 | The finance system changes from the ERP to the SaaS ERP | Only the posting adapter changes; order services unchanged |
| QS-4 | The ERP's import fails for a night | No posting lost; difference reported by noon |

<a id="sec-risks_and_technical_debt"></a>

# Risks and Technical Debts

<a id="tbl-risks"></a>**Table 12.** Risks and technical debt

| Risk or debt | Owner | Treatment |
| :--- | :--- | :--- |
| The nightly file is a temporary bridge until the finance slice | Finance systems lead | Removed at the finance cutover; on the bridge register |
| Store replenishment still reads one ERP interface not yet encapsulated | Supply chain domain architect | Encapsulated in the next release; the extract moved to stock events |
| The posting rules encode tax locations | Finance systems lead | Tested in every parallel close |

<a id="sec-glossary"></a>

# Glossary

<a id="tbl-glossary"></a>**Table 13.** Glossary

| Term | Meaning |
| :--- | :--- |
| Slice | A part of the ERP's functions retired together, with one disposition |
| Sourcing | Choosing the stock that fulfils an order |
| Posting adapter | The component that turns order events into finance journal lines |

<a id="sec-references"></a>

# References

- Enterprise Architecture Handbook, Sections 12.3 [3], 14.6 [4] and 19.6 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API strategy and API products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.6: First data centre exit wave*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
