---
title: "Architecture Roadmap: Vantmoor Integration"
subtitle: "Two retailers to one in three tranches and 24 months"
doc_type: "roadmap"
baseline: "Two retailers with separate commerce, ERP, stores and identity, joined only by Day 1 connections"
target: "One retailer on Quillmere's commerce, finance and store platforms, with Vantmoor's supplier portal kept"
horizon: "2024-Q4 to 2026-Q4"
language: "en"
date: "2025-09-26"
diagram_style: "outline"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Integration programme director"
    - "Commerce domain architect"
    - "Supply chain domain architect"
    - "Finance director"
  approvers:
    - "Chief operating officer"
  history:
    - version: "1.0.0"
      date: "2025-02-28"
      author: "Chief architect"
      changes: "Target per capability, 74 consolidated gaps, 19 work packages and three transition architectures"
    - version: "1.1.0"
      date: "2025-05-09"
      author: "Chief architect"
      changes: "Tranche 1 accepted; temporary bridges with removal dates; peak freeze dates for 2025"
    - version: "1.2.0"
      date: "2025-09-26"
      author: "Chief architect"
      changes: "After the first rehearsal of the customer account migration: matching and consent flow added; customer cutover moved four weeks, to 3 November 2025, with a fallback in January; dependency on the first slice of Quillmere's ERP replacement"
---

# Context and Drivers {#sec-context_and_drivers}

Quillmere Retail Group acquired Vantmoor Stores, a regional competitor, and completed the deal on 1 November 2024 [@acq-assumptions]. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons; the integration budget was fixed at the deal, with synergy targets agreed with the board [@acq-handbook-16-7]. Four drivers shape the order of the work:

- **Synergies depend on shared commerce and supply chain**, so Vantmoor cannot stay on its own stack [@acq-handbook-16-7].
- **Vantmoor's ERP and webshop are out of support**, so they must go, and soon [@acq-handbook-a4].
- **The operational resilience regulation applies to both businesses from Day 1** [@acq-handbook-16-7].
- **Peak season is untouchable**: nothing customer-facing changes from mid-November to early January.

The roadmap is written for the executive team and the programme board. It shows what the combined business can do at the end of each tranche, what must be true before the next tranche starts, and what temporary architecture the plan creates and removes. The migration plan holds the engineering detail of each cutover.

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

The baseline was harvested into the repository in the first six weeks after Day 1: Vantmoor's applications, interfaces and hosting, with Quillmere's twelve mandatory application attributes and a link from each application to the capability map [@acq-handbook-16-7]. Every Vantmoor application had a named business owner by then.

| Layer | Quillmere | Vantmoor |
| :--- | :--- | :--- |
| Business | About 180 stores, web shop, app, call centre, marketplace | 40 stores, webshop, small wholesale unit [@acq-assumptions] |
| Data | One PIM; customer identity service; stock data product | About 38,000 product items, about 11,000 duplicating Quillmere items [@acq-handbook-16-7] |
| Application | About 150 applications | 46 applications, including an ERP out of support and a webshop on an end-of-life platform [@acq-handbook-a4] |
| Technology | Owned data centre, colocated secondary site, Azure landing zone | Colocation hall, its own Azure landing zone, webshop hosted by its platform partner on Google Cloud [@acq-assumptions] |
| Organization | Four domains, plan-build-run moving to products | About 60 technology staff in a functional team |

