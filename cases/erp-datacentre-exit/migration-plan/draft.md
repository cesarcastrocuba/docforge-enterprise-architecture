---
title: "Migration Plan: Data Centre Exit, Wave 1"
subtitle: "Seven important-service applications out of the owned data centre before the peak freeze"
doc_type: "migration-plan"
program: "Data centre exit programme"
version: "1.2.0"
status: "Approved"
owner: "Head of cloud platform"
start: "2025-04-01"
end: "2025-10-31"
language: "en"
date: "2025-11-21"
diagram_style: "outline"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of cloud platform"
  reviewers:
    - "Chief architect"
    - "Supply chain domain architect"
    - "Commerce domain architect"
    - "Operational risk"
  approvers:
    - "Chief information officer"
  history:
    - version: "1.0.0"
      date: "2025-03-21"
      author: "Head of cloud platform"
      changes: "Dispositions, resilience tiers, sequence and exit plans for wave 1"
    - version: "1.1.0"
      date: "2025-07-25"
      author: "Head of cloud platform"
      changes: "After the replenishment cutover: the calculation's extract moved to stock events; one more ERP interface encapsulated"
    - version: "1.2.0"
      date: "2025-11-21"
      author: "Head of cloud platform"
      changes: "Wave 1 accepted; online ordering recovery test passed; exit exercise for the order management system recorded"
---

# Context and Scope {#sec-context_and_scope}

Quillmere Retail Group's data centre strategy sets an exit from its owned primary data centre within three years [@erp-handbook-14-6]. Seven of its 23 important-service applications ran only in that data centre, and the operational-resilience regulation requires each important business service to recover within its impact tolerance [@erp-handbook-14-6]. Wave 1 moves those seven first, because they carry the largest resilience risk, and finishes before the peak-season freeze, seven months after the start [@erp-handbook-14-6].

In scope: the seven wave 1 applications, their resilience design, the encapsulation of the ERP interfaces they use, their cutovers and their exit plans. The legacy ERP is in the inventory because every wave 1 application depends on it; it stays in the data centre until the ERP programme switches it off [@erp-handbook-19-6]. Later waves have their own plans. The dates are illustrative [@erp-assumptions].

<!-- standards -->

# Baseline {#sec-baseline}

@fig-today shows the wave 1 applications in the primary data centre. The order management system, the stock ledger interfaces and the three rehosted services (store replenishment, payment reconciliation and customer refunds, drawn as one box) all read or write the ERP directly. Order management already takes available stock from the stock data product, which runs on the primary cloud and reached all 180 stores in March 2025; the stock ledger interfaces supply that product with the distribution centres' movements. Click-and-collect messages are sent by an in-house tool that polls the order management system, and a duplicate store reporting tool has no consumer that the data platform's dashboards do not already serve [@erp-handbook-14-6].

```diagram
type: deployment
id: fig-today
title: "Wave 1 applications in the primary data centre"
alt: "In the primary data centre, the order management system writes orders to the legacy ERP over a database link and reads available stock from the stock data product in the primary cloud. The stock interfaces read the stock ledger with direct SQL and pass the distribution centres' movements to the stock data product, and three services read and write the ERP with direct SQL. An in-house messaging tool polls the order management system for click-and-collect order status. A duplicate store reporting tool sits beside them."
orientation: landscape
key: right
relation_labels: technology
model: ../model/wave1.yaml
view: {as_of: today, at: {msg-dc: [0, 0], oms-dc: [0, 1], sdp: [0, 2], erp: [1, 0], stockif-dc: [1, 1], svc-dc: [2, 0], rpt-dc: [2, 1]}}
```

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Hosting | Owned primary data centre; colocated secondary site; 35% of workloads in the cloud | Exit within three years [@erp-handbook-14-6] |
| Important services | 7 of 23 important-service applications only in the primary data centre | Recovery within impact tolerance [@erp-handbook-14-6] |
| ERP coupling | 96 interfaces, many by direct SQL or database link | The ERP stays until its replacement [@erp-handbook-19-6] |
| Landing zone | Accounts, guardrails, logging and identity in place | Production only through the landing zone [@erp-handbook-14-6] |
| Calendar | Peak freeze from mid-November | No major change in peak [@erp-handbook-14-6] |

