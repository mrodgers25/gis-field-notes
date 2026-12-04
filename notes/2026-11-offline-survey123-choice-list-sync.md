# Keeping an offline Survey123 choice list in sync with a layer

*Worked on: November 2026*

Field teams on one project pick their village from a dropdown in a Survey123 form. The list of villages lives in a feature layer that keeps changing as new villages are added, and the form needed to keep up with it. The catch: the teams are often offline. A live search against the layer wasn't an option, so the dropdown had to come from a `select_one_from_file` list backed by a CSV that the field app downloads ahead of time.

## What made it tricky

My first thought was to let Make.com append new villages to the CSV as they showed up. Make had no reliable CSV-append action, so that was out. I moved the whole job into a nightly ArcGIS Online notebook instead.

The second problem was where the CSV lived. If the file sits in the form's media folder, every change means republishing the form. The CSV has to be an ArcGIS Online CSV item that the form references. Then the notebook can update the item and the field app picks up the new list without anyone touching the form.

## How the notebook works

**Matching.** A village is identified by its name plus its partner, not name alone. Both are normalized into a key before comparing: trim and lowercase. That small step caught near-duplicates that would otherwise have shown up as two choices, like a trailing space or different capitalization.

**Cleaning.** Some characters break Survey123 choices, so the notebook strips them before writing the CSV.

**Backup.** Before updating anything, it writes a dated backup of the current CSV.

**Update.** Then it updates the CSV item in place.

Simplified:

```python
import re

def norm_key(name, partner):
    return (str(name).strip().lower(), str(partner).strip().lower())

def clean_choice(text):
    # illustrative: remove characters that break Survey123 choice lists
    return re.sub(r'[",\']', "", str(text)).strip()

layer_keys = {norm_key(r["village"], r["partner"]): r for r in layer_rows}
csv_keys   = {norm_key(r["label"],   r["partner"]): r for r in csv_rows}

to_add    = [layer_keys[k] for k in layer_keys.keys() - csv_keys.keys()]
to_delete = [csv_keys[k]   for k in csv_keys.keys() - layer_keys.keys()]
```

## Guardrails on deletes

Adding a village is low risk. Deleting one is not: if a field worker's village disappears from the list, they can't submit. So deletion sync has three guards:

- **A cap of 5 deletes per run.** More than that and something upstream is probably wrong, so the run stops instead of trusting it.
- **A stop if the layer comes back empty.** An empty query result looks exactly like "every village was deleted." The notebook treats it as a failure, not an instruction.
- **Protected default rows** that are never removed, no matter what the layer says.

```python
MAX_DELETES = 5

if not layer_rows:
    raise SystemExit("Layer returned no rows; not syncing")

to_delete = [r for r in to_delete if r["name"] not in PROTECTED_ROWS]
if len(to_delete) > MAX_DELETES:
    raise SystemExit(f"{len(to_delete)} deletes exceeds cap of {MAX_DELETES}")
```

## Takeaway

For offline forms, the choice list is a copy of the data, and copies need a sync job you can trust. Normalize keys before comparing so whitespace and capitalization don't create duplicate choices. Be generous with adds and stingy with deletes: cap them, refuse to act on an empty source, and protect the rows that must always be there. And keep the CSV as its own ArcGIS Online item rather than in the media folder, so updating the list never means republishing the form.
