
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

