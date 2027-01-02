# Retiring the ERP and leaving the data centre

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 19.6)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the stock visibility case:
about 220 stores (180 of its own and, from November 2024, 40 of Vantmoor Stores),
a web shop, an app, a call centre and a marketplace channel, about
380 technology staff *(handbook A.1, 20.6)*. Its legacy ERP reaches end of support
within four years. It has 96 interfaces, keeps the owned primary data centre open,
and about 35% of its total cost sits outside the IT budget *(handbook 19.6)*. The
data centre strategy sets an exit from the primary data centre within three years
*(handbook 14.6)*.

The two programmes depend on each other: the data centre cannot close while the ERP
runs in it, and the ERP's retirement is what lets the final wave complete *(handbook
19.6)*.

## 2. Business context and drivers

- **End of support.** Extended support costs rise each year *(handbook 19.6)*.
- **The ERP's real cost is hidden.** Manual reconciliation in finance, workarounds in
  stores and spreadsheets for stock corrections cost as much as a third of the total
  *(handbook 17.4)*.
- **Order and stock differentiate; finance does not.** Order and stock are
  differentiating capabilities; finance and procurement are parity *(handbook 19.6)*.
- **Resilience.** Seven of the 23 important-service applications run only in the
  primary data centre *(handbook 14.6)*.
