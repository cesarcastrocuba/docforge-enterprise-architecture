---
title: "Architecture Contract: Finance and Procurement Slice"
subtitle: "Architecture clauses for the system integrator implementing the SaaS ERP"
doc_type: "arch-contract"
kind: "contract"
initiative: "Legacy ERP retirement programme"
parties:
  - "Enterprise architecture board"
  - "Finance and procurement (business sponsor)"
  - "System integrator (implementation partner)"
version: "1.0.0"
status: "signed"
signatories:
  - name: "Finance director"
    role: "Business sponsor"
    date: "2026-10-16"
  - name: "Chief architect"
    role: "Enterprise architecture board"
    date: "2026-10-14"
  - name: "Engagement director, system integrator"
    role: "Implementation partner"
    date: "2026-10-16"
language: "en"
date: "2026-10-16"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Finance systems lead"
    - "Procurement and legal"
    - "Security architecture"
    - "Data architect"
  approvers:
    - "Enterprise architecture board"
  history:
    - version: "0.1.0"
      date: "2026-06-12"
      author: "Chief architect"
      changes: "Architecture requirements for the tender of the finance and procurement slice"
    - version: "0.9.0"
      date: "2026-09-18"
      author: "Chief architect"
      changes: "Agreed with the selected integrator; dispensation for a temporary nightly batch"
    - version: "1.0.0"
      date: "2026-10-16"
      author: "Chief architect"
      changes: "Signed with the implementation contract"
---

# Request and Background {#sec-request_and_background}

Quillmere Retail Group is retiring its legacy ERP in three slices: order and stock are built, merchandise planning moves to a SaaS product, and finance and procurement move to a SaaS ERP [@erp-handbook-19-6]. Finance and procurement are parity capabilities, so the slice adopts the SaaS ERP's standard processes. It goes last, at the start of a financial quarter, after two parallel month-end closes [@erp-handbook-19-6]. The planned cutover is 1 April 2028, after the parallel closes for January and February; the legacy ERP is switched off at the end of May 2028, one month before its support ends [@erp-assumptions].

A system integrator implements the slice under a fixed-scope contract [@erp-assumptions]. Once a contract is signed, the enterprise's leverage over a supplier's architecture falls sharply; architecture requirements not in the contract are, in practice, optional [@erp-handbook-18-3]. This contract is the architecture part of the implementation contract: it names what the integrator's delivery must conform to and how conformance is checked. It is one of the retailer's twelve formal architecture contracts [@erp-handbook-18-3].

<!-- standards -->

# Parties {#sec-parties}

| Party | Represented by | Commits to |
| :--- | :--- | :--- |
| Enterprise architecture board | Chief architect | Reviews at the agreed points within five working days; decides dispensations within two |
| Business sponsor | Finance director | Business decisions on standard processes; data owners sign reconciliations |
| Implementation partner | Engagement director | Delivers in conformance with this contract; reports conformance at each review point |

