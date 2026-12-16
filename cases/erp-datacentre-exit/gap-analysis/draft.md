# Gap Analysis: Retiring the Legacy ERP

*Baseline versus target for the three slices*

2025-09-12
<a id="sec-purpose_scope"></a>

# Purpose and Scope

This analysis compares the building blocks of the ERP-centred baseline with the target of the three slices: order and stock built, merchandise planning on SaaS, finance and procurement on a SaaS ERP, and the ERP switched off [1]. It lists every gap the programme must close, including the eliminations, because a roadmap that plans only what to build leaves the old systems running [1].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

The baseline is July 2025, month 0 of the programme. One ERP holds order, stock, finance, procurement and merchandise planning, with 96 interfaces, many of them direct, and custom reports maintained for business units [1]. The Orders API and the stock data product already exist from the stock visibility work [2].

<a id="sec-target"></a>

# Target Architecture

At the end of the programme, order and stock run on the retailer's platforms, merchandise planning and finance and procurement run on SaaS products, consumers use APIs rather than the ERP, older history is in a read-only archive, and the ERP's servers have left the data centre [1].

<a id="sec-gap_matrix"></a>

# Gap Matrices

Each matrix follows the TOGAF gap analysis technique: baseline building blocks as rows, target building blocks as columns, with New and Eliminated for what has no counterpart.

<a id="tbl-gap-summary"></a>**Table 1.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 1 | 2 | 2 | 4 |
| Data | 1 | 3 | 1 | 4 |
| Application | 0 | 4 | 4 | 8 |
| Technology | 2 | 1 | 0 | 1 |
| **Total** | **4** | **10** | **7** | **17** |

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

| Baseline ↓ / Target → | Order orchestration and stock services | Merchandise planning SaaS | Finance and procurement SaaS ERP | Orders and Stock Availability and finance APIs | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ERP order and stock functions** |   |   |   |   | Correctly eliminated |
| **Legacy ERP** |   |   |   |   | Correctly eliminated |
| **Custom ERP reports** |   |   |   |   | Correctly eliminated |
| **Direct interfaces to the ERP (96)** |   |   |   |   | Correctly eliminated |
| **New** | Develop | Procure | Procure | Develop |   |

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
| 4 | Business | Eliminated: Custom report requests to IT (process) | Correctly eliminated. Retire reports nobody opened in a year; the rest move to the data platform (work package WP-1) | Custom ERP reports |
| 5 | Data | Eliminated: Open orders and stock positions in the ERP (information) | Correctly eliminated. Migrate open orders and current stock positions only (work package WP-2) | Order orchestration and stock services |
| 6 | Data | Eliminated: Ledgers and open balances in the ERP (information) | Correctly eliminated. Migrate open balances and purchase orders and two years of supplier history (work package WP-4) | Finance and procurement SaaS ERP |
| 7 | Data | Eliminated: Seasonal plans in the ERP (information) | Correctly eliminated. Migrate the current and next season's plans (work package WP-3) | Merchandise planning SaaS |
| 8 | Data | New: Read-only ERP archive (information) | Develop. Archive older history for legal retention (work package WP-5) | — |
| 9 | Application | Eliminated: ERP order and stock functions | Correctly eliminated. Switch traffic to the order and stock platform (work package WP-2) | Order orchestration and stock services, Orders and Stock Availability and finance APIs |
| 10 | Application | New: Order orchestration and stock services | Develop. Build on the primary cloud (work package WP-2) | Orders and Stock Availability and finance APIs |
| 11 | Application | New: Merchandise planning SaaS | Procure. Subscribe and configure (work package WP-3) | Orders and Stock Availability and finance APIs |
| 12 | Application | New: Finance and procurement SaaS ERP | Procure. Implement through the integration partner under an architecture contract (work package WP-4) | Orders and Stock Availability and finance APIs |
| 13 | Application | Eliminated: Legacy ERP | Correctly eliminated. Switch off after the last slice (work package WP-5) | ERP order and stock functions, Merchandise planning SaaS, Finance and procurement SaaS ERP |
| 14 | Application | New: Orders and Stock Availability and finance APIs | Develop. Place APIs in front of the ERP and move consumers (work package WP-1) | — |
| 15 | Application | Eliminated: Custom ERP reports | Correctly eliminated. About 40% retired after usage analysis; the rest rebuilt on the data platform (work package WP-1) | — |
| 16 | Application | Eliminated: Direct interfaces to the ERP (96) | Correctly eliminated. Consumers moved to the APIs: 96 to 11 before any slice; 0 at switch-off (work package WP-1) | Orders and Stock Availability and finance APIs |
| 17 | Technology | Eliminated: ERP servers in the primary data centre (facilities) | Correctly eliminated. Removed in the data centre exit's final wave (work package WP-5) | Legacy ERP |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Finance remembers a failed upgrade six years earlier, so its gaps include people and process as well as systems: champions in each team and a close designed with finance users [1]. Business units asked about their custom reports; usage analysis showed that about 40% had not been opened in a year and could be retired [1].

<a id="sec-next_steps"></a>

# Transition and Next Steps

The gaps group into five work packages. WP-1 decouples consumers and retires unused reports; WP-2, WP-3 and WP-4 are the three slices in the order the programme set, order and stock first and finance last [1]; WP-5 switches the ERP off, archives its history and removes its servers in the data centre's final wave.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API strategy and API products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
