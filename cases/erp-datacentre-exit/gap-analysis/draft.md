---
title: "Gap Analysis: Retiring the Legacy ERP"
doc_type: "gap-analysis"
subtitle: "Baseline versus target for the three slices"
scope: "Order and stock, merchandise planning, finance and procurement, and the ERP itself"
baseline_date: "2025-07-01"
target_date: "2028-06-30"
version: "1.0.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2025-09-12"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Programme design authority"
    - "Finance systems lead"
  approvers:
    - "Programme director"
  history:
    - version: "1.0.0"
      date: "2025-09-12"
      author: "Chief architect"
      changes: "Gap matrices and work packages for the ERP retirement programme"
---

# Purpose and Scope {#sec-purpose_scope}

This analysis compares the building blocks of the ERP-centred baseline with the target of the three slices: order and stock built, merchandise planning on SaaS, finance and procurement on a SaaS ERP, and the ERP switched off [@erp-handbook-19-6]. It lists every gap the programme must close, including the eliminations, because a roadmap that plans only what to build leaves the old systems running [@erp-handbook-19-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline}

The baseline is July 2025, month 0 of the programme. One ERP holds order, stock, finance, procurement and merchandise planning, with 96 interfaces, many of them direct, and custom reports maintained for business units [@erp-handbook-19-6]. The Orders and Stock Availability APIs and the stock data product already exist from the stock visibility work [@erp-handbook-12-3]. The APIs stay; what is new behind them is that they stop reading from and writing to the ERP. Finance has no published APIs yet, so its consumers are among the 96; the adapter of the data centre exit's first wave reads ledger entries for the payment services only. Merchandisers also use a separate on-premises planning suite, which the application portfolio plan retires with the planning slice.

# Target Architecture {#sec-target}

At the end of June 2028, order and stock run on the retailer's platforms, merchandise planning and finance and procurement run on SaaS products, consumers use APIs rather than the ERP, older history is in a read-only archive, and the ERP's servers have left the data centre [@erp-handbook-19-6].

# Gap Matrices {#sec-gap_matrix}

Each matrix follows the TOGAF gap analysis technique: baseline building blocks as rows, target building blocks as columns, with New and Eliminated for what has no counterpart.

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

# Stakeholder Concerns and Impact {#sec-impact}

Finance remembers a failed upgrade six years earlier, so its gaps include people and process as well as systems: champions in each team and a close designed with finance users [@erp-handbook-19-6]. Business units asked about their custom reports; the first usage analysis shows that fewer than five people opened about 40% of them in the last year. Retiring those without replacement goes to the enterprise architecture board for decision in October 2025 [@erp-handbook-19-6] [@erp-assumptions].

| Stakeholder | Concern | What the plan does |
| :--- | :--- | :--- |
| Finance teams | Another failed cutover | Two parallel closes; two clean rehearsals in a row before go-live |
| Store operations | Stock figures change at the slice 1 cutover | Counts of fast-moving products before cutover; no change in peak trading |
| Merchandisers | A planning season split over two systems | The current and next season move together, between seasons |
| Risk function | Order services depend on two teams new to on-call | Failover test witnessed before go-live |

: Concerns and how the plan answers them {#tbl-concerns}

# Transition and Next Steps {#sec-next_steps}

The gaps group into five work packages. WP-1 decouples consumers and retires unused reports; WP-2, WP-3 and WP-4 are the three slices in the order the programme set, order and stock first and finance last [@erp-handbook-19-6]; WP-5 switches the ERP off, archives its history and removes its servers in the data centre's final wave.

| Work package | Ends | Owner | Done when |
| :--- | :--- | :--- | :--- |
| WP-1 Decouple | June 2026 | Chief architect | 11 direct interfaces or fewer; the rule for unused reports applied |
| WP-2 Order and stock | September 2026 | Commerce domain architect | Orders and stock mastered outside the ERP; order and store sales postings reconciled; the ERP's functions read-only |
| WP-3 Merchandise planning | May 2027 | Merchandising director | The current and the next season's plans reconciled in the SaaS product; the on-premises planning suite switched off |
| WP-4 Finance and procurement | April 2028 | Finance director | Go-live after two matching parallel closes |
| WP-5 Switch-off | June 2028 | Programme director | No interfaces; archive readable; servers removed |

: Work packages [@erp-assumptions] {#tbl-work-packages}

The dependency that matters most is A-08. Both the order and stock platform and the planning product wait for the direct interfaces to fall to 11, so the monthly interface count shows a delay in WP-1 before it reaches a cutover date. D-05, the archive, has no predecessor and can start early; its design is due with WP-2, because the first slice already leaves order history behind.

WP-2 also depends on another programme. The Vantmoor integration moves a ledger onto this ERP on 1 September 2026 and its last stores onto the group's tills from 7 September. WP-2 therefore cuts over last in that month, or in January 2027 if either move is late [@erp-assumptions].
