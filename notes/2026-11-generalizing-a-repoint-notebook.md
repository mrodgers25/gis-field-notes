# Generalizing a one-client repoint notebook into a reusable tool

*Worked on: November 2026*

I had a notebook that did one job for one client: take a copied web map and dashboard and point them at a new year's layer. It worked, but it was full of assumptions about that client's specific layer. The next time the same need came up, I didn't want to start over, so I generalized it to repoint any layer in any web map.

## What was tricky

Swapping the layer reference in a web map is the easy part. The hard part is the dashboard. Dashboard widgets and expressions refer to fields by name, and a new year's layer doesn't always use exactly the same field names. Sometimes the difference is just case or an underscore, which is easy to miss by eye and easy to break.

The bigger trap is renaming too much. A naive find-and-replace on the dashboard JSON would hit a field called `Students` and also the word "Students" in a widget caption, or "Year" in a title. Those captions are plain English that a person wrote, and they should be left alone.

## How I solved it

**Show the whole map first.** The tool lists every layer in the web map with match indicators, so I can see which layer is the old one and how the new one lines up before anything changes.

**Auto-match field names, loosely.** Matching ignores case and underscore differences, so a field that only changed formatting still pairs up with its counterpart:

```python
def norm(name):
    return name.lower().replace("_", "")

def match_fields(old_fields, new_fields):
    new_by_norm = {norm(f): f for f in new_fields}
    return {
        old: new_by_norm[norm(old)]
        for old in old_fields
        if norm(old) in new_by_norm and new_by_norm[norm(old)] != old
    }
```

**Rename only where the old layer is actually used.** Field references are renamed only in the dashboard widgets and expressions that are linked to the old layer. Widgets tied to other layers aren't touched, and text that is just words, like a caption that says "Students" or "Year," stays as written.

**Build in safety.** This tool edits live items, so it has guardrails:

- **Protected item IDs.** A list of items the tool refuses to modify, so it can't be pointed at the wrong map or dashboard by accident.
- **Dry run by default.** It reports what it would change unless I explicitly turn that off.
- **JSON backups** of the web map and dashboard before writing.
- **An undo cell** that restores from those backups.

```python
DRY_RUN = True
PROTECTED_IDS = {"<protected item id>"}

def save_item(item, new_json):
    if item.id in PROTECTED_IDS:
        raise ValueError("Refusing to modify a protected item")
    backup_json(item)
    if DRY_RUN:
        print(f"[DRY RUN] would update {item.title}")
        return
    item.update(data=new_json)
```

## Testing before delivery

Before handing it over, I unit-tested the helper functions against mock web map and dashboard JSON: the field matching, the layer-scoped renaming, and the leave-captions-alone behavior. Mock JSON made it easy to set up the awkward cases on purpose without risking a real item. After that, the tool worked on the real items.

## Takeaway

When you turn a one-off script into a tool, the work moves from "make it do the thing" to "make it do only the thing." Scope edits to where the old layer is actually referenced, match names loosely but rename narrowly, and make the safe path the default: dry run, backups, an undo, and a list of items it must never touch. Testing the helpers against mock JSON first is what made me comfortable running it on real items.
