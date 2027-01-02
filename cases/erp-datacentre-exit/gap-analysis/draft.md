# Gap Analysis: Retiring the Legacy ERP

*Baseline versus target for the three slices*

2025-09-12
<a id="sec-purpose_scope"></a>

# Purpose and Scope

This analysis compares the building blocks of the ERP-centred baseline with the target of the three slices: order and stock built, merchandise planning on SaaS, finance and procurement on a SaaS ERP, and the ERP switched off [1]. It lists every gap the programme must close, including the eliminations, because a roadmap that plans only what to build leaves the old systems running [1].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

The baseline is July 2025, month 0 of the programme. One ERP holds order, stock, finance, procurement and merchandise planning, with 96 interfaces, many of them direct, and custom reports maintained for business units [1]. The Orders and Stock Availability APIs and the stock data product already exist from the stock visibility work [2]. The APIs stay; what is new behind them is that they stop reading from and writing to the ERP. Finance has no published APIs yet, so its consumers are among the 96; the adapter of the data centre exit's first wave reads ledger entries for the payment services only. Merchandisers also use a separate on-premises planning suite, which the application portfolio plan retires with the planning slice.

<a id="sec-target"></a>

# Target Architecture

At the end of June 2028, order and stock run on the retailer's platforms, merchandise planning and finance and procurement run on SaaS products, consumers use APIs rather than the ERP, older history is in a read-only archive, and the ERP's servers have left the data centre [1].

<a id="sec-gap_matrix"></a>

# Gap Matrices

Each matrix follows the TOGAF gap analysis technique: baseline building blocks as rows, target building blocks as columns, with New and Eliminated for what has no counterpart.

<a id="tbl-gap-summary"></a>**Table 1.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 1 | 2 | 2 | 4 |
| Data | 1 | 3 | 1 | 4 |
| Application | 1 | 5 | 4 | 9 |
| Technology | 2 | 1 | 0 | 1 |
| **Total** | **5** | **11** | **7** | **18** |

<a id="tbl-gap-matrix-business"></a>**Table 2.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Store replenishment | Month-end close in five days on standard processes | Finance champions and close training | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Store replenishment** | Included |   |   |   |
| **Month-end close in eight days with manual reconciliation** |   |   |   | Correctly eliminated |
| **Custom report requests to IT** |   |   |   | Correctly eliminated |
| **New** |   | Develop | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 3.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Stock data product | Read-only ERP archive | Eliminated |
| :--- | :--- | :--- | :--- |
| **Open orders and stock positions in the ERP** |   |   | Correctly eliminated |
| **Stock data product** | Included |   |   |
| **Ledgers and open balances in the ERP** |   |   | Correctly eliminated |
| **Seasonal plans in the ERP** |   |   | Correctly eliminated |
| **New** |   | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 4.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Order orchestration and stock services | Merchandise planning SaaS | Finance and procurement SaaS ERP | Finance APIs | Orders and Stock Availability APIs | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ERP order and stock functions** |   |   |   |   |   | Correctly eliminated |
| **Legacy ERP** |   |   |   |   |   | Correctly eliminated |
| **Custom ERP reports** |   |   |   |   |   | Correctly eliminated |
| **Direct interfaces to the ERP (96)** |   |   |   |   |   | Correctly eliminated |
| **Merchandise Planning Suite (on-premises)** |   |   |   |   |   | Correctly eliminated |
| **Orders and Stock Availability APIs** |   |   |   |   | Included |   |
| **New** | Develop | Procure | Procure | Develop |   |   |

