# Clipping a plat's context layers without clipping the data

*Worked on: October 2026*

I was putting together a sketch plat in ArcGIS Pro for a conservation easement. The parcel was the star, but a plat also needs context: the streams and roads around it, so a reader can orient themselves. Shown in full, those layers ran off to the edges of the layout and pulled the eye away from the property. The requirement was simple to say: streams and roads should stop 500 feet past the parcel boundary.

## What was tricky

My first instinct was to cut the data. Pairwise Clip against a buffer of the parcel would give me trimmed copies of the streams and roads. But that means new feature classes to manage, copies that drift from the source, and a re-run every time the parcel boundary or the distance changes. I didn't need different data. I needed the map to *draw* less of it.

The coordinate side of the plat had its own traps. It's tempting to label every vertex, and a parcel that follows a stream has a lot of vertices. And when I built a coordinate table, values like 38.120500 came out as 38.1205, which looks sloppy and inconsistent next to the other rows in a document people will read closely.

## How I solved it

For the context layers, I made one shape and let the map do the clipping:

1. Run **Pairwise Buffer** on the parcel at 500 feet, dissolved into a single polygon.
2. In the map's properties, use the **Clip Layers** setting to clip to that buffer feature, and pick which layers it applies to (streams and roads).

The source data stays untouched, and only the display is clipped. If the distance changes, I rebuild one buffer instead of re-clipping every layer.

```python
import arcpy

arcpy.analysis.PairwiseBuffer(
    in_features="easement_parcel",
    out_feature_class="parcel_buffer_500ft",
    buffer_distance_or_field="500 Feet",
    dissolve_option="ALL",
)
# Then: Map Properties > Clip Layers > clip to "parcel_buffer_500ft",
# applied to the streams and roads layers only.
```

For the coordinates, I settled on a few rules:

- **Label only true angle points**, the places where the boundary actually changes direction, not every vertex the digitizing produced.
- **Describe a stream boundary by its endpoints.** Where the line follows a stream, the stream *is* the description. Listing every vertex along it adds noise and implies a precision the boundary doesn't have.
- **Give lat/long for the building-area corners the easement creates.** Those are the new points that matter, so those are the ones that get coordinates.

For the table itself, I formatted the values as text with a fixed six decimals, so trailing zeros stay put:

```arcade
// Arcade label/field expression
Text($feature.Latitude, "#.000000") + ", " + Text($feature.Longitude, "#.000000")
```

```python
# or in Python when building the table
f"{lat:.6f}, {lon:.6f}"
```

## The takeaway

When you only need a map to *look* smaller, clip the display, not the data. A dissolved buffer plus Clip Layers gives a clean edge with nothing new to maintain. And on a plat, fewer coordinates done carefully beat every vertex: label the points that define the shape, the endpoints of natural boundaries, and the corners the easement itself creates, with a fixed number format so every value reads the same.
