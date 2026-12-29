---
title: "Threat Model: Backup and Recovery Path"
subtitle: "STRIDE analysis of how the important business services are restored after a destructive attack"
doc_type: "threat-model"
system: "Backup and recovery path for the important business services"
version: "1.2.0"
language: "en"
date: "2026-01-30"
diagram_style: "classic"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Chief information security officer"
  reviewers:
    - "Chief architect"
    - "Head of infrastructure"
  approvers:
    - "Chief risk officer"
  history:
    - version: "1.0.0"
      date: "2025-03-07"
      author: "Security architecture"
      changes: "Model of the recovery path as the ransomware tabletop found it; twelve threats rated high, led by T-14 and T-15 (9) and the tabletop finding T-29"
    - version: "1.1.0"
      date: "2025-06-27"
      author: "Security architecture"
      changes: "Re-rated after the separate recovery domain and the immutable vault; store systems restore test evidence"
    - version: "1.2.0"
      date: "2026-01-30"
      author: "Security architecture"
      changes: "T-24 residual low after the scan reached all 180 Quillmere stores on 24 October 2025; Vantmoor restore points checked by hand; T-22 test moved to 31 March 2026; store offline design of 2 hours in T-27"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the path by which Quillmere restores the systems behind its important business services after a destructive cyber attack: the backup administrators, the recovery domain, the backup service, the immutable vault, the catalogue and audit log, the store servers that are backed up and the production directory they use. It was first drawn after the ransomware tabletop of 20 February 2025, which found that backup administration used the same directory as store systems, so an attacker who compromised the directory could delete the backups [@res-handbook-a5].

Version 1.1.0 rated the path after the change recorded in decision record 0002. Version 1.2.0 brings the open items up to the risk register review of January 2026. Likelihood and impact are illustrative ratings [@res-assumptions].

## Method {#sec-method}

1. Draw the data flow of the recovery path, with its trust boundaries (@fig-dfd).
2. For each element, ask the STRIDE questions that apply to its kind: processes face all six; stores face tampering, repudiation, information disclosure and denial of service; external parties face spoofing and repudiation.
3. Rate each threat's likelihood and impact on three levels; the risk level is their product.
4. Map each threat to a mitigation and to the control framework's areas [@res-handbook-15-5].
5. Record the residual rating, the status and the owner.

## Assets {#sec-assets}

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Backup copies of store servers and the order services | Confidential | The only way back after ransomware; they hold staff and customer data |
| Recovery credentials | Secret | Whoever holds them can delete or restore everything |
| Catalogue of restore points | Internal | Decides which point is restored |
| Audit log of recovery actions | Internal | Evidence for the self-assessment and for any investigation |

