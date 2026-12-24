---
title: "Enterprise Architecture Principles: Quillmere Retail Group"
subtitle: "The rules every design, investment and exception is reviewed against"
doc_type: principles
scope: "Quillmere Retail Group and the acquired Vantmoor Stores: every domain, project and product team"
owner: "Enterprise architecture board"
language: en
date: "2025-01-31"
data:
  principles: "data/principles.yaml"
document_control:
  version: "2.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Design authority"
    - "Domain architects"
    - "Acquired business architects"
  approvers:
    - "Executive team"
  history:
    - version: "1.0.0"
      date: "2024-01-26"
      author: "Chief architect"
      changes: "Ten principles derived in two workshops with the executive team"
    - version: "1.1.0"
      date: "2024-06-28"
      author: "Chief architect"
      changes: "Review questions and evidence per principle; precedence when principles conflict"
    - version: "2.0.0"
      date: "2024-10-11"
      author: "Chief architect"
      changes: "Harmonized with the acquired business: local assortment decisions added as the eleventh principle; in force on 1 November 2024"
    - version: "2.1.0"
      date: "2025-01-31"
      author: "Chief architect"
      changes: "First yearly review of use: 41 decisions and 31 exceptions analysed; 'Reuse shared services' merged into EP-08; 'Retire before you add' approved as EP-07"
---

# Purpose and Scope {#sec-purpose}

These are the enterprise principles of Quillmere Retail Group, binding on every domain, project and product team, and since November 2024 on the acquired Vantmoor Stores. They sit at the top of the normative hierarchy: principles, then six architecture-relevant policies (information security, data protection, data retention, cloud usage, supplier risk and operational resilience), then the standards catalogue, guidelines and patterns [@port-handbook-6-2].

The eleven principles are nine of the ten approved in January 2024, the principle on local assortment added for the acquisition, and "Retire before you add", which took the place of a principle that nobody had used (see [How the principles were used](#sec-usage)). The ten original principles were derived in two workshops with the executive team from the strategy's guiding choices. Each one passed four tests: a sensible enterprise could choose the opposite; it decides at least one real, recent question; its rationale cites the strategy or a constraint; and its implications, costs included, are stated [@port-handbook-6-2]. Platitudes such as "systems should be secure" were rejected because they decide nothing.

<!-- standards -->

# Principles {#sec-principles}

The principles below are generated from the data file and grouped by TOGAF domain (business, data, application, technology), so the architecture brief template, the review checklist and this document quote the same wording.

<!-- principles -->

# Applying the Principles {#sec-applying}

## How a review tests each principle {#sec-review_tests}

| Principle | Review question | Evidence | A design that fails |
| :--- | :--- | :--- | :--- |
| EP-01 | Is the capability differentiating? If not, which product was considered? | Capability classification; product comparison in the brief | A custom-built expense tool |
| EP-02 | Does this channel answer as the others do? | The shared API or data product it reads | A marketplace feed with its own stock buffer |
| EP-03 | Where is the local decision recorded? | The local planning view in the assortment application | A regional assortment spreadsheet that feeds the PIM |
| EP-04 | Which system is the record of each object this design writes? | The information model entry | A loyalty platform that edits customer addresses |
| EP-05 | Which data product does it read, and is it registered? | Catalogue entry and consumer registration | A nightly extract from another domain's database |
| EP-06 | Does it touch another system's internals? | Interface register | A report that queries the ERP's tables |
| EP-07 | What does this replace? | Decommissioning plan with an owner | A new survey tool beside the two in use |
| EP-08 | Which paved road does it start on? | Brief and pipeline template | A hand-built cluster for one service |
| EP-09 | What happens to the important service if this site is lost? | Dependency map and last scenario test | An important service's database in one data centre |
| EP-10 | How is each access authenticated and authorized? | Identity design; access review | A partner integration on an IP allow list alone |
| EP-11 | How is its cost allocated? | Tags and the allocation model | Untagged cloud resources in a project subscription |

: Review questions and evidence {#tbl-review-tests}

## How the principles pull against each other {#sec-tensions}

When two principles conflict, the decision record names both and the reasoning [@port-handbook-6-6]. The precedence agreed so far:

- **EP-03 against EP-04.** When the acquired stores wanted to keep their own assortment tool, the architecture board decided that local teams would make assortment decisions in the enterprise assortment application through a local planning view: decision rights stay local, the system of record stays single [@port-handbook-6-6]. EP-04 prevails on where data lives; EP-03 on who decides.
- **EP-01 against EP-08.** A bought product may not fit a paved road. The product is accepted if it meets the road's security and identity standards; the rest of the road does not apply.
- **EP-09 against EP-11.** Resilience costs money. For important business services EP-09 prevails; for other services, the cost of a second site is a business decision recorded in the brief.

## How the principles were used {#sec-usage}

In the first year, the 41 logged decisions cited "one system of record" fourteen times and "buy for parity" eleven times; one original principle was never cited and was merged into another [@port-handbook-6-2]. That principle was "Reuse shared services before building new ones": every time it could have applied, teams cited EP-08, because the paved roads are where the shared services are [@port-assumptions]. The executive team filled the place with "Retire before you add", which it had approved in October 2024 as a funding rule of the portfolio plan and which had already stopped three proposals. Use is analysed every year: a principle that decides nothing is merged or removed.

# Standards and Guidelines {#sec-standards}

Principles are implemented by verifiable standards, 14 of which are automated as guardrails in the cloud landing zone and the delivery pipelines, and by three paved roads: web service, event-driven integration and data product [@port-handbook-6-6].

| Standard | Principle | Status |
| :--- | :--- | :--- |
| Every interface registered with an owner | EP-06 | Mandatory |
| Shared business objects have one system of record in the information model | EP-04 | Mandatory |
| New transactional databases on the managed PostgreSQL service | EP-08, EP-11 | Mandatory |
| Cloud resources tagged with application, team and cost centre | EP-11 | Mandatory, enforced by guardrail |
| Recovery administration isolated from production identity | EP-09, EP-10 | Mandatory |
| Paved road for new services | EP-08 | Guideline |

: Standards that make the principles testable {#tbl-principle-standards}

# Exceptions and Waivers Process {#sec-exceptions}

1. The team requests an exception naming the principle or standard, the system, the reason and the duration.
2. The authority depends on the risk: the domain architect for low risk, the design authority for medium, the enterprise architecture board for high [@port-handbook-6-5].
3. Every exception has an expiry date and an owner, and is registered; an expired exception is a finding.
4. A standard that collects repeated exceptions is reviewed: the rule may be wrong.

In the first year Quillmere approved 31 exceptions, with a median duration of nine months; since the acquisition, 41 exceptions have been opened for Vantmoor systems, each linked to the integration tranche in which the system is retired [@port-handbook-6-6].

| Exception | Principle | System | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-014 | EP-06 | Store replenishment batch | Reads ERP stock tables until it uses the daily snapshots of the stock data product | 2025-09-30 | Supply chain architect |
| EX-022 | EP-08 | Pricing engine | Hand-built cluster for its optimisation solver | 2025-06-30 | Commercial domain architect |
| EX-A07 | EP-04 | Vantmoor customer database | Second customer master until tranche 2 ends | 2026-01-31 | Integration programme architect |
| EX-A19 | EP-10 | Vantmoor store network | Network trust until identity federation reaches stores | 2025-03-31 | Security architect |

: Examples from the exception register (illustrative) {#tbl-exception-examples}

The examples are illustrative [@port-assumptions]. The design authority reports open and expired exceptions to the enterprise architecture board each quarter.
