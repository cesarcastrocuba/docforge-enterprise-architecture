# Application Portfolio Assessment: Order-to-Delivery Estate

*TIME assessment of the applications that capture, orchestrate, fulfil and support orders*

2024-10-18
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

The third goal of Quillmere's strategy is to cut technology cost per order by 20% in three years, and application run cost is the largest part of technology cost [1]. The chief information officer asked for a rationalization plan the executive team could approve with the next budget. This document is the part of that plan for the **order-to-delivery estate**: the 37 applications that capture, orchestrate, pay for, fulfil and support customer orders, and the merchandising, data and integration applications they depend on.

All 150 applications were assessed with the same method and calibrated across domains; across the whole portfolio the dispositions are 31 invest, 64 tolerate, 27 migrate and 28 eliminate [1]. The ERP is excluded: its replacement is a separate programme. The acquired retailer's applications are assessed after Day 1. Application names, scores and costs are illustrative [2].

This document follows [Gartner TIME model](https://www.gartner.com/en/information-technology/glossary/time-tolerate-invest-migrate-eliminate) and [TOGAF Standard, 10th Edition, Application Portfolio Catalog](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-method"></a>

# Method

The method follows the Gartner TIME model. Each application is scored from 1 to 5 on business value and on technical fit, and the disposition follows from a threshold of 3:

<a id="tbl-portfolio-rule"></a>**Table 1.** The rule that derives TIME from the two scores

| Business value | Technical fit | TIME decision |
| :--- | :--- | :--- |
| 3 or more | 3 or more | Invest |
| 3 or more | below 3 | Migrate |
| below 3 | 3 or more | Tolerate |
| below 3 | below 3 | Eliminate |

**Business value** is judged against the capability the application realizes in the capability map: how important the capability is to the strategy, how many users depend on it, and whether another application already does the same. **Technical fit** is judged against the target: supported technology for the next three years, ability to move out of the data centre, integration through published APIs and events, and security posture [1].

Owners scored their applications; architects calibrated the scores in one session per domain, then across domains, so that a 4 in commerce means what a 4 in finance means. Annual cost is full cost: hosting, licences, support contracts and the engineering time spent keeping the application running, allocated by the cost model [1]. Dispositions were then adjusted for contract dates and strategic importance; where an adjustment was made, the reason is recorded below.

<a id="sec-catalog"></a>

# Application Catalog

<a id="tbl-portfolio-catalog"></a>**Table 2.** Application catalog

| ID | Application | Owner | Capability | Lifecycle |
| :--- | :--- | :--- | :--- | :--- |
| call-centre-order-tool | Call-Centre Order Tool | Customer service | order-capture | retiring |
| carrier-gateway | Carrier Gateway | Logistics | carrier-management | active |
| checkout | Checkout | Commerce | order-capture | active |
| crm | CRM | Customer service | customer-profile | active |
| customer-identity | Customer Identity Service | Commerce | customer-identity | active |
| data-warehouse | Data Warehouse | Data and analytics | marketing-analytics | active |
| delivery-slot-booking | Delivery Slot Booking | Logistics | last-mile | active |
| file-transfer-hub | File Transfer Hub | Integration | application-data-management | active |
| forecasting-tool | Forecasting Tool | Supply chain | demand-forecasting | active |
| gift-card-system | Gift Card System | Finance | order-payment | active |
| legacy-promotions-tool | Legacy Promotions Tool | Commercial | promotion-execution | retiring |
| locker-service | Click-and-Collect Lockers | Store operations | store-fulfilment | active |
| loyalty-platform | Loyalty Platform | Marketing | loyalty-management | active |
| marketplace-connector | Marketplace Connector | Commerce | order-capture | retiring |
| merch-planning-suite | Merchandise Planning Suite | Merchandising | assortment-planning | active |
| message-service | Customer Message Service | Marketing | customer-communication | active |
| mobile-app | Mobile App | Commerce | customer-identity | active |
| order-orchestration | Order Orchestration Service | Commerce | order-orchestration | planned |
| order-status-notifier | Order Status Notifier | Commerce | customer-order-service | retiring |
| payment-service | Payment Service | Finance | order-payment | active |
| pim | PIM | Merchandising | product-information | active |
| price-engine | Price Engine | Commercial | price-setting | active |
| promotion-engine | Promotion Engine | Commercial | promotion-execution | active |
| reporting-tool-a | Reporting Tool A | Data and analytics | performance-management | active |
| reporting-tool-b | Reporting Tool B | Data and analytics | performance-management | retiring |
| returns-portal | Returns Portal | Store operations | returns-management | active |
| service-bus | Enterprise Service Bus | Integration | application-data-management | active |
| space-planning-tool | Space Planning Tool | Merchandising | range-space | active |
| stock-data-product | Stock Data Product | Supply chain | stock-visibility | planned |
| store-dashboard | Legacy Store Dashboard | Store technology | performance-management | retiring |
| store-picking-app | Store Picking App | Store technology | store-fulfilment | active |
| store-pos | Store POS | Store technology | order-capture | active |
| store-stock-system | Store Stock System | Store technology | stock-visibility | active |
| supplier-portal | Supplier Portal | Purchasing | supplier-collaboration | active |
| tms | Transport Management System | Logistics | transport-management | active |
| web-shop | Web Shop | Commerce | order-capture | active |
| wms | Warehouse Management System | Logistics | warehouse-operations | active |

<a id="tbl-portfolio-assessment"></a>**Table 3.** Application assessment

| ID | Business value | Technical fit | Annual cost | Users | TIME |
| :--- | :---: | :---: | ---: | ---: | :--- |
| call-centre-order-tool | 2 | 2 | €260,000.00 | 310 | Eliminate |
| carrier-gateway | 4 | 3 | €140,000.00 | 90 | Invest |
| checkout | 5 | 4 | €640,000.00 | 2,400,000 | Invest |
| crm | 3 | 2 | €720,000.00 | 540 | Migrate |
| customer-identity | 4 | 4 | €170,000.00 | 2,900,000 | Invest |
| data-warehouse | 3 | 2 | €820,000.00 | 400 | Migrate |
| delivery-slot-booking | 3 | 2 | €110,000.00 | 420,000 | Migrate |
| file-transfer-hub | 2 | 1 | €95,000.00 | 0 | Eliminate |
| forecasting-tool | 4 | 2 | €340,000.00 | 60 | Migrate |
| gift-card-system | 2 | 3 | €90,000.00 | 6,200 | Tolerate |
| legacy-promotions-tool | 2 | 1 | €180,000.00 | 12 | Eliminate |
| locker-service | 2 | 3 | €70,000.00 | 38 | Tolerate |
| loyalty-platform | 3 | 2 | €450,000.00 | 1,800,000 | Migrate |
| marketplace-connector | 2 | 1 | €210,000.00 | 40 | Eliminate |
| merch-planning-suite | 4 | 2 | €690,000.00 | 95 | Migrate |
| message-service | 4 | 4 | €120,000.00 | 2,900,000 | Invest |
| mobile-app | 4 | 3 | €380,000.00 | 610,000 | Invest |
| order-orchestration | 5 | 4 | €520,000.00 | 350 | Invest |
| order-status-notifier | 2 | 2 | €60,000.00 | 0 | Eliminate |
| payment-service | 5 | 4 | €330,000.00 | 2,400,000 | Invest |
| pim | 4 | 3 | €420,000.00 | 180 | Invest |
| price-engine | 5 | 3 | €360,000.00 | 70 | Invest |
| promotion-engine | 4 | 3 | €240,000.00 | 85 | Invest |
| reporting-tool-a | 2 | 3 | €160,000.00 | 650 | Tolerate |
| reporting-tool-b | 2 | 2 | €140,000.00 | 210 | Eliminate |
| returns-portal | 3 | 3 | €150,000.00 | 300,000 | Invest |
| service-bus | 2 | 3 | €310,000.00 | 0 | Tolerate |
| space-planning-tool | 2 | 3 | €130,000.00 | 25 | Tolerate |
| stock-data-product | 5 | 4 | €410,000.00 | 0 | Invest |
| store-dashboard | 2 | 2 | €75,000.00 | 19 | Eliminate |
| store-picking-app | 3 | 3 | €95,000.00 | 2,900 | Invest |
| store-pos | 5 | 3 | €1,180,000.00 | 6,200 | Invest |
| store-stock-system | 4 | 2 | €610,000.00 | 6,200 | Migrate |
| supplier-portal | 3 | 2 | €200,000.00 | 1,100 | Migrate |
| tms | 3 | 3 | €290,000.00 | 120 | Invest |
| web-shop | 4 | 2 | €890,000.00 | 2,400,000 | Migrate |
| wms | 4 | 3 | €980,000.00 | 1,400 | Invest |

<a id="sec-time_assessment"></a>

# TIME Assessment

<a id="tbl-portfolio-time"></a>**Table 4.** TIME matrix

| Business value / Technical fit | Strong fit (3-5) | Weak fit (1-2) |
| :--- | :--- | :--- |
| High value (3-5) | **Invest**: Carrier Gateway, Checkout, Customer Identity Service, Customer Message Service, Mobile App, Order Orchestration Service, Payment Service, PIM, Price Engine, Promotion Engine, Returns Portal, Stock Data Product, Store Picking App, Store POS, Transport Management System, Warehouse Management System | **Migrate**: CRM, Data Warehouse, Delivery Slot Booking, Forecasting Tool, Loyalty Platform, Merchandise Planning Suite, Store Stock System, Supplier Portal, Web Shop |
| Low value (1-2) | **Tolerate**: Gift Card System, Click-and-Collect Lockers, Reporting Tool A, Enterprise Service Bus, Space Planning Tool | **Eliminate**: Call-Centre Order Tool, File Transfer Hub, Legacy Promotions Tool, Marketplace Connector, Order Status Notifier, Reporting Tool B, Legacy Store Dashboard |

<a id="sec-cost_by_quadrant"></a>

# Cost by Quadrant

<a id="tbl-portfolio-cost"></a>**Table 5.** Annual cost per quadrant

| TIME quadrant | Applications | Annual cost |
| :--- | ---: | ---: |
| Invest | 16 | €6,425,000.00 |
| Migrate | 9 | €4,830,000.00 |
| Tolerate | 5 | €760,000.00 |
| Eliminate | 7 | €1,020,000.00 |
| **Total** | **37** | **€13,035,000.00** |

Invest applications take about half of the estate's EUR 13.0 million run cost; migrate applications take about 37%, which is where most of the change effort of the next three years goes. Eliminate applications cost about EUR 1.0 million a year, the saving the first two waves can confirm [2].

<a id="sec-score_rationale"></a>

# Score Rationale

The scores behind every decision other than Invest, with the reason the portfolio forum accepted:

<a id="tbl-score-rationale"></a>**Table 6.** Rationale for decisions other than Invest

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

The order capture target is two applications, the checkout and the store point of sale [1]; the marketplace connector and the call-centre tool go as the Orders API and the order orchestration service reach their channels.

[Figure 1](#fig-order-layers) shows the order-to-delivery estate in ArchiMate layers today: the two order management capabilities, the four applications that capture orders (the two retiring ones drawn as one box), the orchestration service that is replacing the ERP's sourcing, and the platforms beneath them. The two retiring tools are the marketplace connector and the call-centre order tool; the ERP is left out of the view.

<a id="fig-order-layers"></a>

![In the strategy layer, the Order Capture and Order Orchestration capabilities. In the business layer, the order process, which realizes both capabilities. In the application layer, the checkout, the store point of sale and the two retiring tools (marketplace connector and call-centre order tool) serve the order process, as does the order orchestration service. In the technology layer, the developer platform serves the checkout and the orchestration service, and the store edge platform serves the point of sale.](draft_files/diagram-1.svg)

Figure 1. Layered view diagram: Order to delivery, from capabilities to technology

In the target the retiring box is gone and every channel captures orders through the checkout or the point of sale.

<a id="sec-recommendations"></a>

# Recommendations

Remove whole applications in waves, protect the invest applications, and keep the savings with two funding rules. The recommendations follow from three analyses, the waves below and the rules the executive team approved.

<a id="sec-opportunities"></a>

## Opportunities

Three analyses turned scores into changes [1]:

- **Redundancy.** Across the portfolio, 11 capabilities are supported by three or more applications. In this estate: Order Capture (four applications), Performance Management (three reporting tools) and Customer Communication (the message service, the order status notifier and the campaign platform).
- **Low use.** Nine applications in the portfolio have fewer than 20 active users; here the legacy promotions tool and the legacy store dashboard.
- **Technology risk.** 19 applications run on technology that reaches end of support within three years; here the web shop, the merchandise planning suite and the file transfer hub.

<a id="sec-funding_rules"></a>

## Funding rules

The executive team approved two rules with this plan [1]:

1. **Eliminate applications receive no new features**, only safety and compliance fixes.
2. **Each wave's run savings are confirmed by finance** before they are reported.

Finance's proposal of a uniform 10% cut in every application's budget was rejected: it would have degraded invest applications as much as eliminate ones, removed no application, and the cost would have returned. A single replacement programme for all order applications was rejected too, as too risky alongside the ERP replacement [1].

<a id="sec-risks"></a>

## Risks

| Risk | Mitigation |
| :--- | :--- |
| An unregistered interface breaks when an application is switched off | Interfaces harvested from servers and file transfers before every switch-off; a listening period with the old interface logged |
| Owners keep requesting features for eliminate applications | Funding rule 1; the portfolio forum rejects such requests by default |
| Savings are claimed before infrastructure is removed | A wave closes only with infrastructure removed and finance's confirmation |
| Migrate applications become tolerate by delay | Each migrate application has a target date in the roadmap and is reviewed quarterly |

When the legacy promotions tool was switched off in wave 1, a weekly price file to the marketplace connector stopped, and marketplace prices were not updated for a week. The interface had never been registered, because it was a file transfer set up years earlier. The file was restored from the pricing application, and file transfers were added to interface harvesting [1].

<a id="sec-roadmap_link"></a>

# Roadmap Link

Changes are grouped into three waves aligned with the transition architectures of the unified commerce vision, each with a case, its dependencies and a decommissioning owner [1]:

<a id="tbl-waves"></a>**Table 8.** Waves of the order-to-delivery estate

| Wave | When | Applications removed or replaced | Depends on | Decommissioning owner |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 2024 Q4 to 2025 Q2 | Legacy promotions tool, order status notifier, legacy store dashboard, Reporting Tool B | Message service and Reporting Tool A take over their users | Each application's owner |
| 2 | 2025 Q2 to 2025 Q4 | Marketplace connector, call-centre order tool, file transfer hub | Orders API and order orchestration live for every channel | Head of e-commerce |
| 3 | 2026 | Data warehouse, merchandise planning suite on-premises, store stock system in its current form | Lakehouse; ERP slice 2; stock events from stores | Chief information officer |

A wave closes when the application is switched off **with its infrastructure removed**, and finance confirms the run saving; a switched-off application whose servers still run does not count.

<a id="sec-reporting"></a>

## Portfolio health reporting

Four measures go to the quarterly executive report, with confirmed savings per wave [1]: the number of applications; the share of run cost on eliminate and migrate applications; applications on unsupported technology; and capabilities with three or more applications. Scores are re-assessed once a year before the portfolio cycle, and when an application changes significantly.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd
2. DocForge enterprise architecture examples (2026). *Portfolio rationalization case: illustrative assumptions (cases/portfolio-rationalization/assumptions.yaml)*.
