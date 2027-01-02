# Business Capability Map: Quillmere Retail Group

*What the retailer must be able to do, how mature each ability is, and where online growth needs investment*

2024-02-02
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

The board asked where the goal of doubling online sales would need investment, and nobody could answer with evidence: the strategy spoke of unified commerce, the application inventory listed about 150 systems by name, and the organization chart had separate store, online and marketplace divisions [1]. This map gives the three views one structure. It lists what Quillmere must be able to do, regardless of which division or system does it, and rates how well it does each one today.

The map covers the whole retailer, the marketplace business included. The regional competitor being acquired is out of scope until the deal closes; it will be mapped onto the same structure afterwards [1]. Level 3 is used only under Order Orchestration, because the coming ERP retirement moves sourcing decisions out of the ERP and they need to be named.

**How the map was built.** A draft of 14 level-1 and 71 level-2 capabilities came from a generic cross-industry model and the annual report. Four workshops with the leaders of commerce, supply chain, finance and technology renamed 18 capabilities into Quillmere's language, merged eight duplicates and split "Sales" into Order Management and Customer Management. "E-commerce" and "Stores" were rejected as level-1 boxes, because they are channels, not abilities; their content went to Customer Management, Order Management and Fulfilment and Logistics [1].

**Maturity scale.** Ratings use the CMMI level names with a written meaning for this map, with evidence, a date and an assessor recorded in the repository. The level-2 names outside Order Management, the scores and the owners are illustrative [2].

<a id="tbl-maturity-scale"></a>**Table 1.** Maturity scale

| Level | Meaning in this map |
| :--- | :--- |
| 1 Initial | Done by hand, inside another system's logic, or differently by each channel |
| 2 Managed | Documented and supported by systems, but not measured end to end |
| 3 Defined | One way of doing it across channels, with an owner and a measure |
| 4 Quantitatively managed | Measured against a target and reported to its owner |
| 5 Optimizing | Improved from its measures as a routine |

