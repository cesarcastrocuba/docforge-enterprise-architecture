# Gap Analysis: Vantmoor Integration

*The two estates on Day 1 against the combined target*

2025-02-14
<a id="sec-purpose_scope"></a>

# Purpose and Scope

Quillmere Retail Group acquired Vantmoor Stores on 1 November 2024 and integrates it in 24 months [1]. This analysis compares the two estates on Day 1 with the combined target, building block by building block, and assigns each gap to one of the roadmap's 19 work packages [1].

The matrices are drawn at the level of building blocks. The repository holds the 74 consolidated gaps beneath them, each linked to a block below, with its owner, priority and dependencies [1]. Every one of the 19 work packages closes at least one block here, so a package without a gap, or a gap without a package, would show in the tables.

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

The baseline was harvested into Quillmere's repository in the first weeks after Day 1, reusing the twelve mandatory application attributes and linking each application to the capability map [1]. Vantmoor ran about 40 stores and a webshop on its own ERP, tills, payment service, HR system and directory, with the webshop hosted by a partner and the ERP in a colocation hall [2].

<a id="sec-target"></a>

# Target Architecture

For each capability, the target states whether Quillmere's solution is adopted, Vantmoor's kept, or a new one introduced. Most capabilities adopt Quillmere's solution; Vantmoor's supplier collaboration portal is kept because it is better [1].

Three answers decide most of the gaps:

- **Vantmoor's ERP has no single successor.** Its ledger and purchasing move to Quillmere's ERP, its products to the PIM, and its orders, stock and replenishment to the group's order, stock and supply chain applications. That is why one retirement (A-06) waits for five other blocks.
- **Vantmoor's stores change once.** They move straight to the standard store profile. An interim link between the old tills and the group's systems was rejected, because it would have been a tenth bridge for a few months of use.
- **The portal is moved, not rebuilt.** It keeps its code and its suppliers' accounts; only its hosting and its link to an ERP change. B-03 shows no gap because this analysis covers Vantmoor's estate: the move of Quillmere's suppliers to the portal, and the end of Quillmere's own Supplier Portal, are planned in Quillmere's application portfolio.

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 1.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 2 | 1 | 3 | 4 |
| Data | 2 | 2 | 2 | 4 |
| Application | 2 | 6 | 3 | 9 |
| Technology | 2 | 5 | 2 | 7 |
| **Total** | **8** | **14** | **10** | **24** |

<a id="tbl-gap-matrix-business"></a>**Table 2.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Quillmere order to delivery | Supplier collaboration on the Vantmoor portal | Vantmoor store staff on group store processes | Vantmoor important services on the resilience map | Group standards applied to Vantmoor | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Quillmere order to delivery** | Included |   |   |   |   |   |
| **Vantmoor order to delivery** |   |   |   |   |   | Correctly eliminated |
| **Supplier collaboration on the Vantmoor portal** |   | Included |   |   |   |   |
| **New** |   |   | Develop | Develop | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 3.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Group product information in the PIM | Group customer identity | Common chart of accounts | Vantmoor estate in the architecture repository | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vantmoor product data in the ERP and spreadsheets** |   |   |   |   | Correctly eliminated |
| **Group product information in the PIM** | Included |   |   |   |   |
| **Vantmoor customer accounts** |   |   |   |   | Correctly eliminated |
| **Group customer identity** |   | Included |   |   |   |
| **New** |   |   | Develop | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 4.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Quillmere checkout | Standard store profile | Supplier portal in the group landing zone | Vantmoor ledger on Quillmere's ERP | Vantmoor replenishment on the group's supply chain applications | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Vantmoor webshop** |   |   |   |   |   | Correctly eliminated |
| **Quillmere checkout** | Included |   |   |   |   |   |
| **Vantmoor payment service** |   |   |   |   |   | Correctly eliminated |
| **Vantmoor tills** |   |   |   |   |   | Correctly eliminated |
| **Standard store profile** |   | Included |   |   |   |   |
| **Vantmoor ERP** |   |   |   |   |   | Correctly eliminated |
| **Vantmoor HR system** |   |   |   |   |   | Correctly eliminated |
| **Vantmoor management reporting** |   |   |   |   |   | Correctly eliminated |
| **New** |   |   | Develop | Develop | Develop |   |