: Parties and their commitments {#tbl-parties}

# Scope {#sec-scope}

In scope: configuration of the SaaS ERP for general ledger, payables, receivables, fixed assets and procurement, for both company codes, Quillmere and Vantmoor, the acquired retailer whose ledger has been on the legacy ERP since 1 September 2026; the integrations to the order and stock platform, the merchandise planning product, banks, the supplier portal and the data platform; data migration; two parallel month-end closes for both company codes; and hypercare for two closes after go-live.

Out of scope: the SaaS ERP's own platform, operated by its vendor; the payroll system; tax rules, which the tax team owns; and the switch-off of the legacy ERP, which the retailer does.

# Architecture and Principles to Comply With {#sec-architecture_and_principles}

The slice conforms to the programme's target architecture and to the enterprise principles and standards in force at signature [@erp-handbook-18-3].

| Principle or standard | What it means for this slice |
| :--- | :--- |
| Build only where differentiating | No custom extensions of the SaaS ERP's finance processes; any extension needs a dispensation |
| Integration through API products and events | No direct database access to the SaaS ERP or the legacy ERP; integrations use the published finance APIs and events. Orders and store sales arrive through one source, the order and stock platform's posting adapter [@erp-handbook-12-3] |
| Data has an owner | Finance owns the general ledger and the sustainability data product's financial inputs; the retailer owns all data in the SaaS ERP |
| Important business services | Supplier payment is an important business service with a tolerance of 72 hours; its recovery time and recovery point objectives of 24 hours each bind the slice [@erp-assumptions] |
| Security standards | Single sign-on through the workforce directory; segregation of duties enforced in roles |

: Principles and standards that bind the slice {#tbl-principles}

# Deliverables {#sec-deliverables}

| Deliverable | Description | Due |
| :--- | :--- | :--- |
| Solution design | Configuration, integrations, roles and data flows, in the repository's notation | 2027-01-29 |
| Integration specifications | One per interface, against the finance API standard | 2027-03-26 |
| Data migration and reconciliation plan | Open balances, open purchase orders, two years of supplier history [@erp-handbook-19-6] | 2027-04-30 |
| Repository updates | Applications, interfaces and data objects recorded before each review point | At each review point |
| Rehearsal reports | At least three rehearsals on production-sized copies, each with a signed reconciliation report [@erp-handbook-19-6] | Before each parallel close |
| Operational handover | Runbooks, monitoring and support model, accepted by finance systems | Before go-live |

: Deliverables {#tbl-deliverables}

# Conformance Requirements {#sec-conformance_requirements}

| Ref | Requirement | Checked by |
| :--- | :--- | :--- |
| CR-01 | No integration reads or writes a database of the legacy ERP or the SaaS ERP directly | Interface review at each review point |
| CR-02 | Every integration is an API product or event stream registered in the repository | Repository check |
| CR-03 | Supplier payment recovers within 24 hours in a test before go-live, with at most 24 hours of payment data to re-enter | Test witnessed by the risk function |
| CR-04 | All finance data can be exported in documented formats within ten working days of a request | Export test before go-live |
| CR-05 | Two consecutive rehearsals with no unexplained reconciliation breaks before cutover [@erp-handbook-19-6] | Reconciliation reports signed by data owners |
| CR-06 | Roles enforce segregation of duties; no shared accounts | Security review |
| CR-07 | No custom extension of standard finance processes without a dispensation | Configuration review |
| CR-08 | Tax postings of the new mapping equal the legacy ERP's for store sales and every order type, click and collect included | Test cases from the order and stock platform; each parallel close |

: Conformance requirements {#tbl-conformance}

# Measures {#sec-measures}

| Measure | Target | When |
| :--- | :--- | :--- |
| Direct interfaces to the legacy ERP for finance | 0 at go-live | Monthly, on the interface count [@erp-handbook-19-6] |
| Journals posted without manual adjustment | At least 90% after the second close | Each close [@erp-handbook-19-6] |
| Month-end close | 5 working days after the second quarter on the new system | Quarterly [@erp-handbook-19-6] |
| Open dispensations past their expiry | 0 | At each review point |

: Measures {#tbl-measures}

# Governance and Dispensations {#sec-governance_and_dispensations}

Conformance is checked at four review points: solution design, integration build complete, first parallel close, and go-live readiness. The programme design authority runs the checks; the enterprise architecture board decides escalations [@erp-handbook-18-3]. Missed obligations are escalated to the programme board within one review cycle.

| Review point | Date | If a requirement is not met |
| :--- | :--- | :--- |
| Solution design | 2027-02-12 | The build is not released; the retailer may end the contract |
| Integration build complete | 2027-09-17 | Rehearsals do not start |
| First parallel close | 2028-02-14 | Correction and a repeated close; the cutover may move one month |
| Go-live readiness | 2028-03-17 | No cutover; the next date is agreed under the change process |

: Review points and their consequence [@erp-assumptions] {#tbl-review-points}

The milestone payment for each review point is released only when its conformance requirements are met or a dispensation is recorded. If the first parallel close fails, the date moves once, to 1 May 2028. That move has a price: the first close on the new system, for May, is done in June, after the legacy ERP has been switched off, and only the read-only archive is left to compare it with. The sponsor accepts it on one condition, that two parallel closes have matched before 1 May.

A second move, to 1 June, is not accepted. May would still have to be closed in the legacy ERP in June, after its planned switch-off, and less than a month of vendor support would remain if the cutover failed. The finance director therefore decides by 31 March 2028 whether to reserve a quarter of extended support.

The solution design review is also a stop point for the contract. Until it is passed, only the design is commissioned and paid for. The retailer releases the build after the review and after the order and stock slice has run through its first peak season; if either fails, it can end the contract with the design as the only payment due. The order and stock slice has been live since 27 September 2026, so its first peak season ends before the review of 12 February 2027. The January fallback in the business case, with its own gate, was not needed [@erp-assumptions].

One dispensation was agreed before signature, and is the only one open at signature [@erp-handbook-19-6]:

| Ref | Deviation | Reason | Expiry | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | A nightly batch between the SaaS ERP and the remaining legacy ERP functions | The legacy ERP has no API for the remaining postings | Six months after go-live, 1 October 2028 at the latest | Removed when the legacy ERP is switched off, planned for the end of May 2028 |

: Dispensations {#tbl-dispensations}

# Change Process {#sec-change_process}

A change to scope, obligations or dates is requested in writing with its reason, risk and effect on the conformance requirements. The forum that owns the affected standard decides, following the decision rights matrix [@erp-handbook-18-3]. An agreed change is recorded as a new version of this contract with its signatories. A cutover date may move by up to one month by agreement of the business sponsor and the chief architect, without a new version, if the reason is a failed rehearsal or parallel close.

# Sign-off {#sec-sign_off}

By signing, the parties confirm the obligations, conformance requirements and governance of this contract. The contract closes when the measures are met, the repository is updated, the replaced legacy ERP functions are switched off and the slice is handed to operations [@erp-handbook-18-3].

<!-- contract-signatures -->

# Related Documents {#sec-references}

- *Decision record 0003*: why finance and procurement are bought as SaaS.
- *Order and Stock Platform Architecture Document*: the posting adapter and the tax location rule the slice takes over.
- *Operational Resilience Plan* (operational resilience case): the tolerance and objectives of supplier payment.
