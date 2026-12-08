# A layer that doubled overnight: diagnosing with CreationDate

*Worked on: November 2026*

A water-filter distribution layer I maintain went from 10,081 records to 20,579 records. Nobody had run a big field campaign, and a jump like that doesn't come from normal survey traffic. Before deleting anything, I needed to know exactly which records were extra and where they came from.

## What was tricky

The duplicates looked like real data. They had the same attributes as the originals, so filtering on any business field wouldn't separate them. A cleanup that guessed wrong could delete real survey submissions, and those can't be recreated.

## How I solved it

**Group by the minute records were created.** Editor tracking was on, so every record had a `CreationDate` and a `Creator`. Real survey submissions trickle in over days and weeks. A bad batch shows up all at once. Grouping records by creation minute and creator made the problem obvious:

```python
import pandas as pd

sdf = layer.query(where="1=1",
                  out_fields="OBJECTID,CreationDate,Creator",
                  return_geometry=False).sdf
sdf["minute"] = pd.to_datetime(sdf["CreationDate"]).dt.floor("min")

bursts = (sdf.groupby(["minute", "Creator"])
             .size()
             .sort_values(ascending=False))
print(bursts.head(10))
```

The top of that list was one tight burst of about 10,498 records from a single creator. That lined up with clone-notebook troubleshooting I had done earlier. It was an accidental duplicate batch, not real survey data.

**Target only that window and that creator.** The cleanup notebook built its filter from both the time window and the creator, so nothing outside the burst could match. Then it printed the count it was about to delete and the total that would be left, and it stopped there unless a `CONFIRM` flag was set:

```python
CONFIRM = False

where = (f"Creator = '{creator}' AND "
         f"CreationDate >= TIMESTAMP '{start}' AND "
         f"CreationDate < TIMESTAMP '{end}'")

to_delete = layer.query(where=where, return_count_only=True)
total = layer.query(where="1=1", return_count_only=True)
print(f"Will delete {to_delete:,}; {total - to_delete:,} will remain")

if CONFIRM:
    layer.delete_features(where=where)
else:
    print("Dry run only. Set CONFIRM = True to delete.")
```

Seeing "will remain" next to the number I expected was the real check. If the remaining total hadn't matched what the layer should hold, I would have stopped and looked again. It matched, so I set the flag, ran it, and the layer was back to the correct count.

## A related lesson about backups

Before running any delete, I wanted a backup. My first attempt was `clone_items()`, and it kept failing. I spent time trying to make it work before I switched to exporting the item to a File Geodatabase, which was much simpler and gave me a copy I could restore from. For a quick safety copy before a cleanup, the export is the better tool.

## Takeaway

When a layer's count jumps, look at *when* and *by whom* the records were created before you look at what they contain. Bursts stand out right away. Then make the cleanup as narrow as the evidence, print the before-and-after totals, and require a deliberate flag before anything is deleted.
