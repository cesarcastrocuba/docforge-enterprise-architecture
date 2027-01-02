# Risk Register: Important Business Services

*Technology risks of the six important business services, from the scenario tests to the start of the national NIS2 measures*

2026-01-30
<a id="sec-context_and_scope"></a>

# Context and Scope

The register covers the technology risks of Quillmere's six important business services: online ordering, store sales and payment, click and collect, customer refunds, store replenishment and supplier payment [1]. It holds the nine vulnerabilities the twelve scenario tabletops found, the risks the continuity plan and the threat model accepted, and the assumptions, issues, dependencies and debt behind them.

Every item is linked in the repository to the elements it concerns: applications, interfaces, infrastructure, locations and suppliers. The repository holds 61 technology risks in all; this register shows the ones that concern the important business services [1]. The register is reviewed on 30 January 2026, a month after the national NIS2 measures started to apply [2].

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Risks and technical debt are scored on two dimensions from 1 to 5. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without customers noticing, to 5, an important business service outside its impact tolerance. The score is their product; DocForge's bands are high from 15, medium from 6 to 14 and low up to 5.

The board's risk appetite statements set the limits [3]. A risk that can take an important business service outside its tolerance exceeds the cyber risk tolerance and must be reduced, not retained, unless the board retains it by name. Five open risks have impact 5 and need a decision from the board in February 2026. R-05, R-13 and R-14 can take a service outside its tolerance until their due dates. R-11 and R-12 are proposed for retention by name, because no treatment in proportion to the risk brings them inside. Every score is illustrative [2].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 1.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 3 | 3 | 8 | 14 |
| Assumption | 2 | 0 | 0 | 2 |
| Issue | 0 | 1 | 0 | 1 |
| Dependency | 2 | 0 | 0 | 2 |
| Technical debt | 1 | 0 | 1 | 2 |
| **Total** | **8** | **4** | **9** | **21** |

<a id="tbl-risk-summary-band"></a>**Table 2.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 0 | 3 | 3 |
| Medium | 4 | 3 | 6 | 13 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **4** | **3** | **9** | **16** |

<a id="tbl-raid-assumptions"></a>**Table 3.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | Tolerances stand under the authority's guidance | Chief risk officer | 2026-03-31 | Open |
| A-02 | Stores sell offline for 2 hours | Store operations | 2026-03-31 | Open |

<a id="tbl-raid-issues"></a>**Table 4.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | Store replenishment test was partial | Supply chain domain architect | 2026-09-30 | In progress |

<a id="tbl-raid-dependencies"></a>**Table 5.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Ship-from-store capacity for online orders | Head of logistics | 2026-09-30 | Open |
| D-02 | ERP replacement slice 1 | Chief architect | 2026-09-30 | Open |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 6.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | — | R-03 |
| 3 | — | — | R-07, R-08, T-01 | R-04, R-10 | R-01, R-02 |
| 2 | — | — | — | R-09, T-02 | R-05, R-06, R-11, R-12, R-13, R-14 |
| 1 | — | — | — | — | — |

<a id="tbl-risk-register"></a>**Table 7.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-03 | Ransomware deletes the backups | 20 | High |
| R-01 | Loss of the primary data centre | 15 | High |
| R-02 | Failure of the only payment provider | 15 | High |
| R-04 | Stores cannot replenish while store systems are down | 12 | Medium |
| R-10 | Acquired store network trusted without identity | 12 | Medium |
| R-05 | Loss of the main distribution centre | 10 | Medium |
| R-06 | Cloud region outage | 10 | Medium |
| R-11 | Dwell time beyond the retention lock | 10 | Medium |
| R-12 | Concentration on the primary cloud provider | 10 | Medium |
| R-13 | Click and collect depends on slower store systems | 10 | Medium |
| R-14 | Legacy ERP stays in the data centre until its switch-off | 10 | Medium |
| R-07 | Single notification supplier for click and collect | 9 | Medium |
| R-08 | No documented workaround for refunds | 9 | Medium |
| T-01 | Catalogue rebuild untested | 9 | Medium |
| R-09 | Supplier payment files on one unmanaged server | 8 | Medium |
| T-02 | Restore points of some store servers not scanned | 8 | Medium |

<a id="tbl-risk-treatment"></a>**Table 8.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-03 | Reduce | Chief information security officer | 2025-05-30 | Closed |
| R-01 | Reduce | Head of infrastructure | 2025-10-31 | Closed |
| R-02 | Reduce | Head of payments | 2025-09-30 | Closed |
| R-04 | Reduce | Supply chain domain architect | 2026-09-30 | In progress |
| R-10 | Reduce | Security architect | 2025-03-31 | Closed |
| R-05 | Reduce | Head of logistics | 2026-12-31 | Open |
| R-06 | Reduce | Head of infrastructure | 2025-11-30 | Closed |
| R-11 | Retain | Chief information security officer | 2026-06-30 | Open |
| R-12 | Retain | Chief architect | 2026-12-31 | Open |
| R-13 | Reduce | Commerce domain architect | 2026-06-30 | In progress |
| R-14 | Reduce | Head of infrastructure | 2026-09-30 | In progress |
| R-07 | Reduce | Commerce domain architect | 2025-08-31 | Closed |
| R-08 | Reduce | Head of customer service | 2025-06-13 | Closed |
| T-01 | Reduce | Head of infrastructure | 2026-03-31 | Open |
| R-09 | Reduce | Finance systems lead | 2025-06-30 | Closed |
| T-02 | Reduce | Head of infrastructure | 2025-10-31 | Closed |

