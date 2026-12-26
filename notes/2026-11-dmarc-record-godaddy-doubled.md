# A DMARC record that GoDaddy silently doubled

*Worked on: November 2026*

I was setting up email authentication for a domain that sends automated emails through Amazon SES and Make.com. Part of that is a DMARC record, a DNS TXT record that tells receiving mail servers what to do with messages that fail authentication. I added the record, and it didn't work.

## What went wrong

DMARC records live at a specific name: `_dmarc` in front of the domain. The instructions you find usually give the full name, `_dmarc.example.com`, so that's what goes into the form.

GoDaddy's DNS Name field automatically appends the root domain to whatever you type. So entering the full name created this:

```text
Entered:  _dmarc.example.com
Created:  _dmarc.example.com.example.com
```

Nothing warns you. The record saves normally and shows up in the list. It just sits at a name no mail server will ever look up.

## The fix

Enter only the part before the domain:

| Field | Value |
|-------|-------|
| Type | TXT |
| Name | `_dmarc` |
| Value | `v=DMARC1; p=none; rua=mailto:reports@example.com` |

The value above is a generic example. `p=none` is the monitoring setting: it asks for reports without affecting delivery.

A lookup from the command line shows which name the record really landed on:

```bash
dig +short TXT _dmarc.example.com
dig +short TXT _dmarc.example.com.example.com
```

The first should return the record. If the second one does, the domain got doubled.

The same thing can happen with any record that has a long name, such as the DKIM records SES asks you to add. If a provider's instructions give you a full name, check whether your DNS host wants the whole thing or only the part before the domain.

## A related gap: DKIM for Gmail connections

While working through this I ran into a second gap. The domain's automated emails didn't all leave through the same door. Some went through SES, and some went through a Gmail connection in Make.com.

Messages sent through that Gmail connection go out through Google, so setting up DKIM in SES does nothing for them. They aren't DKIM-signed for the domain until DKIM is turned on in Google Workspace, which is a separate step in the admin console with its own DNS record.

## Takeaway

- In GoDaddy, enter only the host part of the name. For DMARC that's `_dmarc`, not the full domain.
- A DNS record that saves without an error can still be at the wrong name. Look it up from outside to confirm.
- List every service that sends email for a domain before setting up authentication. Each one needs its own setup.
- Emails sent through a Gmail connection depend on Google Workspace's DKIM setting, not on SES.
