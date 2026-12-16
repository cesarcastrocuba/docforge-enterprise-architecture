# Architecture Roadmap: Vantmoor Integration

*Two retailers to one in three tranches and 24 months*

2025-05-09
<a id="sec-context_and_drivers"></a>

# Context and Drivers

Quillmere Retail Group acquired Vantmoor Stores, a regional competitor, and completed the deal on 1 November 2024 [1]. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons; the integration budget was fixed at the deal, with synergy targets agreed with the board [2]. Four drivers shape the order of the work:

- **Synergies depend on shared commerce and supply chain**, so Vantmoor cannot stay on its own stack [2].
- **Vantmoor's ERP and webshop are out of support**, so they must go, and soon [3].
- **The operational resilience regulation applies to both businesses from Day 1** [2].
- **Peak season is untouchable**: nothing customer-facing changes from mid-November to early January.

The roadmap is written for the executive team and the programme board. It shows what the combined business can do at the end of each tranche, what must be true before the next tranche starts, and what temporary architecture the plan creates and removes. The migration plan holds the engineering detail of each cutover.

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

The baseline was harvested into the repository in the first six weeks after Day 1: Vantmoor's applications, interfaces and hosting, with Quillmere's twelve mandatory application attributes and a link from each application to the capability map [2]. Every Vantmoor application had a named business owner by then.

<a id="tbl-baselines"></a>**Table 1.** The two baselines

| Layer | Quillmere | Vantmoor |
| :--- | :--- | :--- |
| Business | About 180 stores, web shop, app, call centre, marketplace | 40 stores, webshop, small wholesale unit [1] |
| Data | One PIM; customer identity service; stock data product | About 38,000 product items, about 11,000 duplicating Quillmere items [2] |
| Application | About 150 applications | 46 applications, including an ERP out of support and a webshop on an end-of-life platform [3] |
| Technology | Owned data centre, colocated secondary site, Azure landing zone | Colocation hall, its own Azure landing zone, webshop hosted by its platform partner on Google Cloud [1] |
| Organization | Four domains, plan-build-run moving to products | About 60 technology staff in a functional team |

Day 1 added four connections and changed nothing else: network connectivity with security controls, identity federation, a consolidated financial reporting feed and Vantmoor's important business services on the resilience map [3].

<a id="sec-target_architecture"></a>

# Target Architecture

The target is Quillmere's own three-year target, extended to cover Vantmoor [2]. For each capability it states whether Vantmoor adopts Quillmere's solution, Quillmere keeps Vantmoor's, or both move to something new.

<a id="tbl-target-answers"></a>**Table 2.** Target per capability area

| Capability area | Answer | Target solution |
| :--- | :--- | :--- |
| Order capture and orchestration | Adopt | Quillmere's checkout and order orchestration |
| Product information | Adopt | Quillmere's PIM, with local assortment views |
| Customer management | Adopt | Quillmere's customer identity service |
| Store sales and payment | Adopt | Quillmere's standard store profile |
| Finance and accounting | Adopt | Quillmere's ERP and chart of accounts, until its own replacement |
| Replenishment and distribution | Adopt | Quillmere's supply chain applications |
| Supplier collaboration | Keep | Vantmoor's supplier portal, for both businesses |
| Workforce identity and HR | Adopt | One directory and one HR system |

Most capabilities adopt Quillmere's solution; the supplier collaboration portal is kept because it is better [2]. No capability introduces a new solution: building a combined target from scratch would have delayed integration by a year [2].

<a id="sec-gap_analysis"></a>

# Gap Analysis

Gap matrices per layer, written by the domain architects, produced 74 consolidated gaps [2]. The table shows their distribution by tranche and the largest gaps in each.

<a id="tbl-gaps"></a>**Table 3.** Consolidated gaps by tranche

| Tranche | Gaps | Largest gaps |
| :--- | :--- | :--- |
| 1 Stable Day 1 | 31 | One workforce identity; common chart of accounts; resilience mapping; harmonized standards |
| 2 Shared commerce | 27 | Customer account migration; product consolidation; order flow onto orchestration; payments; webshop retirement |
| 3 Consolidated operations | 16 | Stores onto the standard profile; one ledger; replenishment; acquired ERP retirement; colocation exit |

