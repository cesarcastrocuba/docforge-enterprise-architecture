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
      changes: "Review findings: customer-scoped order reads, mode switch, handover with conversation, fallback model evaluated; limits and confirmation of the two customer actions"
---

# Introduction {#sec-introduction}

The answer service is the one service behind the customer assistant and the agent copilot. This document records how it turns a question into a grounded, cited answer, and how it fails safely.

<!-- standards -->

## Purpose {#sec-purpose}

It designs the answer pipeline: the components that classify a question, fetch order and stock facts, retrieve the policy, compose the answer through the model gateway, carry out the two actions a customer may confirm and hand over to a person. It is written for the engineers who build and run it.

## Scope {#sec-scope}

In scope: the answer pipeline and its use of the AI platform, the Orders API, the stock data product, the Returns API and the voucher policy engine. The AI platform's own services and the contact centre are out of scope.

## References {#sec-references}

RFC 0001, ADR-0005, the architecture review of December 2025 and the handbook passages cited below.

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern |
| :--- | :--- |
| Customers | A right answer, or a person, quickly; nothing done without their confirmation |
| Finance | Vouchers only within the published policy |
| Call-centre agents | Suggestions they can trust and check |
| Customer operations | Answers follow the current policy |
| Data protection officer | Customers see only their own data; logs are masked |
| AI platform team | Every model call through the gateway |

# Context {#sec-context}

Customers ask in the web shop and the app; agents use the copilot in the checkout's assisted mode [@gai-handbook-22-6]. Both reach the answer service with the conversation and, for customers, the signed-in customer's token. Most questions are about an order's status, stock, returns, delivery or refunds [@gai-assumptions].

# Composition {#sec-composition}

@fig-lld-composition shows the components. The intent router classifies the question and gathers what the answer needs: the fact tools read the Orders API and the stock data product with the customer's token, and the retrieval client queries the policy index. The answer composer builds the prompt from the facts and passages and calls the model gateway. When the customer wants to return an item or a delay entitles them to a voucher, the composer proposes an action; the action tools check it, ask the customer to confirm and call the Returns API or the voucher policy engine. The handover passes the conversation to the contact centre.

```diagram
type: c4-component
id: fig-lld-composition
title: "Answer service"
alt: "Inside the answer service, the intent router asks the fact tools, which read the Orders API, and the retrieval client, which queries the policy index; it passes the facts and passages to the answer composer, which calls the model gateway and can propose an action to the action tools, which call the Returns API and the voucher policy engine after the customer confirms. The router can pass the conversation to the handover, which sends it to the contact centre."
boundaries:
  - {id: svc, label: "Answer service", contains: [router, facts, retrieval, composer, handover, actions]}
elements:
  - {id: orders, kind: system, external: true, label: "Orders API", description: "Order status", at: [0, 0]}
  - {id: facts, kind: component, label: "Fact tools", technology: "Customer-scoped clients", description: "Read only", at: [0, 1]}
  - {id: retrieval, kind: component, label: "Retrieval client", technology: "Index query", description: "Authoritative set only", at: [0, 2]}
  - {id: index, kind: database, external: true, label: "Policy index", technology: "Retrieval service", description: "AI platform", at: [0, 3]}
  - {id: router, kind: component, label: "Intent router", technology: "Classifier", description: "Order, policy or person", at: [1, 1]}
  - {id: composer, kind: component, label: "Answer composer", technology: "Prompt and citations", description: "Grounded answer", at: [1, 2]}
  - {id: gateway, kind: system, external: true, label: "Model gateway", description: "Three approved models", at: [1, 3]}
  - {id: contact, kind: system, external: true, label: "Contact centre", description: "Agent queues", at: [2, 0]}
  - {id: handover, kind: component, label: "Handover", technology: "Contact centre API", description: "With conversation", at: [2, 1]}
  - {id: actions, kind: component, label: "Action tools", technology: "Two write clients", description: "After confirmation", at: [2, 2]}
  - {id: writes, kind: system, external: true, label: "Returns and vouchers", description: "Returns API, voucher policy engine", at: [2, 3]}
relations:
  - {from: router, to: facts, label: "Facts"}
  - {from: router, to: retrieval, label: "Policy"}
  - {from: facts, to: orders, label: "Reads"}
  - {from: retrieval, to: index, label: "Queries"}
  - {from: router, to: composer, label: "Facts, passages"}
  - {from: composer, to: gateway, label: "Completion"}
  - {from: composer, to: actions, label: "Proposes"}
  - {from: actions, to: writes, label: "Confirmed"}
  - {from: router, to: handover, label: "Person"}
  - {from: handover, to: contact, label: "Conversation"}
```

