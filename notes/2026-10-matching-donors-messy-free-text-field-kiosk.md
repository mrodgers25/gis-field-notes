# Matching donors to a messy free-text field for a fundraiser kiosk

*Worked on: October 2026*

A well-drilling nonprofit client wanted a tablet kiosk for a fundraising event. A donor walks up, picks their name, and gets an emailed PDF showing the wells they funded. The back end was a Lambda function that queries the wells layer, generates the PDF, and sends it through SES. The hard part was the donor field itself.

## What went wrong

My first plan was the obvious one: the donor types or picks a name, and the Lambda queries for wells where the donor field equals that name. Exact matching failed almost immediately. The donor field was free text, and many donors didn't appear on their own. They showed up inside combined entries with several names in one value, so a donor could be attached to one well by themselves and to another as part of a group. An equality query only found some of their wells, and an incomplete list of what someone funded is worse than none.

## How I solved it

Instead of guessing how to parse the names, I built the kiosk around the values that were actually in the data. The kiosk became a type-ahead multi-select populated from the layer's distinct donor values, so a donor can find and select every entry that includes them, including the combined ones.

```python
from arcgis.gis import GIS

gis = GIS("home")
wells = gis.content.get("<item-id>").layers[0]

result = wells.query(
    where="1=1",
    out_fields="donor_name",
    return_distinct_values=True,   # returnDistinctValues=true in REST
    return_geometry=False,
)
donor_values = sorted(
    f.attributes["donor_name"]
    for f in result.features
    if f.attributes["donor_name"]
)
```

The Lambda then queries with `IN (...)` over whatever the donor selected, so one PDF covers every entry they picked.

That made the kiosk work, but it also exposed how messy the field was. I reviewed every distinct value and found 43 problematic values out of 98, touching 67 wells. They fell into three groups: spelling duplicates of the same donor, donors split across combined multi-name entries, and plain typos. I didn't fix any of them myself. I delivered a worklist to the client keyed by OBJECTID, with the current value, the suggested value, and an approval column, so the people who actually know the donors decide what each name should be before anything changes in the layer.

## The PDF header

One more surprise came from the PDF. Some donor names, especially the combined entries, were long enough to run into the logo in the header. I added a fit step: wrap the name onto multiple lines within the space left of the logo, and shrink the font if it still doesn't fit.

```python
def fit_name(name, measure, max_width, max_lines=2, size=20, min_size=11):
    """measure(text, size) returns rendered width; illustrative only."""
    while size >= min_size:
        lines, line = [], ""
        for word in name.split():
            trial = f"{line} {word}".strip()
            if measure(trial, size) <= max_width:
                line = trial
            else:
                lines.append(line)
                line = word
        lines.append(line)
        if len(lines) <= max_lines and all(measure(l, size) <= max_width for l in lines):
            return lines, size
        size -= 1
    return lines, min_size
```

## Takeaway

When a free-text field is the join key, don't trust exact matching, and don't try to be clever with parsing either. Build the selection from the real distinct values so users can pick everything that applies to them, then turn the mess you find into a reviewable worklist keyed by OBJECTID with an approval column. And test your output with the longest values in the field, not the typical ones, because that's where layouts break.
