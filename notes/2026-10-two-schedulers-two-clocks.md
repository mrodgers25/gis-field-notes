# Two schedulers, two clocks: a monthly delivery that shipped last month's data

*Worked on: October 2026*

I support a monthly data delivery for a healthcare client: four datasets about healthcare facilities, refreshed and sent out once a month. The pipeline had two halves. Make.com scenarios refreshed the data pages in S3, and ArcGIS Online notebooks read those pages and built the deliverables. Each half had its own schedule, and on paper the notebooks ran after the refresh.

## What went wrong

Two of the four datasets went out with the previous month's data, or a mix of old and new.

Nothing had errored. The cause was the clocks. Make runs its schedules on Pacific time, which observes daylight saving. The notebook tasks were scheduled at fixed UTC times, which don't. So the gap between "Make writes the data" and "the notebook reads it" was not the gap I thought I had set up. It shifted by an hour when the clocks changed, and that was enough to break the ordering:

- One notebook read its dataset **before** Make had written the new month, so it happily delivered last month's file.
- Another read its dataset **while** Make was still writing it, so it picked up a partial refresh.

Neither notebook had any way to know. A file in S3 looks the same whether it was written five minutes ago or five weeks ago, unless you ask.

## How I fixed it

The quick fix was to move the notebook schedules to UTC times that land after the data refresh in **both** daylight and standard time. Lay the Make run on a UTC timeline for each half of the year, take the later of the two, add margin, and schedule the notebook after that. It means one half of the year has a bit more slack than it needs, but the order holds year-round.

That fixed this month. It didn't fix the real problem, which is that the two schedulers don't know about each other. Fixed times only *hide* a race; they don't remove it. A slow Make run, a retry, or another time change can bring it right back.

So the more durable lesson is to check freshness before delivering. Before using a dataset, look at when it was last written and stop if it's stale:

```python
import boto3
from datetime import datetime, timezone

s3 = boto3.client("s3")

def assert_fresh(bucket, key):
    head = s3.head_object(Bucket=bucket, Key=key)
    modified = head["LastModified"]            # timezone-aware, UTC
    today = datetime.now(timezone.utc).date()
    if modified.date() < today:
        raise RuntimeError(
            f"{key} last modified {modified:%Y-%m-%d %H:%M} UTC; "
            "refresh hasn't run yet. Not delivering."
        )

for key in DATASET_KEYS:
    assert_fresh(BUCKET, key)
```

A check like this turns a silent bad delivery into a loud failure before anything leaves the building. A failed run that alerts me is annoying; a client receiving last month's data is much worse.

## The takeaway

When two separate systems each run on their own schedule, you don't have a pipeline, you have a race with a head start. Watch for time zones in particular: one tool in local time with daylight saving and another in UTC will drift apart twice a year. Pick schedule times that work in both seasons as a stopgap, but don't trust the clock to enforce order. Have the consumer verify that the data is actually fresh before it delivers anything.
