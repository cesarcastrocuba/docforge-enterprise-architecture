# Statement of Architecture Work: Vantmoor Integration

*The architecture work that takes two retailers to one in 24 months*

2024-11-15
<a id="sec-request_and_background"></a>

# Request and Background

Quillmere Retail Group completed the acquisition of Vantmoor Stores, a regional competitor with about 40 stores, a webshop and a small wholesale unit, on 1 November 2024 [1]. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons [2]. The integration budget was fixed at the deal, and the synergy targets were agreed with the board [2].

Architecture due diligence assessed Vantmoor's applications, licences, security posture and dependence on the seller's services. It found an ERP out of vendor support, a webshop on an end-of-life platform and a supplier collaboration portal that is better than Quillmere's own [3]. Those findings set the integration budget, and they set this statement's scope.

The chief operating officer, as senior responsible owner, requests architecture work that answers three questions for the programme board:

1. What does the combined business look like at the end, capability by capability?
2. In what order do the two businesses come together, and what is stable at each step?
3. How does the board know that a step is done and the next can start?

This statement is the agreement between the programme board, the enterprise architecture team and Vantmoor's management on that work. It follows the Statement of Architecture Work of the TOGAF Standard: request, scope, vision, roles, approach, plan, acceptance and approvals.

This document follows [TOGAF Standard, 10th Edition, architecture governance](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope"></a>

# Scope

| Dimension | In scope | Out of scope |
| :--- | :--- | :--- |
| Business | Commerce, finance, stores, supply chain and people processes of Vantmoor; their Quillmere counterparts as far as the integration changes them | The wholesale unit's future; brand and marketing decisions |
| Organization | Vantmoor's 40 stores, head office and about 60 technology staff [1] | Quillmere's own reorganization, except where Vantmoor teams join it |
| Applications | Vantmoor's 46 applications and every interface between them [1] | Replacement of Quillmere's ERP, which has its own programme |
| Data | Customers, products, suppliers, employees and the open financial year | Archive retention beyond legal holds, which legal owns |
| Technology | Vantmoor's colocation hall, its Azure landing zone, the webshop's hosting on Google Cloud, store networks and devices | Exit of Quillmere's owned data centre |
| Time | Day 1 (1 November 2024) to the end of tranche 3 (October 2026) [1] | The carve-out of any business after integration |

The architecture work is done at three levels of detail: the enterprise as a whole for the target and the roadmap, each domain for its gaps and work packages, and each migration for its cutover and rollback [4].

<a id="sec-constraints"></a>

## Constraints

- The integration budget is EUR 34 million over 24 months, of which about EUR 1.9 million is architecture work [1].
- No customer-facing change during the peak freeze, from mid-November to early January [2].
- NIS2 continuity duties (Article 21), for which the board set an impact tolerance per important business service, cover both businesses from Day 1 [2].
- Day 1 changes are the minimum: network connectivity with security controls, identity federation, consolidated financial reporting and the acquired important services on the resilience map [3].

<a id="sec-architecture_vision_reference"></a>

# Architecture Vision Reference

The target is Quillmere's own three-year target architecture, extended to cover Vantmoor [2]. No separate vision is written: the guiding choices of Quillmere's strategy apply to the combined business, and the stock visibility case's architecture vision is the reference for commerce and stock.

The integration strategy is best-of-breed: absorb commerce, finance and stores; keep the supplier portal [3]. For each capability the target states one of three answers.

<a id="tbl-target-answers"></a>**Table 2.** The three answers per capability

| Answer | Meaning | Examples |
| :--- | :--- | :--- |
| Adopt | Vantmoor moves to Quillmere's solution | Checkout, order orchestration, PIM, point-of-sale, finance |
| Keep | Quillmere adopts Vantmoor's solution | Supplier collaboration portal |
| Introduce | A new solution for both | None planned; any proposal goes to the design authority |

The operating model of the acquired business moves from diversification to coordination: shared customers, products and supply chain, with local assortment decisions kept [3].

<a id="sec-roles_and_responsibilities"></a>

# Roles and Responsibilities

<a id="tbl-roles"></a>**Table 3.** Roles in the architecture work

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

The allocation of the architecture team is illustrative: the chief architect and three domain architects at half time, one data architect and one infrastructure architect full time [1]. Every Vantmoor application has a named business owner within six weeks of Day 1 [2].

<a id="sec-approach"></a>

# Approach

The work follows the handbook's six steps, which are the TOGAF migration planning phases applied to an acquisition [2].

1. **Baseline.** Harvest Vantmoor's applications, interfaces and hosting into the repository, with Quillmere's twelve mandatory application attributes, and link each application to the capability map.
2. **Target.** State adopt, keep or introduce for each capability.
3. **Gaps.** Write gap matrices per layer (business, data, application, technology, organization) and consolidate them, with owners and explicit deferrals.
4. **Work packages and dependencies.** Group the gaps into work packages that include decommissioning and data migration, and draw one dependency map.
5. **Transitions.** Define three transition architectures, mapped one-to-one to the programme's tranches.
6. **Roadmap.** Publish one roadmap with views for executives, the portfolio and delivery, reviewed at every tranche end and quarterly portfolio meeting.

Vantmoor's 412 legacy documents are triaged within ten weeks: converted when they describe something that stays, referenced when they are evidence, archived otherwise [3]. The harmonized principles and standards apply to every design from tranche 1; conflicting Vantmoor technologies are contained with retirement dates tied to tranches, and each Vantmoor system that cannot comply holds a dated exception [5].

The integration design authority meets weekly and decides on gaps, exceptions and migration designs; the domain councils prepare its decisions. Anything that changes the target, the tranches or the budget goes to the programme board [6].

<a id="sec-plan_and_deliverables"></a>

# Plan and Deliverables

<a id="tbl-deliverables"></a>**Table 4.** Deliverables and due dates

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

The dates are illustrative [1]. Each deliverable is a view of the repository, not a separate file to maintain; the roadmap and the migration plan are published from it.

<a id="sec-acceptance_criteria"></a>

# Acceptance Criteria

The work is accepted deliverable by deliverable, and each tranche end is accepted against the state it promised.

<a id="tbl-acceptance"></a>**Table 5.** Acceptance at each tranche end

| Tranche end | The board accepts it when |
| :--- | :--- |
| 1 Stable Day 1 (April 2025) | Every Vantmoor employee signs in with a group identity; one consolidated financial report each month; every Vantmoor important business service mapped and within its tolerance; every Vantmoor application in the repository with an owner |
| 2 Shared commerce (January 2026) | One product catalogue in the PIM; Vantmoor customers ordering on Quillmere's checkout; the Vantmoor webshop switched off with its infrastructure removed; no customer able to see another customer's data |
| 3 Consolidated operations (October 2026) | All 40 stores on the standard store profile; the Vantmoor ERP switched off; bridges down to one, with an owner and a removal date; exceptions closed or re-dated with owners |

The tranches and their contents follow the handbook [2]. A tranche whose state is not reached stays open; the next tranche does not start early to keep the calendar.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 6.** Risks to the architecture work

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Identity or finance consolidation late | Almost every other package waits | Both on the critical path; weekly review by the design authority [2] |
| Duplicate product items | Wrong prices and stock on the shared catalogue | Product data consolidated in the PIM before any commerce migration [7] |
| Customer accounts that collide | One customer sees another's data | Rehearsal on a full copy that counts collisions before a cutover date is confirmed; rehearsed rollback |
| Migration in the peak freeze | Lost peak sales | No customer-facing change from mid-November to early January |
| Temporary bridges become permanent | Cost and fragility that outlive the programme | Every bridge in the repository with an owner and a removal date |
| Vantmoor staff leave | Baseline knowledge lost | Acquired architects join the domain councils from month 3 |
| Resilience gap in the acquired services | Regulatory finding | Acquired important services mapped on Day 1 [8] |

<a id="sec-approvals"></a>

# Approvals

This statement was signed at the first programme board after Day 1. Changes to the scope, the tranches or the acceptance criteria are made by a new version signed by the same parties.

<a id="tbl-contract-signatures"></a>**Table 7.** Architecture contract signatories and approvals

| Signatory | Role / Organization | Date Signed | Status |
| :--- | :--- | :---: | :---: |
| Chief operating officer | Senior responsible owner | 2024-11-15 | Signed |
| Integration programme director | Programme director | 2024-11-15 | Signed |
| Chief architect | Lead architect | 2024-11-14 | Signed |
| Managing director, Vantmoor Stores | Acquired business | 2024-11-15 | Signed |

<a id="sec-references"></a>

# Related Documents

- *Architecture Vision: Unified Commerce*, in the stock visibility case: the target this work extends to Vantmoor.
- Due diligence report on Vantmoor's technology, June 2024: held by the integration programme director [1].

# References

1. DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Roadmap for Integrating the Acquired Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.4: Integrating an Acquisition End to End*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.6: Migration Planning*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.6: Harmonizing Principles and Standards After the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.3: Mergers, Acquisitions and Divestitures*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 15.7: Operational Resilience for Important Business Services*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
