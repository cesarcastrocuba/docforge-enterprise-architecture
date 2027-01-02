# Architecture Contract: Finance and Procurement Slice

*Architecture clauses for the system integrator implementing the SaaS ERP*

2026-10-16
<a id="sec-request_and_background"></a>

# Request and Background

Quillmere Retail Group is retiring its legacy ERP in three slices: order and stock are built, merchandise planning moves to a SaaS product, and finance and procurement move to a SaaS ERP [1]. Finance and procurement are parity capabilities, so the slice adopts the SaaS ERP's standard processes. It goes last, at the start of a financial quarter, after two parallel month-end closes [1]. The planned cutover is 1 April 2028, after the parallel closes for January and February; the legacy ERP is switched off at the end of May 2028, one month before its support ends [2].

A system integrator implements the slice under a fixed-scope contract [2]. Once a contract is signed, the enterprise's leverage over a supplier's architecture falls sharply; architecture requirements not in the contract are, in practice, optional [3]. This contract is the architecture part of the implementation contract: it names what the integrator's delivery must conform to and how conformance is checked. It is one of the retailer's twelve formal architecture contracts [3].

This document follows [TOGAF Standard, 10th Edition, architecture governance](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-parties"></a>

# Parties

<a id="tbl-parties"></a>**Table 1.** Parties and their commitments

| Party | Represented by | Commits to |
| :--- | :--- | :--- |
| Enterprise architecture board | Chief architect | Reviews at the agreed points within five working days; decides dispensations within two |
| Business sponsor | Finance director | Business decisions on standard processes; data owners sign reconciliations |
| Implementation partner | Engagement director | Delivers in conformance with this contract; reports conformance at each review point |

<a id="sec-scope"></a>

# Scope

In scope: configuration of the SaaS ERP for general ledger, payables, receivables, fixed assets and procurement, for both company codes, Quillmere and Vantmoor, the acquired retailer whose ledger has been on the legacy ERP since 1 September 2026; the integrations to the order and stock platform, the merchandise planning product, banks, the supplier portal and the data platform; data migration; two parallel month-end closes for both company codes; and hypercare for two closes after go-live.

Out of scope: the SaaS ERP's own platform, operated by its vendor; the payroll system; tax rules, which the tax team owns; and the switch-off of the legacy ERP, which the retailer does.

<a id="sec-architecture_and_principles"></a>

# Architecture and Principles to Comply With

The slice conforms to the programme's target architecture and to the enterprise principles and standards in force at signature [3].

<a id="tbl-principles"></a>**Table 2.** Principles and standards that bind the slice

| Principle or standard | What it means for this slice |
| :--- | :--- |
| Build only where differentiating | No custom extensions of the SaaS ERP's finance processes; any extension needs a dispensation |
| Integration through API products and events | No direct database access to the SaaS ERP or the legacy ERP; integrations use the published finance APIs and events. Orders and store sales arrive through one source, the order and stock platform's posting adapter [4] |
| Data has an owner | Finance owns the general ledger and the sustainability data product's financial inputs; the retailer owns all data in the SaaS ERP |
| Important business services | Supplier payment is an important business service with a tolerance of 72 hours; its recovery time and recovery point objectives of 24 hours each bind the slice [2] |
| Security standards | Single sign-on through the workforce directory; segregation of duties enforced in roles |

<a id="sec-deliverables"></a>

# Deliverables

<a id="tbl-deliverables"></a>**Table 3.** Deliverables

| Deliverable | Description | Due |
| :--- | :--- | :--- |
| Solution design | Configuration, integrations, roles and data flows, in the repository's notation | 2027-01-29 |
| Integration specifications | One per interface, against the finance API standard | 2027-03-26 |
| Data migration and reconciliation plan | Open balances, open purchase orders, two years of supplier history [1] | 2027-04-30 |
| Repository updates | Applications, interfaces and data objects recorded before each review point | At each review point |
| Rehearsal reports | At least three rehearsals on production-sized copies, each with a signed reconciliation report [1] | Before each parallel close |
| Operational handover | Runbooks, monitoring and support model, accepted by finance systems | Before go-live |

<a id="sec-conformance_requirements"></a>

# Conformance Requirements

<a id="tbl-conformance"></a>**Table 4.** Conformance requirements

| Ref | Requirement | Checked by |
| :--- | :--- | :--- |
| CR-01 | No integration reads or writes a database of the legacy ERP or the SaaS ERP directly | Interface review at each review point |
| CR-02 | Every integration is an API product or event stream registered in the repository | Repository check |
| CR-03 | Supplier payment recovers within 24 hours in a test before go-live, with at most 24 hours of payment data to re-enter | Test witnessed by the risk function |
| CR-04 | All finance data can be exported in documented formats within ten working days of a request | Export test before go-live |
| CR-05 | Two consecutive rehearsals with no unexplained reconciliation breaks before cutover [1] | Reconciliation reports signed by data owners |
| CR-06 | Roles enforce segregation of duties; no shared accounts | Security review |
| CR-07 | No custom extension of standard finance processes without a dispensation | Configuration review |
| CR-08 | Tax postings of the new mapping equal the legacy ERP's for store sales and every order type, click and collect included | Test cases from the order and stock platform; each parallel close |

<a id="sec-measures"></a>

# Measures

<a id="tbl-measures"></a>**Table 5.** Measures

| Measure | Target | When |
| :--- | :--- | :--- |
| Direct interfaces to the legacy ERP for finance | 0 at go-live | Monthly, on the interface count [1] |
| Journals posted without manual adjustment | At least 90% after the second close | Each close [1] |
| Month-end close | 5 working days after the second quarter on the new system | Quarterly [1] |
| Open dispensations past their expiry | 0 | At each review point |

<a id="sec-governance_and_dispensations"></a>

# Governance and Dispensations

Conformance is checked at four review points: solution design, integration build complete, first parallel close, and go-live readiness. The programme design authority runs the checks; the enterprise architecture board decides escalations [3]. Missed obligations are escalated to the programme board within one review cycle.

<a id="tbl-review-points"></a>**Table 6.** Review points and their consequence [2]

| Review point | Date | If a requirement is not met |
| :--- | :--- | :--- |
| Solution design | 2027-02-12 | The build is not released; the retailer may end the contract |
| Integration build complete | 2027-09-17 | Rehearsals do not start |
| First parallel close | 2028-02-14 | Correction and a repeated close; the cutover may move one month |
| Go-live readiness | 2028-03-17 | No cutover; the next date is agreed under the change process |

The milestone payment for each review point is released only when its conformance requirements are met or a dispensation is recorded. If the first parallel close fails, the date moves once, to 1 May 2028. That move has a price: the first close on the new system, for May, is done in June, after the legacy ERP has been switched off, and only the read-only archive is left to compare it with. The sponsor accepts it on one condition, that two parallel closes have matched before 1 May.

A second move, to 1 June, is not accepted. May would still have to be closed in the legacy ERP in June, after its planned switch-off, and less than a month of vendor support would remain if the cutover failed. The finance director therefore decides by 31 March 2028 whether to reserve a quarter of extended support.

The solution design review is also a stop point for the contract. Until it is passed, only the design is commissioned and paid for. The retailer releases the build after the review and after the order and stock slice has run through its first peak season; if either fails, it can end the contract with the design as the only payment due. The order and stock slice has been live since 27 September 2026, so its first peak season ends before the review of 12 February 2027. The January fallback in the business case, with its own gate, was not needed [2].

One dispensation was agreed before signature, and is the only one open at signature [1]:

<a id="tbl-dispensations"></a>**Table 7.** Dispensations

| Ref | Deviation | Reason | Expiry | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | A nightly batch between the SaaS ERP and the remaining legacy ERP functions | The legacy ERP has no API for the remaining postings | Six months after go-live, 1 October 2028 at the latest | Removed when the legacy ERP is switched off, planned for the end of May 2028 |

<a id="sec-change_process"></a>

# Change Process

A change to scope, obligations or dates is requested in writing with its reason, risk and effect on the conformance requirements. The forum that owns the affected standard decides, following the decision rights matrix [3]. An agreed change is recorded as a new version of this contract with its signatories. A cutover date may move by up to one month by agreement of the business sponsor and the chief architect, without a new version, if the reason is a failed rehearsal or parallel close.

<a id="sec-sign_off"></a>

# Sign-off

By signing, the parties confirm the obligations, conformance requirements and governance of this contract. The contract closes when the measures are met, the repository is updated, the replaced legacy ERP functions are switched off and the slice is handed to operations [3].

<a id="tbl-contract-signatures"></a>**Table 8.** Architecture contract signatories and approvals

| Signatory | Role / Organization | Date Signed | Status |
| :--- | :--- | :---: | :---: |
| Finance director | Business sponsor | 2026-10-16 | Signed |
| Chief architect | Enterprise architecture board | 2026-10-14 | Signed |
| Engagement director, system integrator | Implementation partner | 2026-10-16 | Signed |

<a id="sec-references"></a>

# Related Documents

- *Decision record 0003*: why finance and procurement are bought as SaaS.
- *Order and Stock Platform Architecture Document*: the posting adapter and the tax location rule the slice takes over.
- *Operational Resilience Plan* (operational resilience case): the tolerance and objectives of supplier payment.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 18.3: Architecture Contracts*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch18-enterprise-architecture-governance.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