<a id="tbl-gap-matrix-technology"></a>**Table 5.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Group directory | Network connection between the estates | Group landing zone | Group identity for every Vantmoor employee | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vantmoor directory forest** |   |   |   |   | Correctly eliminated |
| **Group directory** | Included |   |   |   |   |
| **Colocation hall** |   |   |   |   | Correctly eliminated |
| **Partner hosting on Google Cloud** |   |   |   |   | Correctly eliminated |
| **Group landing zone** |   |   | Included |   |   |
| **Vantmoor landing zone** |   |   |   |   | Correctly eliminated |
| **Temporary bridges between the estates** |   |   |   |   | Correctly eliminated |
| **New** |   | Develop |   | Develop |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 6.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Vantmoor order to delivery (process) | Correctly eliminated. Vantmoor customers and stores adopt the group processes (work package WP-09) | Quillmere checkout, Standard store profile |
| 2 | Business | New: Vantmoor store staff on group store processes (people) | Develop. Training and fallback for each wave of 8 stores (work package WP-13) | Standard store profile |
| 3 | Business | New: Vantmoor important services on the resilience map (process) | Develop. Map each service and accept it against its tolerance (work package WP-04) | Network connection between the estates |
| 4 | Business | New: Group standards applied to Vantmoor (process) | Develop. Harmonized standards with a dated exception per deviation (work package WP-06) | Vantmoor estate in the architecture repository |
| 5 | Data | Eliminated: Vantmoor product data in the ERP and spreadsheets (information) | Correctly eliminated. About 38,000 items into the PIM; about 11,000 duplicates merged (work package WP-07) | Group product information in the PIM, Common chart of accounts, Group identity for every Vantmoor employee |
| 6 | Data | Eliminated: Vantmoor customer accounts (information) | Correctly eliminated. Migrated to the group identity service; matching rule approved after the first rehearsal (work package WP-08) | Vantmoor product data in the ERP and spreadsheets, Group customer identity |
| 7 | Data | New: Common chart of accounts (information) | Develop. Map Vantmoor's ledger to the group chart (work package WP-03) | — |
| 8 | Data | New: Vantmoor estate in the architecture repository (information) | Develop. Harvest applications and triage 412 legacy documents (work package WP-05) | — |
| 9 | Application | Eliminated: Vantmoor webshop | Correctly eliminated. Retire after products and customers and payments have moved (work package WP-12) | Vantmoor product data in the ERP and spreadsheets, Vantmoor customer accounts, Vantmoor payment service |
| 10 | Application | Eliminated: Vantmoor payment service | Correctly eliminated. Move to the group payment provider; card tokens moved between providers (work package WP-10) | Common chart of accounts |
| 11 | Application | Eliminated: Vantmoor tills | Correctly eliminated. Replace with the standard store profile in waves of 8 stores (work package WP-13) | Standard store profile, Vantmoor product data in the ERP and spreadsheets, Vantmoor payment service |
| 12 | Application | Eliminated: Vantmoor ERP | Correctly eliminated. Retire last after everything that uses it has moved (work package WP-17) | Vantmoor tills, Vantmoor HR system, Supplier portal in the group landing zone, Vantmoor ledger on Quillmere's ERP, Vantmoor replenishment on the group's supply chain applications |
| 13 | Application | Eliminated: Vantmoor HR system | Correctly eliminated. Move employees to the group HR system (work package WP-16) | Group identity for every Vantmoor employee |
| 14 | Application | Eliminated: Vantmoor management reporting | Correctly eliminated. Replace with the group's consolidated report from a monthly ledger feed (work package WP-03) | Common chart of accounts |
| 15 | Application | New: Supplier portal in the group landing zone | Develop. Relocate the portal unchanged and connect it to Quillmere's ERP (work package WP-11) | Group landing zone, Group identity for every Vantmoor employee, Group standards applied to Vantmoor |
| 16 | Application | New: Vantmoor ledger on Quillmere's ERP | Develop. One ledger after two parallel closes (work package WP-14) | Common chart of accounts |
| 17 | Application | New: Vantmoor replenishment on the group's supply chain applications | Develop. Move by store wave once products and suppliers are shared (work package WP-15) | Vantmoor product data in the ERP and spreadsheets, Supplier portal in the group landing zone |
| 18 | Technology | Eliminated: Vantmoor directory forest | Correctly eliminated. Remove when the last device has joined the group directory (work package WP-16) | Group identity for every Vantmoor employee, Vantmoor tills, Vantmoor HR system |
| 19 | Technology | New: Network connection between the estates | Develop. Connect the networks behind the group's security controls (work package WP-01) | — |
| 20 | Technology | Eliminated: Colocation hall (facilities) | Correctly eliminated. Hand back once the Vantmoor ERP and directory are gone (work package WP-18) | Vantmoor ERP, Vantmoor directory forest |
| 21 | Technology | Eliminated: Partner hosting on Google Cloud | Correctly eliminated. End the partner contract with the webshop's retirement (work package WP-12) | Vantmoor webshop |
| 22 | Technology | Eliminated: Vantmoor landing zone | Correctly eliminated. Close after the portal has moved (work package WP-11) | Supplier portal in the group landing zone |
| 23 | Technology | New: Group identity for every Vantmoor employee | Develop. Federate on Day 1 then give each employee an account in the group directory (work package WP-02) | Group directory |
| 24 | Technology | Eliminated: Temporary bridges between the estates | Correctly eliminated. Remove each with the system it serves; the portal's ERP link stays until Quillmere's ERP is replaced (work package WP-19) | Vantmoor ERP, Colocation hall |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Vantmoor's store managers asked when their tills change; that concern became the people gap B-04 and the waves of eight stores. Finance asked when it sees one report; the common chart of accounts is on the critical path for that reason [1]. The data protection officer asked how customers who have an account with both businesses are handled. Nobody can yet say how many there are, so D-03 stays open on that point: the first rehearsal on a full copy counts them, and the matching rule is approved by the data protection officer before any cutover date is confirmed.

