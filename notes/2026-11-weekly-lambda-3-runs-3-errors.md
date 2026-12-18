# Why a weekly Lambda showed 3 runs and 3 errors

*Worked on: November 2026*

The first run of my new morning monitoring briefing flagged something odd: a client's weekly grant digest showed 3 runs and 3 errors in the last 8 days.

## The clue was the count

The digest runs once a week. In an 8-day window it should show one run, maybe two. Three runs meant something was invoking it more often than the schedule did.

That something was Lambda itself. The function was hitting its time limit. When an asynchronous invocation fails, Lambda automatically retries it twice more by default. So one scheduled run that timed out became three attempts, and all three timed out the same way. No digest went out on any of the three attempts.

The error counts were accurate. They just weren't three separate problems. They were one problem, retried.

## The fix

Two steps for the digest:

1. Raise the function's timeout to the 15-minute maximum.
2. Send that week's missed digest with a one-time async invoke, rather than waiting for next week's schedule.

```bash
aws lambda update-function-configuration \
  --function-name weekly-grant-digest \
  --timeout 900

aws lambda invoke \
  --function-name weekly-grant-digest \
  --invocation-type Event \
  --payload '{}' --cli-binary-format raw-in-base64-out \
  response.json
```

## Retries for the monitor itself

This made me look at the monitoring job's own settings. For a job that sends an email, automatic retries aren't always a good thing. If the morning briefing fails partway, I'd rather get no email than two or three duplicates. So I set Lambda's asynchronous retry attempts to 0 for the monitor:

```bash
aws lambda put-function-event-invoke-config \
  --function-name daily-monitor \
  --maximum-retry-attempts 0
```

One thing that confused me at first: EventBridge Scheduler has its own retry setting. That's a separate thing. It only applies when the scheduler can't reach the function, for example if the invoke call itself is throttled or fails. Once the scheduler has handed the event to Lambda, it's Lambda's async retry setting that decides whether a failed run is tried again.

## Takeaway

- If a scheduled job shows more runs than its schedule allows, think retries.
- Lambda retries a failed asynchronous invocation twice by default, so one timeout can look like three errors.
- After fixing a timeout, send the missed run by hand instead of waiting for the next schedule.
- For jobs that email people, consider setting async retries to 0. No email is easier to notice and fix than duplicates.
- Scheduler retries and Lambda async retries are two different settings. Know which one you're changing.
