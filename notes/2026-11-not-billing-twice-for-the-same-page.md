# Not billing for the same scanned page twice

*Worked on: November 2026*

A survey digitization project was billed per scanned page. Paper surveys were scanned to PDF, the PDFs were uploaded, and each page became a record. Some of the PDFs had been uploaded more than once, so simply counting records would have charged the client twice for the same page.

## What was tricky

"Find the duplicates" sounds like one question, but there are several versions of it:

- The same file name and page number appearing twice
- The same PDF uploaded again under a slightly different name
- Two different PDFs that happen to have similar names

The first is a clear duplicate. The second is one too, but the names won't match exactly. The third isn't a duplicate at all, and treating it as one would mean not billing for real work. On top of that, the records were spread across two layers, distribution and follow-up.

## The approach

I wrote a notebook that only reads. It flags possible duplicates for review and never edits or deletes anything.

The first check is exact: the same `Document_Name` and `PageNumber` pair.

```python
import pandas as pd

fields = "GlobalID,Document_Name,PageNumber,Barcode"

frames = []
for name, layer in {"distribution": dist_lyr, "followup": follow_lyr}.items():
    df = layer.query(where="1=1", out_fields=fields,
                     return_geometry=False).sdf
    df["source"] = name
    frames.append(df)

pages = pd.concat(frames, ignore_index=True)
key = ["Document_Name", "PageNumber"]

exact_dupes = pages[pages.duplicated(key, keep=False)].sort_values(key)
distinct_pages = len(pages[key].drop_duplicates())
```

The second check looks for file names that are nearly identical **and** share barcodes. The similar name only raises the question. The shared barcodes are the evidence that it's really the same set of surveys.

## The billing count

With those two checks, the billable number has a definition anyone can follow:

> distinct Document_Name + PageNumber pairs, minus confirmed duplicate uploads

"Confirmed" matters. A near-match on the name isn't subtracted just because it looks suspicious.

## Compare on a stable key

When comparing records between runs or between copies of a layer, use GlobalID, not ObjectID. ObjectIDs can be reassigned when a layer is republished or copied. And because this work covers two layers, the same ObjectID can exist in both and mean two unrelated records.

## Takeaway

- Define "duplicate" precisely before counting anything, especially when the count turns into an invoice.
- A similar file name isn't the same page. Look for a second piece of evidence, such as shared barcodes.
- Keep the check read-only. Flag first, and let a person confirm.
- Write the billing rule as one sentence that the client could check.
- Use GlobalID for comparisons, not ObjectID.
