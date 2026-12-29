---
title: "Statement of Architecture Work: Vantmoor Integration"
subtitle: "The architecture work that takes two retailers to one in 24 months"
doc_type: "arch-contract"
kind: "statement-of-work"
initiative: "Vantmoor integration programme"
parties:
  - "Integration programme board"
  - "Enterprise architecture team"
  - "Vantmoor Stores"
version: "1.0.0"
status: "signed"
signatories:
  - name: "Chief operating officer"
    role: "Senior responsible owner"
    date: "2024-11-15"
  - name: "Integration programme director"
    role: "Programme director"
    date: "2024-11-15"
  - name: "Chief architect"
    role: "Lead architect"
    date: "2024-11-14"
  - name: "Managing director, Vantmoor Stores"
    role: "Acquired business"
    date: "2024-11-15"
language: "en"
date: "2024-11-15"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Integration programme director"
    - "Finance director"
    - "Chief risk officer"
  approvers:
    - "Chief operating officer"
  history:
    - version: "0.1.0"
      date: "2024-07-19"
      author: "Chief architect"
      changes: "Draft from the due diligence findings, for the deal's integration budget"
    - version: "0.9.0"
      date: "2024-10-25"
      author: "Chief architect"
      changes: "Day 1 scope fixed; tranches and calendar; acceptance criteria per tranche"
    - version: "1.0.0"
      date: "2024-11-15"
      author: "Chief architect"
      changes: "Signed at the first programme board after Day 1"
---

# Request and Background {#sec-request_and_background}

Quillmere Retail Group completed the acquisition of Vantmoor Stores, a regional competitor with about 40 stores, a webshop and a small wholesale unit, on 1 November 2024 [@acq-assumptions]. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons [@acq-handbook-16-7]. The integration budget was fixed at the deal, and the synergy targets were agreed with the board [@acq-handbook-16-7].

Architecture due diligence assessed Vantmoor's applications, licences, security posture and dependence on the seller's services. It found an ERP out of vendor support, a webshop on an end-of-life platform and a supplier collaboration portal that is better than Quillmere's own [@acq-handbook-a4]. Those findings set the integration budget, and they set this statement's scope.

The chief operating officer, as senior responsible owner, requests architecture work that answers three questions for the programme board:

1. What does the combined business look like at the end, capability by capability?
2. In what order do the two businesses come together, and what is stable at each step?
3. How does the board know that a step is done and the next can start?

This statement is the agreement between the programme board, the enterprise architecture team and Vantmoor's management on that work. It follows the Statement of Architecture Work of the TOGAF Standard: request, scope, vision, roles, approach, plan, acceptance and approvals.

<!-- standards -->

# Scope {#sec-scope}

| Dimension | In scope | Out of scope |
| :--- | :--- | :--- |
| Business | Commerce, finance, stores, supply chain and people processes of Vantmoor; their Quillmere counterparts as far as the integration changes them | The wholesale unit's future; brand and marketing decisions |
| Organization | Vantmoor's 40 stores, head office and about 60 technology staff [@acq-assumptions] | Quillmere's own reorganization, except where Vantmoor teams join it |
| Applications | Vantmoor's 46 applications and every interface between them [@acq-assumptions] | Replacement of Quillmere's ERP, which has its own programme |
| Data | Customers, products, suppliers, employees and the open financial year | Archive retention beyond legal holds, which legal owns |
| Technology | Vantmoor's colocation hall, its Azure landing zone, the webshop's hosting on Google Cloud, store networks and devices | Exit of Quillmere's owned data centre |
| Time | Day 1 (1 November 2024) to the end of tranche 3 (October 2026) [@acq-assumptions] | The carve-out of any business after integration |

The architecture work is done at three levels of detail: the enterprise as a whole for the target and the roadmap, each domain for its gaps and work packages, and each migration for its cutover and rollback [@acq-handbook-16-6].

## Constraints {#sec-constraints}

