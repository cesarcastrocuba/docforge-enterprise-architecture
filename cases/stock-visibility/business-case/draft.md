---
title: "Business Case: Single Stock View"
doc_type: "business-case"
subtitle: "Five Case Model, outline business case for the stock visibility epic"
proposal: "Build the stock data product, the Stock Availability API and the order orchestration rules that use them"
stage: "obc"
sponsor: "Chief operating officer"
currency: "EUR thousand"
discount_rate: 3.5
version: "1.1.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2024-04-19"
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Head of customer operations"
    - "Finance business partner, commerce"
    - "Supply chain domain architect"
  approvers:
    - "Investment committee"
  history:
    - version: "1.0.0"
      date: "2024-03-22"
      author: "Chief architect"
      changes: "Options, five-year costs and benefits map for the investment committee"
    - version: "1.1.0"
      date: "2024-04-19"
      author: "Chief architect"
      changes: "Funding as an epic: minimum viable product in one region of 30 stores, full rollout released on evidence"
---

# Executive Summary {#sec-executive_summary}

Quillmere Retail Group asks the investment committee to fund the single stock view: a stock data product fed by events and change data capture from the ERP, the Stock Availability API, and the order orchestration rules that use them [@stock-handbook-17-6]. It is the only option that meets every critical success factor, and it has the highest net present value of the short list. The committee is asked to fund it as an epic, starting with a minimum viable product in one region of 30 stores, with the full rollout released on evidence [@stock-handbook-17-6]. All amounts are illustrative [@stock-assumptions].

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The strategy sets the goal of competing on delivery reliability and stock availability, with the outcome of promising 80% of online orders from a single stock view [@stock-handbook-17-6]. Stock data is split between the ERP, store systems and the warehouse system; 6.5% of online orders are cancelled for unavailable stock, and order orchestration is at maturity 1 [@stock-handbook-17-6].

<!-- spending-objectives -->

The investment crosses the commerce and supply chain value streams, so it is decided by the investment committee rather than by one value stream's budget [@stock-handbook-17-6]. The main dependency is the ERP's change data capture; the main risk is that store staff do not trust the new stock figures.

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

Six options were on the long list. Four were compared in detail [@stock-handbook-17-6]; extending the ERP, the SaaS order management product and outsourcing fulfilment were then discarded against the critical success factors, leaving business as usual, do minimum and the stock data product on the short list. Stock visibility is classified as differentiating, and the principle "build for differentiation" points to building [@stock-handbook-17-6].

<!-- options-longlist -->

Costs and benefits are incremental to business as usual: the build year 2024 (year 0) and five years of operation. Costs include the data product team, the event streaming platform's allocated cost, ERP change data capture licences, store edge changes and, for the SaaS option, integration and per-order fees [@stock-handbook-17-6]. Benefits are fewer cancellations, faster delivery, lower safety stock and less manual stock correction.

<!-- economic-appraisal -->

The SaaS option has a low first-year cost but the highest five-year cost once integration and per-order fees are included [@stock-handbook-17-6]. Extending the ERP is rejected because the ERP reaches end of support within four years and the option would deepen dependence on it [@stock-handbook-17-6].

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| Stock data product | Promise from one stock view | Fewer cancellations | Head of customer operations |
| Stock Availability API | Ship from store | Faster delivery | Head of customer operations |
| Orchestration rules | Source from the nearest location with stock | Lower safety stock | Supply chain director |
| Stock events from every store | Staff stop correcting stock by hand | Less manual correction | Store operations director |

: Benefits map {#tbl-benefits-map}

From year 2 the preferred option brings about EUR 3.6 million a year. The estimate starts from EUR 364 million of online revenue, 14% of the group's EUR 2.6 billion [@stock-assumptions]:

| Benefit | How it is estimated | A year |
| :--- | :--- | ---: |
| Fewer cancellations | 3.5 points fewer cancelled orders (6.5% to 3%) are worth EUR 12.7 million of sales; 40% of those customers do not buy a replacement from Quillmere; 30% contribution margin | EUR 1.53 million |
| Faster delivery | 0.5% more online orders at a 30% contribution margin | EUR 0.55 million |
| Lower safety stock | EUR 10.5 million less stock at a 9% carrying cost | EUR 0.95 million |
| Less manual correction | 2.5 hours a week in each of 180 stores at EUR 25 an hour | EUR 0.59 million |

: Yearly benefits of the stock data product from year 2 {#tbl-benefit-estimate}

Three tests show what the result depends on:

| Test | Net present value |
| :--- | ---: |
| Base case | EUR 6.0 million |
| Every benefit arrives one year later | EUR 2.6 million |
| Benefits 25% lower in every year | EUR 2.4 million |
| Cancellations do not fall at all | About zero |

: Sensitivity of the preferred option {#tbl-sensitivity}

The last row is the reason the rollout is not released on the share of orders promised from the single view alone: that share can rise while cancellations stay where they are, and the case then only breaks even.

# Commercial Case {#sec-commercial_case}

The stock data product and the orchestration rules are built by internal teams. ERP change data capture is licensed from the ERP vendor's partner; the event streaming platform is already in place. The SaaS order management product stays an option for order capture capabilities that are not differentiating, not for stock [@stock-handbook-17-6].

# Financial Case {#sec-financial_case}

The epic is funded from the portfolio, not as a project: the minimum viable product first, then the full rollout when the leading indicators hold. The first-year request is EUR 2.4 million: EUR 2.2 million of cost in year 0 and a contingency of EUR 0.2 million held in the epic. The order orchestration increment (EUR 3.6 million) and marketplace integration (EUR 1.4 million) are separate items of the same first-year budget of EUR 7.4 million [@stock-assumptions]; only the sourcing rules that read the stock view are paid for here. After the minimum viable product the stock data product becomes a persistent product of the supply chain domain, funded as a product [@stock-handbook-17-6].

# Management Case {#sec-management_case}

The chief operating officer is the senior responsible owner. Leading indicators (share of orders promised from the single view, data freshness) are reviewed monthly; lagging indicators (cancellations, delivery lead time) quarterly, comparing stores in the first region with stores not yet migrated [@stock-handbook-17-6]. Each benefit has an owner and a baseline.

The investment committee releases the full rollout at a review planned for early November 2024, after eight weeks in the region: first to about 100 stores before the December peak, then to the rest by March 2025. It asks for three results [@stock-assumptions]:

| Evidence from the region | Release the rollout when | Otherwise |
| :--- | :--- | :--- |
| Online orders promised from the single view | At least 70% | Extend the region by one quarter |
| Freshness of store sales | 60 seconds at the 95th percentile, four weeks in a row | No new store joins until it holds |
| Cancellations for unavailable stock | Falling faster than in stores outside the region | Find the cause first; the contingency pays for the correction |

: Conditions for releasing the full rollout {#tbl-release}
