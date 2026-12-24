---
title: "Business Case: Retiring the Legacy ERP"
doc_type: "business-case"
subtitle: "Five Case Model, outline business case"
proposal: "Retire the legacy ERP in three slices and switch it off within its end of support"
stage: "obc"
sponsor: "Finance director"
currency: "EUR thousand"
discount_rate: 3.5
version: "1.0.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2025-07-04"
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Finance business partner, IT"
    - "Head of finance operations"
    - "Programme director"
  approvers:
    - "Investment committee"
  history:
    - version: "1.0.0"
      date: "2025-07-04"
      author: "Chief architect"
      changes: "Outline business case from the approved TCO and the steering committee's choice of three slices"
---

# Executive Summary {#sec-executive_summary}

Quillmere Retail Group asks the investment committee to fund the retirement of its legacy ERP in three slices: order and stock built on the retailer's platforms, merchandise planning and finance and procurement moved to SaaS products, and the ERP switched off in month 34, within its end of support [@erp-handbook-19-6]. Over ten years, and after 20% optimism bias on its costs, it has a net present value of about EUR 31.4 million. Decoupling the consumers and keeping the ERP is worth about EUR 1.4 million, and leaves the end of support and the data centre unsolved. The case counts the ERP's full cost, including the 35% outside the IT budget [@erp-handbook-19-6]. Amounts are illustrative and consistent with the TCO [@erp-assumptions].

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open; extended support costs rise each year [@erp-handbook-19-6]. Order and stock are differentiating capabilities; finance and procurement are parity [@erp-handbook-19-6].

Three things make this the year to decide. Vendor support ends in June 2028 and the programme needs 34 months, so a start after August 2025 would run past it. The Orders and Stock Availability APIs exist, which removes the largest preparatory step for the first slice [@erp-handbook-12-3]. The data centre exit has moved its first applications, and its final wave waits for the ERP [@erp-assumptions].

If nothing is done, licences and support grow by 18% a year from July 2028, the vendor may withdraw extended support, and the primary data centre stays open for one system [@erp-assumptions].

<!-- spending-objectives -->

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

A single full-scope ERP was left out of the appraisal although it would let the data centre close: it puts order and stock into a product configured for parity and every function into one cutover, in front of a finance team that remembers a failed upgrade [@erp-handbook-19-6]. The TCO still prices it, at EUR 130.0 million over five years against EUR 111.8 million for the slices.

Costs and benefits are incremental to retaining the ERP, over ten years from July 2025. Costs are the new spend: decoupling, building the order and stock slice, implementing and subscribing to the two SaaS products, the new platform and its staff, and the parallel closes. Benefits are the legacy costs avoided: licences and extended support, infrastructure, legacy staff, and the reconciliation, workarounds and spreadsheets outside the IT budget. From year 6 the benefits are held flat, without the further growth of extended support. One saving is left out: the planning slice also retires the on-premises Merchandise Planning Suite, which costs EUR 0.69 million a year. That saving belongs to the application portfolio plan and would be counted twice here.

<!-- economic-appraisal -->

Over the five-year horizon of the TCO the three slices cost about the same as retaining; over ten years they are clearly better, and retaining is not a lasting option because the data centre cannot close [@erp-handbook-19-6]. With optimism bias and discounting, the three slices recover their cost in the seventh year.

| Change to the three slices | Net present value, EUR million |
| :--- | ---: |
| Base case, costs 20% above estimate | 31.4 |
| Costs as estimated, without optimism bias | 47.7 |
| Costs outside the IT budget fall to EUR 5.0 million a year, not 3.0 | 20.0 |
| Costs outside the IT budget do not fall at all | 2.2 |
| Finance slice slips by six months | 25.0 |
| All benefits 20% lower | 5.5 |

