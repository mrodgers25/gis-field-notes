# Dashboards can't use Big Integer fields

*Worked on: November 2026*

A notebook I'd written published a new schools layer to ArcGIS Online from a pandas DataFrame. The layer looked fine in the map and the attribute table, but when I went to build the dashboard, the count fields weren't there. They were missing from the field lists for indicators, charts and category selectors. The text fields showed up. The decimal fields showed up. The whole-number counts, which were the main thing the dashboard needed, didn't.

## What was going on

pandas stores whole numbers as `int64` by default. When a DataFrame with `int64` columns is published to ArcGIS Online, those columns come through as **Big Integer** fields. Dashboards doesn't offer Big Integer fields in those field pickers, so the counts simply didn't appear as options. No error, no warning; the fields just weren't in the list.

Nothing about the data was wrong. It was purely the field type the publish step chose.

## Fixing it going forward

The notebook now converts whole-number columns to floating point before publishing, so they come through as **Double**, which Dashboards handles everywhere:

```python
import pandas as pd

def ints_to_double(df: pd.DataFrame) -> pd.DataFrame:
    """Cast integer columns to float so they publish as Double, not Big Integer."""
    int_cols = df.select_dtypes(include=["int64", "Int64", "int32"]).columns
    df[int_cols] = df[int_cols].astype("float64")
    return df

df = ints_to_double(df)
# ...publish as before
```

## Fixing the layer that already existed

The layer was already published and already had data, so I didn't want to republish from scratch. You can't change a field's type in place in ArcGIS Online, so I wrote a one-time fix cell that, for each Big Integer field:

1. backs up the values, keyed by ObjectID,
2. deletes the field,
3. re-adds it as Double with the **same name and alias**,
4. writes the values back.

Keeping the same name and alias matters: anything that references the field by name keeps working once it's back.

Because this deletes fields, the cell has a check-only mode that runs first. It just lists which fields are Big Integer and what it would do, and changes nothing.

```python
CHECK_ONLY = True   # flip to False only after reviewing the output

lyr = item.layers[0]
big_ints = [f for f in lyr.properties.fields
            if f["type"] == "esriFieldTypeBigInteger"]

for f in big_ints:
    print(f"{f['name']} ({f['alias']}): Big Integer -> Double")

if not CHECK_ONLY:
    oid = lyr.properties.objectIdField
    for f in big_ints:
        name, alias = f["name"], f["alias"]
        # 1. back up
        rows = lyr.query(out_fields=f"{oid},{name}", return_geometry=False).features
        backup = {r.attributes[oid]: r.attributes[name] for r in rows}
        # 2-3. delete and re-add as Double
        lyr.manager.delete_from_definition({"fields": [{"name": name}]})
        lyr.manager.add_to_definition({"fields": [{
            "name": name, "alias": alias,
            "type": "esriFieldTypeDouble", "nullable": True}]})
        # 4. restore
        updates = [{"attributes": {oid: k, name: v}} for k, v in backup.items()]
        lyr.edit_features(updates=updates)
```

(Simplified for the note; for a bigger layer you'd batch the updates and save the backup to a file before deleting anything.)

After the run, the count fields showed up in the indicator, chart and selector field lists like any other number.

## Takeaway

- pandas `int64` columns publish to ArcGIS Online as Big Integer, and Dashboards won't offer Big Integer fields in its field lists.
- If a layer is headed for a dashboard, cast whole-number columns to Double before publishing.
- To fix an existing layer: back up, delete, re-add as Double with the same name and alias, restore. Run it in check-only mode first.
