# Customer Assistants on the Shared AI Platform
<a id="sec-summary"></a>

# Summary

This RFC proposes that the customer assistant and the agent copilot are built once, on the shared AI platform: the model gateway for every model call, the evaluation service before every release, and retrieval over a curated customer policy knowledge base [1]. Both assistants answer from the Orders API and the stock data product, which are the basis of most customer questions. The policies are consolidated first, from 140 scattered documents into one authoritative set with owners in customer operations [1].

This document follows [IETF RFC structure](https://www.ietf.org/standards/rfcs/), [PEP 1 proposal lifecycle](https://peps.python.org/pep-0001/), [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-motivation"></a>

# Motivation

Customer service is the first domain of the retailer's AI strategy [1]. Discovery found 47 AI systems, among them nine unapproved employee tools and several experiments in customer service, each with its own prompts, its own copy of policies and no evaluation [1]. Governing by prohibition would push staff to personal accounts; the safe path has to be the easy one [2].

About 95,000 order contacts a month reach customer service, and most ask where an order is, whether an item is in stock, or how to return or refund [3]. The answers need live order and stock data and the current policy. Knowledge about returns, delivery and refunds sits across the intranet, the acquired business's documents and team wikis [1], so an assistant that retrieves from all of it will sometimes cite an outdated policy.

The RFC is written for the engineers who build the assistants and for the programme design authority, which decides it; the AI governance board reviews the result before customers use it.

<a id="sec-proposal"></a>

# Proposal and Detailed Design

[Figure 1](#fig-rfc-context) shows the proposal. Customers reach the assistant in the web shop and the app; agents use the copilot inside the checkout's assisted mode. Both call one answer service, which uses the AI platform for models, retrieval and evaluation, and the Orders API and stock data product for facts.

<a id="fig-rfc-context"></a>

![Customers ask the customer assistant in the web shop and app; call-centre agents use the agent copilot in the assisted checkout. Both use the answer service, which calls the AI platform for models, retrieval over the customer policy set and evaluation, reads orders through the Orders API and stock through the stock data product, and hands customers over to an agent in the contact centre.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Customer assistants on the AI platform

<a id="sec-platform_services"></a>

## Platform services used

<a id="tbl-platform"></a>**Table 1.** Platform services used by the assistants

| Platform service | How the assistants use it |
| :--- | :--- |
| Model gateway | Every model call; three approved models; routing by task and cost; logging for audit and evaluation; fallback when a provider fails [4] |
| Retrieval | One index over the authoritative customer policy set, with source, owner and effective date carried into every passage [4] |
| Evaluation service | The customer service evaluation set before every release; daily samples in production [4] |
| Guardrails | Content safety, personal data masking in logs, refusal outside customer service topics |

<a id="sec-controls"></a>

## Controls for an elevated system

The customer assistant is tiered elevated: customer-facing, with transparency obligations, but not high-risk, because it does not decide on access to services [1]. The controls follow the tier [2].

<a id="tbl-controls"></a>**Table 2.** Controls per assistant

| Control | Customer assistant | Agent copilot |
| :--- | :--- | :--- |
| Disclosure | Customers are told they talk to an AI assistant | Agents know suggestions are generated |
| Human route | A person at any time, with the conversation passed on | The agent decides |
| Grounding | Answers cite the policy used; order facts come only from the APIs | Suggestions cite the policy |
| Actions | No refund approval [1]; reads orders. Two writes, each confirmed by the customer: start a return, and request a goodwill voucher whose amount the policy engine sets | Suggestions need agent confirmation [1] |
| Release gate | Evaluation set passed at the thresholds agreed by the board | Same |
| Monitoring | Daily quality sample and complaints [1] | Weekly sample |

<a id="sec-knowledge_first"></a>

## Knowledge first

The 140 policy documents are consolidated into one authoritative set before retrieval is built: one version of each policy, a named owner in customer operations, an effective date, and a monthly review [1]. Only the authoritative set is to be indexed. A policy owner who changes a policy changes the index; nobody else can add a source. The low-level design decides how the pipeline enforces this.

<a id="sec-alternatives_considered"></a>

# Alternatives Considered

- **Buy the assistant embedded in the customer service SaaS product.** Fastest to start, but it could not use the Orders API and the stock data product, which answer most customer questions [1].
- **One assistant per channel.** Each channel team builds its own: duplicated knowledge, prompts and evaluation, and answers that differ between web and phone [1].
- **Wait for a complete AI governance framework.** Keeps risk low on paper while the experiments continue ungoverned.
- **One answer service on the shared platform (proposed).** Knowledge, evaluation and controls built once and reused by the next domain.

<a id="tbl-options"></a>**Table 3.** Options compared

| Option | Uses order and stock facts | Knowledge and evaluation | Reuse by the next domain | Time to first customer |
| :--- | :--- | :--- | :--- | :--- |
| Embedded in SaaS | No | The vendor's | None | Shortest |
| One per channel | Yes | Duplicated | None | Medium |
| Wait | — | — | — | None |
| Shared platform | Yes | Once | Yes | Medium |

<a id="sec-drawbacks_and_risks"></a>

# Drawbacks and Risks

- **The platform is on the critical path.** The assistants wait for the gateway and the evaluation service; the platform team commits to both before the experiment.
- **Consolidating policies is business work.** Customer operations must decide 140 documents' worth of differences; the experiment does not start until the returns, delivery and refunds policies are done.
- **Model cost grows with adoption.** Cost per conversation is reported from the first day, and routing sends simple questions to the cheapest approved model [4].
- **An action can be provoked by the conversation.** A customer, or text a customer pastes, may try to obtain a voucher or act on another order. The assistant's token covers only the signed-in customer, the model proposes and code decides, and there is no refund scope to abuse.
- **A wrong answer is public.** Citations, the human route and daily monitoring limit the damage; an AI incident can switch the assistant to hand everything to agents.

<a id="sec-migration_and_rollout"></a>

# Migration and Rollout

<a id="tbl-rollout"></a>**Table 4.** Rollout steps

| Step | Done when | Rollback |
| :--- | :--- | :--- |
| Policy set consolidated | Returns, delivery and refunds policies have owners and effective dates | — |
| Experiment with agents only | Copilot used by one team for four weeks; evaluation thresholds met | Copilot switched off |
| Architecture review | AI governance board approves the design | — |
| Readiness review | Go decision recorded | — |
| Customer assistant live | Web shop and app, with the human route | Assistant hands every conversation to agents |

<a id="sec-security_and_privacy"></a>

# Security and Privacy

Customers are authenticated before the assistant reads their orders, and the assistant reads only the signed-in customer's orders through the Orders API. Its write access is limited to starting a return and requesting a voucher, with a token issued per confirmed action. Personal data is masked in conversation logs; full transcripts are kept only in the contact centre under its retention rules. The gateway sends customer data only to the models the data protection officer approved for it [4]. The data protection impact assessment is updated before launch.

<a id="sec-open_questions"></a>

# Open Questions

- Under which evaluation result may the assistant approve small refunds?
- Do store staff get the copilot, or a separate assistant on the same service?

<a id="sec-decision_record"></a>

# Decision Record

Accepted by the programme design authority on 31 October 2025 [3]. Both assistants are built on the AI platform; the embedded SaaS assistant is not enabled. ADR-0005 records the decision. The AI governance board reviews the design before customers use it.

<a id="sec-references"></a>

# Related Documents

- *Decision record 0005*: the decision this RFC led to.
- *Operating Model: Enterprise AI*: who runs the platform and who owns the use case.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.3: AI Governance and Regulation*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
3. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI Platforms and Data Foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
