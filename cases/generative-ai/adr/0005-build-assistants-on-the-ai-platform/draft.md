# Build the customer assistants on the shared AI platform

2025-10-31
<a id="sec-context"></a>

# Context and Problem Statement

Customer service is the first domain of the retailer's AI strategy: an assistant that answers customers' order questions and a copilot that helps call-centre agents [1]. Several teams had started experiments, and the customer service SaaS product offers an embedded assistant that the vendor has already enabled [1]. RFC 0001 proposed one answer service on the shared AI platform. Where should the assistants be built?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- Most customer questions need live order and stock facts [1].
- Knowledge, evaluation and controls built once, reusable by the next domain.
- Answers grounded in one authoritative policy set.
- Model use logged, evaluated and costed through the gateway [2].

<a id="sec-considered_options"></a>

# Considered Options

- Enable the assistant embedded in the customer service SaaS product
- Build one assistant per channel
- Build one answer service on the shared AI platform

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Build one answer service on the shared AI platform", because it is the only option that answers from the Orders API and the stock data product while building knowledge, evaluation and controls once [1]. The embedded SaaS assistant stays disabled and is recorded in the AI inventory as such.

The embedded assistant would have been in front of customers about two months earlier. That was judged worth less than answers about the customer's own order, which most contacts ask for. The decision is reviewed if the platform's gateway or evaluation service is not ready for the agents' experiment in November 2025.

<a id="sec-consequences"></a>

## Consequences

- Good, because the next domain reuses the gateway, retrieval and evaluation.
- Good, because web, app and phone give the same answer from the same policy.
- Bad, because the assistants wait for the platform's gateway and evaluation service.
- Bad, because customer operations must consolidate 140 policy documents before retrieval is built [1].

<a id="sec-confirmation"></a>

## Confirmation

The architecture review of the answer service checks that every model call goes through the gateway and that retrieval indexes only the authoritative policy set; the readiness review checks the evaluation results before launch.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Enable the assistant embedded in the customer service SaaS product

- Good, because it is the fastest to start.
- Bad, because it cannot use the Orders API and the stock data product [1].
- Bad, because evaluation and knowledge are the vendor's.

## Build one assistant per channel

- Good, because each channel team controls its own.
- Bad, because knowledge and evaluation are duplicated [1].

## Build one answer service on the shared AI platform

- Good, because order and stock facts, knowledge and evaluation are shared.
- Bad, because the platform is on the critical path.

<a id="sec-more_information"></a>

# More Information

RFC 0001 holds the design and the controls per tier. Enterprise Architecture Handbook, Sections 22.4 [2] and 22.6 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.6: Governing Generative AI in Customer Service*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 22.4: Shared AI Platforms and Data Foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
