# Isolate recovery administration from production identity

2025-03-14
<a id="sec-context"></a>

# Context and Problem Statement

On 20 February 2025 the ransomware tabletop exercise found that backup administration used the same directory as store systems, so an attacker who compromised the directory could delete the backups [1]. The finding was recorded as a vulnerability of three important business services (store sales and payment, click and collect, store replenishment) and linked in the repository to the directory, the backup service and the store systems. It exceeded the cyber risk tolerance approved by the board [1].

The technical restore test of store systems is planned for June 2025, and the national NIS2 measures, for which the board set an impact tolerance per important business service, apply from 1 January 2026 [2]. How should backup and recovery be administered, so that a compromise of production identity cannot reach the copies the business needs to recover?

The forces:

- **Destructive attacks.** Ransomware is designed to destroy data and backups; recovery has to work when everything in production is presumed compromised [3].
- **One finding, many services.** Every important service that restores from backups has the same exposure; a fix for store systems alone would leave the others.
- **Operability.** Recovery administrators must still be able to act quickly in a crisis.

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- A compromised production directory cannot delete, change or read the backups.
- The fix is in place before the June 2025 restore test.
- It applies to every important business service, not only store systems.
- Recovery administrators can act within the tolerances during a crisis.
- Cost within the resilience budget.

<a id="sec-considered_options"></a>

# Considered Options

- Harden the backup administrators' accounts in the production directory
- Make the existing backup disks immutable and keep administration in production
- Move backup administration to a separate identity domain with immutable storage
- Replace backups with replication to a second site

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Move backup administration to a separate identity domain with immutable storage", because it is the only option in which no production identity, however privileged, can reach the copies. Backup administrators sign in to a separate recovery domain with hardware security keys from privileged access workstations; the backup service is administered only from there; copies are written to an immutable vault with a time-based retention lock that nobody can shorten [1].

The decision becomes a standard for all important services: **recovery administration is isolated from production identity** [1]. Because it remediates a regulatory vulnerability, the work is a mandatory item outside the portfolio ranking, funded from the resilience budget [4]. That budget opened in 2025, the second year of the strategy, and the work costs about EUR 0.6 million [2].

<a id="sec-consequences"></a>

## Consequences

- Good, because the ransomware scenario no longer ends with the backups gone: the restore works with production identity treated as compromised.
- Good, because one standard covers every important service, and teams find it in the checklist rather than in this record.
- Bad, because administrators hold a second set of credentials and workstations, and the recovery domain must itself be run, reviewed and tested.
- Bad, because the retention lock also stops legitimate deletion: storage costs follow the lock period, and a wrong copy cannot be removed early.
- Neutral, because replication for availability, such as the order services' warm standby, continues; it protects against site loss, not against corruption or deletion.

<a id="sec-confirmation"></a>

## Confirmation

The standard goes into the combined architecture and security checklist by the end of March 2025 and, where possible, into policies in the landing zone by the end of May [5]. The decision is confirmed by this evidence:

<a id="tbl-confirmation"></a>**Table 1.** Confirmation of the decision

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Store systems restore test run from the recovery domain | June 2025 | Within the 12-hour objective, production identity unused |
| Landing zone policy denying production identities on backup resources | Every deployment | No exception |
| Checklist answer for every important-service design | Every design authority review | "Recovery administration isolated" with evidence |
| Attempted deletion of a locked copy, as a test | Twice a year | Refused and alerted |
| Access review of the recovery domain | Quarterly | No production account holds recovery rights |

The change must be in place by 30 May 2025, before the technical restore test. If the test needs any production identity, the vulnerability stays open in the risk register and this record is reviewed. When the test passes, the resilience self-assessment records the vulnerability as remediated, with the test report as evidence [1].

Other review triggers: a new important business service with its own backup technology, or a change of backup provider.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Harden the backup administrators' accounts in the production directory

Keep the accounts where they are, with stronger authentication, tiered administration and monitoring.

- Good, because it is quick and uses tools already in place.
- Bad, because the accounts still live in the directory the attacker is assumed to control; a directory administrator can reset them.
- Bad, because it leaves the copies deletable.

## Make the existing backup disks immutable and keep administration in production

Add a retention lock to the backup target, administered as today.

- Good, because locked copies cannot be deleted before the lock expires.
- Bad, because an attacker in production can still change jobs, shorten future retention and stop new copies.
- Neutral, because the lock is part of the chosen option too.

## Move backup administration to a separate identity domain with immutable storage

A recovery domain with its own administrators and no trust with production; copies in an immutable vault.

- Good, because the copies and their administration are outside the reach of production identity.
- Good, because it becomes one standard for every important service.
- Bad, because it adds a domain, credentials and workstations to run.

## Replace backups with replication to a second site

Rely on replicas in a second site instead of backups.

- Good, because recovery from a site loss is fast.
- Bad, because replication copies corruption and encryption as faithfully as data [3].
- Bad, because it does not answer the finding.

<a id="sec-more_information"></a>

# More Information

The continuity plan draws the recovery path before and after this decision; the threat model rates its threats; the risk register tracks the vulnerability until its closure. The finding moved through risk, architecture, investment and governance in the order Appendix A.5 of the handbook describes [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.5: Responding to a Resilience Finding*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/appendices/appendix-a-worked-cases.qmd
2. DocForge enterprise architecture examples (2026). *Operational resilience case: illustrative assumptions (cases/operational-resilience/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 15.6: Operational Resilience and Continuity*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 17.2: Prioritization and Portfolio Balancing*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 18.4: Governance in Federated and Agile Settings*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch18-enterprise-architecture-governance.qmd
