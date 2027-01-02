# Total Cost of Ownership: Legacy ERP Options

*Retain on extended support, one full-scope ERP, or three slices, over five years*

2025-06-20
<a id="sec-executive_summary"></a>

# Executive Summary

Over five years from July 2025, retiring the legacy ERP in three slices costs about EUR 111.8 million, keeping it on extended support about EUR 110.5 million, and replacing it with one full-scope ERP about EUR 130.0 million. The three slices cost EUR 1.3 million more than retaining over the five years, and from the sixth year save about EUR 13 million a year; one full-scope ERP costs EUR 19.5 million more and carries all the risk in one cutover [1]. All amounts are illustrative; only their ranking is meant [2].

The figure that changed the answer was not in the IT budget. About 35% of the ERP's total cost, EUR 7.5 million a year, is manual reconciliation in finance, workarounds in stores and spreadsheets for stock corrections [3]. Counted, it moved the replacement forward [3].

This document follows [FinOps Framework cost categories](https://www.finops.org/framework/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_assumptions"></a>

# Scope and Assumptions

The comparison covers the legacy ERP and everything that depends on its replacement: order and stock, merchandise planning, finance and procurement, over five years from July 2025, the start of the retirement programme. The same categories are used for every option, and costs outside the IT budget are counted [3].

- The legacy ERP costs about EUR 21.4 million a year: EUR 13.9 million inside the IT budget (licences and support 6.2, infrastructure and data centre share 3.6, staff and contractors 4.1) and EUR 7.5 million outside it [2].
- Vendor support ends in June 2028. Extended support adds 18% a year to licences and support [2].
- Years run from July to June. Prices are held flat and no discount rate is applied; the totals are undiscounted.
- The three slices follow the programme's calendar: order and stock live in September 2026, merchandise planning in May 2027, finance and procurement on 1 April 2028, and switch-off at the end of May 2028, month 34 [1].

Out of scope:

- The data centre exit, which is planned and costed separately, although the retain scenario keeps the data centre's final wave from closing [1].
- The Merchandise Planning Suite, an on-premises application of EUR 0.69 million a year that the planning slice also retires. The application portfolio plan counts that saving, so it is left out here. Over the five years it would add about EUR 2.1 million in favour of the three slices, enough to make them slightly cheaper than retaining, and about EUR 1.4 million in favour of the single ERP [2].

<a id="sec-cost_model"></a>

# Cost Model

Build costs are capital expenditure; licences, subscriptions, run cost, staff and the costs outside IT are operating expenditure.

<a id="tbl-categories"></a>**Table 1.** Cost categories by scenario

| Category | Retain on extended support | Single full-scope ERP | Three slices |
| :--- | :--- | :--- | :--- |
| Licences | Legacy, rising 18% a year from year 4 | Legacy until cutover; new subscription | Legacy until switch-off; two SaaS subscriptions |
| Infrastructure | Legacy, in the data centre | Legacy until cutover; small residual | Legacy until switch-off; order and stock platform in the cloud |
| People | Legacy staff and contractors | Legacy, then new ERP staff | Legacy, then platform and SaaS staff |
| Outside IT | EUR 7.5 million a year, unchanged | Falls to EUR 5.0 million: order and stock still configured for parity | Falls to EUR 3.0 million as each slice lands |
| Build | None | One implementation, EUR 30 million | Decoupling first, then three slices, EUR 20.5 million |
| Migration | None | Inside the implementation | Two parallel month-end closes for finance |
| Risk | End of support; data centre cannot close | One cutover for every function | Three smaller cutovers; temporary integrations |

<a id="sec-scenarios_compared"></a>

# Scenarios Compared

<a id="tbl-tco-comparison"></a>**Table 2.** Scenario comparison

| Scenario | Total cost |
| :--- | ---: |
| Retain on extended support | €110,549,000.00 |
| Single full-scope ERP | €130,000,000.00 |
| Three slices | €111,800,000.00 |

<a id="tbl-tco-1"></a>**Table 3.** Retain on extended support — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €0.00 | €21,400,000.00 | €21,400,000.00 | €21,400,000.00 |
| 2 | €0.00 | €21,400,000.00 | €21,400,000.00 | €42,800,000.00 |
| 3 | €0.00 | €21,400,000.00 | €21,400,000.00 | €64,200,000.00 |
| 4 | €0.00 | €22,516,000.00 | €22,516,000.00 | €86,716,000.00 |
| 5 | €0.00 | €23,833,000.00 | €23,833,000.00 | €110,549,000.00 |
| **Total** | **€0.00** | **€110,549,000.00** | **€110,549,000.00** | **€110,549,000.00** |

<a id="tbl-tco-2"></a>**Table 4.** Single full-scope ERP — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €9,000,000.00 | €23,400,000.00 | €32,400,000.00 | €32,400,000.00 |
| 2 | €12,000,000.00 | €23,400,000.00 | €35,400,000.00 | €67,800,000.00 |
| 3 | €9,000,000.00 | €23,400,000.00 | €32,400,000.00 | €100,200,000.00 |
| 4 | €0.00 | €14,900,000.00 | €14,900,000.00 | €115,100,000.00 |
| 5 | €0.00 | €14,900,000.00 | €14,900,000.00 | €130,000,000.00 |
| **Total** | **€30,000,000.00** | **€100,000,000.00** | **€130,000,000.00** | **€130,000,000.00** |

<a id="tbl-tco-3"></a>**Table 5.** Three slices — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €9,000,000.00 | €21,400,000.00 | €30,400,000.00 | €30,400,000.00 |
| 2 | €7,000,000.00 | €21,700,000.00 | €28,700,000.00 | €59,100,000.00 |
| 3 | €4,500,000.00 | €23,200,000.00 | €27,700,000.00 | €86,800,000.00 |
| 4 | €0.00 | €12,500,000.00 | €12,500,000.00 | €99,300,000.00 |
| 5 | €0.00 | €12,500,000.00 | €12,500,000.00 | €111,800,000.00 |
| **Total** | **€20,500,000.00** | **€91,300,000.00** | **€111,800,000.00** | **€111,800,000.00** |

<a id="tbl-years"></a>**Table 6.** Totals per year, EUR million

| Year | Retain on extended support | Single full-scope ERP | Three slices |
| :--- | ---: | ---: | ---: |
| 1 (2025–26) | 21.4 | 32.4 | 30.4 |
| 2 (2026–27) | 21.4 | 35.4 | 28.7 |
| 3 (2027–28) | 21.4 | 32.4 | 27.7 |
| 4 (2028–29) | 22.5 | 14.9 | 12.5 |
| 5 (2029–30) | 23.8 | 14.9 | 12.5 |
| Total | 110.5 | 130.0 | 111.8 |

<a id="sec-benefits_and_roi"></a>

# Benefits and ROI

<a id="tbl-benefits"></a>**Table 7.** Benefits

| Measure | Three slices | Single full-scope ERP |
| :--- | :--- | :--- |
| Run cost from year 4 | EUR 12.5 million a year | EUR 14.9 million a year |
| Saving against retain in year 5 | EUR 11.3 million | EUR 8.9 million |
| Break-even against retain | Early in year 6 | Year 7 |
| Month-end close | 8 to 5 working days [1] | Depends on one cutover |
| Data centre | Final wave can close | Final wave can close |

The three slices land order and stock first, so the store workarounds and stock spreadsheets start to fall in year 2 rather than year 4. The differentiating functions are built, not configured for parity, which a full-scope ERP would do [1].

<a id="sec-sensitivity_and_risks"></a>

# Sensitivity and Risks

<a id="tbl-sensitivity"></a>**Table 8.** Sensitivity, EUR million

| Change | Three slices against retain, five years | Ranking |
| :--- | ---: | :--- |
| Base case | +1.3 | Retain cheaper within five years |
| Extended support adds 25% a year instead of 18% | −0.2 | Three slices cheaper |
| Costs outside IT fall only to EUR 5.0 million | +5.3 | Retain cheaper within five years |
| Finance slice slips six months | +7.2 | Retain cheaper within five years |
| Slice build costs 20% higher | +5.4 | Retain cheaper within five years |
| Extended support not offered after June 2029 | Not priced | Retain not available |

- **Retain is not a lasting option.** It is the cheapest total over five years only because the horizon ends before the cost of extended support compounds, and it keeps the data centre open.
- **The costs outside IT.** If the slices do not remove the workarounds, they cost EUR 5.3 million more than retaining over five years; the benefit owners in finance and stores sign the targets [3].
- **The finance slice.** Finance remembers a failed upgrade, and its cutover avoids year-end; a six-month slip keeps the legacy ERP and its extended support longer [1].

<a id="sec-recommendation"></a>

# Recommendation

Retire the legacy ERP in three slices: order and stock built, merchandise planning and finance and procurement on SaaS [1]. It costs about the same as retaining over five years, saves from the sixth year, lets the data centre close and spreads the risk over three cutovers. Review this TCO after each slice with measured costs, and hold the benefit owners to the reductions outside the IT budget.

<a id="sec-annexes"></a>

# Annexes

The line items are in `data/costs.csv`. The amounts come from the case's assumptions, which are illustrative and listed with their status in `assumptions.yaml`.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.4: Total Cost of Ownership at Enterprise Scale*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