- The integration budget is EUR 34 million over 24 months, of which about EUR 1.9 million is architecture work [@acq-assumptions].
- No customer-facing change during the peak freeze, from mid-November to early January [@acq-handbook-16-7].
- NIS2 continuity duties (Article 21), for which the board set an impact tolerance per important business service, cover both businesses from Day 1 [@acq-handbook-16-7].
- Day 1 changes are the minimum: network connectivity with security controls, identity federation, consolidated financial reporting and the acquired important services on the resilience map [@acq-handbook-a4].

# Architecture Vision Reference {#sec-architecture_vision_reference}

The target is Quillmere's own three-year target architecture, extended to cover Vantmoor [@acq-handbook-16-7]. No separate vision is written: the guiding choices of Quillmere's strategy apply to the combined business, and the stock visibility case's architecture vision is the reference for commerce and stock.

The integration strategy is best-of-breed: absorb commerce, finance and stores; keep the supplier portal [@acq-handbook-a4]. For each capability the target states one of three answers.

| Answer | Meaning | Examples |
| :--- | :--- | :--- |
| Adopt | Vantmoor moves to Quillmere's solution | Checkout, order orchestration, PIM, point-of-sale, finance |
| Keep | Quillmere adopts Vantmoor's solution | Supplier collaboration portal |
| Introduce | A new solution for both | None planned; any proposal goes to the design authority |

