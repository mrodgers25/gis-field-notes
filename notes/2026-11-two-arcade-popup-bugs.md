# Two Arcade pop-up bugs that hid until the data changed

*Worked on: November 2026*

I built a school pop-up using an Arcade content element: a formatted address block, a county line and a few other details. It looked fine on the schools I tested. Then two separate problems showed up, and both had the same sneaky quality: they only appeared for certain records.

## Bug 1: "Invalid parameter" for some schools

Some schools threw "Invalid parameter" when the pop-up opened. Others were fine.

The cause was one line using `IndexOf()` to look for text inside the county field. `IndexOf()` works on arrays, not text. And that line only ran when the county field wasn't blank. Every school I'd clicked on during testing happened to skip that branch, so the bug never surfaced until someone clicked a school with a county value.

The text version is `Find()`:

```arcade
var county = $feature.county;
if (!IsEmpty(county)) {
    // Wrong: IndexOf() expects an array
    // var pos = IndexOf(Lower(county), "county");

    // Right: Find() searches text
    var pos = Find("county", Lower(county));
    if (pos == -1) {
        county = county + " County";
    }
}
```

## Bug 2: the address block that vanished

The second problem was quieter. The whole address block disappeared, with no error at all.

I had written a small helper that returns an empty string for missing fields, so a blank value wouldn't break the layout. That helper did its job too well. While building the pop-up I'd used placeholder field names, and since the helper treated a nonexistent field the same as an empty one, every line came back as "" and the block collapsed to nothing. No error, just nothing.

```arcade
function val(f) {
    if (!HasKey($feature, f)) { return ""; }   // also hides typos in field names
    return DefaultValue($feature[f], "");
}
```

## Finding the real field names

The fastest way to get the names right was a temporary Arcade element that lists every field and its value for the clicked feature:

```arcade
var out = "";
for (var i in Schema($feature).fields) {
    var name = Schema($feature).fields[i].name;
    out += name + ": " + Text($feature[name]) + TextFormatting.NewLine;
}
return { type: "text", text: out };
```

Click a feature, read off the real names, fill them into the expressions, then delete the temporary element.

## Takeaway

- Arcade code inside a condition only gets tested when the data takes that branch. Test with records that hit every branch, including non-blank values.
- `IndexOf()` is for arrays. Use `Find()` to search text.
- A helper that hides missing fields will also hide wrong field names. Worth keeping in mind while you're still building.
- A temporary element that lists `Schema($feature).fields` is the quickest way to see real field names and values.
