# One guarded delivery notebook instead of four moving parts

*Worked on: November 2026*

A monthly data delivery ran on two notebooks and two Make scenarios. Each piece did its job, but with four parts the handoffs between them were where problems hid, and none of them had a clear point where it could say "stop, something's wrong." I replaced all four with a single ArcGIS Online notebook that has guards built in.

## What the notebook does

In order:

1. **Freshness check.** It reads each source dataset's last-modified date. If any page is older than today, it stops and sends an alert instead of delivering stale data.
2. **Record count validation.** Counts are checked with hold/alert logic, so a suspicious count holds the delivery and alerts someone rather than pushing it through.
3. **Overwrite** the feature layers.
4. **Upload** the files to the client by SFTP, using paramiko.
5. **Email** the notification through Amazon SES.
6. **Save a manifest to S3** so next month's run has something to compare against.

The ordering matters. All the checks run before anything leaves the building. If a guard trips, nothing gets overwritten, uploaded, or emailed.

## DRY_RUN that can't leak

The part I was most careful about was testing. A test run of a delivery pipeline that can accidentally deliver is not a test. So the notebook has a single `DRY_RUN` switch, and when it's on:

- the email goes only to an internal address, with `[TEST]` in the subject
- the layer overwrite is skipped
- the SFTP upload is skipped
- the manifest save is skipped (so a test doesn't become next month's baseline)

Simplified:

```python
from datetime import date

DRY_RUN = True
INTERNAL_TO = ["<internal test address>"]

def check_freshness(datasets):
    stale = [d["name"] for d in datasets if d["last_modified"].date() < date.today()]
    if stale:
        send_alert(f"Stale data, delivery stopped: {', '.join(stale)}")
        raise SystemExit("Freshness check failed")

def deliver(payload):
    recipients = INTERNAL_TO if DRY_RUN else CLIENT_TO
    subject = ("[TEST] " if DRY_RUN else "") + payload["subject"]

    if not DRY_RUN:
        overwrite_layers(payload)
        sftp_upload(payload)        # paramiko
    send_ses_email(recipients, subject, payload["body"])
    if not DRY_RUN:
        save_manifest_to_s3(payload)
```

The recipient list is chosen in one place from the flag, so there's no second spot in the code where a client address could slip into a test.

## Testing before the live run

Before the first real delivery I ran it against six mock scenarios to make sure each guard tripped when it should and stayed quiet when it shouldn't. The logic held up. What broke was the plumbing:

- **IAM permissions.** The credentials didn't have everything the notebook needed on the first pass.
- **SES region mismatch.** The verified SES identity lived in a different AWS region than the code assumed. The client pointed at one region and the identity was in another, so sending failed until I set the region to match where the identity actually was.
- **Configuration-set permission.** Sending through an SES configuration set needs its own permission, separate from permission to send email.

None of these show up in the logic. They only show up when the notebook actually talks to AWS, which is exactly why the dry runs went all the way through the real SES send, just to an internal address.

## Takeaway

Consolidating four parts into one made the delivery easier to reason about, but the real gain was having one place to put the guards: check freshness and counts first, then do anything irreversible. And design the test mode so it physically can't reach the client. Skip the overwrite, the upload, and the manifest, and route email internally from a single flag. When you test, expect the first failures to be permissions and regions, not your code.
