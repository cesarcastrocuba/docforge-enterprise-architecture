---
title: "Retire the ERP in three slices"
subtitle: "The ERP retirement and the data centre exit"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-06-27"
topic: "ERP retirement"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Steering committee · ERP retirement
# Retire the ERP in three slices
And leave the data centre as each slice lands

Note:
The legacy ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open [@erp-handbook, Section 19.6]. Three parts: why now, how we retire it, and what we ask you to approve.

---

<!-- layout: section -->
# Why now
The ERP's cost, its support date and the data centre

---

<!-- layout: cards -->
Kicker: What the ERP costs us
# A third of the ERP's cost is not in the IT budget

## Inside IT
- Licences, infrastructure, staff
- Extended support rises every year

## Outside IT
- About 35% of the total [@erp-handbook, Section 19.6]
- Reconciliation, store workarounds, spreadsheets

## The data centre
- Cannot close while the ERP runs there
- Exit set within three years

Source: [@erp-handbook, Section 19.6]

Note:
Counting the cost outside the IT budget is what moved the replacement forward. The amounts in the TCO are illustrative and listed in the case's assumptions.

---

<!-- layout: comparison -->
Kicker: Three options, illustrative amounts
# Only the slices keep differentiating functions ours and spread the risk

| Option | Five-year cost | Risk |
| :--- | :--- | :--- |
| Retain on extended support | EUR 110.5 million, then rising | Data centre stays open |
| Single full-scope ERP | EUR 130.0 million | All risk in one cutover; order and stock configured for parity |
| Three slices {.highlight} | EUR 111.8 million, then lowest | Three smaller cutovers |

Source: [@erp-handbook, Section 19.6]

Note:
The amounts are the five-year totals of the TCO of 20 June 2025, from July 2025, undiscounted; they are illustrative and listed in the case's assumptions. The slices cost EUR 1.3 million more than retaining over five years, and from the sixth year they save about EUR 13 million a year.

---

<!-- layout: section -->
# How we retire it
Decouple first, then move one slice at a time

---

<!-- layout: cards -->
Kicker: Three slices, each a stable place to stop
# Build what differentiates, buy what does not

## Order and stock
- Built on our platforms
- First: its APIs already exist

## Merchandise planning
- SaaS product
- Second

## Finance and procurement
- SaaS ERP, standard processes
- Last, after two parallel closes

Source: [@erp-handbook, Section 19.6]

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: Decouple before migrating
# Direct interfaces fall from 96 to 11 before any slice moves

```diagram
type: units
id: fig-deck-interfaces
title: "Direct interfaces to the legacy ERP"
alt: "Ninety-six direct interfaces to the legacy ERP at the start, eleven after the APIs are placed in front of it and before any slice migrates, and none at switch-off."
unit: "about eight interfaces"
note: "96, 11 and 0, rounded to squares of eight"
steps: ["Start", "Before slices", "Switch-off"]
series:
  - {label: "Direct interfaces", counts: [12, 1, 0]}
```

Note:
The Orders, Stock Availability and finance APIs go in front of the ERP and consumers move to them [@erp-handbook, Section 19.6]. The interface count is reported every month, because it is the leading indicator that the switch-off will happen.

---

<!-- layout: cards -->
Kicker: The data centre exit
# Seven important-service applications leave first

## Wave 1
- 7 applications before the peak freeze [@erp-handbook, Section 14.6]
- 2 replatformed, 3 rehosted, 1 SaaS, 1 retired [@erp-handbook, Section 14.6]

## Cloud share
- 35% today [@erp-handbook, Section 14.6]
- 48% after wave 1, 75% in three years [@erp-handbook, Section 14.6]

## Final wave
- The ERP's servers removed
- After the switch-off

Source: [@erp-handbook, Section 14.6]

---

<!-- layout: section -->
# What we ask you to approve
The slices, the order and how we measure

---

<!-- layout: cards -->
Kicker: Decisions for today
# Approve the slices, the order and the measures

## Slices
- Build order and stock
- Buy finance and planning

## Order
- No cutover in peak
- None at financial year-end

## Measures
- Switch-off in month 34 [@erp-handbook, Section 19.6]
- Close from 8 to 5 days [@erp-handbook, Section 19.6]

Source: [@erp-handbook, Section 19.6]

---

<!-- layout: closing -->
# Off the ERP before its support ends, and out of the data centre
Next: decoupling, then the order and stock slice