: Assets of the recovery path {#tbl-assets}

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the elements of the recovery path. The recovery domain is a separate trust boundary: nothing in production authenticates into it.

```diagram
type: dataflow
id: fig-dfd
title: "Backup and recovery data flow"
alt: "The backup administrator signs in with a hardware key to the recovery identity, which opens an administrative session on the backup service. In production, the production directory authenticates the store servers, which send their backup stream to the backup service. Inside the recovery domain the backup service writes locked copies to the immutable vault, reads them back for a restore, and records restore points and audit events in the catalogue and audit log."
elements:
  - {id: admin, kind: external, label: "Backup admin", at: [1, 1]}
  - {id: recid, kind: process, label: "1. Recovery identity", at: [1, 2]}
  - {id: storesrv, kind: process, label: "3. Store servers", at: [0, 1]}
  - {id: backup, kind: process, label: "2. Backup service", at: [0, 2]}
  - {id: vault, kind: store, label: "D1 Immutable vault", at: [0, 3]}
  - {id: dir, kind: external, label: "Directory", at: [0, 0]}
  - {id: catalog, kind: store, label: "D2 Catalogue, audit log", at: [1, 3]}
boundaries:
  - {id: recovery, label: "Recovery domain", contains: [recid, backup, vault, catalog]}
  - {id: production, label: "Production", contains: [storesrv, dir]}
relations:
  - {from: admin, to: recid, label: "sign-in"}
  - {from: recid, to: backup, label: "session"}
  - {from: dir, to: storesrv, label: "log-on"}
  - {from: storesrv, to: backup, label: "backups"}
  - {from: backup, to: vault, label: "copies"}
  - {from: vault, to: backup, label: "restore"}
  - {from: backup, to: catalog, label: "audit"}
```

# Trust Boundaries {#sec-trust_boundaries}

- **Production to recovery domain**: the decisive boundary. Production identities have no account, trust or network path into the recovery domain; store servers can only push their backup stream to the agent endpoint [@res-handbook-a5].
- **Administrator to recovery domain**: administrators sign in from privileged access workstations with hardware security keys; there is no password sign-in.
- **Recovery domain to vault**: the vault's retention lock is enforced by the storage itself, so not even a recovery administrator can shorten it.
- **Inside production**: the production directory authenticates store servers and staff; its compromise is assumed in the ransomware scenario.

The recovery domain is a logical boundary. The backup servers stay in the data centre and the vault in the primary cloud, both administered only from the recovery domain. The continuity plan's deployment views draw them in those physical zones.

# Threats {#sec-threats}

Each threat is rated with three levels of likelihood and impact; the risk level is their product: 1 to 2 is low, 3 to 4 is medium and 6 to 9 is high.

<!-- threat-table -->

## Coverage per element {#sec-coverage}

Every element of @fig-dfd was examined for every STRIDE category that applies to its kind. A dash means the category does not apply to that kind of element.

| Element | S | T | R | I | D | E |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Backup administrator (external) | T-01 | – | T-02 | – | – | – |
| 1. Recovery identity | T-03 | T-04 | T-05 | T-06 | T-07 | T-08 |
| 2. Backup service | T-09 | T-10 | T-11 | T-12 | T-13 | T-14 |
| 3. Store servers | T-23 | T-24 | T-25 | T-26 | T-27 | T-28 |
| D1 Immutable vault | – | T-15 | T-16 | T-17 | T-18 | – |
| D2 Catalogue and audit log | – | T-19 | T-20 | T-21 | T-22 | – |
| Production directory (external) | T-29 | – | T-30 | – | – | – |

: STRIDE coverage per element {#tbl-coverage}

# Mitigations {#sec-mitigations}

Mitigations are grouped by area of the common control framework, which maps every obligation to shared controls [@res-handbook-15-5].

| Control area | Mitigation | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Identity and access | Separate recovery domain; hardware keys; privileged access workstations; two administrators for policy changes and deletions; quarterly access review; recovery accounts not mirrored in production; catalogue open to recovery administrators only | T-01, T-03, T-04, T-06, T-08, T-21, T-29 | Chief information security officer |
| Data protection | Immutable vault with a retention lock; encryption with keys held in the recovery domain; private endpoints | T-10, T-12, T-15, T-17 | Head of infrastructure |
| System security | Backup servers outside the production directory, rebuilt from code; push-only agents with certificates | T-09, T-13, T-14, T-23, T-28 | Head of infrastructure |
| Logging and monitoring | Audit log written once; audit, store server and directory logs forwarded to the security monitoring | T-02, T-05, T-11, T-16, T-20, T-25, T-30 | Security operations |
| Recovery | Malware scan of restore points, with Vantmoor's checked by hand; restores into a clean segment; break-glass credentials; rebuild of the catalogue from vault metadata, not yet tested | T-07, T-19, T-22, T-24, T-26 | Head of infrastructure |
| Continuity | Offline store sales for 2 hours, then the payment segment; monthly long-term copy | T-18, T-27 | Store operations, head of infrastructure |

: Mitigations by control area {#tbl-mitigations}

The change became a standard for all important services, "recovery administration is isolated from production identity", and was added to the combined architecture and security checklist and, where possible, to the landing zone policies [@res-handbook-a5].

# Residual Risk {#sec-residual_risk}

The matrix places each threat by likelihood and impact. An open mitigation keeps its residual rating until it closes.

<!-- risk-matrix -->

Three residual risks remain medium:

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-18 dwell time beyond the lock | An attacker who waits longer than 35 days reaches only infected copies in the short-term vault | Chief information security officer | Accepted, with a monthly copy kept for 12 months |
| T-22 catalogue lost | The rebuild from vault metadata is written but untested; the test set for 2025-12-31 was missed | Head of infrastructure | Open; test by 2026-03-31 |
| T-27 store servers encrypted | Restore takes about ten hours, inside its objective. Tills sell offline for 2 hours, then through the payment segment | Store operations | Accepted; offline replenishment is a separate vulnerability |

: Residual risks that remain medium {#tbl-residual}

T-24 left this table in version 1.2.0. The scan reached the servers of all 180 Quillmere stores on 24 October 2025, and Vantmoor's restore points are checked by hand until its stores join the standard profile. The dates are illustrative [@res-assumptions].

# Assumptions and Out of Scope {#sec-assumptions}

- The production directory is presumed compromised in every ransomware scenario.
- The immutable vault's provider enforces the retention lock as documented; the provider's own security is governed by its contract.
- The order services' warm standby and its replication are covered by the continuity plan, not by this model: replication copies corruption, so only the vault protects against it.
- Insider threats by two colluding recovery administrators are not modelled.

# Validation {#sec-validation}

Security architecture reviewed the diagram and the threat list with the infrastructure team and the chief architect. The store systems restore test of 18 June 2025, run from the recovery domain with production identity treated as compromised, is the evidence for T-03, T-13, T-15 and T-29 [@res-handbook-a5]. The model is reviewed after every restore test, when the vault or the recovery domain changes, and after any security incident that touches backups.

# Related Documents {#sec-references}

- *Decision record 0002*: the separate recovery domain this model rates.
- *Operational Resilience Plan*: the restore procedure and its measured times.
- *Risk Register*: residual risks carried as R-11 and T-01.
