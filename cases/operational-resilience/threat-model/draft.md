# Threat Model: Backup and Recovery Path

*STRIDE analysis of how the important business services are restored after a destructive attack*

2026-01-30
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the path by which Quillmere restores the systems behind its important business services after a destructive cyber attack: the backup administrators, the recovery domain, the backup service, the immutable vault, the catalogue and audit log, the store servers that are backed up and the production directory they use. It was first drawn after the ransomware tabletop of 20 February 2025, which found that backup administration used the same directory as store systems, so an attacker who compromised the directory could delete the backups [1].

Version 1.1.0 rated the path after the change recorded in decision record 0002. Version 1.2.0 brings the open items up to the risk register review of January 2026. Likelihood and impact are illustrative ratings [2].

<a id="sec-method"></a>

## Method

1. Draw the data flow of the recovery path, with its trust boundaries ([Figure 1](#fig-dfd)).
2. For each element, ask the STRIDE questions that apply to its kind: processes face all six; stores face tampering, repudiation, information disclosure and denial of service; external parties face spoofing and repudiation.
3. Rate each threat's likelihood and impact on three levels; the risk level is their product.
4. Map each threat to a mitigation and to the control framework's areas [3].
5. Record the residual rating, the status and the owner.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets of the recovery path

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Backup copies of store servers and the order services | Confidential | The only way back after ransomware; they hold staff and customer data |
| Recovery credentials | Secret | Whoever holds them can delete or restore everything |
| Catalogue of restore points | Internal | Decides which point is restored |
| Audit log of recovery actions | Internal | Evidence for the self-assessment and for any investigation |

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the elements of the recovery path. The recovery domain is a separate trust boundary: nothing in production authenticates into it.

<a id="fig-dfd"></a>

![The backup administrator signs in with a hardware key to the recovery identity, which opens an administrative session on the backup service. In production, the production directory authenticates the store servers, which send their backup stream to the backup service. Inside the recovery domain the backup service writes locked copies to the immutable vault, reads them back for a restore, and records restore points and audit events in the catalogue and audit log.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Backup and recovery data flow

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

- **Production to recovery domain**: the decisive boundary. Production identities have no account, trust or network path into the recovery domain; store servers can only push their backup stream to the agent endpoint [1].
- **Administrator to recovery domain**: administrators sign in from privileged access workstations with hardware security keys; there is no password sign-in.
- **Recovery domain to vault**: the vault's retention lock is enforced by the storage itself, so not even a recovery administrator can shorten it.
- **Inside production**: the production directory authenticates store servers and staff; its compromise is assumed in the ransomware scenario.

The recovery domain is a logical boundary. The backup servers stay in the data centre and the vault in the primary cloud, both administered only from the recovery domain. The continuity plan's deployment views draw them in those physical zones.

<a id="sec-threats"></a>

# Threats

Each threat is rated with three levels of likelihood and impact; the risk level is their product: 1 to 2 is low, 3 to 4 is medium and 6 to 9 is high.

<a id="tbl-threats"></a>**Table 2.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Backup admin | S | Phished administrator credentials are used to sign in to the recovery domain | Medium | High | High | Hardware security keys only; no password sign-in; privileged access workstations | Mitigated | Low |
| T-03 | 1. Recovery identity | S | An attacker in production signs in to the recovery domain through a trust or a shared account | Medium | High | High | No trust between the domains; no account exists in both; the standard forbids it | Mitigated | Low |
| T-08 | 1. Recovery identity | E | A production administrator gains rights in the recovery domain | Medium | High | High | Separate administrator population; quarterly access review by the chief information security officer | Mitigated | Low |
| T-10 | 2. Backup service | T | An attacker shortens retention so that copies expire | Medium | High | High | Retention lock in compliance mode: nobody can shorten it before it expires | Mitigated | Low |
| T-12 | 2. Backup service | I | Backup data is read by someone who compromised production | Medium | High | High | Copies encrypted with keys held in the recovery domain | Mitigated | Low |
| T-13 | 2. Backup service | D | Ransomware encrypts the backup servers themselves | Medium | High | High | Backup servers are not joined to the production directory and are managed only from the recovery domain; rebuilt from code | Mitigated | Low |
| T-14 | 2. Backup service | E | The backup service account holds administrator rights in production | High | High | High | Service account moved to the recovery domain with push-only agent rights | Mitigated | Low |
| T-15 | D1 Immutable vault | T | Copies are deleted or overwritten | High | High | High | Immutable vault with a 35-day retention lock | Mitigated | Low |
| T-18 | D1 Immutable vault | D | The attacker was inside longer than the retention lock | Medium | High | High | Monthly copy kept for 12 months under its own lock; dwell time measured in every incident | Accepted | Medium |
| T-24 | 3. Store servers | T | Malware on store servers is backed up and restored with them | Medium | High | High | Restore points scanned on all 180 Quillmere store servers since 24 October 2025 and checked by hand for Vantmoor; the last clean point chosen before restoring | Mitigated | Low |
| T-27 | 3. Store servers | D | Store servers are encrypted and stores cannot order or receive stock | Medium | High | High | Tills sell offline for 2 hours and then reach payment authorization through the payment segment; servers restored from the vault within 12 hours | Accepted | Medium |
| T-29 | Directory | S | The production directory is compromised and its administrators impersonated | Medium | High | High | Production identity cannot reach the recovery domain or the vault (the tabletop finding) | Mitigated | Low |
| T-04 | 1. Recovery identity | T | A single administrator changes the recovery domain's sign-in policy | Low | High | Medium | Policy changes need two administrators and raise an alert | Mitigated | Low |
| T-07 | 1. Recovery identity | D | The recovery domain is unavailable during a crisis | Low | High | Medium | Break-glass credentials sealed and held by the chief information security officer; tested twice a year | Mitigated | Low |
| T-17 | D1 Immutable vault | I | Copies are read outside the retailer | Low | High | Medium | Encryption with keys the retailer holds; private endpoint only | Mitigated | Low |
| T-19 | D2 Catalogue, audit log | T | The catalogue is changed so that a restore picks an infected point | Low | High | Medium | Restore points marked clean only by the malware scan; catalogue rebuildable from vault metadata | Mitigated | Low |
| T-22 | D2 Catalogue, audit log | D | The catalogue is lost with the backup servers | Low | High | Medium | Rebuild the catalogue from vault metadata; procedure written but not yet tested (test moved to 31 March 2026) | Open | Medium |
| T-28 | 3. Store servers | E | An attacker escalates from a store server to the backup agent | Low | High | Medium | Agent runs with least privilege and can only push | Mitigated | Low |
| T-30 | Directory | R | Directory changes made by the attacker are not attributable | Medium | Medium | Medium | Directory changes logged to the security monitoring | Mitigated | Low |
| T-02 | Backup admin | R | An administrator denies deleting a restore point | Low | Medium | Low | Every action logged to the audit log and the security monitoring; deletion needs a second administrator | Mitigated | Low |
| T-05 | 1. Recovery identity | R | Recovery sign-ins cannot be attributed to a person | Low | Medium | Low | Named accounts only; sign-in events to the audit log | Mitigated | Low |
| T-06 | 1. Recovery identity | I | Recovery account names and roles leak from the production directory | Low | Medium | Low | Recovery accounts are not mirrored in production; names follow no production pattern | Mitigated | Low |
| T-09 | 2. Backup service | S | A forged agent sends a poisoned backup stream | Low | Medium | Low | Agents enrolled with certificates issued by the recovery domain | Mitigated | Low |
| T-11 | 2. Backup service | R | Changes to backup jobs are not attributable | Low | Medium | Low | Job changes logged with the administrator's identity | Mitigated | Low |
| T-16 | D1 Immutable vault | R | Attempts to delete copies leave no trace | Low | Medium | Low | Provider logs of the vault forwarded to the audit log | Mitigated | Low |
| T-20 | D2 Catalogue, audit log | R | The audit log is altered to hide an action | Low | Medium | Low | Audit log written once and copied to the security monitoring | Mitigated | Low |
| T-21 | D2 Catalogue, audit log | I | The catalogue reveals which systems are backed up and when | Low | Low | Low | Access limited to recovery administrators | Mitigated | Low |
| T-23 | 3. Store servers | S | A compromised store server impersonates another to the backup service | Low | Medium | Low | Agent certificate per server | Mitigated | Low |
| T-25 | 3. Store servers | R | Changes on store servers cannot be traced after a restore | Low | Low | Low | Server logs shipped to the security monitoring | Mitigated | Low |
| T-26 | 3. Store servers | I | Staff data on store servers leaks during a restore | Low | Medium | Low | Restores only into a clean isolated segment | Mitigated | Low |

<a id="sec-coverage"></a>

## Coverage per element

Every element of [Figure 1](#fig-dfd) was examined for every STRIDE category that applies to its kind. A dash means the category does not apply to that kind of element.

<a id="tbl-coverage"></a>**Table 3.** STRIDE coverage per element

| Element | S | T | R | I | D | E |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Backup administrator (external) | T-01 | – | T-02 | – | – | – |
| 1. Recovery identity | T-03 | T-04 | T-05 | T-06 | T-07 | T-08 |
| 2. Backup service | T-09 | T-10 | T-11 | T-12 | T-13 | T-14 |
| 3. Store servers | T-23 | T-24 | T-25 | T-26 | T-27 | T-28 |
| D1 Immutable vault | – | T-15 | T-16 | T-17 | T-18 | – |
| D2 Catalogue and audit log | – | T-19 | T-20 | T-21 | T-22 | – |
| Production directory (external) | T-29 | – | T-30 | – | – | – |

<a id="sec-mitigations"></a>

# Mitigations

Mitigations are grouped by area of the common control framework, which maps every obligation to shared controls [3].

<a id="tbl-mitigations"></a>**Table 4.** Mitigations by control area

| Control area | Mitigation | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Identity and access | Separate recovery domain; hardware keys; privileged access workstations; two administrators for policy changes and deletions; quarterly access review; recovery accounts not mirrored in production; catalogue open to recovery administrators only | T-01, T-03, T-04, T-06, T-08, T-21, T-29 | Chief information security officer |
| Data protection | Immutable vault with a retention lock; encryption with keys held in the recovery domain; private endpoints | T-10, T-12, T-15, T-17 | Head of infrastructure |
| System security | Backup servers outside the production directory, rebuilt from code; push-only agents with certificates | T-09, T-13, T-14, T-23, T-28 | Head of infrastructure |
| Logging and monitoring | Audit log written once; audit, store server and directory logs forwarded to the security monitoring | T-02, T-05, T-11, T-16, T-20, T-25, T-30 | Security operations |
| Recovery | Malware scan of restore points, with Vantmoor's checked by hand; restores into a clean segment; break-glass credentials; rebuild of the catalogue from vault metadata, not yet tested | T-07, T-19, T-22, T-24, T-26 | Head of infrastructure |
| Continuity | Offline store sales for 2 hours, then the payment segment; monthly long-term copy | T-18, T-27 | Store operations, head of infrastructure |

The change became a standard for all important services, "recovery administration is isolated from production identity", and was added to the combined architecture and security checklist and, where possible, to the landing zone policies [1].

<a id="sec-residual_risk"></a>

# Residual Risk

The matrix places each threat by likelihood and impact. An open mitigation keeps its residual rating until it closes.

<a id="tbl-risk-matrix"></a>**Table 5.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | — | T-14, T-15 |
| Medium | — | T-30 | T-01, T-03, T-08, T-10, T-12, T-13, T-18, T-24, T-27, T-29 |
| Low | T-21, T-25 | T-02, T-05, T-06, T-09, T-11, T-16, T-20, T-23, T-26 | T-04, T-07, T-17, T-19, T-22, T-28 |

Three residual risks remain medium:

<a id="tbl-residual"></a>**Table 6.** Residual risks that remain medium

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-18 dwell time beyond the lock | An attacker who waits longer than 35 days reaches only infected copies in the short-term vault | Chief information security officer | Accepted, with a monthly copy kept for 12 months |
| T-22 catalogue lost | The rebuild from vault metadata is written but untested; the test set for 2025-12-31 was missed | Head of infrastructure | Open; test by 2026-03-31 |
| T-27 store servers encrypted | Restore takes about ten hours, inside its objective. Tills sell offline for 2 hours, then through the payment segment | Store operations | Accepted; offline replenishment is a separate vulnerability |

T-24 left this table in version 1.2.0. The scan reached the servers of all 180 Quillmere stores on 24 October 2025, and Vantmoor's restore points are checked by hand until its stores join the standard profile. The dates are illustrative [2].

<a id="sec-assumptions"></a>

# Assumptions and Out of Scope

- The production directory is presumed compromised in every ransomware scenario.
- The immutable vault's provider enforces the retention lock as documented; the provider's own security is governed by its contract.
- The order services' warm standby and its replication are covered by the continuity plan, not by this model: replication copies corruption, so only the vault protects against it.
- Insider threats by two colluding recovery administrators are not modelled.

<a id="sec-validation"></a>

# Validation

Security architecture reviewed the diagram and the threat list with the infrastructure team and the chief architect. The store systems restore test of 18 June 2025, run from the recovery domain with production identity treated as compromised, is the evidence for T-03, T-13, T-15 and T-29 [1]. The model is reviewed after every restore test, when the vault or the recovery domain changes, and after any security incident that touches backups.

<a id="sec-references"></a>

# Related Documents

- *Decision record 0002*: the separate recovery domain this model rates.
- *Operational Resilience Plan*: the restore procedure and its measured times.
- *Risk Register*: residual risks carried as R-11 and T-01.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.5: Responding to a Resilience Finding*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
2. DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 15.5: Control Frameworks and Compliance Mapping*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
