# Integrating an acquired retailer

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 16.7)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the stock visibility case:
about 180 stores, a web shop, an app, a call centre and a marketplace channel, about
380 technology staff *(handbook A.1, 20.6)*. In its three-year strategy it bought
Vantmoor Stores, a regional competitor with about 40 stores, a webshop and a small
wholesale unit *(handbook 19.3; size assumed)*. The deal was signed on 1 July 2024
and completed on 1 November 2024, which is Day 1 *(assumed)*.

The board asked for a plan that combines the two businesses within two years while
both keep trading through two peak seasons *(handbook 16.7)*. The integration budget
was fixed at the time of the deal, with synergy targets agreed with the board
*(handbook 16.7)*.

## 2. Business context and drivers

- **Synergies depend on shared commerce and supply chain.** Keeping Vantmoor on its
  own stack under a holding structure would save almost nothing *(handbook 16.7)*.
- **Vantmoor's technology is ageing.** Due diligence found an ERP out of vendor
  support and a webshop on an end-of-life platform *(handbook A.4)*.
- **Not everything of Vantmoor's is worse.** Its supplier collaboration portal is
  better than Quillmere's own *(handbook A.4)*.
- **Resilience duties apply from Day 1.** NIS2 continuity duties (Article 21), for
  which the board set an impact tolerance per important business service, cover both
  businesses from the date of the acquisition *(handbook 16.7)*.
- **Peak is untouchable.** Nothing customer-facing changes between mid-November and
  early January *(handbook 16.7; dates assumed)*.

## 3. Current state

| Area | Quillmere | Vantmoor |
| --- | --- | --- |
| Stores | About 180 *(handbook A.1)* | 40 *(assumed)* |
| Applications | About 150 *(handbook 11.7)* | 46 *(assumed)* |
| Commerce | Checkout on Azure, order orchestration, PIM | Webshop on an end-of-life platform, run by its platform partner on Google Cloud *(handbook A.4; hosting assumed)* |
| Cloud | Azure landing zone | Azure, in its own landing zone *(handbook 6.6)* |
| ERP | Legacy ERP in the owned data centre | ERP out of vendor support in a colocation hall *(handbook A.4; hosting assumed)* |
| Product data | One PIM | About 38,000 items in the ERP and spreadsheets, about 11,000 of them duplicates of Quillmere items *(handbook 16.7)* |
| Identity | One workforce directory | Its own directory forest *(assumed)* |
| Documentation | Architecture repository | 412 legacy documents of mixed age *(handbook A.4)* |

## 4. The problem

Two retailers must become one without a peak season lost, a customer's data shown to
another customer, or a store unable to sell. Almost every integration step needs a
single directory and a common chart of accounts first, and the commerce migration
cannot start until the product data is clean *(handbook 16.7)*.

The chief operating officer's question: *in what order do we combine the two
businesses, what is stable at each step, and how do we know a step is done?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Integrate in two years | Tranches complete | 0 of 3 | 3 of 3 in 24 months *(handbook 16.7)* |
| One commerce platform | Webshops | 2 | 1 *(handbook 16.7)* |
| One ERP estate | ERPs | 2 | 1, the acquired ERP retired *(handbook A.4)* |
| Little temporary architecture | Temporary bridges | Peak 9 | 1 at the end *(handbook 16.7)* |
| Exceptions closed | Acquisition exceptions | 41 raised | All closed or re-dated with owners *(handbook 6.6)* |
| Synergies | Run-rate synergies | None | EUR 15 million a year from month 24 *(assumed)* |

## 6. Scope

**In scope:** the 46 Vantmoor applications and their hosting, its 40 stores, its
customers, products and suppliers, and every Quillmere change needed to absorb them;
the Statement of Architecture Work, the operating model, the gap analysis, the roadmap,
the migration plan and the executive deck.