: Baseline and constraints {#tbl-baseline}

# Target {#sec-target}

@fig-target shows the target at the end of wave 1. The order management system runs on Kubernetes with managed PostgreSQL in the multi-region tier; the three rehosted services run in the multi-zone tier [@erp-handbook-14-6]. Nothing in the cloud reads or writes the ERP directly. Two interfaces on the integration platform encapsulate it over a private link, so latency to the data centre stays acceptable [@erp-handbook-12-3]:

- The **stock interface** reads the ERP's stock ledger. It publishes the distribution centres' movements to the stock data product and serves store replenishment. No sales channel reads it: order management asks the stock data product for available stock, through the Stock Availability API.
- The **ERP adapter** carries what the applications write to the ERP: orders, purchase orders and refunds. It also answers the ledger reads of payment reconciliation. Writes go through a queue, so a customer's order does not wait for the ERP. If the link or the ERP is down, the writes stay in the queue and are applied in order afterwards. Each carries its document number as idempotency key, so a repeated write does not create a second order [@erp-assumptions].

Click-and-collect messages go through a SaaS service.

```diagram
type: deployment
id: fig-target
title: "Wave 1 applications in the primary cloud"
alt: "In the target, the order management system in the primary cloud reads available stock from the stock data product, and writes orders through the ERP adapter. The stock interface reads the stock ledger and passes warehouse stock to the stock data product. The adapter and the stock interface reach the legacy ERP in the data centre over a private link. The three rehosted services use the stock interface, and send refunds and purchase orders and read the ledger through the ERP adapter; the order management system sends click-and-collect messages to a SaaS messaging service."
orientation: landscape
key: right
relation_labels: technology
model: ../model/wave1.yaml
view: {at: {sdp: [0, 2], oms: [1, 2], saas: [1, 3], erp: [1, 0], stockif: [0, 1], erpad: [2, 1], svc: [1, 1]}}
```

Acceptance for the wave means: every application serves production from the cloud, is onboarded to central observability and the cloud incident process, has passed a failover test, and the system it replaces is switched off with its infrastructure removed [@erp-handbook-14-6].

# Strategy by Workload {#sec-strategy_by_workload}

Each application's disposition in the portfolio set its approach: two replatformed onto managed database and container services, three rehosted with minor changes, one replaced by SaaS and one retired instead of moved [@erp-handbook-14-6]. Moving the whole data centre as it was in one wave was rejected: it would have moved the duplicate reporting tool and missed the resilience redesign the regulator expected [@erp-handbook-14-6].

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

Wave 1 runs from April to October 2025 in three cutover groups, ordered by dependency; the legacy ERP leaves in the final wave, when the ERP programme switches it off [@erp-assumptions]. This plan covers the seven important-service applications. Waves 2 to 4 move the remaining workloads and have their own plans; wave 2 moves 31 applications from April to October 2026, under the security guardrails of the migration unit that the security architecture cases describe [@erp-assumptions]. @fig-transition marks what is retired in the data centre and what is new in the cloud.

```diagram
type: deployment
id: fig-transition
title: "Wave 1 transition"
alt: "The transition view marks the order management system, the stock interfaces and the three services in the data centre as retired, with their new instances and a new ERP adapter in the primary cloud, and marks the in-house messaging tool and the duplicate reporting tool as retired."
orientation: landscape
key: right
relation_labels: hidden
model: ../model/wave1.yaml
view: {transition: true, exclude: [erp, saas, sdp], at: {msg-dc: [0, 0], oms-dc: [0, 1], oms: [0, 2], stockif-dc: [1, 1], stockif: [1, 2], erpad: [1, 3], rpt-dc: [2, 0], svc-dc: [2, 1], svc: [2, 2]}}
```

<!-- migration-waves -->

| Group | Workloads | Cutover | Why in this order |
| :--- | :--- | :--- | :--- |
| A | WL-02 stock interface and ERP adapter; WL-07 reporting tool retired | June 2025 | Every later cutover reads and writes the ERP through them |
| B | WL-03 replenishment, WL-04 payment reconciliation, WL-05 refunds | July 2025 | Rehosts with minor changes; they rehearse the cloud incident process |
| C | WL-01 order management, WL-06 click-and-collect messaging | September 2025 | Multi-region design tested first; leaves six weeks before the freeze |

: Cutover groups of wave 1 {#tbl-groups}

## Entry and exit criteria {#sec-wave_criteria}

| Gate | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| Wave start | Landing zone accounts for each team; dispositions approved | — | 2025-03-28 |
| Each cutover | Failover tested; observability and incident process onboarded; runbook rehearsed | Production served from the cloud for two weeks within service levels | Per group |
| Wave close | Six applications live, one retired | Old instances switched off and infrastructure removed; recovery test of online ordering within tolerance | 2025-11-21 |

: Entry and exit criteria {#tbl-wave-criteria}

# Dependencies {#sec-dependencies}

- The stock interface and the ERP adapter come first: no wave 1 application reads or writes the ERP from the cloud except through them [@erp-handbook-12-3].
- The ERP itself stays a shared dependency of the moved applications. Its recovery objectives and the effect of its loss on each service are handed to the operational resilience plan.
- Dependency views from the repository show each application's interfaces to the ERP and to the stores [@erp-handbook-14-6]. An interface missing from the repository is the main risk to the sequence.
- Click-and-collect messaging moves with the order management system, because it reads order status from it.
- The legacy ERP cannot leave until the ERP programme has moved order and stock, merchandise planning and finance off it [@erp-handbook-19-6].

# Parallel Period {#sec-parallel_period}

Each replatformed application runs in parallel for two weeks: the cloud instance serves production and the data centre instance is kept warm and read-only, so that rollback is a routing change [@erp-assumptions].

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Orders | Order counts and states, cloud against data centre copy | Every hour | No order missing or in a different state |
| Writes to the ERP | Orders, purchase orders and refunds sent, against those created in the ERP | Every 15 minutes and at the end of each day | None missing or duplicated; no write older than 15 minutes in the queue |
| Ledger reads | Payment totals read through the adapter, against the ERP's ledger | Every night | Same total per payment provider |
| Stock reads | Stock interface against direct ERP reads | Sample every 15 minutes | Same quantity within the stock data product's freshness |
| Latency | Response time of the stock interface and the adapter from the cloud | Continuous | Within the service level at the Saturday peak |
| Batch windows | Nightly jobs' finish times | Every night | Finished before stores open |

: Parallel-period checks {#tbl-parallel}

# Cutover {#sec-cutover}

During the cutover of the store replenishment service in July 2025, one ERP interface that had not been encapsulated, and was missing from the dependency view, added latency to every read of the nightly calculation's extract; the calculation overran by three hours [@erp-handbook-14-6]. The team moved the extract to the stock events of the integration platform and added an encapsulation of the remaining interface to the plan [@erp-handbook-14-6]. Group C kept its date.

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −7 | Go/no-go: failover test, runbook rehearsal, open findings | Head of cloud platform | Failover within the service's recovery objective |
| Day 0, 21:00 | Order capture paused; final data copy to managed PostgreSQL | Order orchestration team | Row counts and checksums match |
| 23:00 | Traffic routed to the cloud; channels resumed | Order orchestration team | A test order from each channel completes and is confirmed in the ERP |
| Day 1, 06:00 | Stores open on cloud order management | Store systems | Click-and-collect orders visible in stores |
| Day 1–14 | Parallel period checks | Order orchestration team | All checks pass for 14 days |

: Order management cutover runbook {#tbl-cutover}

# Rollback {#sec-rollback}

Until the data centre instance is switched off, every cutover can be reversed by routing traffic back and replaying the orders taken since the cutover.

| Workload | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| WL-01 | Order management | Empty the write queue, route channels back; replay orders from the cloud database | Orders replayed, not re-keyed; those already in the ERP are skipped by order number |
| WL-02 | Stock interface and ERP adapter | Consumers in the data centre fall back to their direct links during the parallel period | None; the queue is emptied first |
| WL-03 to WL-05 | Rehosted services | Restart the data centre virtual machines | Jobs re-run from the last checkpoint |
| WL-06 | Messaging | Re-enable the in-house tool's polling | Messages may be sent twice; templates say so |

: Rollback per workload {#tbl-rollback}

# Validation and Acceptance {#sec-validation_and_acceptance}

| Test | Workload | Pass condition |
| :--- | :--- | :--- |
| Region failover | WL-01 | Orders resume in the second region within the recovery objective [@erp-handbook-14-6] |
| Zone failover | WL-03 to WL-05 | Service resumes with no manual step |
| Failover runbooks witnessed by the risk function | All | Results accepted as evidence for the regulator [@erp-handbook-14-6] |
| Online ordering recovery test | Business service | Recovered within the four-hour impact tolerance |
| Exit exercise | WL-01 | Daily export restored and the service started on the exit target |

: Acceptance tests {#tbl-acceptance-tests}

# Decommissioning {#sec-decommissioning}

A system counts as retired only when it is switched off and its infrastructure is removed. The data centre instances are switched off after their two-week parallel period, and their servers are removed in the next monthly rack change. Cloud commitments for the new instances are bought only after three months of stable use [@erp-handbook-14-6]. The legacy ERP is not decommissioned in this wave: when it is switched off in May 2028, its data goes to a read-only archive for legal retention, its licences end and its servers are removed in the data centre exit's final wave, by 30 June 2028 [@erp-handbook-19-6].

# Risks {#sec-risks}

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| An ERP interface is missing from the dependency view | High | Network flow capture for two weeks before each cutover; encapsulate what it finds |
| Latency to the data centre slows batch jobs | High | Batch extracts from stock events instead of ERP reads |
| Orders are lost or created twice between the cloud and the ERP | High | One queue in order; order number as idempotency key; reconciliation every 15 minutes in the parallel period and every day after it |
| A cutover slips into the peak freeze | High | Group C six weeks before the freeze; a slip moves it to January |
| Concentration on one cloud provider | Medium | Exit plans and daily exports for the order and stock services [@erp-handbook-14-3] |
| Cloud cost above forecast | Medium | Cost forecast per application with unit measures; commitments after three months |

: Migration risks {#tbl-migration-risks}

# Communication {#sec-communication}

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Steering committee | Group status, open risks, next gate | Fortnightly | Head of cloud platform |
| Operational risk | Failover results as regulatory evidence | After each test | Chief architect |
| Store managers | Order management cutover night and fallback | Two weeks before group C | Store systems |
| Customer service | Possible duplicate click-and-collect messages | One week before group C | Commerce domain |

: Communication plan {#tbl-communication}

# Exit Plan {#sec-exit_plan}

The retailer follows a primary provider posture with exit plans for critical services: 19 of its 23 important-service applications depend on the primary provider after the exit [@erp-handbook-14-3]. For the order management system and the stock services, daily data exports go to a second provider, and the exit target is documented and exercised once a year [@erp-handbook-14-6]. The exit plan names a European provider as the exit target. @fig-exit-aws draws that target with AWS services, only to illustrate the mapping on a second hyperscaler [@erp-assumptions].

```diagram
type: deployment
id: fig-exit-aws
style: cloud
title: "Exit target for the order management system, illustrated with AWS"
orientation: landscape
alt: "Channels reach an Elastic Load Balancing load balancer in front of the order management system on Amazon EKS. The service keeps orders in Amazon RDS for PostgreSQL, together with stock positions, both restored from the daily export in Amazon S3, and publishes order events to Amazon MSK. Over an AWS Direct Connect link to the legacy ERP in the data centre it reads back the orders and stock changes made since the export, and writes new orders."
relation_labels: technology
icon_theme: aws
elements:
  - {id: channels, kind: person, label: "Channels", description: "Web, app, stores", at: [0, 0]}
  - {id: lb, kind: container, label: "Load balancer", technology: "Elastic Load Balancing", description: "Public entry", icon: aws/elastic-load-balancing, at: [0, 1]}
  - {id: oms, kind: container, label: "Order management", technology: "Amazon EKS", description: "With the stock service", icon: aws/eks, at: [0, 2]}
  - {id: db, kind: database, label: "Orders, stock positions", technology: "Amazon RDS for PostgreSQL", icon: aws/rds, at: [0, 3]}
  - {id: events, kind: container, label: "Order events", technology: "Amazon MSK", description: "Kafka topics", icon: aws/msk, at: [1, 1]}
  - {id: export, kind: database, label: "Daily export", technology: "Amazon S3", icon: aws/s3, at: [1, 3]}
  - {id: dx, kind: container, label: "Site link", technology: "AWS Direct Connect", description: "To the data centre", icon: aws/direct-connect, at: [1, 2]}
  - {id: erp, kind: system, external: true, label: "Legacy ERP", description: "Data centre", at: [2, 2]}
nodes:
  - {id: account, label: "Exit account", technology: "eu-west-1", icon: aws/account, contains: [lb, oms, db, events, export, dx]}
relations:
  - {from: channels, to: lb, label: "Orders", technology: "HTTPS"}
  - {from: lb, to: oms, label: "Routes", technology: "HTTPS"}
  - {from: oms, to: db, label: "Orders, stock", technology: "SQL"}
  - {from: export, to: db, label: "Restore", technology: "pg_restore"}
  - {from: oms, to: events, label: "Publishes", technology: "Kafka"}
  - {from: oms, to: dx, label: "Orders, changes", technology: "API"}
  - {from: dx, to: erp, label: "Orders, changes", technology: "Private link"}
```

| Element | Primary provider | Exit target (AWS illustration) | Portability measure |
| :--- | :--- | :--- | :--- |
| Compute | Managed Kubernetes | Amazon EKS | Same images and deployment manifests |
| Database | Managed PostgreSQL | Amazon RDS for PostgreSQL | Standard PostgreSQL; daily logical export |
| Events | Primary provider's Kafka-compatible service | Amazon MSK | Kafka protocol only |
| Recovery point | 5 minutes, by replication to the second region | 24 hours from the export; once the ERP's orders are read back, 15 minutes while the ERP and its link are up, otherwise the length of that outage | Every order written to the ERP |
| Exercise | — | Once a year | Restore and start within the exit plan's time; from 2026 also the missing orders |

: Exit plan for the order management system {#tbl-exit}

The first exercise, in October 2025, restored the daily export and started the service on the exit target in 26 hours against a 72-hour objective; the gap found was the private link to the ERP, which was ordered in advance from then on [@erp-assumptions].

**What an exit can lose.** The export is made once a day, so by itself it can miss up to 24 hours of orders. The ERP closes most of that gap, because the adapter writes every order to it. Before channels resume, the orders created since the export are read back over the private link, and the stock positions are brought up to date from the ERP's stock ledger. The recovery point is then 15 minutes while the ERP and its link are up, because an order that waits longer in the adapter's queue raises an alert; otherwise, it is the length of that outage. Orders lost in that queue are found by comparing the ERP with the payment providers' authorizations and the marketplaces' order lists.

The October exercise did not prove this step, because the link was missing. The next one, in October 2026, has to. By then the first ERP slice will have ended the ERP's copy of the orders, so the order and stock platform must name another record outside the primary provider before it cuts over [@erp-assumptions].

# Related Documents {#sec-references}

- *Order and Stock Platform Architecture Document*: what the order management system becomes in the first ERP slice.
- *Operational Resilience Plan* (operational resilience case): tolerances, recovery objectives and the online ordering test.
- *Business Case: Retiring the Legacy ERP*: the programme that ends with the final wave.
