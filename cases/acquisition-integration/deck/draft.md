---
title: "Two retailers, one in 24 months"
subtitle: "The Vantmoor integration roadmap"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-02-28"
topic: "Acquisition integration"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Board · Vantmoor integration
# Two retailers, one in 24 months
The integration roadmap for approval

Note:
The deal completed on Day 1, and the plan has 74 gaps in 19 work packages [@acq-handbook, Section 16.7]. The board asked for a plan that combines the two businesses within two years while both keep trading through two peak seasons [@acq-handbook, Section 16.7]. Three parts: what we keep and what we absorb, the order of the work, and how we know a step is done.

---

<!-- layout: section -->
# What we keep and what we absorb
Best-of-breed, decided capability by capability

---

<!-- layout: cards -->
Kicker: 1 · What due diligence found
# Two systems must go soon, and one is better than ours

## ERP
- Out of vendor support
- Finance, stock and buying depend on it

## Webshop
- End-of-life platform
- No new customer journeys possible

## Supplier portal
- Better than Quillmere's own
- Kept for both businesses

Source: [@acq-handbook, Appendix A.4]

---

<!-- layout: comparison -->
Kicker: 1 · Three ways to integrate
# Only a planned integration delivers the synergies without risking a peak

| Option | Synergies | Risk |
| :--- | :--- | :--- |
| Holding structure | Almost none | Low |
| Big-bang weekend | Full | A peak season and no rollback for product data |
| New combined target | Full, a year later | Delay |
| Three tranches {.highlight} | Full in 24 months [@acq-handbook, Section 16.7] | Managed tranche by tranche |

Source: [@acq-handbook, Section 16.7]

Note:
Keeping Vantmoor on its own stack was rejected because the synergies depend on shared commerce and supply chain. A single weekend migration would have met a peak season. A new target from scratch would have delayed integration by a year.

---

<!-- layout: section -->
# The order of the work
Gaps grouped into work packages and tranches

---

<!-- layout: cards -->
Kicker: 2 · Three tranches, each a stable place to stop
# Day 1 first, then commerce, then operations

## Stable Day 1
- Months 0 to 6 [@acq-handbook, Section 16.7]
- One identity, one report, one resilience map

## Shared commerce
- Months 6 to 15 [@acq-handbook, Section 16.7]
- One catalogue; Vantmoor webshop retired

## Consolidated operations
- Months 15 to 24 [@acq-handbook, Section 16.7]
- Stores on our profile; Vantmoor ERP retired

Source: [@acq-handbook, Section 16.7]

Note:
Identity and finance are on the critical path: almost every other package needs one directory and one chart of accounts. Product data comes before commerce, and commerce before the webshop's retirement.

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Temporary architecture
# Bridges peak at nine and fall to one

```diagram
type: units
id: fig-deck-bridges
title: "Temporary bridges between the two estates (plan)"
alt: "Three bridges on Day 1 and at the end of tranche 1; nine at the peak, during the 2025 peak freeze; eight at the end of tranche 2; one at the end of tranche 3."
unit: "one bridge"
steps: ["Day 1", "End of T1", "Peak", "End of T2", "End of T3"]
series:
  - {label: "Bridges", counts: [3, 3, 9, 8, 1]}
```

Note:
Every bridge has an owner and a removal date in the repository. The one that stays links the supplier portal to Quillmere's ERP until that ERP is replaced. The counts by tranche are illustrative [@acq-assumptions].

---

<!-- layout: section -->
# How we know a step is done
Acceptance at each tranche end

---

<!-- layout: cards -->
Kicker: 3 · What we ask you to approve
# A tranche ends when its state is reached, not when its date arrives

## Acceptance
- Measured at each tranche end
- A tranche not reached stays open

## Peak freeze
- No customer-facing change
- Mid-November to early January

## Exceptions
- Every Vantmoor exception tied to a tranche
- Reported with the roadmap

Source: [@acq-handbook, Section 16.7]

---

<!-- layout: closing -->
# One retailer in two years, with both trading through two peaks
Next: the first tranche's acceptance, then product data into the PIM
