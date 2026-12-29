# DocForge enterprise architecture examples

Six worked enterprise architecture cases from the *Enterprise Architecture
Handbook*, each with the documents an enterprise architect writes for it, built
with [DocForge](https://github.com/cesarcastrocuba/docforge) and its
Architecture package.

[DocForge's own site](https://cesarcastrocuba.github.io/docforge/) shows one
invented sample per document type, and the
[solutions architecture examples](https://github.com/cesarcastrocuba/docforge-solutions-architecture)
work one system at a time. This repository works at the level of the whole
enterprise: every case happens in the same company, the handbook's reference
retailer, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: enterprise architecture (this site), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## The enterprise

Quillmere Retail Group is a fictitious, mid-size omnichannel grocery and
everyday-goods retailer: about 180 stores of its own, a web shop, a mobile app, a
call centre and a marketplace channel; about 150 applications, a legacy ERP
reaching end of support, an owned data centre and a growing cloud estate. During
its three-year strategy (2024 to 2026 in these examples) it acquires a regional
competitor, Vantmoor Stores, with 40 stores, sets impact tolerances for its NIS2
continuity duties, retires its ERP, exits its data centre and introduces
generative AI in customer service. The online checkout of the *Solutions* and
*Software Architecture* case sites belongs to a separate example company,
Harbourline Outfitters.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [One view of stock, from strategy to code](cases/stock-visibility/case.md) | What must be built, in what order, so an online customer is promised stock that exists, without making the ERP more central? | Architecture vision, capability map, value stream, data architecture, interface specification, ADR, business case, deck |
| [Rationalizing the application and technology estate](cases/portfolio-rationalization/case.md) | Which applications and technologies do we keep, change or remove, in what order, and what rules stop the estate from growing back? | Application portfolio with a layered view, technology evaluation, principles, technology standards, reference architecture, deck |
| [Integrating an acquired retailer](cases/acquisition-integration/case.md) | In what order do we combine the two businesses, what is stable at each step, and how do we know a step is done? | Statement of Architecture Work, gap analysis, roadmap, migration plan, operating model, deck |
| [Keeping important business services within tolerance](cases/operational-resilience/case.md) | Which services must not fail, how much disruption can each tolerate, and can we prove we stay within it? | Continuity plan with a layered view, threat model, ADR, risk register, deck |
| [Retiring the ERP and leaving the data centre](cases/erp-datacentre-exit/case.md) | How do we retire the ERP within its end of support, without a failed cutover, and leave the data centre as we go? | Software architecture document with two ADRs, gap analysis, business case, migration plan, total cost of ownership, architecture contract, deck |
| [Governing generative AI in customer service](cases/generative-ai/case.md) | How do we put generative AI in front of customers safely, once, and in a way the next domains can reuse? | Request for comments with its ADR, architecture review, low-level design, readiness review, postmortem, operating model, deck |

Each `case.md` tells its case in the same order: the enterprise and its
drivers, the current state, the problem, objectives and measures, scope,
stakeholders, requirements and constraints, what is asked of the architects, how
the documents answer it, the trade-offs accepted, what happened afterwards
according to the handbook, the views, the tech stack, and the documents still
to come.

## Standards

Every document follows the standard its DocForge profile names, so a type reads
the same way in every case.

| Document type | Standard |
| --- | --- |
| Architecture vision (`arch-vision`) | TOGAF Standard, 10th Edition, ADM Phase A |
| Principles (`principles`) | TOGAF Standard, 10th Edition, architecture principles |
| Statement of Architecture Work (`arch-contract`) | TOGAF Standard, 10th Edition, architecture governance |
| Roadmap (`roadmap`) | TOGAF Standard, 10th Edition, ADM Phases E and F |
| Capability map (`capability-map`) | BIZBOK Guide, TOGAF, CMMI maturity levels |
| Application portfolio (`app-portfolio`) | Gartner TIME model, TOGAF Application Portfolio Catalog |
| Technology evaluation (`tech-eval`) | Multi-criteria decision analysis, ISO/IEC 25010:2023 |
| Reference architecture (`reference-arch`) | TOGAF building blocks, C4 model |
| Migration plan (`migration-plan`) | AWS 7 Rs migration strategies, TOGAF ADM Phase F |
| Data architecture (`data-architecture`) | DAMA-DMBOK, 2nd edition (revised 2024) |
| Interface specification (`interface-spec`) | ISO/IEC/IEEE 29148, OpenAPI 3.1, RFC 9457 |
| Architecture decision record (`adr`) | MADR 4.0.0 |
| Continuity plan (`bcdr`) | ISO 22301:2019, ISO/TS 22317:2021 |
| Threat model (`threat-model`) | STRIDE per element, OWASP Threat Modeling Process |
| Risk register (`risk-register`) | ISO 31000:2018 |
| Software architecture document (`sad`) | arc42 9.1, C4 model, ISO/IEC/IEEE 42010:2022 viewpoints annex |
| Total cost of ownership (`tco`) | FinOps Framework cost categories |
| Architecture contract (`arch-contract`, kind contract) | TOGAF Standard, 10th Edition, architecture contracts |
| Request for comments (`rfc`) | IETF RFC structure, PEP 1 lifecycle, RFC 2119 and RFC 8174 |
| Architecture review (`arch-review`) | SEI ATAM, ISO/IEC/IEEE 42010:2022, ISO/IEC 25010:2023 |
| Low-level design (`lld`) | IEEE Std 1016-2009 |
| Readiness review (`readiness`) | AWS Well-Architected Framework, Google SRE production readiness review |
| Postmortem (`postmortem`) | Google SRE book chapter 15 and appendix D, The Site Reliability Workbook chapter 10 |
| Gap analysis (`gap-analysis`) | TOGAF Standard, 10th Edition, gap analysis technique |
| Value stream (`value-stream`) | TOGAF Series Guide: Value Streams, BIZBOK Guide |
| Technology standards (`tech-standards`) | TOGAF Standard, 10th Edition, Standards Information Base |
| Business case (`business-case`) | HM Treasury Green Book, Five Case Model |
| Operating model (`operating-model`) | Operating Model Canvas (POLISM), Ross, Weill and Robertson operating model types |

## DocForge version

The cases build with the DocForge release pinned in `docforge.lock` (the stack block of
`CONTRIBUTING.md` names it). DocForge 0.5.0 added the gap analysis, value stream,
technology standards, business case and operating model types and the ArchiMate
layered view and value stream diagrams. The Statement of Architecture Work stays an
architecture contract of kind `statement-of-work`. `coverage.yaml` lists as pending
only the software-level types that the
[software architecture examples](https://github.com/cesarcastrocuba/docforge-software-architecture)
cover.

## Sources and figures

The cases are derived from Appendix A and the worked examples of the chapters
of the *Enterprise Architecture Handbook* by Franz César Castro Cuba, release
v1.11.0, under CC BY-SA 4.0. Each `case.md` names the sections it comes from, and
every document cites them.

The handbook gives the method and the reference retailer's canonical facts, not
every number. A figure it does not give is listed in the case's
`assumptions.yaml`, with why it was chosen and where it is used, and is marked
illustrative in the documents. The handbook leaves cloud products open, so the
examples name Azure as the retailer's primary provider as an illustration, and
Google Cloud as the hosting of the acquired retailer's webshop.

## Repository layout

```text
cases/<case>/
  case.md            the case narrative and its source
  assumptions.yaml   every figure the handbook does not give
  <document>/
    draft.md         the DocForge draft
    site.yaml        summary, handbook section and what the document shows
    data/            CSV or YAML files that generated tables read
resources/
  sources.yaml       the bibliography the documents cite
coverage.yaml        document and diagram types these cases leave to sibling sites
docforge.lock        the DocForge version that builds the repository
```

## Build

```sh
uv tool install "docforge @ $(sed -n 's/^source = //p' docforge.lock)@$(sed -n 's/^ref = //p' docforge.lock)"
make build    # every document in every format
make check    # validate every document
make site     # the site pages and downloads under site/ (Quarto renders them)
```

Every document is built as DOCX, PDF, Markdown, Quarto and HTML, and decks
also as PPTX. Every diagram is exported as SVG, PNG, PDF, Mermaid and the
DocForge YAML.

## Publish

The Release workflow builds every document, attaches the downloads to a GitHub
release and deploys the site to GitHub Pages. Start it from the Actions tab on
`main` with the new tag, such as `v1.0.1`: the release creates the tag on the
commit it built. Pushing a `v*` tag does the same.

## Reading on GitHub

The [`read` branch](https://github.com/cesarcastrocuba/docforge-enterprise-architecture/tree/read) has every
document as Markdown with its diagrams, so a case can be read on github.com
without the site. Each release replaces it: the `Release` workflow, DocForge's shared release
(`reusable-cases-release.yml`, pinned in `release.yml` and moved by `docforge lock pin`), runs
`docforge site read-edition` on DocForge's Markdown exports and pushes the result. Edit the sources on `main`, never the `read` branch.

## Licence

The documents and diagrams are under CC BY-SA 4.0 (`LICENSE`); the build files
are under MIT (`LICENSE-CODE`). See `NOTICE.md` for attribution and provenance.
