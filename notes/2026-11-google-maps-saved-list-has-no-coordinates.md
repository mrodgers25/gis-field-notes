# A Google Maps saved-list export has no coordinates

*Worked on: November 2026*

An intern on a cultural mapping project had confirmed the locations of about 100 cultural sites and kept them in a Google Maps saved list. The plan sounded simple: export the list, read the coordinates, and load them into the GIS. The export didn't have any coordinates.

## What went wrong

The exported CSV had five columns: Title, Note, URL, Tags and Comment. There was no latitude or longitude.

The URL column looked promising, because Google Maps links often contain a location, either as `@lat,lng` or in the `!3d…!4d…` form. So I checked them for both patterns.

```python
import re
import pandas as pd

df = pd.read_csv("saved_list.csv", dtype=str).fillna("")

at_form = re.compile(r"@-?\d+\.\d+,-?\d+\.\d+")
data_form = re.compile(r"!3d-?\d+\.\d+!4d-?\d+\.\d+")

has_coords = df["URL"].apply(
    lambda u: bool(at_form.search(u) or data_form.search(u))
)
print(has_coords.sum(), "of", len(df), "URLs contain coordinates")
```

None of them did. All 99 URLs carried an internal Google feature ID instead. That ID means something to Google, but it isn't a location you can parse out of the text.

## What the export was still good for

It would have been easy to write the file off, but the fieldwork was in there. The intern had pinned street addresses and written notes naming what was at each one. That made the export a verification source, even without geometry.

Matching it against our existing records:

- 20 of the 25 address pins matched an existing record
- 35 place names matched as well

Together that field-verified about 55 addresses.

## Ways to get the coordinates

There are three realistic options:

1. **Rebuild the list in Google My Maps.** Its KML export includes geometry, which the saved-list export doesn't.
2. **Geocode the verified addresses.** Since someone has confirmed them, they're better geocoding input than the original addresses were.
3. **Resolve the feature IDs through the Places API.** This has licensing terms that need to be checked before any of the results go into an Esri layer.

The third option is the one to be careful with. Being able to retrieve a coordinate through an API isn't the same as being allowed to store it in another vendor's platform.

## Takeaway

- A Google Maps saved list is a bookmark list, not a dataset. Its export has no geometry.
- Test the URLs with a pattern before planning around them. Looking like a map link doesn't mean it holds a location.
- If someone is about to collect locations in Google, start them in My Maps, or better, in a field form that captures a point.
- An export that lacks the thing you wanted may still hold something valuable. Here it was confirmed addresses.
- Check licensing terms before moving coordinates from one platform to another.
