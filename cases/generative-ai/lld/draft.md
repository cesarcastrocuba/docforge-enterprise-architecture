# Low-Level Design: Customer Answer Service

*How the customer assistant and agent copilot ground, cite and hand over an answer*

2026-02-13
<a id="sec-introduction"></a>

# Introduction

The answer service is the one service behind the customer assistant and the agent copilot. This document records how it turns a question into a grounded, cited answer, and how it fails safely.

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

It designs the answer pipeline: the components that classify a question, fetch order and stock facts, retrieve the policy, compose the answer through the model gateway and hand over to a person. It is written for the engineers who build and run it.

<a id="sec-scope"></a>

## Scope

In scope: the answer pipeline and its use of the AI platform, the Orders API and the stock data product. The AI platform's own services and the contact centre are out of scope.

<a id="sec-references"></a>

## References

RFC 0001, ADR-0005, the architecture review of December 2025 and the handbook passages cited below.

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

| Stakeholder | Concern |
| :--- | :--- |
| Customers | A right answer, or a person, quickly |
| Call-centre agents | Suggestions they can trust and check |
| Customer operations | Answers follow the current policy |
| Data protection officer | Customers see only their own data; logs are masked |
| AI platform team | Every model call through the gateway |

<a id="sec-context"></a>

# Context

Customers ask in the web shop and the app; agents use the copilot in the checkout's assisted mode [1]. Both reach the answer service with the conversation and, for customers, the signed-in customer's token. Most questions are about an order's status, stock, returns, delivery or refunds [2].

<a id="sec-composition"></a>

# Composition