: The two baselines {#tbl-baselines}

Day 1 added four connections and changed nothing else: network connectivity with security controls, identity federation, a consolidated financial reporting feed and Vantmoor's important business services on the resilience map [@acq-handbook-a4].

# Target Architecture {#sec-target_architecture}

The target is Quillmere's own three-year target, extended to cover Vantmoor [@acq-handbook-16-7]. For each capability it states whether Vantmoor adopts Quillmere's solution, Quillmere keeps Vantmoor's, or both move to something new.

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

: Target per capability area {#tbl-target-answers}

Most capabilities adopt Quillmere's solution; the supplier collaboration portal is kept because it is better [@acq-handbook-16-7]. One of these targets moves while the programme runs. The first slice of the replacement of Quillmere's own ERP, planned for September 2026, takes orders and stock out of that ERP. At the end of tranche 3 the checkout and the tills therefore send orders and sales to the group's order and stock platform, which posts both to the ERP. The ERP keeps finance and purchasing.

No capability introduces a new solution: building a combined target from scratch would have delayed integration by a year [@acq-handbook-16-7].

# Gap Analysis {#sec-gap_analysis}

Gap matrices per layer, written by the domain architects, produced 74 consolidated gaps [@acq-handbook-16-7]. The table shows their distribution by tranche and the largest gaps in each.

| Tranche | Gaps | Largest gaps |
| :--- | :--- | :--- |
| 1 Stable Day 1 | 31 | One workforce identity; common chart of accounts; resilience mapping; harmonized standards |
| 2 Shared commerce | 27 | Customer account migration; product consolidation; order flow onto orchestration; payments; webshop retirement |
| 3 Consolidated operations | 16 | Stores onto the standard profile; one ledger; replenishment; acquired ERP retirement; colocation exit |

: Consolidated gaps by tranche {#tbl-gaps}

The split by tranche is illustrative [@acq-assumptions]. Gaps include eliminations as well as additions: the Vantmoor webshop, ERP, directory forest, colocation hall and every temporary bridge are gaps to close. The order management segment alone held 22 gaps, of which 4 were deferred, in 5 work packages [@acq-handbook-16-7].

# Transition Plateaus {#sec-transition_plateaus}

Three transition architectures are mapped one-to-one to the programme's tranches [@acq-handbook-16-7]. Each is stable, operable and valuable on its own: if the programme stopped at a tranche end, the combined business would keep what it had gained.

| Plateau | Ends | What the business can do | Measure at exit |
| :--- | :--- | :--- | :--- |
| T1 Stable Day 1 | April 2025 | Report one set of accounts; every employee signs in with a group identity; acquired services inside their tolerances | One consolidated monthly report; every Vantmoor application with an owner |
| T2 Shared commerce | January 2026 | Sell both businesses' products on one checkout from one catalogue | Vantmoor webshop switched off with its infrastructure removed |
| T3 Consolidated operations | October 2026 | Run all stores, finance and replenishment on one set of platforms | Vantmoor ERP switched off; bridges down to one |

: Transition plateaus {#tbl-plateaus}

The tranches run from month 0 to 6, 6 to 15 and 15 to 24 [@acq-handbook-16-7]; the calendar dates are illustrative [@acq-assumptions]. The fixed budget of EUR 34 million is released tranche by tranche, on acceptance of the one before:

| Item | EUR million | Largest cost |
| :--- | ---: | :--- |
| T1 Stable Day 1 | 6.5 | Network, identity, chart of accounts |
| T2 Shared commerce | 13.0 | Product data, customer and payment migration, exit from the webshop partner |
| T3 Consolidated operations | 11.5 | Tills and training for 40 stores, one ledger, ERP and hall exit |
| Contingency, held by the programme board | 3.0 | — |
| **Total** | **34.0** | |

: Integration budget by tranche (illustrative) {#tbl-budget}

About EUR 6 million of the EUR 15 million a year of synergies come from technology that is switched off [@acq-assumptions]. The webshop's hosting, the unsupported ERP and the hall make up most of it, so a retirement that slips costs the programme about EUR 0.5 million a month.

## T1 Stable Day 1 {#sec-plateau-t1}

Both businesses trade as before. They share a network with security controls, a federated identity, a consolidated financial report and one resilience map. Vantmoor's documentation has been triaged, its applications are in the repository, and its systems that cannot meet the harmonized standards hold dated exceptions [@acq-handbook-6-6].

## T2 Shared Commerce {#sec-plateau-t2}

There is one product catalogue in the PIM, Vantmoor's customers order on Quillmere's checkout, and Vantmoor's webshop is retired [@acq-handbook-16-7]. Product data comes first: about 38,000 acquired items, about 11,000 of them duplicates, are consolidated into the PIM before any commerce migration [@acq-handbook-a4].

Customer accounts move through the matching and consent process of @fig-account-migration. It was added after the first rehearsal, in September 2025, found that 11% of Vantmoor's accounts share an email address with a Quillmere account [@acq-handbook-16-7]. An account whose email address is already used by a Quillmere account is never merged on the email alone.

```diagram
type: swimlane
orientation: landscape
id: fig-account-migration
title: "Customer account migration with matching and consent"
alt: "The migration job extracts each Vantmoor account; the matching service checks whether the email address is already used. If not, the customer identity service creates a group account. If it is, the matching service compares name and postcode: if they do not match, the identity service keeps the accounts separate with a new sign-in; if they match, the customer is asked to link the accounts and the identity service links them only if the customer agrees within 30 days, otherwise it keeps them separate."
lanes:
  - {id: job, label: Migration job}
  - {id: match, label: Matching service}
  - {id: identity, label: Customer identity service}
  - {id: customer, label: Customer}
steps:
  - {id: extract, lane: job, kind: task, label: Extracts an account, at: 0}
  - {id: email, lane: match, kind: decision, label: "Email in use?", at: 0}
  - {id: create, lane: identity, kind: task, label: Creates group account, at: 0}
  - {id: name, lane: match, kind: decision, label: "Name matches?", at: 1}
  - {id: separate, lane: identity, kind: task, label: Keeps separate sign-in, at: 2}
  - {id: ask, lane: customer, kind: task, label: Asked to link accounts, at: 1}
  - {id: agree, lane: customer, kind: decision, label: "Agrees?", at: 2}
  - {id: link, lane: identity, kind: task, label: Links with consent, at: 3}
flows:
  - {from: extract, to: email}
  - {from: email, to: create, label: "no"}
  - {from: email, to: name, label: "yes"}
  - {from: name, to: ask, label: "yes"}
  - {from: name, to: separate, label: "no"}
  - {from: ask, to: agree}
  - {from: agree, to: link, label: "yes"}
  - {from: agree, to: separate, label: "no"}
```

The customer has 30 days to answer, and no answer counts as no. The matching rules and the 30-day window are illustrative [@acq-assumptions].

## T3 Consolidated Operations {#sec-plateau-t3}

All 40 Vantmoor stores run the standard store profile, finance runs on one ledger, replenishment runs on Quillmere's supply chain applications, and the Vantmoor ERP is retired [@acq-handbook-16-7]. Stores move in waves of 8, none in the peak freeze [@acq-handbook-16-7].

# Work Packages {#sec-work_packages}

The 74 gaps are grouped into 19 work packages [@acq-handbook-16-7]. Each package includes the decommissioning and the data migration its gaps need. The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each is active.

<!-- roadmap-plan -->

The names, owners and quarters are illustrative [@acq-assumptions].

## Critical path {#sec-critical-path}

Dependency analysis put identity and finance consolidation on the critical path, because almost every other package needs a single directory and a common chart of accounts [@acq-handbook-16-7]. Product data consolidation precedes the commerce migration, which precedes the retirement of the acquired webshop [@acq-handbook-16-7]. In the plan, the path runs WP-02 and WP-03, then WP-07, then WP-08 and WP-09, then WP-12. Customer accounts wait for the product data because their order history and wish lists refer to products in the PIM. In tranche 3 the path runs through the store waves (WP-13) to the ERP's retirement (WP-17). WP-16 starts with HR in the first quarter of 2026; its last step, the removal of the directory forest, waits for the last store wave, because the old tills sign in to it.

# Temporary Architecture {#sec-temporary_architecture}

Every bridge the plan builds between the two estates is recorded in the repository with an owner and a removal date. Temporary architecture peaks at nine bridges, during the peak freeze of 2025, and falls to one at the end of tranche 3 [@acq-handbook-16-7].

| Bridge | Purpose | Built | Removed | Owner |
| :--- | :--- | :--- | :--- | :--- |
| BR-1 Identity federation | Vantmoor staff reach group applications | Day 1 | September 2026, with the directory forest, after the last store wave | Identity team |
| BR-2 Reporting feed | Vantmoor ledger into the consolidated report; from 1 September 2026, nightly, the sales of the last eight stores into the one ledger | Day 1 | 21 September 2026, after the last store wave | Finance systems |
| BR-3 Network interconnect | Colocation hall to group network | Day 1 | October 2026, with the hall | Infrastructure architect |
| BR-4 Product feed | PIM items to the Vantmoor ERP | June 2025 | October 2026, with the ERP | Merchandising data owner |
| BR-5 Stock feed | Vantmoor ERP stock to the stock data product | June 2025 | October 2026, with the ERP | Supply chain domain |
| BR-6 Supplier orders to Vantmoor | Portal to the Vantmoor ERP | October 2025, when the portal moves | October 2026, with the ERP | Supply chain domain |
| BR-7 Supplier orders to Quillmere | Portal to Quillmere's ERP | October 2025, when the portal moves | With Quillmere's ERP replacement | Supply chain domain |
| BR-8 Order bridge | Orchestration to the Vantmoor ERP for its stores' fulfilment | November 2025 | October 2026, with the ERP | Order team |
| BR-9 Sign-in redirect | Old webshop links to the checkout | November 2025 | January 2026, with the webshop | Commerce domain |

: Temporary bridges and their removal {#tbl-bridges}

The list and the dates are illustrative [@acq-assumptions]. On Day 1 the portal and the Vantmoor ERP are both in Vantmoor's estate, so their link is not a bridge. It becomes one, BR-6, on 11 October 2025, when the portal moves to Quillmere's landing zone. The bridges to the Vantmoor ERP carry nothing after 25 September 2026, four weeks before it is switched off, and are taken down with it. BR-7 is the one bridge left: the portal's link to Quillmere's ERP is removed when that ERP is replaced, and it is reported on the exception register until then.

# Dependencies and Risks {#sec-dependencies_and_risks}

| Dependency | Needed by | Owner | If late |
| :--- | :--- | :--- | :--- |
| Common chart of accounts | WP-07, WP-10, WP-14 | Finance director | Product and payment work waits; tranche 2 moves |
| Group identity for every employee | WP-07, WP-08, WP-11, WP-16 | Identity team | Almost all of tranche 2 waits |
| Clean product data in the PIM | WP-08, WP-09, WP-13, WP-15 | Merchandising data owner | Commerce migration waits; no partial catalogue goes live |
| Order and stock slice of the ERP programme, 26 and 27 September 2026 | Follows WP-13 and WP-14 | Finance director | It goes last in September, after the ledger (1 September) and the fifth store wave (7 to 20 September). If either is late it moves to January 2027, which frees the rest of September for the late step |
| Peak freeze calendar | WP-08, WP-12, WP-13 | Programme director | A cutover moves past the freeze, never into it |

: Dependencies between work packages {#tbl-dependencies}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Customer accounts collide | One customer sees another's order history | Found in the first rehearsal; matching and consent added; no cutover until the second rehearsal, planned for 14 October 2025, links no account without consent. If it fails, the cutover moves to 12 January 2026, on a one-month option in the partner's and the payment provider's contracts |
| Two programmes change Quillmere's ERP in September 2026 | The first joint month-end close cannot be explained | One calendar and one freeze list for both programmes; separate reconciliations for the Vantmoor ledger and the new order postings |
| A store wave fails | A store cannot sell | Offline point-of-sale on the old profile kept for the wave's two weeks |
| Bridges outlive the plan | Cost and fragility after the programme | Removal date per bridge, reviewed at every tranche end |
| Vantmoor staff leave | Baseline knowledge lost | Acquired architects join the domain councils from month 3 |

: Risks to the roadmap {#tbl-roadmap-risks}

# Governance {#sec-governance}

One roadmap with three views (executive, portfolio, delivery) is published from the repository and reviewed at every tranche end and quarterly portfolio meeting [@acq-handbook-16-7]. The integration design authority decides on gaps, exceptions and migration designs weekly; the programme board accepts each tranche end against the Statement of Architecture Work.

A tranche whose measure is not met stays open: the roadmap moves its dates instead of starting the next tranche early. The 41 exceptions opened for Vantmoor systems are each tied to the tranche in which the system is retired, and are reported with the roadmap [@acq-handbook-6-6].

# Related Documents {#sec-references}

- *Statement of Architecture Work*: the acceptance criteria of each tranche end.
- *Gap Analysis*: the building blocks each work package closes.
- *Migration Plan*: strategy, cutover and rollback per workload.
