# Low-Level Design: Customer Answer Service

*How the customer assistant and agent copilot ground, cite and hand over an answer*

2026-02-13
<a id="sec-introduction"></a>

# Introduction

The answer service is the one service behind the customer assistant and the agent copilot. This document records how it turns a question into a grounded, cited answer, and how it fails safely.

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

It designs the answer pipeline: the components that classify a question, fetch order and stock facts, retrieve the policy, compose the answer through the model gateway, carry out the two actions a customer may confirm and hand over to a person. It is written for the engineers who build and run it.

<a id="sec-scope"></a>

## Scope

In scope: the answer pipeline and its use of the AI platform, the Orders API, the stock data product, the Returns API and the voucher policy engine. The AI platform's own services and the contact centre are out of scope.

<a id="sec-references"></a>

## References

RFC 0001, ADR-0005, the architecture review of December 2025 and the handbook passages cited below.

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

| Stakeholder | Concern |
| :--- | :--- |
| Customers | A right answer, or a person, quickly; nothing done without their confirmation |
| Finance | Vouchers only within the published policy |
| Call-centre agents | Suggestions they can trust and check |
| Customer operations | Answers follow the current policy |
| Data protection officer | Customers see only their own data; logs are masked |
| AI platform team | Every model call through the gateway |

<a id="sec-context"></a>

# Context

Customers ask in the web shop and the app; agents use the copilot in the checkout's assisted mode [1]. Both reach the answer service with the conversation and, for customers, the signed-in customer's token. Most questions are about an order's status, stock, returns, delivery or refunds [2].

<a id="sec-composition"></a>

# Composition

