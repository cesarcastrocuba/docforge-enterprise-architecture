# Build order and stock, buy finance and merchandise planning

2025-06-30
<a id="sec-context"></a>

# Context and Problem Statement

The legacy ERP reaches end of support within four years. It supports order, stock, finance, procurement and merchandise planning; it has 96 interfaces and keeps the primary data centre open [1]. Mapping its functions to capabilities showed three natural slices: order and stock, finance and procurement, and merchandise planning. What should replace each slice: one new full-scope ERP for everything, or a disposition per slice?

The programme design authority escalated this decision to the enterprise architecture board, because it commits the enterprise to building and running order and stock itself [1].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- Order and stock are differentiating capabilities; finance and procurement are parity [1].
- No single cutover should carry the whole risk; the finance team remembers a failed upgrade six years earlier.
- Switch-off within the vendor's end of support.
- Consumers already use the Orders and Stock Availability API products, so order and stock can move behind them.
- Total cost of ownership over five years, including the cost outside the IT budget.

<a id="sec-considered_options"></a>

# Considered Options

- Replace the ERP with one new full-scope ERP
- Retain the ERP on extended support
- Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS", because it keeps the differentiating capabilities under Quillmere's control, buys parity, and splits the risk into three cutovers that can each be rehearsed and reversed [1].

- **Order and stock: build.** Order orchestration and the stock data product, behind the existing API products.
- **Finance and procurement: buy.** A SaaS ERP, configured close to its standard process.
- **Merchandise planning: buy.** A SaaS planning product.

<a id="sec-consequences"></a>

## Consequences

- Good, because order and stock evolve at Quillmere's pace, and consumers are unaffected when the ERP goes.
- Good, because each slice has its own cutover, rehearsals and rollback.
- Bad, because Quillmere builds and runs two more products, with teams that must exist before the slice goes live.
- Bad, because three products must reconcile with each other; the finance postings from orders and store sales become an interface that did not exist inside one ERP.
- Neutral, because the ERP runs until the last slice is migrated, so its cost falls slice by slice, not at once.

<a id="sec-confirmation"></a>

## Confirmation

<a id="tbl-confirmation"></a>**Table 1.** Confirmation of the decision

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Direct interfaces to the ERP | Monthly, on the programme dashboard | 11 before the first slice migrates; 0 at switch-off |
| Rehearsals per slice | Before each cutover | At least three, each with a signed reconciliation |
| Extensions beyond the finance SaaS standard | Every design authority review | None without a dispensation |

Review trigger: a SaaS order management product offers the differentiating functions at a lower five-year cost, or the finance SaaS product cannot meet the close process.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Replace the ERP with one new full-scope ERP

- Good, because one vendor and one data model.
- Bad, because differentiating order and stock functions would sit in a product configured for parity [1].
- Bad, because all risk is concentrated in one cutover.

## Retain the ERP on extended support

- Good, because nothing changes for the users.
- Bad, because it keeps the data centre open and extended support costs rise each year [1].
- Bad, because the 35% of cost outside the IT budget stays.

## Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS

- Good, because it follows the principle "buy for parity, build for differentiation".
- Good, because the risk is split into three cutovers.
- Bad, because it creates interfaces between the slices that must be reconciled.

<a id="sec-more_information"></a>

# More Information

The total cost of ownership compares the three options; the order and stock platform's architecture document describes the slice that is built.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
