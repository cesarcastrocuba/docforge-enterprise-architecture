# Incident Postmortem: Assistant quoted a retired return period

*INC-2026-031, customer assistant, 2 to 16 March 2026 (illustrative)*

2026-03-27
<a id="sec-summary"></a>

# Summary

Two weeks after launch, monitoring showed that the customer assistant gave some customers the acquired business's longer return period. Its retrieval index still contained Vantmoor's policy documents, which had not been retired with the Vantmoor webshop [1]. The documents were removed, the index pipeline now accepts only sources from the authoritative policy set, and affected customers were honoured the longer period [1]. Times and numbers are illustrative [2].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 14d 1h 40m |
| Time to mitigate | Detected → Mitigated | 40m |
| Time to resolve | Mitigated → Resolved | 4d 6h 40m |
| Total duration | Started → Resolved | 18d 9h |
| Impact duration | Started → Mitigated | 14d 2h 20m |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Period with the wrong policy in the index | 2 to 16 March 2026 |
| Customers told the 60-day return period instead of 30 days | 214 |
| Returns refused because of it before detection | 1, reversed |
| Time in hand-over-all mode | About 4 hours on 16 March |
| Other answers affected | None: delivery and refund policies had no Vantmoor copy |

The figures are illustrative [2]. Every affected customer received a letter confirming the 60-day period for their order.

<a id="sec-contributing_factors"></a>

# Contributing Factors

1. The assistant quoted 60 days because it retrieved Vantmoor's returns policy.
2. It retrieved it because the index pipeline indexed every document in the customer policy folders.
3. The Vantmoor policy was there because the webshop's retirement kept its pages as archive copies, and nobody listed knowledge content among the things to retire [3].
4. The monthly manual check missed it because it compared titles, and both returns policies had the same title.
5. The pipeline was allowed to read the folders because the architecture review accepted a manual check until an automatic one existed (finding AR-05).

<a id="sec-root_causes"></a>

# Root Causes

- **The index trusted a folder, not the register.** What was indexed depended on where a document sat, not on whether it was in the authoritative set [4].
- **Retirement did not include knowledge.** The decommissioning of the Vantmoor webshop removed its systems but not its content [3].
- **The evaluation set did not test policy differences.** No question asked for a return period that differed between the two businesses.

<a id="sec-trigger"></a>

# Trigger

The launch on 2 March 2026 put the index in front of customers. The Vantmoor pages had been in the folders since 30 January.

<a id="sec-resolution"></a>

# Resolution

The incident manager switched the assistant to hand every conversation to agents at 09:20, forty minutes after the reviewer's flag. The Vantmoor documents were removed, the index was rebuilt, and the evaluation set passed before the assistant returned to assist mode at 13:30.

<a id="sec-detection"></a>

# Detection

The daily sample found it, as designed, but fourteen days after launch, because returns questions were a small share of the sample until the assistant reached all web shop customers. A store complaint three days earlier did not reach the reviewer because it was not tagged as an AI complaint.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AI-01 · Honour the 60-day period for the 214 customers who were told it and write to each of them | P0 · Mitigate |
| AI-02 · Index only documents listed in the policy register with an owner and an effective date | P0 · Prevent |
| AI-03 · Flag in the daily sample any answer that cites a document not in the register | P0 · Detect |
| AI-04 · Add evaluation questions for every policy that differed between Quillmere and Vantmoor | P1 · Detect |
| AI-05 · Add knowledge content (policies and help pages) to the decommissioning checklist of every retired system | P1 · Process |
| AI-06 · Tag complaints that mention the assistant so they reach the daily reviewer the same day | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AI-01 | Head of customer operations | 2026-03-20 | Done | CS-410 |
| AI-02 | AI platform team | 2026-03-20 | Done | AIP-77 |
| AI-03 | Customer assistant team | 2026-03-27 | Done | CA-152 |
| AI-04 | Customer policy lead | 2026-04-10 | Done | CS-412 |
| AI-05 | Enterprise architecture | 2026-05-29 | Open | EA-233 |
| AI-06 | Head of customer operations | 2026-04-30 | Open | CS-415 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

The review was blameless: the gap was between two programmes, each of which did what its plan said.

<a id="sec-went_well"></a>

## What went well

- The mode switch worked as rehearsed: every conversation reached agents within a minute.
- The answers cited their source, so the reviewer saw at once which document was wrong [1].
- Logs held the passages behind every answer, so the affected customers could be found.

<a id="sec-went_wrong"></a>

## What went wrong

- An accepted review finding became the incident's path.
- The webshop's decommissioning had no line for knowledge content.
- A complaint about the assistant took a route that did not reach the reviewer.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The longer period favoured customers; a shorter one would have cost them money.
- Delivery and refund policies had no Vantmoor copies.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -733:00 2026-01-30 18:00Z | The Vantmoor webshop is switched off; its customer policy pages are kept on the intranet as archive copies in the customer policy folders | decommissioning record |
| -69:00 2026-02-27 10:00Z | The monthly manual check compares the knowledge store with the policy register by title; the Vantmoor returns policy has the same title and passes | check record |
| +0:00 07:00Z | The customer assistant launches for staff and then 20% of web shop customers; the index includes the Vantmoor returns policy | release log |
| +168:00 2026-03-09 07:00Z | The assistant serves all web shop customers | release log |
| +272:20 2026-03-13 15:20Z | A customer complains in a store that a return was refused after the assistant said 60 days; the complaint is logged without an AI tag | complaints system |
| +337:40 2026-03-16 08:40Z | The daily sample reviewer flags three answers citing the Vantmoor returns policy | daily sample |
| +338:05 2026-03-16 09:05Z | AI incident declared at severity 2; the AI governance board chair is informed | incident record |
| +338:20 2026-03-16 09:20Z | The assistant is switched to hand every conversation to agents | mode switch log |
| +340:30 2026-03-16 11:30Z | The Vantmoor policy documents are removed from the knowledge store and the index is rebuilt | pipeline log |
| +342:00 2026-03-16 13:00Z | The evaluation set passes on the rebuilt index; returns questions answered with the 30-day policy | evaluation report |
| +342:30 2026-03-16 13:30Z | The assistant returns to assist mode | mode switch log |
| +389:00 2026-03-18 12:00Z | Conversation logs show 214 customers were told the 60-day period; the board decides to honour it | incident record |
| +441:00 2026-03-20 16:00Z | The index pipeline accepts only documents listed in the policy register; incident resolved | pipeline change |

<a id="sec-supporting_information"></a>

# Supporting Information

The handbook warns against retrieval over everything: assistants connected to every shared drive retrieve outdated policies [4]. AI-02 moves the control from the folder to the register. AI-05 is the enterprise lesson: a system is retired only when its data, interfaces and knowledge content are removed, and the acquisition programme's checklist for Vantmoor's remaining retirements now includes it. The AI governance board reviews the actions on 2026-06-05, after AI-05 is due.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing generative AI in customer service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Integrating an acquired retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI platforms and data foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
