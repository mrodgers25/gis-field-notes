# A daily AI briefing on the health of client data systems

*Worked on: November 2026*

I look after a growing number of small data systems for clients: scheduled pipelines, public web apps, data links between a CRM and a map. Each one has its own logs and its own way of failing. Checking them one by one every morning wasn't realistic, and waiting for a client to tell me something looked off is the worst way to find out.

## What I built

A read-only monitoring Lambda that runs every morning at 7am. EventBridge Scheduler triggers it with the America/Los_Angeles time zone set on the schedule, so it stays at 7am local through daylight saving changes.

For each client it checks the pipelines, the public apps and the data links. It signs in to ArcGIS with a separate login per client org, so each check sees exactly what that org can see and nothing more. It doesn't change anything. It only reads.

Then, instead of emailing a wall of status lines, it hands today's results plus the last 7 days of history to an AI model and asks for one plain-English briefing. The history is what makes the briefing useful. A single failure today means something different if the job also failed yesterday, or if it failed and then succeeded.

The shape of the run:

```python
def lambda_handler(event, context):
    results = []
    for client in load_clients():
        gis = sign_in(client)            # separate login per client org
        results += check_pipelines(client, gis)
        results += check_apps(client, gis)
        results += check_data_links(client, gis)

    history = load_history(days=7)
    save_history(results)
    briefing = summarize_with_model(results, history)
    send_email(briefing)
```

## The tricky parts

The hard part wasn't calling the model. It was deciding what counts as a problem.

- **Recovered jobs.** A job that failed and then succeeded on its next run isn't healthy and isn't broken. I gave it its own "recovered" status so the briefing mentions it without raising an alarm.
- **Locked sheets.** A sheet a pipeline reads from can get locked, and the pipeline may not complain loudly. The monitor flags it directly.
- **Sharing drift.** A public app is only useful if its sharing is what we intended. The monitor checks that each app's sharing still matches what's expected, which catches both "someone made it private" and "someone shared something they shouldn't have."

## The first run

On its very first run it caught a real problem nobody had noticed: a client's weekly grant digest showed 3 runs and 3 errors in the last 8 days. That one line justified the whole project. (Why a weekly job shows 3 runs in a week is its own story, which I wrote up separately.)

## Takeaway

- Keep monitoring read-only, and give it its own login per client org.
- Raw status is noise. Comparing today against recent history is what turns it into a briefing someone will actually read.
- "Failed then succeeded" deserves its own status.
- Check configuration that can drift quietly, like sharing, not just whether jobs ran.
- Set the scheduler's time zone explicitly so the briefing arrives at the same local time all year.
