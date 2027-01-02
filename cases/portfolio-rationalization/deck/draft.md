# Remove applications, not budgets

*Rationalizing Quillmere's application and technology estate*

Enterprise architecture · 2024-10-15
# Remove applications, not budgets

<sub>EXECUTIVE TEAM · TECHNOLOGY COST PER ORDER</sub>

Rationalizing the application and technology estate

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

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
| Applications removed | None | 14 planned in year 1 |
| Invest applications | Cut like the rest | Protected |
| Savings | Return with the next budget | Kept, confirmed by finance |
| Year 1 run cost | 10% on paper | 9% target, counted only when finance confirms it |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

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
- Twelve people on the old promotions tool

### 19 applications

- On technology ending support in three years
- Plus the ERP in four

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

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
- Marketplace connector, call-centre order tool

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

The other 64 are tolerated: stable, cheap, no reason to spend on them either way.

</details>

<sub>THE PORTFOLIO OVER THREE YEARS</sub>

## From 150 applications to about 118

<a id="fig-deck-portfolio"></a>

![None removed at the start; 14 planned after year 1, drawn as five units of three; about 32 planned after year 3, eleven units.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Applications the plan removes

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

<details>
<summary>Speaker notes</summary>

The plan switches off 14 applications in year 1 and leaves about 118 of 150 after three years. The pilot, the legacy promotions tool, is already off; it also stopped a price file that nobody had registered, so every later switch-off starts with a harvest of file transfers.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 13.7: Consolidating the Database Estate*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch13-technology-architecture-and-standards.qmd

## What keeps the savings

Three funding rules and eleven principles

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 11.7: Rationalizing the Reference Retailer's Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch11-application-portfolio-management.qmd

## Fewer applications, and savings that finance has confirmed

Next: the first wave of switch-offs and the databases near end of support
