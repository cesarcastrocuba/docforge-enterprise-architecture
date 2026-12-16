# Migration Plan: Vantmoor Integration

*Eleven Vantmoor workloads onto Quillmere's platforms in three waves, one per tranche*

2025-09-26
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group completed the acquisition of Vantmoor Stores on 1 November 2024 and integrates it in 24 months, in three tranches [1]. This plan covers the eleven Vantmoor workloads that move, change or stop, the waves in which they do so, and how each cutover is rehearsed and rolled back. The roadmap gives the work packages and the reasons for their order; this plan gives the engineering.

In scope: Vantmoor's webshop, customer accounts, product data, payment service, supplier portal, point-of-sale, HR, ERP, directory and reporting, and the store network. Out of scope: Quillmere's own ERP and data centre, which have their own programme.

Every migration has a strategy, system-of-record rules, a rehearsed rollback and a decommissioning plan [2]. The dates are illustrative [3].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-today) shows the two estates on Day 1. Vantmoor's webshop is hosted by its platform partner on Google Cloud; its ERP and directory are in a colocation hall; its supplier portal runs in its own Azure landing zone. The only links between the two estates are the Day 1 connections: network, identity federation and the monthly ledger feed [4]. Directories, the PIM and customer identity are left out of the views to keep them readable; the tables cover them.

<a id="fig-today"></a>

