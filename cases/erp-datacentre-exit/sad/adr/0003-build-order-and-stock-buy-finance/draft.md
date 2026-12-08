---
title: "Build order and stock, buy finance and merchandise planning"
doc_type: "adr"
adr_id: 3
status: "accepted"
date: "2025-09-19"
decision_makers:
  - "Enterprise architecture board"
  - "Chief financial officer"
consulted:
  - "Programme design authority"
  - "Commerce and supply chain domain architects"
  - "Finance process owners"
informed:
  - "All domain teams"
  - "Procurement"
tags:
  - "erp"
  - "build-or-buy"
  - "modernization"
language: "en"
---

# Context and Problem Statement {#sec-context}

The legacy ERP reaches end of support within four years. It supports order, stock, finance, procurement and merchandise planning; it has 96 interfaces and keeps the primary data centre open [@erp-handbook-19-6]. Mapping its functions to capabilities showed three natural slices: order and stock, finance and procurement, and merchandise planning. What should replace each slice: one new full-scope ERP for everything, or a disposition per slice?

The programme design authority escalated this decision to the enterprise architecture board, because it commits the enterprise to building and running order and stock itself [@erp-handbook-19-6].

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- Order and stock are differentiating capabilities; finance and procurement are parity [@erp-handbook-19-6].
- No single cutover should carry the whole risk; the finance team remembers a failed upgrade six years earlier.
- Switch-off within the vendor's end of support.
- Consumers already use the Orders and Stock Availability API products, so order and stock can move behind them.
- Total cost of ownership over five years, including the cost outside the IT budget.

# Considered Options {#sec-considered_options}

- Replace the ERP with one new full-scope ERP
- Retain the ERP on extended support
- Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS", because it keeps the differentiating capabilities under Quillmere's control, buys parity, and splits the risk into three cutovers that can each be rehearsed and reversed [@erp-handbook-19-6].

- **Order and stock: build.** Order orchestration and the stock data product, behind the existing API products.
- **Finance and procurement: buy.** A SaaS ERP, configured close to its standard process.
- **Merchandise planning: buy.** A SaaS planning product.

## Consequences {#sec-consequences}

- Good, because order and stock evolve at Quillmere's pace, and consumers are unaffected when the ERP goes.
- Good, because each slice has its own cutover, rehearsals and rollback.
- Bad, because Quillmere builds and runs two more products, with teams that must exist before the slice goes live.
- Bad, because three products must reconcile with each other; the finance postings from orders become an interface that did not exist inside one ERP.
- Neutral, because the ERP runs until the last slice is migrated, so its cost falls slice by slice, not at once.

## Confirmation {#sec-confirmation}

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Direct interfaces to the ERP | Monthly, on the programme dashboard | 11 before the first slice migrates; 0 at switch-off |
| Rehearsals per slice | Before each cutover | At least three, each with a signed reconciliation |
| Finance configuration changes beyond the SaaS standard | Every design authority review | Each one justified and recorded |

: Confirmation of the decision {#tbl-confirmation}

Review trigger: a SaaS order management product offers the differentiating functions at a lower five-year cost, or the finance SaaS product cannot meet the close process.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Replace the ERP with one new full-scope ERP

- Good, because one vendor and one data model.
- Bad, because differentiating order and stock functions would sit in a product configured for parity [@erp-handbook-19-6].
- Bad, because all risk is concentrated in one cutover.

## Retain the ERP on extended support

- Good, because nothing changes for the users.
- Bad, because it keeps the data centre open and extended support costs rise each year [@erp-handbook-19-6].
- Bad, because the 35% of cost outside the IT budget stays.

## Decide per slice: build order and stock, buy finance, procurement and merchandise planning as SaaS

- Good, because it follows the principle "buy for parity, build for differentiation".
- Good, because the risk is split into three cutovers.
- Bad, because it creates interfaces between the slices that must be reconciled.

# More Information {#sec-more_information}

The total cost of ownership compares the three options; the order and stock platform's architecture document describes the slice that is built.
