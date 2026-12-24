---
title: "Risk Register: Important Business Services"
doc_type: risk-register
subtitle: "Technology risks of the six important business services, from the scenario tests to the regulation's start"
initiative: "Operational resilience programme"
version: "1.3.0"
status: active
owner: "Chief architect"
review_date: "2026-03-27"
scale: 5
language: en
date: "2026-01-30"
data:
  items: "data/items.csv"
document_control:
  version: "1.3.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Chief information security officer"
    - "Head of infrastructure"
  approvers:
    - "Chief risk officer"
  history:
    - version: "1.0.0"
      date: "2025-03-28"
      author: "Chief architect"
      changes: "Nine vulnerabilities from the twelve scenario tabletops, linked to the repository"
    - version: "1.1.0"
      date: "2025-06-27"
      author: "Chief architect"
      changes: "R-03, R-08 and R-09 closed: restore test passed, refund procedure approved, file transfer moved to the managed service; I-01 added"
    - version: "1.2.0"
      date: "2025-11-28"
      author: "Chief architect"
      changes: "R-01, R-02, R-06 and R-07 closed after the data centre exit wave, the second payment provider, the failover test and the second notification channel"
    - version: "1.3.0"
      date: "2026-01-30"
      author: "Chief architect"
      changes: "Review at the regulation's start: two vulnerabilities open with dependencies; concentration risk R-12 added; R-13 found while checking each service against the recovery time of its dependencies"
---

# Context and Scope {#sec-context_and_scope}

The register covers the technology risks of Quillmere's six important business services: online ordering, store sales and payment, click and collect, customer refunds, store replenishment and supplier payment [@res-handbook-15-7]. It holds the nine vulnerabilities the twelve scenario tabletops found, the risks the continuity plan and the threat model accepted, and the assumptions, issues, dependencies and debt behind them.

Every item is linked in the repository to the elements it concerns: applications, interfaces, infrastructure, locations and suppliers. The repository holds 61 technology risks in all; this register shows the ones that concern the important business services [@res-handbook-15-7]. The register is reviewed on 30 January 2026, a month after the operational resilience regulation started to apply [@res-assumptions].

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Risks and technical debt are scored on two dimensions from 1 to 5. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without customers noticing, to 5, an important business service outside its impact tolerance. The score is their product; DocForge's bands are high from 15, medium from 6 to 14 and low up to 5.

The board's risk appetite statements set the limits [@res-handbook-15-2]. A risk that can take an important business service outside its tolerance exceeds the cyber risk tolerance and must be reduced, not retained, unless the board retains it by name. Three open items need that decision from the board in February 2026: R-11 is proposed for retention by name, and R-05 and R-13 stay outside tolerance until their due dates. Every score is illustrative [@res-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

<!-- raid-log -->

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

Each risk is written as cause, event and consequence, so the treatment aims at the cause. Nine of the risks are the vulnerabilities the scenario tests found; seven were remediated within eighteen months, mainly through the first data centre exit wave and a second payment provider [@res-handbook-15-7].

| Category | Risks |
| :--- | :--- |
| Site and region loss | R-01, R-05, R-06 |
| Cyber | R-03, R-10, R-11 |
| Supplier | R-02, R-07, R-12 |
| Process and workaround | R-04, R-08, R-09 |
| Dependency slower than its service | R-13 |

