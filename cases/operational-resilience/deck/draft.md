---
title: "Four services proven, two gaps with dates"
subtitle: "Operational resilience self-assessment for the board"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-02-12"
topic: "Operational resilience"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Board · operational resilience
# Four services proven, two gaps with dates
The self-assessment at the start of the regulation

Note:
The regulation requires important business services, impact tolerances, dependency maps, scenario tests and remediation [@res-handbook, Section 15.7]. Three parts: what we protect, what the tests found, and what we ask the board to accept.

---

<!-- layout: section -->
# What we protect
Six services, each with a tolerance set from customer harm

---

<!-- layout: cards -->
Kicker: Important business services
# Six services must stay within their tolerance

## Online ordering
- Tolerance 4 hours [@res-handbook, Section 15.7]
- Click and collect: eight hours
- Refunds: one day

## Store sales and payment
- Tolerance 2 hours [@res-handbook, Section 15.7]
- Tills sell offline meanwhile

## Supply services
- Store replenishment: one day
- Supplier payment: three days

Note:
Tolerances were set with each business owner from the harm to customers, not from what systems could do. The six services run through 23 applications and 17 suppliers [@res-handbook, Section 15.7].

---

<!-- layout: section -->
# What the tests found
Twelve scenarios, nine vulnerabilities

---

<!-- layout: comparison -->
Kicker: Results by service
# Four services passed in full; two have an untested or weak part

| Service | Tolerance | Last test | Result |
| :--- | :--- | :--- | :--- |
| Online ordering | 4 hours [@res-assumptions] | Failover, November 2025 | Passed in 2 h 50 min |
| Store sales and payment | 2 hours [@res-assumptions] | Offline tills, October 2025 | Passed: 12 hours offline |
| Refunds, supplier payment | 1 and 3 days [@res-assumptions] | Payment and file tests, September 2025 | Passed |
| Click and collect {.highlight} | 8 hours [@res-assumptions] | Failover, November 2025 | Partial: hand-over in store not tested |
| Store replenishment {.highlight} | 1 day [@res-assumptions] | Store restore, June 2025 | Partial: fresh products missed |

Source: [@res-assumptions]

Note:
Partial means that the technology recovered in time but the service as a customer or a store sees it was not fully proven. The hand-over test for click and collect is planned for April 2026; replenishment is tested again with the first slice of the ERP replacement [@res-assumptions].

---

<!-- layout: cards -->
Kicker: The finding that mattered most
# Our backups could have been deleted by the attacker they protect against

## The finding
- Backup admins in the store directory
- Directory lost means backups lost

## The decision
- Separate recovery domain
- Immutable copies with a lock

## The evidence
- Stores restored in ten hours, inside the objective of twelve
- Now a standard for every service

Source: [@res-handbook, Appendix A.5]

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: Vulnerabilities over time
# Seven of nine are remediated, two remain open

```diagram
type: units
id: fig-deck-vulnerabilities
title: "Vulnerabilities found in the scenario tests"
alt: "Nine vulnerabilities open in March 2025; three remediated and six open in June 2025; seven remediated and two open in December 2025; all nine remediated by the December 2026 target."
unit: "one vulnerability"
steps: ["March 2025", "June 2025", "December 2025", "December 2026 target"]
series:
  - {label: "Remediated", counts: [0, 3, 7, 9]}
  - {label: "Open", counts: [9, 6, 2, 0]}
```

Note:
The remediations came mainly from the first data centre exit wave and the second payment provider. Click and collect's dependency on store systems is a tenth item, found in January outside the scenario tests, and comes later in the deck. The dates are illustrative [@res-assumptions].

---

<!-- layout: section -->
# What we ask the board
Accept three open items with dates, and retain one risk by name

---

<!-- layout: comparison -->
Kicker: Open items
# Two of the open items could take a service outside its tolerance

| Item | Today | Closes |
| :--- | :--- | :--- |
| Click and collect needs store systems (R-13) {.highlight} | 12 hours to restore against 8 tolerated [@res-assumptions] | June 2026 |
| One main pick site for online orders (R-05) {.highlight} | Stores can pick 30% of the volume [@res-assumptions] | December 2026 |
| No offline replenishment (R-04) | Within tolerance; manual lists miss fresh products | September 2026 [@res-assumptions] |
| Attacker inside for more than 35 days (R-11) | Monthly copy kept 12 months [@res-assumptions] | Retain by name |

Source: [@res-assumptions]

Note:
R-13 was found last month, when each service's tolerance was compared with the recovery time of its dependencies. Until June, stores hand over parcels from a printed list. R-05 waits for hub stores with enough picking capacity. R-04 waits for the first slice of the ERP replacement. The board's own criteria say that a risk of this size is retained only by name, so R-11 needs a recorded decision [@res-assumptions].

---

<!-- layout: closing -->
# Four of six services recovered within tolerance in full tests
Next: hand-over test for click and collect in April, and the open items every quarter