: The three answers per capability {#tbl-target-answers}

The operating model of the acquired business moves from diversification to coordination: shared customers, products and supply chain, with local assortment decisions kept [@acq-handbook-a4].

# Roles and Responsibilities {#sec-roles_and_responsibilities}

| Role | Holder | Responsibility in this work |
| :--- | :--- | :--- |
| Senior responsible owner | Chief operating officer | Accepts the target, the roadmap and each tranche end |
| Programme director | Integration programme director | Owns tranches, budget and delivery; requests architecture decisions |
| Lead architect | Chief architect | Leads the work; chairs the integration design authority |
| Domain architects | Commerce, merchandising, supply chain | Write the gap matrices and work packages of their domain |
| Data architect | Enterprise architecture team | Customer, product and supplier data consolidation rules |
| Infrastructure architect | Enterprise architecture team | Network, identity, hosting and the migration plan's technology views |
| Acquired architects | Two Vantmoor architects, from month 3 | Baseline knowledge; join the domain councils |
| Business owners | One per Vantmoor application | Attest the baseline; sign the decommissioning of their application |
| Chief risk officer | Risk | Accepts the acquired important services on the resilience map |

: Roles in the architecture work {#tbl-roles}

The allocation of the architecture team is illustrative: the chief architect and three domain architects at half time, one data architect and one infrastructure architect full time [@acq-assumptions]. Every Vantmoor application has a named business owner within six weeks of Day 1 [@acq-handbook-16-7].

# Approach {#sec-approach}

The work follows the handbook's six steps, which are the TOGAF migration planning phases applied to an acquisition [@acq-handbook-16-7].

1. **Baseline.** Harvest Vantmoor's applications, interfaces and hosting into the repository, with Quillmere's twelve mandatory application attributes, and link each application to the capability map.
2. **Target.** State adopt, keep or introduce for each capability.
3. **Gaps.** Write gap matrices per layer (business, data, application, technology, organization) and consolidate them, with owners and explicit deferrals.
4. **Work packages and dependencies.** Group the gaps into work packages that include decommissioning and data migration, and draw one dependency map.
5. **Transitions.** Define three transition architectures, mapped one-to-one to the programme's tranches.
6. **Roadmap.** Publish one roadmap with views for executives, the portfolio and delivery, reviewed at every tranche end and quarterly portfolio meeting.

Vantmoor's 412 legacy documents are triaged within ten weeks: converted when they describe something that stays, referenced when they are evidence, archived otherwise [@acq-handbook-a4]. The harmonized principles and standards apply to every design from tranche 1; conflicting Vantmoor technologies are contained with retirement dates tied to tranches, and each Vantmoor system that cannot comply holds a dated exception [@acq-handbook-6-6].

The integration design authority meets weekly and decides on gaps, exceptions and migration designs; the domain councils prepare its decisions. Anything that changes the target, the tranches or the budget goes to the programme board [@acq-handbook-19-3].

# Plan and Deliverables {#sec-plan_and_deliverables}

| Deliverable | Content | Due | Accepted by |
| :--- | :--- | :--- | :--- |
| DEL-01 Day 1 architecture | Network, identity federation, reporting feed, resilience map | 1 November 2024 | Chief risk officer, programme director |
| DEL-02 Baseline in the repository | 46 applications, their interfaces and hosting; business owners named | 13 December 2024 | Domain councils |
| DEL-03 Documentation triage | 412 documents converted, referenced or archived | 10 January 2025 | Chief architect |
| DEL-04 Target and gap analysis | Answer per capability; consolidated gaps with owners | 14 February 2025 | Integration design authority |
| DEL-05 Architecture roadmap | Work packages, dependencies, three transition architectures | 28 February 2025 | Programme board |
| DEL-06 Migration plan | Strategy per workload, waves, cutovers, rollbacks | 28 March 2025, then per tranche | Programme director |
| DEL-07 Exception register | Vantmoor exceptions, each tied to a tranche | 28 February 2025, then monthly | Integration design authority |
| DEL-08 Tranche end reviews | Architecture conformance at the end of each tranche | April 2025, January 2026, October 2026 | Programme board |

: Deliverables and due dates {#tbl-deliverables}

The dates are illustrative [@acq-assumptions]. Each deliverable is a view of the repository, not a separate file to maintain; the roadmap and the migration plan are published from it.

# Acceptance Criteria {#sec-acceptance_criteria}

The work is accepted deliverable by deliverable, and each tranche end is accepted against the state it promised.

| Tranche end | The board accepts it when |
| :--- | :--- |
| 1 Stable Day 1 (April 2025) | Every Vantmoor employee signs in with a group identity; one consolidated financial report each month; every Vantmoor important business service mapped and within its tolerance; every Vantmoor application in the repository with an owner |
| 2 Shared commerce (January 2026) | One product catalogue in the PIM; Vantmoor customers ordering on Quillmere's checkout; the Vantmoor webshop switched off with its infrastructure removed; no customer able to see another customer's data |
| 3 Consolidated operations (October 2026) | All 40 stores on the standard store profile; the Vantmoor ERP switched off; bridges down to one, with an owner and a removal date; exceptions closed or re-dated with owners |

: Acceptance at each tranche end {#tbl-acceptance}

The tranches and their contents follow the handbook [@acq-handbook-16-7]. A tranche whose state is not reached stays open; the next tranche does not start early to keep the calendar.

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Identity or finance consolidation late | Almost every other package waits | Both on the critical path; weekly review by the design authority [@acq-handbook-16-7] |
| Duplicate product items | Wrong prices and stock on the shared catalogue | Product data consolidated in the PIM before any commerce migration [@acq-handbook-10-8] |
| Customer accounts that collide | One customer sees another's data | Rehearsal on a full copy that counts collisions before a cutover date is confirmed; rehearsed rollback |
| Migration in the peak freeze | Lost peak sales | No customer-facing change from mid-November to early January |
| Temporary bridges become permanent | Cost and fragility that outlive the programme | Every bridge in the repository with an owner and a removal date |
| Vantmoor staff leave | Baseline knowledge lost | Acquired architects join the domain councils from month 3 |
| Resilience gap in the acquired services | Regulatory finding | Acquired important services mapped on Day 1 [@acq-handbook-15-7] |

: Risks to the architecture work {#tbl-risks}

# Approvals {#sec-approvals}

This statement was signed at the first programme board after Day 1. Changes to the scope, the tranches or the acceptance criteria are made by a new version signed by the same parties.

<!-- contract-signatures -->

# Related Documents {#sec-references}

- *Architecture Vision: Unified Commerce*, in the stock visibility case: the target this work extends to Vantmoor.
- Due diligence report on Vantmoor's technology, June 2024: held by the integration programme director [@acq-assumptions].
