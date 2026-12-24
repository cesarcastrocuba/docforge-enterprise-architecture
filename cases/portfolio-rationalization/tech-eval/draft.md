---
title: "Technology Evaluation: Relational Database Standard"
doc_type: tech-eval
question: "Which relational database should be the enterprise standard for new transactional workloads, while the estate is consolidated from nine database products?"
options:
  - "Managed PostgreSQL service"
  - "Commercial relational database"
  - "Self-managed PostgreSQL"
  - "Distributed SQL service"
scale: "1-5"
recommendation: "Managed PostgreSQL service"
language: en
date: "2024-05-10"
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Head of infrastructure"
    - "Platform team, database category owner"
    - "Technology council"
  approvers:
    - "Chief information officer"
  history:
    - version: "1.0.0"
      date: "2024-04-19"
      author: "Chief architect and head of infrastructure"
      changes: "First version for the technology council"
    - version: "1.1.0"
      date: "2024-05-10"
      author: "Chief architect and head of infrastructure"
      changes: "Pilot migration evidence; sensitivity table; the other catalogue entries and the hold list"
---

# Context and Question {#sec-context_and_question}

Quillmere's first technology inventory showed nine database products in 23 versions, two of them approaching end of support (PostgreSQL 12 in November 2024 and MySQL 8.0 in April 2026 [@port-postgresql-versions] [@port-mysql-8-0]), across about 312 instances that support its 150 applications [@port-handbook-13-7]. Database incidents were frequent, the operations team needed specialists for each product, and licence costs were rising. The chief architect and the head of infrastructure were asked to propose a database strategy for the next three years.

This evaluation answers the central question of that strategy: which relational database new transactional workloads use. It is written for the chief information officer, who decides, and for the platform team, whose database category owner will run the result. The other entries of the target catalogue (a document database, a cache and a time-series database in trial) follow the same criteria and are summarized in the recommendation. The ERP uses its vendor's certified database and keeps it until it is replaced; SaaS applications are out of scope [@port-handbook-13-7].

<!-- standards -->

# Evaluated Options {#sec-options}

- **Managed PostgreSQL service.** The open-source relational database run by the primary cloud provider as a service, here Azure Database for PostgreSQL flexible server (illustrative): patching, backup, high availability and point-in-time restore are the provider's.
- **Commercial relational database.** The ERP vendor's database, already licensed for the ERP, extended to new workloads under an enterprise agreement and run by the database team.
- **Self-managed PostgreSQL.** The same open-source database on virtual machines or Kubernetes, run by the database team, portable across any provider and the data centre.
- **Distributed SQL service.** A managed, horizontally scalable relational service with multi-region writes, from a specialist vendor.

Keeping all nine products and outsourcing their operation was evaluated separately and rejected: it eased the staffing problem but neither the licence cost nor the fragmentation [@port-handbook-13-7]. A single relational database for every workload was also rejected: document and cache workloads would have been forced into an unsuitable product [@port-handbook-13-7].

# Criteria and Weights {#sec-criteria_and_weights}

The criteria come from the standards evaluation method of the handbook [@port-handbook-13-2]; the groups follow ISO/IEC 25010:2023 where they apply, with cost added. Weights and scores are a judgement for this example and are illustrative [@port-assumptions].

- **Operational effort (25%, maintainability):** the work to patch, back up, fail over and upgrade, given that the data centre is to be exited and the database team is small.
- **Licence and run cost (20%, cost):** licences, support and infrastructure per instance over three years.
- **Portability and exit (20%, flexibility):** how hard it is to move the data and the applications to another provider, which the exit plans require [@port-handbook-14-3].
- **Availability and recovery (15%, reliability):** built-in high availability, backup and point-in-time restore.
- **Fit for transactional workloads (10%, functional suitability):** transactions, constraints, SQL features the applications use.
- **Skills in the teams (10%, maintainability):** how many engineers can already build and run on it.

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

## Evidence {#sec-evidence}

The scores rest on the inventory and on a pilot that moved three applications' databases from three different products to the managed service [@port-assumptions]:

| Test | Result |
| :--- | :--- |
| Instances by workload type | About 312: transactional about 70%, analytical, document, cache and time series the rest |
| Pilot migrations to the managed service | 3 of 3 completed; one needed query changes for a proprietary function |
| Restore of a pilot database to a point in time | 18 minutes for 120 GB |
| Failover in the pilot | Under two minutes, no data loss |
| Export and restore of a pilot database on another provider | Completed in a day, as the exit plan requires |

## Why each option scored as it did {#sec-score_rationale}

