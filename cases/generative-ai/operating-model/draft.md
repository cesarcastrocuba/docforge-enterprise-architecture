# Operating Model: Enterprise AI

*Hub and spoke: a shared platform and governance, use cases in the domains*

2025-09-26
<a id="sec-context"></a>

# Strategy and Value Proposition

The AI strategy focuses on three capabilities: customer order service, demand forecasting and replenishment, and product content [1]. Discovery found 47 AI systems, among them nine unapproved employee tools, and several teams experimenting on their own [2]. Centralizing all AI work would create a bottleneck; leaving it fully decentralized creates inconsistent quality and duplicated platforms [1].

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

AI use cases in different domains serve different customers and processes, so they need little integration with each other. They must all follow the same platform, evaluation and governance standards, so standardization is high. Low integration with high standardization is replication: the hub sets and runs the standard way, and each spoke repeats it for its own use cases.

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | Coordination | Unification |
| Low integration | Diversification | **Replication** (chosen) |

<a id="tbl-types"></a>**Table 2.** Types not chosen

| Type considered | Why it was not chosen |
| :--- | :--- |
| Diversification: each domain runs its own AI | It is today's situation: nine unapproved tools and several experiments with no evaluation |
| Unification: one team builds and runs every use case | The central team would become the queue for 31 proposed use cases, and it does not know each domain's policies |
| Coordination: shared data, local ways of working | The domains share few customers' tasks; what must be the same is the control, not the process |

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 3.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | Domains put AI in front of customers and staff quickly, on one platform, under one set of controls |
| **Processes** | The work, as value delivery chains | Use-case intake and decision; Release of an AI feature; AI incidents |
| **Organisation** | Who does the work: structure, roles and decision rights | Central AI team (hub); Domain AI specialists (spokes); AI governance board; AI literacy |
| **Locations** | Where the work is done, and the assets it needs | Model hosting |
| **Information** | Information systems and data that support the work | Knowledge for retrieval; AI inventory |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Model providers; AI features of purchased products |
| **Management system** | Planning, budgeting, performance, risk and governance | AI value and cost; AI management system |

<a id="sec-current"></a>

# Current Operating Model

Today there is no AI operating model: experiments start where someone is interested, call providers directly, copy their own data and have no evaluation or stop criteria. Vendors enable AI features in purchased suites without review [2]. There is no AI literacy programme either, although Article 4 of the AI Act has required providers and deployers to act on it since 2 February 2025 [3]. That gap is closed first where people will work with AI first.

<a id="sec-target"></a>

# Target Operating Model

A small central team runs the AI platform (model gateway, retrieval, evaluation) and supports governance; AI engineers are embedded in product teams for differentiating use cases; staff and leaders follow an AI literacy programme, and a community of practice connects the domains [1]. The AI governance board, chaired by the chief risk officer, tiers every system and decides the controls per tier [4]. AI features of purchased products are accepted for parity capabilities such as finance and workforce scheduling, subject to governance [1].

<a id="tbl-teams"></a>**Table 4.** Teams, illustrative [5]

| Group | Size at the end of 2026 | Funded by | Answers for |
| :--- | ---: | :--- | :--- |
| Hub: AI platform team | 9 | Technology budget, as a platform product | Gateway, retrieval and evaluation available and evaluated |
| Hub: governance support | 2 | Risk function | Inventory, tiering records, preparation of the board |
| Spoke: customer service | 5 | Customer operations | The assistants, their answers and their value |
| Spokes: forecasting and product content | 3 each | Their domains | Their use cases |

