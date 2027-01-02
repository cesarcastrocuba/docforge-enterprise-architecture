# Enterprise Architecture Principles: Quillmere Retail Group

*The rules every design, investment and exception is reviewed against*

2025-01-31
<a id="sec-purpose"></a>

# Purpose and Scope

These are the enterprise principles of Quillmere Retail Group, binding on every domain, project and product team, and since November 2024 on the acquired Vantmoor Stores. They sit at the top of the normative hierarchy: principles, then six architecture-relevant policies (information security, data protection, data retention, cloud usage, supplier risk and operational resilience), then the standards catalogue, guidelines and patterns [1].

The eleven principles are nine of the ten approved in January 2024, the principle on local assortment added for the acquisition, and "Retire before you add", which took the place of a principle that nobody had used (see [How the principles were used](#sec-usage)). The ten original principles were derived in two workshops with the executive team from the strategy's guiding choices. Each one passed four tests: a sensible enterprise could choose the opposite; it decides at least one real, recent question; its rationale cites the strategy or a constraint; and its implications, costs included, are stated [1]. Platitudes such as "systems should be secure" were rejected because they decide nothing.

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles below are generated from the data file and grouped by TOGAF domain (business, data, application, technology), so the architecture brief template, the review checklist and this document quote the same wording.

## EP-01 · Buy for parity, build for differentiation

**Domain:** Business

### Statement

Capabilities classified as differentiating are built and owned in-house; every other capability uses a market product, configured rather than customized.

### Rationale

The strategy builds only where Quillmere differentiates; custom software for commodity capabilities spends the scarce engineers on work that wins no customer.

### Implications

A proposal to build names the differentiating capability it serves; a bought product is configured within its supported options; customization of a bought product needs a design authority decision.

### Status

Approved

## EP-02 · Customer journeys are consistent across channels

**Domain:** Business

### Statement

A customer gets the same answer on stock, price, order status and returns whether they ask in a store, online, by phone or on a marketplace.

### Rationale

The strategy competes on delivery reliability and stock availability; a promise that differs by channel is not reliable.

### Implications

Channels read shared data from the same products; channel-specific rules are declared and visible; a new channel reuses the order and stock APIs.

### Status

Approved

## EP-03 · Assortment decisions are local; the system of record stays single

**Domain:** Business

### Statement

Store clusters and regions decide their own assortment within the enterprise assortment application, through a local planning view, never in a separate tool.

### Rationale

The acquired business showed that local assortment wins customers in its region; separate tools would split the product system of record.

### Implications

The enterprise assortment application offers local planning views; local decisions are data in the shared application; added after the acquisition, it yields to EP-04 on where data lives.

### Status

Approved

## EP-04 · One system of record per business object

**Domain:** Data

### Statement

Every shared business object (customer, product, order, stock, supplier, location) has exactly one system of record; every other copy is labelled derived.

### Rationale

Two masters of the same object diverge, and every reconciliation between them is cost and risk that adds no value.

### Implications

The information model names the system of record of each concept; a design that writes a shared object outside its system of record is rejected; derived copies carry their source and freshness.

### Status

Approved

## EP-05 · Shared data is published as a product

**Domain:** Data

### Statement

Data other domains need is published by the owning domain as a data product with an owner, a contract and measured quality.

### Rationale

Consumers that extract data from another system's tables break when it changes and do not know whether the data is fit for use.

### Implications

The data catalogue lists every data product with its contract and current quality; a consumer registers before reading; the owning domain funds the product.

### Status

Approved

## EP-06 · Consumers depend on published products, not on another system's internals

**Domain:** Application

### Statement

Applications integrate through published API products, event streams and data products, never through another application's database, files or internal APIs.

### Rationale

Point-to-point integration into internals is how 469 interfaces accumulated and why the ERP is so hard to replace.

### Implications

New interfaces to a system's internals are rejected; existing ones are retired as the roadmap reaches them; every interface is registered with an owner.

### Status

Approved

## EP-07 · Retire before you add

**Domain:** Application

### Statement

A proposal for a new application names the applications it replaces, or explains why none can be.

### Rationale

The portfolio grew one project at a time; without a rule at the point of entry, rationalization is undone by the next budget.

### Implications

Business cases include a decommissioning plan and owner; the saving counts only when the replaced application's infrastructure is removed.

### Status

Approved

## EP-08 · Paved roads by default

**Domain:** Technology

### Statement

New services start on a paved road of the developer platform; a team that leaves the road justifies it in its architecture brief.

### Rationale

Standards embedded in paved roads are followed without review, and teams start faster; standards applied by review alone are followed late or not at all.

### Implications

Platforms fund and maintain three paved roads; services on a road skip the reviews the road covers; deviations are recorded and reviewed for what the road lacks.

### Status

Approved

## EP-09 · Important business services tolerate the loss of one site

**Domain:** Technology

### Statement

Any application an important business service depends on keeps the service within its impact tolerance when one data centre, cloud region or store site is lost.

### Rationale

NIS2 continuity duties (Article 21), with the board's impact tolerance per important business service, and the strategy's promise of delivery reliability both require it; a single site is a single point of failure for the business.

### Implications

Dependency maps of important services are kept current; recovery is tested by scenario, not asserted; a design that places an important service in one site is rejected.

### Status

Approved

## EP-10 · Identity is the perimeter

**Domain:** Technology

### Statement

Every access by a person, service or partner is authenticated and authorized per request through enterprise identity, wherever the network is.

### Rationale

Stores, cloud, partners and the acquired business share no trusted network; access decided by network location fails as soon as one segment is compromised.

### Implications

One workforce directory and one partner identity service; no shared accounts; recovery administration uses a separate identity domain.

### Status

Approved

## EP-11 · Cost is visible per unit of business output

**Domain:** Technology

### Statement

Every technology cost is allocated to an application, a team and a business measure such as cost per order.

### Rationale

The strategy targets technology cost per order; a cost that cannot be allocated cannot be managed against it.

### Implications

Every cloud resource is tagged before it runs; licences and shared platforms are allocated by a published model; cost per order is reported quarterly.

### Status

Approved

<a id="sec-applying"></a>

# Applying the Principles

<a id="sec-review_tests"></a>

## How a review tests each principle

<a id="tbl-review-tests"></a>**Table 1.** Review questions and evidence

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

<a id="sec-tensions"></a>

## How the principles pull against each other

When two principles conflict, the decision record names both and the reasoning [2]. The precedence agreed so far:

- **EP-03 against EP-04.** When the acquired stores wanted to keep their own assortment tool, the architecture board decided that local teams would make assortment decisions in the enterprise assortment application through a local planning view: decision rights stay local, the system of record stays single [2]. EP-04 prevails on where data lives; EP-03 on who decides.
- **EP-01 against EP-08.** A bought product may not fit a paved road. The product is accepted if it meets the road's security and identity standards; the rest of the road does not apply.
- **EP-09 against EP-11.** Resilience costs money. For important business services EP-09 prevails; for other services, the cost of a second site is a business decision recorded in the brief.

<a id="sec-usage"></a>

## How the principles were used

In the first year, the 41 logged decisions cited "one system of record" fourteen times and "buy for parity" eleven times; one original principle was never cited and was merged into another [1]. That principle was "Reuse shared services before building new ones": every time it could have applied, teams cited EP-08, because the paved roads are where the shared services are [3]. The executive team filled the place with "Retire before you add", which it had approved in October 2024 as the third funding rule of the portfolio plan. Use is analysed every year: a principle that decides nothing is merged or removed.

<a id="sec-standards"></a>

# Standards and Guidelines

Principles are implemented by verifiable standards, 14 of which are automated as guardrails in the cloud landing zone and the delivery pipelines, and by three paved roads: web service, event-driven integration and data product [2].

<a id="tbl-principle-standards"></a>**Table 2.** Standards that make the principles testable

| Standard | Principle | Status |
| :--- | :--- | :--- |
| Every interface registered with an owner | EP-06 | Mandatory |
| Shared business objects have one system of record in the information model | EP-04 | Mandatory |
| New transactional databases on the managed PostgreSQL service | EP-08, EP-11 | Mandatory |
| Cloud resources tagged with application, team and cost centre | EP-11 | Mandatory, enforced by guardrail |
| Recovery administration isolated from production identity | EP-09, EP-10 | Mandatory |
| Paved road for new services | EP-08 | Guideline |

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

1. The team requests an exception naming the principle or standard, the system, the reason and the duration.
2. The authority depends on the risk: the domain architect for low risk, the design authority for medium, the enterprise architecture board for high [4].
3. Every exception has an expiry date and an owner, and is registered; an expired exception is a finding.
4. A standard that collects repeated exceptions is reviewed: the rule may be wrong.

In the first year Quillmere approved 31 exceptions, with a median duration of nine months; since the acquisition, 41 exceptions have been opened for Vantmoor systems, each linked to the integration tranche in which the system is retired [2].

<a id="tbl-exception-examples"></a>**Table 3.** Examples from the exception register (illustrative)

| Exception | Principle | System | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-014 | EP-06 | Store replenishment batch | Reads ERP stock tables until it uses the daily snapshots of the stock data product | 2025-09-30 | Supply chain architect |
| EX-022 | EP-08 | Pricing engine | Hand-built cluster for its optimisation solver | 2025-06-30 | Commercial domain architect |
| EX-A07 | EP-04 | Vantmoor customer database | Second customer master until tranche 2 ends | 2026-01-31 | Integration programme architect |
| EX-A19 | EP-10 | Vantmoor store network | Network trust until identity federation reaches stores | 2025-03-31 | Security architect |

The examples are illustrative [3]. The design authority reports open and expired exceptions to the enterprise architecture board each quarter.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.2: Writing and Cascading Enterprise Principles*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.6: Harmonizing Principles and Standards After the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
3. DocForge enterprise architecture examples (2026). *Portfolio rationalization case: illustrative assumptions (cases/portfolio-rationalization/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.5: Exceptions and Dispensations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
