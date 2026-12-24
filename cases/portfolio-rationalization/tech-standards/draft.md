---
title: "Technology Standards: Quillmere Retail Group"
doc_type: "tech-standards"
subtitle: "Standards Information Base, extract after the database consolidation"
scope: "Every new or changed system of the group; the extract shows the entries the rationalization changed"
version: "2.0.0"
status: "Approved"
owner: "Technology council"
review_date: "2026-03-31"
language: "en"
date: "2025-06-27"
data:
  standards: "data/standards.yaml"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Technology council"
  reviewers:
    - "Chief architect"
    - "Database category owner"
    - "Security architecture"
  approvers:
    - "Enterprise architecture board"
  history:
    - version: "1.0.0"
      date: "2024-03-29"
      author: "Chief architect"
      changes: "First yearly review: states, owners and review dates on every entry; published as code"
    - version: "2.0.0"
      date: "2025-06-27"
      author: "Database category owner"
      changes: "Database category after 18 months of consolidation; data centre hosting deprecated"
---

# Purpose and Scope {#sec-purpose_scope}

The catalogue lists the standards that every new or changed system of Quillmere Retail Group follows. The retailer's own catalogue holds 186 entries, each with a state, an owner and a review date, and is published as code so that deployment pipelines can read the lifecycle states [@port-handbook-6-6]. The entries of the acquired Vantmoor Stores that have no equivalent are being added to the same catalogue during the integration and are not counted here. This extract shows twenty entries: the legal and industry standards every domain names, and the entries the rationalization changed, chiefly the database category [@port-handbook-13-7]. Product names are examples of what such a catalogue holds, not recommendations.

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

An entry is proposed, trial, active, deprecated or obsolete. The retailer's own words for the last two are contained and retired: a contained product stays where it is used but is not deployed anew, and a retired one changes only under a decommissioning plan [@port-handbook-6-6]. In the first yearly review, 23 entries moved to contained and 9 were retired, among them two database versions approaching end of support [@port-handbook-6-6]: PostgreSQL 12, whose last release came in November 2024 [@port-postgresql-versions], and MySQL 8.0, which reaches end of life in April 2026 [@port-mysql-8-0].

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

Each entry is a legal or regulatory obligation, an industry standard or an organizational standard, as the TOGAF Standards Information Base classifies them.

<!-- standards-catalog -->

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

The first inventory found nine database products in 23 versions, two of them approaching end of support. The target catalogue kept two relational databases (one open source, one commercial for the ERP until its replacement), one document database and one cache, with a time-series database in trial. Eighteen months after that inventory of January 2024 the estate uses six database products in 11 versions, and no instance is on an unsupported version [@port-handbook-13-7]. The six are PostgreSQL, the ERP's commercial database, a second commercial database on hold, the document database, the cache and the time-series database in trial. The 11 versions include one instance group on PostgreSQL 13, which is upgraded before its last release in November 2025. Retirement dates of contained products follow the dispositions of the applications that use them.

# Governance and Review {#sec-governance}

Each category has an owner; the database category owner, in the platform team, reports version currency and product count to the technology council every quarter [@port-handbook-13-7]. An expired review date is a finding. Fourteen of the standards are checked automatically as guardrails in the landing zone and the pipelines; a team that cannot follow an active standard asks for a dated exception [@port-handbook-6-6].
