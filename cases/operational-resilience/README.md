# Keeping important business services within tolerance

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 15.7)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the stock visibility case:
about 220 stores (180 of its own and, from November 2024, 40 of Vantmoor Stores),
a web shop, an app, a call centre and a marketplace channel, about
380 technology staff *(handbook A.1, 20.6)*. It is an important entity under NIS2, as
the provider of an online marketplace (Annex II, point 6). The national NIS2 measures
apply to it from 1 January 2026 *(assumed)*, within two years of the start of its
strategy *(handbook 1.6)*. NIS2 Article 21 asks for business continuity and disaster
recovery. For those duties the board sets an impact tolerance per important business
service; a tolerance is the board's own choice, not a legal term. The method has five
steps: identify important business services, set impact tolerances, map dependencies,
test against severe but plausible scenarios and remediate vulnerabilities *(handbook
15.7)*. The board borrowed it from rules for financial firms, such as the UK Financial
Conduct Authority's
[PS21/3](https://www.fca.org.uk/publications/policy-statements/ps21-3-building-operational-resilience);
the EU's Digital Operational Resilience Act also covers only financial entities and does
not apply to a retailer.

The chief architect, the chief information security officer and the head of risk
lead the work jointly *(handbook 15.7)*. It covers Vantmoor Stores, acquired on
1 November 2024, from Day 1 *(handbook 16.7)*.

## 2. Business context and drivers

- **A legal deadline.** The national NIS2 measures apply from 1 January 2026; the
  board must be able to show evidence, not intentions *(handbook 15.7; date assumed)*.
- **Resilience planned per system adds up to nothing.** Each application had a
  disaster recovery plan, but none covered suppliers or manual workarounds
  *(handbook 15.7)*.
- **The estate is concentrated.** Seven of the 23 important-service applications run
  in one data centre *(handbook 1.2)*.
- **Ransomware disables everything at once.** Traditional disaster recovery does not
  cover an attack designed to destroy data and backups *(handbook 15.6)*.
- **No dedicated budget in year one.** The work must use the existing roadmaps
  *(handbook 15.7)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Repository | 150 applications, their interfaces and the hosting portfolio *(handbook 15.7)* |
| Recovery | One disaster recovery plan per application; no service view *(handbook 15.7)* |
| Hosting | Owned primary data centre with a colocated secondary site; Azure as the primary cloud *(handbook 13.7, 14.6; provider assumed)* |
| Payments | One payment provider for stores and online *(handbook 15.7)* |
| Identity | Store systems and backup administration in the same directory *(handbook A.5)* |
| Risks | 61 technology risks linked to repository elements *(handbook 15.7)* |
| Controls | Common control framework of 142 controls, 61% with automated evidence *(handbook 15.7)* |

## 4. The problem

The board knows how each system recovers but not whether a customer can still order,
pay or collect when something severe happens. The chief risk officer's question:
*which services must not fail, how much disruption can each tolerate, and can we
prove we stay within it?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Services named | Important business services with a tolerance agreed by the board | 0 | 6 *(handbook 15.7)* |
| Dependencies known | Services mapped to applications, infrastructure, locations and suppliers | None | All 6: 23 applications, 17 suppliers *(handbook 15.7)* |
| Scenarios tested | Severe but plausible scenarios exercised | 0 | 12 *(handbook 15.7)* |
| Vulnerabilities fixed | Vulnerabilities remediated | 9 found | 7 in 18 months *(handbook 15.7)* |
| Within tolerance | Online ordering recovered in a test | Not tested | Within 4 hours *(handbook 15.7)* |

## 6. Scope

**In scope:** the six important business services of both businesses, their
dependencies, scenarios, tests and remediation; the continuity plan, the threat
model of the recovery path, the decision on recovery administration, the risk
register and the board deck.

**Out of scope:** the data centre exit and the ERP replacement themselves, which have
their own case; resilience of services that are not important business services.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Board | Compliance; harm to customers | Approves services, tolerances and the cyber risk tolerance (A) |
| Chief risk officer | Evidence for the board and the NIS2 authority | Owns the self-assessment (A) |
| Chief information security officer | Cyber resilience | Co-leads; owns the threat model (R) |
| Chief architect | Mapping and remediation in the roadmap | Co-leads; chairs the design authority (R) |
| Business owners of the six services | Their service's tolerance | Set tolerances from customer harm (R) |
| Head of infrastructure | Recovery capability | Owns the continuity plan's technical tests (R) |
| Store operations | Selling when systems fail | Run offline procedures (C) |
| Suppliers (17 mapped) | Their part of each service | Consulted on scenarios (C) |

## 8. Requirements

**From the handbook:** a list of important business services agreed by the board,
each with an impact tolerance from customer harm; dependency mapping from each
service to processes, applications, interfaces, infrastructure, locations and
suppliers, generated from the repository; a scenario library covering technology,
cyber, supplier, people and facility disruptions; tabletop exercises and technical
tests, including failover and restoration from backups; results recorded against
tolerances; remediation placed on the roadmap; backups and recovery designed for
destructive cyber attacks *(handbook 15.6, 15.7)*.

**Qualities of the recovery design, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Recoverable after a destructive attack | Backups that a compromised production identity cannot delete or change |
| 2 | Within tolerance | Every important service recovers within its impact tolerance in a test |
| 3 | Proportionate | Resilience tiers set by service tolerance, not one tier for every application |
| 4 | Evidenced | Every test result kept as evidence for the self-assessment |

## 9. Constraints

- No dedicated budget in year one beyond existing roadmaps *(handbook 15.7)*.
- The data centre exit and the ERP replacement are planned and cannot be brought
  forward for resilience alone *(handbook 15.7)*.
- A remediation of a regulatory vulnerability is mandatory, outside the portfolio
  ranking *(handbook A.5)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the plan most:

- The national NIS2 measures apply from 1 January 2026.
- The tolerances of click and collect, refunds, replenishment and supplier payment are
  8, 24, 24 and 72 hours.
- The immutable backup vault keeps a retention lock of 35 days.

Open questions:

1. Does a cloud region outage count as one scenario or one per provider region?
2. Who pays for a second distribution site for online orders, supply chain or
   commerce?
3. How often does the board want the self-assessment, yearly or after every
   significant change?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Continuity plan for the important services | Chief risk officer, head of infrastructure | Strategy, objectives and tests per service |
| Threat model of the recovery path | Chief information security officer | Which threats to backups and recovery must be treated |
| Decision record on recovery administration | Design authority | Where backup administration lives |
| Technology risk register | Chief risk officer, design authority | Which risks exceed tolerance and how they are treated |
| Board deck | Board | Accept the self-assessment, the open items with their dates, and two risks retained by name |

## How the documents answer the brief

1. **Start from customer harm.** Six important business services, with tolerances
   set from harm: four hours for online ordering, two hours for store sales with
   offline point-of-sale *(handbook 15.7)*.
2. **Map from the repository.** The layered resilience view traces each service
   through 23 applications, interfaces, infrastructure, locations and 17 suppliers
   *(handbook 15.7)*.
3. **Test what could really happen.** Twelve scenarios, including the loss of the
   primary data centre, a cloud region outage, ransomware on store systems, failure
   of the payment provider and loss of the main distribution centre *(handbook
   15.7)*.
4. **Turn findings into decisions.** Each vulnerability becomes a risk linked to the
   repository, a decision, a standard and an investment *(handbook A.5)*.
5. **Tier by tolerance.** Resilience tiers follow each service's tolerance; not
   every application becomes multi-region *(handbook 15.7)*.

## Trade-offs accepted

- Treating each application's disaster recovery plan as sufficient was rejected: the
  plans did not cover suppliers or manual workarounds *(handbook 15.7)*.
- A multi-region redesign of all 23 applications was rejected as disproportionate
  *(handbook 15.7)*.
- A separate recovery identity domain adds a second set of credentials and an
  operational burden; it is the price of backups a compromised directory cannot
  reach *(handbook A.5)*.

## What happened

- **The backups were reachable.** The ransomware tabletop found that backup
  administration used the same directory as store systems, so an attacker who
  compromised the directory could delete the backups. The finding exceeded the
  board's cyber risk tolerance *(handbook A.5)*.
- **One finding, four changes.** The design authority moved backup administration to
  a separate identity domain with immutable storage; the change became a standard,
  "recovery administration is isolated from production identity"; it was funded as a
  mandatory item; and the standard joined the architecture and security checklist
  and the landing zone policies *(handbook A.5)*.
- **A dependency the tests missed.** The review of the risk register in January 2026
  found that click and collect, with a tolerance of 8 hours, also needs the store
  systems, whose recovery objective is 12 hours. The failover test had covered only its
  order services. The same comparison found the legacy ERP: it stays in the data centre
  until 2028, and online ordering takes its distribution centre stock from it. The board
  was told of both in February *(assumed)*.
- **The tolerance in a destructive scenario.** In September 2026 click and collect
  joined the recovery vault. The chief digital officer then accepted a maximum
  tolerable period of 24 hours for a destructive attack, because a clean-room restore
  cannot meet 8 hours. The 8-hour tolerance still holds for every other scenario, as
  the detection and response cases record *(assumed)*.
- **The outcome.** The change was in place before the technical restore test, which
  succeeded within tolerance. Within eighteen months seven of the nine
  vulnerabilities were remediated, mainly through the first data centre exit wave
  and a second payment provider, and a repeated test of online ordering recovered
  within four hours *(handbook 15.7, A.5)*.

## Principles the design is reviewed against

Resilience by service tolerance, not by system, is the principle behind the tiers;
the enterprise principle on resilience prevails over cost for important business
services, as the principles of the portfolio rationalization case record *(handbook
6.2)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Deployment | The recovery path today and with the separate recovery domain, from one infrastructure model | Continuity plan |
| Sequence | Restoring store systems from the isolated vault | Continuity plan |
| Data flow | Backup and recovery path with its trust boundaries | Threat model |
| Layered view | Online ordering from the customer through applications to regions and providers (ArchiMate) | Continuity plan |
| Units | Vulnerabilities remediated, by half-year | Board deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Backup storage | Immutable vault with a time-based retention lock | Decision record |
| Recovery identity | Separate identity domain, phishing-resistant sign-in, privileged access workstations | Decision record |
| Payments | Second payment provider for stores and online | Risk register |
| Order services | Warm standby on the primary cloud after the first data centre exit wave | Continuity plan |
| Store sales | Offline point-of-sale for 2 hours within offline card limits; the payment segment during a longer restore | Continuity plan |
| Legacy ERP until 2028 | Standby copy at the colocated secondary site; a warehouse feed for stock from May 2026 | Continuity plan |

## Provenance

Derived from Appendix A.5 and Sections 15.2, 15.5, 15.6, 15.7, 17.2 and 18.4 of the
*Enterprise Architecture Handbook* by Franz César Castro Cuba, release v1.11.0, under
CC BY-SA 4.0. Quillmere Retail Group, its people and every figure marked *(assumed)*
are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html)
- *Solutions architecture cases*: [Multi-region SaaS resilience](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/multi-region-saas/index.html)
- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Detection and incident response cases*: [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html)
- *Detection and incident response cases*: [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Cloud and network architecture cases*: [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html)

## Documents

- [Isolate recovery administration from production identity](adr/0002-isolate-recovery-administration/draft.md)
- [Operational Resilience Plan: Important Business Services](bcdr/draft.md)
- [Three services passed; four open items, three outside tolerance](deck/draft.md)
- [Risk Register: Important Business Services](risk-register/draft.md)
- [Threat Model: Backup and Recovery Path](threat-model/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/appendices/appendix-a-worked-cases.html), section A.5.
