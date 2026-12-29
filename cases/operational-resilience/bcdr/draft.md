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
      changes: "Every dependency compared with the services that use it, for recovery time and recovery point: click and collect also depends on store systems, and online ordering on the legacy ERP (both results changed from pass to partial); the legacy ERP added as a shared dependency; NIS2 incident notification added; recovery point of store replenishment relaxed from 1 to 24 hours"
---

# Scope and Context {#sec-scope_and_context}

This plan covers the six important business services of Quillmere Retail Group, including the acquired Vantmoor stores: online ordering, store sales and payment, click and collect, customer refunds, store replenishment and supplier payment [@res-handbook-15-7]. It covers the shared technology they depend on (order services, payment authorization, store systems and the legacy ERP) and the recovery path that restores them after a destructive attack.

Quillmere is an important entity under NIS2, as the provider of an online marketplace, and Article 21 asks it for business continuity and disaster recovery [@res-nis2]. The national measures apply from 1 January 2026 [@res-assumptions]. For those duties the board set an impact tolerance per important business service; a tolerance is the board's own choice, not a legal term. The method identifies important business services, sets impact tolerances, maps dependencies, tests against severe but plausible scenarios and remediates vulnerabilities [@res-handbook-15-7]. The board borrowed it from the rules for financial firms, such as the FCA's PS21/3, which uses the same steps [@res-fca-ps21-3].

The plan is written for three readers: the chief risk officer, who presents the self-assessment to the board; the head of infrastructure, who runs the tests; and the business owners, who own the workarounds when technology fails. It replaces the per-application disaster recovery plans as the reference for the six services; those plans remain for the applications themselves.

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Each service's impact tolerance was set in workshops with its business owner from the harm to customers, not from what the systems could do: four hours for online ordering and two hours for store sales, with offline point-of-sale [@res-handbook-15-7]. The tolerance is the maximum tolerable period of disruption, and every service's own recovery objective sits inside it. Two dependencies do not. Click and collect tolerates 8 hours, but the store systems it needs are restored in 12. Online ordering tolerates 4 hours, but the stock figures of the distribution centres come from the legacy ERP, which is recovered in 10.

<!-- bcdr-bia -->

The tolerances other than online ordering and store sales, and all recovery objectives, are illustrative [@res-assumptions]. The four shared dependencies are listed as their own rows, because every service that uses them inherits their recovery time and their recovery point unless it has a workaround. The January 2026 review compared both for every pair in the table.

**The click and collect gap.** The order services recover in 1 hour, so customers can place collection orders again well inside the tolerance. Handing them over needs the store servers, which hold the shelf location of each parcel. After ransomware on store systems a store could be without them for 12 hours, 4 hours beyond the tolerance. The restored servers are also up to a day old, because they are backed up each night, so they do not know where the last day's parcels are. The orders themselves are safe in the order services, with a recovery point of 5 minutes. Until 30 June 2026 the workaround is a collection list that the order services send every 30 minutes to a printer outside the store network. It gives the order number and the customer's name; the order number is also on the parcel's label, so staff can find it without the shelf location. The list covers parcels already in the store, and new collection orders are paused. After that date the store picking application reads collections and shelf locations directly from the order services, and both gaps close. The risk register carries them as R-13 [@res-assumptions].

**The legacy ERP.** The first data centre exit wave moved the seven applications that ran only in the owned data centre, but not the ERP behind them. The mapping had recorded it as an interface of those applications and not as a dependency of a service, so nobody asked how fast it recovers. It stays in the data centre until it is switched off, planned for May 2028, and three services need it. A standby copy at the colocated secondary site receives the database logs every 15 minutes and was brought into service in 8 hours 30 minutes in the test of 17 September 2025.

| Service | What it needs from the ERP | If the ERP is lost |
| :--- | :--- | :--- |
| Supplier payment | Approved invoices and the payment run | Within tolerance: the run is repeated on the standby copy |
| Store replenishment | Purchase orders and distribution centre stock | Within tolerance: one nightly calculation starts late |
| Online ordering | Stock changes of the four distribution centres, which the stock interface captures from the ERP's stock ledger | **Outside tolerance.** The figures count as stale after 5 minutes and are no longer promised, so only store stock is sold until the standby copy runs. New orders wait in a queue and are not lost |

