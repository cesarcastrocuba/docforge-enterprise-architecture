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
Kicker: Two ways to cut
# A 10% cut everywhere removes no application, so the cost returns

| Effect | Uniform cut | Rationalization |
| :--- | :--- | :--- |
| Applications removed | None | 14 planned in year 1 [@port-handbook-11-7] |
| Invest applications | Cut like the rest | Protected |
| Savings | Return with the next budget | Kept, confirmed by finance |
| Year 1 run cost {.highlight} | 10% on paper [@port-handbook-11-7] | 9% target, counted only when finance confirms it |

Source: [@port-handbook-11-7]

Note:
Finance proposed the uniform cut. It would degrade applications that support differentiating capabilities as much as the ones that should go.

---

<!-- layout: cards -->
Kicker: What we found
# Too many ways to do the same thing

## 11 capabilities
- Supported by three or more applications
- Four applications capture orders

## 9 applications
- With fewer than 20 active users [@port-handbook-11-7]
- Twelve people on the old promotions tool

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
Kicker: TIME across the whole portfolio
# Invest in 31, remove 28, move 27, leave 64 alone

## Invest 31
- Differentiating and fit for the target
- Checkout, orchestration, stock data

## Migrate 27
- Valuable, on the wrong technology
- Web shop, store stock, data warehouse

## Eliminate 28
- Low value, poor fit
- Marketplace connector, call-centre order tool

Source: [@port-handbook-11-7]

Note:
The other 64 are tolerated: stable, cheap, no reason to spend on them either way [@port-handbook-11-7].

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: The portfolio over three years
# From 150 applications to about 118

```diagram
type: units
id: fig-deck-portfolio
title: "Applications the plan removes"
alt: "None removed at the start; 14 planned after year 1, drawn as five units of three; about 32 planned after year 3, eleven units."
unit: "three applications"
note: "rounded to the nearest unit"
steps: ["Start", "After year 1", "After year 3"]
series:
  - {label: "Removed", counts: [0, 5, 11]}
```

Note:
The plan switches off 14 applications in year 1 and leaves about 118 of 150 after three years [@port-handbook-11-7]. The pilot, the legacy promotions tool, is already off; it also stopped a price file that nobody had registered, so every later switch-off starts with a harvest of file transfers.

---

<!-- layout: cards -->
Kicker: Databases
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
Kicker: Rules we ask you to approve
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
Next: wave 1, starting with Reporting Tool B, and the databases near end of support
