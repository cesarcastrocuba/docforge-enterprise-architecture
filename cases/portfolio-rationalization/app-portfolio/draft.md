---
title: "Application Portfolio Assessment: Order-to-Delivery Estate"
subtitle: "TIME assessment of the applications that capture, orchestrate, fulfil and support orders"
doc_type: app-portfolio
organisation: "Quillmere Retail Group"
version: "1.1.0"
status: "Approved"
owner: "Chief architect"
currency: "EUR"
language: en
date: "2024-10-18"
data:
  applications: "data/applications.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Application owners"
    - "Finance business partner, technology"
    - "Portfolio forum"
  approvers:
    - "Chief information officer"
  history:
    - version: "1.0.0"
      date: "2024-06-28"
      author: "Enterprise architecture team"
      changes: "First assessment of the order-to-delivery estate, calibrated with the other domains"
    - version: "1.1.0"
      date: "2024-10-18"
      author: "Enterprise architecture team"
      changes: "Waves with decommissioning owners; funding rules approved by the executive team; lesson from the promotions tool switch-off"
---

# Purpose and Scope {#sec-purpose_and_scope}

The third goal of Quillmere's strategy is to cut technology cost per order by 20% in three years, and application run cost is the largest part of technology cost [@port-handbook-11-7]. The chief information officer asked for a rationalization plan the executive team could approve with the next budget. This document is the part of that plan for the **order-to-delivery estate**: the 37 applications that capture, orchestrate, pay for, fulfil and support customer orders, and the merchandising, data and integration applications they depend on.

All 150 applications were assessed with the same method and calibrated across domains; across the whole portfolio the dispositions are 31 invest, 64 tolerate, 27 migrate and 28 eliminate [@port-handbook-11-7]. The ERP is excluded: its replacement is a separate programme. The acquired retailer's applications are assessed after Day 1. Application names, scores and costs are illustrative [@port-assumptions].

<!-- standards -->

# Method {#sec-method}

The method follows the Gartner TIME model. Each application is scored from 1 to 5 on business value and on technical fit, and the disposition follows from a threshold of 3:

| Business value | Technical fit | TIME decision |
| :--- | :--- | :--- |
| 3 or more | 3 or more | Invest |
| 3 or more | below 3 | Migrate |
| below 3 | 3 or more | Tolerate |
| below 3 | below 3 | Eliminate |

