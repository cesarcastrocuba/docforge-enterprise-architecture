# Rationalizing the application and technology estate

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 11.7)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the stock visibility case:
about 220 stores (180 of its own and, from November 2024, 40 of Vantmoor Stores),
a web shop, an app, a call centre and a marketplace channel, about
380 technology staff *(handbook A.1, 20.6)*. Its third strategic goal is to cut
technology cost per order by 20% in three years *(handbook 7.6)*. Application run
cost is the largest part of technology cost, and the estate has grown one project at
a time: about 150 applications, about 1,900 technology product-version instances and
nine database products in 23 versions *(handbook 11.7, 13.7)*.

## 2. Business context and drivers

- **Cost per order must fall.** The board's target is 20% in three years; finance's
  first proposal was a uniform cut of 10% in every application's budget
  *(handbook 11.7)*.
- **Too many ways to do one thing.** Eleven capabilities are supported by three or
  more applications; four applications capture orders *(handbook 11.7)*.
- **Technology is ageing.** 19 applications run on technology that reaches end of
  support within three years, plus the ERP in four *(handbook 11.7)*; two database
  products are approaching end of support *(handbook 13.7)*.
- **Teams design to different rules.** Each project chose its own stack; there was
  no shared answer to "what should we use, and who says so?" *(handbook 6.6)*.
- **The data centre will close.** The owned primary data centre is to be exited
  within three years, so whatever stays must be able to move *(handbook 13.7, 14.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Applications | About 150, reconciled with the CMDB and attested by owners *(handbook 11.7)* |
| Redundancy | 11 capabilities with three or more applications; 9 applications with fewer than 20 active users *(handbook 11.7)* |
| Shadow IT | 63 SaaS subscriptions found outside the inventory; 17 critical end-user spreadsheets *(handbook 11.7)* |
| Databases | About 312 instances on 9 products in 23 versions; 41 instances on versions nearing end of support *(handbook 13.7)* |
| Standards | A catalogue of 186 entries, few of them verifiable; 14 automated later as guardrails *(handbook 6.6)* |
| Platforms | Developer, data, integration and store edge platforms built separately by four groups *(handbook 14.4)* |
| Hosting | Owned primary data centre, colocated secondary site, Azure as the primary cloud *(assumed provider)* |

## 4. The problem

The estate is expensive because it is fragmented, not because each application is
over-funded. A uniform cut would degrade the applications that support
differentiating capabilities as much as the ones that should go, would remove no
application, and the cost would return *(handbook 11.7)*.

The chief information officer's question: *which applications and technologies do
we keep, change or remove, in what order, and what rules stop the estate from
growing back?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Fewer applications | Applications in the portfolio | 150 | About 118 after three years *(handbook 11.7)* |
| Lower run cost | Application run cost | Year 0 | 9% lower after year 1 *(handbook 11.7)* |
| One way per capability | Capabilities with three or more applications | 11 | 4 or fewer *(assumed)* |
| Current technology | Database products / versions | 9 / 23 | 6 / 11 after 18 months *(handbook 13.7)* |
| Nothing unsupported | Instances on unsupported versions | 41 nearing end of support | None *(handbook 13.7)* |
| Designs on paved roads | New services started on a paved road | Not measured | 70% *(handbook 6.6)* |

## 6. Scope

**In scope:** the application portfolio assessment and its dispositions; the
target database catalogue; the enterprise principles; the internal platforms and
their paved roads; and the deck for the executive team.

**Out of scope:** the ERP replacement and the data centre exit, which have their own
programmes and a later case; the acquired retailer's applications, which are
assessed after Day 1 with the same method *(handbook 11.7)*.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief information officer (sponsor) | Cost per order; an estate the teams can run | Approves the plan and the database catalogue (A) |
| Finance director | Confirmed savings, not projected ones | Confirms each wave's run savings (A) |
| Executive team | Funding rules for eliminate applications | Approves the funding rules (A) |
| Application owners | Their application's future | Score and attest their applications (R) |
| Head of infrastructure | Database operations and licences | Owns the database estate (R) |
| Platform owners (four) | Platform boundaries and roadmaps | Build the paved roads (R) |
| Chief architect | Principles that decide real questions | Writes the principles and chairs the design authority (R) |
| Domain teams | Fewer, better tools; fast starts | Consulted on the paved roads (C) |

## 8. Requirements

**From the handbook:** score business and technical fit for all 150 applications with
calibration across domains and full cost allocation; turn scores into TIME
dispositions, adjusted for contract dates and strategic importance; find redundancy,
low use and technology risk; group changes into waves with a decommissioning owner
each; report portfolio health quarterly *(handbook 11.7)*. Choose a target database
catalogue with evaluation criteria; place everything else in hold with retirement
dates aligned to the applications using it *(handbook 13.7)*.

**Quality requirements for the paved roads, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Secure by default | Backup, encryption, identity and monitoring configured without a ticket |
| 2 | Fast to start | A new service runs in production in days, not weeks |
| 3 | Portable | Every road can be rebuilt on another provider from code; data in open formats |
| 4 | Cost-visible | Every resource tagged to an application and a team |

## 9. Constraints

- The ERP keeps its vendor's certified database until it is replaced *(handbook
  13.7)*.
- SaaS applications are out of scope of the database work *(handbook 13.7)*.
- Eliminate applications receive no new features, only safety and compliance
  fixes *(handbook 11.7)*.
- Every wave's run savings are confirmed by finance before they are reported
  *(handbook 11.7)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the plan most:

- The application assessment published here covers the 37 applications of the
  order-to-delivery estate; the rest of the 150 were assessed with the same method.
- The managed PostgreSQL service on Azure is the open-source relational standard.
- The paved road for web services runs on Azure Kubernetes Service behind API
  Management.

