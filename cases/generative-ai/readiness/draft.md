# Production Readiness Review: Customer Assistant and Agent Copilot

*Launch review of the customer answer service*

2026-02-20
<a id="sec-summary_and_decision"></a>

# Summary and Decision

The panel recommends **go with conditions**. The conditions the architecture review set are closed: AI incidents are defined and the switch to agents was rehearsed in production, the evaluation set now covers refunds and click and collect, handovers carry the conversation in every channel, and the fallback model passed the evaluation set. Customers can see facts only about their own orders, and the two actions they can confirm, starting a return and requesting a voucher, stay within policy. Statuses and results are illustrative [1].

Two medium items stay open with owners and dates: the automatic check of the index against the authoritative policy set (OE-06, a manual monthly check until June) and the red-team exercise for the app channel (SE-05). The assistant launches in the web shop first; the app follows when SE-05 closes.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-go_no_go"></a>

# Go/No-Go Rule

- **No-go** if any `high` item is `not-met` or `partial`.
- **Go with conditions** if every `high` item is `met` and every open `medium` item has an owner, a date and a control in place meanwhile.
- **Go** if every `high` and `medium` item is `met`.

The AI governance board signs the decision; the data protection officer can veto on any item touching personal data [2].

<a id="sec-scope_and_service"></a>

# Scope and Service Description

The review covers the answer service, its use of the AI platform's gateway, retrieval and evaluation services, the policy knowledge base and the handover to agents, as the low-level design describes them. The AI platform itself was reviewed separately. Release 1.0 serves the customer assistant in the web shop and app and the agent copilot in the assisted checkout [3].

<a id="sec-review_method"></a>

# Review Method

Items are grouped by the six Well-Architected pillars, with the controls of an elevated AI system added where they belong: disclosure and a human route under security, evaluation thresholds under performance efficiency, AI incidents and knowledge ownership under operational excellence [2]. Each item needs evidence the panel can open. Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 1.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 6 | 5 | 1 | 0 | 83.3% |
| Security | 6 | 5 | 1 | 0 | 83.3% |
| Reliability | 3 | 3 | 0 | 0 | 100.0% |
| Performance efficiency | 2 | 2 | 0 | 0 | 100.0% |
| Cost optimization | 2 | 1 | 1 | 0 | 50.0% |
| Sustainability | 2 | 2 | 0 | 0 | 100.0% |
| **Total** | **21** | **18** | **3** | **0** | **85.7%** |

Operational excellence carries the most weight for an AI service: the switch to agents, the daily sample and the policy owners are what keep a wrong answer from spreading. Security is strong after the penetration test and the updated impact assessment. Cost has one open low item, the cost-per-conversation report.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 2.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OE-06 | Operational excellence | Is the index checked automatically against the authoritative set? | Partial | Medium | Customer policy lead | 2026-06-30 |
| SE-05 | Security | Has the assistant been red-teamed for prompt injection and off-topic use? | Partial | Medium | Security architecture | 2026-03-20 |
| CO-01 | Cost optimization | Is cost per conversation reported daily per model? | Partial | Low | AI platform team | 2026-03-31 |

OE-06 is the item to watch: until the automatic check exists, the knowledge store must hold only the authoritative set, and the policy lead checks it monthly. No test covers this, because the retrieval test uses synthetic documents with flags set by the test. The panel discussed making OE-06 a high item and holding the launch. It kept it medium because the store has held only the consolidated set at each monthly check since November, and the daily sample would show a wrong policy within days.

<a id="sec-rollback"></a>

# Rollback and Launch Plan

<a id="tbl-launch"></a>**Table 3.** Launch steps

| Step | When | Rollback |
| :--- | :--- | :--- |
| Copilot for all agents; assistant for staff accounts | 2026-03-02 | Copilot off; assistant hand-over-all |
| Assistant for 20% of web shop customers | 2026-03-04 | Hand-over-all mode |
| Assistant for all web shop customers | 2026-03-09, if the daily sample stays under threshold | Same |
| Assistant in the app | When SE-05 closes | Same |

The rollback is a mode switch, not a redeployment: in hand-over-all mode every customer conversation goes to agents within a minute, and the copilot keeps suggesting.

<a id="sec-sign_off"></a>

# Sign-off

| Role | Decision |
| :--- | :--- |
| AI governance board (chief risk officer) | Go with conditions; the chief architect, who designed the service, did not vote |
| Supply chain domain architect | Go with conditions; the four conditions of the architecture review are met |
| Data protection officer | Go; no veto |
| Head of customer operations | Go with conditions; OE-06 owned |
| Security architecture | Go with conditions; SE-05 owned |

# References

1. DocForge enterprise architecture examples (2026). *Generative AI case: illustrative assumptions (cases/generative-ai/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.3: AI Governance and Regulation*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
