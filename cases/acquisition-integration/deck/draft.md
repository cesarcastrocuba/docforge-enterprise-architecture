# Two retailers, one in 24 months

*The Vantmoor integration roadmap*

Enterprise architecture · 2025-02-28
# Two retailers, one in 24 months

<sub>BOARD · VANTMOOR INTEGRATION</sub>

The integration roadmap for approval

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 16.7

<details>
<summary>Speaker notes</summary>

The deal completed on Day 1, and the plan has 74 gaps in 19 work packages. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons. Three parts: what we keep and what we absorb, the order of the work, and how we know a step is done.

</details>

## What we keep and what we absorb

Best-of-breed, decided capability by capability

<sub>WHAT DUE DILIGENCE FOUND</sub>

## Two systems must go soon, and one is better than ours

### ERP

- Out of vendor support
- Finance, stock and buying depend on it

### Webshop

- End-of-life platform
- No new customer journeys possible

### Supplier portal

- Better than Quillmere's own
- Kept for both businesses

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Appendix A.4

<sub>THREE WAYS TO INTEGRATE</sub>

## Only a planned integration delivers the synergies without risking a peak

| Option | Synergies | Risk |
|:--- |:--- |:--- |
| Holding structure | Almost none | Low |
| Big-bang weekend | Full | A peak season and no rollback for product data |
| New combined target | Full, a year later | Delay |
| Three tranches | Full in 24 months | Managed tranche by tranche |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 16.7

<details>
<summary>Speaker notes</summary>

Keeping Vantmoor on its own stack was rejected because the synergies depend on shared commerce and supply chain. A single weekend migration would have met a peak season. A new target from scratch would have delayed integration by a year.

</details>

## The order of the work

Gaps grouped into work packages and tranches

<sub>THREE TRANCHES, EACH A STABLE PLACE TO STOP</sub>

## Day 1 first, then commerce, then operations

### Stable Day 1

- Months 0 to 6
- One identity, one report, one resilience map

### Shared commerce

- Months 6 to 15
- One catalogue; Vantmoor webshop retired

### Consolidated operations

- Months 15 to 24
- Stores on our profile; Vantmoor ERP retired

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 16.7

<details>
<summary>Speaker notes</summary>

Identity and finance are on the critical path: almost every other package needs one directory and one chart of accounts. Product data comes before commerce, and commerce before the webshop's retirement.

</details>

<sub>TEMPORARY ARCHITECTURE</sub>

## Bridges peak at nine and fall to one

<a id="fig-deck-bridges"></a>

![Three bridges on Day 1 and at the end of tranche 1; nine at the peak, during the 2025 peak freeze; eight at the end of tranche 2; one at the end of tranche 3.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Temporary bridges between the two estates (plan)

Source: DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Every bridge has an owner and a removal date in the repository. The one that stays links the supplier portal to Quillmere's ERP until that ERP is replaced. The counts by tranche are illustrative.

</details>

## How we know a step is done

Acceptance at each tranche end

<sub>WHAT IT COSTS AND BRINGS, ILLUSTRATIVE AMOUNTS</sub>

## EUR 34 million over 24 months, released tranche by tranche

| Item | EUR million | When |
|:--- | ---: |:--- |
| Stable Day 1 | 6.5 | On Day 1 |
| Shared commerce | 13.0 | When tranche 1 is accepted |
| Consolidated operations | 11.5 | When tranche 2 is accepted |
| Contingency | 3.0 | By the programme board |
| Synergies | 15.0 a year | From month 24 |

Source: DocForge enterprise architecture examples (2026). *Acquisition integration case: illustrative assumptions (cases/acquisition-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The budget was fixed at the deal and the synergy targets were agreed with the board. The amounts are illustrative. About EUR 6 million of the synergies come from technology that is switched off, so a retirement that slips costs about EUR 0.5 million a month.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## A tranche ends when its state is reached, not when its date arrives

### Acceptance

- Measured at each tranche end
- A tranche not reached stays open

### Peak freeze

- No customer-facing change
- Mid-November to early January

### Exceptions

- Every Vantmoor exception tied to a tranche
- Reported with the roadmap

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 16.7

## One retailer in two years, with both trading through two peaks

Next: the first tranche's acceptance, then product data into the PIM
