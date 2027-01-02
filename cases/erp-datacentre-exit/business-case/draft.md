# Business Case: Retiring the Legacy ERP

*Five Case Model, outline business case*

2025-07-04
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere Retail Group asks the investment committee to fund the retirement of its legacy ERP in three slices: order and stock built on the retailer's platforms, merchandise planning and finance and procurement moved to SaaS products, and the ERP switched off in month 34, within its end of support [1]. Over ten years, and after 20% optimism bias on its costs, it has a net present value of about EUR 31.4 million. Decoupling the consumers and keeping the ERP is worth about EUR 1.4 million, and leaves the end of support and the data centre unsolved. The case counts the ERP's full cost, including the 35% outside the IT budget [1]. Amounts are illustrative and consistent with the TCO [2].

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open; extended support costs rise each year [1]. Order and stock are differentiating capabilities; finance and procurement are parity [1].

Three things make this the year to decide. Vendor support ends in June 2028 and the programme needs 34 months, so a start after August 2025 would run past it. The Orders and Stock Availability APIs exist, which removes the largest preparatory step for the first slice [3]. The data centre exit has moved its first applications, and its final wave waits for the ERP [2].

If nothing is done, licences and support grow by 18% a year from July 2028, the vendor may withdraw extended support, and the primary data centre stays open for one system [2].

<a id="tbl-spending-objectives"></a>**Table 1.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Switch off the legacy ERP within its end of support | Month of switch-off | Month 34 (May 2028) | 2028-06-30 |
| SO-2 | Decouple consumers before migrating | Direct interfaces to the ERP | 11 before the first slice; 0 at switch-off | 2028-05-31 |
| SO-3 | Close the books faster | Month-end close | 5 working days | 2028-12-31 |
| SO-4 | Let the data centre close | ERP servers in the primary data centre | 0 | 2028-06-30 |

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

A single full-scope ERP was left out of the appraisal although it would let the data centre close: it puts order and stock into a product configured for parity and every function into one cutover, in front of a finance team that remembers a failed upgrade [1]. The TCO still prices it, at EUR 130.0 million over five years against EUR 111.8 million for the slices.

Costs and benefits are incremental to retaining the ERP, over ten years from July 2025. Costs are the new spend: decoupling, building the order and stock slice, implementing and subscribing to the two SaaS products, the new platform and its staff, and the parallel closes. Benefits are the legacy costs avoided: licences and extended support, infrastructure, legacy staff, and the reconciliation, workarounds and spreadsheets outside the IT budget. From year 6 the benefits are held flat, without the further growth of extended support. One saving is left out: the planning slice also retires the on-premises Merchandise Planning Suite, which costs EUR 0.69 million a year. That saving belongs to the application portfolio plan and would be counted twice here.