This document follows BIZBOK Guide (Business Architecture Guild) and [TOGAF Standard, 10th Edition](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-capability_map"></a>

# Capability Map

[Figure 1](#fig-capability-map) shows the twelve level-1 capabilities, coloured by the average maturity of their level-2 children, rounded to the nearest level with halves rounded down; the definitions table lists all 64 level-2 capabilities. Five level-2 capabilities are differentiating, agreed with the executive team: Assortment Planning, Pricing and Promotion Planning, Order Orchestration, Customer Insight and Last-Mile Fulfilment [3]. Stock Visibility is not on that list because customers never see it directly; they see the promise that Order Orchestration makes from it. The executive team treats the two as one investment, so stock visibility is also built rather than bought.

<a id="fig-capability-map"></a>

![Twelve level-1 capabilities in three rows of four, coloured by maturity: Brand and Marketing, Order Management and Finance and Accounting at level 3, the other nine at level 2.](draft_files/diagram-1.svg)

Figure 1. Capability map diagram: Level-1 capabilities by maturity

[Figure 2](#fig-capability-core) opens the three level-1 capabilities that the online goal runs through, with their level-2 children; the level-3 capabilities of Order Orchestration (Order Sourcing, Order Promising and Order Routing, all at level 1) are in the definitions table.

<a id="fig-capability-core"></a>

![Three columns. Order Management: Order Capture at 2; Order Orchestration at 1; Returns Management at 3; Order Payment Handling at 4; Customer Order Service at 3. Inventory Management: Stock Visibility at 1, Demand Forecasting 2, Replenishment 3, Stock Counting 2, Stock Allocation 2. Fulfilment and Logistics: Warehouse Operations 3, Store Fulfilment 1, Last-Mile Fulfilment 2, Transport Management 3, Carrier Management 2, Inbound Logistics 3.](draft_files/diagram-2.svg)

Figure 2. Capability map diagram: Order, inventory and fulfilment capabilities by maturity

<a id="sec-capability_definitions"></a>

# Capability Definitions

Each capability has a stable identifier, a named business owner and a one-sentence definition in the repository; the table lists identifiers, owners and the applications that realize each one.

| Level | ID | Capability | Parent | Heat | Owner | Applications |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | strategy-risk | Strategy, Risk and Compliance | — | 2 | Chief executive | — |
| 1 | brand-marketing | Brand and Marketing | — | 3 | Marketing director | — |
| 1 | customer-management | Customer Management | — | 2 | Chief customer officer | — |
| 1 | product-assortment | Product and Assortment | — | 2 | Merchandise director | — |
| 1 | pricing-promotion | Pricing and Promotion | — | 2 | Commercial director | — |
| 1 | order-management | Order Management | — | 3 | Chief operating officer | — |
| 1 | inventory-management | Inventory Management | — | 2 | Supply chain director | — |
| 1 | fulfilment-logistics | Fulfilment and Logistics | — | 2 | Supply chain director | — |
| 1 | finance-accounting | Finance and Accounting | — | 3 | Finance director | — |
| 1 | workforce-management | Workforce Management | — | 2 | HR director | — |
| 1 | supplier-partner | Supplier and Partner Management | — | 2 | Purchasing director | — |
| 1 | it-management | Information and Technology Management | — | 2 | Chief information officer | — |
| 2 | strategy-planning | Strategy Planning | Strategy, Risk and Compliance | 3 | Strategy director | Planning Workbook |
| 2 | investment-management | Portfolio and Investment Management | Strategy, Risk and Compliance | 2 | Finance director | Portfolio Tool |
| 2 | performance-management | Performance Management | Strategy, Risk and Compliance | 2 | Finance director | Group Reporting |
| 2 | ea-management | Enterprise Architecture Management | Strategy, Risk and Compliance | 2 | Chief architect | Architecture Repository |
| 2 | risk-management | Risk Management | Strategy, Risk and Compliance | 2 | Chief risk officer | GRC Tool |
| 2 | regulatory-compliance | Regulatory Compliance | Strategy, Risk and Compliance | 3 | General counsel | GRC Tool |
| 2 | operational-resilience | Operational Resilience | Strategy, Risk and Compliance | 1 | Chief risk officer | — |
| 2 | security-management | Information Security Management | Strategy, Risk and Compliance | 3 | Chief information security officer | Security Operations Platform |
| 2 | brand-management | Brand Management | Brand and Marketing | 3 | Marketing director | Digital Asset Library |
| 2 | campaign-management | Campaign Management | Brand and Marketing | 3 | Marketing director | Campaign Platform |
| 2 | customer-communication | Customer Communication | Brand and Marketing | 3 | Marketing director | Campaign Platform, Message Service |
| 2 | loyalty-management | Loyalty Management | Brand and Marketing | 2 | Head of loyalty | Loyalty Platform |
| 2 | marketing-analytics | Marketing Analytics | Brand and Marketing | 2 | Marketing director | Data Warehouse |
| 2 | customer-identity | Customer Identity | Customer Management | 3 | Head of e-commerce | Customer Identity Service |
| 2 | customer-profile | Customer Profile Management | Customer Management | 2 | Chief customer officer | CRM |
| 2 | customer-insight | Customer Insight | Customer Management | 2 | Chief customer officer | Data Warehouse, CRM |
| 2 | consent-preferences | Consent and Preference Management | Customer Management | 3 | Data protection officer | Consent Service |
| 2 | customer-feedback | Customer Feedback Management | Customer Management | 2 | Chief customer officer | Survey Tool |
| 2 | product-information | Product Information Management | Product and Assortment | 3 | Merchandise director | PIM |
| 2 | assortment-planning | Assortment Planning | Product and Assortment | 2 | Merchandise director | Merchandise Planning Suite |
| 2 | range-space | Range and Space Planning | Product and Assortment | 2 | Merchandise director | Space Planning Tool |
| 2 | product-lifecycle | Product Lifecycle Management | Product and Assortment | 2 | Merchandise director | PIM, ERP |
| 2 | private-label | Private Label Development | Product and Assortment | 2 | Head of own brands | PLM Tool |
| 2 | price-setting | Price Setting | Pricing and Promotion | 3 | Commercial director | Price Engine, ERP |
| 2 | pricing-promotion-planning | Pricing and Promotion Planning | Pricing and Promotion | 2 | Commercial director | Price Engine |
| 2 | promotion-execution | Promotion Execution | Pricing and Promotion | 3 | Commercial director | Promotion Engine, Store POS |
| 2 | markdown-management | Markdown Management | Pricing and Promotion | 2 | Commercial director | ERP |
| 2 | competitive-price-monitoring | Competitive Price Monitoring | Pricing and Promotion | 2 | Commercial director | Price Monitoring Service |
| 2 | order-capture | Order Capture | Order Management | 2 | Head of e-commerce | Checkout, Store POS, Marketplace Connector, Call-Centre Order Tool |
| 2 | order-orchestration | Order Orchestration | Order Management | 1 | Chief operating officer | ERP |
| 2 | returns-management | Returns Management | Order Management | 3 | Store operations director | Returns Portal, Store POS |
| 2 | order-payment | Order Payment Handling | Order Management | 4 | Finance director | Payment Service |
| 2 | customer-order-service | Customer Order Service | Order Management | 3 | Chief customer officer | Call-Centre Order Tool, CRM |
| 2 | stock-visibility | Stock Visibility | Inventory Management | 1 | Supply chain director | ERP, Store Stock System, Web Shop |
| 2 | demand-forecasting | Demand Forecasting | Inventory Management | 2 | Supply chain director | Forecasting Tool |
| 2 | replenishment | Replenishment | Inventory Management | 3 | Supply chain director | ERP |
| 2 | stock-control | Stock Counting | Inventory Management | 2 | Store operations director | Store Stock System |
| 2 | stock-allocation | Stock Allocation | Inventory Management | 2 | Supply chain director | ERP |
| 2 | warehouse-operations | Warehouse Operations | Fulfilment and Logistics | 3 | Head of logistics | WMS |
| 2 | store-fulfilment | Store Fulfilment | Fulfilment and Logistics | 1 | Store operations director | Store Stock System |
| 2 | last-mile | Last-Mile Fulfilment | Fulfilment and Logistics | 2 | Head of logistics | Carrier Gateway |
| 2 | transport-management | Transport Management | Fulfilment and Logistics | 3 | Head of logistics | TMS |
| 2 | carrier-management | Carrier Management | Fulfilment and Logistics | 2 | Head of logistics | Carrier Gateway |
| 2 | inbound-logistics | Inbound Logistics | Fulfilment and Logistics | 3 | Head of logistics | WMS, ERP |
| 2 | financial-accounting | Financial Accounting | Finance and Accounting | 3 | Finance director | ERP |
| 2 | management-accounting | Management Accounting | Finance and Accounting | 2 | Finance director | ERP, Group Reporting |
| 2 | payables | Payables | Finance and Accounting | 3 | Finance director | ERP |
| 2 | receivables-payments | Receivables and Payments | Finance and Accounting | 3 | Finance director | ERP, Payment Service |
| 2 | tax-management | Tax Management | Finance and Accounting | 3 | Finance director | ERP, Tax Engine |
| 2 | treasury | Treasury | Finance and Accounting | 3 | Finance director | Treasury System |
| 2 | workforce-planning | Workforce Planning | Workforce Management | 2 | HR director | HR Suite |
| 2 | scheduling-time | Scheduling and Time | Workforce Management | 2 | Store operations director | Workforce Scheduler |
| 2 | payroll | Payroll | Workforce Management | 3 | HR director | Payroll Service |
| 2 | talent-learning | Talent and Learning | Workforce Management | 2 | HR director | HR Suite, Learning Platform |
| 2 | employee-relations | Employee Relations | Workforce Management | 3 | HR director | HR Suite |
| 2 | supplier-onboarding | Supplier Onboarding | Supplier and Partner Management | 2 | Purchasing director | Supplier Portal, ERP |
| 2 | procurement | Procurement | Supplier and Partner Management | 3 | Purchasing director | ERP |
| 2 | supplier-collaboration | Supplier Collaboration | Supplier and Partner Management | 1 | Purchasing director | Supplier Portal |
| 2 | contract-management | Contract Management | Supplier and Partner Management | 2 | General counsel | Contract Repository |
| 2 | supplier-performance | Supplier Performance Management | Supplier and Partner Management | 2 | Purchasing director | Supplier Portal |
| 2 | application-data-management | Application and Data Management | Information and Technology Management | 2 | Chief information officer | Architecture Repository, CMDB |
| 2 | infrastructure-management | Technology Infrastructure Management | Information and Technology Management | 2 | Head of infrastructure | CMDB, Monitoring Platform |
| 2 | service-management | Service Management | Information and Technology Management | 3 | Head of service management | IT Service Management Suite |
| 2 | security-operations | Security Operations | Information and Technology Management | 3 | Chief information security officer | Security Operations Platform |
| 3 | order-sourcing | Order Sourcing | Order Orchestration | 1 | Supply chain director | ERP |
| 3 | order-promising | Order Promising | Order Orchestration | 1 | Head of e-commerce | Web Shop, ERP |
| 3 | order-routing | Order Routing | Order Orchestration | 1 | Supply chain director | ERP |

| Level | Capabilities | Average heat |
| ---: | ---: | ---: |
| 1 | 12 | 2.2 |
| 2 | 64 | 2.4 |
| 3 | 3 | 1.0 |

<a id="sec-heat_map_analysis"></a>

# Heat Map Analysis

**Order Management decides the online goal, and its average hides it.** The five children average 2.6, which shows as level 3 on the first map and would suggest a healthy capability. Order Payment Handling is the most mature capability in the column, at level 4. The two capabilities the online goal depends on most are the weakest. Order Capture is at level 2 because four applications realize it, each with its own validation rules: the checkout, the store point of sale, a marketplace connector and a call-centre tool. 22% of Order Management application spend goes on those four [1]. Order Orchestration is at level 1, because its sourcing logic is embedded in the ERP and cannot be changed without the ERP's vendor.

**Stock is not visible.** Stock Visibility is at level 1: the ERP holds distribution-centre stock, stores send movements once a day, and three channels compute available stock three ways [4]. Store Fulfilment is at level 1 for the same reason: a store cannot be trusted to ship an order whose stock the system does not know.

**Classification found what workshops did not.** Classifying the first 50 applications found that marketplace orders were captured by a connector that no capability owned end to end, and that three applications were assigned to two capabilities each; that sharpened the boundary between Order Capture and Order Orchestration [1].

**What the map does not say.** Low maturity is not a reason to invest by itself. Supplier Collaboration and Operational Resilience are also at level 1; the first waits for the supplier portal's future to be decided in the application portfolio, and the second is about to be made mandatory by regulation. Neither is on the online goal's path.

**The weak capabilities meet in the middle of the order.** [Figure 3](#fig-fulfil-order) lays the capabilities under the stages of the "Fulfil Order" value stream; the number is today's maturity. Every stage is enabled by at least one capability [5]. The three at level 1 all sit in Promise and Source and in Pick and Pack. Payment at either end is mature, so improving the checkout or the payment step would not help an order that has been promised from stock the store no longer has.

<a id="fig-fulfil-order"></a>

![The Fulfil Order value stream starts with the online customer and ends with the order received as promised. Capture Order is enabled by Order Capture at 2 and Order Payment Handling at 4; Promise and Source by Order Orchestration at 1 and Stock Visibility at 1; Pick and Pack by Store Fulfilment at 1 and Stock Visibility at 1; Deliver or Hand Over by Last-Mile Fulfilment at 2; Confirm and Settle by Order Payment Handling at 4 and Customer Order Service at 3.](draft_files/diagram-3.svg)

Figure 3. Value stream diagram: Fulfil Order, with the maturity of the capabilities that enable it

<a id="sec-target_maturity"></a>

## Target maturity

Targets are set only for the capabilities the online goal depends on, each with a date and a measure [6]:

<a id="tbl-target-maturity"></a>**Table 4.** Target maturity for the online goal

| Capability | Today | Target | Why the target | Measure that shows it |
| :--- | ---: | ---: | :--- | :--- |
| Order Orchestration | 1 | 3 by mid-2025 | Every channel's orders orchestrated outside the ERP | Orders sourced by the orchestration service, by channel |
| Stock Visibility | 1 | 4 by 2025 | Promise from one view of stock | Share of online orders promised from the single view; freshness per location |
| Order Capture | 2 | 3 by 2026 | One capture rule set across channels | Applications realizing Order Capture: 4 to 2 |
| Store Fulfilment | 1 | 3 by 2025 | Ship from store at every store | Ship-from-store lead time: about 52 to 24 hours |
| Last-Mile Fulfilment | 2 | 3 by 2025 | One way to reach carriers | Carriers on the Shipments API; carrier onboarding time |

The Order Orchestration target, level 1 to 3 within 18 months, comes from the handbook's assessment [1]; the other dates are illustrative.

<a id="sec-application_mapping"></a>

# Application Mapping

All 150 applications are classified against level-2 capabilities in the repository, and business cases, application fact sheets and roadmaps cite capability identifiers. The mapping shows three things the portfolio work will act on: four applications realize Order Capture; the ERP realizes 18 level-2 and level-3 capabilities, from Financial Accounting to Order Sourcing, which is why its retirement is a programme of its own; and Stock Visibility has no application of its own, only copies inside three others.

<a id="sec-recommendations"></a>

# Recommendations

1. **Make stock a data product first.** Stock Visibility is the precondition of every other increment: orchestration cannot promise from stock it cannot see. Fund the stock data product and its API in the first year.
2. **Move orchestration out of the ERP.** Build Order Orchestration as a differentiating capability, with sourcing, promising and routing named at level 3, so they leave the ERP before it is retired.
3. **Consolidate Order Capture after orchestration.** Reducing capture from four applications to two is easier once every channel hands orders to the same orchestration.
4. **Raise Store Fulfilment with store operations, not only systems.** Store staff must trust system stock before they give up their own buffers.
5. **Map the acquired retailer onto this structure after Day 1**, and review the choice of a generic model over a retail reference model then, when comparison between the two companies matters [1].

The map changes only through a change request and is versioned; the assessment is repeated each year before the portfolio cycle.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 8.6: Building the Retailer's Capability Map*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch08-business-capability-modelling.qmd
2. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.1: The Reference Enterprise*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 7.6: From Strategy to Architecture Vision at the Reference Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch07-strategy-and-business-motivation.qmd
