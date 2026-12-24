---
title: "Migration Plan: Vantmoor Integration"
subtitle: "Eleven Vantmoor workloads onto Quillmere's platforms in three waves, one per tranche"
doc_type: "migration-plan"
program: "Vantmoor integration programme"
version: "1.2.0"
status: "Approved"
owner: "Infrastructure architect"
start: "2024-11-01"
end: "2026-10-30"
language: "en"
date: "2025-09-26"
diagram_style: "outline"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Infrastructure architect"
  reviewers:
    - "Commerce domain architect"
    - "Data architect"
    - "Store systems lead"
    - "Data protection officer"
  approvers:
    - "Integration programme director"
  history:
    - version: "1.0.0"
      date: "2025-03-28"
      author: "Infrastructure architect"
      changes: "Strategy per workload, waves, entry and exit criteria"
    - version: "1.1.0"
      date: "2025-05-09"
      author: "Infrastructure architect"
      changes: "Wave 1 accepted; cutover and rollback for the commerce migration"
    - version: "1.2.0"
      date: "2025-09-26"
      author: "Infrastructure architect"
      changes: "After the first rehearsal: matching and consent for shared email addresses; customer cutover moved from 6 October to 3 November 2025; contract option for a January fallback; order of the September 2026 cutovers confirmed with the ERP programme; rollback re-tested"
---

# Context and Scope {#sec-context_and_scope}

Quillmere Retail Group completed the acquisition of Vantmoor Stores on 1 November 2024 and integrates it in 24 months, in three tranches [@acq-handbook-16-7]. This plan covers the eleven Vantmoor workloads that need a migration of their own, the waves in which they move, change or stop, and how each cutover is rehearsed and rolled back. The smaller applications go with them: @tbl-applications accounts for all 46. The roadmap gives the work packages and the reasons for their order; this plan gives the engineering.

In scope: Vantmoor's webshop, customer accounts, product data, payment service, supplier portal, point-of-sale, HR, ERP, directory and reporting, and the store network. Out of scope: Quillmere's own ERP and data centre, which have their own programmes; @sec-dependencies says where the two meet.

Every migration has a strategy, system-of-record rules, a rehearsed rollback and a decommissioning plan [@acq-handbook-16-6]. The dates are illustrative [@acq-assumptions].

<!-- standards -->

# Baseline {#sec-baseline}

@fig-today shows the two estates on Day 1. Vantmoor's webshop is hosted by its platform partner on Google Cloud; its ERP and directory are in a colocation hall; its supplier portal runs in its own Azure landing zone. The only links between the two estates are the Day 1 connections: network, identity federation and the monthly ledger feed [@acq-handbook-a4]. Directories, the PIM and customer identity are left out of the views to keep them readable; the tables cover them.

```diagram
type: deployment
id: fig-today
title: "The two estates on Day 1"
alt: "On Day 1, customers order on two shops: the Vantmoor webshop, hosted by its partner on Google Cloud, and Quillmere's checkout on Azure, which sends orders through the order management system in Quillmere's data centre to Quillmere's ERP. The Vantmoor ERP in the colocation hall receives webshop orders, store sales from the Vantmoor tills and purchase orders from the supplier portal in Vantmoor's Azure landing zone, and sends a monthly ledger feed to Quillmere's ERP."
orientation: landscape
spacing: auto
key: right
relation_labels: technology
model: ../model/vantmoor.yaml
view: {as_of: today, level: 3, at: {webshop: [0, 0], customers: [0, 1], commerce: [0, 2], vm-erp: [1, 1], oms-dc: [1, 2], vm-portal: [2, 0], vm-pos: [2, 1], q-erp: [2, 2]}}
```

The webshop's hosting is shown in @fig-webshop-gcp. Its platform version left vendor support in 2024, and the partner's contract can be ended with six months' notice [@acq-assumptions].

