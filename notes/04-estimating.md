# 04 Estimating

## Workflow that has worked
1. Read every sheet and every owner note. List areas (SF new / SF renovated) and scope by floor.
2. Pull the unit-cost library; take quantities off the drawings; price by division with low / budget / high.
3. Tag each division "trade" or "self-perform"; flag allowance lines.
4. Build the workbook: formulas only, blue inputs.
5. **Owner notes tab:** every owner markup, how it's handled, cost impact, where it's carried.
6. **Scope gaps & RFIs tab:** drawing conflicts, unsized structure, service capacity, missing specs, code triggers.
7. Price owner requests not on the drawings as **alternates**, outside the contract sum.
8. Check self-perform lines against real actuals; the owner's actuals often beat market estimates.
9. When round division numbers get set by hand, keep the takeoff and add one "pricing adjustment" line per division so detail still ties. Don't type over summary formulas.
10. Verify: every line = qty x unit cost; subtotals sum only their lines; summary ties; recalc; render the PDF and look at it.
11. Send the owner / partner a summary: total, fee build-up, what to check, likely COs, add-ons, drawing issues, all-in range.

## Big lesson from a lost bid
A large addition was lost at about **half our number**. What to do differently:
- Ask the owner's budget on the first call (construction only, or all-in?).
- Give a concept range first, then the detailed number.
- When the number is high, price a reduced scope **fast** (we had one and didn't get it out in time).
- Get at least two real sub numbers on the big trades (foundations, MEP, underpinning). A unit-cost-only number never got tested against the market.
- Check village triggers (sprinklers, exterior materials) up front.

## Scope gaps to check on every set
- Unsized steel ("W?x?"), underpinning with no soils / SE sequence
- Electrical load vs. service size (induction, wall ovens, EV, snow-melt)
- Hood make-up air > 400 CFM (IRC M1503.6)
- Water heater count conflicts; plumbing fixtures assigned to nobody
- Area table vs. plan areas; window schedule vs. elevations
- Generator shown but not specified
- Gas meter / electric service on a wall being enclosed
- Sewer condition (camera ~$450); asbestos in pre-1980 houses (survey $600-900)
- Winter conditions for foundation work Dec-Mar; attic furnace clearance
- Fire sprinkler trigger (e.g. Lincolnwood: addition >= 50% of house, or > 50% remodel)
- Exterior material rules (masonry requirements, no EIFS) that kill "cheaper siding" VE
- Commercial: storefront, signage, site civil

## Sworn statement checks (caught real mistakes)
1. Same fee % in every column or draws under-bill.
2. No `#REF!` anywhere, including side calcs.
3. Owner = legal entity on title / contract.
4. Address and drawing date match drawings and contract.
5. Retention clause filled in, or removed.
6. Clean affiant text.
7. Contractor column filled on every line.
8. Decide explicitly whether fee applies to contingency.
9. Spell-check descriptions.
10. Recalc, tie to budget, run a sample draw, render the PDF.
