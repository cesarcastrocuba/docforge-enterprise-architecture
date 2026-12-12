# Within tolerance, with evidence

*Operational resilience self-assessment for the board*

Enterprise architecture · 2026-02-12
# Within tolerance, with evidence

<sub>BOARD · OPERATIONAL RESILIENCE</sub>

The self-assessment at the start of the regulation

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.0.0 Section 15.7

<details>
<summary>Speaker notes</summary>

The regulation requires important business services, impact tolerances, dependency maps, scenario tests and remediation. Three parts: what we protect, what the tests found, and what we ask the board to accept.

</details>

## What we protect

Six services, each with a tolerance set from customer harm

<sub>IMPORTANT BUSINESS SERVICES</sub>

## Six services must stay within their tolerance

### Online ordering

- Tolerance 4 hours
- With click and collect and refunds

### Store sales and payment

- Tolerance 2 hours
- Tills sell offline meanwhile

### Supply services

- Store replenishment
- Supplier payment

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.0.0 Section 15.7

<details>
<summary>Speaker notes</summary>

Tolerances were set with each business owner from the harm to customers, not from what systems could do. The six services run through 23 applications and 17 suppliers.

</details>

## What the tests found

Twelve scenarios, nine vulnerabilities

<sub>THE FINDING THAT MATTERED MOST</sub>

## Our backups could have been deleted by the attacker they protect against

### The finding

- Backup admins in the store directory
- Directory lost means backups lost

### The decision

- Separate recovery domain
- Immutable copies with a lock

### The evidence

- Restore test passed within tolerance
- Now a standard for every service

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.0.0 Appendix A.5

<sub>VULNERABILITIES OVER TIME</sub>

## Seven of nine are remediated, two remain open

<a id="fig-deck-vulnerabilities"></a>

![Nine vulnerabilities open in March 2025; three remediated and six open in June 2025; seven remediated and two open in December 2025; all nine remediated by the June 2026 target.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Vulnerabilities found in the scenario tests

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The remediations came mainly from the first data centre exit wave and the second payment provider. The dates are illustrative.

</details>

## What we ask the board

Accept two open items, with dates and owners

<sub>THE TWO OPEN VULNERABILITIES</sub>

## Both close with programmes already funded

| Vulnerability | Today | Closes with |
|:--- |:--- |:--- |
| No offline replenishment | Manual lists in stores | The first ERP replacement slice |
| One pick site for online orders | Main distribution centre only | Ship-from-store in each region |
| Status | Within tolerance in tests | Target June 2026 |

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

## Every important service recovered within its tolerance in a test

Next: the yearly review of services and tolerances, and the two open items each quarter
