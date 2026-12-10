# A scheduled Lambda that ran in the wrong mode

*Worked on: November 2026*

I run a small task-tracking Lambda that posts a digest by email. The same function handles more than one digest: the input event carries a mode, and the code builds a different summary depending on which mode it gets. A daily schedule asks for the daily digest, a weekly schedule asks for the weekly one.

One morning the daily email showed up with weekly content in it.

## What went wrong

Nothing in the code had changed, so I went to the trigger. The daily EventBridge Scheduler schedule had an empty payload. The mode JSON that should have been in the schedule's input just wasn't there.

That alone shouldn't have produced a wrong email. The real problem was in how the function handled a missing mode: it defaulted to weekly. So an empty event didn't fail, it quietly ran as the weekly digest and sent it to the daily audience. Everything looked healthy from the outside. The function ran on time and exited cleanly.

The handler looked roughly like this:

```python
def lambda_handler(event, context):
    mode = (event or {}).get("mode", "weekly")   # silent default
    if mode == "daily":
        return send_daily_digest()
    return send_weekly_digest()
```

## The fix

The immediate fix was in the console: I set the schedule's input back to the mode JSON so the daily schedule passes the daily mode again.

```json
{"mode": "daily"}
```

That got the right email going out. But the default was what turned a missing payload into a wrong email instead of an obvious error, so I didn't want to leave it as it was. There are two reasonable options. Make the default the safer mode, so a missing payload produces the less disruptive output. Or refuse to guess and fail loudly:

```python
VALID_MODES = {"daily", "weekly"}

def lambda_handler(event, context):
    mode = (event or {}).get("mode")
    if mode not in VALID_MODES:
        # Fail loudly so the error shows up in logs/alerts
        raise ValueError(f"Missing or unknown mode: {mode!r}. Event: {event}")
    if mode == "daily":
        return send_daily_digest()
    return send_weekly_digest()
```

For a job that emails people, I lean toward failing loudly. A run that errors shows up in the logs. A run that sends the wrong content just confuses the people reading it.

## Why the payload goes missing

The schedule's input is easy to lose, because it's part of the schedule, not the function. Recreate a schedule and the payload is something you have to put back by hand. Moving the function to another region is a good example: the schedules get rebuilt to point at the new function, and if the input isn't re-entered on each one, every schedule fires with an empty event. The function code moved over just fine. The schedules are where it broke.

## Takeaway

- If a Lambda's behavior depends on its input event, a missing payload is a real failure mode, not an edge case.
- Don't let a missing mode silently fall back to something that sends a different email. Default to the safer mode, or raise an error.
- The input payload lives on the EventBridge Scheduler schedule. When you recreate a schedule, put the input back yourself.
- After recreating schedules (for example, after moving a function to another region), check the payload on every one of them, not just the target.
