---
title: "Incident Postmortem: Assistant quoted a retired return period"
subtitle: "INC-2026-031, customer assistant, 2 to 16 March 2026 (illustrative)"
doc_type: postmortem
incident_id: "INC-2026-031"
service: "Customer assistant"
severity: sev2
status: final
authors:
  - "Customer assistant team lead"
  - "Customer policy lead"
  - "AI platform team lead"
date: "2026-03-27"
started: "2026-03-02T07:00:00+00:00"
detected: "2026-03-16T08:40:00+00:00"
mitigated: "2026-03-16T09:20:00+00:00"
resolved: "2026-03-20T16:00:00+00:00"
language: en
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Customer assistant team lead"
  reviewers:
    - "AI governance board"
    - "Chief architect"
  history:
    - version: "1.0.0"
      date: "2026-03-27"
      author: "Customer assistant team lead"
      changes: "Final version after the review with the AI governance board"
---

# Summary {#sec-summary}

Two weeks after launch, monitoring showed that the customer assistant gave some customers the acquired business's longer return period. Its retrieval index still contained Vantmoor's policy documents, which had not been retired with the Vantmoor webshop [@gai-handbook-22-6]. The documents were removed, the index pipeline now accepts only sources from the authoritative policy set, and affected customers were honoured the longer period [@gai-handbook-22-6]. Times and numbers are illustrative [@gai-assumptions].

<!-- postmortem-metrics -->

<!-- standards -->

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Period with the wrong policy in the index | 2 to 16 March 2026 |
| Customers told the 60-day return period instead of 30 days | 214 |
| Returns refused in a store before detection | 1, reversed |
| Returns requested in the chat after 30 days, refused by the Returns API and passed to an agent | 9, all accepted afterwards |
| Time in hand-over-all mode | About 4 hours on 16 March |
| Other answers affected | None: delivery and refund policies had no Vantmoor copy |

: Impact {#tbl-impact}

The figures are illustrative [@gai-assumptions]. Every affected customer received a letter confirming the 60-day period for their order.

# Contributing Factors {#sec-contributing_factors}

1. The assistant quoted 60 days because it retrieved Vantmoor's returns policy.
2. It retrieved it because the index pipeline indexed every document in the customer policy folders and marked each one as part of the authoritative set. The retrieval filter asked for authoritative documents in force that day. The Vantmoor page passed: the mark came from the folder, and the page had no retirement date.
3. The Vantmoor policy was there because the webshop's retirement kept its pages as archive copies, and nobody listed knowledge content among the things to retire [@gai-handbook-16-7].
4. The monthly manual check missed it because it compared titles, and both returns policies had the same title.
5. No test could have found it. The retrieval test IT-RET-01 used synthetic documents whose flags were set by the test, so it proved the filter and never exercised the pipeline.
6. The grounding check passed the answers, because each one matched the passage it cited.
7. The pipeline was allowed to read the folders because the architecture review accepted a manual check until an automatic one existed (finding AR-05).

# Root Causes {#sec-root_causes}

- **The index trusted a folder, not the register.** What was indexed depended on where a document sat, not on whether it was in the authoritative set [@gai-handbook-22-4].
- **Retirement did not include knowledge.** The decommissioning of the Vantmoor webshop removed its systems but not its content [@gai-handbook-16-7].
- **The evaluation set did not test policy differences.** No question asked for a return period that differed between the two businesses.
- **Every check looked at one stage.** The filter, the grounding check and the manual check each worked as designed, and none followed a real document from the folder to an answer.

# Trigger {#sec-trigger}

The launch put the index in front of staff on 2 March 2026 and of the first customers on 4 March. The Vantmoor pages had been in the folders since 30 January.

# Resolution {#sec-resolution}

The incident manager switched the assistant to hand every conversation to agents at 09:20, forty minutes after the reviewer's flag. The Vantmoor documents were removed, the index was rebuilt, and the evaluation set passed before the assistant returned to assist mode at 13:30.

# Detection {#sec-detection}

The daily sample found it, but fourteen days after launch. Three of the 400 sampled conversations on 16 March cited the Vantmoor policy, 0.75% against the threshold of 0.5%. Two earlier chances were missed:

- **11 and 12 March.** Two sampled answers with 60 days were passed. The reviewer compared each answer with the document it cited, as the review sheet asked, and the two matched. On 16 March a returns specialist took the rota and recognised the wrong period.
- **13 March.** A store complaint did not reach the reviewer because it was not tagged as an AI complaint.

The Returns API had also refused nine returns that the assistant had just called possible. The refusals were counted in a daily report with no alert.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

The review was blameless: the gap was between two programmes, each of which did what its plan said.

## What went well {#sec-went_well}

- The mode switch worked as rehearsed: every conversation reached agents within a minute.
- The Returns API checked the period itself, so a wrong answer did not become a wrong return.
- The answers cited their source, so the reviewer saw at once which document was wrong [@gai-handbook-22-6].
- Logs held the passages behind every answer, so the affected customers could be found.

## What went wrong {#sec-went_wrong}

- An accepted review finding became the incident's path.
- The webshop's decommissioning had no line for knowledge content.
- A complaint about the assistant took a route that did not reach the reviewer.
- The readiness panel relied on the daily sample to show a wrong policy within days; it took two weeks.

## Where we got lucky {#sec-got_lucky}

- The longer period favoured customers; a shorter one would have cost them money.
- Delivery and refund policies had no Vantmoor copies.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The handbook warns against retrieval over everything: assistants connected to every shared drive retrieve outdated policies [@gai-handbook-22-4]. AI-02 moves the control from the folder to the register, and AI-07 proves it with a real document. The board chose this over making the manual check weekly, which would still have compared titles. AI-05 is the enterprise lesson: a system is retired only when its data, interfaces and knowledge content are removed, and the acquisition programme's checklist for Vantmoor's remaining retirements now includes it. The AI governance board reviews the actions on 2026-06-05, after AI-05 is due.