Three gaps have no owner in Vantmoor's present organization and need one before tranche 2 starts: the relocated supplier portal (A-09), replenishment (A-11) and the removal of the bridges (T-09). Until then the integration programme director owns them.

<a id="sec-next_steps"></a>

# Transition and Next Steps

Dependency analysis puts identity and finance consolidation on the critical path, because almost every other package needs one directory and one chart of accounts. Product data consolidation precedes the commerce migration, which precedes the webshop's retirement [1]. The Vantmoor ERP has the most dependencies: five blocks must close before A-06 can, which is why its retirement ends the plan and why a delay in any of the five moves it. The roadmap places the work packages in three tranches, one transition architecture each.

<a id="tbl-blocks-tranche"></a>**Table 7.** Blocks with a gap by tranche

| Tranche | Blocks with a gap that close | Blocks that hold the others up |
| :--- | ---: | :--- |
| 1 Stable Day 1 | 7 | T-08 group identity and D-05 chart of accounts |
| 2 Shared commerce | 8 | D-01 product data, then D-03 customers and A-03 payments, before A-01 the webshop |
| 3 Consolidated operations | 9 | A-04 tills, before T-01 the directory forest and A-06 the ERP |

HR (A-07) needs the group identity, not the end of the old directory. The order is the reverse: the forest (T-01) can go only when the old tills and the HR system no longer sign in to it. The hall (T-04) and the bridges (T-09) close last.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Roadmap for Integrating the Acquired Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
2. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
