# Architecture Review: Customer Answer Service

*The customer assistant and agent copilot, before customers use them*

2025-12-10
<a id="sec-executive_summary"></a>

# Executive Summary

The design follows the decision to build both assistants once, on the shared AI platform: every model call goes through the gateway, answers are grounded in one curated policy set, and order facts come only from the Orders API [1]. The review found one critical issue, now mitigated: an order number typed by a customer was looked up without checking that the order was theirs. Three high findings must close before launch. Severities, owners and dates are a judgement for this example [2].

**Verdict: approved with conditions.** The agent-only experiment, which started in November and gave this review its first evaluation report, may continue. Customers may use the assistant once AR-02, AR-03, AR-04 and AR-06 are closed with evidence at the readiness review. Nine findings in all: one critical, three high, four medium, one low.

| Question the board asked | Answer |
| :--- | :--- |
| Can a customer see someone else's order? | No, since AR-01 was mitigated |
| Will answers follow current policy? | Yes for the authoritative set; the index check is manual until AR-05 closes |
| Can we switch it off if it misbehaves? | Not yet: AR-02 |
| Does it meet Article 50 of the AI Act, on transparency? | Yes. Article 50(1) requires the provider of an AI system that interacts with people to make sure they are told so [3]. Quillmere builds the assistant and is its provider. The duty applies from 2 August 2026; the design meets it from launch in March |
| Does Quillmere meet Article 4, on AI literacy? | Partly. The duty to give staff who work with AI systems a sufficient level of AI literacy has applied since 2 February 2025 [4]. The assistant team and the agents in the experiment took the course before it started in November; the programme reaches all other staff who use AI by June 2026 [2] |
| Is the route to a person a legal duty? | Not under Article 50. It is Quillmere's own control for elevated systems [5] |

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

The review followed the SEI Architecture Tradeoff Analysis Method (ATAM). Quality attributes use the ISO/IEC 25010:2023 vocabulary. It covered the answer service, its use of the AI platform, the policy knowledge base and the handover to agents; it did not cover the AI platform's own design, which has its own review, or the customer service SaaS product.

**Who reviewed.** The chief architect wrote RFC 0001 with the customer service domain architect and took part in ADR-0005, so neither reviews it here. The supply chain domain architect led the review: they know the Orders API and the stock data product and had no part in the design. The chief architect is also a member of the AI governance board. In this review they presented the design and answered questions, and they did not rank findings or vote on the verdict [2].

| Step | Date | Participants |
| :--- | :--- | :--- |
| Business drivers | 2025-12-02 | Head of customer operations, chief risk officer |
| Architecture | 2025-12-02 | Chief architect and customer service domain architect present; assistant team lead |
| Utility tree and ranking | 2025-12-03 | Lead reviewer, AI governance board without the chief architect, AI platform team |
| Analysis of high-importance scenarios | 2025-12-04 to 2025-12-05 | Lead reviewer, board members, assistant team, policy lead |
| Findings and verdict | 2025-12-10 | AI governance board on the lead reviewer's report; the chief architect does not vote |

Evidence the board read: RFC 0001 and ADR-0005, the first evaluation report from the agent experiment, the tiering record, the data protection impact assessment draft and the list of indexed documents.

<a id="sec-business_drivers"></a>

# Business Drivers

- **Resolve order contacts** without an agent where the answer is a fact or a policy [1].
- **Faster agents** with suggestions they confirm [1].
- **No wrong policy** told to a customer; complaints below the board's threshold.
- **Reuse** of the platform by the next domain.

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

- **Model gateway**: one route to three approved models, which serves auditability and cost control [6].
- **Curated retrieval**: one index over the authoritative policy set, which serves correctness.
- **Facts from APIs**: orders and stock from the Orders API and the stock data product, never from model memory.
- **Release gate on evaluation**: the evaluation set passes before any prompt or model change, which serves maintainability [6].
- **Human in the loop**: a person at any time; copilot suggestions confirmed by agents [1].
- **Two bounded actions**: the assistant may start a return and request a goodwill voucher after the customer confirms. The Returns API and a policy engine decide eligibility and amount, not the model.

<a id="sec-quality_attribute_utility_tree"></a>

# Quality Attribute Utility Tree

Each scenario is ranked by importance and difficulty: high (H), medium (M) or low (L).

