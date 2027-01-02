# Migration Plan: Vantmoor Integration

*Eleven Vantmoor workloads onto Quillmere's platforms in three waves, one per tranche*

2025-09-26
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group completed the acquisition of Vantmoor Stores on 1 November 2024 and integrates it in 24 months, in three tranches [1]. This plan covers the eleven Vantmoor workloads that need a migration of their own, the waves in which they move, change or stop, and how each cutover is rehearsed and rolled back. The smaller applications go with them: [Table 4](#tbl-applications) accounts for all 46. The roadmap gives the work packages and the reasons for their order; this plan gives the engineering.

In scope: Vantmoor's webshop, customer accounts, product data, payment service, supplier portal, point-of-sale, HR, ERP, directory and reporting, and the store network. Out of scope: Quillmere's own ERP and data centre, which have their own programmes; [Dependencies](#sec-dependencies) says where the two meet.

Every migration has a strategy, system-of-record rules, a rehearsed rollback and a decommissioning plan [2]. The dates are illustrative [3].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-today) shows the two estates on Day 1. Vantmoor's webshop is hosted by its platform partner on Google Cloud; its ERP and directory are in a colocation hall; its supplier portal runs in its own Azure landing zone. The only links between the two estates are the Day 1 connections: network, identity federation and the monthly ledger feed [4]. Directories, the PIM and customer identity are left out of the views to keep them readable; the tables cover them.

<a id="fig-today"></a>

![On Day 1, customers order on two shops: the Vantmoor webshop, hosted by its partner on Google Cloud, and Quillmere's checkout on Azure, which sends orders through the order management system in Quillmere's data centre to Quillmere's ERP. The Vantmoor ERP in the colocation hall receives webshop orders, store sales from the Vantmoor tills and purchase orders from the supplier portal in Vantmoor's Azure landing zone, and sends a monthly ledger feed to Quillmere's ERP.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: The two estates on Day 1

The webshop's hosting is shown in [Figure 2](#fig-webshop-gcp). Its platform version left vendor support in 2024, and the partner's contract can be ended with six months' notice [3].

<a id="fig-webshop-gcp"></a>

![Customers reach Cloud Load Balancing with Cloud Armor in front of the webshop on Google Kubernetes Engine; the webshop keeps accounts and orders in Cloud SQL, sessions in Memorystore and product images in Cloud Storage, and sends orders to the Vantmoor ERP in the colocation hall over Cloud VPN.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Vantmoor webshop on Google Cloud (baseline)

<a id="tbl-baseline"></a>**Table 1.** Baseline and constraints

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Webshop | End-of-life platform hosted by a partner on Google Cloud | No new customer journeys can be built on it [4] |
| Customers | About 1.4 million accounts in the webshop's own store | Some email addresses also used by Quillmere accounts [3] |
| Products | About 38,000 items, about 11,000 duplicating Quillmere items | Must be clean before any commerce migration [1] |
| ERP | Out of vendor support, in a colocation hall | Finance, merchandising and replenishment depend on it [4] |
| Supplier portal | Better than Quillmere's own | Kept [4] |

<a id="sec-target"></a>

# Target

[Figure 3](#fig-target) shows the target at the end of tranche 3. Customers of both businesses order on Quillmere's checkout, which holds one product catalogue in the PIM and one customer identity service. Vantmoor's stores run the standard store profile. The supplier portal serves both businesses from Quillmere's landing zone and sends purchase orders to Quillmere's ERP. The colocation hall and the partner hosting are gone.

Orders and store sales do not go straight to that ERP. The first slice of its own replacement, planned for September 2026, makes the group's order and stock platform the system of record for orders and stock. The tills publish each sale to the platform, which updates the stock and posts the day's sales to finance. The ERP keeps finance and purchasing, and receives the platform's postings for orders and store sales in a nightly file. If that slice moves to January 2027, orders and store sales reach the ERP as they do today until then.

<a id="fig-target"></a>

![In the target, customers order on Quillmere's checkout, which sends orders to the group's order and stock platform on Azure. The Vantmoor stores run the standard store profile, which sends sales to the same platform. The platform sends the finance postings of orders and store sales to Quillmere's ERP in a nightly file. The supplier portal runs in Quillmere's landing zone and sends purchase orders to Quillmere's ERP.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: The combined estate at the end of tranche 3

Acceptance for a wave means: every workload of the wave serves production from the target, its checks pass, and the system it replaces is switched off with its infrastructure removed.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

Most workloads are retired or moved onto a Quillmere system: the integration strategy is best-of-breed, absorbing commerce, finance and stores and keeping the supplier portal [4]. The portal is relocated unchanged; it is not rebuilt.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Store network circuits | Retain | 1 | Low | Infrastructure architect | Kept; joined to the group network behind its security controls | — |
| WL-02 | Vantmoor management reporting | Retire | 1 | Low | Finance systems | Replaced by the group's consolidated report from a monthly ledger feed | — |
| WL-03 | Product data in the ERP and spreadsheets | Replatform | 2 | High | Merchandising data owner | About 38,000 items in the PIM; about 11,000 duplicates merged | — |
| WL-04 | Customer accounts | Replatform | 2 | High | Commerce domain | Customer identity service with matching and consent | WL-03 |
| WL-05 | Payment service | Repurchase | 2 | Medium | Payments team | Group payment provider; card tokens moved between providers | — |
| WL-06 | Supplier collaboration portal | Relocate | 2 | Medium | Supply chain domain | Quillmere's Azure landing zone; serves both businesses | — |
| WL-07 | Vantmoor webshop | Retire | 2 | Medium | Commerce domain | Customers order on Quillmere's checkout; partner hosting ended | WL-03, WL-04, WL-05 |
| WL-08 | Store point-of-sale | Repurchase | 3 | High | Store systems | Standard store profile in five waves of 8 stores | WL-03, WL-05 |
| WL-09 | HR and payroll | Repurchase | 3 | Medium | People systems | Group HR system | — |
| WL-10 | Vantmoor ERP | Retire | 3 | High | Integration programme director | Finance and purchasing on Quillmere's ERP; stock and replenishment on the group's stock and supply chain applications | WL-03, WL-06, WL-08, WL-09 |
| WL-11 | Vantmoor directory forest | Retire | 3 | Medium | Identity team | One workforce directory | WL-08, WL-09 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 4 | 36.4% |
| Retain | 1 | 9.1% |
| Rehost | 0 | 0.0% |
| Relocate | 1 | 9.1% |
| Repurchase | 3 | 27.3% |
| Replatform | 2 | 18.2% |
| Refactor | 0 | 0.0% |
| **Total** | **11** | **100.0%** |

The workloads are not the same list as Vantmoor's 46 applications. Four of them (the network, product data, customer accounts and the directory) are not applications, and most applications are small tools that stop when the system they serve stops.

<a id="tbl-applications"></a>**Table 4.** What happens to the 46 Vantmoor applications [3]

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

The two that stay have no link to the ERP or the hall, and their owners sign staff in through the group directory. The head of infrastructure takes them over when the programme closes.

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

The three waves are the three tranches: wave 1 stabilizes Day 1, wave 2 moves commerce, wave 3 moves operations [1].

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Store network circuits; WL-02 — Vantmoor management reporting | 2 |
| 2 | WL-03 — Product data in the ERP and spreadsheets; WL-04 — Customer accounts; WL-05 — Payment service; WL-06 — Supplier collaboration portal; WL-07 — Vantmoor webshop | 5 |
| 3 | WL-08 — Store point-of-sale; WL-09 — HR and payroll; WL-10 — Vantmoor ERP; WL-11 — Vantmoor directory forest | 4 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

Dates are the plan; criteria decide. A wave that does not meet its exit criteria stays open, and the next wave does not start.

<a id="tbl-wave-criteria"></a>**Table 6.** Entry and exit criteria per wave

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Stable Day 1 | Deal completed; network link with security controls tested | Group identity for every Vantmoor employee; one consolidated monthly report; Vantmoor reporting switched off | 2025-04-25 |
| 2 Shared commerce | Wave 1 accepted; common chart of accounts in use | Products consolidated in the PIM; customers migrated with no account merged without consent; webshop switched off with its partner hosting ended | 2026-01-30 |
| 3 Consolidated operations | Wave 2 accepted; peak freeze over | 40 stores on the standard profile; HR on the group system; Vantmoor ERP and directory switched off; 43 applications retired, with only the portal and two SaaS tools left; colocation hall empty | 2026-10-30 |

[Figure 4](#fig-transition) marks every item that this programme adds, moves or retires. The group's order and stock platform is left out of it, because the ERP programme builds it.

<a id="fig-transition"></a>

![The transition view marks the webshop, the Vantmoor ERP and the Vantmoor tills as retired, with the partner hosting, the colocation hall and Vantmoor's landing zone; the supplier portal as moving from Vantmoor's landing zone to Quillmere's; and the standard store profile as new in the Vantmoor stores.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: The transition, all three waves

<a id="sec-dependencies"></a>

# Dependencies

- Product data comes before every commerce workload: the webshop cannot be retired while its products exist only in the Vantmoor ERP [1]. Customer accounts wait for it too, because their order history and wish lists refer to products by their number in the PIM.
- Customer accounts and payments come before the webshop's retirement.
- Store point-of-sale depends on clean product data and on the group payment provider.
- The directory forest is removed in the last week of September 2026, after the fifth store wave, because the old tills and store computers sign in to it. In its last four weeks the ERP has a handful of administrators, who use local accounts.
- The Vantmoor ERP is retired last, after stores, HR and the portal no longer use it.
- Four changes meet in September 2026, and the finance director, who sponsors the ERP programme and owns the ledger move, keeps one calendar for both programmes. The order is: one ledger on 1 September; the fifth store wave from 7 to 20 September; the ERP programme's order and stock cutover on the weekend of 26 and 27 September; the directory forest on 28 September, which touches neither the checkout nor the group's ERP. The ERP programme decides on 21 September. If the ledger or the store wave is late, the order and stock cutover moves to January 2027, which frees the rest of September for the late step. The checkout and the tills use the Orders API and the event backbone before and after that cutover. The tills' daily sales file to the group's ERP is switched off centrally that night, so no Vantmoor store changes twice.
- Store sales are posted where a store's tills post. A store on the standard profile posts to the group's ERP, under Vantmoor's company code, from its first day; a store on the old tills posts to the Vantmoor ERP. Until 31 August the consolidated report adds the two ledgers. From 1 September there is one ledger, so the reporting feed changes from monthly to nightly and carries the day totals of the last eight stores into it. All eight change on the first day of their wave, 7 September; after that day the feed carries only the sales of a store that has gone back to its old tills during the two weeks of fallback. The feed stops on 21 September, once the sales of 20 September are in [3].
- The supplier portal's link to Quillmere's ERP stays after the programme, as the one remaining bridge, until that ERP is replaced.

<a id="sec-parallel_period"></a>

# Parallel Period

Product data runs in parallel for eight weeks before the commerce cutover: the PIM is the system of record for every consolidated item, and a product feed keeps the Vantmoor ERP current for the stores still on it [3].

<a id="tbl-parallel"></a>**Table 7.** Parallel-period checks

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Items | PIM against Vantmoor ERP, by item and price | Every night | Every difference explained by the next morning |
| Duplicates | Merged items checked by merchandisers | Weekly sample | No item merged with a different product |
| Stock | Stock data product against Vantmoor ERP | Every 15 minutes | Within the stock data product's tolerance |
| Accounts | Rehearsal results by matching outcome | Each rehearsal | No account linked without consent |

<a id="sec-cutover"></a>

# Cutover

The customer cutover was planned for 6 October 2025. The first rehearsal, on 2 September 2025, found that 11% of Vantmoor's accounts shared an email address with a Quillmere account; merging them automatically would have shown one customer's order history to another [1]. The cutover moved four weeks, to 3 November 2025, before the peak freeze; a matching and consent process was added and the rollback re-tested before the second rehearsal [3].

<a id="tbl-cutover"></a>**Table 8.** Customer cutover runbook

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −7 | Go/no-go: rehearsal 2 result, open findings, call-centre staffing | Programme director | No account linked without consent in rehearsal 2 |
| Day 0, 22:00 | Webshop to read-only; final account and order extract | Commerce domain | Extract counts match the source |
| Day 1, 02:00 | Accounts loaded; matching applied; consent requests queued | Commerce domain | Every account in exactly one outcome |
| 06:00 | Webshop addresses redirect to the checkout | Commerce domain | Sign-in and order tests pass for each outcome |
| 08:00–20:00 | Watch sign-ins, orders and contact reasons hourly | Commerce domain, customer service | Failed sign-ins under 3%, failed payments under 1% |
| Day 30 | Unanswered consent requests closed: accounts stay separate | Data protection officer | — |

The rollback decision on the first day belongs to the programme director. It is taken when more than 3% of sign-ins or 1% of payments fail in two consecutive hours, or at once when any customer sees another customer's data. Rehearsal 2 is planned for 14 October 2025 on a full copy taken that week; if it fails, the cutover moves to 12 January 2026, after the peak freeze.

That date needs more time from two suppliers, because the partner's contract and Vantmoor's payment contract both end on 31 January 2026. In September 2025 both agreed an option to extend by one month, to 28 February, for about EUR 0.15 million together, paid from the programme's contingency. The programme director takes or drops the option at the go/no-go of 27 October. If it is taken, card tokens and payments move with the customers on 12 January, the webshop is switched off on 13 February, after the 30 days for consent, and tranche 2 is accepted by 13 March. The first store wave then moves from 2 to 16 March; the other four keep their dates [3].

The other cutovers follow the same pattern, each with its own point of no return [3]:

<a id="tbl-other-cutovers"></a>**Table 9.** Other cutovers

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

<a id="sec-rollback"></a>

# Rollback

Until the webshop is switched off, planned for 30 January 2026, every commerce cutover can be reversed: the webshop stays read-only with its data, and the redirect can be turned off.

<a id="tbl-rollback"></a>**Table 10.** Rollback per wave

| Wave | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| 1 | Reporting feed | Monthly report from the Vantmoor ledger, as before Day 1 | None |
| 2, before redirect | Account load | Discard the loaded accounts; webshop back to read-write | None |
| 2, after redirect | Customer cutover | Turn off the redirect; replay new orders into the webshop | Orders placed since the redirect are replayed, not re-keyed |
| 2 | Supplier portal | Address switched back to the old landing zone, kept for 30 days | Orders since the move copied back |
| 3 | A store wave | The wave's 8 stores return to the old tills for its two weeks | Sales posted to the Vantmoor ERP as before; in the fifth wave the nightly feed carries them to the group ledger |
| 3 | Replenishment, purchasing and stock of a wave | The 8 stores order through the Vantmoor ERP again, together with their old tills | Their stock positions are loaded from the stock data product; an open purchase order stays in the ERP that placed it |
| 3 | Payroll and ledger | The next run or close is made on the old system | Entries since the cutover re-imported from the group system |

Once the Vantmoor ERP is switched off there is no rollback to it: the fix is forward, which is why it is retired last.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

<a id="tbl-acceptance-tests"></a>**Table 11.** Acceptance tests

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Account matching on a full copy | 2 | Every shared email address goes through matching and consent |
| Order history visibility | 2 | A customer sees only the orders of their own accounts |
| Rollback after redirect | 2 | Orders replayed into the webshop with none lost |
| Store wave dress rehearsal | 3 | A test store sells, refunds and closes the day on the standard profile |
| ERP switch-off readiness | 3 | No interface reads or writes the Vantmoor ERP for four weeks |

<a id="sec-decommissioning"></a>

# Decommissioning

A system counts as retired only when it is switched off and its infrastructure is removed [1]. Notice to the webshop's partner was given in July 2025, so the contract ends on 31 January 2026 unless the one-month option is taken, and its data is archived under the legal hold rules. The Vantmoor ERP is switched off in October 2026 after the last store wave and the last Vantmoor payroll; its ledgers are archived read-only for the statutory period. The directory forest is removed at the end of September 2026, when the last store device has joined the group directory, and the colocation hall is handed back in October.

<a id="sec-risks"></a>

# Risks

<a id="tbl-migration-risks"></a>**Table 12.** Migration risks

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

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 13.** Communication plan

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Programme board | Wave, open risks, next gate | Fortnightly | Programme director |
| Vantmoor customers | The move to the shared checkout; how to link accounts | Four weeks before cutover, and at cutover | Commerce domain |
| Customer service | What each matching outcome looks like to the customer | Two weeks before cutover | Head of customer service |
| Store managers | Their store's wave, training and fallback | Six weeks before each wave | Store systems |
| Suppliers | The portal's new address; nothing else changes | Four weeks before the relocation | Supply chain domain |

<a id="sec-references"></a>

# Related Documents

- *Architecture Roadmap*: the work packages, the bridges and the budget behind these waves.
- *Gap Analysis*: the building blocks each workload closes.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Roadmap for Integrating the Acquired Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.6: Migration Planning*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
3. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.4: Integrating an Acquisition End to End*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