# Logical Structure {#sec-logical_structure}

One deployable with six modules, each with only the credentials it needs. The fact tools hold read scopes for the Orders API and the stock data product. The action tools hold two write scopes, `returns:create` and `vouchers:request`. No module holds a scope to approve a refund or change an order, and only the answer composer calls the gateway. The model never calls a tool itself: it returns a proposal as structured data, and code decides what happens to it. The stock data product is read by the fact tools in the same way as the Orders API and is left out of the figure.

# Interfaces {#sec-interfaces}

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Channel request | In | Conversation identifier, message, channel, customer token or agent identity |
| Orders API | Out | Customer-scoped order endpoints; read scope only [@gai-handbook-12-3] |
| Stock data product | Out | Availability by item and location |
| Returns API | Out | Start a return for lines of the signed-in customer's order. The API checks the return period and the item itself; it does not trust the assistant's answer |
| Voucher policy engine | Out | Request a goodwill voucher for an order. The engine reads the delay from the Orders API and decides eligibility and amount |
| Policy index | Out | Query with filters: in the authoritative set, in force today |
| Model gateway | Out | Completion request with model class, conversation identifier and data classification [@gai-handbook-22-4] |
| Contact centre | Out | Handover with the conversation and the policies cited |

: Interfaces {#tbl-interfaces}

# Information {#sec-information}

Each indexed passage carries the policy identifier, its owner, its effective date, its retirement date if any, and whether it is in the authoritative set [@gai-handbook-22-4]. The index pipeline sets that last field: until the automatic check of finding AR-05 exists, it marks every document in the customer policy folders as authoritative, and a person compares the folders with the policy register each month. Each answer stores the conversation identifier, the passages and facts used, the model, the cost and the outcome (answered, action proposed, action done, confirmation rejected, handed over, off). A conversation that is handed over before the model is called is stored too, with those fields empty. Personal data is masked in stored answers. Each action stores the proposal, the text the customer confirmed, the time, the idempotency key and the result.

# Interaction {#sec-interaction}

@fig-lld-interaction shows what the service does when a customer asks whether an order can still be returned.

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
  - {from: svc, to: orders, label: "Read order"}
  - {from: orders, to: svc, label: "Delivered", kind: reply}
  - {from: svc, to: index, label: "Policy in force"}
  - {from: index, to: svc, label: "Passages", kind: reply}
  - {from: svc, to: gateway, label: "Grounded prompt"}
  - {from: gateway, to: svc, label: "Draft", kind: reply}
  - {from: svc, to: svc, label: "Cited answer to customer"}
```

# State Dynamics {#sec-state_dynamics}

The service runs in one of three modes: **assist** (answers and suggestions), **hand-over-all** (every customer conversation goes to agents, the copilot still suggests) and **off**. The AI incident process switches modes; a switch takes effect for new messages within a minute. A separate setting turns the two actions off while answers continue.

An action moves through five states: **proposed** by the composer, **checked** by the action tools, **confirmed** by the customer, then **done** or **refused** by the Returns API or the policy engine. A proposal that is not confirmed within 10 minutes expires [@gai-assumptions].

# Algorithms {#sec-algorithms}

```text
on message(conversation, text, identity):
  if mode == off:
    return finish(handover(conversation, reason="off"), outcome="off")
  if identity is customer and (mode == hand_over_all or asks_for_person(text)):
    return finish(handover(conversation), outcome="handed over")
  intent = router.classify(text)
  facts = fact_tools.read(intent, identity)          # customer-scoped, read only
  passages = retrieval.query(text, in_authoritative_set=true, in_force_on=today)
  if intent needs a policy and passages is empty:
    return finish(handover(conversation, reason="no policy"), outcome="handed over")
  draft = gateway.complete(prompt(facts, passages, text), model_class=route(intent))
  if not cites_only(draft, passages) or contradicts(draft, facts):
    return finish(handover(conversation, reason="ungrounded"), outcome="handed over")
  if draft.proposal:                                 # structured data, never free text
        reply, outcome = action_tools.propose(conversation, draft.proposal, facts, identity)
    return finish(reply, outcome)
  return finish(draft with citations, outcome="answered")

finish(reply, outcome):                              # the only way out of on message and on confirm
  log(conversation, passages, facts, model, cost, outcome)   # fields not yet known stay empty
  return reply

handover for an agent:                               # an agent is already in the conversation
  show "no suggestion" with the reason in the copilot

on propose(conversation, proposal, facts, identity):   # returns a reply and its outcome
  if actions_off or proposal.type not in {start_return, request_voucher}:
    return handover(conversation, reason="action not allowed"), "handed over"
  if proposal.order not in facts.orders_of(identity):
    return handover(conversation, reason="order not verified"), "handed over"
  if proposal.type == request_voucher:
    proposal.amount = policy_engine.quote(proposal.order)   # never from the model
  save(proposal, key = hash(conversation, proposal.type, proposal.order, proposal.lines))
  return confirmation_card(proposal), "action proposed"   # text built from the parameters by code

on confirm(key, identity):                           # a button in the channel, not a chat message
    proposal = load(key); conversation = proposal.conversation
  if proposal.expired or proposal.identity != identity:
    return finish(ask_again(), outcome="confirmation rejected")
  result = api_for(proposal.type).call(proposal, token=action_token(identity, proposal.order), key)
  if result.refused:
    return finish(handover(conversation, reason=result.reason), outcome="handed over")
  return finish(receipt(result), outcome="action done")
```

The mode applies to customers and agents differently. In hand-over-all, a customer goes straight to a person, while an agent's request still runs through the pipeline and gets a suggestion. In off, the customer goes to a person and the copilot shows nothing. Every path leaves through `finish`, so handovers, proposed actions and confirmed actions are logged like answers; without that, the daily sample would only see the conversations that went well.

An answer that is not grounded in the retrieved passages or contradicts the facts is never sent: the conversation goes to a person [@gai-handbook-22-4]. The check compares the answer with the passages it was given. It cannot tell that a passage itself should not have been in the index; that depends on the pipeline.

The confirmation card shows the order, the items and, for a voucher, the amount the engine returned. The customer therefore confirms what will happen, not what the model wrote about it. The action token is exchanged for the customer's token at confirmation, covers one order and lasts 5 minutes.

## Voucher rules {#sec-voucher_rules}

The policy engine belongs to customer operations. It applies the published goodwill policy to the delay the Orders API reports [@gai-assumptions]:

| Rule | Value |
| :--- | :--- |
| Delivery 2 to 4 days late | EUR 5 |
| Delivery 5 days late or more | EUR 10 |
| Vouchers per order | 1 |
| Vouchers per customer in 12 months through the assistant | 3; a further one goes to an agent |
| All vouchers through the assistant in a day | EUR 3,000; then every request goes to an agent and finance is told |

: Voucher rules {#tbl-vouchers}

No text a customer writes can change these values, because the request carries only the order number and a reason code. Letting the model propose an amount within a ceiling was rejected: customers who argued longer would be paid more.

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
| Returns API or policy engine times out | Client timeout, 5 seconds | Told that the request is being checked | One retry with the same idempotency key; then handover |
| Same confirmation sent twice | Idempotency key | One return or voucher; the first receipt is shown again | None needed |
| Return refused by the Returns API | API response | Handed to an agent with the reason | Counted per reason in the daily report |
| No policy passage found | Retrieval result | Handed to an agent | Policy owner told of the gap |
| Answer not grounded | Grounding check | Handed to an agent | Sampled in evaluation |
| Wrong answers above threshold | Daily sample, complaints | Hand-over-all mode within an hour | AI incident process |

: Error handling {#tbl-errors}

# Configuration {#sec-configuration}

| Setting | Value | Note |
| :--- | :--- | :--- |
| Mode | assist | Changed only by the AI incident process |
| Actions | on | Turned off without a release, by the same process |
| Groundedness release threshold | 95% on the evaluation set | Agreed by the AI governance board [@gai-assumptions] |
| Daily sample | 400 conversations | Reviewed by customer operations [@gai-assumptions] |
| Model classes | Small for classification, large for composition | Through the gateway |
| Index filter | Authoritative set, in force today | The flag is set by folder, not from the policy register, until the automatic check (AR-05); a person checks the folders monthly |

: Configuration {#tbl-configuration}

# Test Approach {#sec-test_approach}

The evaluation set of 4,800 questions, written and maintained by the policy owners, runs in the delivery pipeline before every prompt, model or index change; production is monitored for quality, cost and drift with human review samples [@gai-handbook-22-4]. Security tests cover order privacy, the two write scopes and attempts to raise a voucher or to act on another customer's order through the conversation. IT-RET-01 uses synthetic documents whose flags are set by the test, so it proves the filter. It does not prove that the pipeline sets the flags correctly; that rests on the monthly check until AR-05 closes. The traceability table names each test.

# Traceability {#sec-traceability}

<!-- lld-traceability -->