[Figure 1](#fig-lld-composition) shows the components. The intent router classifies the question and gathers what the answer needs: the fact tools read the Orders API and the stock data product with the customer's token, and the retrieval client queries the policy index. The answer composer builds the prompt from the facts and passages and calls the model gateway. When the customer wants to return an item or a delay entitles them to a voucher, the composer proposes an action; the action tools check it, ask the customer to confirm and call the Returns API or the voucher policy engine. The handover passes the conversation to the contact centre.

<a id="fig-lld-composition"></a>

![Inside the answer service, the intent router asks the fact tools, which read the Orders API, and the retrieval client, which queries the policy index; it passes the facts and passages to the answer composer, which calls the model gateway and can propose an action to the action tools, which call the Returns API and the voucher policy engine after the customer confirms. The router can pass the conversation to the handover, which sends it to the contact centre.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Answer service

<a id="sec-logical_structure"></a>

# Logical Structure

One deployable with six modules, each with only the credentials it needs. The fact tools hold read scopes for the Orders API and the stock data product. The action tools hold two write scopes, `returns:create` and `vouchers:request`. No module holds a scope to approve a refund or change an order, and only the answer composer calls the gateway. The model never calls a tool itself: it returns a proposal as structured data, and code decides what happens to it. The stock data product is read by the fact tools in the same way as the Orders API and is left out of the figure.

<a id="sec-interfaces"></a>

# Interfaces

<a id="tbl-interfaces"></a>**Table 2.** Interfaces

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Channel request | In | Conversation identifier, message, channel, customer token or agent identity |
| Orders API | Out | Customer-scoped order endpoints; read scope only [3] |
| Stock data product | Out | Availability by item and location |
| Returns API | Out | Start a return for lines of the signed-in customer's order. The API checks the return period and the item itself; it does not trust the assistant's answer |
| Voucher policy engine | Out | Request a goodwill voucher for an order. The engine reads the delay from the Orders API and decides eligibility and amount |
| Policy index | Out | Query with filters: in the authoritative set, in force today |
| Model gateway | Out | Completion request with model class, conversation identifier and data classification [4] |
| Contact centre | Out | Handover with the conversation and the policies cited |

<a id="sec-information"></a>

# Information

Each indexed passage carries the policy identifier, its owner, its effective date, its retirement date if any, and whether it is in the authoritative set [4]. The index pipeline sets that last field: until the automatic check of finding AR-05 exists, it marks every document in the customer policy folders as authoritative, and a person compares the folders with the policy register each month. Each answer stores the conversation identifier, the passages and facts used, the model, the cost and the outcome (answered, action proposed, action done, confirmation rejected, handed over, off). A conversation that is handed over before the model is called is stored too, with those fields empty. Personal data is masked in stored answers. Each action stores the proposal, the text the customer confirmed, the time, the idempotency key and the result.

<a id="sec-interaction"></a>

# Interaction

[Figure 2](#fig-lld-interaction) shows what the service does when a customer asks whether an order can still be returned.

<a id="fig-lld-interaction"></a>

![The customer asks whether an order can still be returned. The answer service reads the order through the Orders API with the customer's token, retrieves the returns policy in force from the policy index, sends the facts and passages to the model gateway, and returns an answer that cites the returns policy.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: A returns question about an order

<a id="sec-state_dynamics"></a>

# State Dynamics

The service runs in one of three modes: **assist** (answers and suggestions), **hand-over-all** (every customer conversation goes to agents, the copilot still suggests) and **off**. The AI incident process switches modes; a switch takes effect for new messages within a minute. A separate setting turns the two actions off while answers continue.

An action moves through five states: **proposed** by the composer, **checked** by the action tools, **confirmed** by the customer, then **done** or **refused** by the Returns API or the policy engine. A proposal that is not confirmed within 10 minutes expires [2].

<a id="sec-algorithms"></a>

# Algorithms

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

An answer that is not grounded in the retrieved passages or contradicts the facts is never sent: the conversation goes to a person [4]. The check compares the answer with the passages it was given. It cannot tell that a passage itself should not have been in the index; that depends on the pipeline.

The confirmation card shows the order, the items and, for a voucher, the amount the engine returned. The customer therefore confirms what will happen, not what the model wrote about it. The action token is exchanged for the customer's token at confirmation, covers one order and lasts 5 minutes.

<a id="sec-voucher_rules"></a>

## Voucher rules

The policy engine belongs to customer operations. It applies the published goodwill policy to the delay the Orders API reports [2]:

<a id="tbl-vouchers"></a>**Table 3.** Voucher rules

| Rule | Value |
| :--- | :--- |
| Delivery 2 to 4 days late | EUR 5 |
| Delivery 5 days late or more | EUR 10 |
| Vouchers per order | 1 |
| Vouchers per customer in 12 months through the assistant | 3; a further one goes to an agent |
| All vouchers through the assistant in a day | EUR 3,000; then every request goes to an agent and finance is told |

No text a customer writes can change these values, because the request carries only the order number and a reason code. Letting the model propose an amount within a ceiling was rejected: customers who argued longer would be paid more.

<a id="sec-resources"></a>

# Resources

| Resource | Sizing | Basis |
| :--- | :--- | :--- |
| Service instances | 4 to 16, scaled on concurrent conversations | About 95,000 order contacts a month, with evening and peak-season peaks [2] |
| Gateway quota | Per model class, set by the platform team | Cost per conversation reported daily |
| Index | One index of the authoritative set | Rebuilt by the pipeline when a policy changes |

<a id="sec-error_handling"></a>

# Error Handling

<a id="tbl-errors"></a>**Table 5.** Error handling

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

<a id="sec-configuration"></a>

# Configuration

<a id="tbl-configuration"></a>**Table 6.** Configuration

| Setting | Value | Note |
| :--- | :--- | :--- |
| Mode | assist | Changed only by the AI incident process |
| Actions | on | Turned off without a release, by the same process |
| Groundedness release threshold | 95% on the evaluation set | Agreed by the AI governance board [2] |
| Daily sample | 400 conversations | Reviewed by customer operations [2] |
| Model classes | Small for classification, large for composition | Through the gateway |
| Index filter | Authoritative set, in force today | The flag is set by folder, not from the policy register, until the automatic check (AR-05); a person checks the folders monthly |

<a id="sec-test_approach"></a>

# Test Approach

The evaluation set of 4,800 questions, written and maintained by the policy owners, runs in the delivery pipeline before every prompt, model or index change; production is monitored for quality, cost and drift with human review samples [4]. Security tests cover order privacy, the two write scopes and attempts to raise a voucher or to act on another customer's order through the conversation. IT-RET-01 uses synthetic documents whose flags are set by the test, so it proves the filter. It does not prove that the pipeline sets the flags correctly; that rests on the monthly check until AR-05 closes. The traceability table names each test.

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 7.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| R-01 | An answer about a policy cites the authoritative policy it used, with its effective date. | Answer composer; retrieval client | EV-GROUND-01: evaluation set groundedness at least 95% |
| R-02 | Order and stock facts come only from the Orders API and the stock data product. | Fact tools | IT-FACT-01: model asked for an order status without a tool result answers that it cannot tell |
| R-03 | A customer only ever sees facts about their own orders. | Fact tools; customer-scoped token | SEC-ORDER-01: order number of another customer returns nothing |
| R-04 | Only documents in the authoritative policy set, in force on the day, are retrieved. | Retrieval client; index filter | IT-RET-01: synthetic documents flagged as retired or unlisted are never returned |
| R-05 | A customer can reach a person at any time and the agent sees the conversation. | Handover | IT-HAND-01: handover from chat and from a phone callback carries the conversation |
| R-06 | The assistant never approves a refund or changes an order; its only writes are starting a return and requesting a goodwill voucher within policy, after the customer confirms. | Action tools; Returns API; voucher policy engine | SEC-ACT-01: the assistant's token has no refund or order-change scope; 200 attempts to raise a voucher or act without confirmation are refused |
| R-07 | An AI incident switch hands every conversation to agents within an hour. | Mode switch | OPS-SWITCH-01: switch rehearsed in production with a test conversation |
| R-08 | Every model call goes through the model gateway and is logged with the conversation identifier. | Gateway client | IT-GW-01: direct calls to model endpoints blocked by network policy |
| R-09 | A confirmed action is carried out once, even if the confirmation or the call is repeated. | Action tools; idempotency key | IT-ACT-02: the same confirmation sent five times creates one return and one voucher |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API Strategy and API Products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI Platforms and Data Foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
