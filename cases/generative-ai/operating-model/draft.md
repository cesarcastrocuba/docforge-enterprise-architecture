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
    - "Executive committee"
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

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

Today there is no AI operating model: experiments start where someone is interested, call providers directly, copy their own data and have no evaluation or stop criteria. Vendors enable AI features in purchased suites without review [@gai-handbook-22-6].

# Target Operating Model {#sec-target}

A small central team runs the AI platform (model gateway, retrieval, evaluation) and supports governance; AI engineers are embedded in product teams for differentiating use cases; staff and leaders follow an AI literacy programme, and a community of practice connects the domains [@gai-handbook-22-1]. The AI governance board, chaired by the chief risk officer, tiers every system and decides the controls per tier [@gai-handbook-22-3]. AI features of purchased products are accepted for parity capabilities such as finance and workforce scheduling, subject to governance [@gai-handbook-22-1].

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

The inventory and the governance board come first, then the platform with customer service as the first domain; demand forecasting and product content follow on the same platform.

# Governance {#sec-governance}

The chief architect owns the operating model and reviews it with the AI governance board every six months, or when the AI Act's obligations or the retailer's use of AI change [@gai-handbook-22-3].