: Sensitivity of the preferred option [@erp-assumptions] {#tbl-sensitivity}

The result depends most on the work outside IT: reconciliation, store workarounds and stock spreadsheets. If none of it stopped, the slices would be worth about as much as decoupling only. That is why the finance director and the head of customer operations sign the reductions as benefit owners before the first release of funds.

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| APIs in front of the ERP | Consumers use Orders, Stock Availability and finance APIs | Slices can move without breaking consumers | Chief architect |
| Order and stock slice | Orders and stock leave the ERP; store sales are posted from the platform | Store workarounds and stock spreadsheets stop | Head of customer operations |
| Finance SaaS ERP | New close process designed with finance | Close from 8 to 5 working days | Finance director |
| Merchandise planning slice | Seasonal plans move to the SaaS product | Planning support staff on the ERP fall away | Merchandising director |
| ERP switch-off | Licences end; servers removed in the final data centre wave | Licence, support and data centre costs stop | Chief information officer |

: Benefits map {#tbl-benefits-map}

# Commercial Case {#sec-commercial_case}

Order and stock are built by the commerce and supply chain domain teams. The finance and procurement SaaS ERP is implemented by a system integrator under a fixed-scope contract with architecture clauses; the merchandise planning product is bought by subscription.

| Purchase | Route | Term that protects the case |
| :--- | :--- | :--- |
| Finance and procurement SaaS ERP and its integrator | Two-stage tender in 2026 | Architecture clauses signed with the contract; payment by accepted review point and rehearsal, not by date; the retailer may stop after the design |
| Merchandise planning SaaS | Direct tender, January to March 2026 | Export of all plans in a documented format; yearly term |
| Legacy ERP support | Renewal each June | One month's notice from January 2028, so that support can end with the switch-off |

: Purchases {#tbl-purchases}

The legacy ERP is under one licence contract. It cannot be reduced slice by slice, so licence fees end at switch-off; support staff, infrastructure and the work outside IT fall as each slice leaves.

# Financial Case {#sec-financial_case}

Spend peaks at about EUR 10.7 million in the third year, or EUR 12.8 million with optimism bias, below the budget ceiling of EUR 15 million a year [@erp-assumptions].

| EUR million | 2025–26 | 2026–27 | 2027–28 | 2028–29 | 2029–30 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| New spend | 9.0 | 8.9 | 10.7 | 9.5 | 9.5 |
| Legacy costs avoided | 0.0 | 1.6 | 4.4 | 19.5 | 20.8 |
| Net effect on the budget | −9.0 | −7.3 | −6.3 | 10.0 | 11.3 |

: Effect on the budget, first five years, before optimism bias {#tbl-budget}

Of the new spend, EUR 20.5 million is build cost in the first three years; the rest is subscriptions, platform run cost and staff. Support savings start as each slice is switched off, data centre savings when the final wave completes, and the close-time reduction after the second quarter on the new finance system [@erp-handbook-19-6].

The EUR 20.5 million is released in four steps. The money for finding out, such as a tender or a design, comes before a gate; the money for building comes after it.

| Release | When | What it pays for | EUR million | Gate |
| :--- | :--- | :--- | ---: | :--- |
| 1 | Now | Decoupling (2.0), order and stock slice (9.0), tender and basic set-up of the planning product (1.0) | 12.0 | This business case |
| 2 | June 2026 | Configuring and loading the planning product | 1.5 | Direct interfaces at 11 or fewer |
| 3 | October 2026 | Finance slice: contract and solution design, to February 2027 | 1.0 | Slice 1 live with signed reconciliations (fallback below) |
| 4 | February 2027 | Finance slice: build, migration and rehearsals | 6.0 | Slice 1 through one peak season (fallback below), and the solution design passed on 12 February 2027 |

: Releases of the build budget [@erp-assumptions] {#tbl-releases}

The finance integrator signs in October 2026, before the peak season has tested slice 1. The contract therefore lets the retailer stop at the solution design review and pay for the design only.

**If slice 1 moves to January 2027.** Its first peak season would then be the end of 2027, too late to wait for before the finance build. Releases 3 and 4 get other gates [@erp-assumptions]:

- **Release 3** still goes out in October 2026 if the August rehearsal of slice 1 was signed with no unexplained break. That is the case when only the Vantmoor moves are late.
- **Release 4** moves from 12 February to 15 March 2027. By then slice 1 must have run for six weeks, closed February with signed reconciliations, and held its design load of 2,000 order, stock and till events a second for an hour in a load test. The finance build then ends on 15 October 2027 and not on 17 September. The rehearsals lose a month, and the parallel closes and the cutover on 1 April 2028 keep their dates.
- **If the August rehearsal was not signed**, release 3 waits until slice 1 is live, and the finance slice starts about four months late. It cannot make 1 April 2028. The next quarter starts on 1 July, so the quarter of extended support is bought, and the switch-off and the final data centre wave move to the end of September 2028. The six-month slip in @tbl-sensitivity is the upper bound of that cost.

A load test is weaker evidence than a real peak. With this fallback the finance director commits EUR 6.0 million before slice 1 has been through one.

# Management Case {#sec-management_case}

The finance director sponsors the programme; the chief architect chairs its design authority. Benefits are tracked by the finance sponsor against the benefits map. The architecture team reports the bridge register and the interface count every month, because they are the leading indicators that the switch-off, and the benefits that depend on it, will happen [@erp-handbook-19-6]. Each slice is rehearsed at least three times with a reconciliation signed by the business data owner [@erp-handbook-19-6].

| Milestone | Planned | Stop or replan if |
| :--- | :--- | :--- |
| Direct interfaces at 11 | June 2026 | Above 30 in March 2026 |
| Order and stock live | September 2026 | Not ready at the go/no-go of 21 September, or the Vantmoor moves of that month late: 30 and 31 January 2027, after peak and the year-end close, with the fallback gates for releases 3 and 4 |
| Merchandise planning live | May 2027 | Next season's plans not reconciled |
| Finance and procurement live | 1 April 2028 | Two rehearsals or a parallel close with unexplained breaks |
| ERP switched off | End of May 2028 | The finance director decides by 31 March 2028 whether to reserve a quarter of extended support; it is used if finance is not live by 1 May |

: Milestones and their thresholds [@erp-assumptions] {#tbl-milestones}

| Risk | Owner | Response |
| :--- | :--- | :--- |
| The finance cutover slips past June 2028 | Finance director | From 1 April there are two months to the switch-off and three to the end of support; a move to 1 May leaves one and two, and the May close is then checked against the archive only. A quarter's extended support is priced in the vendor contract |
| Domain teams cannot staff two new services | Commerce domain architect | Teams named and on call by July 2026, or slice 1 moves after peak |
| Two programmes change the ERP in September 2026: the Vantmoor integration brings its ledger on 1 September and its last stores on 7 September | Finance director | One calendar for both programmes; slice 1 cuts over last in the month |
| Hidden interfaces appear during decoupling | Chief architect | Network flow capture before each move; monthly count |

: Main risks {#tbl-risks}
