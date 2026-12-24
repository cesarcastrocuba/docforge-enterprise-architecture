---
title: "Production Readiness Review: Customer Assistant and Agent Copilot"
subtitle: "Launch review of the customer answer service"
doc_type: "readiness"
service: "Customer answer service 1.0"
review_date: "2026-02-20"
launch_date: "2026-03-02"
decision: "go-with-conditions"
reviewers:
  - "Supply chain domain architect (lead of the architecture review)"
  - "Head of customer operations"
  - "Security architecture"
  - "Data protection officer"
  - "AI platform team lead"
language: "en"
date: "2026-02-20"
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Customer service domain architect"
  reviewers:
    - "Head of customer operations"
    - "Security architecture"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2026-02-20"
      author: "Customer service domain architect"
      changes: "Launch review of release 1.0"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions**. The conditions the architecture review set are closed: AI incidents are defined and the switch to agents was rehearsed in production, the evaluation set now covers refunds and click and collect, handovers carry the conversation in every channel, and the fallback model passed the evaluation set. Customers can see facts only about their own orders, and the two actions they can confirm, starting a return and requesting a voucher, stay within policy. Statuses and results are illustrative [@gai-assumptions].

Two medium items stay open with owners and dates: the automatic check of the index against the authoritative policy set (OE-06, a manual monthly check until June) and the red-team exercise for the app channel (SE-05). The assistant launches in the web shop first; the app follows when SE-05 closes.

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

- **No-go** if any `high` item is `not-met` or `partial`.
- **Go with conditions** if every `high` item is `met` and every open `medium` item has an owner, a date and a control in place meanwhile.
- **Go** if every `high` and `medium` item is `met`.

The AI governance board signs the decision; the data protection officer can veto on any item touching personal data [@gai-handbook-22-3].

# Scope and Service Description {#sec-scope_and_service}

The review covers the answer service, its use of the AI platform's gateway, retrieval and evaluation services, the policy knowledge base and the handover to agents, as the low-level design describes them. The AI platform itself was reviewed separately. Release 1.0 serves the customer assistant in the web shop and app and the agent copilot in the assisted checkout [@gai-handbook-22-6].

# Review Method {#sec-review_method}

Items are grouped by the six Well-Architected pillars, with the controls of an elevated AI system added where they belong: disclosure and a human route under security, evaluation thresholds under performance efficiency, AI incidents and knowledge ownership under operational excellence [@gai-handbook-22-3]. Each item needs evidence the panel can open. Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Operational excellence carries the most weight for an AI service: the switch to agents, the daily sample and the policy owners are what keep a wrong answer from spreading. Security is strong after the penetration test and the updated impact assessment. Cost has one open low item, the cost-per-conversation report.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

OE-06 is the item to watch: until the automatic check exists, the knowledge store must hold only the authoritative set, and the policy lead checks it monthly. No test covers this, because the retrieval test uses synthetic documents with flags set by the test. The panel discussed making OE-06 a high item and holding the launch. It kept it medium because the store has held only the consolidated set at each monthly check since November, and the daily sample would show a wrong policy within days.

# Rollback and Launch Plan {#sec-rollback}

| Step | When | Rollback |
| :--- | :--- | :--- |
| Copilot for all agents; assistant for staff accounts | 2026-03-02 | Copilot off; assistant hand-over-all |
| Assistant for 20% of web shop customers | 2026-03-04 | Hand-over-all mode |
| Assistant for all web shop customers | 2026-03-09, if the daily sample stays under threshold | Same |
| Assistant in the app | When SE-05 closes | Same |

: Launch steps {#tbl-launch}

The rollback is a mode switch, not a redeployment: in hand-over-all mode every customer conversation goes to agents within a minute, and the copilot keeps suggesting.

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| AI governance board (chief risk officer) | Go with conditions; the chief architect, who designed the service, did not vote |
| Supply chain domain architect | Go with conditions; the four conditions of the architecture review are met |
| Data protection officer | Go; no veto |
| Head of customer operations | Go with conditions; OE-06 owned |
| Security architecture | Go with conditions; SE-05 owned |