A domain pays for its own model use from its first experiment, so the cost of an idea is visible to the person who proposed it. The platform itself is not charged for until 2027, because a price would push the first domains back to their own tools.

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 5.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Use-case intake and decision** | Teams start experiments on their own; no stop criteria | Intake, assessment, experiment with success and stop criteria, then scale or stop | AI governance board |
| Processes | **Release of an AI feature** | Released when the team is satisfied | Released only after the evaluation set passes at the board's thresholds | AI platform team |
| Processes | **AI incidents** | Not defined | Defined with severities; a switch to people for every customer-facing assistant | Chief risk officer |
| Organisation | **Central AI team (hub)** | None | A small team for the AI platform, evaluation and governance support | Chief architect |
| Organisation | **Domain AI specialists (spokes)** | Enthusiasts in some teams | AI engineers embedded in product teams of differentiating domains | Domain leads |
| Organisation | **AI governance board** | None | Chaired by the chief risk officer with the chief architect, the head of data, legal and customer operations | Chief risk officer |
| Organisation | **AI literacy** | None | A programme for all staff who use AI and for leaders by June 2026; a community of practice across domains | Chief people officer |
| Locations | **Model hosting** | Each experiment calls a provider directly, wherever it is | Models reached only through the gateway; customer data only to models approved for it | Data protection officer |
| Information | **Knowledge for retrieval** | Scattered policies and wikis | Curated sources with owners and currency rules; one authoritative customer policy set | Head of customer operations |
| Information | **AI inventory** | Unknown; 47 systems found in discovery | Every AI system in the repository with its tier | Chief architect |
| Suppliers | **Model providers** | Whatever each team signed up for | Three approved models behind the gateway with exit plans | Chief information officer |
| Suppliers | **AI features of purchased products** | Enabled by vendors without review | Accepted for parity capabilities after tiering | AI governance board |
| Management system | **AI value and cost** | Not measured | Outcomes per use case and cost per conversation or transaction | Finance director |
| Management system | **AI management system** | ISO/IEC 27001 processes only | AI management system aligned with ISO/IEC 42001 on the 27001 processes | Chief risk officer |

The inventory and the governance board come first, then the platform with customer service as the first domain; demand forecasting and product content follow on the same platform.

<a id="tbl-transition"></a>**Table 6.** Transition, planned dates [5]

| By | Step | Go on when |
| :--- | :--- | :--- |
| October 2025 | Board meets monthly; every one of the 47 systems has a tier and an owner | No system without an owner |
| October 2025 | AI literacy course for the hub, the board and the agents of the copilot experiment | Nobody joins the experiment without it |
| December 2025 | Gateway and evaluation service in use by the copilot experiment | All model calls of the experiment pass the gateway |
| March 2026 | Customer assistant in front of customers | Readiness review signed |
| June 2026 | AI literacy course for all other staff who use an AI system | Attendance recorded per role |
| September 2026 | Six-month review; second domain chosen | Outcomes and cost per conversation reported |
| December 2026 | Nine unapproved tools approved, replaced or stopped | None left in the inventory without a decision |

<a id="sec-governance"></a>

# Governance

The chief architect owns the operating model and reviews it with the AI governance board every six months, or when the AI Act's obligations or the retailer's use of AI change [4].

<a id="tbl-decision-rights"></a>**Table 7.** Decision rights [5]

| Decision | Decided by | Consulted |
| :--- | :--- | :--- |
| Tier of a system and the controls of the tier | AI governance board | Domain lead, legal |
| Start of an experiment, up to EUR 50,000 | Domain lead | AI platform team |
| Scale or stop after an experiment | AI governance board | Domain lead, finance director |
| Which models are approved, and for which data | Chief architect with the data protection officer | AI platform team |
| Switching an assistant to people | Incident manager on call, without prior approval | Chief risk officer told at once |

Two signs would show that the balance is wrong. If a domain waits more than four weeks for the hub, the hub is too small or keeps work that belongs in a spoke. If a new unapproved tool appears in the quarterly discovery scan, the approved path is still harder than the way round it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.1: AI Strategy and Capabilities*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
3. European Union (2024). *Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 4: AI literacy (the page shows the text as amended in July 2026)*. https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.3: AI Governance and Regulation*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
5. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
