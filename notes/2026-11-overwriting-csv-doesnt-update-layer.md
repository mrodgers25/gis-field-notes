# Overwriting the CSV doesn't update the layer published from it

*Worked on: November 2026*

A dashboard I support kept showing old village names. The names had been corrected, and the notebook that pushes the data had run without complaint. The map just didn't reflect it.

## What was going on

The notebook's "overwrite" step was updating the wrong thing. In ArcGIS Online, publishing a CSV gives you two items: the CSV item itself and a hosted feature layer created from it. The dashboard reads the feature layer. The notebook was replacing the data in the raw CSV item, which succeeds, but the hosted feature layer doesn't watch its source CSV. Updating the CSV leaves the layer exactly as it was.

So every run "worked," and the dashboard kept serving the old names.

My first instinct was to republish from the CSV with overwrite turned on:

```python
csv_item.publish(overwrite=True)
```

That failed with "data already linked to service." The CSV is already tied to a service, and this path wasn't going to refresh it for me.

## The fix

The hosted feature layer is what needs refreshing, so I had the notebook find it instead of assuming. ArcGIS Online records the link between a source file and the service published from it as a `Service2Data` relationship. From the CSV item, the feature layer is on the other end of that relationship:

```python
from arcgis.features import FeatureLayerCollection

# CSV item -> the hosted feature layer published from it
related = csv_item.related_items("Service2Data", "reverse")
if len(related) != 1:
    raise RuntimeError(f"Expected one published layer, found {len(related)}")
layer_item = related[0]

# Overwrite the service's data with the new CSV
flc = FeatureLayerCollection.fromitem(layer_item)
result = flc.manager.overwrite(local_csv_path)
print(result)
```

`FeatureLayerCollection.manager.overwrite()` replaces the data in the hosted layer itself, keeping the same item, so the dashboard and anything else pointing at that layer picks up the change without being rewired. The guard on the relationship count is deliberate: if the lookup ever returns nothing, or more than one layer, I'd rather the notebook stop than overwrite something I didn't expect.

(The relationship direction is worth checking in your own org: `related_items` takes `"forward"` or `"reverse"`, and it's quick to try both interactively on a known CSV item to see which returns the layer.)

## Keeping the writes narrow

While I was in there, I tightened what the notebook is allowed to touch. It only reads the source layers. The one thing it writes is the derived reporting layer the dashboard uses. That made the overwrite step much easier to reason about: there's exactly one write target, and the notebook finds it through the relationship rather than through a hard-coded guess about which item is "the data."

## Takeaway

- A hosted feature layer published from a CSV is a separate item. Updating the CSV doesn't update the layer.
- `publish(overwrite=True)` on a CSV that's already published can fail with "data already linked to service."
- Follow the `Service2Data` relationship to the feature layer, then use `FeatureLayerCollection.manager.overwrite()` on that.
- When a notebook says it updated something and the map disagrees, check which item it actually wrote to.
- Keep sources read-only and limit writes to the one derived layer. Fewer write targets, fewer surprises.
