# Operating Model: Vantmoor in the Group

*From diversification to coordination over the integration tranches*

2025-01-31
<a id="sec-context"></a>

# Strategy and Value Proposition

Quillmere Retail Group competes on delivery reliability and stock availability [1]. Its operating model is coordination for stores and online: shared customer and order data, with local store processes [2, Section 7.6]. Vantmoor Stores, acquired on 1 November 2024, runs on its own: its own customers, products, systems and suppliers. The plan moves it from diversification to coordination over the integration tranches [2, Section 7.6].

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

Vantmoor's customers should be able to order from the group's stock and collect or return in either brand's stores, so its data must be integrated with the group's. Its stores keep local opening hours and a local assortment, which the eleventh enterprise principle protects, so its store processes need not be standardized. High integration with low standardization is coordination.

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | **Coordination** (chosen) | Unification |
| Low integration | Diversification | Replication |

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | Customers of both brands order, collect and return from one stock and one account, in a store that still feels local |
| **Processes** | The work, as value delivery chains | Online order to delivery; Store sales and returns; Buying and supplier collaboration; Local assortment |
| **Organisation** | Who does the work: structure, roles and decision rights | Vantmoor management; Vantmoor IT |
| **Locations** | Where the work is done, and the assets it needs | Vantmoor stores; Colocation hall |
| **Information** | Information systems and data that support the work | Customers; Products; Financial reporting |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Technology suppliers; Payment provider |
| **Management system** | Planning, budgeting, performance, risk and governance | Performance measures; Architecture governance |

<a id="sec-current"></a>

# Current Operating Model

On Day 1 Vantmoor is a diversified business unit: its customers, products, ledger, systems and suppliers are its own, and the only links with the group are the network, identity federation and a monthly ledger feed [3].

<a id="sec-target"></a>

# Target Operating Model

By the end of tranche 3, Vantmoor customers have one identity and order on the group checkout, its products are in the group catalogue, its finance runs on one ledger, and its stores run the standard store profile while keeping their local assortment [1]. Vantmoor's supplier portal serves both businesses, because it is better than the group's [3].

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 3.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Online order to delivery** | Vantmoor's webshop orders run through its own ERP and warehouse process | Vantmoor customers order on the group checkout; orders run through group order orchestration | Head of customer operations |
| Processes | **Store sales and returns** | Vantmoor tills and returns rules | Standard store profile; Vantmoor stores keep local opening hours and assortment | Head of stores |
| Processes | **Buying and supplier collaboration** | Vantmoor buyers on the Vantmoor supplier portal | Both businesses' buyers and suppliers on the Vantmoor portal | Supply chain director |
| Processes | **Local assortment** | Chosen by Vantmoor buyers | Chosen locally within group product data; the eleventh enterprise principle | Head of merchandising |
| Organisation | **Vantmoor management** | A managing director with its own IT and finance | Vantmoor as a regional brand inside the group's domains | Chief operating officer |
| Organisation | **Vantmoor IT** | A small team running Vantmoor's systems and its hosting partner | Its people in the group's domain and platform teams | Chief information officer |
| Locations | **Vantmoor stores** | About 40 stores selling only | About 40 stores selling and fulfilling online orders from group stock | Head of stores |
| Locations | **Colocation hall** | Vantmoor's ERP and directory | Exited | Head of infrastructure |
| Information | **Customers** | About 0.9 million Vantmoor accounts in the webshop | One customer identity; accounts linked only with consent | Commerce domain |
| Information | **Products** | About 38000 items in the Vantmoor ERP and spreadsheets | One catalogue in the group PIM; about 11000 duplicates merged | Merchandising data owner |
| Information | **Financial reporting** | Vantmoor ledger and reports | One chart of accounts and one ledger | Chief financial officer |
| Suppliers | **Technology suppliers** | Webshop hosting partner and Vantmoor's own software contracts | The group's strategic suppliers; partner contract ended | Chief information officer |
| Suppliers | **Payment provider** | Vantmoor's own provider | The group payment provider | Chief financial officer |
| Management system | **Performance measures** | Vantmoor's own sales and margin reports | The group scorecard with Vantmoor as a region | Chief financial officer |
| Management system | **Architecture governance** | None formal | Group standards with a dated exception per Vantmoor deviation | Chief architect |

The changes follow the tranches: identity, finance and reporting first, then customers and products, then stores, HR and the ERP [1]. Information comes before organisation, because the teams cannot be merged until they share the same data.

<a id="sec-governance"></a>

# Governance

The chief operating officer owns the operating model; the integration programme board reviews it at each tranche end, and the enterprise architecture board reviews Vantmoor's exceptions against it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 16.7: Integration roadmap*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.0.0
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Appendix A.4: Integrating an acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-cases.qmd