: What still depends on the legacy ERP [@res-assumptions] {#tbl-erp-dependency}

The gap in online ordering closes in two steps. By 29 May 2026 the warehouse management system can publish its own stock movements when the ERP cannot, a switch that has to work within 3 hours. In September 2026 the first slice of the ERP replacement moves the stock ledger out of the ERP. The risk register carries it as R-14.

**The recovery point of replenishment.** It was 1 hour, which store servers backed up each night cannot meet. The supply chain director accepted 24 hours instead of asking for hourly backups. Replenishment is calculated once a night from the stock events, which stay on the event stream for 30 days, so a lost day of store data is replayed before the next calculation.

The layered resilience view in the repository traces the six services through 23 applications, interfaces, infrastructure, locations and 17 suppliers [@res-handbook-15-7]. It is generated from the repository, so the mapping changes when the estate does.

@fig-online-ordering-layers shows the slice of that view for online ordering, the service with a four-hour tolerance.

```diagram
type: layered-view
id: fig-online-ordering-layers
title: "Online ordering, from the business service to technology"
alt: "In the business layer, the online ordering business service serves online customers. In the application layer, the checkout realizes it, served by the order services, which use payment authorization and take distribution centre stock from the legacy ERP. In the technology layer, the primary cloud region serves the checkout and the order services, a warm standby region serves the order services, the payment providers serve payment authorization, and the owned data centre serves the legacy ERP."
elements:
  - {id: customer, layer: business, kind: Business actor, label: Online customer}
  - {id: service, layer: business, kind: Business service, label: Online ordering}
  - {id: checkout, layer: application, kind: Application component, label: Checkout}
  - {id: orders, layer: application, kind: Application component, label: Order services}
  - {id: payauth, layer: application, kind: Application service, label: Payment authorization}
  - {id: erp, layer: application, kind: Application component, label: Legacy ERP}
  - {id: dc, layer: technology, kind: Node, label: Owned data centre}
  - {id: region, layer: technology, kind: Node, label: Primary cloud region}
  - {id: standby, layer: technology, kind: Node, label: Standby region}
  - {id: providers, layer: technology, kind: Technology service, label: Two payment providers}
relations:
  - {from: service, to: customer, kind: serving}
  - {from: checkout, to: service, kind: realization}
  - {from: orders, to: checkout, kind: serving}
  - {from: payauth, to: orders, kind: serving}
  - {from: erp, to: orders, kind: serving}
  - {from: dc, to: erp, kind: serving}
  - {from: region, to: orders, kind: serving}
  - {from: standby, to: orders, kind: serving}
  - {from: providers, to: payauth, kind: serving}
```

The physical layer of the repository's view adds the main distribution centre, an open vulnerability: stores can take over only about 30% of its peak online volume (see the dependencies below).

# Risk Assessment {#sec-risk_assessment}

Twelve severe but plausible scenarios were defined and each was exercised in a tabletop [@res-handbook-15-7]. The five that shaped the plan:

| Scenario | Services affected | Finding | Treatment |
| :--- | :--- | :--- | :--- |
| Loss of the primary data centre | All six | Seven important-service applications run only there, beside the ERP | First data centre exit wave moved the seven to the primary cloud; the ERP stays until May 2028 (R-14) |
| Cloud region outage | Online ordering, click and collect | Order services in one region | Warm standby in a second region |
| Ransomware encrypting store systems | Store sales, replenishment, click and collect | Backup administration in the same directory as store systems | Separate recovery domain and immutable vault |
| Failure of the payment provider | Online ordering, store sales, refunds | One provider for every channel | Second payment provider |
| Loss of the main distribution centre | Online ordering, replenishment | Stores can pick about 30% of its peak online volume | Open: more ship-from-store capacity in each region |

: Scenarios that shaped the plan {#tbl-scenarios}

Nine vulnerabilities were found and placed on the roadmap [@res-handbook-15-7]; seven are remediated. The risk register carries them with scores, owners and treatments.

# Continuity Strategies {#sec-continuity_strategies}

Resilience tiers follow each service's tolerance; a multi-region redesign of all 23 applications was rejected as disproportionate [@res-handbook-15-7].

- **Online ordering and click and collect: warm standby.** After the first data centre exit wave, the order services run on the primary cloud with a scaled-down standby in a second region, promoted on failover. Click and collect also needs the store systems at hand-over, as described above.
- **Store sales and payment: every store is its own site.** Tills sell offline for 2 hours within offline card limits, the store offline design, proven for 2 hours in 20 stores on 8 October 2025. They forward sales when the network returns, and either of two providers authorizes payment. During a longer restore of store servers, the tills reach payment authorization through the payment terminals' own network segment, which store isolation leaves connected [@res-assumptions].
- **Customer refunds: backup and restore, with a manual workaround.** Refunds queue in the order services and are paid when payment authorization returns; the call centre can issue a refund voucher.
- **Store replenishment and store systems: backup and restore.** Store servers are restored from the immutable vault; until then stores order by a manual list, which is the vulnerability still open.
- **Supplier payment: backup and restore.** A day's delay is within tolerance; payment files are re-run from the ERP or its standby copy.
- **Legacy ERP: warm standby at the colocated secondary site.** Its backups go to the immutable vault as well, because log shipping copies corruption as faithfully as data. Moving the ERP to the cloud for its last two years was rejected: it would cost a migration of its own and delay the replacement that removes the dependency.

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

**Store systems after ransomware.** @fig-restore shows the restore: the recovery domain is used because the production directory is presumed compromised. Tills sell offline for the first 2 hours, then through the payment segment until the store servers return.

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
| Chief information security officer | Leads the response when the scenario is an attack; decides when production identity is trusted again; sends the NIS2 notifications |
| Service owners | Run the manual workarounds: offline sales, refund vouchers, manual replenishment lists |
| Chief risk officer | Tells the board; keeps the evidence for the self-assessment |

: Roles during a disruption {#tbl-roles}

| When | Who | Message |
| :--- | :--- | :--- |
| Within 30 min | Store operations to all stores | Switch to offline sales; what to tell customers |
| At declaration | Crisis lead to executives | Services affected, expected recovery against tolerance |
| Within 30 min of declaration, then every hour | Customer service, website, app and store notices | What customers can and cannot do, and when the next update comes |
| Within 24 hours of awareness; 72 hours; one month after the notification | Chief information security officer to the national CSIRT or competent authority | For a significant incident: NIS2 early warning, incident notification and final report (Directive (EU) 2022/2555, Article 23) [@res-nis2] |
| Within 10 working days | Head of infrastructure | Incident report with measured times against tolerance |

: Communication timeline {#tbl-communication}

# Dependencies {#sec-dependencies}

| Dependency | Used by | If it fails during recovery |
| :--- | :--- | :--- |
| Recovery domain | Every restore after an attack | Sealed break-glass credentials held by the chief information security officer |
| Primary cloud provider | Order services, vault, recovery domain | Warm standby in a second region; exit plan for the provider |
| Two payment providers | Online ordering, store sales, refunds | Each provider takes the full load; tested quarterly |
| Store systems | Replenishment, click and collect at hand-over | Manual lists; collection list printed outside the store network |
| Legacy ERP | Supplier payment, replenishment, distribution centre stock for online ordering | Standby copy at the secondary site; orders queue in the cloud. Until the warehouse feed is ready, only store stock can be promised (R-14) |
| Main distribution centre | Online ordering, replenishment | Open vulnerability: stores can pick about 30% of its peak online volume |
| 17 mapped suppliers | All six services | Contract clauses for notification and recovery; tested in two scenarios |

: Dependencies of the recovery {#tbl-dependencies}

# Exercising and Testing {#sec-exercising_and_testing}

Tabletop exercises covered all twelve scenarios; technical tests covered failover of the order services and restoration of store systems from isolated backups [@res-handbook-15-7]. The latest result per service is below.

<!-- bcdr-tests -->

A result covers the scenario that was tested. A service is marked partial when a dependency or workaround it needs in a severe scenario was not tested, or fell short in the test.

Three services are marked partial. Online ordering passed the failover for the loss of a cloud region in 2 hours 50 minutes. Losing the ERP has been tested only for the ERP itself and for supplier payment, and the switch to the warehouse feed is tested in May 2026. Click and collect passed the failover of its order services, but its hand-over without store systems has not been tested; the test is planned for April 2026. For store replenishment, store servers were restored within their objective, but replenishment relied on manual lists that missed fresh products in two test stores [@res-assumptions]. Offline replenishment is one of the two vulnerabilities still open.

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every test, after every incident that invoked it, when a service's tolerance changes and when a dependency changes hosting or supplier. The services, tolerances and tests are reviewed by the board each year, and the resilience self-assessment records each vulnerability with its evidence [@res-handbook-a5].

Tier 1 services are tested twice a year and the others once [@res-assumptions]. A failed test is reported to the chief risk officer within a week, with a treatment and a date for the repeat.

# Related Documents {#sec-references}

- *Decision record 0002*: why recovery administration left the production directory.
- *Threat Model: Backup and Recovery Path*: the threats to the restore this plan depends on.
- *Risk Register*: scores, owners and due dates of the open items.