The split by tranche is illustrative [1]. Gaps include eliminations as well as additions: the Vantmoor webshop, ERP, directory forest, colocation hall and every temporary bridge are gaps to close. The order management segment alone held 22 gaps, of which 4 were deferred, in 5 work packages [2].

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

Three transition architectures are mapped one-to-one to the programme's tranches [2]. Each is stable, operable and valuable on its own: if the programme stopped at a tranche end, the combined business would keep what it had gained.

<a id="tbl-plateaus"></a>**Table 4.** Transition plateaus

| Plateau | Ends | What the business can do | Measure at exit |
| :--- | :--- | :--- | :--- |
| T1 Stable Day 1 | April 2025 | Report one set of accounts; every employee signs in with a group identity; acquired services inside their tolerances | One consolidated monthly report; every Vantmoor application with an owner |
| T2 Shared commerce | January 2026 | Sell both businesses' products on one checkout from one catalogue | Vantmoor webshop switched off with its infrastructure removed |
| T3 Consolidated operations | October 2026 | Run all stores, finance and replenishment on one set of platforms | Vantmoor ERP switched off; bridges down to one |

The tranches run from month 0 to 6, 6 to 15 and 15 to 24 [2]; the calendar dates are illustrative [1].

<a id="sec-plateau-t1"></a>

## T1 Stable Day 1

Both businesses trade as before. They share a network with security controls, a federated identity, a consolidated financial report and one resilience map. Vantmoor's documentation has been triaged, its applications are in the repository, and its systems that cannot meet the harmonized standards hold dated exceptions [4].

<a id="sec-plateau-t2"></a>

## T2 Shared Commerce

There is one product catalogue in the PIM, Vantmoor's customers order on Quillmere's checkout, and Vantmoor's webshop is retired [2]. Product data comes first: about 38,000 acquired items, about 11,000 of them duplicates, are consolidated into the PIM before any commerce migration [3].

