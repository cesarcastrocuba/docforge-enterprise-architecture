---
title: "Gap Analysis: Vantmoor Integration"
doc_type: "gap-analysis"
subtitle: "The two estates on Day 1 against the combined target"
scope: "Vantmoor's business, data, applications and technology, and the Quillmere blocks they move to"
baseline_date: "2024-11-01"
target_date: "2026-10-30"
version: "1.0.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2025-02-14"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Integration programme director"
    - "Domain architects"
  approvers:
    - "Integration programme board"
  history:
    - version: "1.0.0"
      date: "2025-02-14"
      author: "Chief architect"
      changes: "Gap matrices per domain and the grouping of gaps into the 19 work packages"
---

# Purpose and Scope {#sec-purpose_scope}

Quillmere Retail Group acquired Vantmoor Stores on 1 November 2024 and integrates it in 24 months [@acq-handbook-16-7]. This analysis compares the two estates on Day 1 with the combined target, building block by building block, and assigns each gap to one of the roadmap's 19 work packages [@acq-handbook-16-7].

The matrices are drawn at the level of building blocks. The repository holds the 74 consolidated gaps beneath them, each linked to a block below, with its owner, priority and dependencies [@acq-handbook-16-7]. Every one of the 19 work packages closes at least one block here, so a package without a gap, or a gap without a package, would show in the tables.

<!-- standards -->

# Baseline Architecture {#sec-baseline}

The baseline was harvested into Quillmere's repository in the first weeks after Day 1, reusing the twelve mandatory application attributes and linking each application to the capability map [@acq-handbook-16-7]. Vantmoor ran about 40 stores and a webshop on its own ERP, tills, payment service, HR system and directory, with the webshop hosted by a partner and the ERP in a colocation hall [@acq-assumptions].

# Target Architecture {#sec-target}

For each capability, the target states whether Quillmere's solution is adopted, Vantmoor's kept, or a new one introduced. Most capabilities adopt Quillmere's solution; Vantmoor's supplier collaboration portal is kept because it is better [@acq-handbook-16-7].

Three answers decide most of the gaps:

- **Vantmoor's ERP has no single successor.** Its ledger and purchasing move to Quillmere's ERP, its products to the PIM, and its orders, stock and replenishment to the group's order, stock and supply chain applications. That is why one retirement (A-06) waits for five other blocks.
- **Vantmoor's stores change once.** They move straight to the standard store profile. An interim link between the old tills and the group's systems was rejected, because it would have been a tenth bridge for a few months of use.
- **The portal is moved, not rebuilt.** It keeps its code and its suppliers' accounts; only its hosting and its link to an ERP change. B-03 shows no gap because this analysis covers Vantmoor's estate: the move of Quillmere's suppliers to the portal, and the end of Quillmere's own Supplier Portal, are planned in Quillmere's application portfolio.

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

# Stakeholder Concerns and Impact {#sec-impact}

Vantmoor's store managers asked when their tills change; that concern became the people gap B-04 and the waves of eight stores. Finance asked when it sees one report; the common chart of accounts is on the critical path for that reason [@acq-handbook-16-7]. The data protection officer asked how customers who have an account with both businesses are handled. Nobody can yet say how many there are, so D-03 stays open on that point: the first rehearsal on a full copy counts them, and the matching rule is approved by the data protection officer before any cutover date is confirmed.

Three gaps have no owner in Vantmoor's present organization and need one before tranche 2 starts: the relocated supplier portal (A-09), replenishment (A-11) and the removal of the bridges (T-09). Until then the integration programme director owns them.

# Transition and Next Steps {#sec-next_steps}

Dependency analysis puts identity and finance consolidation on the critical path, because almost every other package needs one directory and one chart of accounts. Product data consolidation precedes the commerce migration, which precedes the webshop's retirement [@acq-handbook-16-7]. The Vantmoor ERP has the most dependencies: five blocks must close before A-06 can, which is why its retirement ends the plan and why a delay in any of the five moves it. The roadmap places the work packages in three tranches, one transition architecture each.

| Tranche | Blocks with a gap that close | Blocks that hold the others up |
| :--- | ---: | :--- |
| 1 Stable Day 1 | 7 | T-08 group identity and D-05 chart of accounts |
| 2 Shared commerce | 8 | D-01 product data, then D-03 customers and A-03 payments, before A-01 the webshop |
| 3 Consolidated operations | 9 | A-04 tills, before T-01 the directory forest and A-06 the ERP |

: Blocks with a gap by tranche {#tbl-blocks-tranche}

HR (A-07) needs the group identity, not the end of the old directory. The order is the reverse: the forest (T-01) can go only when the old tills and the HR system no longer sign in to it. The hall (T-04) and the bridges (T-09) close last.
