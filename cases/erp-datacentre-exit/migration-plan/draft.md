# Migration Plan: Data Centre Exit, Wave 1

*Seven important-service applications out of the owned data centre before the peak freeze*

2025-11-21
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group's data centre strategy sets an exit from its owned primary data centre within three years [1]. Seven of its 23 important-service applications ran only in that data centre, and the operational-resilience regulation requires each important business service to recover within its impact tolerance [1]. Wave 1 moves those seven first, because they carry the largest resilience risk, and finishes before the peak-season freeze, seven months after the start [1].

In scope: the seven wave 1 applications, their resilience design, the encapsulation of the ERP interfaces they use, their cutovers and their exit plans. The legacy ERP is in the inventory because every wave 1 application depends on it; it stays in the data centre until the ERP programme switches it off [2]. Later waves have their own plans. The dates are illustrative [3].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-today) shows the wave 1 applications in the primary data centre. The order management system, the stock ledger interfaces and the three rehosted services (store replenishment, payment reconciliation and customer refunds, drawn as one box) all read or write the ERP directly. Order management already takes available stock from the stock data product, which runs on the primary cloud and reached all 180 stores in March 2025; the stock ledger interfaces supply that product with the distribution centres' movements. Click-and-collect messages are sent by an in-house tool that polls the order management system, and a duplicate store reporting tool has no consumer that the data platform's dashboards do not already serve [1].

<a id="fig-today"></a>

