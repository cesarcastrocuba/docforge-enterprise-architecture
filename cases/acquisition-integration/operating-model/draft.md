---
title: "Operating Model: Vantmoor in the Group"
doc_type: "operating-model"
subtitle: "From diversification to coordination over the integration tranches"
organization: "Quillmere Retail Group with Vantmoor Stores"
value_proposition: "Customers of both brands order, collect and return from one stock and one account, in a store that still feels local"
horizon: "October 2026, end of tranche 3"
operating_model: "coordination"
version: "1.0.0"
status: "Approved"
owner: "Chief operating officer"
language: "en"
date: "2025-01-31"
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief operating officer"
  reviewers:
    - "Chief architect"
    - "Managing director, Vantmoor Stores"
    - "Store operations director"
  approvers:
    - "Integration programme board"
  history:
    - version: "1.0.0"
      date: "2025-01-31"
      author: "Chief architect"
      changes: "Current and target canvas for Vantmoor, approved with the integration roadmap's tranches"
---

# Strategy and Value Proposition {#sec-context}

Quillmere Retail Group competes on delivery reliability and stock availability [@acq-handbook-16-7]. Its operating model is coordination for stores and online: shared customer and order data, with local store processes [@acq-handbook, Section 7.6]. Vantmoor Stores, acquired on 1 November 2024, runs on its own: its own customers, products, systems and suppliers. The plan moves it from diversification to coordination over the integration tranches [@acq-handbook, Section 7.6].

<!-- standards -->

# Operating Model Type {#sec-type}

Vantmoor's customers should be able to order from the group's stock and collect or return in either brand's stores, so its data must be integrated with the group's. Its stores keep local opening hours and a local assortment, which the eleventh enterprise principle protects, so its store processes need not be standardized. High integration with low standardization is coordination.

Two other models were considered. **Unification**, one set of processes for both brands, would save the most in store operations, but Vantmoor's local range is the reason its customers stay, and it would end. **Replication**, group processes in every store with separate customers and stock, would leave the order promise of the strategy out of reach for Vantmoor's customers.

<!-- operating-model-type -->

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

On Day 1 Vantmoor is a diversified business unit: its customers, products, ledger, systems and suppliers are its own, and the only links with the group are the network, identity federation and a monthly ledger feed [@acq-handbook-a4].

# Target Operating Model {#sec-target}

By the end of tranche 3, Vantmoor customers have one identity and order on the group checkout, its products are in the group catalogue, its finance runs on one ledger, and its stores run the standard store profile while keeping their local assortment [@acq-handbook-16-7]. Vantmoor's supplier portal serves both businesses, because it is better than the group's [@acq-handbook-a4].

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

The changes follow the tranches: identity, finance and reporting first, then customers and products, then stores, HR and the ERP [@acq-handbook-16-7]. Information comes before organisation, because the teams cannot be merged until they share the same data.

| Tranche end | What Vantmoor's people do differently | Shown by |
| :--- | :--- | :--- |
| 1, April 2025 | Sign in with a group identity; report on the group chart of accounts | One consolidated monthly report |
| 2, January 2026 | Buyers maintain products in the group catalogue; customer service answers online orders from the group's order screen | One webshop; Vantmoor's buyers approve their own local range |
| 3, October 2026 | Stores use the group tills and pick online orders; finance and IT staff work in group teams | 40 stores on the standard profile; no Vantmoor-only system left in stores or finance |

: What changes for Vantmoor's people {#tbl-people-changes}

# Governance {#sec-governance}

The chief operating officer owns the operating model; the integration programme board reviews it at each tranche end, and the enterprise architecture board reviews Vantmoor's exceptions against it.

| Decision | Decided by | Vantmoor's say |
| :--- | :--- | :--- |
| Local range within the group catalogue | Vantmoor's buyers | Decides |
| Opening hours and store staffing | Vantmoor's regional store manager | Decides |
| Prices and promotions | Commercial director | Consulted; a regional price list is possible |
| Tills, returns rules, stock counting | Store operations director | Consulted |
| Customer data and consent | Data protection officer | Informed |

: Decision rights after integration {#tbl-decision-rights}

The model is under strain when local exceptions grow. If more than one in ten of the group's standard store processes has a Vantmoor exception at a tranche end, the board decides whether to change the standard or end the exceptions [@acq-assumptions].
