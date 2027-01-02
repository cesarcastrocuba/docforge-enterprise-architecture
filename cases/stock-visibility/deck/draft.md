# Promise only stock that exists

*Unified commerce: one view of stock, one orchestration of all orders*

Enterprise architecture · 2024-03-05
# Promise only stock that exists

<sub>BUDGET MEETING · UNIFIED COMMERCE</sub>

One view of stock, one orchestration of all orders

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 7.6: From Strategy to Architecture Vision at the Reference Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch07-strategy-and-business-motivation.qmd

<details>
<summary>Speaker notes</summary>

The strategy competes on delivery reliability and stock availability. Three parts: where we lose orders today, what we build first, and what we ask the budget to fund.

</details>

## Where we lose orders today

Not in the storefront: in stock and orchestration

<sub>THE PROBLEM IN NUMBERS</sub>

## One in fifteen online orders is cancelled for stock we did not have

### 6.5%

- Online orders cancelled for lack of stock
- Promised from a nightly file with buffers

### 72%

- Of sourcing decisions get correct stock data
- Three channels, three calculations

### 52 hours

- From a ship-from-store order to its delivery
- Stores do not trust system stock

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd

<details>
<summary>Speaker notes</summary>

Stock is mastered in the ERP and stores report once a day. The ERP reaches end of support within four years.

</details>

<sub>VALUE STREAM</sub>

## Ship from store takes 52 hours, and picking is twelve minutes of it

| Stage | Main capability | Where the time goes |
|:--- |:--- |:--- |
| Capture Order | Order Capture | Four applications, four sets of rules |
| Promise and Source | Order Orchestration | Waits for the nightly batch to the ERP |
| Pick and Pack | Store Fulfilment | Twelve minutes of picking; stock already sold |
| Deliver or Hand Over | Last-Mile Fulfilment | Carrier booked only after packing |
| Confirm and Settle | Customer Order Service | Questions about late and cancelled orders |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 9.6: Improving the "Fulfil Order" Value Stream*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch09-value-streams-processes-and-organization.qmd

<details>
<summary>Speaker notes</summary>

The order crosses eleven handoffs. Promise and Source is where stale stock turns into cancellations; the target is 24 hours and six handoffs.

</details>

<sub>CAPABILITIES</sub>

## The online goal runs through the two weakest capabilities

<a id="fig-deck-capabilities"></a>

![Two columns. Order Management, average level 3: Order Capture at 2, Order Orchestration at 1, Order Payment Handling at 4. Inventory Management, average level 2: Stock Visibility at 1, Replenishment at 3, Stock Counting at 2.](draft_files/diagram-1.svg)

Figure 1. Capability map diagram: Order and inventory capabilities by maturity

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 8.6: Building the Retailer's Capability Map*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch08-business-capability-modelling.qmd

<details>
<summary>Speaker notes</summary>

Four applications capture orders, each with its own rules; orchestration sits inside the ERP at maturity 1.

</details>

## What we build first

Stock as a product, then one orchestration

<sub>OPTIONS FOR STOCK VISIBILITY</sub>

## Build the stock data product; do not extend the ERP

| Option | Freshness | Survives the ERP | Five-year cost |
|:--- |:--- |:--- |:--- |
| Nightly files with buffers | A day | Yes | Lowest, but cancellations stay |
| Extend the ERP's stock module | Hours | No | Medium |
| SaaS order management | Minutes | Yes | Highest, with per-order fees |
| Stock data product | 60 seconds | Yes | Medium |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.6: Funding and Tracking the Single Stock View*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd

<details>
<summary>Speaker notes</summary>

Stock visibility is differentiating, so we build. The SaaS option stays open for non-differentiating order capture.

</details>

<sub>THE DESIGN IN THREE RULES</sub>

## Every channel reads one stock figure through one product

### One owner

- Supply chain owns available stock
- Channel views are rules, not copies

### No new ERP consumers

- Store events and change data capture
- Survives the ERP's replacement

### Fresh within a minute

- A store sale shows in 60 seconds
- Freshness monitored from day one

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 10.8: A Single View of Stock*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd

<sub>ROLLOUT</sub>

## A region first, then every store, on evidence

<a id="fig-deck-rollout"></a>

![In September 2024 the 30 stores of the first region promise from the single view and 150 do not; by December 2024 about 100 do and 80 do not; by March 2025 all 180 do.](draft_files/diagram-2.svg)

Figure 2. Units diagram: Stores promising from the single view

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.6: Funding and Tracking the Single Stock View*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd

<details>
<summary>Speaker notes</summary>

The full rollout is released on the evidence of the minimum viable product: share of orders promised from the single view, freshness, cancellations.

</details>

## What we ask the budget to fund

Three items in the first year

<sub>FIRST YEAR</sub>

## EUR 7.4 million for three items that reduce the ERP's role

### Order orchestration

- About EUR 3.6 million
- Every channel's orders outside the ERP

### Stock data product and API

- About EUR 2.4 million
- An epic: region first, then all stores

### Marketplace integration

- About EUR 1.4 million
- Marketplace orders through the Orders API

Source: DocForge enterprise architecture examples (2026). *Stock visibility case: illustrative assumptions (cases/stock-visibility/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The split is illustrative. Each item is measured against the vision's outcomes quarterly.

</details>

## Most online orders promised from one view of stock by the end of next year

Next: the stock data product contract and the first region in September
