# Technology Standards: Quillmere Retail Group

*Standards Information Base, extract after the database consolidation*

2025-06-27
<a id="sec-purpose_scope"></a>

# Purpose and Scope

The catalogue lists the standards that every new or changed system of Quillmere Retail Group follows. The retailer's own catalogue holds 186 entries, each with a state, an owner and a review date, and is published as code so that deployment pipelines can read the lifecycle states [1]. The entries of the acquired Vantmoor Stores that have no equivalent are being added to the same catalogue during the integration and are not counted here. This extract shows twenty entries: the legal and industry standards every domain names, and the entries the rationalization changed, chiefly the database category [2]. Product names are examples of what such a catalogue holds, not recommendations.

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

An entry is proposed, trial, active, deprecated or obsolete. The retailer's own words for the last two are contained and retired: a contained product stays where it is used but is not deployed anew, and a retired one changes only under a decommissioning plan [1]. In the first yearly review, 23 entries moved to contained and 9 were retired, among them two database versions approaching end of support [1]: PostgreSQL 12, whose last release came in November 2024 [3], and MySQL 8.0, which reaches end of life in April 2026 [4].

<a id="tbl-standards-summary"></a>**Table 1.** Standards by domain and lifecycle stage

| Domain | Proposed | Trial | Active | Deprecated | Obsolete |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Business | 0 | 0 | 3 | 0 | 0 |
| Data | 0 | 1 | 4 | 2 | 2 |
| Application | 0 | 0 | 3 | 1 | 0 |
| Technology | 1 | 0 | 2 | 1 | 0 |

<a id="sec-catalog"></a>

# Standards Catalogue

Each entry is a legal or regulatory obligation, an industry standard or an organizational standard, as the TOGAF Standards Information Base classifies them.

<a id="tbl-standards-business"></a>**Table 2.** Business standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Accessibility | **WCAG 2.2 AA** | Industry | Standard (active) | 2026-06-30 |
| Card payments | **PCI DSS 4.0.1** | Industry | Standard (active) | 2026-03-31 |
| Personal data | **GDPR** | Legal and regulatory | Standard (active) | 2026-03-31 |

<a id="tbl-standards-data"></a>**Table 3.** Data standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Cache | **In-memory cache (managed)** | Organizational | Standard (active) | 2026-06-30 |
| Dates and times | **ISO 8601** | Industry | Standard (active) | 2026-12-31 |
| Document database | **Document database (managed)** | Organizational | Standard (active) | 2026-06-30 |
| Relational database | **PostgreSQL 16** | Organizational | Standard (active) | 2026-03-31 |
| Relational database | **Commercial relational database (ERP-certified)** | Organizational | Phasing out (deprecated) | 2026-03-31 |
| Relational database | **Second commercial relational database** | Organizational | Phasing out (deprecated) | 2026-03-31 |
| Relational database | **MySQL 8.0** | Organizational | Retired (obsolete) | — |
| Relational database | **PostgreSQL 12** | Organizational | Retired (obsolete) | — |
| Time series | **Time-series database** | Organizational | Provisional (trial) | 2025-12-31 |

<a id="tbl-standards-application"></a>**Table 4.** Application standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| API description | **OpenAPI 3.1** | Industry | Standard (active) | 2026-06-30 |
| Authentication and authorization | **OAuth 2.0 and OpenID Connect** | Industry | Standard (active) | 2026-06-30 |
| Event envelope | **CloudEvents 1.0** | Industry | Standard (active) | 2026-06-30 |
| Integration style | **File transfer between applications** | Organizational | Phasing out (deprecated) | 2026-03-31 |

<a id="tbl-standards-technology"></a>**Table 5.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Cloud governance | **Resource tagging policy** | Organizational | Standard (active) | 2026-03-31 |
| Container platform | **Kubernetes (managed)** | Industry | Standard (active) | 2026-06-30 |
| Edge computing | **WebAssembly at the store edge** | Industry | Proposed | — |
| Hosting | **Virtual machines in the owned data centre** | Organizational | Phasing out (deprecated) | 2026-03-31 |

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 6.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **PostgreSQL 12** | Retired (obsolete) | PostgreSQL 16 | Out of community support; instances migrated to the managed service |
| **Commercial relational database (ERP-certified)** | Phasing out (deprecated) | PostgreSQL 16 | Only for the ERP until its replacement; no new use |
| **Second commercial relational database** | Phasing out (deprecated) | PostgreSQL 16 | On hold; retirement dates follow the dispositions of the applications using it |
| **MySQL 8.0** | Retired (obsolete) | PostgreSQL 16 | End of life in April 2026; last instance migrated in May 2025 |
| **File transfer between applications** | Phasing out (deprecated) | OpenAPI 3.1 | No new point-to-point files; existing ones move with their applications |
| **Virtual machines in the owned data centre** | Phasing out (deprecated) | Kubernetes (managed) | Data centre exit within three years |

The first inventory found nine database products in 23 versions, two of them approaching end of support. The target catalogue kept two relational databases (one open source, one commercial for the ERP until its replacement), one document database and one cache, with a time-series database in trial. Eighteen months after that inventory of January 2024 the estate uses six database products in 11 versions, and no instance is on an unsupported version [2]. The six are PostgreSQL, the ERP's commercial database, a second commercial database on hold, the document database, the cache and the time-series database in trial. The 11 versions include one instance group on PostgreSQL 13, which is upgraded before its last release in November 2025. Retirement dates of contained products follow the dispositions of the applications that use them.

<a id="sec-governance"></a>

# Governance and Review

Each category has an owner; the database category owner, in the platform team, reports version currency and product count to the technology council every quarter [2]. An expired review date is a finding. Fourteen of the standards are checked automatically as guardrails in the landing zone and the pipelines; a team that cannot follow an active standard asks for a dated exception [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 6.6: Harmonizing Principles and Standards After the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, Section 13.7: Consolidating the Database Estate*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/v1.11.0/manuscript/chapters/ch13-technology-architecture-and-standards.qmd
3. PostgreSQL Global Development Group (2026). *Versioning Policy: supported releases and their final release dates (consulted 24 December 2026)*. https://www.postgresql.org/support/versioning/
4. Oracle (2026). *Extending MySQL 8.0 support in MySQL HeatWave (states the end of life of MySQL 8.0 in April 2026; consulted 24 December 2026)*. https://blogs.oracle.com/mysql/extending-mysql-8-0-support-in-mysql-heatwave