Open questions:

1. Does a tolerate application that loses its last user become eliminate
   automatically, or at the next portfolio review?
2. Who funds the migration of a hold database when the application using it has no
   change planned?
3. When does the time-series database leave trial?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Application portfolio assessment | Chief information officer, finance | Which applications to invest in, tolerate, migrate or eliminate, and in which wave |
| Technology evaluation | Chief information officer, head of infrastructure | Which relational database is the standard for new transactional workloads |
| Principles | Design authority, all teams | What every design is reviewed against |
| Reference architecture | Domain teams, platform owners | What a paved road provides, and on which building blocks |
| Technology standards catalogue | Design authority, all teams | Which technologies are active, in trial, deprecated or obsolete, and when each moves |
| Executive deck | Executive team | Approve the plan and its funding rules instead of a uniform cut |

## How the documents answer the brief

1. **Assess before cutting.** All 150 applications are scored on business value and
   technical fit, calibrated across domains, with full cost allocation. The TIME
   model gives 31 invest, 64 tolerate, 27 migrate and 28 eliminate *(handbook 11.7)*.
2. **Remove whole applications, in waves.** Redundancy, low use and technology risk
   become changes grouped in three waves aligned with the transition architectures,
   each with a case and a decommissioning owner *(handbook 11.7)*.
3. **Make the database estate a catalogue.** Two relational databases (one open
   source, one commercial for the ERP until its replacement), one document database
   and one cache, as managed services where possible; the rest in hold *(handbook
   13.7)*.
4. **Write principles that say no.** Ten principles, each with a reasonable
   opposite, derived with the executive team; an eleventh added for the
   acquisition *(handbook 6.2, 6.6)*.
5. **Make the right way the easy way.** Three paved roads, for a web service,
   event-driven integration and a data product, on the developer platform, so that
   standards come by default *(handbook 6.6, 14.4)*.

## Trade-offs accepted

- Rationalization is slower than a uniform cut and needs owners' time; it is the only
  option that removes applications, so the savings stay *(handbook 11.7)*.
- A single replacement programme for all order applications was rejected as too
  risky alongside the ERP replacement *(handbook 11.7)*.
- One relational database for everything was rejected: document and cache workloads
  would have been forced into an unsuitable product *(handbook 13.7)*.
- Managed services on one primary provider deepen dependence on it; each paved road
  is kept rebuildable from code, and the exit plans are tested *(handbook 14.3)*.

## What happened

- **A file nobody knew about.** When the old promotions tool was switched off as the
  pilot of wave 1, in September 2024 *(date assumed)*, a
  weekly price file to the marketplace connector stopped and marketplace prices were
  not updated for a week. File transfers were added to interface harvesting
  *(handbook 11.7)*.
- **A collation change.** One migration to the managed relational service changed
  the default collation, and product searches in a store application returned items
  in a different order. The migration checklist gained collation and character-set
  checks *(handbook 13.7)*.
- **A principle nobody used.** In the first year's 41 logged decisions one original
  principle was never cited and was merged into another *(handbook 6.2)*. "Retire
  before you add", approved in October 2024 as the plan's third funding rule, took its place
  *(assumed)*.
- **The outcome.** Fourteen applications were decommissioned in the first year and
  application run cost fell by 9%; 131 applications remained after two years, on the
  way to about 118. After 18 months the database estate used six products in 11
  versions, with no instance unsupported and database incidents down by about 40%;
  70% of new services started on a paved road *(handbook 6.6, 11.7, 13.7, 21.6)*.

## Principles the design is reviewed against

The eleven enterprise principles are the subject of one of this case's documents.
Four decide most questions: buy for parity, build for differentiation; one system of
record per business object; consumers depend on published products; and paved roads
by default *(handbook 6.2)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Containers | The web service paved road: what a team gets from the four platforms | Reference architecture |
| Deployment | The paved road on Azure, with Kubernetes and Azure icons | Reference architecture |
| Layered view | Order capture from capabilities through applications to platforms (ArchiMate) | Application portfolio |
| Units | Applications the plan removes, by year | Executive deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Transactional database | Managed PostgreSQL service on Azure for new workloads; the ERP's commercial database until the ERP goes | Technology evaluation |
| Document and cache | One managed document database and one managed cache | Technology evaluation |
| Runtime | Azure Kubernetes Service, through the developer platform | Reference architecture |
| APIs | Azure API Management, through the integration platform | Reference architecture |
| Secrets and identity | Key Vault and workload identity | Reference architecture |
| Observability | Azure Monitor with OpenTelemetry | Reference architecture |

## Provenance

Derived from Sections 6.2, 6.6, 11.7, 13.7, 14.4 and 21.6 of the *Enterprise Architecture
Handbook* by Franz César Castro Cuba, release v1.11.0, under CC BY-SA 4.0. Quillmere
Retail Group, its people and every figure marked *(assumed)* are fictitious and
listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise AI governance cases*: [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html)
- *Enterprise AI governance cases*: [From 31 proposals to 12 funded uses](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/portfolio-funding/index.html)
- *Data architecture cases*: [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html)
- *Enterprise cloud strategy cases*: [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html)

## Documents

- [Application Portfolio Assessment: Order-to-Delivery Estate](app-portfolio/draft.md)
- [Remove applications, not budgets](deck/draft.md)
- [Enterprise Architecture Principles: Quillmere Retail Group](principles/draft.md)
- [Reference Architecture: Web Service Paved Road](reference-arch/draft.md)
- [Technology Evaluation: Relational Database Standard](tech-eval/draft.md)
- [Technology Standards: Quillmere Retail Group](tech-standards/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/chapters/ch11-application-portfolio-management.html), section 11.7.
