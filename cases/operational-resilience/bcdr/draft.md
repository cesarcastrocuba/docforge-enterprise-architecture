---
title: "Operational Resilience Plan: Important Business Services"
doc_type: bcdr
subtitle: "Impact tolerances, continuity strategies and scenario test results for six services"
organisation: "Quillmere Retail Group"
version: "1.3.0"
status: Approved
owner: "Head of infrastructure"
review_date: "2026-05-29"
language: en
date: "2026-01-30"
diagram_style: classic
data:
  services: "data/services.csv"
document_control:
  version: "1.3.0"
  status: "Approved"
  owner: "Head of infrastructure"
  reviewers:
    - "Chief architect"
    - "Chief information security officer"
    - "Business owners of the six services"
  approvers:
    - "Chief risk officer"
  history:
    - version: "1.0.0"
      date: "2024-11-29"
      author: "Head of infrastructure"
      changes: "Strategies per service, within the tolerances the board approved in June 2024; twelve scenarios"
    - version: "1.1.0"
      date: "2025-06-27"
      author: "Head of infrastructure"
      changes: "Recovery domain and immutable vault after the ransomware tabletop; store systems restore test passed"
    - version: "1.2.0"
      date: "2025-11-28"
      author: "Head of infrastructure"
      changes: "Second payment provider; order services on warm standby after the first data centre exit wave; online ordering test passed within tolerance"
    - version: "1.3.0"
      date: "2026-01-30"
      author: "Head of infrastructure"
      changes: "Click and collect also depends on store systems, found in the risk register review; its result changed from pass to partial; workaround and closing date added"
---

# Scope and Context {#sec-scope_and_context}

This plan covers the six important business services of Quillmere Retail Group, including the acquired Vantmoor stores: online ordering, store sales and payment, click and collect, customer refunds, store replenishment and supplier payment [@res-handbook-15-7]. It covers the shared technology they depend on (order services, payment authorization and store systems) and the recovery path that restores them after a destructive attack.

The operational resilience regulation requires the retailer to identify important business services, set impact tolerances, map dependencies, test against severe but plausible scenarios and remediate vulnerabilities [@res-handbook-15-7]. The regulation applies from 1 January 2026 [@res-assumptions]. It is modelled on the rules for financial firms, such as the FCA's PS21/3, which uses the same steps [@res-fca-ps21-3].

The plan is written for three readers: the chief risk officer, who presents the self-assessment to the board; the head of infrastructure, who runs the tests; and the business owners, who own the workarounds when technology fails. It replaces the per-application disaster recovery plans as the reference for the six services; those plans remain for the applications themselves.

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Each service's impact tolerance was set in workshops with its business owner from the harm to customers, not from what the systems could do: four hours for online ordering and two hours for store sales, with offline point-of-sale [@res-handbook-15-7]. The tolerance is the maximum tolerable period of disruption, and every service's own recovery objective sits inside it. One dependency does not: click and collect tolerates 8 hours, but the store systems it needs are restored in 12.

<!-- bcdr-bia -->

The tolerances other than online ordering and store sales, and all recovery objectives, are illustrative [@res-assumptions]. The three shared dependencies are listed as their own rows, because every service that uses them inherits their recovery time unless it has a workaround.

**The click and collect gap.** The order services recover in 1 hour, so customers can place collection orders again well inside the tolerance. Handing them over needs the store servers, which hold the shelf location of each parcel. After ransomware on store systems a store could be without them for 12 hours, 4 hours beyond the tolerance. Until 30 June 2026 the workaround is a collection list that the order services send every 30 minutes to a printer outside the store network; it covers parcels already in the store, and new collection orders are paused. After that date the store picking application reads collections directly from the order services and the dependency is removed. The risk register carries it as R-13 [@res-assumptions].

The layered resilience view in the repository traces the six services through 23 applications, interfaces, infrastructure, locations and 17 suppliers [@res-handbook-15-7]. It is generated from the repository, so the mapping changes when the estate does.

@fig-online-ordering-layers shows the slice of that view for online ordering, the service with a four-hour tolerance.

```diagram
type: layered-view
id: fig-online-ordering-layers
title: "Online ordering, from the business service to technology"
alt: "In the business layer, the online ordering business service serves online customers. In the application layer, the checkout realizes it, served by the order services, which use payment authorization. In the technology layer, the primary cloud region serves the checkout and the order services, a warm standby region serves the order services, and the payment providers serve payment authorization."
elements:
  - {id: customer, layer: business, kind: Business actor, label: Online customer}
  - {id: service, layer: business, kind: Business service, label: Online ordering}
  - {id: checkout, layer: application, kind: Application component, label: Checkout}
  - {id: orders, layer: application, kind: Application component, label: Order services}
  - {id: payauth, layer: application, kind: Application service, label: Payment authorization}
  - {id: region, layer: technology, kind: Node, label: Primary cloud region}
  - {id: standby, layer: technology, kind: Node, label: Standby region}
  - {id: providers, layer: technology, kind: Technology service, label: Two payment providers}
relations:
  - {from: service, to: customer, kind: serving}
  - {from: checkout, to: service, kind: realization}
  - {from: orders, to: checkout, kind: serving}
  - {from: payauth, to: orders, kind: serving}
  - {from: region, to: orders, kind: serving}
  - {from: standby, to: orders, kind: serving}
  - {from: providers, to: payauth, kind: serving}
```