<a id="tbl-gap-matrix-technology"></a>**Table 5.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Kubernetes and managed PostgreSQL on the primary cloud | Integration platform and event backbone | Eliminated |
| :--- | :--- | :--- | :--- |
| **ERP servers in the primary data centre** |   |   | Correctly eliminated |
| **Kubernetes and managed PostgreSQL on the primary cloud** | Included |   |   |
| **Integration platform and event backbone** |   | Included |   |
| **New** |   |   |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 6.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Month-end close in eight days with manual reconciliation (process) | Correctly eliminated. Replace with the standard close of the SaaS ERP (work package WP-4) | Month-end close in five days on standard processes |
| 2 | Business | New: Month-end close in five days on standard processes (process) | Develop. Design the close with finance users (work package WP-4) | Finance and procurement SaaS ERP |
| 3 | Business | New: Finance champions and close training (people) | Develop. Champions in each finance team; adoption measured by journals without manual adjustment (work package WP-4) | Month-end close in five days on standard processes |
| 4 | Business | Eliminated: Custom report requests to IT (process) | Correctly eliminated. New requests go to the data platform's self-service; no new reports are built on the ERP (work package WP-1) | Custom ERP reports |
| 5 | Data | Eliminated: Open orders and stock positions in the ERP (information) | Correctly eliminated. Migrate open orders and current stock positions only (work package WP-2) | Order orchestration and stock services |
| 6 | Data | Eliminated: Ledgers and open balances in the ERP (information) | Correctly eliminated. Migrate open balances and purchase orders and two years of supplier history (work package WP-4) | Finance and procurement SaaS ERP |
| 7 | Data | Eliminated: Seasonal plans in the ERP (information) | Correctly eliminated. Migrate the current and next season's plans (work package WP-3) | Merchandise planning SaaS |
| 8 | Data | New: Read-only ERP archive (information) | Develop. Archive older history for legal retention (work package WP-5) | — |
| 9 | Application | Eliminated: ERP order and stock functions | Correctly eliminated. Switch traffic to the order and stock platform (work package WP-2) | Order orchestration and stock services, Direct interfaces to the ERP (96) |
| 10 | Application | New: Order orchestration and stock services | Develop. Extend the order management system and the stock data product on the primary cloud; post orders and store sales to finance (work package WP-2) | Direct interfaces to the ERP (96) |
| 11 | Application | New: Merchandise planning SaaS | Procure. Subscribe and configure (work package WP-3) | Direct interfaces to the ERP (96) |
| 12 | Application | New: Finance and procurement SaaS ERP | Procure. Implement through the integration partner under an architecture contract (work package WP-4) | Finance APIs |
| 13 | Application | Eliminated: Legacy ERP | Correctly eliminated. Switch off after the last slice (work package WP-5) | ERP order and stock functions, Merchandise planning SaaS, Finance and procurement SaaS ERP |
| 14 | Application | New: Finance APIs | Develop. Place ledger and payables and supplier APIs in front of the ERP and move consumers (work package WP-1) | — |
| 15 | Application | Eliminated: Custom ERP reports | Correctly eliminated. Retire those opened by fewer than five people in a year (about 40%); rebuild the rest on the data platform (work package WP-1) | — |
| 16 | Application | Eliminated: Direct interfaces to the ERP (96) | Correctly eliminated. Consumers moved to the APIs: 96 to 11 before any slice; 0 at switch-off (work package WP-1) | Finance APIs |
| 17 | Application | Eliminated: Merchandise Planning Suite (on-premises) | Correctly eliminated. Switch off after the plans are reconciled in the SaaS product (work package WP-3) | Merchandise planning SaaS |
| 18 | Technology | Eliminated: ERP servers in the primary data centre (facilities) | Correctly eliminated. Removed in the data centre exit's final wave (work package WP-5) | Legacy ERP |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Finance remembers a failed upgrade six years earlier, so its gaps include people and process as well as systems: champions in each team and a close designed with finance users [1]. Business units asked about their custom reports; the first usage analysis shows that fewer than five people opened about 40% of them in the last year. Retiring those without replacement goes to the enterprise architecture board for decision in October 2025 [1] [3].

<a id="tbl-concerns"></a>**Table 7.** Concerns and how the plan answers them

| Stakeholder | Concern | What the plan does |
| :--- | :--- | :--- |
| Finance teams | Another failed cutover | Two parallel closes; two clean rehearsals in a row before go-live |
| Store operations | Stock figures change at the slice 1 cutover | Counts of fast-moving products before cutover; no change in peak trading |
| Merchandisers | A planning season split over two systems | The current and next season move together, between seasons |
| Risk function | Order services depend on two teams new to on-call | Failover test witnessed before go-live |

<a id="sec-next_steps"></a>

# Transition and Next Steps

The gaps group into five work packages. WP-1 decouples consumers and retires unused reports; WP-2, WP-3 and WP-4 are the three slices in the order the programme set, order and stock first and finance last [1]; WP-5 switches the ERP off, archives its history and removes its servers in the data centre's final wave.

<a id="tbl-work-packages"></a>**Table 8.** Work packages [3]

| Work package | Ends | Owner | Done when |
| :--- | :--- | :--- | :--- |
| WP-1 Decouple | June 2026 | Chief architect | 11 direct interfaces or fewer; the rule for unused reports applied |
| WP-2 Order and stock | September 2026 | Commerce domain architect | Orders and stock mastered outside the ERP; order and store sales postings reconciled; the ERP's functions read-only |
| WP-3 Merchandise planning | May 2027 | Merchandising director | The current and the next season's plans reconciled in the SaaS product; the on-premises planning suite switched off |
| WP-4 Finance and procurement | April 2028 | Finance director | Go-live after two matching parallel closes |
| WP-5 Switch-off | June 2028 | Programme director | No interfaces; archive readable; servers removed |

The dependency that matters most is A-08. Both the order and stock platform and the planning product wait for the direct interfaces to fall to 11, so the monthly interface count shows a delay in WP-1 before it reaches a cutover date. D-05, the archive, has no predecessor and can start early; its design is due with WP-2, because the first slice already leaves order history behind.

WP-2 also depends on another programme. The Vantmoor integration moves a ledger onto this ERP on 1 September 2026 and its last stores onto the group's tills on 7 September. WP-2 therefore cuts over last in that month, or in January 2027 if either move is late [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
3. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