: The rule that derives TIME from the two scores {#tbl-portfolio-rule}

**Business value** is judged against the capability the application realizes in the capability map: how important the capability is to the strategy, how many users depend on it, and whether another application already does the same. **Technical fit** is judged against the target: supported technology for the next three years, ability to move out of the data centre, integration through published APIs and events, and security posture [@port-handbook-11-7].

Owners scored their applications; architects calibrated the scores in one session per domain, then across domains, so that a 4 in commerce means what a 4 in finance means. Annual cost is full cost: hosting, licences, support contracts and the engineering time spent keeping the application running, allocated by the cost model [@port-handbook-11-7]. Dispositions were then adjusted for contract dates and strategic importance; where an adjustment was made, the reason is recorded below.

# Application Catalog {#sec-catalog}

<!-- portfolio-catalog -->

# TIME Assessment {#sec-time_assessment}

<!-- portfolio-time -->

# Cost by Quadrant {#sec-cost_by_quadrant}

<!-- portfolio-cost -->

Invest applications take about half of the estate's EUR 13.0 million run cost; migrate applications take about 37%, which is where most of the change effort of the next three years goes. Eliminate applications cost about EUR 1.0 million a year, the saving the first two waves can confirm [@port-assumptions].

# Score Rationale {#sec-score_rationale}

The scores behind every decision other than Invest, with the reason the portfolio forum accepted:

| Application | Value | Fit | Why | Decision |
| :--- | ---: | ---: | :--- | :--- |
| Marketplace Connector | 2 | 1 | Captures orders outside orchestration; replaced by the Orders and Stock Availability APIs | Eliminate |
| Call-Centre Order Tool | 2 | 2 | Its own validation rules; agents will place orders through the checkout's APIs | Eliminate |
| Legacy Promotions Tool | 2 | 1 | Superseded by the promotion engine; kept alive by habit | Eliminate |
| File Transfer Hub | 2 | 1 | Unsupported operating system; carries files that APIs and events replace | Eliminate |
| Web Shop | 4 | 2 | High value, but an end-of-life platform; its replacement waits for a later transition | Migrate |
| Store Stock System | 4 | 2 | Reports stock once a day; must publish events to the stock data product | Migrate |
| Merchandise Planning Suite | 4 | 2 | On-premises, version near end of support; moves to its SaaS edition with the ERP | Migrate |
| Data Warehouse | 3 | 2 | Replaced by the cloud lakehouse over two years | Migrate |
| Enterprise Service Bus | 2 | 3 | Works, but no new integrations; contained while the integration platforms take over | Tolerate |
| Space Planning Tool | 2 | 3 | Few users, stable, cheap; no reason to spend on it either way | Tolerate |

: Rationale for decisions other than Invest {#tbl-score-rationale}

The order capture target is two applications, the checkout and the store point of sale [@port-handbook-11-7]; the marketplace connector and the call-centre tool go as the Orders API and the order orchestration service reach their channels.

@fig-order-layers shows the order-to-delivery estate in ArchiMate layers today: the two order management capabilities, the four applications that capture orders (the two retiring ones drawn as one box), the orchestration service that is replacing the ERP's sourcing, and the platforms beneath them. The two retiring tools are the marketplace connector and the call-centre order tool; the ERP is left out of the view.

```diagram
type: layered-view
id: fig-order-layers
title: "Order to delivery, from capabilities to technology"
alt: "In the strategy layer, the Order Capture and Order Orchestration capabilities. In the business layer, the order process, which realizes both capabilities. In the application layer, the checkout, the store point of sale and the two retiring tools (marketplace connector and call-centre order tool) serve the order process, as does the order orchestration service. In the technology layer, the developer platform serves the checkout and the orchestration service, and the store edge platform serves the point of sale."
elements:
  - {id: cap-capture, layer: strategy, kind: Capability, label: Order Capture}
  - {id: cap-orch, layer: strategy, kind: Capability, label: Order Orchestration}
  - {id: proc, layer: business, kind: Business process, label: Capture and fulfil order}
  - {id: checkout, layer: application, kind: Application component, label: Checkout}
  - {id: pos, layer: application, kind: Application component, label: Store POS}
  - {id: retiring, layer: application, kind: Application component, label: Two retiring tools}
  - {id: orch, layer: application, kind: Application component, label: Order orchestration}
  - {id: devp, layer: technology, kind: Technology service, label: Developer platform}
  - {id: edge, layer: technology, kind: Technology service, label: Store edge platform}
relations:
  - {from: proc, to: cap-capture, kind: realization}
  - {from: proc, to: cap-orch, kind: realization}
  - {from: checkout, to: proc, kind: serving}
  - {from: pos, to: proc, kind: serving}
  - {from: retiring, to: proc, kind: serving}
  - {from: orch, to: proc, kind: serving}
  - {from: devp, to: checkout, kind: serving}
  - {from: devp, to: orch, kind: serving}
  - {from: edge, to: pos, kind: serving}
```

In the target the retiring box is gone and every channel captures orders through the checkout or the point of sale.

# Recommendations {#sec-recommendations}

Remove whole applications in waves, protect the invest applications, and keep the savings with two funding rules. The recommendations follow from three analyses, the waves below and the rules the executive team approved.

## Opportunities {#sec-opportunities}

Three analyses turned scores into changes [@port-handbook-11-7]:

- **Redundancy.** Across the portfolio, 11 capabilities are supported by three or more applications. In this estate: Order Capture (four applications), Performance Management (three reporting tools) and Customer Communication (the message service, the order status notifier and the campaign platform).
- **Low use.** Nine applications in the portfolio have fewer than 20 active users; here the legacy promotions tool and the legacy store dashboard.
- **Technology risk.** 19 applications run on technology that reaches end of support within three years; here the web shop, the merchandise planning suite and the file transfer hub.

## Funding rules {#sec-funding_rules}

The executive team approved two rules with this plan [@port-handbook-11-7]:

1. **Eliminate applications receive no new features**, only safety and compliance fixes.
2. **Each wave's run savings are confirmed by finance** before they are reported.

Finance's proposal of a uniform 10% cut in every application's budget was rejected: it would have degraded invest applications as much as eliminate ones, removed no application, and the cost would have returned. A single replacement programme for all order applications was rejected too, as too risky alongside the ERP replacement [@port-handbook-11-7].

## Risks {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| An unregistered interface breaks when an application is switched off | Interfaces harvested from servers and file transfers before every switch-off; a listening period with the old interface logged |
| Owners keep requesting features for eliminate applications | Funding rule 1; the portfolio forum rejects such requests by default |
| Savings are claimed before infrastructure is removed | A wave closes only with infrastructure removed and finance's confirmation |
| Migrate applications become tolerate by delay | Each migrate application has a target date in the roadmap and is reviewed quarterly |

When the legacy promotions tool was switched off in wave 1, a weekly price file to the marketplace connector stopped, and marketplace prices were not updated for a week. The interface had never been registered, because it was a file transfer set up years earlier. The file was restored from the pricing application, and file transfers were added to interface harvesting [@port-handbook-11-7].

# Roadmap Link {#sec-roadmap_link}

Changes are grouped into three waves aligned with the transition architectures of the unified commerce vision, each with a case, its dependencies and a decommissioning owner [@port-handbook-11-7]:

| Wave | When | Applications removed or replaced | Depends on | Decommissioning owner |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 2024 Q4 to 2025 Q2 | Legacy promotions tool, order status notifier, legacy store dashboard, Reporting Tool B | Message service and Reporting Tool A take over their users | Each application's owner |
| 2 | 2025 Q2 to 2025 Q4 | Marketplace connector, call-centre order tool, file transfer hub | Orders API and order orchestration live for every channel | Head of e-commerce |
| 3 | 2026 | Data warehouse, merchandise planning suite on-premises, store stock system in its current form | Lakehouse; ERP slice 2; stock events from stores | Chief information officer |

: Waves of the order-to-delivery estate {#tbl-waves}

A wave closes when the application is switched off **with its infrastructure removed**, and finance confirms the run saving; a switched-off application whose servers still run does not count.

## Portfolio health reporting {#sec-reporting}

Four measures go to the quarterly executive report, with confirmed savings per wave [@port-handbook-11-7]: the number of applications; the share of run cost on eliminate and migrate applications; applications on unsupported technology; and capabilities with three or more applications. Scores are re-assessed once a year before the portfolio cycle, and when an application changes significantly.
