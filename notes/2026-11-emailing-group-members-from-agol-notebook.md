# Emailing a group's members straight from an ArcGIS Online notebook

*Worked on: November 2026*

A nonprofit client had an ArcGIS Online notebook that needed to send email alerts. The usual routes were all off the table: no SES, no SMTP server, no Make.com scenario. I wanted something that would work from inside ArcGIS Online with nothing else to set up.

## The approach: let the group do the mailing

ArcGIS Online groups can notify their members. From a notebook running under `GIS("home")`, you can call `notify()` on a group and ArcGIS Online sends the email for you. So the setup was:

1. Create an ArcGIS Online group for the people who should get the alerts.
2. Add the recipients as members.
3. Call `group.notify(...)` from the notebook.

```python
from arcgis.gis import GIS

gis = GIS("home")
group = gis.groups.get("<group id>")

result = group.notify(
    users=["member_username"],
    subject="Test alert",
    message="This is a test from the notebook.",
    method="email",
)
print(result)
```

A few things to know going in. The mail goes to the email address on each member's ArcGIS Online profile, not one you pass in. Recipients have to be members of the group. And on the first test, check your spam folder.

## Testing without spamming everyone

I didn't want a test run to email the whole list, so the test notebook sent only to me by default. A flag at the top switched it to all members:

```python
SEND_TO_ALL_MEMBERS = False   # flip to True to send to everyone

if SEND_TO_ALL_MEMBERS:
    recipients = group.get_members()["users"]
else:
    recipients = [gis.users.me.username]
```

I tested it with a two-person group and the emails came through.

## The catch: "accepted" isn't "delivered"

`notify()` only tells you that ArcGIS Online accepted the request. There's no delivery receipt. And if you pass the whole list in one call, you get one result for everyone, so you can't tell which person it worked for.

To get per-person feedback, I looped over the members and made one `notify()` call each:

```python
for username in recipients:
    try:
        r = group.notify(
            users=[username],
            subject="Alert",
            message="...",
            method="email",
        )
        print(f"{username}: sent ({r})")
    except Exception as e:
        print(f"{username}: failed ({e})")
```

That still doesn't prove anyone read it, or even that it reached their inbox. "Sent" here means ArcGIS Online took the request for that one user. But now a failure points at a specific person instead of hiding inside one result for the whole list.

## Still to check

One thing I haven't confirmed yet: whether this works when the account running the notebook is only a member of the group, not its owner. My test ran as the owner. Before handing this off to run under another account, that's the next thing to try.

## Takeaway

- If you need simple email alerts from an ArcGIS Online notebook and have no mail service set up, a group plus `group.notify(..., method="email")` gets you there.
- Mail goes to members' profile email addresses, and recipients must be in the group.
- Test against just yourself by default, with an explicit flag to send to everyone.
- `notify()` confirms acceptance, not delivery. Loop one user at a time if you want a sent or failed line for each person.
