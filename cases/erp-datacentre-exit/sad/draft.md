# Order and Stock Platform Architecture Document

*The first ERP slice: order orchestration and the stock data product*

2026-03-20
<a id="sec-introduction_and_goals"></a>

# Introduction and Goals

The order and stock platform replaces the legacy ERP's order and stock functions. It is the first of three slices into which Quillmere Retail Group divides the ERP's retirement: order and stock are built, because they are differentiating capabilities; finance, procurement and merchandise planning are bought as SaaS [1]. The platform is planned to go live in September 2026, before peak [2].

It does not start from nothing. The stock visibility programme took sourcing out of the ERP and built the stock data product, and wave 1 of the data centre exit moved the order management system to the primary cloud in September 2025. Both still depend on the ERP: the order management system writes every order to it through the queue of the ERP adapter, and the stock data product receives the distribution centres' movements from its stock ledger, as events that the stock interface publishes. The ERP also takes in each store's sales once a day and posts them to its ledger. This slice extends the two services with the functions the ERP still holds, so that the platform becomes the system of record for orders and stock, and the source of the finance postings for orders and store sales. This document calls the extended order management system *order orchestration* and the extended data product *the stock service*.

The platform sits behind the Orders and Stock Availability API products that consumers already use, so the storefront, the app, the stores and the marketplaces do not change when it replaces the ERP behind those products [3]. This document is for the programme design authority, the commerce and supply chain teams that build and run the platform, and the finance systems team that receives its postings.