| Criterion | Managed PostgreSQL | Commercial | Self-managed PostgreSQL | Distributed SQL |
| :--- | :--- | :--- | :--- | :--- |
| Operational effort | 5: provider patches, backs up and fails over | 2: the team runs everything, on servers that must leave the data centre | 2: the team runs everything | 4: managed, but a new product to learn |
| Licence and run cost | 4: no licence; managed premium on compute | 1: per-core licences extended to every new workload | 4: no licence; servers and staff | 2: premium per node |
| Portability and exit | 4: standard PostgreSQL; dump and restore elsewhere | 1: proprietary features and licence terms | 5: runs anywhere | 2: proprietary distribution layer |
| Availability and recovery | 4: zone-redundant high availability, point-in-time restore | 4: mature, but configured by hand | 3: depends on the team's setup | 5: multi-region writes |
| Fit for transactional workloads | 4: covers every workload in the inventory | 5: the richest feature set | 4: as managed | 4: some features missing |
| Skills in the teams | 4: most teams already use it | 3: the database team only | 4: as managed | 1: nobody |

: Rationale per score {#tbl-db-rationale}

# Sensitivity Analysis {#sec-sensitivity_analysis}

The managed PostgreSQL service leads under every weighting tested. Self-managed PostgreSQL is second under the base weights, because it shares the database and differs only in who runs it. Distributed SQL takes second place when portability has no weight or when availability counts for about a third or more, so it is the option to reopen if those priorities change.

| Weighting | Managed PostgreSQL | Commercial | Self-managed | Distributed SQL |
| :--- | ---: | ---: | ---: | ---: |
| Base weights | 4.25 | 2.30 | 3.55 | 3.05 |
| Equal weights | 4.17 | 2.67 | 3.67 | 3.00 |
| Operational effort cut to 10% | 4.10 | 2.36 | 3.86 | 2.86 |
| Portability given no weight | 4.31 | 2.62 | 3.19 | 3.31 |
| Availability and recovery at 40% | 4.18 | 2.80 | 3.39 | 3.62 |
| Cost and portability given no weight | 4.42 | 3.17 | 2.92 | 3.75 |

: Weighted scores under other weightings; the remaining weights keep their proportions {#tbl-db-sensitivity}

No reasonable weighting puts the commercial database first for new workloads: its strengths are feature depth and maturity, which matter for the ERP, not for the services being built. Even at 40% for availability, distributed SQL stays 0.56 points behind. It would be chosen only if multi-region writes became a requirement, which excludes the other options instead of outscoring them; no workload in the inventory has it.

# Recommendation {#sec-recommendation}

Adopt the **managed PostgreSQL service** as the enterprise standard for new transactional workloads, provisioned only through the paved road, with backup, encryption and monitoring configured by default [@port-handbook-13-7]. The full target catalogue:

| Workload | Standard | Lifecycle state |
| :--- | :--- | :--- |
| Transactional, new workloads | Managed PostgreSQL service | Standard |
| Transactional, ERP only | Commercial relational database | Contained until the ERP is replaced |
| Document | One managed document database | Standard |
| Cache | One managed cache | Standard |
| Time series | One time-series database | Trial |
| Every other product | — | Hold, with retirement dates aligned with the applications using them |

: Target database catalogue {#tbl-db-catalogue}

Instances on versions nearing end of support move first: 41 instances, 30 of them to the managed service and 11 upgraded in place. Further migrations are bundled with planned changes to the applications that use them, so a database moves when its application changes [@port-handbook-13-7].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| A migration changes behaviour the application relies on | Migration checklist per source product, starting with the proprietary function found in the pilot; a trial run on a copy of production before each cutover |
| Dependence on one provider's managed service deepens | Standard PostgreSQL only, no provider extensions without an exception; yearly export and restore on another provider |
| A hold product has no funded migration | The application's disposition decides; an application with no change planned is raised to the portfolio forum |
| Managed service costs grow unseen | Every instance tagged to an application; cost per instance in the monthly cloud report |
| The database team loses its role | The database category owner moves to the platform team and owns the catalogue, version policies and the paved road |

# Decision and Next Steps {#sec-decision}

The chief information officer is asked to approve the managed PostgreSQL service as the standard and the target catalogue above. Next: the database category owner in the platform team publishes the catalogue entries and version policies; the 41 instances near end of support are scheduled; and the estate's version currency and product count are reported to the technology council each quarter [@port-handbook-13-7]. The target after 18 months is six products in 11 versions with no unsupported instance.

# Related Documents {#sec-references}

- *Enterprise Architecture Principles*: EP-08 and EP-11, which this standard makes testable.
- *Reference Architecture: Web Service Paved Road*: provisions the managed service for new services.
- *Application Portfolio Assessment*: its dispositions decide when a database on hold can be retired.
- *Technology Standards*: publishes the catalogue entries and their lifecycle states.
