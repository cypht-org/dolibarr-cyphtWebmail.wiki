# Troubleshooting

## For users

**My sent messages aren't in Sent.**
Your account needs a profile. In the webmail, open **Settings** > **Profiles** and add one for your account.

**Messages I receive show as plain text.**
In the webmail, open **Settings** > **Site** and untick **Prefer text over HTML when reading messages**.

**The webmail menu is in the wrong language.**
Click **Reload** at the bottom of the webmail menu.

**I can't find the New message button on a card.**
The record has no email address, or the document has no contact with one. Add an email and the button shows up.

**The Webmail box isn't on the home page.**
Open the webmail, wait a few seconds, then reload the home page. The box hides itself when the webmail hasn't been opened for a day.

## For administrators

**The home page box or the New message button is missing for everyone.**
Switch the module off and on again in **Modules/Applications**. Dolibarr registers the module's buttons and boxes when it is switched on.

**Menu entries or permissions didn't change after an upgrade.**
Same fix: switch the module off and on again.

**Sending fails with "550 invalid header format".**
Update to 1.2.0 or later. Older builds send HTML messages that strict mail servers reject.

**Users' mail settings vanished, or their passwords stopped working.**
Check whether `CYPHTWEBMAIL_CONFIG_SECRET` changed in **Home** > **Setup** > **Other**. It encrypts the stored mailbox passwords, if it changed users have to enter them again.

**Old sessions pile up in `documents/cyphtwebmail/sso_sessions/`.**
They are cleaned up from time to time. Lower `CYPHTWEBMAIL_SESSION_GC_DIVISOR` to clean up more often.

### When building from git

**The build stops with no error.**
Look at `debug.log` and `last_build_log.ndjson` in the module folder. It's usually PHP's execution time limit.

**"A build is already running" and none is.**
Delete `documents/cyphtwebmail/build.lock`. It is ignored anyway after 7 minutes.

**Changes under `cypht/modules/` have no effect.**
Build again, those files are copied into Cypht during the build.

## Still stuck?

Open an issue on [GitHub](https://github.com/cypht-org/dolibarr-cyphtWebmail/issues) with what you did, what you expected, and the error from Dolibarr's log if there is one.

---

<table align="left"><tr><td><a href="Configuration">← Configuration</a></td></tr></table>
<table align="center"><tr><td><a href="Home">Home</a></td></tr></table>
<br clear="all">