**Out of scope:** the carve-out of the wholesale unit a year later; the replacement
of Quillmere's own ERP and the exit of its data centre, which have their own case. The two programmes share one calendar for September 2026.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief operating officer (senior responsible owner) | Synergies on time; trading uninterrupted | Approves the plan and each tranche end (A) |
| Integration programme director | A plan that can be delivered | Runs the programme; owns the tranches (R) |
| Chief architect | A target that follows the strategy | Leads the architecture work; chairs the integration design authority (R) |
| Finance director | Consolidated reporting; the deal's budget | Approves finance consolidation (A) |
| Chief risk officer | Resilience from Day 1 | Accepts the acquired services on the resilience map (A) |
| Vantmoor managing director | Stores and staff through the change | Consulted on every store wave (C) |
| Domain architects and councils | Their domain's target | Write the gap matrices (R) |
| Store managers (both businesses) | A store that can sell on every day | Informed of each wave (I) |

## 8. Requirements

**From the handbook:** due diligence on applications, licences, security posture and
dependence on the seller's services; minimum, well-tested Day 1 changes; a target
per capability that says adopt, keep or introduce; gap matrices per layer
consolidated with owners; work packages that include decommissioning and data
migration; one dependency map; transition architectures that are stable, operable
and valuable on their own and that match the programme's tranches; temporary
architecture recorded with owners and removal dates; every migration with a strategy,
system-of-record rules, rehearsed rollback and a decommissioning plan *(handbook
16.7, 19.3)*.

**Qualities each tranche end must show, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Trading continuity | Both businesses take and fulfil orders on every trading day |
| 2 | Privacy | No customer sees another customer's data, at any step |
| 3 | Reversibility | Every cutover has a rehearsed rollback until the old system is switched off |
| 4 | Resilience | Every important business service of the acquired business stays within its impact tolerance |

## 9. Constraints

- The integration budget is fixed: EUR 34 million over 24 months, split by tranche in
  the roadmap *(assumed)*.
- No customer-facing change in the peak freeze, from mid-November to early January
  *(handbook 16.7; dates assumed)*.
- Store migrations go in waves of 8, none in the peak freeze *(handbook 16.7)*.
- Vantmoor's supplier portal stays *(handbook A.4)*.
- Quillmere's ERP stays in use until its own replacement ends. The acquired ERP's ledger
  and purchasing move onto it; its orders and stock go to the group's order and stock
  services, which leave that ERP in September 2026 *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the plan most:

- Vantmoor's webshop is run by its platform partner on Google Kubernetes Engine and
  Cloud SQL, and its platform version left vendor support in 2024.
- The integration calendar starts on Day 1, 1 November 2024, and ends in October 2026.
- Customer accounts are matched first on the email address, then on name and postcode.

Open questions:

1. Does Vantmoor's brand survive on the shared checkout, or do its customers move to
   Quillmere's brand?
2. Who owns the supplier portal after integration: supply chain or procurement?
3. When the wholesale unit is sold, which services does Quillmere provide under a
   transition service agreement?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Statement of Architecture Work | Senior responsible owner, programme board | What the architecture work covers, who does it and how it is accepted |
| Architecture roadmap | Executive team, programme board | The order of the 19 work packages and what each tranche delivers |
| Migration plan | Programme board, domain teams | The strategy per workload, the waves, the cutovers and the rollbacks |
| Gap analysis | Programme board, domain architects | Which gaps between the two estates close in which work package |
| Operating model | Executive team, Vantmoor leadership | How far Vantmoor moves from diversification to coordination |
| Executive deck | Board | Approve the integration plan and its first tranche |

## How the documents answer the brief

1. **Change little on Day 1.** Network connectivity with security controls, identity
   federation, consolidated financial reporting and the acquired important services on
   the resilience map, and nothing else *(handbook A.4)*.
2. **Choose per capability.** Most capabilities adopt Quillmere's solution; the
   supplier portal is kept because it is better *(handbook 16.7)*. This is a
   best-of-breed strategy: absorb commerce, finance and stores; keep the portal
   *(handbook A.4)*.
3. **Plan from gaps.** 74 consolidated gaps become 19 work packages; identity and
   finance are on the critical path, then product data, then commerce *(handbook
   16.7)*.
4. **Make each tranche a stable place to stop.** Three transition architectures,
   mapped one-to-one to programme tranches: stable Day 1, shared commerce,
   consolidated operations *(handbook 16.7)*.
