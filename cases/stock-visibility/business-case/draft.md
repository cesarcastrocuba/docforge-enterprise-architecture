# Business Case: Single Stock View

*Five Case Model, outline business case for the stock visibility epic*

2024-04-19
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere Retail Group asks the investment committee to fund the single stock view: a stock data product fed by events and change data capture from the ERP, the Stock Availability API, and the order orchestration rules that use them [1]. It is the only option that meets every critical success factor, and it has the highest net present value of the short list. The committee is asked to fund it as an epic, starting with a minimum viable product in one region of 30 stores, with the full rollout released on evidence [1]. All amounts are illustrative [2].

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The strategy sets the goal of competing on delivery reliability and stock availability, with the outcome of promising 80% of online orders from a single stock view [1]. Stock data is split between the ERP, store systems and the warehouse system; 6.5% of online orders are cancelled for unavailable stock, and order orchestration is at maturity 1 [1].

<a id="tbl-spending-objectives"></a>**Table 1.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Promise online orders from one view of stock | Share of online orders promised from the single stock view | 80% | 2025-12-31 |
| SO-2 | Stop cancelling orders for stock that does not exist | Online orders cancelled for unavailable stock | Below 3% | 2025-12-31 |
| SO-3 | Deliver ship-from-store orders faster | Ship-from-store lead time from placement to delivery | Under 30 hours | 2025-12-31 |

The investment crosses the commerce and supply chain value streams, so it is decided by the investment committee rather than by one value stream's budget [1]. The main dependency is the ERP's change data capture; the main risk is that store staff do not trust the new stock figures.

<a id="sec-economic_case"></a>

# Economic Case

<a id="tbl-critical-success-factors"></a>**Table 2.** Critical success factors

| ID | Critical success factor | Description |
| :--- | :--- | :--- |
| CSF-1 | **Strategic fit and business needs** | Serves the goal of competing on delivery reliability and stock availability |
| CSF-2 | **Potential value for money** | Maximises net value against business as usual over five years |
| CSF-3 | **Supplier capacity and capability** | The internal teams or the market can deliver it |
| CSF-4 | **Potential affordability** | Fits the commerce and supply chain portfolio budgets |
| CSF-5 | **Potential achievability** | Does not deepen dependence on the ERP |

Six options were on the long list. Four were compared in detail [1]; extending the ERP, the SaaS order management product and outsourcing fulfilment were then discarded against the critical success factors, leaving business as usual, do minimum and the stock data product on the short list. Stock visibility is classified as differentiating, and the principle "build for differentiation" points to building [1].

<a id="tbl-options-longlist"></a>**Table 3.** Long list of options

| Option | Kind | CSFs met | Outcome |
| :--- | :--- | :--- | :--- |
| **O-1** Business as usual | Business as usual | — | Shortlisted |
| **O-2** Do minimum | Do minimum | CSF-3, CSF-4 | Shortlisted |
| **O-3** Extend the ERP stock module | Less ambitious | CSF-1, CSF-2, CSF-3, CSF-4 | Discarded: Fails achievability: deepens dependence on an ERP that reaches end of support within four years |
| **O-4** SaaS order management with its own stock service | More ambitious | CSF-1, CSF-3, CSF-5 | Discarded: Fails value for money and affordability: highest five-year cost once integration and per-order fees are counted |
| **O-5** Stock data product | Preferred way forward | All | Shortlisted |
| **O-6** Outsource fulfilment to a partner | Other | CSF-3 | Discarded: Fails strategic fit: stores would no longer fulfil online orders |

Costs and benefits are incremental to business as usual, over six years from 2024. Costs include the data product team, the event streaming platform's allocated cost, ERP change data capture licences, store edge changes and, for the SaaS option, integration and per-order fees [1]. Benefits are fewer cancellations, faster delivery, lower safety stock and less manual stock correction.

<a id="tbl-economic-appraisal"></a>**Table 4.** Economic appraisal of the short list (discounted at 3.5%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-5 Stock data product** | 8,328 | 14,322 | 5,994 | 1.72 |
| O-1 Business as usual | 0 | 0 | 0 | — |
| O-2 Do minimum | 5,158 | 2,709 | -2,449 | 0.53 |

The SaaS option has a low first-year cost but the highest five-year cost once integration and per-order fees are included [1]. Extending the ERP is rejected because the ERP reaches end of support within four years and the option would deepen dependence on it [1].

<a id="tbl-benefits-map"></a>**Table 5.** Benefits map

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| Stock data product | Promise from one stock view | Fewer cancellations | Head of customer operations |
| Stock Availability API | Ship from store | Faster delivery | Head of customer operations |
| Orchestration rules | Source from the nearest location with stock | Lower safety stock | Supply chain director |
| Store dashboards | Staff trust the figures | Less manual correction | Head of stores |

<a id="sec-commercial_case"></a>

# Commercial Case

The stock data product and the orchestration rules are built by internal teams. ERP change data capture is licensed from the ERP vendor's partner; the event streaming platform is already in place. The SaaS order management product stays an option for order capture capabilities that are not differentiating, not for stock [1].

<a id="sec-financial_case"></a>

# Financial Case

The epic is funded from the portfolio, not as a project: the minimum viable product first, then the full rollout when the leading indicators hold. A contingency is held in the epic; after the minimum viable product the stock data product becomes a persistent product of the supply chain domain, funded as a product [1].

<a id="sec-management_case"></a>

# Management Case

The chief operating officer is the senior responsible owner. Leading indicators (share of orders promised from the single view, data freshness) are reviewed monthly; lagging indicators (cancellations, delivery lead time) quarterly, comparing stores in the first region with stores not yet migrated [1]. Each benefit has an owner and a baseline.

What happened: in the minimum viable product, 70% of orders were promised from the single view, but cancellations fell less than expected because store staff kept manual buffers. Cycle counting and store dashboards were added from the epic's contingency before the full rollout. After full rollout, 84% of online orders were promised from the single view and cancellations fell from 6.5% to 2.1% [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.6: Funding and tracking the single stock view*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
2. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
