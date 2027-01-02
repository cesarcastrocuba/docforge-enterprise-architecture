# Reference Architecture: Web Service Paved Road

*What a team gets when it starts a service on the developer platform, and what the road decides for it*

2025-03-14
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes the **web service paved road**, the first of three paved roads on Quillmere's developer platform; the other two are event-driven integration and the data product [1]. A paved road is a supported, pre-approved way to build a common kind of system, with the standards built in: a team that starts on it gets a running service with security, data, observability and delivery already configured, and skips the reviews the road covers [2].

It covers a synchronous service that owns its data and exposes an API: most new services in commerce, supply chain and merchandising. It does not cover event-driven integrations or data products, which have their own roads, nor bought products and SaaS.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

Before the platforms, each project chose its own stack. The estate grew to nine database products in 23 versions, and the online division, the data team and the store technology team each built a deployment pipeline, a secrets service and an observability stack [3] [4]. Standards applied by review alone were followed late or not at all, and a new service took weeks to reach production.

Quillmere's platform portfolio has four platforms, each with an owner: the developer platform, the data platform, the integration platforms and the store edge platform; a platform council of the four owners and the chief architect agrees boundaries and a shared roadmap [4]. This road is a product of the developer platform that uses the integration platform for API exposure.

**Use it** for a new service that owns transactional data and offers an API. **Do not use it** for a service that must run in stores during a network outage (use the store edge platform), for analytics (use the data product road), or for a bought product.

<a id="sec-principles_applied"></a>

# Principles Applied

- **Paved roads by default (EP-08).** A team that leaves the road justifies it in its architecture brief.
- **Consumers depend on published products (EP-06).** The road publishes the service's API through API management; there is no other way in.
- **Identity is the perimeter (EP-10).** The service has its own workload identity; no shared credentials exist on the road.
- **Cost is visible per unit of business output (EP-11).** Every resource is tagged before it runs.
- **Portability.** Everything on the road is defined as code and uses standard interfaces (Kubernetes, PostgreSQL, OpenAPI, OpenTelemetry), so it can be rebuilt on another provider, as the exit plan requires [5].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-road-containers) shows what a team receives: its service in its own namespace, an API product in front of it, its own database, its identity and secrets, and telemetry going to its workspace.

<a id="fig-road-containers"></a>

