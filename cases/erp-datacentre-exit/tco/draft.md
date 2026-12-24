---
title: "Total Cost of Ownership: Legacy ERP Options"
subtitle: "Retain on extended support, one full-scope ERP, or three slices, over five years"
doc_type: tco
currency: EUR
horizon_years: 5
scenarios:
  - "Retain on extended support"
  - "Single full-scope ERP"
  - "Three slices"
language: en
date: "2025-06-20"
data:
  costs: "data/costs.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Finance business partner, IT"
    - "Head of finance operations"
    - "Supply chain domain architect"
  approvers:
    - "Finance director"
  history:
    - version: "1.0.0"
      date: "2025-05-16"
      author: "Chief architect"
      changes: "Three scenarios over five years, IT budget only"
    - version: "1.1.0"
      date: "2025-06-20"
      author: "Chief architect"
      changes: "Costs outside the IT budget added after the finance and store interviews; sensitivity and break-even"
---

# Executive Summary {#sec-executive_summary}

Over five years from July 2025, retiring the legacy ERP in three slices costs about EUR 111.8 million, keeping it on extended support about EUR 110.5 million, and replacing it with one full-scope ERP about EUR 130.0 million. The three slices cost EUR 1.3 million more than retaining over the five years, and from the sixth year save about EUR 13 million a year; one full-scope ERP costs EUR 19.5 million more and carries all the risk in one cutover [@erp-handbook-19-6]. All amounts are illustrative; only their ranking is meant [@erp-assumptions].

The figure that changed the answer was not in the IT budget. About 35% of the ERP's total cost, EUR 7.5 million a year, is manual reconciliation in finance, workarounds in stores and spreadsheets for stock corrections [@erp-handbook-17-4]. Counted, it moved the replacement forward [@erp-handbook-17-4].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The comparison covers the legacy ERP and everything that depends on its replacement: order and stock, merchandise planning, finance and procurement, over five years from July 2025, the start of the retirement programme. The same categories are used for every option, and costs outside the IT budget are counted [@erp-handbook-17-4].

- The legacy ERP costs about EUR 21.4 million a year: EUR 13.9 million inside the IT budget (licences and support 6.2, infrastructure and data centre share 3.6, staff and contractors 4.1) and EUR 7.5 million outside it [@erp-assumptions].
- Vendor support ends in June 2028. Extended support adds 18% a year to licences and support [@erp-assumptions].
- Years run from July to June. Prices are held flat and no discount rate is applied; the totals are undiscounted.
- The three slices follow the programme's calendar: order and stock live in September 2026, merchandise planning in May 2027, finance and procurement on 1 April 2028, and switch-off at the end of May 2028, month 34 [@erp-handbook-19-6].

Out of scope:

- The data centre exit, which is planned and costed separately, although the retain scenario keeps the data centre's final wave from closing [@erp-handbook-19-6].
- The Merchandise Planning Suite, an on-premises application of EUR 0.69 million a year that the planning slice also retires. The application portfolio plan counts that saving, so it is left out here. Over the five years it would add about EUR 2.1 million in favour of the three slices, enough to make them slightly cheaper than retaining, and about EUR 1.4 million in favour of the single ERP [@erp-assumptions].

# Cost Model {#sec-cost_model}

Build costs are capital expenditure; licences, subscriptions, run cost, staff and the costs outside IT are operating expenditure.

| Category | Retain on extended support | Single full-scope ERP | Three slices |
| :--- | :--- | :--- | :--- |
| Licences | Legacy, rising 18% a year from year 4 | Legacy until cutover; new subscription | Legacy until switch-off; two SaaS subscriptions |
| Infrastructure | Legacy, in the data centre | Legacy until cutover; small residual | Legacy until switch-off; order and stock platform in the cloud |
| People | Legacy staff and contractors | Legacy, then new ERP staff | Legacy, then platform and SaaS staff |
| Outside IT | EUR 7.5 million a year, unchanged | Falls to EUR 5.0 million: order and stock still configured for parity | Falls to EUR 3.0 million as each slice lands |
| Build | None | One implementation, EUR 30 million | Decoupling first, then three slices, EUR 20.5 million |
| Migration | None | Inside the implementation | Two parallel month-end closes for finance |
| Risk | End of support; data centre cannot close | One cutover for every function | Three smaller cutovers; temporary integrations |

: Cost categories by scenario {#tbl-categories}

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

| Year | Retain on extended support | Single full-scope ERP | Three slices |
| :--- | ---: | ---: | ---: |
| 1 (2025–26) | 21.4 | 32.4 | 30.4 |
| 2 (2026–27) | 21.4 | 35.4 | 28.7 |
| 3 (2027–28) | 21.4 | 32.4 | 27.7 |
| 4 (2028–29) | 22.5 | 14.9 | 12.5 |
| 5 (2029–30) | 23.8 | 14.9 | 12.5 |
| Total | 110.5 | 130.0 | 111.8 |

: Totals per year, EUR million {#tbl-years}

# Benefits and ROI {#sec-benefits_and_roi}

| Measure | Three slices | Single full-scope ERP |
| :--- | :--- | :--- |
| Run cost from year 4 | EUR 12.5 million a year | EUR 14.9 million a year |
| Saving against retain in year 5 | EUR 11.3 million | EUR 8.9 million |
| Break-even against retain | Early in year 6 | Year 7 |
| Month-end close | 8 to 5 working days [@erp-handbook-19-6] | Depends on one cutover |
| Data centre | Final wave can close | Final wave can close |

: Benefits {#tbl-benefits}

The three slices land order and stock first, so the store workarounds and stock spreadsheets start to fall in year 2 rather than year 4. The differentiating functions are built, not configured for parity, which a full-scope ERP would do [@erp-handbook-19-6].

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Three slices against retain, five years | Ranking |
| :--- | ---: | :--- |
| Base case | +1.3 | Retain cheaper within five years |
| Extended support adds 25% a year instead of 18% | −0.2 | Three slices cheaper |
| Costs outside IT fall only to EUR 5.0 million | +5.3 | Retain cheaper within five years |
| Finance slice slips six months | +7.2 | Retain cheaper within five years |
| Slice build costs 20% higher | +5.4 | Retain cheaper within five years |
| Extended support not offered after June 2029 | Not priced | Retain not available |

: Sensitivity, EUR million {#tbl-sensitivity}

- **Retain is not a lasting option.** It is the cheapest total over five years only because the horizon ends before the cost of extended support compounds, and it keeps the data centre open.
- **The costs outside IT.** If the slices do not remove the workarounds, they cost EUR 5.3 million more than retaining over five years; the benefit owners in finance and stores sign the targets [@erp-handbook-17-4].
- **The finance slice.** Finance remembers a failed upgrade, and its cutover avoids year-end; a six-month slip keeps the legacy ERP and its extended support longer [@erp-handbook-19-6].

# Recommendation {#sec-recommendation}

Retire the legacy ERP in three slices: order and stock built, merchandise planning and finance and procurement on SaaS [@erp-handbook-19-6]. It costs about the same as retaining over five years, saves from the sixth year, lets the data centre close and spreads the risk over three cutovers. Review this TCO after each slice with measured costs, and hold the benefit owners to the reductions outside the IT budget.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv`. The amounts come from the case's assumptions, which are illustrative and listed with their status in `assumptions.yaml`.
