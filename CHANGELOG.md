# Meio Alts

## 1.5.0

- New, off at first: raid lockouts. A Raids column shows how many raids each character is saved
  to, and hovering the character lists each one with bosses down, raid ID, the last few bosses
  still up and when it resets (`/alts show raids`, or the Raid lockouts setting). Each
  character's lockouts are read when you log it in and after a boss kill
- New, off at first: a warning for mail the game will delete instead of sending back (auction
  house mail, and mail that was already returned once). A character's hover says how many and
  when, and at login one chat line names who loses gold or items within 3 days
  (`/alts deleted on`, or the Deleted mail setting). It learns which mail that is the next time
  each character opens a mailbox

## 1.4.1

- Characters with Cyrillic names (Russian realms) now match however their name is typed,
  as Latin names with accents already did
- With Meio Hub, its launcher shows how many alts are rested full and how many profession
  cooldowns are ready

## 1.4.0

- Logging out away from an inn or city, one chat line during the countdown says rested XP
  builds 4x slower there, so you can cancel and walk to one (`/alts logout off`). Quiet at
  max level and when your rest is already full

## 1.3.0

- Profession cooldowns: hover a character for when Transmute, Mooncloth and the Salt Shaker
  are ready. At login one chat line names the ready ones (`/alts cooldowns off`, or the
  "Cooldowns alert" checkbox, to stop it)

## 1.2.1

- Fixed: an alt last seen on a clock ahead of this one showed rested XP as "+-124%"
- Settings names no longer cut off with "..."

## 1.2.0

- Click a column heading to sort by it: gold, rested XP, level, last seen and the rest.
  Click again to reverse, a third time for the usual order (you first, then by level), or
  `/alts sort Gold`. Characters on this realm and faction stay above the others
## 1.1.0

- Rested XP counts Forever's Well Rested Legacy talent: faster filling and a higher cap, so
  "full in" is right for characters that have it (the tooltip names the talent and the cap)
- At login, one chat line names your alts that are fully rested or will be within a day,
  each once until you play it again (`/alts rest off` to turn it off)
- Characters on your other WoW account: `/alts add Name` puts them in the mailbox To list
  (under Other account) and in the list. Forever won't let you friend them, so nothing else
  fills their name in
- Right-click a column heading to hide it (or `/alts hide Mail`): the window narrows to fit
- The gold total counts what you can actually mail: this realm and faction, with mail. Hover
  it for each realm and faction and the grand total. Characters elsewhere sort last, faded
  (`/alts elsewhere off` hides them)
- Hover shows unspent Legacy points

## 1.0.1

- Same-name characters on different realms no longer overwrite each other: the realm is
  blank at login on Forever, so characters are now told apart by their server too. Existing
  records are kept and only merged when name, class and race match
- Expired mail drops out of the mailbox gold and its warning clears
- At max level, gold, zone and the rest are recorded again (only XP is skipped)

## 1.0.0

- First release: every character in one list beside the Esc menu and in `/alts`, with
  level, XP and rested XP (still filling while logged out), gold, mail, where they are and
  when you last played them; hover a character for bags, durability, professions and more
- Mailbox: pick one of your characters to send to, and Alt-click a bag item to attach it
