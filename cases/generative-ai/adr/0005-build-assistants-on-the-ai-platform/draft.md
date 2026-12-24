---
title: "Build the customer assistants on the shared AI platform"
doc_type: "adr"
adr_id: 5
status: "accepted"
date: "2025-10-31"
decision_makers:
  - "Programme design authority"
  - "Chief architect"
consulted:
  - "AI platform team"
  - "Head of customer operations"
  - "Data protection officer"
informed:
  - "AI governance board"
  - "Domain architects"
tags:
  - "ai"
  - "customer-service"
  - "platform"
language: "en"
---

# Context and Problem Statement {#sec-context}

Customer service is the first domain of the retailer's AI strategy: an assistant that answers customers' order questions and a copilot that helps call-centre agents [@gai-handbook-22-6]. Several teams had started experiments, and the customer service SaaS product offers an embedded assistant that the vendor has already enabled [@gai-handbook-22-6]. RFC 0001 proposed one answer service on the shared AI platform. Where should the assistants be built?

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- Most customer questions need live order and stock facts [@gai-handbook-22-6].
- Knowledge, evaluation and controls built once, reusable by the next domain.
- Answers grounded in one authoritative policy set.
- Model use logged, evaluated and costed through the gateway [@gai-handbook-22-4].

# Considered Options {#sec-considered_options}

- Enable the assistant embedded in the customer service SaaS product
- Build one assistant per channel
- Build one answer service on the shared AI platform

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Build one answer service on the shared AI platform", because it is the only option that answers from the Orders API and the stock data product while building knowledge, evaluation and controls once [@gai-handbook-22-6]. The embedded SaaS assistant stays disabled and is recorded in the AI inventory as such.

The embedded assistant would have been in front of customers about two months earlier. That was judged worth less than answers about the customer's own order, which most contacts ask for. The decision is reviewed if the platform's gateway or evaluation service is not ready for the agents' experiment in November 2025.

## Consequences {#sec-consequences}

- Good, because the next domain reuses the gateway, retrieval and evaluation.
- Good, because web, app and phone give the same answer from the same policy.
- Bad, because the assistants wait for the platform's gateway and evaluation service.
- Bad, because customer operations must consolidate 140 policy documents before retrieval is built [@gai-handbook-22-6].

## Confirmation {#sec-confirmation}

The architecture review of the answer service checks that every model call goes through the gateway and that retrieval indexes only the authoritative policy set; the readiness review checks the evaluation results before launch.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Enable the assistant embedded in the customer service SaaS product

- Good, because it is the fastest to start.
- Bad, because it cannot use the Orders API and the stock data product [@gai-handbook-22-6].
- Bad, because evaluation and knowledge are the vendor's.

## Build one assistant per channel

- Good, because each channel team controls its own.
- Bad, because knowledge and evaluation are duplicated [@gai-handbook-22-6].

## Build one answer service on the shared AI platform

- Good, because order and stock facts, knowledge and evaluation are shared.
- Bad, because the platform is on the critical path.

# More Information {#sec-more_information}

RFC 0001 holds the design and the controls per tier. Enterprise Architecture Handbook, Sections 22.4 [@gai-handbook-22-4] and 22.6 [@gai-handbook-22-6].