- **Peak and year-end.** No cutover in peak trading or at financial year-end
  *(handbook 19.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| ERP | Order, stock, finance, procurement and merchandise planning in one product, 96 interfaces *(handbook 19.6)* |
| ERP cost | About EUR 21.4 million a year, 35% of it outside the IT budget *(handbook 17.4; amount assumed)* |
| Interfaces | API products for orders and stock already exist from the stock visibility case *(handbook 12.3)* |
| Hosting | Owned primary data centre, colocated secondary site, Azure as primary cloud; 35% of workloads in the cloud *(handbook 14.6; provider assumed)* |
| Important services | 7 of 23 applications only in the primary data centre *(handbook 14.6)* |
| Finance | Month-end close in eight working days *(handbook 19.6)* |
| Order management | One system on virtual machines in the data centre, extended by the stock visibility programme with sourcing across stores; it writes every order to the ERP *(assumed)* |
| History | A failed ERP upgrade six years earlier, which the finance team remembers *(handbook 19.6)* |

## 4. The problem

Replacing the ERP in one go would put differentiating functions in a product
configured for parity and concentrate all risk in one cutover; keeping it would keep
the data centre open and the cost rising *(handbook 19.6)*. The finance
director's question: *how do we retire the ERP within its end of support, without a
failed cutover, and leave the data centre as we go?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| ERP switched off | Month of switch-off | — | Within end of support: month 34 *(handbook 19.6)* |
| Decoupled first | Direct interfaces to the ERP | 96 | 11 before any slice migrates, 0 at switch-off *(handbook 19.6)* |
| Less to migrate | Custom reports | All | About 40% retired after usage analysis *(handbook 19.6)* |
| Faster close | Month-end close | 8 working days | 5 *(handbook 19.6)* |
| Out of the data centre | Workloads in the cloud | 35% | 48% after wave 1, 75% in three years *(handbook 14.6)* |
| Resilient services | Important-service applications only in the data centre | 7 | 0 after wave 1 *(handbook 14.6)* |

## 6. Scope

**In scope:** the decomposition of the ERP into slices and their dispositions; the
architecture of the order and stock slice; wave 1 of the data centre exit; the total
cost of ownership of the options; the architecture contract with the integration
partner for the finance slice; the executive deck.

**Out of scope:** the selection of the SaaS products for finance and merchandise
planning; the later data centre waves in detail.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Finance director (sponsor) | A safe finance cutover; the business case | Approves each slice cutover (A) |
| Chief architect | Modernization architecture | Responsible for the architecture; chairs the programme design authority (R) |
| Enterprise architecture board | Escalated decisions | Decided three of the 23 programme decisions (A) |
| Head of cloud platform | Landing zone and wave 1 | Delivers the migration waves (R) |
| Finance teams | The new close process | Co-design it; champions in each team (C) |
| Commerce and supply chain domains | Order and stock | Build and run the slice 1 services (R) |
| Integration partner | Finance and procurement implementation | Bound by the architecture contract (R) |
| Risk function | Resilience evidence | Witnesses failover tests (C) |

## 8. Requirements

**From the handbook:** decompose the ERP into slices by capability and give each a
disposition; move consumers behind stable APIs before migrating any slice; sequence
the slices by readiness and the business calendar; migrate only the data each new
system needs, archive the rest read-only; rehearse each migration at least three
times with a reconciliation signed by the business data owner; for the data centre,
let each application's disposition set the approach, design resilience by tier, test
failover before go-live, set exit plans for critical services, forecast cost with
unit measures and buy commitments only after three months of stable use *(handbook
14.6, 19.6)*.

## 9. Constraints

- No cutover in peak trading or at financial year-end *(handbook 19.6)*.
- Finance cuts over at the start of a financial quarter, after two parallel month-end
  closes *(handbook 19.6)*.
- Peak season, when no major change is allowed, is seven months after wave 1 starts
  *(handbook 14.6)*.
- The ERP stays until its last slice is migrated *(handbook 14.6)*.
- The acquired retailer's ledger moves onto this ERP on 1 September 2026, and its last
  stores change tills from 7 September. The order and stock slice cuts over after both,
  on 26 and 27 September *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the plan most:

- The ERP programme starts in July 2025 and the vendor's end of support is June 2028.
  The three years for leaving the data centre are counted from July 2025, when the
  ERP programme started, because the ERP decides when the final wave can finish: it
  ends by 30 June 2028.
- The order and stock services run on Azure Kubernetes Service with managed
  PostgreSQL. Their exit plan names a European provider as the exit target; the
  migration plan draws it with AWS services only as an illustration.
- The ERP's total cost is about EUR 21.4 million a year.

Open questions:

1. Does merchandise planning keep its seasonal plans in the SaaS product or in the
   data platform?
2. Who owns the read-only archive after switch-off: finance or technology?
3. When are commitments for the final data centre wave bought?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Software architecture document for the order and stock slice | Domain teams, design authority | How order and stock are built to replace the ERP's functions |
| Decision records 0003 and 0004 | Enterprise architecture board | Build or buy per slice; retiring unused reports |
| Migration plan for wave 1 of the data centre exit | Head of cloud platform, risk | Strategy per application, resilience and exit |
| Total cost of ownership | Finance director | Retain, replace in one go, or retire in slices |
| Architecture contract | Integration partner, design authority | What the partner commits to for the finance slice |
| Gap analysis of the three slices | Design authority, programme board | Which ERP functions each slice replaces, keeps or retires |
| Business case for the ERP retirement | Finance director, investment committee | Fund the three slices over the alternatives |
| Executive deck | Executive team | Approve the slices and their order |

## How the documents answer the brief

1. **Slice the ERP by capability.** Order and stock (build), finance and procurement
   (SaaS ERP), merchandise planning (SaaS) *(handbook 19.6)*. The built slice also takes
   over the finance postings of store sales *(assumed)*.
2. **Decouple before migrating.** Orders, Stock Availability and finance APIs in front of the ERP take direct interfaces from 96 to 11 *(handbook 19.6)*. The
   Orders and Stock Availability APIs already exist; the finance APIs are new.
3. **Start where the APIs exist.** Order and stock first, merchandise planning next,
   finance last after two parallel closes *(handbook 19.6)*.
4. **Move the riskiest applications out of the data centre first.** Wave 1 takes the
   seven important-service applications: two replatformed, three rehosted, one
   replaced by SaaS and one retired *(handbook 14.6)*.
5. **Count the whole cost.** The TCO includes the 35% outside the IT budget and the
   data centre the ERP keeps open *(handbook 17.4)*.

## Trade-offs accepted

- A single full-scope ERP replacement was rejected: it would put differentiating
  order and stock in a product configured for parity and concentrate risk in one
  cutover *(handbook 19.6)*.
- Retaining the ERP on extended support was rejected: it keeps the data centre open
  and its cost rises each year *(handbook 19.6)*.
- Moving the whole data centre in one wave was rejected: it would have moved a
  duplicate tool and missed the resilience redesign *(handbook 14.6)*.

## What happened

- **A latency surprise.** During the cutover of the store replenishment service, an
  ERP interface that had not been encapsulated added latency that made nightly
  calculations overrun by three hours; the extract moved to stock events and the
  remaining interface was encapsulated *(handbook 14.6)*.
- **Slice 1 on its date.** The acquired retailer's ledger and last stores moved in time,
  so order and stock cut over on 26 and 27 September 2026 and went through that year's
  peak before the finance build was released. The January fallback was not used
  *(assumed)*. The cutover fell in the heightened monitoring after the ransomware
  incident of 18 September (INC-2026-039). It went ahead once the crisis team confirmed
  that it did not depend on the encrypted northern cluster *(detection and response
  cases)*.
- **A tax location.** Finance was planned to cut over on 1 April 2028 *(assumed)*. The first parallel close found that click-and-collect tax
  postings differed: the old ERP derived the tax location from the store, the new
  mapping from the customer's address. The cutover moved one month, to 1 May, so April was
  still closed in the old ERP *(handbook 19.6; dates assumed)*. The month came out of
  the two planned between the cutover and the switch-off.
- **The outcome.** Wave 1 moved its six important-service applications and retired one
  before peak, and cloud workloads rose from 35% to 48%. A second wave moved 31 more applications from
  April to October 2026 *(assumed)*. The ERP was switched off in month 34, within
  end of support; the data centre exit completed on schedule and month-end close fell
  from eight to five working days *(handbook 14.6, 19.6)*.

## Principles the design is reviewed against

Buy for parity, build for differentiation; consumers depend on published products;
and one system of record per business object *(handbook 6.2)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Context, containers, components | The order and stock platform and the order orchestration service | Software architecture document |
| Sequence | An online order promised, routed and posted to finance | Software architecture document |
| Deployment | The platform on the primary cloud | Software architecture document |
| Deployment | Wave 1 from the data centre to the cloud, from one infrastructure model | Migration plan |
| Deployment | The exit target for the order services, illustrated with AWS icons | Migration plan |
| Units | Direct ERP interfaces over the programme | Executive deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Order and stock | Built: order orchestration and the stock data product | Decision record 0003 |
| Finance and procurement | SaaS ERP, implemented by a partner | Decision record 0003, architecture contract |
| Merchandise planning | SaaS planning product | Decision record 0003 |
| Runtime | Azure Kubernetes Service and managed PostgreSQL; a European provider as the exit target | Software architecture document, migration plan |
| Integration | API products and the event backbone | Software architecture document |
| Archive | Read-only store for legal retention | Migration plan |

## Provenance

Derived from Sections 12.3, 13.5, 14.3, 14.6, 17.4, 18.3, 19.2 and 19.6 of the
*Enterprise Architecture Handbook* by Franz César Castro Cuba, release v1.11.0, under
CC BY-SA 4.0. Quillmere Retail Group, its people and every figure marked *(assumed)*
are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Cloud-to-cloud migration of a claims service](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/cloud-migration/index.html)
- *Solutions architecture cases*: [Legacy ERP integration through an integration platform](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/erp-integration/index.html)
- *Security architecture cases*: [Security guardrails for the second cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Data governance cases*: [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)
- *Data engineering cases*: [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html)
- *Enterprise cloud strategy cases*: [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html)
- *Enterprise cloud strategy cases*: [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html)
- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
- *Cloud and network architecture cases*: [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html)

## Documents

- [Architecture Contract: Finance and Procurement Slice](arch-contract/draft.md)
- [Business Case: Retiring the Legacy ERP](business-case/draft.md)
- [Retire the ERP in three slices](deck/draft.md)
- [Gap Analysis: Retiring the Legacy ERP](gap-analysis/draft.md)
- [Migration Plan: Data Centre Exit, Wave 1](migration-plan/draft.md)
- [Build order and stock, buy finance and merchandise planning](sad/adr/0003-build-order-and-stock-buy-finance/draft.md)
- [Retire custom ERP reports opened by fewer than five people a year](sad/adr/0004-retire-unused-custom-reports/draft.md)
- [Order and Stock Platform Architecture Document](sad/draft.md)
- [Total Cost of Ownership: Legacy ERP Options](tco/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/chapters/ch19-enterprise-transformation-and-modernization.html), section 19.6.