```diagram
type: deployment
id: fig-webshop-gcp
style: cloud
title: "Vantmoor webshop on Google Cloud (baseline)"
orientation: landscape
alt: "Customers reach Cloud Load Balancing with Cloud Armor in front of the webshop on Google Kubernetes Engine; the webshop keeps accounts and orders in Cloud SQL, sessions in Memorystore and product images in Cloud Storage, and sends orders to the Vantmoor ERP in the colocation hall over Cloud VPN."
relation_labels: technology
icon_theme: gcp
elements:
  - {id: customers, kind: person, label: "Customers", description: "Vantmoor shoppers", at: [0, 0]}
  - {id: lb, kind: container, label: "Load balancer", technology: "Cloud Load Balancing", description: "With Cloud Armor", icon: gcp/cloud-load-balancing, at: [0, 1]}
  - {id: shop, kind: container, label: "Webshop", technology: "Google Kubernetes Engine", description: "End-of-life platform", icon: gcp/gke, at: [0, 2]}
  - {id: sql, kind: database, label: "Accounts and orders", technology: "Cloud SQL", icon: gcp/cloud-sql, at: [0, 3]}
  - {id: cache, kind: database, label: "Sessions", technology: "Memorystore", icon: gcp/memorystore, at: [1, 2]}
  - {id: media, kind: database, label: "Product images", technology: "Cloud Storage", icon: gcp/cloud-storage, at: [1, 1]}
  - {id: vpn, kind: container, label: "Site link", technology: "Cloud VPN", description: "Link to the hall", icon: gcp/cloud-vpn, at: [1, 3]}
  - {id: erp, kind: system, external: true, label: "Vantmoor ERP", description: "Colocation hall", at: [2, 3]}
nodes:
  - {id: project, label: "Partner project", technology: "europe-west1", icon: gcp/project, contains: [lb, shop, sql, cache, media, vpn]}
relations:
  - {from: customers, to: lb, label: "Shops", technology: "HTTPS 443"}
  - {from: lb, to: shop, label: "Routes", technology: "HTTPS"}
  - {from: shop, to: sql, label: "Accounts, orders", technology: "SQL"}
  - {from: shop, to: cache, label: "Sessions", technology: "Redis"}
  - {from: shop, to: media, label: "Images", technology: "HTTPS"}
  - {from: shop, to: vpn, label: "Orders", technology: "Batch file"}
  - {from: vpn, to: erp, label: "Orders", technology: "IPsec"}
```

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Webshop | End-of-life platform hosted by a partner on Google Cloud | No new customer journeys can be built on it [@acq-handbook-a4] |
| Customers | About 0.9 million accounts in the webshop's own store | Some email addresses also used by Quillmere accounts [@acq-assumptions] |
| Products | About 38,000 items, about 11,000 duplicating Quillmere items | Must be clean before any commerce migration [@acq-handbook-16-7] |
| ERP | Out of vendor support, in a colocation hall | Finance, merchandising and replenishment depend on it [@acq-handbook-a4] |
| Supplier portal | Better than Quillmere's own | Kept [@acq-handbook-a4] |