The physical layer of the repository's view adds the main distribution centre, an open vulnerability: stores can take over only about 30% of its peak online volume (see the dependencies below).

# Risk Assessment {#sec-risk_assessment}

Twelve severe but plausible scenarios were defined and each was exercised in a tabletop [@res-handbook-15-7]. The five that shaped the plan:

| Scenario | Services affected | Finding | Treatment |
| :--- | :--- | :--- | :--- |
| Loss of the primary data centre | All six | Seven important-service applications run only there | First data centre exit wave moves them to the primary cloud |
| Cloud region outage | Online ordering, click and collect | Order services in one region | Warm standby in a second region |
| Ransomware encrypting store systems | Store sales, replenishment, click and collect | Backup administration in the same directory as store systems | Separate recovery domain and immutable vault |
| Failure of the payment provider | Online ordering, store sales, refunds | One provider for every channel | Second payment provider |
| Loss of the main distribution centre | Online ordering, replenishment | Stores can pick about 30% of its peak online volume | Open: more ship-from-store capacity in each region |

: Scenarios that shaped the plan {#tbl-scenarios}

Nine vulnerabilities were found and placed on the roadmap [@res-handbook-15-7]; seven are remediated. The risk register carries them with scores, owners and treatments.

# Continuity Strategies {#sec-continuity_strategies}

Resilience tiers follow each service's tolerance; a multi-region redesign of all 23 applications was rejected as disproportionate [@res-handbook-15-7].

- **Online ordering and click and collect: warm standby.** After the first data centre exit wave, the order services run on the primary cloud with a scaled-down standby in a second region, promoted on failover. Click and collect also needs the store systems at hand-over, as described above.
- **Store sales and payment: every store is its own site.** Tills sell offline for a full trading day, proven for 12 hours in 20 stores on 8 October 2025, and forward sales when the network returns; payment is authorized by either of two providers.
- **Customer refunds: backup and restore, with a manual workaround.** Refunds queue in the order services and are paid when payment authorization returns; the call centre can issue a refund voucher.
- **Store replenishment and store systems: backup and restore.** Store servers are restored from the immutable vault; until then stores order by a manual list, which is the vulnerability still open.
- **Supplier payment: backup and restore.** A day's delay is within tolerance; payment files are re-run from the ERP.

Backups that a compromised production identity can delete protect against nothing in a ransomware attack [@res-handbook-15-6]. @fig-recovery-today shows the recovery path as the ransomware tabletop found it: the backup administrators sign in through a group in the same directory as the store accounts.

```diagram
type: deployment
id: fig-recovery-today
title: "Recovery path at the ransomware tabletop"
alt: "Store tills send sales to store servers, which authenticate against store accounts in the production identity directory and are backed up by the backup service in the data centre. Backup administrators sign in through a backup admin group in the same production directory, and the backup service writes copies to backup disks that can be deleted."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/recovery.yaml
view: {as_of: today, level: 3}
```

@fig-recovery-target shows the path after the change recorded in decision record 0002: backup administration moves to a separate recovery domain with phishing-resistant sign-in, and copies go to an immutable vault with a retention lock.

```diagram
type: deployment
id: fig-recovery-target
title: "Recovery path with the separate recovery domain"
alt: "Store tills send sales to store servers, which authenticate against store accounts in the production identity directory and are backed up by the backup service. Backup administrators sign in to a recovery identity in a separate recovery domain in the primary cloud with a hardware key, and administer the backup service from there; the backup service writes copies to an immutable vault with a 35-day retention lock."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/recovery.yaml
view: {level: 3}
```

# Recovery Procedures {#sec-recovery_procedures}

**Declaration.** The crisis lead declares a disruption of an important business service when the service is outside its normal operation and its owner cannot name a recovery time inside its tolerance. The declaration starts the clock that the test records measure.

**Store systems after ransomware.** @fig-restore shows the restore: the recovery domain is used because the production directory is presumed compromised. Stores sell offline throughout.

```diagram
type: sequence
id: fig-restore
title: "Restoring store systems from the immutable vault"
alt: "The recovery administrator signs in to the backup service from the recovery domain with a hardware key and asks for the last clean restore point, which the backup service reads from the immutable vault; the backup service returns the last clean point, and the administrator restores the store servers into a clean network segment, which report that their checks pass."
participants:
  - id: admin
    kind: person
    label: Recovery administrator
  - id: backup
    kind: container
    label: Backup service
  - id: vault
    kind: database
    label: Immutable vault
  - id: stores
    kind: container
    label: Store servers
messages:
  - from: admin
    to: backup
    label: Sign in from recovery domain
  - from: backup
    to: vault
    label: Read restore points
  - from: vault
    to: backup
    label: Points before infection
    kind: reply
  - from: backup
    to: admin
    label: Last clean point
    kind: reply
  - from: admin
    to: stores
    label: Restore into clean segment
  - from: stores
    to: admin
    label: Restored; checks pass
    kind: reply
```

| Step | Objective | Measured on 2025-06-18 |
| :--- | :--- | :--- |
| Declare; isolate store networks; stores to offline sales | 30 min | 25 min |
| Sign in to the recovery domain; choose the last clean point | 30 min | 40 min |
| Restore the servers of 180 stores into a clean segment, in nine batches of 20 | 8 h | 7 h 10 min |
| Rebuild store accounts; reconnect stores (40 in the test) | 2 h | 1 h 25 min |
| Store operations confirms ordering and receiving | 1 h | 20 min |
| Total | 12 h | 10 h 00 min: pass |

: Store systems restore, objective and measured {#tbl-restore-steps}

The measured times are illustrative [@res-assumptions]. The test has two limits: 140 stores were not reconnected, and Vantmoor's 40 stores were left out because their old tills are replaced during 2026. The next test, in June 2026, covers both. The change was in place before this test, which then succeeded within tolerance [@res-handbook-a5].

**Order services failover.** Promote the standby database in the second region, scale out the standby services, move traffic in global DNS and run order smoke tests. A first test on 2025-04-23, before the data centre exit wave, took about seven hours and failed; the repeat on 2025-11-12 recovered the order services in 50 minutes and online ordering as a whole, with its smoke tests, in 2 hours 50 minutes [@res-assumptions].

# Roles and Communication {#sec-roles_and_communication}

| Role | Responsibility |
| :--- | :--- |
| Crisis lead (chief operating officer) | Declares the disruption; decides on customer communication |
| Incident commander (head of infrastructure) | Runs the technical recovery and records the measured times |
| Chief information security officer | Leads the response when the scenario is an attack; decides when production identity is trusted again |
| Service owners | Run the manual workarounds: offline sales, refund vouchers, manual replenishment lists |
| Chief risk officer | Tells the regulator and the board; keeps the evidence |

: Roles during a disruption {#tbl-roles}

| When | Who | Message |
| :--- | :--- | :--- |
| Within 30 min | Store operations to all stores | Switch to offline sales; what to tell customers |
| At declaration | Crisis lead to executives | Services affected, expected recovery against tolerance |
| Within 4 h | Customer service, website banner | What customers can and cannot do |
| As the regulation requires | Chief risk officer to the regulator | Major incident notification |
| Within 10 working days | Head of infrastructure | Incident report with measured times against tolerance |

: Communication timeline {#tbl-communication}

# Dependencies {#sec-dependencies}

| Dependency | Used by | If it fails during recovery |
| :--- | :--- | :--- |
| Recovery domain | Every restore after an attack | Sealed break-glass credentials held by the chief information security officer |
| Primary cloud provider | Order services, vault, recovery domain | Warm standby in a second region; exit plan for the provider |
| Two payment providers | Online ordering, store sales, refunds | Each provider takes the full load; tested quarterly |
| Store systems | Replenishment, click and collect at hand-over | Manual lists; collection list printed outside the store network |
| Main distribution centre | Online ordering, replenishment | Open vulnerability: stores can pick about 30% of its peak online volume |
| 17 mapped suppliers | All six services | Contract clauses for notification and recovery; tested in two scenarios |

: Dependencies of the recovery {#tbl-dependencies}

# Exercising and Testing {#sec-exercising_and_testing}

Tabletop exercises covered all twelve scenarios; technical tests covered failover of the order services and restoration of store systems from isolated backups [@res-handbook-15-7]. The latest result per service is below.

<!-- bcdr-tests -->

Two services are marked partial. Click and collect passed the failover of its order services, but its hand-over without store systems has not been tested; the test is planned for April 2026. For store replenishment, store servers were restored within their objective, but replenishment relied on manual lists that missed fresh products in two test stores [@res-assumptions]. Offline replenishment is one of the two vulnerabilities still open.

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every test, after every incident that invoked it, when a service's tolerance changes and when a dependency changes hosting or supplier. The services, tolerances and tests are reviewed by the board each year, and the resilience self-assessment records each vulnerability with its evidence [@res-handbook-a5].

Tier 1 services are tested twice a year and the others once [@res-assumptions]. A failed test is reported to the chief risk officer within a week, with a treatment and a date for the repeat.

# Related Documents {#sec-references}

- *Decision record 0002*: why recovery administration left the production directory.
- *Threat Model: Backup and Recovery Path*: the threats to the restore this plan depends on.
- *Risk Register*: scores, owners and due dates of the open items.
