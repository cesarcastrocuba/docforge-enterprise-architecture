---
title: "Reference Architecture: Web Service Paved Road"
doc_type: reference-arch
subtitle: "What a team gets when it starts a service on the developer platform, and what the road decides for it"
name: "Web service paved road"
domain:
  - application
  - data
  - technology
version: "1.2.0"
status: approved
owner: "Developer platform owner"
review_date: "2025-09-12"
language: en
date: "2025-03-14"
diagram_style: cloud
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Developer platform owner"
  reviewers:
    - "Platform council"
    - "Security architecture"
    - "Domain architects"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2024-04-26"
      author: "Developer platform team"
      changes: "First version of the road: runtime, data store, pipeline"
    - version: "1.1.0"
      date: "2024-09-13"
      author: "Developer platform team"
      changes: "API exposure through the integration platform; managed PostgreSQL as the only new data store"
    - version: "1.2.0"
      date: "2025-03-14"
      author: "Developer platform team"
      changes: "Collation check in the data store migration path; adoption measures; next review in six months"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes the **web service paved road**, the first of three paved roads on Quillmere's developer platform; the other two are event-driven integration and the data product [@port-handbook-6-6]. A paved road is a supported, pre-approved way to build a common kind of system, with the standards built in: a team that starts on it gets a running service with security, data, observability and delivery already configured, and skips the reviews the road covers [@port-handbook-6-4].

It covers a synchronous service that owns its data and exposes an API: most new services in commerce, supply chain and merchandising. It does not cover event-driven integrations or data products, which have their own roads, nor bought products and SaaS.

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

Before the platforms, each project chose its own stack. The estate grew to nine database products in 23 versions, and the online division, the data team and the store technology team each built a deployment pipeline, a secrets service and an observability stack [@port-handbook-13-7] [@port-handbook-14-4]. Standards applied by review alone were followed late or not at all, and a new service took weeks to reach production.

Quillmere's platform portfolio has four platforms, each with an owner: the developer platform, the data platform, the integration platforms and the store edge platform; a platform council of the four owners and the chief architect agrees boundaries and a shared roadmap [@port-handbook-14-4]. This road is a product of the developer platform that uses the integration platform for API exposure.

**Use it** for a new service that owns transactional data and offers an API. **Do not use it** for a service that must run in stores during a network outage (use the store edge platform), for analytics (use the data product road), or for a bought product.

# Principles Applied {#sec-principles_applied}

- **Paved roads by default (EP-08).** A team that leaves the road justifies it in its architecture brief.
- **Consumers depend on published products (EP-06).** The road publishes the service's API through API management; there is no other way in.
- **Identity is the perimeter (EP-10).** The service has its own workload identity; no shared credentials exist on the road.
- **Cost is visible per unit of business output (EP-11).** Every resource is tagged before it runs.
- **Portability.** Everything on the road is defined as code and uses standard interfaces (Kubernetes, PostgreSQL, OpenAPI, OpenTelemetry), so it can be rebuilt on another provider, as the exit plan requires [@port-handbook-14-3].

# Architecture Overview {#sec-architecture_overview}

@fig-road-containers shows what a team receives: its service in its own namespace, an API product in front of it, its own database, its identity and secrets, and telemetry going to its workspace.

```diagram
type: c4-container
id: fig-road-containers
title: "A service on the web service paved road"
alt: "Consumers call the API product, which forwards requests to the service in the team's namespace; the service reads its credentials from secrets synced from the vault and writes to its own PostgreSQL database; the pipeline deploys the service; the service sends traces and metrics to the team's observability workspace."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: namespace, label: "Team namespace", contains: [service, secret]}
elements:
  - {id: consumers, kind: person, label: "Consumers", description: "Channels and partners", at: [1, 0]}
  - {id: apim, kind: container, label: "API product", technology: "API management", description: "Security, quotas, portal", at: [1, 1]}
  - {id: service, kind: container, label: "Service", technology: "Kubernetes Deployment", description: "Behind an ingress, autoscaled", icon: k8s/deployment, at: [1, 2]}
  - {id: secret, kind: container, label: "Secrets", technology: "Kubernetes Secret", description: "Synced from the vault", icon: k8s/secret, at: [0, 2]}
  - {id: db, kind: database, label: "Service database", technology: "Managed PostgreSQL", description: "Private endpoint", at: [1, 3]}
  - {id: pipeline, kind: container, label: "Pipeline", technology: "Template pipeline", description: "Tests, scans, guardrails", at: [0, 1]}
  - {id: telemetry, kind: container, label: "Observability", technology: "OpenTelemetry", description: "Team workspace", at: [0, 3]}
relations:
  - {from: consumers, to: apim, label: "Calls the API", technology: "HTTPS"}
  - {from: apim, to: service, label: "Forwards requests", technology: "HTTPS"}
  - {from: service, to: secret, label: "Reads credentials", technology: "Mounted"}
  - {from: service, to: db, label: "Reads and writes", technology: "SQL"}
  - {from: pipeline, to: service, label: "Deploys releases", technology: "Manifests"}
  - {from: service, to: telemetry, label: "Traces, metrics", technology: "OTLP"}
```

