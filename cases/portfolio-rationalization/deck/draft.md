---
title: "Remove applications, not budgets"
subtitle: "Rationalizing Quillmere's application and technology estate"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2024-10-22"
topic: "Portfolio rationalization"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Executive team · technology cost per order
# Remove applications, not budgets
Rationalizing the application and technology estate

Note:
The strategy's third goal is technology cost per order down 20% in three years [@port-handbook-11-7]. Three parts: why a uniform cut fails, what we remove and in which order, and the rules that keep the savings.

---

<!-- layout: section -->
# Why a uniform cut fails
The estate is expensive because it is fragmented

---

<!-- layout: comparison -->
Kicker: 1 · Two ways to cut
# A 10% cut everywhere removes no application, so the cost returns

| Effect | Uniform cut | Rationalization |
| :--- | :--- | :--- |
| Applications removed | None | 14 in year 1 [@port-handbook-11-7] |
| Invest applications | Cut like the rest | Protected |
| Savings | Return with the next budget | Kept, confirmed by finance |
| Year 1 run cost {.highlight} | 10% on paper [@port-handbook-11-7] | 9% confirmed |

Source: [@port-handbook-11-7]

Note:
Finance proposed the uniform cut. It would degrade applications that support differentiating capabilities as much as the ones that should go.

---

<!-- layout: cards -->
Kicker: 1 · What we found
# Too many ways to do the same thing

## 11 capabilities
- Supported by three or more applications
- Four applications capture orders

## 9 applications
- With fewer than 20 active users [@port-handbook-11-7]
- Kept alive by habit

## 19 applications
- On technology ending support in three years
- Plus the ERP in four

Source: [@port-handbook-11-7]

---

<!-- layout: section -->
# What we remove, and when
Three waves, each with an owner

---

<!-- layout: cards -->
Kicker: 2 · TIME across the whole portfolio
# Invest in 31, remove 28, move 27, leave 64 alone

## Invest 31
- Differentiating and fit for the target
- Checkout, orchestration, stock data

## Migrate 27
- Valuable, on the wrong technology
- Web shop, store stock, data warehouse

## Eliminate 28
- Low value, poor fit
- Marketplace connector, legacy promotions

Source: [@port-handbook-11-7]

Note:
The other 64 are tolerated: stable, cheap, no reason to spend on them either way [@port-handbook-11-7].

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · The portfolio over three years
# From 150 applications to about 118

```diagram
type: units
id: fig-deck-portfolio
title: "Applications removed since the start"
alt: "None removed at the start; 14 after year 1, drawn as five units of three; 19 after year 2, six units; about 32 targeted after year 3, eleven units."
unit: "three applications"
note: "rounded to the nearest unit"
steps: ["Start", "Year 1", "Year 2", "Year 3 target"]
series:
  - {label: "Removed", counts: [0, 5, 6, 11]}
```

Note:
Fourteen applications were decommissioned in year 1; 131 remained after two years [@port-handbook-11-7].

---

<!-- layout: cards -->
Kicker: 2 · Databases
# Nine database products become six

## Standard
- Managed PostgreSQL for new work
- One document store, one cache

## Contained
- The ERP's commercial database
- Until the ERP is replaced

## First to move
- 41 instances near end of support [@port-handbook-13-7]
- 30 to the managed service [@port-handbook-13-7]

Source: [@port-handbook-13-7]

---

<!-- layout: section -->
# What keeps the savings
Two funding rules and eleven principles

---

<!-- layout: cards -->
Kicker: 3 · Rules we ask you to approve
# Savings count only when the servers are gone

## No new features
- For eliminate applications
- Only safety and compliance fixes

## Finance confirms
- Each wave's run saving
- Infrastructure removed first

## Retire before you add
- New applications name what they replace
- Paved roads by default

Source: [@port-handbook-11-7]

---

<!-- layout: closing -->
# About half of the cost-per-order target comes from a smaller portfolio
Next: the first switch-offs and the database migrations near end of support
