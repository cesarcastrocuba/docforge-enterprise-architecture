---
title: "Isolate recovery administration from production identity"
doc_type: "adr"
adr_id: 2
status: "accepted"
date: "2025-03-14"
decision_makers:
  - "Design authority"
  - "Chief information security officer"
consulted:
  - "Head of infrastructure"
  - "Chief risk officer"
  - "Store operations"
informed:
  - "Enterprise architecture board"
  - "Domain architects and platform owners"
tags:
  - "resilience"
  - "identity"
  - "backup"
language: "en"
---

# Context and Problem Statement {#sec-context}

On 20 February 2025 the ransomware tabletop exercise found that backup administration used the same directory as store systems, so an attacker who compromised the directory could delete the backups [@res-handbook-a5]. The finding was recorded as a vulnerability of three important business services (store sales and payment, click and collect, store replenishment) and linked in the repository to the directory, the backup service and the store systems. It exceeded the cyber risk tolerance approved by the board [@res-handbook-a5].

The technical restore test of store systems is planned for June 2025, and the national NIS2 measures, for which the board set an impact tolerance per important business service, apply from 1 January 2026 [@res-assumptions]. How should backup and recovery be administered, so that a compromise of production identity cannot reach the copies the business needs to recover?

The forces:

- **Destructive attacks.** Ransomware is designed to destroy data and backups; recovery has to work when everything in production is presumed compromised [@res-handbook-15-6].
- **One finding, many services.** Every important service that restores from backups has the same exposure; a fix for store systems alone would leave the others.
- **Operability.** Recovery administrators must still be able to act quickly in a crisis.

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- A compromised production directory cannot delete, change or read the backups.
- The fix is in place before the June 2025 restore test.
- It applies to every important business service, not only store systems.
- Recovery administrators can act within the tolerances during a crisis.
- Cost within the resilience budget.

# Considered Options {#sec-considered_options}

- Harden the backup administrators' accounts in the production directory
- Make the existing backup disks immutable and keep administration in production
- Move backup administration to a separate identity domain with immutable storage
- Replace backups with replication to a second site

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Move backup administration to a separate identity domain with immutable storage", because it is the only option in which no production identity, however privileged, can reach the copies. Backup administrators sign in to a separate recovery domain with hardware security keys from privileged access workstations; the backup service is administered only from there; copies are written to an immutable vault with a time-based retention lock that nobody can shorten [@res-handbook-a5].

The decision becomes a standard for all important services: **recovery administration is isolated from production identity** [@res-handbook-a5]. Because it remediates a regulatory vulnerability, the work is a mandatory item outside the portfolio ranking, funded from the resilience budget [@res-handbook-17-2]. That budget opened in 2025, the second year of the strategy, and the work costs about EUR 0.6 million [@res-assumptions].

## Consequences {#sec-consequences}

- Good, because the ransomware scenario no longer ends with the backups gone: the restore works with production identity treated as compromised.
- Good, because one standard covers every important service, and teams find it in the checklist rather than in this record.
- Bad, because administrators hold a second set of credentials and workstations, and the recovery domain must itself be run, reviewed and tested.
- Bad, because the retention lock also stops legitimate deletion: storage costs follow the lock period, and a wrong copy cannot be removed early.
- Neutral, because replication for availability, such as the order services' warm standby, continues; it protects against site loss, not against corruption or deletion.

## Confirmation {#sec-confirmation}

The standard goes into the combined architecture and security checklist by the end of March 2025 and, where possible, into policies in the landing zone by the end of May [@res-handbook-18-4]. The decision is confirmed by this evidence:

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Store systems restore test run from the recovery domain | June 2025 | Within the 12-hour objective, production identity unused |
| Landing zone policy denying production identities on backup resources | Every deployment | No exception |
| Checklist answer for every important-service design | Every design authority review | "Recovery administration isolated" with evidence |
| Attempted deletion of a locked copy, as a test | Twice a year | Refused and alerted |
| Access review of the recovery domain | Quarterly | No production account holds recovery rights |

: Confirmation of the decision {#tbl-confirmation}

The change must be in place by 30 May 2025, before the technical restore test. If the test needs any production identity, the vulnerability stays open in the risk register and this record is reviewed. When the test passes, the resilience self-assessment records the vulnerability as remediated, with the test report as evidence [@res-handbook-a5].

Other review triggers: a new important business service with its own backup technology, or a change of backup provider.

# Pros and Cons of the Options {#sec-pros_and_cons}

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
- Bad, because replication copies corruption and encryption as faithfully as data [@res-handbook-15-6].
- Bad, because it does not answer the finding.

# More Information {#sec-more_information}

The continuity plan draws the recovery path before and after this decision; the threat model rates its threats; the risk register tracks the vulnerability until its closure. The finding moved through risk, architecture, investment and governance in the order Appendix A.5 of the handbook describes [@res-handbook-a5].