Customer accounts move through a matching and consent process, shown in [Figure 1](#fig-account-migration). An account whose email address is already used by a Quillmere account is never merged on the email alone.

<a id="fig-account-migration"></a>

![The migration job extracts each Vantmoor account; the matching service checks whether the email address is already used. If not, the customer identity service creates a group account. If it is, the matching service compares name and postcode: if they do not match, the identity service keeps the accounts separate with a new sign-in; if they match, the customer is asked to link the accounts and the identity service links them only if the customer agrees within 30 days, otherwise it keeps them separate.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Customer account migration with matching and consent

The customer has 30 days to answer, and no answer counts as no. The matching rules and the 30-day window are illustrative [1].

<a id="sec-plateau-t3"></a>

## T3 Consolidated Operations

All 40 Vantmoor stores run the standard store profile, finance runs on one ledger, replenishment runs on Quillmere's supply chain applications, and the Vantmoor ERP is retired [2]. Stores move in waves of 8, none in the peak freeze [2].

<a id="sec-work_packages"></a>

# Work Packages

The 74 gaps are grouped into 19 work packages [2]. Each package includes the decommissioning and the data migration its gaps need. The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each is active.

<a id="tbl-roadmap-packages"></a>**Table 5.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Network connectivity with security controls | T1 Stable Day 1 | 2024 Q4 | 2024 Q4 | — | Infrastructure architect |
| WP-02 — Group identity for every employee through federation | T1 Stable Day 1 | 2024 Q4 | 2025 Q2 | — | Identity team |
| WP-03 — Consolidated reporting and common chart of accounts | T1 Stable Day 1 | 2024 Q4 | 2025 Q2 | — | Finance systems |
| WP-04 — Acquired important services on the resilience map | T1 Stable Day 1 | 2024 Q4 | 2025 Q1 | WP-01 | Chief risk officer |
| WP-05 — Baseline harvest and documentation triage | T1 Stable Day 1 | 2024 Q4 | 2025 Q1 | — | Chief architect |
| WP-06 — Harmonized standards and exception register | T1 Stable Day 1 | 2025 Q1 | 2025 Q1 | WP-05 | Integration design authority |
| WP-07 — Product data consolidated into the PIM | T2 Shared commerce | 2025 Q2 | 2025 Q3 | WP-02, WP-03 | Merchandising data owner |
| WP-11 — Supplier portal relocated and connected | T2 Shared commerce | 2025 Q2 | 2025 Q4 | WP-02, WP-06 | Supply chain domain |
| WP-08 — Customer accounts migrated with matching and consent | T2 Shared commerce | 2025 Q3 | 2025 Q4 | WP-02 | Commerce domain |
| WP-09 — Vantmoor orders on order orchestration | T2 Shared commerce | 2025 Q3 | 2025 Q4 | WP-07 | Order team |
| WP-10 — Payments on the group's payment provider | T2 Shared commerce | 2025 Q3 | 2025 Q4 | WP-03 | Payments team |
| WP-12 — Vantmoor webshop retired | T2 Shared commerce | 2026 Q1 | 2026 Q1 | WP-08, WP-09, WP-10 | Commerce domain |
| WP-13 — Stores on the standard profile in waves of 8 | T3 Consolidated operations | 2026 Q1 | 2026 Q3 | WP-07, WP-10 | Store systems |
| WP-14 — Finance on one ledger | T3 Consolidated operations | 2026 Q1 | 2026 Q3 | WP-03 | Finance systems |
| WP-15 — Replenishment on the group's supply chain | T3 Consolidated operations | 2026 Q1 | 2026 Q3 | WP-07, WP-11 | Supply chain domain |
| WP-16 — One HR system and one directory | T3 Consolidated operations | 2026 Q1 | 2026 Q2 | WP-02 | People systems |
| WP-17 — Vantmoor ERP retired | T3 Consolidated operations | 2026 Q4 | 2026 Q4 | WP-13, WP-14, WP-15, WP-16 | Integration programme director |
| WP-18 — Colocation hall exited | T3 Consolidated operations | 2026 Q4 | 2026 Q4 | WP-17 | Infrastructure architect |
| WP-19 — Temporary bridges removed | T3 Consolidated operations | 2026 Q4 | 2026 Q4 | WP-17 | Chief architect |

<a id="tbl-roadmap-timeline"></a>**Table 6.** Transition timeline

| ID | 2024 Q4 | 2025 Q1 | 2025 Q2 | 2025 Q3 | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 | 2026 Q4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| WP-01 | ■ |  |  |  |  |  |  |  |  |
| WP-02 | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-03 | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-04 | ■ | ■ |  |  |  |  |  |  |  |
| WP-05 | ■ | ■ |  |  |  |  |  |  |  |
| WP-06 |  | ■ |  |  |  |  |  |  |  |
| WP-07 |  |  | ■ | ■ |  |  |  |  |  |
| WP-11 |  |  | ■ | ■ | ■ |  |  |  |  |
| WP-08 |  |  |  | ■ | ■ |  |  |  |  |
| WP-09 |  |  |  | ■ | ■ |  |  |  |  |
| WP-10 |  |  |  | ■ | ■ |  |  |  |  |
| WP-12 |  |  |  |  |  | ■ |  |  |  |
| WP-13 |  |  |  |  |  | ■ | ■ | ■ |  |
| WP-14 |  |  |  |  |  | ■ | ■ | ■ |  |
| WP-15 |  |  |  |  |  | ■ | ■ | ■ |  |
| WP-16 |  |  |  |  |  | ■ | ■ |  |  |
| WP-17 |  |  |  |  |  |  |  |  | ■ |
| WP-18 |  |  |  |  |  |  |  |  | ■ |
| WP-19 |  |  |  |  |  |  |  |  | ■ |

The names, owners and quarters are illustrative [1].

<a id="sec-critical-path"></a>

## Critical path

Dependency analysis put identity and finance consolidation on the critical path, because almost every other package needs a single directory and a common chart of accounts [2]. Product data consolidation precedes the commerce migration, which precedes the retirement of the acquired webshop [2]. In the plan, the path runs WP-02 and WP-03, then WP-07, then WP-08 and WP-09, then WP-12; in tranche 3 it runs through the store waves (WP-13) to the ERP's retirement (WP-17).

<a id="sec-temporary_architecture"></a>

# Temporary Architecture

Every bridge the plan builds between the two estates is recorded in the repository with an owner and a removal date. Temporary architecture peaks at nine bridges, during the peak freeze of 2025, and falls to one at the end of tranche 3 [2].

<a id="tbl-bridges"></a>**Table 7.** Temporary bridges and their removal

| Bridge | Purpose | Built | Removed | Owner |
| :--- | :--- | :--- | :--- | :--- |
| BR-1 Identity federation | Vantmoor staff reach group applications | Day 1 | June 2026, with the directory forest | Identity team |
| BR-2 Reporting feed | Vantmoor ledger into the consolidated report | Day 1 | September 2026, with one ledger | Finance systems |
| BR-3 Network interconnect | Colocation hall to group network | Day 1 | October 2026, with the hall | Infrastructure architect |
| BR-4 Product feed | PIM items to the Vantmoor ERP | June 2025 | October 2026, with the ERP | Merchandising data owner |
| BR-5 Stock feed | Vantmoor ERP stock to the stock data product | June 2025 | October 2026, with the ERP | Supply chain domain |
| BR-6 Supplier orders to Vantmoor | Portal to the Vantmoor ERP | June 2025 | October 2026, with the ERP | Supply chain domain |
| BR-7 Supplier orders to Quillmere | Portal to Quillmere's ERP | June 2025 | With Quillmere's ERP replacement | Supply chain domain |
| BR-8 Order bridge | Orchestration to the Vantmoor ERP for its stores' fulfilment | November 2025 | October 2026, with the ERP | Order team |
| BR-9 Sign-in redirect | Old webshop links to the checkout | November 2025 | January 2026, with the webshop | Commerce domain |

The list and the dates are illustrative [1]. BR-7 is the one bridge left: the portal's link to Quillmere's ERP is removed when that ERP is replaced, and it is reported on the exception register until then.

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-dependencies"></a>**Table 8.** Dependencies between work packages

| Dependency | Needed by | Owner | If late |
| :--- | :--- | :--- | :--- |
| Common chart of accounts | WP-07, WP-10, WP-14 | Chief financial officer | Product and payment work waits; tranche 2 moves |
| Group identity for every employee | WP-07, WP-08, WP-11, WP-16 | Identity team | Almost all of tranche 2 waits |
| Clean product data in the PIM | WP-09, WP-13, WP-15 | Merchandising data owner | Commerce migration waits; no partial catalogue goes live |
| Peak freeze calendar | WP-08, WP-12, WP-13 | Programme director | A cutover moves past the freeze, never into it |

<a id="tbl-roadmap-risks"></a>**Table 9.** Risks to the roadmap

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Customer accounts collide | One customer sees another's order history | Rehearse the migration twice; matching and consent; rollback re-tested before each rehearsal |
| A store wave fails | A store cannot sell | Offline point-of-sale on the old profile kept for the wave's two weeks |
| Bridges outlive the plan | Cost and fragility after the programme | Removal date per bridge, reviewed at every tranche end |
| Vantmoor staff leave | Baseline knowledge lost | Acquired architects join the domain councils from month 3 |

<a id="sec-governance"></a>

# Governance

One roadmap with three views (executive, portfolio, delivery) is published from the repository and reviewed at every tranche end and quarterly portfolio meeting [2]. The integration design authority decides on gaps, exceptions and migration designs weekly; the programme board accepts each tranche end against the Statement of Architecture Work.

A tranche whose measure is not met stays open: the roadmap moves its dates instead of starting the next tranche early. The 41 exceptions opened for Vantmoor systems are each tied to the tranche in which the system is retired, and are reported with the roadmap [4].

<a id="sec-references"></a>

# References

- Enterprise Architecture Handbook, Appendix A.4 [3] and Sections 6.6 [4] and 16.7 [2].

# References

1. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Integration roadmap*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.4: Integrating an acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-cases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.6: Harmonizing after the acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
