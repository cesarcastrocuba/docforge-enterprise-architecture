---
title: "Low-Level Design: Customer Answer Service"
subtitle: "How the customer assistant and agent copilot ground, cite and hand over an answer"
doc_type: lld
system: "Customer answer service"
component: "Answer pipeline"
version: "1.1.0"
status: "approved"
owner: "Customer assistant team"
requirements: "data/requirements.csv"
language: en
date: "2026-02-13"
diagram_style: classic
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Customer assistant team"
  reviewers:
    - "AI platform team"
    - "Customer service domain architect"
    - "Data protection officer"
  approvers:
    - "Programme design authority"
  history:
    - version: "1.0.0"
      date: "2025-11-21"
      author: "Customer assistant team"
      changes: "First version, after RFC 0001"
    - version: "1.1.0"
      date: "2026-02-13"
      author: "Customer assistant team"
      changes: "Review findings: customer-scoped order reads, mode switch, handover with conversation, fallback model evaluated"
---

# Introduction {#sec-introduction}

The answer service is the one service behind the customer assistant and the agent copilot. This document records how it turns a question into a grounded, cited answer, and how it fails safely.

<!-- standards -->

## Purpose {#sec-purpose}

It designs the answer pipeline: the components that classify a question, fetch order and stock facts, retrieve the policy, compose the answer through the model gateway and hand over to a person. It is written for the engineers who build and run it.

## Scope {#sec-scope}

In scope: the answer pipeline and its use of the AI platform, the Orders API and the stock data product. The AI platform's own services and the contact centre are out of scope.

## References {#sec-references}

RFC 0001, ADR-0005, the architecture review of December 2025 and the handbook passages cited below.

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern |
| :--- | :--- |
| Customers | A right answer, or a person, quickly |
| Call-centre agents | Suggestions they can trust and check |
| Customer operations | Answers follow the current policy |
| Data protection officer | Customers see only their own data; logs are masked |
| AI platform team | Every model call through the gateway |

# Context {#sec-context}

Customers ask in the web shop and the app; agents use the copilot in the checkout's assisted mode [@gai-handbook-22-6]. Both reach the answer service with the conversation and, for customers, the signed-in customer's token. Most questions are about an order's status, stock, returns, delivery or refunds [@gai-assumptions].

# Composition {#sec-composition}

@fig-lld-composition shows the components. The intent router classifies the question and gathers what the answer needs: the fact tools read the Orders API and the stock data product with the customer's token, and the retrieval client queries the policy index. The answer composer builds the prompt from the facts and passages and calls the model gateway; the handover passes the conversation to the contact centre.

```diagram
type: c4-component
id: fig-lld-composition
title: "Answer service"
alt: "Inside the answer service, the intent router asks the fact tools, which read the Orders API, and the retrieval client, which queries the policy index; it passes the facts and passages to the answer composer, which calls the model gateway. The router can pass the conversation to the handover, which sends it to the contact centre."
boundaries:
  - {id: svc, label: "Answer service", contains: [router, facts, retrieval, composer, handover]}
elements:
  - {id: orders, kind: system, external: true, label: "Orders API", description: "Order status", at: [0, 0]}
  - {id: facts, kind: component, label: "Fact tools", technology: "Customer-scoped clients", description: "No refund scope", at: [0, 1]}
  - {id: retrieval, kind: component, label: "Retrieval client", technology: "Index query", description: "Authoritative set only", at: [0, 2]}
  - {id: index, kind: database, external: true, label: "Policy index", technology: "Retrieval service", description: "AI platform", at: [0, 3]}
  - {id: router, kind: component, label: "Intent router", technology: "Classifier", description: "Order, policy or person", at: [1, 1]}
  - {id: composer, kind: component, label: "Answer composer", technology: "Prompt and citations", description: "Grounded answer", at: [1, 2]}
  - {id: gateway, kind: system, external: true, label: "Model gateway", description: "Three approved models", at: [1, 3]}
  - {id: contact, kind: system, external: true, label: "Contact centre", description: "Agent queues", at: [2, 0]}
  - {id: handover, kind: component, label: "Handover", technology: "Contact centre API", description: "With conversation", at: [2, 1]}
relations:
  - {from: router, to: facts, label: "Facts"}
  - {from: router, to: retrieval, label: "Policy"}
  - {from: facts, to: orders, label: "Reads"}
  - {from: retrieval, to: index, label: "Queries"}
  - {from: router, to: composer, label: "Facts, passages"}
  - {from: composer, to: gateway, label: "Completion"}
  - {from: router, to: handover, label: "Person"}
  - {from: handover, to: contact, label: "Conversation"}
```

# Logical Structure {#sec-logical_structure}

One deployable with five modules. Only the fact tools hold credentials for the Orders API and the stock data product, and only with read scopes; only the answer composer calls the gateway. The stock data product is read by the fact tools in the same way as the Orders API and is left out of the figure.

