# Emailing yourself when any notebook cell fails

*Worked on: November 2026*

I had a scheduled ArcGIS Online notebook, and I wanted an email if anything in it broke. A scheduled notebook runs with nobody watching, so an error can sit there until someone notices the data is stale.

## What was tricky

The obvious approach is a try/except around the work in each cell. That gets ugly fast. Every cell needs the same wrapper, it's easy to forget one when adding a new cell, and wrapped errors often lose the normal traceback that makes them easy to debug. I wanted one piece of setup that covered the whole notebook.

## The fix: a custom exception handler

Notebooks run on IPython, and IPython lets you register your own handler for uncaught errors with `set_custom_exc`. Register it once near the top, and it runs for any uncaught error in the cells after it.

```python
import traceback

def email_on_error(shell, etype, evalue, tb, tb_offset=None):
    # keep the normal red traceback in the notebook
    shell.showtraceback((etype, evalue, tb), tb_offset=tb_offset)

    tail = "".join(traceback.format_exception(etype, evalue, tb))[-3000:]
    try:
        send_group_email(
            subject=f"Notebook failed: {etype.__name__}",
            body=f"{etype.__name__}: {evalue}\n\n{tail}",
        )
    except Exception as mail_error:
        print("Could not send the failure email:", mail_error)

get_ipython().set_custom_exc((Exception,), email_on_error)
```

`send_group_email` stands in for the function I already had for emailing the members of an ArcGIS Online group from a notebook.

Two details matter here:

- **`shell.showtraceback` comes first.** A custom handler replaces the default behavior, so without that call the notebook would no longer show the error where you'd expect it.
- **The email carries the useful parts.** It has the error type, the message and the last part of the traceback, which is usually enough to tell what broke before opening the notebook.

## Known gaps

This isn't a complete safety net, and I'd rather write the gaps down than assume they're covered:

- **Errors the code already catches.** If a cell has its own try/except and just prints a message, the handler never sees it. Those need their own alert, or need to re-raise.
- **Errors before the handler is registered.** If an import or the sign-in fails in an earlier cell, no email goes out. Register it as early as possible, though the email function itself has to exist first.
- **Scheduled runs.** Whether the handler fires the same way in a scheduled run as it does interactively needs testing. The way to check is to schedule a notebook with a deliberate error in it and see whether the email arrives.

## Takeaway

- `set_custom_exc` gives you one failure alert for the whole notebook instead of a try/except in every cell.
- Always call `showtraceback` in the handler so the normal error output survives.
- Protect the email step itself, so a mail problem doesn't hide the original error.
- Test failure alerts by causing a failure, in the same mode the notebook really runs in.