: Risks by category {#tbl-categories}

R-13 is not one of the nine. No scenario test found it, because the failover test stopped at the order services; it came out of comparing every service's tolerance with the recovery time of what it depends on, a check now made at each review. The list of vulnerabilities beyond the four the handbook names is illustrative [@res-assumptions].

# Assumptions {#sec-assumptions}

- **A-01** The regulator's final guidance does not shorten the tolerances the board approved. If it does, the continuity plan's strategies are reviewed service by service.
- **A-02** Every store sells offline for a full trading day. Twenty stores proved it for 12 hours on 8 October 2025; a sample of 20 is tested each quarter, because store sales' tolerance of two hours and the 12-hour restore of store systems both depend on it.

# Issues {#sec-issues}

- **I-01** The store replenishment test of June 2025 was partial: store servers were restored within their objective, but manual replenishment lists missed fresh products in two test stores.

# Dependencies {#sec-dependencies}

- **D-01** An alternative to the main distribution centre depends on ship-from-store capacity. Ship from store has run in all 180 stores since March 2025, but they can pick only about 30% of the centre's peak online volume. Logistics adds picking stations and staff plans for one hub store per region by September 2026.
- **D-02** Offline replenishment needs the order and stock services of the first slice of the ERP replacement.

# Technical Debt {#sec-technical_debt}

- **T-01** The procedure to rebuild the backup catalogue from vault metadata has never been run. Until it is, a loss of the catalogue with the backup servers would slow a restore. The threat model set the test for 31 December 2025 (T-22). It was missed because the same team ran the order services failover in November; the new date is 31 March 2026, and it is not moved again without the chief risk officer.

# Treatment Plan {#sec-treatment_plan}

| Item | Treatment | Effectiveness measure |
| :--- | :--- | :--- |
| R-01 | First data centre exit wave moves the seven applications to the primary cloud | No important-service application only in the data centre |
| R-02 | Second payment provider for every channel | Each provider takes the full load in a quarterly test |
| R-03 | Separate recovery domain and immutable vault (decision record 0002) | Restore from the vault with production identity unused |
| R-04, I-01, D-02 | Offline replenishment with the first ERP replacement slice; fresh products added to the manual lists now | A replenishment test passed in full |
| R-05, D-01 | One hub store per region with capacity for the centre's online orders | Online orders fulfilled from stores in a test of distribution centre loss |
| R-06 | Warm standby of the order services in a second region | Failover within the four-hour tolerance |
| R-07 | Second notification channel by email and app | Collection codes delivered with the SMS supplier off |
| R-08 | Refund voucher procedure for the call centre | Refunds issued in a test with payments down |
| R-09 | Managed file transfer with an owner and a standby | Payment files sent with the primary server off |
| R-10 | Identity federation to Vantmoor stores (exception EX-A19 closed) | No store access trusted on network location |
| R-11, T-01 | Monthly copy kept 12 months under its own lock; catalogue rebuild tested | Restore from a copy older than 35 days |
| R-12 | Exit plan for the primary provider, exercised yearly | Exit exercise completed with a measured duration |
| R-13 | Collection list printed outside the store network now; store picking application reads collections from the order services by June 2026 | Parcels handed over in a test with store servers off |

: Treatment plan {#tbl-treatment}

Triggers and residual scores, once the treatments are done:

| Item | Trigger | Residual |
| :--- | :--- | :--- |
| R-03 | A restore test that needs production identity | 1 × 5 = 5 |
| R-04 | A replenishment test with missing lines | 2 × 3 = 6 |
| R-05 | A distribution centre test outside tolerance | 1 × 5 = 5 |
| R-11 | An incident with a dwell time over 35 days | 2 × 4 = 8 |
| R-12 | An exit exercise longer than its plan | 2 × 4 = 8 |
| R-13 | A hand-over test longer than 8 hours | 1 × 5 = 5 |

: Triggers and residual scores {#tbl-residual}

# Monitoring and Review {#sec-monitoring_and_review}

The chief architect reviews the register after every scenario test and every incident that touches an important business service, and the chief risk officer reports the open items to the board each quarter. An item closes only with the evidence named in its effectiveness measure, and the resilience self-assessment records each closed vulnerability with that evidence [@res-handbook-a5].

# Related Documents {#sec-references}

- *Operational Resilience Plan*: tolerances, strategies and test results per service.
- *Threat Model: Backup and Recovery Path*: the residual risks behind R-11 and T-01.
- *Decision record 0002*: the treatment of R-03.
