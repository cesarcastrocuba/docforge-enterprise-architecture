# Retire the ERP in three slices

*The ERP retirement and the data centre exit*

Enterprise architecture · 2025-06-27
# Retire the ERP in three slices

<sub>STEERING COMMITTEE · ERP RETIREMENT</sub>

And leave the data centre as each slice lands

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

<details>
<summary>Speaker notes</summary>

The legacy ERP reaches end of support within four years, has 96 interfaces and keeps the primary data centre open. Three parts: why now, how we retire it, and what we ask you to approve.

</details>

## Why now

The ERP's cost, its support date and the data centre

<sub>WHAT THE ERP COSTS US</sub>

## A third of the ERP's cost is not in the IT budget

### Inside IT

- Licences, infrastructure, staff
- Extended support rises every year

### Outside IT

- About 35% of the total
- Reconciliation, store workarounds, spreadsheets

### The data centre

- Cannot close while the ERP runs there
- Exit set within three years

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

<details>
<summary>Speaker notes</summary>

Counting the cost outside the IT budget is what moved the replacement forward. The amounts in the TCO are illustrative and listed in the case's assumptions.

</details>

<sub>THREE OPTIONS, ILLUSTRATIVE AMOUNTS</sub>

## Only the slices keep differentiating functions ours and spread the risk

| Option | Five-year cost | Risk |
|:--- |:--- |:--- |
| Retain on extended support | EUR 110.5 million, then rising | Data centre stays open |
| Single full-scope ERP | EUR 130.0 million | All risk in one cutover; order and stock configured for parity |
| Three slices | EUR 111.8 million, then lowest | Three smaller cutovers |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

<details>
<summary>Speaker notes</summary>

The amounts are the five-year totals of the TCO of 20 June 2025, from July 2025, undiscounted; they are illustrative and listed in the case's assumptions. The slices cost EUR 1.3 million more than retaining over five years, and from the sixth year they save about EUR 13 million a year.

</details>

## How we retire it

Decouple first, then move one slice at a time

<sub>THREE SLICES, EACH A STABLE PLACE TO STOP</sub>

## Build what differentiates, buy what does not

### Order and stock

- Built on our platforms
- First: its APIs already exist

### Merchandise planning

- SaaS product
- Second

### Finance and procurement

- SaaS ERP, standard processes
- Last, after two parallel closes

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

<sub>DECOUPLE BEFORE MIGRATING</sub>

## Direct interfaces fall from 96 to 11 before any slice moves

<a id="fig-deck-interfaces"></a>

![Ninety-six direct interfaces to the legacy ERP at the start, eleven after the APIs are placed in front of it and before any slice migrates, and none at switch-off.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Direct interfaces to the legacy ERP

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

<details>
<summary>Speaker notes</summary>

The Orders, Stock Availability and finance APIs go in front of the ERP and consumers move to them. The interface count is reported every month, because it is the leading indicator that the switch-off will happen.

</details>

<sub>THE DATA CENTRE EXIT</sub>

## Seven important-service applications leave first

### Wave 1

- 7 applications before the peak freeze
- 2 replatformed, 3 rehosted, 1 SaaS, 1 retired

### Cloud share

- 35% today
- 48% after wave 1, 75% in three years

### Final wave

- The ERP's servers removed
- After the switch-off

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 14.6

## What we ask you to approve

The slices, the order and how we measure

<sub>DECISIONS FOR TODAY</sub>

## Approve the slices, the order and the measures

### Slices

- Build order and stock
- Buy finance and planning

### Order

- No cutover in peak
- None at financial year-end

### Measures

- Switch-off in month 34
- Close from 8 to 5 days

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Architecture Handbook, release v1.11.0*. https://github.com/cesarcastrocuba/handbook-enterprise-architecture/releases/tag/v1.11.0 Section 19.6

## Off the ERP before its support ends, and out of the data centre

Next: decoupling, then the order and stock slice
