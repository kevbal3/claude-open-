---
aliases: []
type: job
tags: [job]
status: pipeline
client: 
address: 123 Example St
architect: 
bid: 
contract: 
permit: 
next_milestone: Sub bids due YYYY-MM-DD
waiting_on: 
updated: 
drive: 
---
# Example job

## Snapshot
%% Two or three lines: what it is, where it stands. %%

## Open items
- [ ] 

## Log
- YYYY-MM-DD: 

## Money
- Contract / bid:
- Payments received:
%% Detailed costs live in the job cost tracker, not here. %%

## Files
```base
filters:
  or:
    - file.inFolder(this.file.folder + "/Drawings")
    - file.inFolder(this.file.folder + "/Documents")
views:
  - type: table
    name: Files
    order:
      - file.name
      - file.ext
      - file.mtime
    sort:
      - property: file.name
        direction: DESC
```

## Related notes
```base
filters:
  and:
    - file.hasLink(this.file)
    - not:
        - file.inFolder("90 Templates")
        - file.inFolder("_to_delete")
views:
  - type: table
    name: Related
    order:
      - file.name
      - type
      - file.mtime
```