![On Day 1, customers order on two shops: the Vantmoor webshop, hosted by its partner on Google Cloud, and Quillmere's checkout on Azure, which sends orders to Quillmere's ERP. The Vantmoor ERP in the colocation hall receives webshop orders, store sales from the Vantmoor tills and purchase orders from the supplier portal in Vantmoor's Azure landing zone, and sends a monthly ledger feed to Quillmere's ERP.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: The two estates on Day 1

The webshop's hosting is shown in [Figure 2](#fig-webshop-gcp). Its platform version left vendor support in 2024, and the partner's contract can be ended with six months' notice [3].

<a id="fig-webshop-gcp"></a>

![Customers reach Cloud Load Balancing with Cloud Armor in front of the webshop on Google Kubernetes Engine; the webshop keeps accounts and orders in Cloud SQL, sessions in Memorystore and product images in Cloud Storage, and sends orders to the Vantmoor ERP in the colocation hall over Cloud VPN.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Vantmoor webshop on Google Cloud (baseline)

<a id="tbl-baseline"></a>**Table 1.** Baseline and constraints

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Webshop | End-of-life platform hosted by a partner on Google Cloud | No new customer journeys can be built on it [4] |
| Customers | About 0.9 million accounts in the webshop's own store | Some email addresses also used by Quillmere accounts [3] |
| Products | About 38,000 items, about 11,000 duplicating Quillmere items | Must be clean before any commerce migration [1] |
| ERP | Out of vendor support, in a colocation hall | Finance, merchandising and replenishment depend on it [4] |
| Supplier portal | Better than Quillmere's own | Kept [4] |

<a id="sec-target"></a>

# Target

[Figure 3](#fig-target) shows the target at the end of tranche 3. Customers of both businesses order on Quillmere's checkout, which holds one product catalogue in the PIM and one customer identity service. Vantmoor's stores run the standard store profile. The supplier portal serves both businesses from Quillmere's landing zone and sends purchase orders to Quillmere's ERP. The colocation hall and the partner hosting are gone.

<a id="fig-target"></a>

![In the target, customers order on Quillmere's checkout, which sends orders to Quillmere's ERP. The Vantmoor stores run the standard store profile, which sends sales to Quillmere's ERP. The supplier portal runs in Quillmere's landing zone and sends purchase orders to Quillmere's ERP.](draft_files/diagram-3.svg)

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
| WL-03 | Product data in the ERP and spreadsheets | Replatform | 2 | High | Merchandising data owner | About 38000 items in the PIM; about 11000 duplicates merged | — |
| WL-04 | Customer accounts | Replatform | 2 | High | Commerce domain | Customer identity service with matching and consent | — |
| WL-05 | Payment service | Repurchase | 2 | Medium | Payments team | Group payment provider; card tokens moved between providers | — |
| WL-06 | Supplier collaboration portal | Relocate | 2 | Medium | Supply chain domain | Quillmere's Azure landing zone; serves both businesses | — |
| WL-07 | Vantmoor webshop | Retire | 2 | Medium | Commerce domain | Customers order on Quillmere's checkout; partner hosting ended | WL-03, WL-04, WL-05 |
| WL-08 | Store point-of-sale | Repurchase | 3 | High | Store systems | Standard store profile in five waves of 8 stores | WL-03, WL-05 |
| WL-09 | HR and payroll | Repurchase | 3 | Medium | People systems | Group HR system | — |
| WL-10 | Vantmoor ERP | Retire | 3 | High | Integration programme director | Finance and replenishment on Quillmere's ERP and supply chain applications | WL-03, WL-06, WL-08, WL-09 |
| WL-11 | Vantmoor directory forest | Retire | 3 | Medium | Identity team | One workforce directory | WL-09 |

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

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

The three waves are the three tranches: wave 1 stabilizes Day 1, wave 2 moves commerce, wave 3 moves operations [1]. [Figure 4](#fig-transition) marks every item that is new, moved or retired.

<a id="fig-transition"></a>

![The transition view marks the webshop, the Vantmoor ERP and the Vantmoor tills as retired, with the partner hosting, the colocation hall and Vantmoor's landing zone; the supplier portal as moving from Vantmoor's landing zone to Quillmere's; and the standard store profile as new in the Vantmoor stores.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: The transition, all three waves

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Store network circuits; WL-02 — Vantmoor management reporting | 2 |
| 2 | WL-03 — Product data in the ERP and spreadsheets; WL-04 — Customer accounts; WL-05 — Payment service; WL-06 — Supplier collaboration portal; WL-07 — Vantmoor webshop | 5 |
| 3 | WL-08 — Store point-of-sale; WL-09 — HR and payroll; WL-10 — Vantmoor ERP; WL-11 — Vantmoor directory forest | 4 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

Dates are the plan; criteria decide. A wave that does not meet its exit criteria stays open, and the next wave does not start.

<a id="tbl-wave-criteria"></a>**Table 5.** Entry and exit criteria per wave

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Stable Day 1 | Deal completed; network link with security controls tested | Group identity for every Vantmoor employee; one consolidated monthly report; Vantmoor reporting switched off | 2025-04-25 |
| 2 Shared commerce | Wave 1 accepted; common chart of accounts in use | Products consolidated in the PIM; customers migrated with no account merged without consent; webshop switched off with its partner hosting ended | 2026-01-30 |
| 3 Consolidated operations | Wave 2 accepted; peak freeze over | 40 stores on the standard profile; HR on the group system; Vantmoor ERP and directory switched off; colocation hall empty | 2026-10-30 |

<a id="sec-dependencies"></a>

# Dependencies

- Product data comes before every commerce workload: the webshop cannot be retired while its products exist only in the Vantmoor ERP [1].
- Customer accounts and payments come before the webshop's retirement.
- Store point-of-sale depends on clean product data and on the group payment provider.
- The Vantmoor ERP is retired last, after stores, HR and the portal no longer use it.
- The supplier portal's link to Quillmere's ERP stays after the programme, as the one remaining bridge, until that ERP is replaced.

<a id="sec-parallel_period"></a>

# Parallel Period

Product data runs in parallel for eight weeks before the commerce cutover: the PIM is the system of record for every consolidated item, and a product feed keeps the Vantmoor ERP current for the stores still on it [3].

<a id="tbl-parallel"></a>**Table 6.** Parallel-period checks

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Items | PIM against Vantmoor ERP, by item and price | Every night | Every difference explained by the next morning |
| Duplicates | Merged items checked by merchandisers | Weekly sample | No item merged with a different product |
| Stock | Stock data product against Vantmoor ERP | Every 15 minutes | Within the stock data product's tolerance |
| Accounts | Rehearsal results by matching outcome | Each rehearsal | No account linked without consent |

<a id="sec-cutover"></a>

# Cutover

The customer cutover was planned for 6 October 2025. The first rehearsal, on 2 September 2025, found that 11% of Vantmoor's accounts shared an email address with a Quillmere account; merging them automatically would have shown one customer's order history to another [1]. The cutover moved four weeks, to 3 November 2025, before the peak freeze; a matching and consent process was added and the rollback re-tested before the second rehearsal [3].

<a id="tbl-cutover"></a>**Table 7.** Customer cutover runbook

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −7 | Go/no-go: rehearsal 2 result, open findings, call-centre staffing | Programme director | No account linked without consent in rehearsal 2 |
| Day 0, 22:00 | Webshop to read-only; final account and order extract | Commerce domain | Extract counts match the source |
| Day 1, 02:00 | Accounts loaded; matching applied; consent requests queued | Commerce domain | Every account in exactly one outcome |
| 06:00 | Webshop addresses redirect to the checkout | Commerce domain | Sign-in and order tests pass for each outcome |
| 08:00–20:00 | Watch sign-ins, orders and contact reasons hourly | Commerce domain, customer service | Failed sign-ins within threshold |
| Day 30 | Unanswered consent requests closed: accounts stay separate | Data protection officer | — |

<a id="sec-rollback"></a>

# Rollback

Until the webshop is switched off in January 2026, every commerce cutover can be reversed: the webshop stays read-only with its data, and the redirect can be turned off.

<a id="tbl-rollback"></a>**Table 8.** Rollback per wave

| Wave | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| 1 | Reporting feed | Monthly report from the Vantmoor ledger, as before Day 1 | None |
| 2, before redirect | Account load | Discard the loaded accounts; webshop back to read-write | None |
| 2, after redirect | Customer cutover | Turn off the redirect; replay new orders into the webshop | Orders placed since the redirect are replayed, not re-keyed |
| 3 | A store wave | The wave's 8 stores return to the old tills for its two weeks | Sales posted to the Vantmoor ERP as before |

Once the Vantmoor ERP is switched off there is no rollback to it: the fix is forward, which is why it is retired last.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

<a id="tbl-acceptance-tests"></a>**Table 9.** Acceptance tests

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Account matching on a full copy | 2 | Every shared email address goes through matching and consent |
| Order history visibility | 2 | A customer sees only the orders of their own accounts |
| Rollback after redirect | 2 | Orders replayed into the webshop with none lost |
| Store wave dress rehearsal | 3 | A test store sells, refunds and closes the day on the standard profile |
| ERP switch-off readiness | 3 | No interface reads or writes the Vantmoor ERP for four weeks |

<a id="sec-decommissioning"></a>

# Decommissioning

A system counts as retired only when it is switched off and its infrastructure is removed [1]. The webshop's partner contract ends in January 2026, and its data is archived under the legal hold rules. The Vantmoor ERP is switched off in October 2026 after the last store wave and the last Vantmoor payroll; its ledgers are archived read-only for the statutory period. The directory forest is removed when the last device has joined the group directory, and the colocation hall is handed back.

<a id="sec-risks"></a>

# Risks

<a id="tbl-migration-risks"></a>**Table 10.** Migration risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Accounts merged without consent | High | Matching and consent; no automatic merge on email alone |
| Duplicate products merged wrongly | High | Merchandiser sample every week of the parallel period |
| Cutover meets the peak freeze | High | Cutover dates set so that a four-week slip still lands before mid-November |
| A store cannot sell after its wave | High | Old tills kept for two weeks per wave |
| The ERP keeps a hidden consumer | Medium | Four weeks without any read or write before switch-off |
| The portal's ERP link becomes permanent | Medium | Recorded as a bridge with an owner; removed with Quillmere's ERP |

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 11.** Communication plan

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Programme board | Wave, open risks, next gate | Fortnightly | Programme director |
| Vantmoor customers | The move to the shared checkout; how to link accounts | Four weeks before cutover, and at cutover | Commerce domain |
| Customer service | What each matching outcome looks like to the customer | Two weeks before cutover | Head of customer service |
| Store managers | Their store's wave, training and fallback | Six weeks before each wave | Store systems |
| Suppliers | The portal's new address; nothing else changes | Four weeks before the relocation | Supply chain domain |

<a id="sec-references"></a>

# References

- Enterprise Architecture Handbook, Appendix A.4 [4] and Sections 16.6 [2] and 16.7 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Integration roadmap*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.6: Migration planning*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
3. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.4: Integrating an acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-cases.qmd
