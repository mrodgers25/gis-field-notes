# Login works, uploads fail: diagnosing an SFTP delivery

*Worked on: November 2026*

A monthly file delivery to a client ran through a Make.com scenario that uploaded files over SFTP. One month it failed with "read ECONNRESET" at the step "Cannot initialize the scenario." The tempting conclusion is a bad password. The evidence said otherwise.

## Reading the first error

ECONNRESET means the other side hung up. Here it happened during the connection itself, before any login was attempted. So the message couldn't be telling me anything about the username or password, because the conversation never got that far.

## Testing the steps one at a time

Next I tried the same server by hand in FileZilla, and went through it step by step:

| Step | Result |
|------|--------|
| Log in | Worked |
| List the folder | Worked |
| Write a file | Failed every time: SSH_FX_FAILURE, "Server error" |

That narrows it down a lot. Credentials that can log in and list a folder are good credentials. SSH_FX_FAILURE is SFTP's generic failure code, so it doesn't name a cause, but a write that always fails after a good login points at the client's side: folder permissions, a storage quota, or a change behind their SFTP server.

It also gave me something specific to send them. "Login and listing work, every write fails with this code" is a much better request than "SFTP is broken."

## The email that went out anyway

There was a second problem. The old process had already emailed "files are ready," even though the upload had failed. The notification and the upload weren't connected.

The replacement notebook sends that email only when every upload succeeds. Otherwise it alerts us internally.

```python
failed = []
for path in files:
    try:
        remote = f"{REMOTE_DIR}/{path.name}"
        sftp.put(str(path), remote)
        if sftp.stat(remote).st_size != path.stat().st_size:
            raise IOError("size mismatch after upload")
    except Exception as e:
        failed.append(f"{path.name}: {e}")

if files and not failed:
    send_ready_email()
else:
    send_internal_alert(failed or ["no files to upload"])
```

## One more thing to ask about

If a server allowlists IP addresses, moving the upload to a different platform can hit the same wall. ArcGIS Online connects from different addresses than Make.com does. So when switching from one to the other, ask the client whether they restrict by IP, before assuming the new version will work.

## Takeaway

- Note which stage an error happens at. A reset before login says nothing about the password.
- Test connect, login, list and write separately. The first one that fails tells you whose problem it is.
- Only send "files are ready" after every upload has succeeded.
- Send failure alerts to yourself, not to the client's recipients.
- Ask about IP allowlists before moving a delivery to a new platform.
