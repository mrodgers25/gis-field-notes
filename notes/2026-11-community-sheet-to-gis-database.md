# Turning a community-nominated Google Sheet into a GIS database

*Worked on: November 2026*

A cultural mapping project started from a Google Sheet of about 216 places nominated by the community. A sheet is a good way to collect nominations. It's a weak foundation for a map, because nothing in it identifies a record permanently, and the gaps aren't tracked anywhere. Before loading anything, I worked out a design for the database.

## A permanent ID for every record

Every record got an ID with a project prefix, in the form `PREFIX-0001`. It never changes and never gets reused.

```python
df = df.reset_index(drop=True)
df["place_id"] = [f"PREFIX-{i:04d}" for i in range(1, len(df) + 1)]
assert df["place_id"].is_unique
```

This gets assigned once and then stored. Regenerating it from row order later would defeat the purpose.

The prefix does two jobs. It works as a provenance marker: if a record turns up in another dataset, the ID says where it came from. It also keeps photos tied to the right record even when names change, and place names do change as people correct spellings or suggest a better one.

## Missing locations are NULL, never 0,0

Some nominations had no usable location. Those are stored as NULL. Filling in 0,0 creates a real point in the ocean off West Africa, which stretches the map extent and makes the record look located when it isn't. NULL says plainly that we don't know yet.

## The other pieces

- **Embedded links.** Some sheet cells had links behind the text. A plain CSV export keeps the text and drops the link, so those had to be extracted separately.
- **A `schema.ini` next to the CSV.** It tells the import what type each field is, instead of leaving the software to guess from the values.

```ini
[places.csv]
Format=CSVDelimited
ColNameHeader=True
Col1=place_id Text Width 20
Col2=place_name Text Width 255
Col3=zip_code Text Width 10
Col4=latitude Double
Col5=longitude Double
```

- **A gap tracker.** A separate list of what's missing for each record, so filling the gaps is a visible to-do list and not something people rediscover.
- **An internal Survey123 form for field photos.** This is kept separate from the nominations and shared only within the organization. A publicly shared survey accepts submissions from anyone with the link, which isn't what you want for photos attached to official records.

## Takeaway

- Give every record a permanent ID before doing anything else. Names are labels, not keys.
- Store unknown locations as NULL, never 0,0.
- Define field types explicitly when importing a CSV.
- Check sheets for links hidden behind text before exporting.
- Track missing data on purpose, in its own place.
- Treat survey sharing as a data-quality decision: "anyone with the link" means anyone.