Each risk is written as cause, event and consequence, so the treatment aims at the cause. Nine of the risks are the vulnerabilities the scenario tests found; seven were remediated within eighteen months, mainly through the first data centre exit wave and a second payment provider [1].

<a id="tbl-categories"></a>**Table 9.** Risks by category

| Category | Risks |
| :--- | :--- |
| Site and region loss | R-01, R-05, R-06, R-14 |
| Cyber | R-03, R-10, R-11 |
| Supplier | R-02, R-07, R-12 |
| Process and workaround | R-04, R-08, R-09 |
| Dependency slower than its service | R-13 |

R-13 and R-14 are not among the nine. No scenario test found them: the failover test stopped at the order services, and the data centre scenario was closed when the seven applications had left, without asking what stayed behind. Both came out of comparing every service's tolerance with the recovery time and the recovery point of what it depends on, a check now made at each review.

R-12 is open for a different reason. The exit plan works, but its first exercise took 26 hours, and online ordering tolerates 4. Running the order services on two providers at once would close the gap; it was rejected because the teams would have to build, patch and test every service twice, all year, for an event scored as unlikely [2]. The list of vulnerabilities beyond the four the handbook names is illustrative [2].

<a id="sec-assumptions"></a>

# Assumptions

- **A-01** The NIS2 authority's guidance asks for nothing stricter than the tolerances the board approved. If it does, the continuity plan's strategies are reviewed service by service.
- **A-02** Every store sells offline for 2 hours within offline card limits, the store offline design. Twenty stores proved it on 8 October 2025, and a sample of 20 is tested each quarter, because store sales' tolerance of two hours depends on it. During the 12-hour restore of store systems, tills reach payment authorization through the payment segment.

<a id="sec-issues"></a>

# Issues

- **I-01** The store replenishment test of June 2025 was partial: store servers were restored within their objective, but manual replenishment lists missed fresh products in two test stores.

<a id="sec-dependencies"></a>

# Dependencies

- **D-01** An alternative to the main distribution centre depends on ship-from-store capacity. Ship from store has run in all 180 stores since March 2025, but they can pick only about 30% of the centre's peak online volume. Logistics adds picking stations and staff plans for one hub store per region by September 2026.
- **D-02** Offline replenishment needs the order and stock services of the first slice of the ERP replacement, planned for September 2026. The same slice takes distribution centre stock out of the ERP, which closes R-14. If it slips past peak to January 2027, both items stay open through peak and the board is told.

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** The procedure to rebuild the backup catalogue from vault metadata has never been run. Until it is, a loss of the catalogue with the backup servers would slow a restore. The threat model set the test for 31 December 2025 (T-22). It was missed because the same team ran the order services failover in November; the new date is 31 March 2026, and it is not moved again without the chief risk officer.
- **T-02** The threat model of June 2025 left the malware scan of restore points at 70% of store servers, with full coverage due by 31 October 2025 (T-24). The scan reached the servers of all 180 Quillmere stores on 24 October. Vantmoor's servers are not scanned; they are replaced when its stores join the standard profile during 2026, and until then their restore points are checked by hand [2].

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment plan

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
| R-12 | Retained; exit plan for the primary provider, exercised yearly | Each exercise shorter than the last: 26 hours in October 2025 |
| R-13 | Collection list printed outside the store network now; store picking application reads collections from the order services by June 2026 | Parcels handed over in a test with store servers off |
| R-14, D-02 | Warehouse system publishes its own stock movements when the ERP cannot, by 29 May 2026; first ERP slice moves the stock ledger in September 2026 | Distribution centre stock promised within 3 hours in a test with the ERP off |
| T-02 | Scan extended to every Quillmere store server | Scan report shows no unscanned restore point |

Triggers and residual scores, once the treatments are done:

<a id="tbl-residual"></a>**Table 11.** Triggers and residual scores

| Item | Trigger | Residual |
| :--- | :--- | :--- |
| R-03 | A restore test that needs production identity | 1 × 5 = 5 |
| R-04 | A replenishment test with missing lines | 2 × 3 = 6 |
| R-05 | A distribution centre test outside tolerance | 1 × 5 = 5 |
| R-11 | An incident with a dwell time over 35 days | 2 × 4 = 8 |
| R-12 | An exit exercise longer than the one before | 2 × 5 = 10, retained |
| R-13 | A hand-over test longer than 8 hours | 1 × 5 = 5 |
| R-14 | A switch to the warehouse feed longer than 3 hours | 2 × 3 = 6 from September 2026 until the switch-off in May 2028: the ERP still feeds supplier payment and replenishment, both within tolerance |

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The chief architect reviews the register after every scenario test and every incident that touches an important business service, and the chief risk officer reports the open items to the board each quarter. An item closes only with the evidence named in its effectiveness measure, and the resilience self-assessment records each closed vulnerability with that evidence [4].

<a id="sec-references"></a>

# Related Documents

- *Operational Resilience Plan*: tolerances, strategies and test results per service.
- *Threat Model: Backup and Recovery Path*: the residual risks behind R-11, T-01 and T-02.
- *Migration Plan: Data Centre Exit, Wave 1* (ERP and data centre exit case): what left the data centre, and the exit exercise behind R-12.
- *Decision record 0002*: the treatment of R-03.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 15.7: Operational Resilience for Important Business Services*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
2. DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 15.2: Enterprise Risk Management and Architecture*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.5: Responding to a Resilience Finding*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