[Figure 1](#fig-lld-composition) shows the components. The intent router classifies the question and gathers what the answer needs: the fact tools read the Orders API and the stock data product with the customer's token, and the retrieval client queries the policy index. The answer composer builds the prompt from the facts and passages and calls the model gateway; the handover passes the conversation to the contact centre.

<a id="fig-lld-composition"></a>

![Inside the answer service, the intent router asks the fact tools, which read the Orders API, and the retrieval client, which queries the policy index; it passes the facts and passages to the answer composer, which calls the model gateway. The router can pass the conversation to the handover, which sends it to the contact centre.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Answer service

<a id="sec-logical_structure"></a>

# Logical Structure

One deployable with five modules. Only the fact tools hold credentials for the Orders API and the stock data product, and only with read scopes; only the answer composer calls the gateway. The stock data product is read by the fact tools in the same way as the Orders API and is left out of the figure.

<a id="sec-interfaces"></a>

# Interfaces

<a id="tbl-interfaces"></a>**Table 2.** Interfaces

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Channel request | In | Conversation identifier, message, channel, customer token or agent identity |
| Orders API | Out | Customer-scoped order endpoints; read scope only [3] |
| Stock data product | Out | Availability by item and location |
| Policy index | Out | Query with filters: in the authoritative set, in force today |
| Model gateway | Out | Completion request with model class, conversation identifier and data classification [4] |
| Contact centre | Out | Handover with the conversation and the policies cited |

<a id="sec-information"></a>

# Information

Each indexed passage carries the policy identifier, its owner, its effective date, its retirement date if any, and whether it is in the authoritative set [4]. Each answer stores the conversation identifier, the passages and facts used, the model, the cost and the outcome (answered, handed over). Personal data is masked in stored answers.

<a id="sec-interaction"></a>

# Interaction

[Figure 2](#fig-lld-interaction) shows a returns question about an order.

<a id="fig-lld-interaction"></a>

![The customer asks whether an order can still be returned. The answer service reads the order through the Orders API with the customer's token, retrieves the returns policy in force from the policy index, sends the facts and passages to the model gateway, and returns an answer that cites the returns policy.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: A returns question about an order

<a id="sec-state_dynamics"></a>

# State Dynamics

The service runs in one of three modes: **assist** (answers and suggestions), **hand-over-all** (every customer conversation goes to agents, the copilot still suggests) and **off**. The AI incident process switches modes; a switch takes effect for new messages within a minute.

<a id="sec-algorithms"></a>

# Algorithms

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

An answer that is not grounded in the retrieved passages or contradicts the facts is never sent: the conversation goes to a person [4].

<a id="sec-resources"></a>

# Resources

| Resource | Sizing | Basis |
| :--- | :--- | :--- |
| Service instances | 4 to 16, scaled on concurrent conversations | About 95,000 order contacts a month, with evening and peak-season peaks [2] |
| Gateway quota | Per model class, set by the platform team | Cost per conversation reported daily |
| Index | One index of the authoritative set | Rebuilt by the pipeline when a policy changes |

<a id="sec-error_handling"></a>

# Error Handling

<a id="tbl-errors"></a>**Table 4.** Error handling

| Failure | Detected by | Effect on customers | Recovery |
| :--- | :--- | :--- | :--- |
| Primary model provider down | Gateway health | None: the evaluated fallback model answers | Automatic |
| Orders API down | Fact tool errors | Order questions handed to agents | Automatic when the API returns |
| No policy passage found | Retrieval result | Handed to an agent | Policy owner told of the gap |
| Answer not grounded | Grounding check | Handed to an agent | Sampled in evaluation |
| Wrong answers above threshold | Daily sample, complaints | Hand-over-all mode within an hour | AI incident process |

<a id="sec-configuration"></a>

# Configuration

<a id="tbl-configuration"></a>**Table 5.** Configuration

| Setting | Value | Note |
| :--- | :--- | :--- |
| Mode | assist | Changed only by the AI incident process |
| Groundedness release threshold | 95% on the evaluation set | Agreed by the AI governance board [2] |
| Daily sample | 400 conversations | Reviewed by customer operations [2] |
| Model classes | Small for classification, large for composition | Through the gateway |
| Index filter | Authoritative set, in force today | Manual check of the knowledge store monthly until the automatic check (AR-05) |

<a id="sec-test_approach"></a>

# Test Approach

The evaluation set of 4,800 questions, written and maintained by the policy owners, runs in the delivery pipeline before every prompt, model or index change; production is monitored for quality, cost and drift with human review samples [4]. Security tests cover order privacy and the absence of write scopes. The traceability table names each test.

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 6.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| R-01 | An answer about a policy cites the authoritative policy it used, with its effective date. | Answer composer; retrieval client | EV-GROUND-01: evaluation set groundedness at least 95% |
| R-02 | Order and stock facts come only from the Orders API and the stock data product. | Fact tools | IT-FACT-01: model asked for an order status without a tool result answers that it cannot tell |
| R-03 | A customer only ever sees facts about their own orders. | Fact tools; customer-scoped token | SEC-ORDER-01: order number of another customer returns nothing |
| R-04 | Only documents in the authoritative policy set, in force on the day, are retrieved. | Retrieval client; index filter | IT-RET-01: retired and unlisted documents never returned |
| R-05 | A customer can reach a person at any time and the agent sees the conversation. | Handover | IT-HAND-01: handover from chat and from a phone callback carries the conversation |
| R-06 | The assistant never approves a refund or changes an order; its only writes are starting a return and requesting a goodwill voucher within policy, after the customer confirms. | Customer-scoped tools; voucher policy engine | SEC-ACT-01: the assistant's token has no refund or order-change scope; a voucher above policy is refused |
| R-07 | An AI incident switch hands every conversation to agents within an hour. | Mode switch | OPS-SWITCH-01: switch rehearsed in production with a test conversation |
| R-08 | Every model call goes through the model gateway and is logged with the conversation identifier. | Gateway client | IT-GW-01: direct calls to model endpoints blocked by network policy |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing generative AI in customer service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 12.3: API strategy and API products*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI platforms and data foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.0.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
