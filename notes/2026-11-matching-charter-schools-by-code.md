# Matching charter schools by code, not by name

*Worked on: November 2026*

A statewide schools pipeline joins state education data onto a list of schools. The state data is keyed on the 14-digit state school code. The vendor data feeding the pipeline only carries the federal NCES ID. So every school needed a bridge from one ID to the other.

## What went wrong

The first bridge went through the state's school directory. It worked for most schools, but 581 charter schools failed to match.

The reason is how the state directory records charters. A charter is listed under its authorizing district, so the district part of its state code doesn't line up with how the federal data identifies it. Going through the state directory, there was no clean path from the NCES ID to the right 14-digit code for those schools. Falling back to matching by name is fragile: names get abbreviated, schools get renamed, and similar names exist in different districts.

## The fix: the federal directory

The federal CCD school directory maps each NCES ID to a state school ID. The last 7 digits of that ID are the state school code, and that 7-digit code is unique statewide: 10,186 codes for 10,186 schools.

For charter schools, the county/district part of the federal state ID is a placeholder. So the join uses only the last 7 digits, which is reliable for everyone, charter or not.

```python
import pandas as pd

ccd = pd.read_csv("ccd_directory.csv", dtype=str, encoding="utf-8")
state = pd.read_csv("state_schools.csv", dtype=str, encoding="utf-8")

ccd["school_code7"] = ccd["ST_SCHID"].str.replace(r"\D", "", regex=True).str[-7:]
state["school_code7"] = state["state_code14"].str[-7:]

assert state["school_code7"].is_unique

bridge = ccd[["NCESSCH", "school_code7"]].merge(
    state[["state_code14", "school_code7"]], on="school_code7", how="left"
)
```

That matched 583 of the 585 previously unmatched public schools. Name matching is still in the pipeline, but only as a last-resort fallback for whatever the code join can't place.

## A smaller fix along the way

Some accented school names were coming through garbled. The state files are UTF-8, and they were being read with a different encoding. Reading them explicitly as UTF-8 fixed the names. Note `dtype=str` above too: codes with leading zeros have to stay text.

## Takeaway

- Join on codes, not names, whenever a code path exists. Use names only as a fallback.
- Know how a directory records special cases. Charters filed under their authorizing district broke the obvious path.
- Look for a code that's unique statewide. Check it with an assertion before trusting it.
- When part of an ID is a placeholder for some records, join on the part that's always real.
- Read files with the encoding they were written in, and keep ID codes as text.
