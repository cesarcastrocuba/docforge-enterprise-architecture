# Governing generative AI in customer service

This is the brief the enterprise architecture team works from. Facts marked
*(handbook 22.6)* or similar come from the section of the *Enterprise Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the stock visibility case:
about 220 stores (180 of its own and, from November 2024, 40 of Vantmoor Stores),
a web shop, an app, a call centre and a marketplace channel
*(handbook A.1)*. Its strategy includes generative AI in customer service: an
assistant that answers customers' order questions and a copilot that helps
call-centre agents *(handbook 22.6)*. The AI strategy focuses on customer order
service, demand forecasting and product content *(handbook 22.6)*.

## 2. Business context and drivers

- **Experiments already running.** Several teams had started experiments, and vendors
  had enabled AI features in purchased suites *(handbook 22.6)*.
- **Regulation.** Customers are in the European Union, and the legal team asked how
  the AI Act applies *(handbook 22.6)*.
- **Scattered knowledge.** Knowledge about returns, delivery and refunds sat across
  the intranet, the acquired business's documents and team wikis *(handbook 22.6)*.
- **No AI governance.** The enterprise had ISO/IEC 27001 processes but nothing
  specific to AI *(handbook 22.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| AI systems | 47 found in discovery: 19 embedded in purchased products, 9 unapproved employee tools *(handbook 22.6)* |
| Customer service | Contacts from online and store customers; the call centre uses the checkout's assisted mode *(handbook 22.6)* |
| Order contacts | About 95,000 a month *(assumed)* |
| Policies | 140 scattered documents on returns, delivery and refunds *(handbook 22.6)* |
| Data and APIs | The Orders API and the stock data product from the stock visibility case *(handbook 12.3)* |
| Platforms | Developer, data, integration and store edge *(handbook 14.6)* |

## 4. The problem

Teams can each build an assistant, buy one embedded in the customer service product,
or wait for rules that do not yet exist. Each path either duplicates knowledge and
evaluation, cannot answer the questions customers actually ask, or leaves the
experiments ungoverned *(handbook 22.6)*. The chief risk officer's and chief
architect's question: *how do we put generative AI in front of customers safely,
once, and in a way the next domains can reuse?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Every AI system known and tiered | Share of inventoried systems with a tier | 0 | 100% of 47 *(handbook 22.6)* |
| Customers helped without waiting | Order contacts resolved without an agent | 0 | One third after six months *(handbook 22.6)* |
| Agents faster | Average handling time with the copilot | Today's | −15% *(assumed)* |
| Answers right | Complaints about wrong answers | — | Below the board's threshold *(handbook 22.6)* |
| One policy set | Policy documents | 140 | 1 authoritative set *(handbook 22.6)* |

## 6. Scope

**In scope:** the AI inventory and tiering; the decision to build both assistants on a
shared AI platform; the design of the customer assistant; its review, launch
readiness and first incident; the board deck.

**Out of scope:** demand forecasting and product content, the other two AI focus
areas; the two high-risk HR systems, which have their own deployer controls.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief risk officer | AI risk, regulation | Chairs the AI governance board (A) |
| Chief architect | Enterprise approach and platform | Designs it with the chief risk officer (R) |
| Head of customer operations | Contacts, policies, agents | Owns the policy set and the evaluation set (R) |
| Head of data | Knowledge, logs, evaluation data | Board member (C) |
| Legal and data protection | AI Act, GDPR | Board members (C) |
| AI platform team | Gateway, retrieval, evaluation | Builds and runs the fifth platform (R) |
| Customer assistant team | The assistant and copilot | Builds and runs them (R) |

## 8. Requirements

**From the handbook:** inventory every AI system, embedded and unapproved ones
included; tier each and set controls per tier; take use cases through intake,
experiment and a scale-or-stop decision; build on a shared platform with a model
gateway, evaluation and curated retrieval; give each knowledge source an owner and
currency rules; tell customers they talk to an AI and let them reach a person;
cite the policy used; monitor quality daily; define AI incidents *(handbook 22.2,
22.3, 22.4, 22.6)*.

## 9. Constraints

- Customers are in the EU. The AI Act's Article 50 requires people to be told that they
  are talking to an AI system; it applies from 2 August 2026, and the assistant meets it
  from launch *(handbook 22.3; Regulation (EU) 2024/1689)*.
- The assistant must use the Orders API and the stock data product, the basis of most
  customer questions *(handbook 22.6)*.
- Refunds are not approved autonomously until evaluation shows reliable accuracy
  *(handbook 22.6)*. The assistant's only actions are starting a return and requesting a
  goodwill voucher within policy, each confirmed by the customer *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- The copilot and the assistant for staff launch on 2 March 2026 and the assistant for
  customers from 4 March, after the Vantmoor webshop was
  retired in January 2026.
- The AI platform runs on the primary cloud with three approved models behind the
  gateway.
- The evaluation set has 4,800 questions, and a release needs 95% groundedness.

Open questions:

1. When may the assistant approve refunds, and under which threshold?
2. Which domain reuses the platform next: product content or store operations?
3. Who pays for human review samples as volumes grow?

## 11. What is asked of the architects

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| RFC 0001 | Engineering, design authority | Build both assistants on the shared AI platform |
| Architecture review | AI governance board | Is the design fit to experiment with customers? |
| Low-level design of the answer service | Assistant team | How an answer is grounded, cited and handed over |
| Production readiness review | Customer operations, risk | May it launch? |
| Postmortem of the return-period incident | AI governance board | What failed and what changes |
| Operating model of the AI organization | Executive board, AI governance board | How a central AI platform team and domain teams share the work |
| Board deck | Executive board | Six-month results and the next domain |

## How the documents answer the brief

1. **Know what exists.** Discovery found 47 systems and tiered every one: none
   prohibited, 2 high-risk as deployer, 21 elevated, 24 minimal *(handbook 22.6)*.
2. **Decide use cases on evidence.** Assistant and copilot funded; autonomous refunds
   deferred *(handbook 22.6)*.
3. **Build once on the platform.** Model gateway, evaluation service and retrieval over
   a curated customer policy base *(handbook 22.6)*.
4. **Fix the knowledge first.** 140 documents become one owned set reviewed monthly
   *(handbook 22.6)*.
5. **Control by tier.** Disclosure, a way to a person, cited policies, agent
   confirmation of copilot suggestions, daily quality monitoring *(handbook 22.6)*.

## Trade-offs accepted

- Buying the assistant embedded in the customer service SaaS product was rejected: it
  could not use the Orders API and the stock data product *(handbook 22.6)*.
- Separate assistants per channel were rejected: they would duplicate knowledge and
  evaluation *(handbook 22.6)*.

## What happened

- **A retired policy came back.** Two weeks after launch, monitoring showed the
  assistant giving some customers the acquired business's longer return period: its
  policy documents were still in the retrieval index, not retired with the acquired
  webshop. They were removed, the index pipeline now accepts only the authoritative
  policy set, and affected customers were honoured the longer period *(handbook 22.6)*.
- **The outcome.** After six months the assistant resolved 34% of order contacts
  without an agent, copilot handling time fell 18%, and complaints about wrong answers
  fell below the board's threshold *(handbook 22.6)*.

## Principles the design is reviewed against

Build only where differentiating; consumers depend on published products; data has
an owner *(handbook 6.2)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Context | The assistants on the AI platform | RFC 0001 |
| Components | The answer service and its two actions | Low-level design |
| Sequence | One customer question answered and cited | Low-level design |
| Units | Use cases proposed, funded and stopped | Board deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Models | Three approved models behind the model gateway | RFC 0001 |
| Retrieval | Index over the authoritative policy set only | RFC 0001, postmortem |
| Orders and stock | Orders API and stock data product | RFC 0001, low-level design |
| Evaluation | Shared evaluation service; daily samples | Low-level design, readiness review |
| Governance | AI governance board; AI management system aligned with ISO/IEC 42001 | Architecture review |

## Provenance

Derived from Sections 12.3, 16.7, 22.1, 22.2, 22.3, 22.4 and 22.6 of the
*Enterprise Architecture Handbook* by Franz César Castro Cuba, release v1.11.0, under
CC BY-SA 4.0. Quillmere Retail Group, its people and every figure marked *(assumed)*
are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Enterprise AI governance cases*: [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html)
- *Security architecture cases*: [Security of the customer service assistant](https://cesarcastrocuba.github.io/docforge-security-architecture/site/customer-assistant/index.html)
- *Enterprise AI governance cases*: [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html)

## Documents

- [Build the customer assistants on the shared AI platform](adr/0005-build-assistants-on-the-ai-platform/draft.md)
- [Architecture Review: Customer Answer Service](arch-review/draft.md)
- [Generative AI in customer service, six months on](deck/draft.md)
- [Low-Level Design: Customer Answer Service](lld/draft.md)
- [Operating Model: Enterprise AI](operating-model/draft.md)
- [Incident Postmortem: Assistant quoted a retired return period](postmortem/draft.md)
- [Production Readiness Review: Customer Assistant and Agent Copilot](readiness/draft.md)
- [Customer Assistants on the Shared AI Platform](rfc/draft.md)

Source: [Enterprise Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-enterprise-architecture/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.html), section 22.6.
