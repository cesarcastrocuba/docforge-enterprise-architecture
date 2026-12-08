---
title: "Within tolerance, with evidence"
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
# Within tolerance, with evidence
The self-assessment at the start of the regulation

Note:
The regulation requires important business services, impact tolerances, dependency maps, scenario tests and remediation [@res-handbook, Section 15.7]. Three parts: what we protect, what the tests found, and what we ask the board to accept.

---

<!-- layout: section -->
# What we protect
Six services, each with a tolerance set from customer harm

---

<!-- layout: cards -->
Kicker: 1 · Important business services
# Six services must stay within their tolerance

## Online ordering
- Tolerance 4 hours [@res-handbook, Section 15.7]
- With click and collect and refunds

## Store sales and payment
- Tolerance 2 hours [@res-handbook, Section 15.7]
- Tills sell offline meanwhile

## Supply services
- Store replenishment
- Supplier payment

Note:
Tolerances were set with each business owner from the harm to customers, not from what systems could do. The six services run through 23 applications and 17 suppliers [@res-handbook, Section 15.7].

---

<!-- layout: section -->
# What the tests found
Twelve scenarios, nine vulnerabilities

---

<!-- layout: cards -->
Kicker: 2 · The finding that mattered most
# Our backups could have been deleted by the attacker they protect against

## The finding
- Backup admins in the store directory
- Directory lost means backups lost

## The decision
- Separate recovery domain
- Immutable copies with a lock

## The evidence
- Restore test passed within tolerance
- Now a standard for every service

Source: [@res-handbook, Appendix A.5]

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Vulnerabilities over time
# Seven of nine are remediated, two remain open

```diagram
type: units
id: fig-deck-vulnerabilities
title: "Vulnerabilities found in the scenario tests"
alt: "Nine vulnerabilities open in March 2025; three remediated and six open in June 2025; seven remediated and two open in December 2025; all nine remediated by the June 2026 target."
unit: "one vulnerability"
steps: ["March 2025", "June 2025", "December 2025", "June 2026 target"]
series:
  - {label: "Remediated", counts: [0, 3, 7, 9]}
  - {label: "Open", counts: [9, 6, 2, 0]}
```

Note:
The remediations came mainly from the first data centre exit wave and the second payment provider. The dates are illustrative [@res-assumptions].

---

<!-- layout: section -->
# What we ask the board
Accept two open items, with dates and owners

---

<!-- layout: comparison -->
Kicker: 3 · The two open vulnerabilities
# Both close with programmes already funded

| Vulnerability | Today | Closes with |
| :--- | :--- | :--- |
| No offline replenishment | Manual lists in stores | The first ERP replacement slice [@res-assumptions] |
| One pick site for online orders | Main distribution centre only | Ship-from-store in each region |
| Status {.highlight} | Within tolerance in tests | Target June 2026 [@res-assumptions] |

Source: [@res-assumptions]

---

<!-- layout: closing -->
# Every important service recovered within its tolerance in a test
Next: the yearly review of services and tolerances, and the two open items each quarter
