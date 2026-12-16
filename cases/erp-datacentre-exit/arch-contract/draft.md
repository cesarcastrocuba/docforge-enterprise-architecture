# Architecture Contract: Finance and Procurement Slice

*Architecture clauses for the system integrator implementing the SaaS ERP*

2026-10-16
<a id="sec-request_and_background"></a>

# Request and Background

Quillmere Retail Group is retiring its legacy ERP in three slices: order and stock are built, merchandise planning moves to a SaaS product, and finance and procurement move to a SaaS ERP [1]. Finance and procurement are parity capabilities, so the slice adopts the SaaS ERP's standard processes. It goes last, at the start of a financial quarter, after two parallel month-end closes [1].

A system integrator implements the slice under a fixed-scope contract [2]. Once a contract is signed, the enterprise's leverage over a supplier's architecture falls sharply; architecture requirements not in the contract are, in practice, optional [3]. This contract is the architecture part of the implementation contract: it names what the integrator's delivery must conform to and how conformance is checked. It is one of the retailer's twelve formal architecture contracts [3].

This document follows [TOGAF Standard, 10th Edition, architecture governance](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-parties"></a>

# Parties

<a id="tbl-parties"></a>**Table 1.** Parties and their commitments

| Party | Represented by | Commits to |
| :--- | :--- | :--- |
| Enterprise architecture board | Chief architect | Reviews at the agreed points within five working days; decides dispensations within two |
| Business sponsor | Chief financial officer | Business decisions on standard processes; data owners sign reconciliations |
| Implementation partner | Engagement director | Delivers in conformance with this contract; reports conformance at each review point |

<a id="sec-scope"></a>

# Scope

In scope: configuration of the SaaS ERP for general ledger, payables, receivables, fixed assets and procurement; the integrations to the order and stock platform, the merchandise planning product, banks, the supplier portal and the data platform; data migration; two parallel month-end closes; and hypercare for two closes after go-live.

Out of scope: the SaaS ERP's own platform, operated by its vendor; the payroll system; tax rules, which the tax team owns; and the switch-off of the legacy ERP, which the retailer does.

<a id="sec-architecture_and_principles"></a>

# Architecture and Principles to Comply With

The slice conforms to the programme's target architecture and to the enterprise principles and standards in force at signature [3].

<a id="tbl-principles"></a>**Table 2.** Principles and standards that bind the slice

| Principle or standard | What it means for this slice |
| :--- | :--- |
| Build only where differentiating | No custom extensions of the SaaS ERP's finance processes; any extension needs a dispensation |
| Integration through API products and events | No direct database access to the SaaS ERP or the legacy ERP; integrations use the published finance APIs and the order events [4] |
| Data has an owner | Finance owns the general ledger and the sustainability data product's financial inputs; the retailer owns all data in the SaaS ERP |
| Important business services | Supplier payment is an important business service; its recovery objectives bind the slice |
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
| CR-03 | Supplier payment recovers within its recovery objective in a test before go-live | Witnessed test |
| CR-04 | All finance data can be exported in documented formats within ten working days of a request | Export test before go-live |
| CR-05 | Two consecutive rehearsals with no unexplained reconciliation breaks before cutover [1] | Reconciliation reports signed by data owners |
| CR-06 | Roles enforce segregation of duties; no shared accounts | Security review |
| CR-07 | No custom extension of standard finance processes without a dispensation | Configuration review |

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

One dispensation was agreed before signature, and is the only one open at signature [1]:

<a id="tbl-dispensations"></a>**Table 6.** Dispensations

| Ref | Deviation | Reason | Expiry | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | A nightly batch between the SaaS ERP and the remaining legacy ERP functions | The legacy ERP has no API for the remaining postings | Six months after go-live | Removed when the legacy ERP is switched off |

<a id="sec-change_process"></a>

# Change Process

A change to scope, obligations or dates is requested in writing with its reason, risk and effect on the conformance requirements. The forum that owns the affected standard decides, following the decision rights matrix [3]. An agreed change is recorded as a new version of this contract with its signatories. A cutover date may move by up to one month by agreement of the business sponsor and the chief architect, without a new version, if the reason is a failed rehearsal or parallel close.

<a id="sec-sign_off"></a>

# Sign-off

By signing, the parties confirm the obligations, conformance requirements and governance of this contract. The contract closes when the measures are met, the repository is updated, the replaced legacy ERP functions are switched off and the slice is handed to operations [3].

<a id="tbl-contract-signatures"></a>**Table 7.** Architecture contract signatories and approvals

| Signatory | Role / Organization | Date Signed | Status |
| :--- | :--- | :---: | :---: |
| Chief financial officer | Business sponsor | 2026-10-16 | Signed |
| Chief architect | Enterprise architecture board | 2026-10-14 | Signed |
| Engagement director, system integrator | Implementation partner | 2026-10-16 | Signed |

<a id="sec-references"></a>

# References

- Enterprise Architecture Handbook, Sections 12.3 [4], 18.3 [3] and 19.6 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 18.3: Architecture contracts*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch18-enterprise-architecture-governance.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API strategy and API products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
