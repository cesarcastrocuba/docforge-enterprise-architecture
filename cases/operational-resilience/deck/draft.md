# Three services passed; four open items, three outside tolerance

*Operational resilience self-assessment for the board*

Enterprise architecture · 2026-02-12
# Three services passed; four open items, three outside tolerance

<sub>BOARD · OPERATIONAL RESILIENCE</sub>

The self-assessment at the start of the national NIS2 measures

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 15.7

<details>
<summary>Speaker notes</summary>

NIS2 asks us for business continuity and disaster recovery; the board set a tolerance for each important service. The method needs important business services, impact tolerances, dependency maps, scenario tests and remediation. Three parts: what we protect, what the tests found, and what we ask the board to accept.

</details>

## What we protect

Six services, each with a tolerance set from customer harm

<sub>IMPORTANT BUSINESS SERVICES</sub>

## Six services must stay within their tolerance

### Online ordering

- Tolerance 4 hours
- Click and collect: eight hours
- Refunds: one day

### Store sales and payment

- Tolerance 2 hours
- Tills sell offline meanwhile

### Supply services

- Store replenishment: one day
- Supplier payment: three days

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 15.7

<details>
<summary>Speaker notes</summary>

Tolerances were set with each business owner from the harm to customers, not from what systems could do. The six services run through 23 applications and 17 suppliers.

</details>

## What the tests found

Twelve scenarios, nine vulnerabilities

<sub>RESULTS BY SERVICE</sub>

## Three services passed their last test; three have an untested or weak part

| Service | Tolerance | Last test | Result |
|:--- |:--- |:--- |:--- |
| Online ordering | 4 hours | Cloud region failover, November 2025 | Partial: 2 h 50 min; ERP loss not tested |
| Store sales and payment | 2 hours | Offline tills, October 2025 | Passed: 2 hours offline |
| Refunds, supplier payment | 1 and 3 days | Payment and file tests, September 2025 | Passed |
| Click and collect | 8 hours | Failover, November 2025 | Partial: hand-over in store not tested |
| Store replenishment | 1 day | Store restore, June 2025 | Partial: fresh products missed |

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The tolerances of online ordering and store sales are the handbook's, as on the earlier slide; the others are illustrative. Partial means that the technology recovered in time but the service as a customer or a store sees it was not fully proven. Online ordering passed for the loss of a cloud region, but losing the ERP is untested and is an open item later in the deck. The hand-over test for click and collect is planned for April 2026; replenishment is tested again with the first slice of the ERP replacement.

</details>

<sub>THE FINDING THAT MATTERED MOST</sub>

## Our backups could have been deleted by the attacker they protect against

### The finding

- Backup admins in the store directory
- Directory lost means backups lost

### The decision

- Separate recovery domain
- Immutable copies with a lock

### The evidence

- Restore in ten hours; objective twelve
- 40 of 180 stores reconnected
- Vantmoor's stores not tested

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Appendix A.5

<details>
<summary>Speaker notes</summary>

The servers of all 180 Quillmere stores were restored, but only 40 stores were reconnected to them, and Vantmoor's 40 stores were left out because their old tills are replaced during 2026. The NIS2 duties cover both businesses, so this evidence is incomplete. The next restore test, in June 2026, covers both. The separate recovery domain is now a standard for every important service.

</details>

<sub>VULNERABILITIES OVER TIME</sub>

## Seven of nine are remediated, two remain open

<a id="fig-deck-vulnerabilities"></a>

![Nine vulnerabilities open in March 2025; three remediated and six open in June 2025; seven remediated and two open in December 2025; all nine remediated by the December 2026 target.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Vulnerabilities found in the scenario tests

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The remediations came mainly from the first data centre exit wave and the second payment provider. Two more items were found in January outside the scenario tests: click and collect's dependency on store systems, and online ordering's on the ERP. They come later in the deck. The dates are illustrative.

</details>

## What we ask the board

Accept four open items with dates, and retain two risks by name

<sub>OPEN ITEMS</sub>

## Three open items could take a service outside its tolerance

| Item | Today | Closes |
|:--- |:--- |:--- |
| Click and collect needs store systems (R-13) | 12 hours to restore against 8 tolerated | June 2026 |
| Distribution centre stock needs the ERP (R-14) | 10 hours to recover against 4 tolerated | September 2026 |
| One main pick site for online orders (R-05) | Stores can pick 30% of the volume | December 2026 |
| No offline replenishment (R-04) | Within tolerance; manual lists miss fresh products | September 2026 |

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

R-13 and R-14 were found last month, when each service's tolerance was compared with the recovery of its dependencies. Until June, stores hand over parcels from a printed list. R-14 improves in May, when the warehouse system can publish stock without the ERP, and closes with the first slice of the ERP replacement; R-04 waits for the same slice. R-05 waits for hub stores with enough picking capacity.

</details>

<sub>RISKS TO RETAIN BY NAME</sub>

## Two risks stay outside tolerance at any reasonable cost

### Attacker inside over 35 days

- R-11: the locked copies may all be infected
- Monthly copy, kept 12 months

### Loss of the cloud provider

- R-12: 19 of 23 applications depend on it
- 26 hours to start elsewhere, 4 tolerated

### What we ask

- Retain each to its own review: R-11 in June, R-12 in December
- See the next exit exercise in October

Source: DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The board's own criteria say that a risk that can take a service outside its tolerance is retained only by name, so both need a recorded decision. Running the order services on two providers at once would close R-12, at the price of a second platform to operate; we do not recommend it. The exit exercise of October 2025 took 26 hours against the plan's 72.

</details>

## Three of six services passed their last test in full

Next: the hand-over test in April, the stock feed test in May, and the open items every quarter
