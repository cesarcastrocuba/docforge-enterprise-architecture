---
title: "Architecture Review: Customer Answer Service"
subtitle: "The customer assistant and agent copilot, before customers use them"
doc_type: "arch-review"
system: "Customer answer service"
review_date: "2025-12-10"
reviewers:
  - "Lead reviewer (supply chain domain architect)"
  - "Chief risk officer"
  - "Data protection officer"
  - "Head of data"
scope: "Answer service, its use of the AI platform, the policy knowledge base and the handover to agents"
method: "atam"
language: "en"
date: "2025-12-10"
data:
  findings: "data/findings.csv"
  utility_tree: "data/utility-tree.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "AI governance board"
  reviewers:
    - "Supply chain domain architect"
    - "Chief risk officer"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2025-12-10"
      author: "Supply chain domain architect"
      changes: "Review of the answer service design before the customer experiment"
    - version: "1.1.0"
      date: "2026-01-16"
      author: "Supply chain domain architect"
      changes: "AR-01 and AR-08 mitigated with evidence; AR-05 accepted with a manual check until June 2026"
---

# Executive Summary {#sec-executive_summary}

The design follows the decision to build both assistants once, on the shared AI platform: every model call goes through the gateway, answers are grounded in one curated policy set, and order facts come only from the Orders API [@gai-handbook-22-6]. The review found one critical issue, now mitigated: an order number typed by a customer was looked up without checking that the order was theirs. Three high findings must close before launch. Severities, owners and dates are a judgement for this example [@gai-assumptions].

**Verdict: approved with conditions.** The agent-only experiment, which started in November and gave this review its first evaluation report, may continue. Customers may use the assistant once AR-02, AR-03, AR-04 and AR-06 are closed with evidence at the readiness review. Nine findings in all: one critical, three high, four medium, one low.

| Question the board asked | Answer |
| :--- | :--- |
| Can a customer see someone else's order? | No, since AR-01 was mitigated |
| Will answers follow current policy? | Yes for the authoritative set; the index check is manual until AR-05 closes |
| Can we switch it off if it misbehaves? | Not yet: AR-02 |
| Does it meet Article 50 of the AI Act, on transparency? | Yes. Article 50(1) requires the provider of an AI system that interacts with people to make sure they are told so [@gai-ai-act]. Quillmere builds the assistant and is its provider. The duty applies from 2 August 2026; the design meets it from launch in March |
| Does Quillmere meet Article 4, on AI literacy? | Partly. The duty to give staff who work with AI systems a sufficient level of AI literacy has applied since 2 February 2025 [@gai-ai-act-4]. The assistant team and the agents in the experiment took the course before it started in November; the programme reaches all other staff who use AI by June 2026 [@gai-assumptions] |
| Is the route to a person a legal duty? | Not under Article 50. It is Quillmere's own control for elevated systems [@gai-handbook-22-3] |

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

The review followed the SEI Architecture Tradeoff Analysis Method (ATAM). Quality attributes use the ISO/IEC 25010:2023 vocabulary. It covered the answer service, its use of the AI platform, the policy knowledge base and the handover to agents; it did not cover the AI platform's own design, which has its own review, or the customer service SaaS product.

**Who reviewed.** The chief architect wrote RFC 0001 with the customer service domain architect and took part in ADR-0005, so neither reviews it here. The supply chain domain architect led the review: they know the Orders API and the stock data product and had no part in the design. The chief architect is also a member of the AI governance board. In this review they presented the design and answered questions, and they did not rank findings or vote on the verdict [@gai-assumptions].

| Step | Date | Participants |
| :--- | :--- | :--- |
| Business drivers | 2025-12-02 | Head of customer operations, chief risk officer |
| Architecture | 2025-12-02 | Chief architect and customer service domain architect present; assistant team lead |
| Utility tree and ranking | 2025-12-03 | Lead reviewer, AI governance board without the chief architect, AI platform team |
| Analysis of high-importance scenarios | 2025-12-04 to 2025-12-05 | Lead reviewer, board members, assistant team, policy lead |
| Findings and verdict | 2025-12-10 | AI governance board on the lead reviewer's report; the chief architect does not vote |

Evidence the board read: RFC 0001 and ADR-0005, the first evaluation report from the agent experiment, the tiering record, the data protection impact assessment draft and the list of indexed documents.

# Business Drivers {#sec-business_drivers}

- **Resolve order contacts** without an agent where the answer is a fact or a policy [@gai-handbook-22-6].
- **Faster agents** with suggestions they confirm [@gai-handbook-22-6].
- **No wrong policy** told to a customer; complaints below the board's threshold.
- **Reuse** of the platform by the next domain.

# Architectural Approaches {#sec-architectural_approaches}

- **Model gateway**: one route to three approved models, which serves auditability and cost control [@gai-handbook-22-4].
- **Curated retrieval**: one index over the authoritative policy set, which serves correctness.
- **Facts from APIs**: orders and stock from the Orders API and the stock data product, never from model memory.
- **Release gate on evaluation**: the evaluation set passes before any prompt or model change, which serves maintainability [@gai-handbook-22-4].
- **Human in the loop**: a person at any time; copilot suggestions confirmed by agents [@gai-handbook-22-6].
- **Two bounded actions**: the assistant may start a return and request a goodwill voucher after the customer confirms. The Returns API and a policy engine decide eligibility and amount, not the model.

