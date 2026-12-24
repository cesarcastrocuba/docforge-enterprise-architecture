---
title: "Operating Model: Enterprise AI"
doc_type: "operating-model"
subtitle: "Hub and spoke: a shared platform and governance, use cases in the domains"
organization: "Quillmere Retail Group, AI capability"
value_proposition: "Domains put AI in front of customers and staff quickly, on one platform, under one set of controls"
horizon: "End of 2026"
operating_model: "replication"
version: "1.0.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2025-09-26"
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Chief risk officer"
    - "Head of data"
    - "Chief people officer"
  approvers:
    - "Executive team"
  history:
    - version: "1.0.0"
      date: "2025-09-26"
      author: "Chief architect"
      changes: "Target operating model for AI, approved with the AI governance board's charter"
---

# Strategy and Value Proposition {#sec-context}

The AI strategy focuses on three capabilities: customer order service, demand forecasting and replenishment, and product content [@gai-handbook-22-1]. Discovery found 47 AI systems, among them nine unapproved employee tools, and several teams experimenting on their own [@gai-handbook-22-6]. Centralizing all AI work would create a bottleneck; leaving it fully decentralized creates inconsistent quality and duplicated platforms [@gai-handbook-22-1].

<!-- standards -->

# Operating Model Type {#sec-type}

AI use cases in different domains serve different customers and processes, so they need little integration with each other. They must all follow the same platform, evaluation and governance standards, so standardization is high. Low integration with high standardization is replication: the hub sets and runs the standard way, and each spoke repeats it for its own use cases.

<!-- operating-model-type -->

| Type considered | Why it was not chosen |
| :--- | :--- |
| Diversification: each domain runs its own AI | It is today's situation: nine unapproved tools and several experiments with no evaluation |
| Unification: one team builds and runs every use case | The central team would become the queue for 31 proposed use cases, and it does not know each domain's policies |
| Coordination: shared data, local ways of working | The domains share few customers' tasks; what must be the same is the control, not the process |

: Types not chosen {#tbl-types}

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

Today there is no AI operating model: experiments start where someone is interested, call providers directly, copy their own data and have no evaluation or stop criteria. Vendors enable AI features in purchased suites without review [@gai-handbook-22-6]. There is no AI literacy programme either, although Article 4 of the AI Act has required providers and deployers to act on it since 2 February 2025 [@gai-ai-act-4]. That gap is closed first where people will work with AI first.

# Target Operating Model {#sec-target}

A small central team runs the AI platform (model gateway, retrieval, evaluation) and supports governance; AI engineers are embedded in product teams for differentiating use cases; staff and leaders follow an AI literacy programme, and a community of practice connects the domains [@gai-handbook-22-1]. The AI governance board, chaired by the chief risk officer, tiers every system and decides the controls per tier [@gai-handbook-22-3]. AI features of purchased products are accepted for parity capabilities such as finance and workforce scheduling, subject to governance [@gai-handbook-22-1].

| Group | Size at the end of 2026 | Funded by | Answers for |
| :--- | ---: | :--- | :--- |
| Hub: AI platform team | 9 | Technology budget, as a platform product | Gateway, retrieval and evaluation available and evaluated |
| Hub: governance support | 2 | Risk function | Inventory, tiering records, preparation of the board |
| Spoke: customer service | 5 | Customer operations | The assistants, their answers and their value |
| Spokes: forecasting and product content | 3 each | Their domains | Their use cases |

: Teams, illustrative [@gai-assumptions] {#tbl-teams}

A domain pays for its own model use from its first experiment, so the cost of an idea is visible to the person who proposed it. The platform itself is not charged for until 2027, because a price would push the first domains back to their own tools.

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

The inventory and the governance board come first, then the platform with customer service as the first domain; demand forecasting and product content follow on the same platform.

| By | Step | Go on when |
| :--- | :--- | :--- |
| October 2025 | Board meets monthly; every one of the 47 systems has a tier and an owner | No system without an owner |
| October 2025 | AI literacy course for the hub, the board and the agents of the copilot experiment | Nobody joins the experiment without it |
| December 2025 | Gateway and evaluation service in use by the copilot experiment | All model calls of the experiment pass the gateway |
| March 2026 | Customer assistant in front of customers | Readiness review signed |
| June 2026 | AI literacy course for all other staff who use an AI system | Attendance recorded per role |
| September 2026 | Six-month review; second domain chosen | Outcomes and cost per conversation reported |
| December 2026 | Nine unapproved tools approved, replaced or stopped | None left in the inventory without a decision |

: Transition, planned dates [@gai-assumptions] {#tbl-transition}

# Governance {#sec-governance}

The chief architect owns the operating model and reviews it with the AI governance board every six months, or when the AI Act's obligations or the retailer's use of AI change [@gai-handbook-22-3].

| Decision | Decided by | Consulted |
| :--- | :--- | :--- |
| Tier of a system and the controls of the tier | AI governance board | Domain lead, legal |
| Start of an experiment, up to EUR 50,000 | Domain lead | AI platform team |
| Scale or stop after an experiment | AI governance board | Domain lead, finance director |
| Which models are approved, and for which data | Chief architect with the data protection officer | AI platform team |
| Switching an assistant to people | Incident manager on call, without prior approval | Chief risk officer told at once |

: Decision rights [@gai-assumptions] {#tbl-decision-rights}

Two signs would show that the balance is wrong. If a domain waits more than four weeks for the hub, the hub is too small or keeps work that belongs in a spoke. If a new unapproved tool appears in the quarterly discovery scan, the approved path is still harder than the way round it.
