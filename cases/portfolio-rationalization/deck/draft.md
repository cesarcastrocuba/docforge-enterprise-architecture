# Remove applications, not budgets

*Rationalizing Quillmere's application and technology estate*

Enterprise architecture · 2024-10-22
# Remove applications, not budgets

<sub>EXECUTIVE TEAM · TECHNOLOGY COST PER ORDER</sub>

Rationalizing the application and technology estate

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

The strategy's third goal is technology cost per order down 20% in three years. Three parts: why a uniform cut fails, what we remove and in which order, and the rules that keep the savings.

</details>

## Why a uniform cut fails

The estate is expensive because it is fragmented

<sub>TWO WAYS TO CUT</sub>

## A 10% cut everywhere removes no application, so the cost returns

| Effect | Uniform cut | Rationalization |
|:--- |:--- |:--- |
| Applications removed | None | 14 in year 1 |
| Invest applications | Cut like the rest | Protected |
| Savings | Return with the next budget | Kept, confirmed by finance |
| Year 1 run cost | 10% on paper | 9% confirmed |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

Finance proposed the uniform cut. It would degrade applications that support differentiating capabilities as much as the ones that should go.

</details>

<sub>WHAT WE FOUND</sub>

## Too many ways to do the same thing

### 11 capabilities

- Supported by three or more applications
- Four applications capture orders

### 9 applications

- With fewer than 20 active users
- Kept alive by habit

### 19 applications

- On technology ending support in three years
- Plus the ERP in four

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

## What we remove, and when

Three waves, each with an owner

<sub>TIME ACROSS THE WHOLE PORTFOLIO</sub>

## Invest in 31, remove 28, move 27, leave 64 alone

### Invest 31

- Differentiating and fit for the target
- Checkout, orchestration, stock data

### Migrate 27

- Valuable, on the wrong technology
- Web shop, store stock, data warehouse

### Eliminate 28

- Low value, poor fit
- Marketplace connector, legacy promotions

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

The other 64 are tolerated: stable, cheap, no reason to spend on them either way.

</details>

<sub>THE PORTFOLIO OVER THREE YEARS</sub>

## From 150 applications to about 118

<a id="fig-deck-portfolio"></a>

![None removed at the start; 14 after year 1, drawn as five units of three; 19 after year 2, six units; about 32 targeted after year 3, eleven units.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Applications removed since the start

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

Fourteen applications were decommissioned in year 1; 131 remained after two years.

</details>

<sub>DATABASES</sub>

## Nine database products become six

### Standard

- Managed PostgreSQL for new work
- One document store, one cache

### Contained

- The ERP's commercial database
- Until the ERP is replaced

### First to move

- 41 instances near end of support
- 30 to the managed service

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 13.7: Consolidating the database estate*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch13-technology-architecture-and-standards.qmd

## What keeps the savings

Two funding rules and eleven principles

<sub>RULES WE ASK YOU TO APPROVE</sub>

## Savings count only when the servers are gone

### No new features

- For eliminate applications
- Only safety and compliance fixes

### Finance confirms

- Each wave's run saving
- Infrastructure removed first

### Retire before you add

- New applications name what they replace
- Paved roads by default

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the reference retailer's portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch11-application-portfolio-management.qmd

## About half of the cost-per-order target comes from a smaller portfolio

Next: the first switch-offs and the database migrations near end of support
