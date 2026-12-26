# DIALSIG release notes

> Signatures under internet mail and mail between users, and Finger plans, for
> The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). After the DialSoft Signature
> Editor 1.0 to 4.5 by Richard Iglar and Phil Henning.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSIG\DIALSIG.RLN.

## v5.2.2 (2026-12-26) NEXT and BACK no longer lock the settings pages

> Turning from one settings page to the next no longer locks up the line

Fixed
- Choosing **NEXT** or **BACK** in the Exit field of a settings page locked up
  the Sysop's line until it was hung up. 5.0.1, 5.1.1 and 5.2.1 have this
  fault. The page now closes the way SAVE does, is saved, and the other page
  opens.
- If the line drops while a settings page is open, nothing on that page is
  saved. Before, a page that was only half filled in could be.

Nothing else has changed. Your settings and data stay as they are.

## v5.2.1 (2026-12-25) Signs mail between users, and shows what is on

> Mail inside the BBS can be signed too, and the page says clearly if signatures are on

**New**

- Mail between users of the BBS can be signed too. It is a setting, "Mail on
  this BBS" on the first settings page, and it is off until you turn it on. It
  works without internet mail. The signature is added about a second after a
  message is sent.
- The top line of the signature page shows ON or OFF for three things: your
  signature, mail on this BBS, and internet mail. It shows what happens to a
  message sent now. If nothing is signed, the page says so and why.
- For Sysops, C is a check page. It lists each part, whether it works, and what
  to press if it is off, and counts the messages signed since the BBS started.
- T on that page sends you a test message and tells you if it was signed.

**Changed**

- If internet mail is switched off in the BBS itself (`SMTPONL` in GALSMTP),
  the page now says OFF for it. It used to say "on", because it only looked at
  its own setting.
- `/PRIMARY` and `/ALTERNATE` also answer which mail is signed now.
- H, the help, says whether signatures are added now, and how to try it.
- A message that was signed and is then forwarded to the internet does not get
  a second signature.

**Good to know**

- A message is never changed while somebody has it open. DIALSIG tries again
  for two minutes, then leaves it as it is and notes that in the Audit Trail.
- The footer of the BBS is only added to internet mail.
- Mail that programs write in a user's name while that user is not on is not
  signed. Forwarded mail isn't either.
- Signatures, plans and settings from 5.1.1 stay as they are.
- Tested on a simulated BBS with a stand-in for the messaging engine. Signing
  mail between users has not run on a real board yet, so please use the test
  message once after you turn it on.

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
