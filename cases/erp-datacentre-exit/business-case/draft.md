# Business Case: Retiring the Legacy ERP

*Five Case Model, outline business case*

2025-07-04
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere Retail Group asks the investment committee to fund the retirement of its legacy ERP in three slices: order and stock built on the retailer's platforms, merchandise planning and finance and procurement moved to SaaS products, and the ERP switched off in month 34, within its end of support [1]. Over ten years it is the only short-listed option with a positive net present value. It counts the ERP's full cost, including the 35% outside the IT budget [1]. Amounts are illustrative and consistent with the TCO [2].

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open; extended support costs rise each year [1]. Order and stock are differentiating capabilities; finance and procurement are parity [1].

<a id="tbl-spending-objectives"></a>**Table 1.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Switch off the legacy ERP within its end of support | Month of switch-off | Month 34 (May 2028) | 2028-06-30 |
| SO-2 | Decouple consumers before migrating | Direct interfaces to the ERP | 11 before the first slice; 0 at switch-off | 2028-05-31 |
| SO-3 | Close the books faster | Month-end close | 5 working days | 2028-12-31 |
| SO-4 | Let the data centre close | ERP servers in the primary data centre | 0 | 2028-09-30 |

<a id="sec-economic_case"></a>

# Economic Case

<a id="tbl-critical-success-factors"></a>**Table 2.** Critical success factors

| ID | Critical success factor | Description |
| :--- | :--- | :--- |
| CSF-1 | **Strategic fit and business needs** | Keeps differentiating order and stock functions in the retailer's hands and lets the data centre close |
| CSF-2 | **Potential value for money** | Maximises net value against retaining the ERP over ten years |
| CSF-3 | **Supplier capacity and capability** | Internal teams and the market can deliver it |
| CSF-4 | **Potential affordability** | Fits the transformation budget without a peak year above EUR 15 million |
| CSF-5 | **Potential achievability** | No cutover in peak trading or at year-end; no single cutover for every function |

<a id="tbl-options-longlist"></a>**Table 3.** Long list of options

| Option | Kind | CSFs met | Outcome |
| :--- | :--- | :--- | :--- |
| **O-1** Retain on extended support | Business as usual | — | Shortlisted |
| **O-2** Decouple only | Do minimum | CSF-3, CSF-4, CSF-5 | Shortlisted |
| **O-3** Three slices | Preferred way forward | All | Shortlisted |
| **O-4** Single full-scope ERP | More ambitious | CSF-3 | Discarded: Fails strategic fit and achievability: differentiating functions configured for parity and all risk in one cutover |
| **O-5** Order and stock only | Less ambitious | CSF-3, CSF-4, CSF-5 | Discarded: Fails strategic fit: the ERP stays and the data centre cannot close |

Costs and benefits are incremental to retaining the ERP, over ten years from July 2025. Costs are the new spend: decoupling, building the order and stock slice, implementing and subscribing to the two SaaS products, the new platform and its staff, and the parallel closes. Benefits are the legacy costs avoided: licences and extended support, infrastructure, legacy staff, and the reconciliation, workarounds and spreadsheets outside the IT budget. From year 6 the benefits are held flat, without the further growth of extended support.

<a id="tbl-economic-appraisal"></a>**Table 4.** Economic appraisal of the short list (discounted at 3.5%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-3 Three slices** | 98,176 | 129,547 | 31,370 | 1.32 |
| O-2 Decouple only | 4,711 | 6,086 | 1,376 | 1.29 |
| O-1 Retain on extended support | 0 | 0 | 0 | — |

Over the five-year horizon of the TCO the three slices cost about the same as retaining; over ten years they are clearly better, and retaining is not a lasting option because the data centre cannot close [1].

<a id="tbl-benefits-map"></a>**Table 5.** Benefits map

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| APIs in front of the ERP | Consumers use Orders, Stock Availability and finance APIs | Slices can move without breaking consumers | Chief architect |
| Order and stock slice | Orders and stock leave the ERP | Store workarounds and stock spreadsheets stop | Head of customer operations |
| Finance SaaS ERP | New close process designed with finance | Close from 8 to 5 working days | Chief financial officer |
| ERP switch-off | Licences end; servers removed in the final data centre wave | Licence, support and data centre costs stop | Chief information officer |

<a id="sec-commercial_case"></a>

# Commercial Case

Order and stock are built by the commerce and supply chain domain teams. The finance and procurement SaaS ERP is implemented by a system integrator under a fixed-scope contract with architecture clauses; the merchandise planning product is bought by subscription. Licences of the legacy ERP end at switch-off, not before.

<a id="sec-financial_case"></a>

# Financial Case

Spend peaks at about EUR 10.7 million in year 3, below the transformation budget's ceiling. Licence and support savings start when each slice is switched off, data centre savings when the final wave completes, and the close-time reduction after the second quarter on the new finance system [1].

<a id="sec-management_case"></a>

# Management Case

The chief financial officer sponsors the programme; the chief architect chairs its design authority. Benefits are tracked by the finance sponsor against the benefits map. The architecture team reports the bridge register and the interface count every month, because they are the leading indicators that the switch-off, and the benefits that depend on it, will happen [1]. Each slice is rehearsed at least three times with a reconciliation signed by the business data owner [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