This document follows [arc42 9.1](https://arc42.org), [C4 model](https://c4model.com) and ISO/IEC/IEEE 42010:2022 (viewpoints annex). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-requirements_overview"></a>

## Requirements Overview

<a id="tbl-requirements"></a>**Table 1.** Requirements overview

| Requirement | Source |
| :--- | :--- |
| Accept orders from every channel through the Orders API and orchestrate them to fulfilment | Decision record 0003 |
| Keep one view of stock per product and location, fed by store sales, distribution centre movements and receipts | Stock visibility case |
| Post the financial effect of every order and every store sale to finance: to the ERP until the finance slice, then to the SaaS ERP | Decision record 0003 |
| Run in the multi-region tier, outside the primary data centre | Data centre exit, wave 1 |
| Keep an exit plan with a daily export of orders and stock positions | Primary provider posture [4] |

<a id="sec-quality_goals"></a>

## Quality Goals

<a id="tbl-quality-goals"></a>**Table 2.** Quality goals

| Priority | Quality | Goal |
| :--- | :--- | :--- |
| 1 | Reliability | Online ordering recovers within its 4-hour tolerance; at most 5 minutes of orders need recovery after a region loss, and each channel keeps a record from which its orders are found |
| 2 | Performance | A design load of 2,000 events a second (order, stock and till events together), set well above the expected peak, without falling behind [2] |
| 3 | Correctness | The postings of every order and store sale reconcile with finance each night |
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
- The ERP remains the finance system until the finance slice cuts over, planned for 1 April 2028 [2].
- Consumers reach orders and stock only through the published API products [3].
- Enterprise principle EP-06 allows integration through APIs, events and data products, not through another application's files. The ERP accepts postings only as a file, so the nightly file runs under exception EX-038, granted by the design authority in December 2025. Its owner is the finance systems lead, and it expires on 31 May 2028, the planned switch-off [2].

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

![Channels (storefront, app, stores and marketplaces) place orders, send till sales and read stock through the order and stock platform. The platform exchanges fulfilment requests and stock movements with the warehouse management system over the event backbone, posts the financial effect of orders and store sales to finance, first the legacy ERP and later the SaaS ERP, and captures payments and reads authorizations at the payment providers.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Order and stock platform

<a id="tbl-partners"></a>**Table 4.** Partners of the platform

| Partner | Inputs to the platform | Outputs from the platform |
| :--- | :--- | :--- |
| Sales channels | Orders, cancellations, returns; till sales and refunds; after a region loss, the order requests each channel kept | Acknowledgments, order status, available stock |
| Payment providers | Authorizations with order number and idempotency key | Captures, releases and refunds |
| Warehouse management | Picks, shipments, receipts, adjustments | Fulfilment requests |
| Finance system | Posting acknowledgments | Sales and refund postings, stock valuation, goods receipts |

<a id="sec-technical_context"></a>

## Technical Context

<a id="tbl-technical-context"></a>**Table 5.** Technical context

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Orders API and Stock Availability API | HTTPS with JSON, through the API gateway | Orders and stock queries |
| Event backbone | Partitioned log | Order, stock and fulfilment events; till sales from every store on the standard store profile |
| Payment API | HTTPS with JSON, from order orchestration | Captures and the list of authorizations |
| Order journal | Files in the second region, copied to the second provider; read only in a recovery | Order requests of the storefront, the app and the call centre |
| Finance postings | Nightly file to the ERP until the finance slice; then the SaaS ERP's posting API | Journal lines per order; day totals per company code, store, tax rate and payment method for till sales; stock valuation and goods receipts |

The order journal belongs to the storefront team and lies outside the platform. The storefront, the app and the call centre write each order request to it before they call the Orders API, and it keeps seven days. Every 15 minutes a copy goes to the second provider, because the loss of the primary provider would take both regions. If the journal cannot be written, the order is still sent and an alert is raised [2].

<a id="sec-solution_strategy"></a>

# Solution Strategy

<a id="tbl-strategy"></a>**Table 6.** Solution strategy

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Reliability | Orders written with an outbox; warm standby in a second region | [Deployment View](#sec-deployment_view) |
| Performance | Stock as an event-sourced projection, read from a cache; orders partitioned by order number | [Building Block View](#sec-building_block_view) |
| Correctness | One owner per fact: order orchestration owns reservations, the stock service owns positions | [Reservations](#sec-concept_reservations) |
| Correctness | Finance postings generated from order, till sale and stock events, reconciled nightly | [Runtime View](#sec-runtime_view) |
| Replaceability | A posting adapter is the only component that knows the finance system | [Level 2: Order orchestration](#sec-building_blocks_level_2) |

The ERP's order and stock functions are not copied. The platform reimplements the capabilities, and the ERP's data model stays behind: only open orders and current stock positions are migrated [1].

Three alternatives were weighed when the baseline was set:

<a id="tbl-strategy-alternatives"></a>**Table 7.** Alternatives not chosen

| Alternative | Why it was not chosen |
| :--- | :--- |
| Keep reservations in the stock service | An order and its reservation would commit in two services; a failure between them leaves stock held for no order, or an order without stock |
| Synchronous replication of the order database between regions | No order would be at risk in a region loss, but every order would wait for the second region, and an outage there would stop order taking in both |
| Post to finance at the moment of sale | The ERP accepts postings only by file, and a slow finance system would delay orders |

<a id="sec-building_block_view"></a>

# Building Block View

<a id="sec-building_blocks_level_1"></a>

## Whitebox Overall System (Level 1)

[Figure 2](#fig-containers) shows the containers and their owners. The payment providers and the warehouse management system are left out of it to keep it readable. Order orchestration is the only container that calls the payment providers, and the warehouse system exchanges its events through the backbone.

<a id="fig-containers"></a>

![Channels call the Orders API through the gateway (the Stock Availability API, below it, answers their stock queries). The tills publish their sales straight to the event backbone. The Orders API passes orders to order orchestration, which stores orders and their reservations in the order database and publishes order and reservation events to the event backbone. The stock service consumes stock movements and reservations from the backbone and keeps positions in the stock store; it answers the Stock Availability API. The posting adapter consumes order events, till sales and stock events and sends financial postings to the finance system.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Order and stock platform

<a id="tbl-building-blocks"></a>**Table 8.** Building blocks at level 1

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Orders API | Published API product for every channel; validates and authenticates | Order orchestration team |
| Order orchestration | Sources each order from available stock, reserves the stock, routes the order to a distribution centre or a store and follows it to completion | Order orchestration team |
| Order database | Orders, reservations, outbox rows and orchestration state | Order orchestration team |
| Stock Availability API | Published API product for available stock | Stock data product team |
| Stock service | Keeps positions per product and location from movements; subtracts open reservations to give available stock | Stock data product team |
| Stock store | Positions and a copy of open reservations; a cache answers reads | Stock data product team |
| Event backbone | Carries order, stock and fulfilment events, and the sales the tills publish | Integration platform team |
| Posting adapter | Turns order, till sale and stock events into finance postings for whichever finance system is current | Finance systems team |

<a id="sec-building_blocks_level_2"></a>

## Level 2: Order orchestration

[Figure 3](#fig-components) opens order orchestration.

<a id="fig-components"></a>

![The order intake accepts orders and writes them through the order repository; the order state machine drives each order through its states; the sourcing engine asks the stock service for available stock and passes the candidate locations to the fulfilment router, which chooses a distribution centre or a store and writes the reservation through the order repository; the outbox relay publishes order and reservation events to the backbone.](draft_files/diagram-3.svg)

Figure 3. Component diagram: Order orchestration

<a id="tbl-components"></a>**Table 9.** Components of order orchestration

| Component | Responsibility |
| :--- | :--- |
| Order intake | Accepts an order once per idempotency key; rejects a repeated key with a different payload |
| Order repository | Writes an order, its reservation and the outbox row in one transaction |
| Order state machine | Moves each order through accepted, sourced, released, shipped or collected, and completed; compensates on cancellation |
| Sourcing engine | Reads the stock service's available quantity and lists the locations that can fulfil the order; leaves out a location the stock service marks as stale |
| Fulfilment router | Chooses a distribution centre or a store, by stock, distance and store capacity, and reserves the stock there |
| Outbox relay | Publishes committed events in order, at least once |

<a id="sec-runtime_view"></a>

# Runtime View

The order comes first, then the nightly reconciliation with finance and the loss of a region.

<a id="sec-runtime_order"></a>

## Scenario 1: An online order is promised, routed and posted

[Figure 4](#fig-order) shows an online order from acceptance to its finance posting.

<a id="fig-order"></a>

![The storefront places an order and order orchestration answers that it is accepted. Orchestration asks the stock service for available stock, receives the quantities per location and reserves the stock in its own database. It publishes a StockReserved event, which the stock service subtracts, and later an OrderShipped event, which the posting adapter turns into journal lines for the night's finance file.](draft_files/diagram-4.svg)

Figure 4. Sequence diagram: Online order to finance posting

Between the stock service's reply and the StockReserved event, orchestration reserves the stock in its own database ([Reservations](#sec-concept_reservations)). The posting adapter turns OrderShipped into journal lines for the night's finance file. The posting follows shipment or collection, because that is when the sale is recognised; a cancelled order that never ships leaves no journal line.

A walk-in sale never becomes an order. The till publishes it to the event backbone, where the stock service takes the units off the store's position and the posting adapter adds the amount to the store's day total. An order that is paid or collected in a store is posted from its order event only: the till record carries the order number, and the posting adapter leaves it out of the day total [2].

<a id="sec-runtime_reconciliation"></a>

## Scenario 2: The nightly finance reconciliation

Until the finance slice, the posting adapter writes a nightly file the ERP imports. Each morning a reconciliation compares order totals in the order database with the postings the ERP accepted, by day, channel and tax location. For store sales it compares the posted day total of each store with the closing total its tills send. Every difference has an owner by noon. A sale made offline that arrives after the file has gone is posted the next night under its own date [2]. The tax location is taken from the store for walk-in sales, from the fulfilling store for click-and-collect orders and from the delivery address for delivered orders, the rule the ERP applies today. The finance slice has to carry the same rule into the SaaS ERP's mapping, so it is written as a test case for the parallel closes.

<a id="sec-runtime_region_loss"></a>

## Scenario 3: The primary region is lost

1. The on-call lead declares the failover; the standby database is promoted, services are scaled out and traffic is moved. The recovery objective for the order services is 1 hour [2].
2. Replication is asynchronous, so orders of the last 5 minutes at most may be missing from the promoted database.
3. Each channel's record of the last hour is compared with the orders in the promoted database, as in [Table 10](#tbl-order-recovery), and the missing orders are listed. The payment providers' authorizations are the cross-check: one without an order shows that something is still missing.
4. The missing orders are submitted again through the Orders API with their original idempotency key, so an order that did replicate is not created twice.
5. The relay publishes the last hour's outbox rows again to the second region's backbone. The tills send their sales of the last hour again too. Consumers ignore events they have already applied, so no sale is posted twice.

<a id="tbl-order-recovery"></a>**Table 10.** Where the last orders are recovered from, by channel [2]

| Channel | Record the orders are recovered from | If the record is missing |
| :--- | :--- | :--- |
| Storefront, app, call centre | Order journal in the second region | The authorization gives the customer; customer service calls the same day |
| Marketplaces | The marketplace's own order list, read again through its order API for the last hour | The marketplace shows the order as unconfirmed, and it is read in the next hourly comparison |
| Stores | Tills keep the orders staff take for seven days and send the last hour again | The store calls the customer from the printed receipt copy |

<a id="sec-runtime_failures"></a>

## Failure behaviour

<a id="tbl-failures"></a>**Table 11.** Failure behaviour

| Failure | Behaviour |
| :--- | :--- |
| Stock service unavailable | Orders are accepted and stay in the accepted state; sourcing resumes when it returns. After 15 minutes the storefront stops offering same-day collection [2] |
| Two orders compete for the last unit | The second reservation fails its check and the order is sourced from another location, or the customer is told before payment is captured |
| A store cannot find a reserved unit | The store rejects the pick; the state machine releases the reservation and sources the order again |
| Event backbone unavailable | Outbox rows wait; the relay publishes them when it returns |
| ERP import fails | The file is kept; the next night's file carries both days; reconciliation flags the gap |
| Region lost | Warm standby promoted in the second region; missing orders recovered as in [Scenario 3: The primary region is lost](#sec-runtime_region_loss) |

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

The services run on the paved road for web services. The order database replicates asynchronously to the secondary region, with a recovery point objective of 5 minutes, the figure the operational resilience plan sets for the order services [2]. Replication lag above 1 minute raises an alert. Failover is tested before go-live in the presence of the risk function [4]. A daily export of orders and stock positions supports the exit plan described in the wave 1 migration plan.

Until the cutover, that plan recovers the orders made since the last export from the ERP. Afterwards the ERP no longer receives them, and the order journal takes its place: its copy at the second provider, with the marketplaces' order lists and the tills' own records, keeps the recovery point for the loss of the whole provider at 15 minutes. Stock positions restored from the export can be a day old. A location is promised again only when it has sent its movements since the export again; tills and the warehouse management system keep them for seven days. The yearly exit exercise of October 2026 is planned to test both [2].

<a id="sec-cross_cutting_concepts"></a>

# Cross-cutting Concepts

<a id="sec-concept_order_states"></a>

## Order states

Accepted, sourced, released, shipped or ready for collection, completed; cancelled and returned from any state that allows it. The state machine is the only writer of state.

<a id="sec-concept_reservations"></a>

## Reservations

Order orchestration owns reservations; the stock service owns positions. A reservation is written in the same transaction as the move to *sourced*, and its event tells the stock service to subtract it. Until that event is applied, the available quantity is slightly out of date. Orchestration therefore keeps one row per product and location with the quantity it has reserved since the last figure it read, and increases it only if the total stays within that figure. Two orders cannot take the same last unit online. A shopper in a store still can, which is why each store keeps a safety stock and may reject a pick.

A reservation ends when the order ships, is collected or is cancelled. An hourly job lists reservations older than the order's promised date for the order orchestration team.

<a id="sec-concept_consistency"></a>

## Consistency

Within the platform, the outbox makes an order and its event one commit. Between the platform and finance, consistency is reached each night by reconciliation, not by a distributed transaction.

<a id="sec-concept_migration"></a>

## Data migration

Only open orders and current stock positions are migrated; order history stays in the ERP's read-only archive [1]. Three rehearsals on production-sized copies are planned for May, June and August 2026 [2]. Each one produces a reconciliation of record counts, control totals and sampled records, signed by the head of customer operations for orders, the supply chain director for stock and the finance systems lead for a day of postings, store sales included. The slice does not cut over while a break is unexplained.

The cutover is planned for the weekend of 26 and 27 September 2026. In the same month the integration of the acquired retailer, Vantmoor, moves its ledger onto this ERP (1 September) and its last eight stores onto the group's tills (on 7 September, with two weeks of fallback). Both come first. The go/no-go is on 21 September, the day after the last store wave ends. If either move is late, or the platform is not ready that day, this cutover moves to the weekend of 30 and 31 January 2027, after peak and the year-end close [2]. Until it happens, orders and store sales reach the ERP as they do today.

At cutover the direction of the ERP integration turns round. Until then the ERP's stock ledger feeds the stock service; from then on the platform feeds the ERP, through the posting adapter's nightly file, with the postings, the stock valuation and the goods receipts, which purchasing matches with supplier invoices. Three older flows stop the same night, so that nothing is posted twice: the orders and the refunds that go through the ERP adapter, and the stores' daily sales file, which is switched off centrally without a change in the stores. The ERP adapter keeps carrying purchase orders and ledger reads until the finance slice.

The ERP's order and stock functions stay read-only for two weeks, during which the cutover can be reversed by replaying the platform's orders and movements into the ERP. Days whose postings the ERP has already imported are replayed without their finance effect.

<a id="sec-concept_security"></a>

## Security

Channels authenticate at the gateway; services use workload identities; the finance file is signed and sent over a private link.

<a id="sec-concept_observability"></a>

## Observability

<a id="tbl-signals"></a>**Table 12.** Operational signals; the thresholds are illustrative [2]

| Signal | Alert when | Who acts |
| :--- | :--- | :--- |
| Order age in *accepted* | Older than 5 minutes | Order orchestration team |
| Stock event lag | Above 60 seconds | Stock data product team |
| Replication lag to the second region | Above 1 minute | Order orchestration team |
| Reconciliation differences with finance | Any without an owner at noon | Finance systems team |

<a id="sec-architecture_decisions"></a>

# Architecture Decisions

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| ADR-0003 | [Build order and stock, buy finance and merchandise planning](adr/0003-build-order-and-stock-buy-finance/draft.md) | accepted | 2025-06-30 |
| ADR-0004 | [Retire custom ERP reports opened by fewer than five people a year](adr/0004-retire-unused-custom-reports/draft.md) | accepted | 2025-10-17 |

<a id="sec-quality_requirements"></a>

# Quality Requirements

<a id="sec-quality_requirements_overview"></a>

## Quality Requirements Overview

The quality goals of [Table 2](#tbl-quality-goals) are refined into scenarios.

<a id="sec-quality_scenarios"></a>

## Quality Scenarios

<a id="tbl-quality-scenarios"></a>**Table 14.** Quality scenarios

| Id | Source and stimulus | Environment | Artifact | Response | Response measure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| QS-1 | The cloud provider loses the primary region | Saturday 11:00 | Order services and database | Orders served from the second region; missing orders recovered | Online ordering back within 4 hours; every order of the last 5 minutes recovered from its channel's record, or its customer contacted the same day |
| QS-2 | Order, stock and till events arrive at 2,000 a second for an hour | Load test at the design load | Stock service | Positions kept up to date | Stock event lag under 60 seconds [2] |
| QS-3 | The programme replaces the ERP with the SaaS ERP | Finance cutover | Posting adapter | Journal lines go to the new posting API | Only the posting adapter changes |
| QS-4 | The ERP rejects or misses the nightly file | Normal night | Posting adapter | File kept and sent with the next one | No posting lost; difference reported by noon |
| QS-5 | Shoppers place 500 orders in a minute for a product's last 100 units | Promotion | Order repository | Reservations checked against the available figure | 100 reservations; the other 400 sourced elsewhere or declined before payment |

<a id="sec-risks_and_technical_debt"></a>

# Risks and Technical Debts

<a id="tbl-risks"></a>**Table 15.** Risks and technical debt

| Risk or debt | Owner | Treatment |
| :--- | :--- | :--- |
| The nightly file is a temporary bridge until the finance slice, against principle EP-06 | Finance systems lead | Exception EX-038, to 31 May 2028; removed at the finance cutover; on the bridge register |
| Two programmes change the ERP in September 2026, so a difference in the month's close could come from either | Finance director | One calendar with the Vantmoor integration; this cutover last in the month; the Vantmoor ledger and the order postings reconciled separately |
| At cutover the stock service becomes the only record of stock, and a wrong opening position would be promised to customers | Stock data product team | Counts of the 500 fastest-moving products in the week before cutover; each rehearsal compares positions with the ERP [2] |
| Orders of up to 5 minutes need recovery after a region loss, and the order journal is outside the platform | Order orchestration team | Recovery from every channel's record rehearsed in every failover test; an alert when the journal cannot be written |
| The platform posts store sales for every store, so an error in one rule reaches the whole ledger | Finance systems lead | A full day of till sales posted in each rehearsal and compared with the ERP's own postings; daily comparison with the closing totals of the tills |
| The posting rules encode tax locations | Finance systems lead | Written as test cases for the finance slice's parallel closes |
| Two teams must run the platform at any hour from September 2026 | Commerce domain architect | On-call rota staffed and trained by July 2026; checked at the design authority's readiness review |

<a id="sec-glossary"></a>

# Glossary

<a id="tbl-glossary"></a>**Table 16.** Glossary

| Term | Meaning |
| :--- | :--- |
| Slice | A part of the ERP's functions retired together, with one disposition |
| Sourcing | Choosing the stock that fulfils an order |
| Reservation | A quantity of a product at a location held for an order until it ships or is cancelled |
| Posting adapter | The component that turns order, till sale and stock events into finance postings |

<a id="sec-references"></a>

# Related Documents

- *Decision records 0003 and 0004*: build or buy per slice, and the retirement of unused reports.
- *Migration Plan: Data Centre Exit, Wave 1*: the order management system's move and its exit plan.
- *STOCK-AVAILABILITY-v1* (stock visibility case): the contract this platform keeps.
- *Operational Resilience Plan* (operational resilience case): the recovery objectives of the order services.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.6: The First Migration Wave of the Data Centre Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
