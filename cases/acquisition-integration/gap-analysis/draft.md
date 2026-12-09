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

The matrices are drawn at the level of building blocks. The repository holds the 74 consolidated gaps beneath them, each linked to a block below, with its owner, priority and dependencies [@acq-handbook-16-7].

<!-- standards -->

# Baseline Architecture {#sec-baseline}

The baseline was harvested into Quillmere's repository in the first weeks after Day 1, reusing the twelve mandatory application attributes and linking each application to the capability map [@acq-handbook-16-7]. Vantmoor ran about 40 stores and a webshop on its own ERP, tills, payment service, HR system and directory, with the webshop hosted by a partner and the ERP in a colocation hall [@acq-assumptions].

# Target Architecture {#sec-target}

For each capability, the target states whether Quillmere's solution is adopted, Vantmoor's kept, or a new one introduced. Most capabilities adopt Quillmere's solution; Vantmoor's supplier collaboration portal is kept because it is better [@acq-handbook-16-7].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

# Stakeholder Concerns and Impact {#sec-impact}

Vantmoor's store managers asked when their tills change; that concern became the people gap B-04 and the waves of eight stores. Finance asked when it sees one report; the common chart of accounts is on the critical path for that reason [@acq-handbook-16-7]. The data protection officer asked how customer accounts that share an email address are handled; the solution of D-03 forbids merging on email alone.

# Transition and Next Steps {#sec-next_steps}

Dependency analysis puts identity and finance consolidation on the critical path, because almost every other package needs one directory and one chart of accounts. Product data consolidation precedes the commerce migration, which precedes the webshop's retirement [@acq-handbook-16-7]. The roadmap places the work packages in three tranches, one transition architecture each.
