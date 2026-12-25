# DIALSIG release notes

> Signatures under internet mail, and Finger plans, for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). After the DialSoft Signature
> Editor 1.0 to 4.5 by Richard Iglar and Phil Henning.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSIG\DIALSIG.RLN.

## v5.1.1 (2026-12-25) A signature in three questions

> The signature page is new: you see your signature, and making one takes a minute

**New**

- The page shows your signature the way it goes under your email, on a sheet
  of paper. Below it is one line on where it comes from, and only the keys
  that do something right now.
- M makes a signature step by step: your name, something about you, and a last
  line. ENTER skips a question. It takes shape on the screen as you answer.
- Then you pick a look. There are six: Simple, Side by side, Friendly letter,
  BBS classic, Between the lines, and Straight from the BBS. Each is shown
  with your own words in it.
- H explains in a few lines what a signature is and what the keys do.
- Sysops can change the six looks in CNF (`LOOK1` to `LOOK6`), or leave some
  out by making them empty.

**Changed**

- "Primary" and "alternate" are now called the first and the second signature.
  The commands `/PRIMARY`, `/ALTERNATE` and `/NOSIG` are the same.
- One key does one thing. W opens the editor, 1 or 2 switches signature, O
  turns it off and on, B goes back to the standard one. The Finger plan has a
  page of its own, under F.
- In the editor, users see their name and address instead of codes such as
  `@USERID@`.
- For Sysops, D lists the standard texts, and each has a page like a user's.
- Some settings have a clearer name. What they do is the same.

**Upgrading from 5.0.1**

- Signatures, plans and settings stay. Texts you changed in CNF stay too, if
  the new version still uses them.
- Tested on a simulated BBS, not on a real board yet.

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
