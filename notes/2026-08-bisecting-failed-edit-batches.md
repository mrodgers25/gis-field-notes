# Copying records into a layer with domains: bisect the batch

*Worked on: August 2026*

I was copying a field-survey layer into a new clone with `edit_features`, in batches. Some batches failed and rolled back entirely. Most of the records in them were fine. One bad record was enough to reject everything it traveled with.

## What was tricky

With rollback on failure turned on, a batch is all or nothing. That's a sensible safety setting, but it means a failed batch tells you there's a problem somewhere in the group without loading the good records. Sending records one at a time would isolate the problem, but it's slow when nearly everything is good.

## The fix: split the batch until the bad record is alone

A bisect helper handles it. If a batch fails, split it in half and try each half. Good halves load. Bad halves keep splitting until the failing piece is a single record, which gets skipped and reported.

```python
def add_with_bisect(layer, features, skipped):
    if not features:
        return 0
    try:
        res = layer.edit_features(adds=features, rollback_on_failure=True)
        results = res.get("addResults", [])
        ok = len(results) == len(features) and all(r["success"] for r in results)
        error = [r.get("error") for r in results if not r["success"]]
    except Exception as e:
        ok, error = False, str(e)

    if ok:
        return len(features)
    if len(features) == 1:
        skipped.append((features[0].attributes, error))
        return 0

    mid = len(features) // 2
    return (add_with_bisect(layer, features[:mid], skipped)
            + add_with_bisect(layer, features[mid:], skipped))
```

One caution: this treats any exception as a bad batch. If a request times out after the server has already saved the records, a retry would create duplicates, so compare the final counts against the source.

## What the bad records were

There were two. Both were older surveys digitized from paper forms, with free-text values like a combined "Borehole /Rainwater" in a field that has a coded-value domain. The source layer had accepted them. The clone's domains rejected them.

## Options for handling them

- **Snap the values to valid domain codes.** This gives the cleanest data, but someone has to decide what a combined value should become.
- **Strip the domains during the copy and restore them afterward.** This keeps the original values as they are.

```python
layer.manager.update_definition(
    {"fields": [{"name": "water_source", "domain": None}]}
)
```

- **Exclude them from the copy.** This is reasonable for a backup, as long as the skipped records are written down.

If all you need is a plain backup, there's a simpler route. `item.export()` to a File Geodatabase was easier than `clone_items()`, which kept failing for me.

## Takeaway

- One bad record can roll back a whole batch. Bisecting finds it without giving up batch speed.
- Always report what was skipped, with the reason.
- Don't assume existing data satisfies its own layer's domains. Older digitized records are the first place to look.
- Save a layer's domain definitions before removing them, so you can put them back.
- For a backup, try an export before a clone.