![In the primary data centre, the order management system writes orders to the legacy ERP over a database link and reads available stock from the stock data product in the primary cloud. The stock interfaces read the stock ledger with direct SQL and pass the distribution centres' movements to the stock data product, and three services read and write the ERP with direct SQL. An in-house messaging tool polls the order management system for click-and-collect order status. A duplicate store reporting tool sits beside them.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Wave 1 applications in the primary data centre

<a id="tbl-baseline"></a>**Table 1.** Baseline and constraints

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Hosting | Owned primary data centre; colocated secondary site; 35% of workloads in the cloud | Exit within three years [1] |
| Important services | 7 of 23 important-service applications only in the primary data centre | Recovery within impact tolerance [1] |
| ERP coupling | 96 interfaces, many by direct SQL or database link | The ERP stays until its replacement [2] |
| Landing zone | Accounts, guardrails, logging and identity in place | Production only through the landing zone [1] |
| Calendar | Peak freeze from mid-November | No major change in peak [1] |

<a id="sec-target"></a>

# Target

[Figure 2](#fig-target) shows the target at the end of wave 1. The order management system runs on Kubernetes with managed PostgreSQL in the multi-region tier; the three rehosted services run in the multi-zone tier [1]. Nothing in the cloud reads or writes the ERP directly. Two interfaces on the integration platform encapsulate it over a private link, so latency to the data centre stays acceptable [4]:

- The **stock interface** reads the ERP's stock ledger. It publishes the distribution centres' movements to the stock data product and serves store replenishment. No sales channel reads it: order management asks the stock data product for available stock, through the Stock Availability API.
- The **ERP adapter** carries what the applications write to the ERP: orders, purchase orders and refunds. It also answers the ledger reads of payment reconciliation. Writes go through a queue, so a customer's order does not wait for the ERP. If the link or the ERP is down, the writes stay in the queue and are applied in order afterwards. Each carries its document number as idempotency key, so a repeated write does not create a second order [3].

Click-and-collect messages go through a SaaS service.

<a id="fig-target"></a>

![In the target, the order management system in the primary cloud reads available stock from the stock data product, and writes orders through the ERP adapter. The stock interface reads the stock ledger and passes warehouse stock to the stock data product. The adapter and the stock interface reach the legacy ERP in the data centre over a private link. The three rehosted services use the stock interface, and send refunds and purchase orders and read the ledger through the ERP adapter; the order management system sends click-and-collect messages to a SaaS messaging service.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Wave 1 applications in the primary cloud

Acceptance for the wave means: every application serves production from the cloud, is onboarded to central observability and the cloud incident process, has passed a failover test, and the system it replaces is switched off with its infrastructure removed [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

Each application's disposition in the portfolio set its approach: two replatformed onto managed database and container services, three rehosted with minor changes, one replaced by SaaS and one retired instead of moved [1]. Moving the whole data centre as it was in one wave was rejected: it would have moved the duplicate reporting tool and missed the resilience redesign the regulator expected [1].

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Order management system | Replatform | 1 | High | Order orchestration team | Kubernetes and managed PostgreSQL in the multi-region tier | WL-02 |
| WL-02 | ERP interfaces for stock, orders and ledger | Replatform | 1 | High | Integration platform team | A stock interface and an ERP adapter for orders and ledger on the integration platform over a private link | — |
| WL-03 | Store replenishment service | Rehost | 1 | Medium | Supply chain domain | Virtual machines in the multi-zone tier | WL-02 |
| WL-04 | Payment reconciliation service | Rehost | 1 | Medium | Finance systems | Virtual machines in the multi-zone tier | WL-02 |
| WL-05 | Customer refunds service | Rehost | 1 | Low | Commerce domain | Virtual machines in the multi-zone tier | WL-02 |
| WL-06 | Click-and-collect messaging | Repurchase | 1 | Low | Commerce domain | SaaS messaging service | WL-01 |
| WL-07 | Duplicate store reporting tool | Retire | 1 | Low | Store systems | Retired; its users moved to the data platform's store dashboards | — |
| WL-08 | Legacy ERP | Retire | 4 | High | ERP programme | Stays in the data centre until switch-off in May 2028; replaced by the three slices | WL-01, WL-02 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 25.0% |
| Retain | 0 | 0.0% |
| Rehost | 3 | 37.5% |
| Relocate | 0 | 0.0% |
| Repurchase | 1 | 12.5% |
| Replatform | 2 | 25.0% |
| Refactor | 0 | 0.0% |
| **Total** | **8** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

Wave 1 runs from April to October 2025 in three cutover groups, ordered by dependency; the legacy ERP leaves in the final wave, when the ERP programme switches it off [3]. This plan covers the seven important-service applications. Waves 2 to 4 move the remaining workloads and have their own plans; wave 2 moves 31 applications from April to October 2026, under the security guardrails of the migration unit that the security architecture cases describe [3]. [Figure 3](#fig-transition) marks what is retired in the data centre and what is new in the cloud.

<a id="fig-transition"></a>

![The transition view marks the order management system, the stock interfaces and the three services in the data centre as retired, with their new instances and a new ERP adapter in the primary cloud, and marks the in-house messaging tool and the duplicate reporting tool as retired.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Wave 1 transition

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Order management system; WL-02 — ERP interfaces for stock, orders and ledger; WL-03 — Store replenishment service; WL-04 — Payment reconciliation service; WL-05 — Customer refunds service; WL-06 — Click-and-collect messaging; WL-07 — Duplicate store reporting tool | 7 |
| 4 | WL-08 — Legacy ERP | 1 |

<a id="tbl-groups"></a>**Table 5.** Cutover groups of wave 1

| Group | Workloads | Cutover | Why in this order |
| :--- | :--- | :--- | :--- |
| A | WL-02 stock interface and ERP adapter; WL-07 reporting tool retired | June 2025 | Every later cutover reads and writes the ERP through them |
| B | WL-03 replenishment, WL-04 payment reconciliation, WL-05 refunds | July 2025 | Rehosts with minor changes; they rehearse the cloud incident process |
| C | WL-01 order management, WL-06 click-and-collect messaging | September 2025 | Multi-region design tested first; leaves six weeks before the freeze |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

<a id="tbl-wave-criteria"></a>**Table 6.** Entry and exit criteria

| Gate | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| Wave start | Landing zone accounts for each team; dispositions approved | — | 2025-03-28 |
| Each cutover | Failover tested; observability and incident process onboarded; runbook rehearsed | Production served from the cloud for two weeks within service levels | Per group |
| Wave close | Six applications live, one retired | Old instances switched off and infrastructure removed; recovery test of online ordering within tolerance | 2025-11-21 |

<a id="sec-dependencies"></a>

# Dependencies

- The stock interface and the ERP adapter come first: no wave 1 application reads or writes the ERP from the cloud except through them [4].
- The ERP itself stays a shared dependency of the moved applications. Its recovery objectives and the effect of its loss on each service are handed to the operational resilience plan.
- Dependency views from the repository show each application's interfaces to the ERP and to the stores [1]. An interface missing from the repository is the main risk to the sequence.
- Click-and-collect messaging moves with the order management system, because it reads order status from it.
- The legacy ERP cannot leave until the ERP programme has moved order and stock, merchandise planning and finance off it [2].

<a id="sec-parallel_period"></a>

# Parallel Period

Each replatformed application runs in parallel for two weeks: the cloud instance serves production and the data centre instance is kept warm and read-only, so that rollback is a routing change [3].

<a id="tbl-parallel"></a>**Table 7.** Parallel-period checks

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Orders | Order counts and states, cloud against data centre copy | Every hour | No order missing or in a different state |
| Writes to the ERP | Orders, purchase orders and refunds sent, against those created in the ERP | Every 15 minutes and at the end of each day | None missing or duplicated; no write older than 15 minutes in the queue |
| Ledger reads | Payment totals read through the adapter, against the ERP's ledger | Every night | Same total per payment provider |
| Stock reads | Stock interface against direct ERP reads | Sample every 15 minutes | Same quantity within the stock data product's freshness |
| Latency | Response time of the stock interface and the adapter from the cloud | Continuous | Within the service level at the Saturday peak |
| Batch windows | Nightly jobs' finish times | Every night | Finished before stores open |

<a id="sec-cutover"></a>

# Cutover

During the cutover of the store replenishment service in July 2025, one ERP interface that had not been encapsulated, and was missing from the dependency view, added latency to every read of the nightly calculation's extract; the calculation overran by three hours [1]. The team moved the extract to the stock events of the integration platform and added an encapsulation of the remaining interface to the plan [1]. Group C kept its date.

<a id="tbl-cutover"></a>**Table 8.** Order management cutover runbook

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −7 | Go/no-go: failover test, runbook rehearsal, open findings | Head of cloud platform | Failover within the service's recovery objective |
| Day 0, 21:00 | Order capture paused; final data copy to managed PostgreSQL | Order orchestration team | Row counts and checksums match |
| 23:00 | Traffic routed to the cloud; channels resumed | Order orchestration team | A test order from each channel completes and is confirmed in the ERP |
| Day 1, 06:00 | Stores open on cloud order management | Store systems | Click-and-collect orders visible in stores |
| Day 1–14 | Parallel period checks | Order orchestration team | All checks pass for 14 days |

<a id="sec-rollback"></a>

# Rollback

Until the data centre instance is switched off, every cutover can be reversed by routing traffic back and replaying the orders taken since the cutover.

<a id="tbl-rollback"></a>**Table 9.** Rollback per workload

| Workload | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| WL-01 | Order management | Empty the write queue, route channels back; replay orders from the cloud database | Orders replayed, not re-keyed; those already in the ERP are skipped by order number |
| WL-02 | Stock interface and ERP adapter | Consumers in the data centre fall back to their direct links during the parallel period | None; the queue is emptied first |
| WL-03 to WL-05 | Rehosted services | Restart the data centre virtual machines | Jobs re-run from the last checkpoint |
| WL-06 | Messaging | Re-enable the in-house tool's polling | Messages may be sent twice; templates say so |

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

<a id="tbl-acceptance-tests"></a>**Table 10.** Acceptance tests

| Test | Workload | Pass condition |
| :--- | :--- | :--- |
| Region failover | WL-01 | Orders resume in the second region within the recovery objective [1] |
| Zone failover | WL-03 to WL-05 | Service resumes with no manual step |
| Failover runbooks witnessed by the risk function | All | Results accepted as evidence for the regulator [1] |
| Online ordering recovery test | Business service | Recovered within the four-hour impact tolerance |
| Exit exercise | WL-01 | Daily export restored and the service started on the exit target |

<a id="sec-decommissioning"></a>

# Decommissioning

A system counts as retired only when it is switched off and its infrastructure is removed. The data centre instances are switched off after their two-week parallel period, and their servers are removed in the next monthly rack change. Cloud commitments for the new instances are bought only after three months of stable use [1]. The legacy ERP is not decommissioned in this wave: when it is switched off in May 2028, its data goes to a read-only archive for legal retention, its licences end and its servers are removed in the data centre exit's final wave, by 30 June 2028 [2].

<a id="sec-risks"></a>

# Risks

<a id="tbl-migration-risks"></a>**Table 11.** Migration risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| An ERP interface is missing from the dependency view | High | Network flow capture for two weeks before each cutover; encapsulate what it finds |
| Latency to the data centre slows batch jobs | High | Batch extracts from stock events instead of ERP reads |
| Orders are lost or created twice between the cloud and the ERP | High | One queue in order; order number as idempotency key; reconciliation every 15 minutes in the parallel period and every day after it |
| A cutover slips into the peak freeze | High | Group C six weeks before the freeze; a slip moves it to January |
| Concentration on one cloud provider | Medium | Exit plans and daily exports for the order and stock services [5] |
| Cloud cost above forecast | Medium | Cost forecast per application with unit measures; commitments after three months |

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 12.** Communication plan

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Steering committee | Group status, open risks, next gate | Fortnightly | Head of cloud platform |
| Operational risk | Failover results as regulatory evidence | After each test | Chief architect |
| Store managers | Order management cutover night and fallback | Two weeks before group C | Store systems |
| Customer service | Possible duplicate click-and-collect messages | One week before group C | Commerce domain |

<a id="sec-exit_plan"></a>

# Exit Plan

The retailer follows a primary provider posture with exit plans for critical services: 19 of its 23 important-service applications depend on the primary provider after the exit [5]. For the order management system and the stock services, daily data exports go to a second provider, and the exit target is documented and exercised once a year [1]. The exit plan names a European provider as the exit target. [Figure 4](#fig-exit-aws) draws that target with AWS services, only to illustrate the mapping on a second hyperscaler [3].

<a id="fig-exit-aws"></a>

![Channels reach an Elastic Load Balancing load balancer in front of the order management system on Amazon EKS. The service keeps orders in Amazon RDS for PostgreSQL, together with stock positions, both restored from the daily export in Amazon S3, and publishes order events to Amazon MSK. Over an AWS Direct Connect link to the legacy ERP in the data centre it reads back the orders and stock changes made since the export, and writes new orders.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: Exit target for the order management system, illustrated with AWS

<a id="tbl-exit"></a>**Table 13.** Exit plan for the order management system

| Element | Primary provider | Exit target (AWS illustration) | Portability measure |
| :--- | :--- | :--- | :--- |
| Compute | Managed Kubernetes | Amazon EKS | Same images and deployment manifests |
| Database | Managed PostgreSQL | Amazon RDS for PostgreSQL | Standard PostgreSQL; daily logical export |
| Events | Primary provider's Kafka-compatible service | Amazon MSK | Kafka protocol only |
| Recovery point | 5 minutes, by replication to the second region | 24 hours from the export; once the ERP's orders are read back, 15 minutes while the ERP and its link are up, otherwise the length of that outage | Every order written to the ERP |
| Exercise | — | Once a year | Restore and start within the exit plan's time; from 2026 also the missing orders |

The first exercise, in October 2025, restored the daily export and started the service on the exit target in 26 hours against a 72-hour objective; the gap found was the private link to the ERP, which was ordered in advance from then on [3].

**What an exit can lose.** The export is made once a day, so by itself it can miss up to 24 hours of orders. The ERP closes most of that gap, because the adapter writes every order to it. Before channels resume, the orders created since the export are read back over the private link, and the stock positions are brought up to date from the ERP's stock ledger. The recovery point is then 15 minutes while the ERP and its link are up, because an order that waits longer in the adapter's queue raises an alert; otherwise, it is the length of that outage. Orders lost in that queue are found by comparing the ERP with the payment providers' authorizations and the marketplaces' order lists.

The October exercise did not prove this step, because the link was missing. The next one, in October 2026, has to. By then the first ERP slice will have ended the ERP's copy of the orders, so the order and stock platform must name another record outside the primary provider before it cuts over [3].

<a id="sec-references"></a>

# Related Documents

- *Order and Stock Platform Architecture Document*: what the order management system becomes in the first ERP slice.
- *Operational Resilience Plan* (operational resilience case): tolerances, recovery objectives and the online ordering test.
- *Business Case: Retiring the Legacy ERP*: the programme that ends with the final wave.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.6: The First Migration Wave of the Data Centre Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
3. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.3: Multi-Cloud, Sovereignty and Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