: Baseline and constraints {#tbl-baseline}

# Target {#sec-target}

@fig-target shows the target at the end of tranche 3. Customers of both businesses order on Quillmere's checkout, which holds one product catalogue in the PIM and one customer identity service. Vantmoor's stores run the standard store profile. The supplier portal serves both businesses from Quillmere's landing zone and sends purchase orders to Quillmere's ERP. The colocation hall and the partner hosting are gone.

Orders and store sales do not go straight to that ERP. The first slice of its own replacement, planned for September 2026, makes the group's order and stock platform the system of record for orders and stock. The tills publish each sale to the platform, which updates the stock and posts the day's sales to finance. The ERP keeps finance and purchasing, and receives the platform's postings for orders and store sales in a nightly file. If that slice moves to January 2027, orders and store sales reach the ERP as they do today until then.

```diagram
type: deployment
id: fig-target
title: "The combined estate at the end of tranche 3"
alt: "In the target, customers order on Quillmere's checkout, which sends orders to the group's order and stock platform on Azure. The Vantmoor stores run the standard store profile, which sends sales to the same platform. The platform sends the finance postings of orders and store sales to Quillmere's ERP in a nightly file. The supplier portal runs in Quillmere's landing zone and sends purchase orders to Quillmere's ERP."
orientation: landscape
spacing: auto
key: right
relation_labels: technology
model: ../model/vantmoor.yaml
view: {level: 3, at: {customers: [0, 0], commerce: [0, 1], osp: [0, 2], portal: [0, 3], std-pos: [1, 1], q-erp: [1, 2]}}
```

Acceptance for a wave means: every workload of the wave serves production from the target, its checks pass, and the system it replaces is switched off with its infrastructure removed.

# Strategy by Workload {#sec-strategy_by_workload}

Most workloads are retired or moved onto a Quillmere system: the integration strategy is best-of-breed, absorbing commerce, finance and stores and keeping the supplier portal [@acq-handbook-a4]. The portal is relocated unchanged; it is not rebuilt.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

The workloads are not the same list as Vantmoor's 46 applications. Four of them (the network, product data, customer accounts and the directory) are not applications, and most applications are small tools that stop when the system they serve stops.

| Applications | Number | What happens | Workload | Work package |
| :--- | ---: | :--- | :--- | :--- |
| Webshop and its add-ons: search, reviews, campaigns, chat, returns label printing | 6 | Retired | WL-07 | WP-12 |
| Payment service | 1 | Replaced by the group payment provider | WL-05 | WP-10 |
| Order entry of the wholesale unit, call-centre orders, returns desk | 3 | Retired; the work moves to the group's order services | WL-07 | WP-09 |
| Product data tools: item forms, image library, price labels | 3 | Retired; the work moves to the PIM | WL-03 | WP-07 |
| Supplier collaboration portal | 1 | Kept and relocated | WL-06 | WP-11 |
| Tills and store back-office tools: cash, shift plans, shelf labels, stock counts, loyalty cards | 6 | Replaced by the standard store profile | WL-08 | WP-13 |
| Management reporting | 1 | Replaced by the group report | WL-02 | WP-03 |
| Finance tools around the ledger: invoice scanning, expenses, bank files, fixed assets, budget | 5 | Replaced by the group's finance applications | WL-10 | WP-14 |
| Replenishment, forecasting, warehouse and transport booking | 4 | Replaced by the group's supply chain applications | WL-10 | WP-15 |
| HR, payroll, time recording and training | 4 | Replaced by the group HR system | WL-09 | WP-16 |
| ERP | 1 | Retired last | WL-10 | WP-17 |
| IT tools: monitoring, backup, service desk, file transfer and others | 9 | Retired with the colocation hall | WL-10, WL-11 | WP-18 |
| Energy management of the stores, lease register | 2 | Kept until their SaaS contracts end in 2027, then replaced | None | After the programme |
| **Total** | **46** | 43 retired or replaced, 1 relocated, 2 kept until 2027 | | |

: What happens to the 46 Vantmoor applications [@acq-assumptions] {#tbl-applications}

The two that stay have no link to the ERP or the hall, and their owners sign staff in through the group directory. The head of infrastructure takes them over when the programme closes.

# Waves and Schedule {#sec-waves_and_schedule}

The three waves are the three tranches: wave 1 stabilizes Day 1, wave 2 moves commerce, wave 3 moves operations [@acq-handbook-16-7].

<!-- migration-waves -->

## Entry and exit criteria {#sec-wave_criteria}

Dates are the plan; criteria decide. A wave that does not meet its exit criteria stays open, and the next wave does not start.

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Stable Day 1 | Deal completed; network link with security controls tested | Group identity for every Vantmoor employee; one consolidated monthly report; Vantmoor reporting switched off | 2025-04-25 |
| 2 Shared commerce | Wave 1 accepted; common chart of accounts in use | Products consolidated in the PIM; customers migrated with no account merged without consent; webshop switched off with its partner hosting ended | 2026-01-30 |
| 3 Consolidated operations | Wave 2 accepted; peak freeze over | 40 stores on the standard profile; HR on the group system; Vantmoor ERP and directory switched off; 43 applications retired, with only the portal and two SaaS tools left; colocation hall empty | 2026-10-30 |

: Entry and exit criteria per wave {#tbl-wave-criteria}

@fig-transition marks every item that this programme adds, moves or retires. The group's order and stock platform is left out of it, because the ERP programme builds it.

```diagram
type: deployment
id: fig-transition
title: "The transition, all three waves"
alt: "The transition view marks the webshop, the Vantmoor ERP and the Vantmoor tills as retired, with the partner hosting, the colocation hall and Vantmoor's landing zone; the supplier portal as moving from Vantmoor's landing zone to Quillmere's; and the standard store profile as new in the Vantmoor stores."
orientation: landscape
spacing: auto
key: right
relation_labels: hidden
model: ../model/vantmoor.yaml
view: {transition: true, exclude: [oms-dc, osp], level: 3, at: {webshop: [0, 0], customers: [0, 1], commerce: [0, 2], portal: [0, 3], vm-erp: [1, 1], q-erp: [1, 2], vm-portal: [2, 0], vm-pos: [2, 1], std-pos: [2, 2]}}
```

# Dependencies {#sec-dependencies}

- Product data comes before every commerce workload: the webshop cannot be retired while its products exist only in the Vantmoor ERP [@acq-handbook-16-7]. Customer accounts wait for it too, because their order history and wish lists refer to products by their number in the PIM.
- Customer accounts and payments come before the webshop's retirement.
- Store point-of-sale depends on clean product data and on the group payment provider.
- The directory forest is removed in the last week of September 2026, after the fifth store wave, because the old tills and store computers sign in to it. In its last four weeks the ERP has a handful of administrators, who use local accounts.
- The Vantmoor ERP is retired last, after stores, HR and the portal no longer use it.
- Four changes meet in September 2026, and the finance director, who sponsors the ERP programme and owns the ledger move, keeps one calendar for both programmes. The order is: one ledger on 1 September; the fifth store wave from 7 to 20 September; the ERP programme's order and stock cutover on the weekend of 26 and 27 September; the directory forest on 28 September, which touches neither the checkout nor the group's ERP. The ERP programme decides on 21 September. If the ledger or the store wave is late, the order and stock cutover moves to January 2027, which frees the rest of September for the late step. The checkout and the tills use the Orders API and the event backbone before and after that cutover. The tills' daily sales file to the group's ERP is switched off centrally that night, so no Vantmoor store changes twice.
- Store sales are posted where a store's tills post. A store on the standard profile posts to the group's ERP, under Vantmoor's company code, from its first day; a store on the old tills posts to the Vantmoor ERP. Until 31 August the consolidated report adds the two ledgers. From 1 September there is one ledger, so the reporting feed changes from monthly to nightly and carries the day totals of the last eight stores into it. All eight change on the first day of their wave, 7 September; after that day the feed carries only the sales of a store that has gone back to its old tills during the two weeks of fallback. The feed stops on 21 September, once the sales of 20 September are in [@acq-assumptions].
- The supplier portal's link to Quillmere's ERP stays after the programme, as the one remaining bridge, until that ERP is replaced.

# Parallel Period {#sec-parallel_period}

Product data runs in parallel for eight weeks before the commerce cutover: the PIM is the system of record for every consolidated item, and a product feed keeps the Vantmoor ERP current for the stores still on it [@acq-assumptions].

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Items | PIM against Vantmoor ERP, by item and price | Every night | Every difference explained by the next morning |
| Duplicates | Merged items checked by merchandisers | Weekly sample | No item merged with a different product |
| Stock | Stock data product against Vantmoor ERP | Every 15 minutes | Within the stock data product's tolerance |
| Accounts | Rehearsal results by matching outcome | Each rehearsal | No account linked without consent |

: Parallel-period checks {#tbl-parallel}

# Cutover {#sec-cutover}

The customer cutover was planned for 6 October 2025. The first rehearsal, on 2 September 2025, found that 11% of Vantmoor's accounts shared an email address with a Quillmere account; merging them automatically would have shown one customer's order history to another [@acq-handbook-16-7]. The cutover moved four weeks, to 3 November 2025, before the peak freeze; a matching and consent process was added and the rollback re-tested before the second rehearsal [@acq-assumptions].

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −7 | Go/no-go: rehearsal 2 result, open findings, call-centre staffing | Programme director | No account linked without consent in rehearsal 2 |
| Day 0, 22:00 | Webshop to read-only; final account and order extract | Commerce domain | Extract counts match the source |
| Day 1, 02:00 | Accounts loaded; matching applied; consent requests queued | Commerce domain | Every account in exactly one outcome |
| 06:00 | Webshop addresses redirect to the checkout | Commerce domain | Sign-in and order tests pass for each outcome |
| 08:00–20:00 | Watch sign-ins, orders and contact reasons hourly | Commerce domain, customer service | Failed sign-ins under 3%, failed payments under 1% |
| Day 30 | Unanswered consent requests closed: accounts stay separate | Data protection officer | — |

: Customer cutover runbook {#tbl-cutover}

The rollback decision on the first day belongs to the programme director. It is taken when more than 3% of sign-ins or 1% of payments fail in two consecutive hours, or at once when any customer sees another customer's data. Rehearsal 2 is planned for 14 October 2025 on a full copy taken that week; if it fails, the cutover moves to 12 January 2026, after the peak freeze.

That date needs more time from two suppliers, because the partner's contract and Vantmoor's payment contract both end on 31 January 2026. In September 2025 both agreed an option to extend by one month, to 28 February, for about EUR 0.15 million together, paid from the programme's contingency. The programme director takes or drops the option at the go/no-go of 27 October. If it is taken, card tokens and payments move with the customers on 12 January, the webshop is switched off on 13 February, after the 30 days for consent, and tranche 2 is accepted by 13 March. The first store wave then moves from 2 to 16 March; the other four keep their dates [@acq-assumptions].

The other cutovers follow the same pattern, each with its own point of no return [@acq-assumptions]:

| Cutover | Planned | Owner | Go/no-go check | Point of no return |
| :--- | :--- | :--- | :--- | :--- |
| Supplier portal to the group landing zone | 11 October 2025, a Saturday | Supply chain domain | Purchase orders reach both ERPs in rehearsal | Old landing zone closed, 30 days later |
| Card tokens and payment provider | 3 November 2025, with the customer cutover | Payments team | Token counts match at both providers; test payments and refunds pass | Vantmoor's token vault deleted at the end of its contract, 31 January 2026 |
| Stores, waves of 8 | 2 March, 13 April, 18 May, 22 June and 7 September 2026; all 8 stores change that day | Store systems | Dress rehearsal passed; staff trained; old tills on site | Old tills removed after two weeks of fallback |
| Replenishment, purchasing and stock | With each store wave, for its 8 stores; Vantmoor's warehouse with the fifth | Supply chain domain | Counted stock of the 8 stores matches the stock data product; first order proposals checked by a planner | Old tills removed after two weeks; from then on the stores' orders go only to Quillmere's supply chain applications |
| Directory forest | 28 September 2026 | Identity team | No sign-in to the old forest for one week, apart from the ERP's service accounts, which are now local | Forest backups deleted, 30 days later |
| HR and payroll | May 2026 payroll | People systems | March and April payrolls run in parallel with no unexplained difference | First payroll filed from the group system |
| One ledger | 1 September 2026, with a new month | Finance director | June and July closed in parallel; opening balances signed off; nightly feed for the last eight stores tested | First month-end close on the group ledger |
| Vantmoor ERP switch-off | 23 October 2026 | Programme director | No read or write for four weeks, since 25 September; open purchase orders received or moved before then; archive restored in a test | Servers erased and the hall handed back |

: Other cutovers {#tbl-other-cutovers}

# Rollback {#sec-rollback}

Until the webshop is switched off, planned for 30 January 2026, every commerce cutover can be reversed: the webshop stays read-only with its data, and the redirect can be turned off.

| Wave | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| 1 | Reporting feed | Monthly report from the Vantmoor ledger, as before Day 1 | None |
| 2, before redirect | Account load | Discard the loaded accounts; webshop back to read-write | None |
| 2, after redirect | Customer cutover | Turn off the redirect; replay new orders into the webshop | Orders placed since the redirect are replayed, not re-keyed |
| 2 | Supplier portal | Address switched back to the old landing zone, kept for 30 days | Orders since the move copied back |
| 3 | A store wave | The wave's 8 stores return to the old tills for its two weeks | Sales posted to the Vantmoor ERP as before; in the fifth wave the nightly feed carries them to the group ledger |
| 3 | Replenishment, purchasing and stock of a wave | The 8 stores order through the Vantmoor ERP again, together with their old tills | Their stock positions are loaded from the stock data product; an open purchase order stays in the ERP that placed it |
| 3 | Payroll and ledger | The next run or close is made on the old system | Entries since the cutover re-imported from the group system |

: Rollback per wave {#tbl-rollback}

Once the Vantmoor ERP is switched off there is no rollback to it: the fix is forward, which is why it is retired last.

# Validation and Acceptance {#sec-validation_and_acceptance}

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Account matching on a full copy | 2 | Every shared email address goes through matching and consent |
| Order history visibility | 2 | A customer sees only the orders of their own accounts |
| Rollback after redirect | 2 | Orders replayed into the webshop with none lost |
| Store wave dress rehearsal | 3 | A test store sells, refunds and closes the day on the standard profile |
| ERP switch-off readiness | 3 | No interface reads or writes the Vantmoor ERP for four weeks |

: Acceptance tests {#tbl-acceptance-tests}

# Decommissioning {#sec-decommissioning}

A system counts as retired only when it is switched off and its infrastructure is removed [@acq-handbook-16-7]. Notice to the webshop's partner was given in July 2025, so the contract ends on 31 January 2026 unless the one-month option is taken, and its data is archived under the legal hold rules. The Vantmoor ERP is switched off in October 2026 after the last store wave and the last Vantmoor payroll; its ledgers are archived read-only for the statutory period. The directory forest is removed at the end of September 2026, when the last store device has joined the group directory, and the colocation hall is handed back in October.

# Risks {#sec-risks}

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Accounts merged without consent | High | Matching and consent; no automatic merge on email alone |
| Duplicate products merged wrongly | High | Merchandiser sample every week of the parallel period |
| Cutover meets the peak freeze | High | The four weeks of slack before mid-November are used. A second slip goes to 12 January 2026, on the one-month contract option, never into the freeze |
| Two programmes change the group's ERP in September 2026 | High | One calendar under the finance director; ledger, then stores, then orders and stock; the last moves to January 2027 if either of the first two is late |
| A store cannot sell after its wave | High | Old tills kept for two weeks per wave |
| Sales of the last eight stores are missing from the group ledger, or counted twice | Medium | One posting route per store and day; store totals in the feed compared with the tills' closing totals every morning until 21 September |
| The ERP keeps a hidden consumer | Medium | Four weeks without any read or write before switch-off |
| The portal's ERP link becomes permanent | Medium | Recorded as a bridge with an owner; removed with Quillmere's ERP |

: Migration risks {#tbl-migration-risks}

# Communication {#sec-communication}

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Programme board | Wave, open risks, next gate | Fortnightly | Programme director |
| Vantmoor customers | The move to the shared checkout; how to link accounts | Four weeks before cutover, and at cutover | Commerce domain |
| Customer service | What each matching outcome looks like to the customer | Two weeks before cutover | Head of customer service |
| Store managers | Their store's wave, training and fallback | Six weeks before each wave | Store systems |
| Suppliers | The portal's new address; nothing else changes | Four weeks before the relocation | Supply chain domain |

: Communication plan {#tbl-communication}

# Related Documents {#sec-references}

- *Architecture Roadmap*: the work packages, the bridges and the budget behind these waves.
- *Gap Analysis*: the building blocks each workload closes.
