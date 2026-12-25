# DIALSIG release notes

> Signatures under internet mail, and Finger plans, for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). After the DialSoft Signature
> Editor 1.0 to 4.5 by Richard Iglar and Phil Henning.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSIG\DIALSIG.RLN.

## v5.0.1 (2026-12-25) DIALSIG for The Major BBS v10

> Written anew for The Major BBS v10. No activation code, no trial period

**What it does**

- Every message that leaves the BBS for the internet gets the signature of
  its writer, below the standard `-- ` line that mail programs know.
- Whoever looks a user up with Finger sees the user's plan.
- Each user has two sets of texts, primary and alternate. `/PRIMARY`,
  `/ALTERNATE` and `/NOSIG` change over anywhere on the BBS.
- Sysops set the texts for users without their own, and a footer for the
  whole BBS. They can view, change and remove the texts of any user.

**New since 4.5**

- Runs on The Major BBS v10 only.
- One page with everything on it: what you have, what is in use, one key for
  each text. V shows a text the way others will see it.
- `@USERID@`, `@EMAIL@` and `@BBS@` in a text are filled in when the message
  leaves.
- All settings on two Full Screen Data entry pages on the BBS. Changes work
  at once.
- A list of the users who have written a text.
- The files DIALSIG makes are in a folder of their own, `C:\BBSV10\DIALSIG`.
- No activation code and no trial period.
- Installer and uninstaller, and a PDF manual.

**Fixed since 4.5**

- A percent sign in a plan could garble the answer to Finger, or stop the BBS.
- A signature that did not fit under a message could be cut, or written past
  the end of a buffer. Now it goes in whole or not at all, and a signature
  that was left out is noted in the Audit Trail.
- The setting for the Registry entry in Finger was not looked at correctly.
- Color codes and other control characters no longer get into email, and long
  lines are wrapped at 76 characters.
- A missing mail or Finger module no longer matters: the BBS starts, and the
  sysop page says what was not found.

**Good to know**

- Newsgroup signatures only work if the BBS has a way in for them. The v10
  module kit does not list one, so the page normally leaves them out.
- The web pages of 4.5 (Active HTML) are gone.
- Signatures and settings of 4.5 are not taken over. Setup keeps the old
  DIALSIG.MSG in `DIALSIG\BACKUP`.
- Plans can have up to 20 lines (4.5 allowed more).
- Tested on a simulated BBS, not on a real board yet.

## Earlier versions, for Worldgroup

- 1.0 to 1.5 (1996), 2.0 (1999) and later up to 4.5: Internet SMTP/NNTP/PLAN
  Signature Editor, by Richard Iglar and Phil Henning for DialSoft.