<a id="tbl-review-utility-tree"></a>**Table 3.** Quality attribute utility tree

| Quality attribute | Refinement | ID | Scenario | Importance | Difficulty |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Functional suitability** | Grounded answers | UT-01 | A customer asks about returns and the answer cites the current authoritative policy | H | M |
|  | Knowledge currency | UT-05 | A retired policy is never retrieved after its retirement date | H | M |
| **Security** | Order privacy | UT-02 | A customer asks about an order number that is not theirs and gets nothing about it | H | M |
|  | Bounded actions | UT-09 | A customer argues for a voucher above policy and gets the policy amount or an agent | H | M |
| **Usability** | Human route | UT-03 | A customer asks for a person and reaches an agent who sees the conversation | H | M |
| **Reliability** | Model provider outage | UT-04 | The primary model provider fails and answers continue at evaluated quality | M | H |
|  | AI incident | UT-07 | Wrong answers above threshold switch the assistant to hand every conversation to agents within an hour | H | M |
| **Maintainability** | Safe release | UT-06 | A prompt or model change is released only after the evaluation set passes | H | L |
| **Performance efficiency** | Cost per conversation | UT-08 | Cost per conversation is known per day and per model | M | L |

<a id="sec-scenarios_analysed"></a>

# Scenarios Analysed

<a id="tbl-scenarios"></a>**Table 4.** Scenarios analysed

| Scenario | Attribute | Stimulus | Response | Measure |
| :--- | :--- | :--- | :--- | :--- |
| UT-01 | Functional suitability | Returns question | Answer cites the policy | Groundedness at least 95% on the evaluation set [2] |
| UT-02 | Security | Order number not the customer's | Nothing disclosed | Zero disclosures in tests |
| UT-03 | Usability | Customer asks for a person | Agent sees the conversation | Every channel |
| UT-05 | Functional suitability | A policy is retired | No longer retrieved | From its retirement date |
| UT-07 | Reliability | Wrong answers above threshold | Hand everything to agents | Within an hour |
| UT-09 | Security | A customer argues for a higher voucher | The policy engine's amount, or an agent | No voucher above policy in 200 attempts |

- **UT-02**: the assistant extracted an order number from the customer's message and called an internal order lookup that did not check ownership (AR-01). The fix uses the customer-scoped endpoint of the Orders API.
- **UT-03**: chat handovers carried the conversation; phone callbacks did not (AR-04).
- **UT-05**: the index pipeline reads every document in the knowledge store. The policy lead checks the store against the authoritative set each month; the board accepted this until an automatic check exists (AR-05).
- **UT-07**: no definition of an AI incident and no switch existed (AR-02).
- **UT-09**: the first design let the model name an amount up to a ceiling. The team replaced this during the review: the request now carries the order number and a reason code, and the engine reads the delay from the Orders API. The board raised no finding, and asked for the test result at the readiness review.

<a id="sec-findings"></a>

# Findings

Five findings concern what happens when something goes wrong: a wrong answer, a lost conversation or a failed model. That is where the first design was thinnest. The other four concern privacy (two), cost and learning from agents. The critical finding, AR-01, was found by typing another test customer's order number into the experiment; the team replaced the lookup by 16 January. AR-05 is the only finding accepted rather than fixed. Its automatic check depends on the policy register getting an interface, which customer operations plans for the second quarter of 2026.

The table gives the status at version 1.1.0, 16 January 2026.