# Interfaces {#sec-interfaces}

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Channel request | In | Conversation identifier, message, channel, customer token or agent identity |
| Orders API | Out | Customer-scoped order endpoints; read scope only [@gai-handbook-12-3] |
| Stock data product | Out | Availability by item and location |
| Policy index | Out | Query with filters: in the authoritative set, in force today |
| Model gateway | Out | Completion request with model class, conversation identifier and data classification [@gai-handbook-22-4] |
| Contact centre | Out | Handover with the conversation and the policies cited |

: Interfaces {#tbl-interfaces}

# Information {#sec-information}

Each indexed passage carries the policy identifier, its owner, its effective date, its retirement date if any, and whether it is in the authoritative set [@gai-handbook-22-4]. Each answer stores the conversation identifier, the passages and facts used, the model, the cost and the outcome (answered, handed over). Personal data is masked in stored answers.

# Interaction {#sec-interaction}

@fig-lld-interaction shows a returns question about an order.

```diagram
type: sequence
id: fig-lld-interaction
title: "A returns question about an order"
alt: "The customer asks whether an order can still be returned. The answer service reads the order through the Orders API with the customer's token, retrieves the returns policy in force from the policy index, sends the facts and passages to the model gateway, and returns an answer that cites the returns policy."
participants:
  - {id: svc, kind: container, label: "Answer service"}
  - {id: orders, kind: container, label: "Orders API"}
  - {id: index, kind: database, label: "Policy index"}
  - {id: gateway, kind: container, label: "Model gateway"}
messages:
  - {from: svc, to: svc, label: "Customer: return it?"}
  - {from: svc, to: orders, label: "Read order"}
  - {from: orders, to: svc, label: "Delivered", kind: reply}
  - {from: svc, to: index, label: "Policy in force"}
  - {from: index, to: svc, label: "Passages", kind: reply}
  - {from: svc, to: gateway, label: "Grounded prompt"}
  - {from: gateway, to: svc, label: "Draft", kind: reply}
  - {from: svc, to: svc, label: "Cited answer to customer"}
```

# State Dynamics {#sec-state_dynamics}

The service runs in one of three modes: **assist** (answers and suggestions), **hand-over-all** (every customer conversation goes to agents, the copilot still suggests) and **off**. The AI incident process switches modes; a switch takes effect for new messages within a minute.

# Algorithms {#sec-algorithms}

```text
on message(conversation, text, identity):
  if mode != assist or asks_for_person(text):
    return handover(conversation)
  intent = router.classify(text)
  facts = fact_tools.read(intent, identity)          # customer-scoped, no refund scope
  passages = retrieval.query(text, in_authoritative_set=true, in_force_on=today)
  if intent needs a policy and passages is empty:
    return handover(conversation, reason="no policy")
  draft = gateway.complete(prompt(facts, passages, text), model_class=route(intent))
  if not cites_only(draft, passages) or contradicts(draft, facts):
    return handover(conversation, reason="ungrounded")
  log(conversation, passages, facts, model, cost)
  return draft with citations
```

An answer that is not grounded in the retrieved passages or contradicts the facts is never sent: the conversation goes to a person [@gai-handbook-22-4].

# Resources {#sec-resources}

| Resource | Sizing | Basis |
| :--- | :--- | :--- |
| Service instances | 4 to 16, scaled on concurrent conversations | About 95,000 order contacts a month, with evening and peak-season peaks [@gai-assumptions] |
| Gateway quota | Per model class, set by the platform team | Cost per conversation reported daily |
| Index | One index of the authoritative set | Rebuilt by the pipeline when a policy changes |

# Error Handling {#sec-error_handling}

| Failure | Detected by | Effect on customers | Recovery |
| :--- | :--- | :--- | :--- |
| Primary model provider down | Gateway health | None: the evaluated fallback model answers | Automatic |
| Orders API down | Fact tool errors | Order questions handed to agents | Automatic when the API returns |
| No policy passage found | Retrieval result | Handed to an agent | Policy owner told of the gap |
| Answer not grounded | Grounding check | Handed to an agent | Sampled in evaluation |
| Wrong answers above threshold | Daily sample, complaints | Hand-over-all mode within an hour | AI incident process |

: Error handling {#tbl-errors}

# Configuration {#sec-configuration}

| Setting | Value | Note |
| :--- | :--- | :--- |
| Mode | assist | Changed only by the AI incident process |
| Groundedness release threshold | 95% on the evaluation set | Agreed by the AI governance board [@gai-assumptions] |
| Daily sample | 400 conversations | Reviewed by customer operations [@gai-assumptions] |
| Model classes | Small for classification, large for composition | Through the gateway |
| Index filter | Authoritative set, in force today | Manual check of the knowledge store monthly until the automatic check (AR-05) |

: Configuration {#tbl-configuration}

# Test Approach {#sec-test_approach}

The evaluation set of 4,800 questions, written and maintained by the policy owners, runs in the delivery pipeline before every prompt, model or index change; production is monitored for quality, cost and drift with human review samples [@gai-handbook-22-4]. Security tests cover order privacy and the absence of write scopes. The traceability table names each test.

# Traceability {#sec-traceability}

<!-- lld-traceability -->
