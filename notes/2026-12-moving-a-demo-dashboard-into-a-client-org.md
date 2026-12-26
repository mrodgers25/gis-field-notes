# Moving a demo dashboard into a client's org

*Worked on: December 2026*

I had a public sample donor dashboard, and a client whose real donor layer could use the same design. Rebuilding every widget by hand would be slow, so I wanted to move the dashboard over and point it at their data. This is still in progress, so treat it as notes on the approach, not a finished result.

## Reading the JSON first

Before changing anything, I read the dashboard's JSON to see where each widget got its data.

```python
import json

dash = gis.content.get(DASHBOARD_ITEM_ID).get_data()
print(json.dumps(dash, indent=2)[:5000])
```

The answer was good news. Every widget read through the web map's layer, and none pointed at a feature layer directly. So there was only one connection to change: the layer in the web map.

The detail that matters is the layer's ID inside the map. Widgets and cross-filters refer to the layer by that ID, so if you repoint the layer and keep the ID, they stay connected. Removing the layer and adding the new one would create a new ID and break those references.

```python
wm = webmap_item.get_data()
for lyr in wm["operationalLayers"]:
    if lyr["id"] == SAMPLE_LAYER_ID:
        lyr["url"] = CLIENT_LAYER_URL
        lyr["itemId"] = CLIENT_LAYER_ITEM_ID
        # lyr["id"] stays exactly as it was
```

## Field names that didn't match

The sample's data was the result of a join, so its field names carried a long prefix from the CSV's name. The client's layer has plain names. Every reference needed a find-and-replace.

```python
text = json.dumps(dash)
for old, new in FIELD_MAP.items():   # {"long_csv_name_Total": "Total", ...}
    text = text.replace(f'"{old}"', f'"{new}"')
dash = json.loads(text)
```

Field names can also appear inside longer strings, such as pop-up text and expressions, so it's worth searching for the prefix afterward to see what's left.

Some widgets also used derived fields that existed only in the sample. Those had to be added to the real layer.

## Real data is messier than sample data

A geometry check on the client's layer found about 1,715 records at 0,0 and 57 with no geometry at all. Those are two separate problems, and both matter on a map-driven dashboard. The records at 0,0 plot in the ocean, and the ones without geometry can't appear on the map at all.

One indicator also had to go. "Untapped capacity" looked good with the sample data, but on the real layer it was driven by a few outliers. I replaced it with a more useful one.

## Takeaway

- Read a dashboard's JSON before moving it. Whether widgets go through the map or straight to a layer decides how much work it is.
- When repointing a web map layer, keep its layer ID.
- Expect joined sample data to have prefixed field names, and list the derived fields you'll need to recreate.
- Count records at 0,0 and records with no geometry separately.
- Recheck every indicator against real data. A number that works in a demo can be meaningless in production.