```diagram
type: deployment
id: fig-road-azure
title: "The road on Azure (illustration)"
orientation: landscape
alt: "API Management receives calls and forwards them over a private network to the Kubernetes service in Azure Kubernetes Service; the service gets its identity from Entra managed identities, its secrets from Key Vault, writes to Azure Database for PostgreSQL over a private endpoint and sends telemetry to Azure Monitor."
relation_labels: technology
icon_theme: azure
elements:
  - {id: apim, kind: container, label: "API Management", technology: "Azure API Management", description: "Publishes the API", icon: azure/api-management, at: [0, 0]}
  - {id: aks, kind: container, label: "Service", technology: "Azure Kubernetes Service", description: "Runs the service", icon: azure/aks, at: [0, 1]}
  - {id: identity, kind: container, label: "Workload identity", technology: "Entra managed identities", description: "Service identity", icon: azure/entra-managed-identities, at: [1, 0]}
  - {id: vault, kind: container, label: "Secrets", technology: "Key Vault", description: "Holds secrets", icon: azure/key-vaults, at: [1, 1]}
  - {id: pg, kind: database, label: "Service database", technology: "Azure Database for PostgreSQL", description: "Owns the data", icon: azure/azure-database-postgresql-server, at: [0, 2]}
  - {id: monitor, kind: container, label: "Telemetry", technology: "Azure Monitor", description: "Alerts the team", icon: azure/monitor, at: [1, 2]}
nodes:
  - {id: region, label: "West Europe region", technology: "Azure region", icon: azure/region, contains: [apim, aks, identity, vault, pg, monitor]}
relations:
  - {from: apim, to: aks, label: "Forwards", technology: "HTTPS, private"}
  - {from: aks, to: identity, label: "Token", technology: "OIDC federation"}
  - {from: aks, to: vault, label: "Secrets", technology: "HTTPS"}
  - {from: aks, to: pg, label: "SQL", technology: "Private endpoint 5432"}
  - {from: aks, to: monitor, label: "Telemetry", technology: "OTLP"}
```

@fig-road-azure places the same road on Azure, Quillmere's primary provider in these examples; the handbook leaves cloud products open [@port-assumptions].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| Compose managed cloud services with a thin internal layer | Build on open-source components; buy a commercial platform product | Fast and low effort, with dependence on the primary provider, offset by standard interfaces and a tested exit [@port-handbook-14-4] |
| Managed PostgreSQL as the only new data store on the road | Let teams choose from the catalogue | One store to support; document and cache workloads use the catalogue outside the road |
| Shared clusters with a namespace per service | A cluster per team | Lower cost and one upgrade path; noisy neighbours handled by quotas per namespace |
| API exposure only through API management | Direct ingress from consumers | One security and quota model; one extra hop |

: Key decisions of the road {#tbl-road-decisions}

The database choice is recorded in the relational database technology evaluation; the sourcing choice follows the handbook's options for an internal platform capability [@port-handbook-14-4].

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Time to first deployment | Under one day for a new service | Service template and pipeline template | Platform measure, monthly |
| Availability | 99.9% per service by default | Zone-redundant clusters and database; autoscaling; disruption budgets | Service level reports |
| Recovery | RPO 5 minutes, RTO 1 hour by default | Point-in-time restore; manifests in the repository | Restore test each quarter |
| Security | No shared credentials; no public database | Workload identity; private endpoints; guardrails in the pipeline | Pipeline policy results |
| Cost visibility | Every resource allocated | Tagging policy that denies untagged resources | Monthly cost report |

: Quality attributes of the road (illustrative targets) {#tbl-road-quality}

# Variations and Options {#sec-variations_and_options}

- **Important business service.** Adds a second region in standby and a scenario test, as EP-09 requires; the road provides the template.
- **Document or cache store.** The service adds the catalogue's managed document database or cache, outside the road's data store, with the same identity and tagging.
- **Partner-facing API.** The API product is published on the partner edge of API management, with partner identity.

# Constraints {#sec-constraints}

- Azure West Europe as the primary region; the data centre receives no new services.
- No provider-specific database extensions without an exception, so the exit stays possible.
- The road runs only what passes the 14 automated standards; a failing check stops the deployment.

# Conformance {#sec-conformance}

A service conforms when it is deployed by the template pipeline, realises every ABB with the listed SBBs, and passes the pipeline's policy checks. A service on the road skips the architecture review of the topics the road covers; it still needs an architecture brief for its domain design [@port-handbook-6-4]. A service that leaves the road records the deviation in its brief, and the platform team reviews deviations quarterly for what the road lacks.

| Check | Evidence |
| :--- | :--- |
| Deployed by the template pipeline | Pipeline run linked to the release |
| Every ABB realised | Building block coverage for the service |
| No contained building block in use | No self-managed PostgreSQL instance for the service |
| Data store migrations checked | Collation and character-set check in the migration test |

The last check was added after a migration to the managed service changed the default collation and a store application's product search returned items in a different order [@port-handbook-13-7].

# Governance {#sec-governance}

The developer platform owner owns the road as a product, with a roadmap driven by the friction teams report. The platform council agrees changes that cross platform boundaries; the design authority approves changes to the standards the road enforces. Adoption is measured as the share of new services started on a paved road: 70% at Quillmere after a year [@port-handbook-6-6].