![Consumers call the API product, which forwards requests to the service in the team's namespace; the service reads its credentials from secrets synced from the vault and writes to its own PostgreSQL database; the pipeline deploys the service; the service sends traces and metrics to the team's observability workspace.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A service on the web service paved road

<a id="fig-road-azure"></a>

![API Management receives calls and forwards them over a private network to the Kubernetes service in Azure Kubernetes Service; the service gets its identity from Entra managed identities, its secrets from Key Vault, writes to Azure Database for PostgreSQL over a private endpoint and sends telemetry to Azure Monitor.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: The road on Azure (illustration)

[Figure 2](#fig-road-azure) places the same road on Azure, Quillmere's primary provider in these examples; the handbook leaves cloud products open [6].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 1.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Data | Transactional data store | Holds the service's own data with backup, encryption and point-in-time restore by default | Developer platform |
| ABB-02 | Application | API exposure | Publishes a service's API as a product with security, quotas and a portal entry | Integration platform |
| ABB-01 | Technology | Service runtime | Runs a containerized service with scaling, health checks and zero-downtime deployment | Developer platform |
| ABB-04 | Technology | Workload identity and secrets | Gives the service an identity and its secrets without shared credentials | Security architecture |
| ABB-05 | Technology | Observability | Collects traces, metrics and logs and alerts the owning team | Developer platform |
| ABB-06 | Technology | Delivery pipeline | Builds, tests, scans and deploys from the repository, applying the guardrails | Developer platform |
| ABB-07 | Technology | Cost allocation | Tags every resource to an application and a team before it runs | Cloud centre of excellence |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 2.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Azure Kubernetes Service with the platform's service template | ABB-01 | Kubernetes | Current | Developer platform |
| SBB-02 | Azure API Management with the developer portal | ABB-02 | OpenAPI 3.1 | Current | Integration platform |
| SBB-03 | Azure Database for PostgreSQL flexible server | ABB-03 | PostgreSQL | Current | Developer platform |
| SBB-04 | Entra workload identity and Key Vault | ABB-04 | OAuth 2.0 | Current | Security architecture |
| SBB-05 | Azure Monitor with OpenTelemetry | ABB-05 | OpenTelemetry | Current | Developer platform |
| SBB-06 | Pipeline templates with policy checks | ABB-06 | — | Current | Developer platform |
| SBB-07 | Tagging policy in the landing zone | ABB-07 | Azure Policy | Current | Cloud centre of excellence |
| SBB-08 | Self-managed PostgreSQL on virtual machines | ABB-03 | PostgreSQL | Containment | Database team |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 3.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Transactional data store | Data | SBB-03, SBB-08 | Current |
| ABB-02 | API exposure | Application | SBB-02 | Current |
| ABB-01 | Service runtime | Technology | SBB-01 | Current |
| ABB-04 | Workload identity and secrets | Technology | SBB-04 | Current |
| ABB-05 | Observability | Technology | SBB-05 | Current |
| ABB-06 | Delivery pipeline | Technology | SBB-06 | Current |
| ABB-07 | Cost allocation | Technology | SBB-07 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-road-decisions"></a>**Table 4.** Key decisions of the road

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| Compose managed cloud services with a thin internal layer | Build on open-source components; buy a commercial platform product | Fast and low effort, with dependence on the primary provider, offset by standard interfaces and a tested exit [4] |
| Managed PostgreSQL as the only new data store on the road | Let teams choose from the catalogue | One store to support; document and cache workloads use the catalogue outside the road |
| Shared clusters with a namespace per service | A cluster per team | Lower cost and one upgrade path; noisy neighbours handled by quotas per namespace |
| API exposure only through API management | Direct ingress from consumers | One security and quota model; one extra hop |

The database choice is recorded in the relational database technology evaluation; the sourcing choice follows the handbook's options for an internal platform capability [4].

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-road-quality"></a>**Table 5.** Quality attributes of the road (illustrative targets)

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Time to first deployment | Under one day for a new service | Service template and pipeline template | Platform measure, monthly |
| Availability | 99.9% per service by default | Zone-redundant clusters and database; autoscaling; disruption budgets | Service level reports |
| Recovery | RPO 5 minutes, RTO 1 hour by default | Point-in-time restore; manifests in the repository | Restore test each quarter |
| Security | No shared credentials; no public database | Workload identity; private endpoints; guardrails in the pipeline | Pipeline policy results |
| Cost visibility | Every resource allocated | Tagging policy that denies untagged resources | Monthly cost report |

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Important business service.** Adds a second region in standby and a scenario test, as EP-09 requires; the road provides the template.
- **Document or cache store.** The service adds the catalogue's managed document database or cache, outside the road's data store, with the same identity and tagging.
- **Partner-facing API.** The API product is published on the partner edge of API management, with partner identity.

<a id="sec-constraints"></a>

# Constraints

- Azure West Europe as the primary region; the data centre receives no new services.
- No provider-specific database extensions without an exception, so the exit stays possible.
- The road runs only what passes the 14 automated standards; a failing check stops the deployment.

<a id="sec-conformance"></a>

# Conformance

A service conforms when it is deployed by the template pipeline, realises every ABB with the listed SBBs, and passes the pipeline's policy checks. A service on the road skips the architecture review of the topics the road covers; it still needs an architecture brief for its domain design [2]. A service that leaves the road records the deviation in its brief, and the platform team reviews deviations quarterly for what the road lacks.

| Check | Evidence |
| :--- | :--- |
| Deployed by the template pipeline | Pipeline run linked to the release |
| Every ABB realised | Building block coverage for the service |
| No contained building block in use | No self-managed PostgreSQL instance for the service |
| Data store migrations checked | Collation and character-set check in the migration test |

The last check was added after a migration to the managed service changed the default collation and a store application's product search returned items in a different order [3].

<a id="sec-governance"></a>

# Governance

The developer platform owner owns the road as a product, with a roadmap driven by the friction teams report. The platform council agrees changes that cross platform boundaries; the design authority approves changes to the standards the road enforces. Adoption is measured as the share of new services started on a paved road: 70% at Quillmere after a year [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.6: Harmonizing Principles and Standards After the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.4: Guardrails and Paved Roads*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 13.7: Consolidating the Database Estate*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch13-technology-architecture-and-standards.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.4: Platform Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 14.3: Multi-Cloud, Sovereignty and Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
6. DocForge enterprise architecture examples (2026). *Portfolio rationalization case: illustrative assumptions (cases/portfolio-rationalization/assumptions.yaml)*.
