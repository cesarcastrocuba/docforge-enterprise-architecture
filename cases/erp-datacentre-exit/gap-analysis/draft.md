---
title: "Gap Analysis: Retiring the Legacy ERP"
doc_type: "gap-analysis"
subtitle: "Baseline versus target for the three slices"
scope: "Order and stock, merchandise planning, finance and procurement, and the ERP itself"
baseline_date: "2025-07-01"
target_date: "2028-09-30"
version: "1.0.0"
status: "Approved"
owner: "Chief architect"
language: "en"
date: "2025-09-12"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Programme design authority"
    - "Finance systems lead"
  approvers:
    - "Programme director"
  history:
    - version: "1.0.0"
      date: "2025-09-12"
      author: "Chief architect"
      changes: "Gap matrices and work packages for the ERP retirement programme"
---

# Purpose and Scope {#sec-purpose_scope}

This analysis compares the building blocks of the ERP-centred baseline with the target of the three slices: order and stock built, merchandise planning on SaaS, finance and procurement on a SaaS ERP, and the ERP switched off [@erp-handbook-19-6]. It lists every gap the programme must close, including the eliminations, because a roadmap that plans only what to build leaves the old systems running [@erp-handbook-19-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline}

The baseline is July 2025, month 0 of the programme. One ERP holds order, stock, finance, procurement and merchandise planning, with 96 interfaces, many of them direct, and custom reports maintained for business units [@erp-handbook-19-6]. The Orders API and the stock data product already exist from the stock visibility work [@erp-handbook-12-3].

# Target Architecture {#sec-target}

At the end of the programme, order and stock run on the retailer's platforms, merchandise planning and finance and procurement run on SaaS products, consumers use APIs rather than the ERP, older history is in a read-only archive, and the ERP's servers have left the data centre [@erp-handbook-19-6].

# Gap Matrices {#sec-gap_matrix}

Each matrix follows the TOGAF gap analysis technique: baseline building blocks as rows, target building blocks as columns, with New and Eliminated for what has no counterpart.

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

# Stakeholder Concerns and Impact {#sec-impact}

Finance remembers a failed upgrade six years earlier, so its gaps include people and process as well as systems: champions in each team and a close designed with finance users [@erp-handbook-19-6]. Business units asked about their custom reports; usage analysis showed that about 40% had not been opened in a year and could be retired [@erp-handbook-19-6].

# Transition and Next Steps {#sec-next_steps}

The gaps group into five work packages. WP-1 decouples consumers and retires unused reports; WP-2, WP-3 and WP-4 are the three slices in the order the programme set, order and stock first and finance last [@erp-handbook-19-6]; WP-5 switches the ERP off, archives its history and removes its servers in the data centre's final wave.
