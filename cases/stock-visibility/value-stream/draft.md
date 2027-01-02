# Value Stream: Fulfil Order

*Ship-from-store orders, from placement to delivery*

2025-06-13
<a id="sec-overview"></a>

# Value Stream Overview

Fulfil Order is one of Quillmere Retail Group's six value streams [1]. It starts when an online customer places an order and ends when the customer has the product as promised and the order is closed. This document covers one instance of it: a ship-from-store online order, from placement to delivery, for the retailer's own 180 stores; the acquired company's stores were out of scope [1].

The chief operating officer asked why ship-from-store orders took two days to reach customers when store staff said picking took minutes [1].

This document follows [TOGAF Series Guide: Value Streams (G178, The Open Group)](https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html) and Business Architecture Guild, A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide), section 2.3 Value Stream Mapping. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-diagram"></a>

# Value Stream Diagram

The stream has five stages [1]; the capabilities of the level 1 and 2 capability map that enable each stage hang below it.

<a id="fig-value-stream"></a>

![Elements: Online customer (value-trigger), Capture Order (value-stage), Order Capture (value-capability), Order Payment Handling (value-capability), Promise and Source (value-stage), Order Orchestration (value-capability), Inventory Management (value-capability), Pick and Pack (value-stage), Store Fulfilment (value-capability), Inventory Management (value-capability), Deliver or Hand Over (value-stage), Last-Mile Fulfilment (value-capability), Confirm and Settle (value-stage), Order Payment Handling (value-capability), Customer Order Service (value-capability), Order received as promised (value-item). Relations: related; related; related; related; related; related; related; related; related; related; related.](draft_files/diagram-1.svg)

Figure 1. Value stream diagram: Fulfil Order

<a id="sec-stages"></a>

# Value Stream Stages

<a id="tbl-value-stream-stages"></a>**Table 1.** Value stream stages

| Value Stream Stage | Description | Participating Stakeholders | Entrance Criteria | Exit Criteria | Value Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Capture Order** | The customer places an online order; the checkout accepts it with a promised date. | Customer | The customer has chosen a product and a delivery option | The order is accepted and paid | Order accepted with a promised date |
| **Promise and Source** | The order is assigned to the store or distribution centre that can fulfil it, and the carrier collection is booked. | E-commerce operations | An order is accepted and paid | A location with stock is committed to the order | Order sourced to stock that exists |
| **Pick and Pack** | Store staff pick the items from the shop floor or stockroom and pack the parcel. | Store associate | A store is committed to the order | The parcel is packed and labelled | Parcel ready for collection |
| **Deliver or Hand Over** | A carrier collects the parcel and delivers it, or the customer collects it in store. | Carrier, Customer | The parcel is packed | The customer has the product | Product in the customer's hands |
| **Confirm and Settle** | Delivery is confirmed, payment captured and the customer told; questions go to customer service. | Customer, Customer service agent | The customer has the product | Payment captured and the order closed | Order closed as promised |

<a id="sec-cross_map"></a>

# Capability Cross-Mapping

Inventory Management enables two stages, so a wrong stock figure is felt twice: the order goes to a store that cannot fill it, and the associate finds the shelf empty. Order Orchestration enables only Promise and Source, but that is where most of the lead time was lost. It was at maturity 1, with sourcing embedded in the ERP [1].

<a id="tbl-capability-cross-map"></a>**Table 2.** Value stream to capability cross-mapping

| Business capability | Capture Order | Promise and Source | Pick and Pack | Deliver or Hand Over | Confirm and Settle |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Order Capture | ● |   |   |   |   |
| Order Payment Handling | ● |   |   |   | ● |
| Order Orchestration |   | ● |   |   |   |
| Inventory Management |   | ● | ● |   |   |
| Store Fulfilment |   |   | ● |   |   |
| Last-Mile Fulfilment |   |   |   | ● |   |
| Customer Order Service |   |   |   |   | ● |

<a id="sec-assessment"></a>

# Assessment and Opportunities

The team walked the flow in two stores and the e-commerce operations centre, took times from systems, and confirmed the map with process mining on three months of order events [1].

<a id="tbl-measures"></a>**Table 3.** Fulfil Order measures, ship-from-store orders

| Measure | Current state | Future state, measured | Source |
| :--- | ---: | ---: | :--- |
| Lead time, placement to delivery | about 52 h | 24 h | [1] |
| Process time | 21 min | — | [1] |
| Handoffs | 11 | 6 | [1] |
| Sourcing %C&A | 72% | 94% | [1] |
| Orders needing manual sourcing correction | 14% | — | [1] |
| Cancellations for unavailable stock | 6.5% | 2.1% | [1] |

The future state was measured in June 2025 on ship-from-store orders only. The figure for all online orders, which includes those sent from the distribution centres, is reported with the epic's results six months after the full rollout.

Three causes accounted for most of the lead time [1]:

- **Nightly batch to the ERP for sourcing**, in Promise and Source. Orders waited for the night before a store was chosen.
- **Store stock updated once a day**, in Promise and Source and Pick and Pack. Orders were sourced to stock that had already been sold.
- **Carrier pick-up booked only after packing**, in Deliver or Hand Over. Packed parcels waited for the next collection.

The future state routes orders through the orchestration service instead of the batch, uses the 60-second stock data product, and books carrier collection at sourcing time [1]. The changes form the first Order Orchestration increment, with a new store picking process owned by the head of customer operations.

Adding staff for online picking in the largest stores was rejected: picking was 12 minutes of a 52-hour lead time [1]. An hourly batch was used for six weeks as an interim measure and kept off the roadmap.

In the first week after go-live, orders sourced to stores that had just closed waited until the next morning: the sourcing rules did not know store opening hours. The hours, which a separate store system holds, were added to the stock data product, and orchestration now excludes stores within an hour of closing [1]. Version 1.3 of the Stock Availability API carries each store's next closing time [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
2. DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.
