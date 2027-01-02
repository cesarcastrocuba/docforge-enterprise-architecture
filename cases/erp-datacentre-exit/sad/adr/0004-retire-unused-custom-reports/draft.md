# Retire custom ERP reports opened by fewer than five people a year

2025-10-17
<a id="sec-context"></a>

# Context and Problem Statement

The ERP carries hundreds of custom reports built over the years. Each one rebuilt on a new system costs design, build and test effort, and many are believed to be unused. A first analysis of twelve months of usage logs shows that fewer than five people opened about 40% of them [1]. Which custom reports should be rebuilt on the new systems or the data platform, and which retired?

The decision was escalated to the enterprise architecture board because retiring reports without replacement removes something business units may believe they need [1].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- Migrate only what the new systems need to operate.
- Evidence of use, not assertions of need.
- A safe way back for a report that turns out to matter.

<a id="sec-considered_options"></a>

# Considered Options

- Rebuild every custom report
- Ask each business unit which reports to keep
- Retire reports opened by fewer than five people in a year, from usage analysis

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Retire reports opened by fewer than five people in a year, from usage analysis", because it rests on evidence of use and removes about 40% of the custom reports from the migration [1]. A retired report's definition and last output are archived; a report owner can ask for it to be rebuilt on the data platform, with the request handled as new demand.

The threshold is five people rather than none, because a report opened by one or two people is usually an extract that the data platform's self-service already offers. Reports that a law, an auditor or the year-end calendar requires are kept whatever their use.

<a id="sec-consequences"></a>

## Consequences

- Good, because about 40% fewer reports to rebuild, test and run.
- Bad, because some users lose a report they opened rarely, such as for a year-end task.
- Neutral, because year-end reports are checked by hand against the calendar before retirement.

<a id="sec-confirmation"></a>

## Confirmation

Usage logs of twelve months are analysed per report; the list of retired reports is published to all ERP users four weeks before each slice cutover. Requests to rebuild a retired report are counted; more than ten would trigger a review of the rule. The finance systems lead reports the count to the design authority each quarter until the ERP is switched off.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Rebuild every custom report

- Good, because nobody loses anything.
- Bad, because it spends migration effort on reports that are not used.

## Ask each business unit which reports to keep

- Good, because owners are involved.
- Bad, because owners rarely give up a report when asked.

## Retire reports opened by fewer than five people in a year, from usage analysis

- Good, because the rule is measurable and the same for everyone.
- Bad, because rare but important reports need a manual check.

<a id="sec-more_information"></a>

# More Information

Decision record 0003 sets the slices whose migrations this rule reduces.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 19.6: Retiring the Legacy ERP*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
