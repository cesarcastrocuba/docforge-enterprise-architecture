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

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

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

Today there is no AI operating model: experiments start where someone is interested, call providers directly, copy their own data and have no evaluation or stop criteria. Vendors enable AI features in purchased suites without review [2].

<a id="sec-target"></a>

# Target Operating Model

A small central team runs the AI platform (model gateway, retrieval, evaluation) and supports governance; AI engineers are embedded in product teams for differentiating use cases; staff and leaders follow an AI literacy programme, and a community of practice connects the domains [1]. The AI governance board, chaired by the chief risk officer, tiers every system and decides the controls per tier [3]. AI features of purchased products are accepted for parity capabilities such as finance and workforce scheduling, subject to governance [1].

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 3.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Use-case intake and decision** | Teams start experiments on their own; no stop criteria | Intake, assessment, experiment with success and stop criteria, then scale or stop | AI governance board |
| Processes | **Release of an AI feature** | Released when the team is satisfied | Released only after the evaluation set passes at the board's thresholds | AI platform team |
| Processes | **AI incidents** | Not defined | Defined with severities; a switch to people for every customer-facing assistant | Chief risk officer |
| Organisation | **Central AI team (hub)** | None | A small team for the AI platform, evaluation and governance support | Chief architect |
| Organisation | **Domain AI specialists (spokes)** | Enthusiasts in some teams | AI engineers embedded in product teams of differentiating domains | Domain leads |
| Organisation | **AI governance board** | None | Chaired by the chief risk officer with the chief architect, the head of data, legal and customer operations | Chief risk officer |
| Organisation | **AI literacy** | None | A programme for staff and leaders; a community of practice across domains | Chief people officer |
| Locations | **Model hosting** | Each experiment calls a provider directly, wherever it is | Models reached only through the gateway; customer data only to models approved for it | Data protection officer |
| Information | **Knowledge for retrieval** | Scattered policies and wikis | Curated sources with owners and currency rules; one authoritative customer policy set | Head of customer operations |
| Information | **AI inventory** | Unknown; 47 systems found in discovery | Every AI system in the repository with its tier | Chief architect |
| Suppliers | **Model providers** | Whatever each team signed up for | Three approved models behind the gateway with exit plans | Chief information officer |
| Suppliers | **AI features of purchased products** | Enabled by vendors without review | Accepted for parity capabilities after tiering | AI governance board |
| Management system | **AI value and cost** | Not measured | Outcomes per use case and cost per conversation or transaction | Chief financial officer |
| Management system | **AI management system** | ISO/IEC 27001 processes only | AI management system aligned with ISO/IEC 42001 on the 27001 processes | Chief risk officer |

The inventory and the governance board come first, then the platform with customer service as the first domain; demand forecasting and product content follow on the same platform.

<a id="sec-governance"></a>

# Governance

The chief architect owns the operating model and reviews it with the AI governance board every six months, or when the AI Act's obligations or the retailer's use of AI change [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.1: AI strategy and capabilities*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing generative AI in customer service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.3: AI governance and regulation*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
