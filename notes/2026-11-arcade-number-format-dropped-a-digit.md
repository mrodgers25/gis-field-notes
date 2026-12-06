# An Arcade number format that dropped a digit

*Worked on: November 2026*

I was polishing an ArcGIS Dashboard that shows reading results by school. One indicator showed a school's reading change as **+1.6**. The real value was **+11.6**. Nothing was wrong with the data. The number was being mangled on its way to the screen.

## The format string

The indicator used Arcade in the dashboard's advanced formatting to build the display text, with a format like this:

```js
// Advanced formatting: this displayed +1.6 for a value of 11.6
var chg = $datapoint.reading_change;
return {
  textColor: '',
  backgroundColor: '',
  topText: '',
  middleText: IIf(chg > 0, '+', '') + Text(chg, '0.0'),
  bottomText: ''
};
```

`Text(value, '0.0')` reads like "one decimal place," and I expected it to leave the whole-number part alone. In Dashboards' advanced formatting it didn't: it cut off the first digit of a two-digit value. Switching to a pattern with a full integer part fixed it:

```js
middleText: IIf(chg > 0, '+', '') + Text(chg, '#,##0.0'),
```

The lesson I took from it: test number formats with values that have more than one digit before the decimal. A test value like 1.6 would have looked perfect with either pattern.

## Expressions that ignored the filters

While I was in there, I fixed a bigger issue. Some indicators were driven by Arcade **data expressions**, and those didn't respond to the dashboard's county, city and district filters. Picking a district changed the map and the list, but those indicators kept showing the same number.

Instead of trying to make the data expressions filter-aware, I replaced them with plain indicator statistics on real fields. The indicator's **value** is a Sum of one field and its **reference** is a Sum of another, and the indicator computes the ratio. That gives a student-weighted change (bigger schools count more) rather than an average of school percentages, and because it's built on the layer's actual fields, the dashboard's filters apply to it automatically.

The general rule I'm keeping: if an indicator needs to follow dashboard filters, build it from layer fields and standard statistics wherever possible, and save data expressions for cases where there's no other way.

## When a number looks wrong, query it before fixing it

After those changes, a second indicator looked off for one school. Before touching any configuration, I queried that school's count fields directly:

```python
from arcgis.features import FeatureLayer

lyr = FeatureLayer(layer_url, gis)
fs = lyr.query(where=f"school_id = '{school_id}'",
               out_fields="numerator_count,total_count",
               return_geometry=False)
row = fs.features[0].attributes
print(row["numerator_count"], row["total_count"],
      round(100 * row["numerator_count"] / row["total_count"], 1))
# 9 348 2.6
```

9 of 348 is 2.6%. The data was right; the issue was the filter scope the indicator was being read under. The fix was understanding which filters were applied, not changing the data.

## Takeaway

- In Dashboards' advanced formatting, use a format like `'#,##0.0'` rather than `'0.0'`, and test it with multi-digit values.
- Arcade data expressions may not follow dashboard filters. Sum-of-value / Sum-of-reference indicator statistics on real fields do.
- When a dashboard number looks wrong, check the raw counts first. Sometimes the data is fine and it's the filter scope you misread.
