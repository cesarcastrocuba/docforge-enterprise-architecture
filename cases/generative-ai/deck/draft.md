---
title: "Generative AI in customer service, six months on"
subtitle: "Governed once, built once, measured"
author: "Enterprise architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-09-25"
topic: "Generative AI governance"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Board · AI strategy
# Generative AI in customer service, six months on
What we governed, what it delivered, what we learned

Note:
Customer service was the first domain of the AI strategy: an assistant for customers' order questions and a copilot for call-centre agents [@gai-handbook, Section 22.6]. Three parts: how we govern AI, what the assistants delivered, and what we ask next.

---

<!-- layout: section -->
# How we govern AI
Know every system, tier it, control by tier

---

<!-- layout: cards -->
Kicker: What discovery found
# We had more AI than we knew

## Inventory
- 47 AI systems [@gai-handbook, Section 22.6]
- 19 embedded, 9 unapproved tools [@gai-handbook, Section 22.6]

## Tiers
- 0 prohibited, 2 high-risk [@gai-handbook, Section 22.6]
- 21 elevated, 24 minimal [@gai-handbook, Section 22.6]

## Governance
- Chaired by the chief risk officer
- Management system aligned with ISO/IEC 42001 [@gai-handbook, Section 22.6]

Source: [@gai-handbook, Section 22.6]

Note:
The two high-risk systems are HR features in purchased suites, where we are the deployer. The customer assistant is elevated: customer-facing with transparency obligations, but it does not decide on access to services.

---

<!-- layout: cards -->
Kicker: What the law asks
# We meet the AI Act's duty for the assistant; the HR systems have until 2027

## The assistant
- Must say that it is an AI system
- In force since August 2026; done since launch [@gai-ai-omnibus]

## Two HR systems
- High-risk; we are the deployer
- Rules moved to 2 December 2027 [@gai-ai-omnibus]

## What we do
- HR owners keep the original plan
- New actions of the assistant are tiered again first

Source: [@gai-ai-omnibus]

Note:
The duty to tell people that they talk to an AI system is Article 50 of the AI Act, Regulation (EU) 2024/1689 [@gai-ai-omnibus]. The amending regulation of July 2026 moved the obligations for high-risk uses in employment to 2 December 2027 [@gai-ai-omnibus]. The two HR systems have more time, and their owners keep the original plan. The same regulation changed Article 4 on AI literacy: providers and deployers must now take measures that support their staff's literacy, and need not guarantee a level [@gai-ai-omnibus]. We keep our training programme as it is.

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: Use cases on evidence
# Most AI ideas did not get funded, and some were stopped

```diagram
type: units
id: fig-deck-usecases
title: "AI use cases"
alt: "Thirty-one use cases proposed, twelve funded and six stopped after their experiment, drawn as squares of about three use cases each."
unit: "about three use cases"
note: "31 proposed, 12 funded, 6 stopped, rounded"
steps: ["Proposed", "Funded", "Stopped"]
series:
  - {label: "Use cases", counts: [10, 4, 2]}
```

Note:
Every use case went through intake, an experiment with success and stop criteria agreed in advance, and a scale-or-stop decision [@gai-handbook, Section 22.6]. Autonomous refund approval was deferred until evaluation shows reliable accuracy.

---

<!-- layout: section -->
# What the assistants delivered
One platform, one policy set

---

<!-- layout: cards -->
Kicker: Results after six months
# A third of order contacts resolved without an agent

## Customer assistant
- 34% of order contacts [@gai-handbook, Section 22.6]
- Resolved without an agent

## Agent copilot
- Handling time −18% [@gai-handbook, Section 22.6]
- Suggestions confirmed by agents

## Policies
- 140 documents to 1 set [@gai-handbook, Section 22.6]
- Owners, monthly review

Source: [@gai-handbook, Section 22.6]

Note:
Complaints about wrong answers are below the threshold the AI governance board agreed.

---

<!-- layout: cards -->
Kicker: What went wrong
# A retired policy came back through the index

## What happened
- Acquired business's longer return period
- Quoted to some customers

## Why
- Not retired with its webshop
- The index trusted the folder it sat in

## What changed
- Index takes only the policy set
- A weekly test plants a wrong document
- The longer period was honoured

Source: [@gai-handbook, Section 22.6]

Note:
Monitoring caught it two weeks after launch, later than we expected: earlier samples had passed because reviewers compared answers with the document cited, not with the current policy. The lesson goes beyond AI: a retired system's knowledge content is part of its retirement.

---

<!-- layout: section -->
# What we ask next
The next domain on the same platform

---

<!-- layout: cards -->
Kicker: Decisions for today
# Fund the next domain and keep refunds with agents

## Next domain
- Fund the product content experiment
- Same gateway, evaluation and stop criteria

## Refunds
- Approval stays with agents
- Reviewed when evaluation shows reliable accuracy

## Funding
- Keep the platform on the central budget
- Domains pay for their model use

Source: [@gai-handbook, Section 22.6]

---

<!-- layout: closing -->
# Three decisions: next domain, refunds and funding
If approved, the product content experiment starts on the same platform
