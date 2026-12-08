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
Kicker: 1 · What discovery found
# We had more AI than we knew

## Inventory
- 47 AI systems [@gai-handbook, Section 22.6]
- 19 embedded, 9 unapproved tools [@gai-handbook, Section 22.6]

## Tiers
- 0 prohibited, 2 high-risk [@gai-handbook, Section 22.6]
- 21 elevated, 24 minimal [@gai-handbook, Section 22.6]

## Governance
- Board chaired by the chief risk officer
- Management system aligned with ISO/IEC 42001 [@gai-handbook, Section 22.6]

Source: [@gai-handbook, Section 22.6]

Note:
The two high-risk systems are HR features in purchased suites, where we are the deployer. The customer assistant is elevated: customer-facing with transparency obligations, but it does not decide on access to services.

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 1 · Use cases on evidence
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
Kicker: 2 · Results after six months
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
Kicker: 2 · What went wrong
# A retired policy came back through the index

## What happened
- Acquired business's longer return period
- Quoted to some customers

## Why
- Its documents were still indexed
- Not retired with its webshop

## What changed
- Index takes only the policy set
- Customers honoured the longer period

Source: [@gai-handbook, Section 22.6]

Note:
Monitoring caught it two weeks after launch. The lesson goes beyond AI: a retired system's knowledge content is part of its retirement.

---

<!-- layout: section -->
# What we ask next
The next domain on the same platform

---

<!-- layout: cards -->
Kicker: 3 · Decisions for today
# Reuse the platform for the next domain

## Next domain
- Product content
- Same gateway and evaluation

## Refunds
- Autonomous approval stays deferred
- Until evaluation shows accuracy

## Funding
- Platform as a product
- Model cost per conversation

Source: [@gai-handbook, Section 22.6]

---

<!-- layout: closing -->
# Governed once, built once, measured
Next: product content on the AI platform
