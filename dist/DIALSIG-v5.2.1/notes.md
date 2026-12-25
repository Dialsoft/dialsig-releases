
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

