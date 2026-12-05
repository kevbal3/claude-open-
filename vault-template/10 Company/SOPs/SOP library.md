---
type: sop-index
aliases: [SOPs]
---
# SOP library

| # | System | Covers |
| --- | --- | --- |
| 1 | Marketing | Website, Google profile, photos, reviews, referrals |
| 2 | Sales | Intake, site visit, proposal, contract |
| 3 | Estimating | Takeoff, unit costs, sub bids, sworn statement |
| 4 | Project management | Kickoff, buyout, RFIs, change orders, owner updates, closeout |
| 5 | Field | Daily logs, protection, inspections, punch list |
| 6 | Office and HR | Insurance, COIs, licenses, onboarding, files, tools |
| 7 | Bookkeeping | Invoices, draws, sub payments, lien waivers, job cost |

## How to write one
1. Copy the [[SOP]] template into `SOPs/`. One SOP per repeatable job, named for the job ("Change orders").
2. Fill in **Today** (how it really runs) before **Should be**.
3. Link one real example from a job's `Documents/`.
4. `status: draft` until the owner signs off, then `status: in use`.

## Suggested order (money and risk first)
1. Lead intake and estimate
2. Sub buyout
3. Change orders
4. Owner invoices and draws
5. Kickoff and weekly owner update
6. Closeout
7. Field, office and HR

## All SOPs
```base
filters:
  and:
    - file.inFolder("10 Company/SOPs")
    - 'type == "sop"'
views:
  - type: table
    name: By system
    groupBy:
      property: system
      direction: ASC
    order:
      - file.name
      - status
      - owner
      - updated
```
