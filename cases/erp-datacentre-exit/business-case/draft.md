---
title: "Business Case: Retiring the Legacy ERP"
doc_type: "business-case"
subtitle: "Five Case Model, outline business case"
proposal: "Retire the legacy ERP in three slices and switch it off within its end of support"
stage: "obc"
sponsor: "Chief financial officer"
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

Quillmere Retail Group asks the investment committee to fund the retirement of its legacy ERP in three slices: order and stock built on the retailer's platforms, merchandise planning and finance and procurement moved to SaaS products, and the ERP switched off in month 34, within its end of support [@erp-handbook-19-6]. Over ten years it is the only short-listed option with a positive net present value. It counts the ERP's full cost, including the 35% outside the IT budget [@erp-handbook-19-6]. Amounts are illustrative and consistent with the TCO [@erp-assumptions].

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open; extended support costs rise each year [@erp-handbook-19-6]. Order and stock are differentiating capabilities; finance and procurement are parity [@erp-handbook-19-6].

<!-- spending-objectives -->

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

Costs and benefits are incremental to retaining the ERP, over ten years from July 2025. Costs are the new spend: decoupling, building the order and stock slice, implementing and subscribing to the two SaaS products, the new platform and its staff, and the parallel closes. Benefits are the legacy costs avoided: licences and extended support, infrastructure, legacy staff, and the reconciliation, workarounds and spreadsheets outside the IT budget. From year 6 the benefits are held flat, without the further growth of extended support.

<!-- economic-appraisal -->

Over the five-year horizon of the TCO the three slices cost about the same as retaining; over ten years they are clearly better, and retaining is not a lasting option because the data centre cannot close [@erp-handbook-19-6].

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| APIs in front of the ERP | Consumers use Orders, Stock Availability and finance APIs | Slices can move without breaking consumers | Chief architect |
| Order and stock slice | Orders and stock leave the ERP | Store workarounds and stock spreadsheets stop | Head of customer operations |
| Finance SaaS ERP | New close process designed with finance | Close from 8 to 5 working days | Chief financial officer |
| ERP switch-off | Licences end; servers removed in the final data centre wave | Licence, support and data centre costs stop | Chief information officer |

: Benefits map {#tbl-benefits-map}

# Commercial Case {#sec-commercial_case}

Order and stock are built by the commerce and supply chain domain teams. The finance and procurement SaaS ERP is implemented by a system integrator under a fixed-scope contract with architecture clauses; the merchandise planning product is bought by subscription. Licences of the legacy ERP end at switch-off, not before.

# Financial Case {#sec-financial_case}

Spend peaks at about EUR 10.7 million in year 3, below the transformation budget's ceiling. Licence and support savings start when each slice is switched off, data centre savings when the final wave completes, and the close-time reduction after the second quarter on the new finance system [@erp-handbook-19-6].

# Management Case {#sec-management_case}

The chief financial officer sponsors the programme; the chief architect chairs its design authority. Benefits are tracked by the finance sponsor against the benefits map. The architecture team reports the bridge register and the interface count every month, because they are the leading indicators that the switch-off, and the benefits that depend on it, will happen [@erp-handbook-19-6]. Each slice is rehearsed at least three times with a reconciliation signed by the business data owner [@erp-handbook-19-6].