5. **Count the temporary architecture.** Every bridge has an owner and a removal date;
   nine at the peak, one at the end *(handbook 16.7)*.

## Trade-offs accepted

- A holding structure was rejected: synergies depend on shared commerce and supply
  chain *(handbook 16.7)*.
- A big-bang weekend migration was rejected: it would have met a peak season and
  offered no rollback for product data *(handbook 16.7)*.
- A new combined target built from scratch was rejected: it would have delayed
  integration by a year *(handbook 16.7)*.
- Keeping the supplier portal leaves one bridge to Quillmere's ERP until that ERP is
  replaced; it is recorded with an owner and a removal date *(handbook 16.7)*.

## What happened

- **Shared email addresses.** The first rehearsal of the customer account migration
  found that 11% of Vantmoor's accounts shared an email address with a Quillmere
  account. Merging them automatically would have shown one customer's order history
  to another. The cutover moved four weeks, to 3 November 2025 *(date assumed)*, a matching and consent process was added
  and the rollback was re-tested before the second rehearsal succeeded *(handbook
  16.7)*.
- **The outcome.** All three tranches finished in 24 months, tranche 2 four weeks
  late: the webshop was switched off on 30 January 2026, and the tranche was accepted
  on 27 February, when the partner's infrastructure had been removed *(dates
  assumed)*. The acquired webshop and ERP were switched off, 37 of the 41 acquisition
  exceptions were closed and the other four re-dated with owners, and the bridges
  fell from nine to one *(handbook A.4)*.
- **The documents.** Of Vantmoor's 412 legacy documents, 96 became model elements in
  the repository, 140 were attached as references and 176 were archived *(handbook
  3.7)*.
- **A year later.** The wholesale unit was sold under a nine-month transition service
  agreement covering order processing and finance *(handbook 19.3)*.

## Principles the design is reviewed against

The integration is reviewed against Quillmere's enterprise principles, harmonized
with Vantmoor's before tranche 1 started. One idea from Vantmoor's set, local
assortment decisions, became a principle of the combined group; conflicting Vantmoor
technologies were contained, each with a retirement date tied to a tranche, and 41
exceptions were opened for Vantmoor systems *(handbook 6.6)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Swimlane | Customer account migration with matching and consent | Roadmap |
| Deployment | The two estates today, in transition and in the target, from one infrastructure model in the outline style | Migration plan |
| Deployment | Vantmoor's webshop on Google Cloud, with Google Cloud icons | Migration plan |
| Units | Temporary bridges at the end of each tranche | Executive deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Commerce | Quillmere's checkout and order orchestration on Azure | Roadmap |
| Product data | Quillmere's PIM | Migration plan |
| Customer identity | Quillmere's customer identity service, with matching and consent | Migration plan |
| Supplier collaboration | Vantmoor's portal, relocated into Quillmere's Azure landing zone | Migration plan |
| Finance and purchasing | Quillmere's ERP and its chart of accounts | Roadmap |
| Workforce identity | One directory, Vantmoor's forest federated then retired | Migration plan |

## Provenance

Derived from Appendix A.4 and Sections 6.6, 10.8, 15.7, 16.6, 16.7 and 19.3 of the
*Enterprise Architecture Handbook* by Franz César Castro Cuba, release v1.11.0, under
CC BY-SA 4.0. Quillmere Retail Group, Vantmoor Stores, their people and every figure
marked *(assumed)* are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html)
- *Data governance cases*: [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html)
- *Data governance cases*: [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html)
- *Data engineering cases*: [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html)
- *Enterprise cloud strategy cases*: [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html)

## Documents

- [Two retailers, one in 24 months](deck/draft.md)
- [Gap Analysis: Vantmoor Integration](gap-analysis/draft.md)
- [Migration Plan: Vantmoor Integration](migration-plan/draft.md)
- [Operating Model: Vantmoor in the Group](operating-model/draft.md)
- [Architecture Roadmap: Vantmoor Integration](roadmap/draft.md)
- [Statement of Architecture Work: Vantmoor Integration](statement-of-work/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/appendices/appendix-a-worked-cases.html), section A.4.