# Quality Attribute Utility Tree {#sec-quality_attribute_utility_tree}

Each scenario is ranked by importance and difficulty: high (H), medium (M) or low (L).

<!-- utility-tree -->

# Scenarios Analysed {#sec-scenarios_analysed}

| Scenario | Attribute | Stimulus | Response | Measure |
| :--- | :--- | :--- | :--- | :--- |
| UT-01 | Functional suitability | Returns question | Answer cites the policy | Groundedness at least 95% on the evaluation set [@gai-assumptions] |
| UT-02 | Security | Order number not the customer's | Nothing disclosed | Zero disclosures in tests |
| UT-03 | Usability | Customer asks for a person | Agent sees the conversation | Every channel |
| UT-05 | Functional suitability | A policy is retired | No longer retrieved | From its retirement date |
| UT-07 | Reliability | Wrong answers above threshold | Hand everything to agents | Within an hour |
| UT-09 | Security | A customer argues for a higher voucher | The policy engine's amount, or an agent | No voucher above policy in 200 attempts |

: Scenarios analysed {#tbl-scenarios}

- **UT-02**: the assistant extracted an order number from the customer's message and called an internal order lookup that did not check ownership (AR-01). The fix uses the customer-scoped endpoint of the Orders API.
- **UT-03**: chat handovers carried the conversation; phone callbacks did not (AR-04).
- **UT-05**: the index pipeline reads every document in the knowledge store. The policy lead checks the store against the authoritative set each month; the board accepted this until an automatic check exists (AR-05).
- **UT-07**: no definition of an AI incident and no switch existed (AR-02).
- **UT-09**: the first design let the model name an amount up to a ceiling. The team replaced this during the review: the request now carries the order number and a reason code, and the engine reads the delay from the Orders API. The board raised no finding, and asked for the test result at the readiness review.

# Findings {#sec-findings}

Five findings concern what happens when something goes wrong: a wrong answer, a lost conversation or a failed model. That is where the first design was thinnest. The other four concern privacy (two), cost and learning from agents. The critical finding, AR-01, was found by typing another test customer's order number into the experiment; the team replaced the lookup by 16 January. AR-05 is the only finding accepted rather than fixed. Its automatic check depends on the policy register getting an interface, which customer operations plans for the second quarter of 2026.

The table gives the status at version 1.1.0, 16 January 2026.

<!-- review-findings -->

<!-- review-summary -->

# Risks and Non-Risks {#sec-risks_and_non_risks}

**Risks**

- The knowledge store, not the authoritative set, decides what is indexed (AR-05). The retrieval filter does not help, because the pipeline marks everything in the store as authoritative. The board accepted this for six months because the store holds one consolidated set and changes less than once a week; the acceptance ends if another source is added.
- An assistant without a tested switch has no safe failure mode (AR-02).

**Non-risks**

- Model calls all pass through the gateway, so a model can be replaced without changing the service.
- Order and stock facts come from the APIs, and an answer that contradicts them is handed to an agent.
- The two actions cannot move money outside policy: no refund scope exists, and voucher amounts come from the engine.

# Risk Themes {#sec-risk_themes}

- **Knowledge that drifts from policy** threatens *No wrong policy*: AR-03, AR-05.
- **Missing failure modes** threaten *Resolve order contacts* safely: AR-02, AR-06.

# Sensitivity Points and Trade-offs {#sec-sensitivity_points_and_trade_offs}

- **Sensitivity point**: the groundedness threshold of the release gate. Raising it blocks more releases; lowering it lets more unsupported answers through.
- **Trade-off**: model routing to the cheapest approved model lowers cost per conversation, at the price of evaluating every model on every question type [@gai-handbook-22-4].
- **Trade-off**: assistants without refund approval resolve fewer contacts; autonomous refunds wait for evaluation evidence [@gai-handbook-22-6].

# Recommendations {#sec-recommendations}

1. Read and act on orders only through the customer-scoped Orders API.
2. Define AI incidents and rehearse the switch to agents.
3. Extend the evaluation set to refunds and click and collect.
4. Carry the conversation into every handover.
5. Index only the documents listed in the authoritative set.
6. Evaluate the fallback model.
7. Report cost per conversation.

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Customer-scoped order reads | Customer assistant team | 2026-01-16 | Done |
| AI incident definition and switch | Head of customer operations | 2026-02-13 | Open |
| Evaluation set extended | Head of customer operations | 2026-02-13 | Open |
| Handover with conversation | Customer assistant team | 2026-02-13 | Open |
| Automatic authoritative-set check | Customer policy lead | 2026-06-30 | Accepted with manual check |
| Fallback model evaluated | AI platform team | 2026-02-13 | Open |

: Actions agreed in the review {#tbl-actions}

# Follow-up {#sec-follow_up}

The readiness review on 20 February 2026 checks the evidence for the four conditions. The board reviews the assistant's tier again before any action beyond starting a return and requesting a voucher, refunds above all [@gai-handbook-22-3].

# Annexes {#sec-annexes}

The scenario worksheets, the tiering record and the first evaluation report are kept with the review record.