<a id="tbl-economic-appraisal"></a>**Table 4.** Economic appraisal of the short list (discounted at 3.5%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-3 Three slices** | 98,176 | 129,547 | 31,370 | 1.32 |
| O-2 Decouple only | 4,711 | 6,086 | 1,376 | 1.29 |
| O-1 Retain on extended support | 0 | 0 | 0 | — |

Over the five-year horizon of the TCO the three slices cost about the same as retaining; over ten years they are clearly better, and retaining is not a lasting option because the data centre cannot close [1]. With optimism bias and discounting, the three slices recover their cost in the seventh year.

<a id="tbl-sensitivity"></a>**Table 5.** Sensitivity of the preferred option [2]

| Change to the three slices | Net present value, EUR million |
| :--- | ---: |
| Base case, costs 20% above estimate | 31.4 |
| Costs as estimated, without optimism bias | 47.7 |
| Costs outside the IT budget fall to EUR 5.0 million a year, not 3.0 | 20.0 |
| Costs outside the IT budget do not fall at all | 2.2 |
| Finance slice slips by six months | 25.0 |
| All benefits 20% lower | 5.5 |

The result depends most on the work outside IT: reconciliation, store workarounds and stock spreadsheets. If none of it stopped, the slices would be worth about as much as decoupling only. That is why the finance director and the head of customer operations sign the reductions as benefit owners before the first release of funds.

<a id="tbl-benefits-map"></a>**Table 6.** Benefits map

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| APIs in front of the ERP | Consumers use Orders, Stock Availability and finance APIs | Slices can move without breaking consumers | Chief architect |
| Order and stock slice | Orders and stock leave the ERP; store sales are posted from the platform | Store workarounds and stock spreadsheets stop | Head of customer operations |
| Finance SaaS ERP | New close process designed with finance | Close from 8 to 5 working days | Finance director |
| Merchandise planning slice | Seasonal plans move to the SaaS product | Planning support staff on the ERP fall away | Merchandising director |
| ERP switch-off | Licences end; servers removed in the final data centre wave | Licence, support and data centre costs stop | Chief information officer |

<a id="sec-commercial_case"></a>

# Commercial Case

Order and stock are built by the commerce and supply chain domain teams. The finance and procurement SaaS ERP is implemented by a system integrator under a fixed-scope contract with architecture clauses; the merchandise planning product is bought by subscription.

<a id="tbl-purchases"></a>**Table 7.** Purchases

| Purchase | Route | Term that protects the case |
| :--- | :--- | :--- |
| Finance and procurement SaaS ERP and its integrator | Two-stage tender in 2026 | Architecture clauses signed with the contract; payment by accepted review point and rehearsal, not by date; the retailer may stop after the design |
| Merchandise planning SaaS | Direct tender, January to March 2026 | Export of all plans in a documented format; yearly term |
| Legacy ERP support | Renewal each June | One month's notice from January 2028, so that support can end with the switch-off |

The legacy ERP is under one licence contract. It cannot be reduced slice by slice, so licence fees end at switch-off; support staff, infrastructure and the work outside IT fall as each slice leaves.

<a id="sec-financial_case"></a>

# Financial Case

Spend peaks at about EUR 10.7 million in the third year, or EUR 12.8 million with optimism bias, below the budget ceiling of EUR 15 million a year [2].

<a id="tbl-budget"></a>**Table 8.** Effect on the budget, first five years, before optimism bias

| EUR million | 2025–26 | 2026–27 | 2027–28 | 2028–29 | 2029–30 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| New spend | 9.0 | 8.9 | 10.7 | 9.5 | 9.5 |
| Legacy costs avoided | 0.0 | 1.6 | 4.4 | 19.5 | 20.8 |
| Net effect on the budget | −9.0 | −7.3 | −6.3 | 10.0 | 11.3 |

Of the new spend, EUR 20.5 million is build cost in the first three years; the rest is subscriptions, platform run cost and staff. Support savings start as each slice is switched off, data centre savings when the final wave completes, and the close-time reduction after the second quarter on the new finance system [1].

The EUR 20.5 million is released in four steps. The money for finding out, such as a tender or a design, comes before a gate; the money for building comes after it.

<a id="tbl-releases"></a>**Table 9.** Releases of the build budget [2]

| Release | When | What it pays for | EUR million | Gate |
| :--- | :--- | :--- | ---: | :--- |
| 1 | Now | Decoupling (2.0), order and stock slice (9.0), tender and basic set-up of the planning product (1.0) | 12.0 | This business case |
| 2 | June 2026 | Configuring and loading the planning product | 1.5 | Direct interfaces at 11 or fewer |
| 3 | October 2026 | Finance slice: contract and solution design, to February 2027 | 1.0 | Slice 1 live with signed reconciliations (fallback below) |
| 4 | February 2027 | Finance slice: build, migration and rehearsals | 6.0 | Slice 1 through one peak season (fallback below), and the solution design passed on 12 February 2027 |

The finance integrator signs in October 2026, before the peak season has tested slice 1. The contract therefore lets the retailer stop at the solution design review and pay for the design only.

**If slice 1 moves to January 2027.** Its first peak season would then be the end of 2027, too late to wait for before the finance build. Releases 3 and 4 get other gates [2]:

- **Release 3** still goes out in October 2026 if the August rehearsal of slice 1 was signed with no unexplained break. That is the case when only the Vantmoor moves are late.
- **Release 4** moves from 12 February to 15 March 2027. By then slice 1 must have run for six weeks, closed February with signed reconciliations, and held its design load of 2,000 order, stock and till events a second for an hour in a load test. The finance build then ends on 15 October 2027 and not on 17 September. The rehearsals lose a month, and the parallel closes and the cutover on 1 April 2028 keep their dates.
- **If the August rehearsal was not signed**, release 3 waits until slice 1 is live, and the finance slice starts about four months late. It cannot make 1 April 2028. The next quarter starts on 1 July, so the quarter of extended support is bought, and the switch-off and the final data centre wave move to the end of September 2028. The six-month slip in [Table 5](#tbl-sensitivity) is the upper bound of that cost.

A load test is weaker evidence than a real peak. With this fallback the finance director commits EUR 6.0 million before slice 1 has been through one.

<a id="sec-management_case"></a>

# Management Case

The finance director sponsors the programme; the chief architect chairs its design authority. Benefits are tracked by the finance sponsor against the benefits map. The architecture team reports the bridge register and the interface count every month, because they are the leading indicators that the switch-off, and the benefits that depend on it, will happen [1]. Each slice is rehearsed at least three times with a reconciliation signed by the business data owner [1].

<a id="tbl-milestones"></a>**Table 10.** Milestones and their thresholds [2]

| Milestone | Planned | Stop or replan if |
| :--- | :--- | :--- |
| Direct interfaces at 11 | June 2026 | Above 30 in March 2026 |
| Order and stock live | September 2026 | Not ready at the go/no-go of 21 September, or the Vantmoor moves of that month late: 30 and 31 January 2027, after peak and the year-end close, with the fallback gates for releases 3 and 4 |
| Merchandise planning live | May 2027 | Next season's plans not reconciled |
| Finance and procurement live | 1 April 2028 | Two rehearsals or a parallel close with unexplained breaks |
| ERP switched off | End of May 2028 | The finance director decides by 31 March 2028 whether to reserve a quarter of extended support; it is used if finance is not live by 1 May |

<a id="tbl-risks"></a>**Table 11.** Main risks

| Risk | Owner | Response |
| :--- | :--- | :--- |
| The finance cutover slips past June 2028 | Finance director | From 1 April there are two months to the switch-off and three to the end of support; a move to 1 May leaves one and two, and the May close is then checked against the archive only. A quarter's extended support is priced in the vendor contract |
| Domain teams cannot staff two new services | Commerce domain architect | Teams named and on call by July 2026, or slice 1 moves after peak |
| Two programmes change the ERP in September 2026: the Vantmoor integration brings its ledger on 1 September and its last stores on 7 September | Finance director | One calendar for both programmes; slice 1 cuts over last in the month |
| Hidden interfaces appear during decoupling | Chief architect | Network flow capture before each move; monthly count |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
2. DocForge enterprise architecture examples (2026). *ERP and data centre exit case: illustrative assumptions (cases/erp-datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