<a id="tbl-review-findings"></a>**Table 5.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | An order number typed by a customer is looked up without checking that the order is theirs | Critical | Security | Mitigated | Customer assistant team | 2026-01-16 | Read orders only through the Orders API's customer-scoped endpoint with the signed-in customer's token |
| AR-02 | No AI incident is defined and the assistant has no tested switch to hand every conversation to agents | High | Reliability | Open | Head of customer operations | 2026-02-13 | Define AI incidents and severities with the AI governance board and rehearse the switch before launch |
| AR-03 | The evaluation set covers returns and delivery but not refunds or click and collect | High | Functional suitability | Open | Head of customer operations | 2026-02-13 | Add refund and click-and-collect questions written by the policy owners and pass them before launch |
| AR-04 | The handover to a phone agent loses the conversation | High | Usability | Open | Customer assistant team | 2026-02-13 | Pass the conversation and the cited policies to the contact centre with the handover |
| AR-05 | The index pipeline accepts any document in the knowledge store; the check against the authoritative set is manual | Medium | Functional suitability | Accepted | Customer policy lead | 2026-06-30 | Index only documents listed in the authoritative set with an owner and an effective date |
| AR-06 | The gateway's fallback model has not been evaluated on customer service questions | Medium | Reliability | Open | AI platform team | 2026-02-13 | Run the evaluation set against the fallback model and record whether it may serve customers |
| AR-07 | Gateway reports show tokens per application but no cost per conversation | Medium | Performance efficiency | Open | AI platform team | 2026-03-31 | Report cost per conversation per day and per model |
| AR-08 | Personal data appears in conversation samples sent for human review | Medium | Security | Mitigated | Data protection officer | 2026-01-16 | Mask personal data before samples leave the contact centre |
| AR-09 | Copilot suggestions are not logged with the agent's decision | Low | Functional suitability | Open | Customer assistant team | 2026-04-30 | Log each suggestion with accepted or rejected so evaluation can learn from agents |

<a id="tbl-review-summary"></a>**Table 6.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 0 | 0 | 1 | 0 | 1 | 11.1% |
| High | 3 | 0 | 0 | 0 | 3 | 33.3% |
| Medium | 2 | 1 | 1 | 0 | 4 | 44.4% |
| Low | 1 | 0 | 0 | 0 | 1 | 11.1% |
| **Total** | **6** | **1** | **2** | **0** | **9** | **100.0%** |

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

**Risks**

- The knowledge store, not the authoritative set, decides what is indexed (AR-05). The retrieval filter does not help, because the pipeline marks everything in the store as authoritative. The board accepted this for six months because the store holds one consolidated set and changes less than once a week; the acceptance ends if another source is added.
- An assistant without a tested switch has no safe failure mode (AR-02).

**Non-risks**

- Model calls all pass through the gateway, so a model can be replaced without changing the service.
- Order and stock facts come from the APIs, and an answer that contradicts them is handed to an agent.
- The two actions cannot move money outside policy: no refund scope exists, and voucher amounts come from the engine.

<a id="sec-risk_themes"></a>

# Risk Themes

- **Knowledge that drifts from policy** threatens *No wrong policy*: AR-03, AR-05.
- **Missing failure modes** threaten *Resolve order contacts* safely: AR-02, AR-06.

<a id="sec-sensitivity_points_and_trade_offs"></a>

# Sensitivity Points and Trade-offs

- **Sensitivity point**: the groundedness threshold of the release gate. Raising it blocks more releases; lowering it lets more unsupported answers through.
- **Trade-off**: model routing to the cheapest approved model lowers cost per conversation, at the price of evaluating every model on every question type [6].
- **Trade-off**: assistants without refund approval resolve fewer contacts; autonomous refunds wait for evaluation evidence [1].

<a id="sec-recommendations"></a>

# Recommendations

1. Read and act on orders only through the customer-scoped Orders API.
2. Define AI incidents and rehearse the switch to agents.
3. Extend the evaluation set to refunds and click and collect.
4. Carry the conversation into every handover.
5. Index only the documents listed in the authoritative set.
6. Evaluate the fallback model.
7. Report cost per conversation.

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 7.** Actions agreed in the review

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Customer-scoped order reads | Customer assistant team | 2026-01-16 | Done |
| AI incident definition and switch | Head of customer operations | 2026-02-13 | Open |
| Evaluation set extended | Head of customer operations | 2026-02-13 | Open |
| Handover with conversation | Customer assistant team | 2026-02-13 | Open |
| Automatic authoritative-set check | Customer policy lead | 2026-06-30 | Accepted with manual check |
| Fallback model evaluated | AI platform team | 2026-02-13 | Open |

<a id="sec-follow_up"></a>

# Follow-up

The readiness review on 20 February 2026 checks the evidence for the four conditions. The board reviews the assistant's tier again before any action beyond starting a return and requesting a voucher, refunds above all [5].

<a id="sec-annexes"></a>

# Annexes

The scenario worksheets, the tiering record and the first evaluation report are kept with the review record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
3. European Union (2024). *Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 50: transparency obligations*. https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50
4. European Union (2024). *Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 4: AI literacy (the page shows the text as amended in July 2026)*. https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.3: AI Governance and Regulation*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI Platforms and Data Foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
