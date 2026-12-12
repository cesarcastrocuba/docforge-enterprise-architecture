# Gap Analysis: Vantmoor Integration

*The two estates on Day 1 against the combined target*

2025-02-14
<a id="sec-purpose_scope"></a>

# Purpose and Scope

Quillmere Retail Group acquired Vantmoor Stores on 1 November 2024 and integrates it in 24 months [1]. This analysis compares the two estates on Day 1 with the combined target, building block by building block, and assigns each gap to one of the roadmap's 19 work packages [1].

The matrices are drawn at the level of building blocks. The repository holds the 74 consolidated gaps beneath them, each linked to a block below, with its owner, priority and dependencies [1].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

The baseline was harvested into Quillmere's repository in the first weeks after Day 1, reusing the twelve mandatory application attributes and linking each application to the capability map [1]. Vantmoor ran about 40 stores and a webshop on its own ERP, tills, payment service, HR system and directory, with the webshop hosted by a partner and the ERP in a colocation hall [2].

<a id="sec-target"></a>

# Target Architecture

For each capability, the target states whether Quillmere's solution is adopted, Vantmoor's kept, or a new one introduced. Most capabilities adopt Quillmere's solution; Vantmoor's supplier collaboration portal is kept because it is better [1].

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 1.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 2 | 1 | 1 | 2 |
| Data | 2 | 2 | 1 | 3 |
| Application | 2 | 6 | 1 | 7 |
| Technology | 2 | 4 | 1 | 5 |
| **Total** | **8** | **13** | **4** | **17** |

<a id="tbl-gap-matrix-business"></a>**Table 2.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Quillmere order to delivery | Supplier collaboration on the Vantmoor portal | Vantmoor store staff on group store processes | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Quillmere order to delivery** | Included |   |   |   |
| **Vantmoor order to delivery** |   |   |   | Correctly eliminated |
| **Supplier collaboration on the Vantmoor portal** |   | Included |   |   |
| **New** |   |   | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 3.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Group product information in the PIM | Group customer identity | Common chart of accounts | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Vantmoor product data in the ERP and spreadsheets** |   |   |   | Correctly eliminated |
| **Group product information in the PIM** | Included |   |   |   |
| **Vantmoor customer accounts** |   |   |   | Correctly eliminated |
| **Group customer identity** |   | Included |   |   |
| **New** |   |   | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 4.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Quillmere checkout | Standard store profile | Supplier portal in the group landing zone | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Vantmoor webshop** |   |   |   | Correctly eliminated |
| **Quillmere checkout** | Included |   |   |   |
| **Vantmoor payment service** |   |   |   | Correctly eliminated |
| **Vantmoor tills** |   |   |   | Correctly eliminated |
| **Standard store profile** |   | Included |   |   |
| **Vantmoor ERP** |   |   |   | Correctly eliminated |
| **Vantmoor HR system** |   |   |   | Correctly eliminated |
| **Vantmoor management reporting** |   |   |   | Correctly eliminated |
| **New** |   |   | Develop |   |

<a id="tbl-gap-matrix-technology"></a>**Table 5.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Group directory | Network connection between the estates | Group landing zone | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Vantmoor directory forest** |   |   |   | Correctly eliminated |
| **Group directory** | Included |   |   |   |
| **Colocation hall** |   |   |   | Correctly eliminated |
| **Partner hosting on Google Cloud** |   |   |   | Correctly eliminated |
| **Group landing zone** |   |   | Included |   |
| **Vantmoor landing zone** |   |   |   | Correctly eliminated |
| **New** |   | Develop |   |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 6.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Vantmoor order to delivery (process) | Correctly eliminated. Vantmoor customers and stores adopt the group processes (work package WP-09) | Quillmere checkout, Standard store profile |
| 2 | Business | New: Vantmoor store staff on group store processes (people) | Develop. Training and fallback for each wave of 8 stores (work package WP-13) | Standard store profile |
| 3 | Data | Eliminated: Vantmoor product data in the ERP and spreadsheets (information) | Correctly eliminated. About 38000 items into the PIM; about 11000 duplicates merged (work package WP-07) | Group product information in the PIM |
| 4 | Data | Eliminated: Vantmoor customer accounts (information) | Correctly eliminated. Migrated with matching and consent; no merge on email alone (work package WP-08) | Group customer identity |
| 5 | Data | New: Common chart of accounts (information) | Develop. Map Vantmoor's ledger to the group chart (work package WP-03) | — |
| 6 | Application | Eliminated: Vantmoor webshop | Correctly eliminated. Retire after products and customers and payments have moved (work package WP-12) | Vantmoor product data in the ERP and spreadsheets, Vantmoor customer accounts, Vantmoor payment service |
| 7 | Application | Eliminated: Vantmoor payment service | Correctly eliminated. Move to the group payment provider; card tokens moved between providers (work package WP-10) | — |
| 8 | Application | Eliminated: Vantmoor tills | Correctly eliminated. Replace with the standard store profile in waves of 8 stores (work package WP-13) | Standard store profile |
| 9 | Application | Eliminated: Vantmoor ERP | Correctly eliminated. Retire last after stores and HR and the portal stop using it (work package WP-17) | Vantmoor tills, Vantmoor HR system, Supplier portal in the group landing zone |
| 10 | Application | Eliminated: Vantmoor HR system | Correctly eliminated. Move employees to the group HR system (work package WP-16) | Vantmoor directory forest |
| 11 | Application | Eliminated: Vantmoor management reporting | Correctly eliminated. Replace with the group's consolidated report from a monthly ledger feed (work package WP-03) | Common chart of accounts |
| 12 | Application | New: Supplier portal in the group landing zone | Develop. Relocate the portal unchanged and connect it to Quillmere's ERP (work package WP-11) | Group landing zone |
| 13 | Technology | Eliminated: Vantmoor directory forest | Correctly eliminated. Remove when the last device has joined the group directory (work package WP-16) | Group directory |
| 14 | Technology | New: Network connection between the estates | Develop. Connect the networks behind the group's security controls (work package WP-01) | — |
| 15 | Technology | Eliminated: Colocation hall (facilities) | Correctly eliminated. Hand back once the Vantmoor ERP and directory are gone (work package WP-18) | Vantmoor ERP, Vantmoor directory forest |
| 16 | Technology | Eliminated: Partner hosting on Google Cloud | Correctly eliminated. End the partner contract with the webshop's retirement (work package WP-12) | Vantmoor webshop |
| 17 | Technology | Eliminated: Vantmoor landing zone | Correctly eliminated. Close after the portal has moved (work package WP-11) | Supplier portal in the group landing zone |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Vantmoor's store managers asked when their tills change; that concern became the people gap B-04 and the waves of eight stores. Finance asked when it sees one report; the common chart of accounts is on the critical path for that reason [1]. The data protection officer asked how customer accounts that share an email address are handled; the solution of D-03 forbids merging on email alone.

<a id="sec-next_steps"></a>

# Transition and Next Steps

Dependency analysis puts identity and finance consolidation on the critical path, because almost every other package needs one directory and one chart of accounts. Product data consolidation precedes the commerce migration, which precedes the webshop's retirement [1]. The roadmap places the work packages in three tranches, one transition architecture each.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Integration roadmap*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
2. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
