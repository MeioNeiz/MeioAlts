# Meio Alts

Whose rested XP is full, and which alt still has a raid free? See every character's rested XP,
gold and mail in one list beside the Esc menu, with raid lockouts once you turn them on.

For WoW Forever: counts the Well Rested Legacy talent and shows each alt's unspent Legacy
points. Does one job: your alts at a glance. A light Altoholic alternative.

![The Esc game menu: before, the menu alone; with Meio Alts, a list beside it of six
characters with level, XP and rested bars, gold, mail and zone, and the mouse on Elowen:
Well Rested 5/5 counted, rested XP full in 3d 18h, 2 Legacy points to spend](docs/before-after.png)

## What it does

Press Esc and the list sits beside the game menu, where Log Out is, or type `/alts` for a
window you can move. Each character joins the list the first time you log it in.
Click a heading to sort by it (click again to reverse), or right-click to hide the columns
you don't need.

- **Raid lockouts**: a Raids column shows how many raids each character is saved to. Hover the
  character for each one's bosses down, raid ID and reset, and the last few bosses still up.
  Off by default: turn it on with `/alts show raids` or Raid lockouts in Settings. Each
  character's lockouts are read when you log it in and after a boss kill

![The /alts window with the Raids column on and the mouse on Thorgrim, 2 saved: Onyxia's Lair
1/1 resets in 1d 5h, Molten Core 8/10 resets in 3d 5h, raid ID 8812, still up Majordomo
Executus and Ragnaros](docs/raids.png)

- Gold on every character and in their mailboxes, with a total of what you can mail over
  (this realm and faction; the rest on hover)
- Rested XP keeps filling while a character is logged out, with the time until it is full,
  Well Rested included. At login one chat line names the alts that are full or nearly full
- Logging out away from an inn or city, a chat line says rest builds 4x slower there
- Mail about to expire is marked; mail you send to your own characters counts at once
- Hover a character for its hearthstone, free bag slots, durability, Soul Shards,
  professions, unspent Legacy points and time played
- Profession cooldowns: the hover says when Transmute, Mooncloth and the Salt Shaker are
  ready, and at login one chat line names the ready ones
- At the mailbox, a button beside To lists your characters, and Alt-click on a bag item
  attaches it. Characters on your other WoW account can't be friended on Forever: add them
  with `/alts add Name` and they are in the list too

![Send Mail at the mailbox with the mouse on the button beside To: a Send to list of four
characters with their levels](docs/mail.png)

Lighter than Altoholic: nothing on screen until you press Esc. For item counts across your
characters, Baganator and Syndicator do that well and work alongside it.

Settings: Esc > Options > AddOns > MeioAlts, or `/alts settings`. New extras start off.

- `/alts`: open or close the window
- `/alts menu on|off`: the list beside the Esc menu
- `/alts rest on|off`: the chat line at login about full alts
- `/alts cooldowns on|off`: the chat line at login about ready cooldowns
- `/alts deleted on|off`: warn about mail the game will delete, not return: on the hover, and
  a chat line at login in its last 3 days (off by default)
- `/alts logout on|off`: the chat line when you log out away from an inn or city
- `/alts hide|show Column`: hide a column or bring it back
- `/alts sort Column|off`: sort the list by a column (`off`: you first, then by level)
- `/alts elsewhere on|off`: characters on other realms and factions in the list
- `/alts add Name` / `/alts remove Name`: a character on your other WoW account
- `/alts mail on|off`: the mailbox button and Alt-click to attach
- `/alts mailsend on|off`: Alt-click also sends at once (to your own characters, items only)
- `/alts forget Name`: take a character off the list
- `/alts reset`: put the window back in the middle
- `/alts help`: all of these in chat

## Install

Use your addon manager (CurseForge, Wago), or unzip a GitHub release into
`World of Warcraft\_forever_\Interface\AddOns` and restart WoW fully.

## Feedback

Bugs, ideas or just a thumbs up: leave a comment on the CurseForge or Wago page you got it from. [GitHub issues](https://github.com/MeioNeiz/MeioAlts/issues) are welcome too.

## More Meio addons

[Meio Trainer Compare](https://www.curseforge.com/wow/addons/trainercompare) | [Meio Next Stop](https://www.curseforge.com/wow/addons/leavebutton) | [Meio Auto Rank](https://www.curseforge.com/wow/addons/meio-autorank) | [Meio Meter Hover](https://www.curseforge.com/wow/addons/meterhover) | [Meio Map](https://addons.wago.io/addons/meiomap) | [Meio DPS](https://addons.wago.io/addons/meiodps) | [Meio Nameplates](https://addons.wago.io/addons/meioplates) | [Meio Hub](https://addons.wago.io/addons/meiohub) | [Meio Pets](https://addons.wago.io/addons/meiopets) | [Meio Stats](https://addons.wago.io/addons/meiostats) | [Meio Bags](https://addons.wago.io/addons/meiobags) | [Meio Fixes](https://addons.wago.io/addons/meiofixes) | [Meio Flight Times](https://addons.wago.io/addons/meioflighttimes) | [Meio Tooltips](https://addons.wago.io/addons/meiotooltipfold) | [Meio Autorun](https://addons.wago.io/addons/meioautorunturn) | [Meio Mail](https://addons.wago.io/addons/meiomail) | [Meio QoL](https://addons.wago.io/addons/meioqol) | [Meio TSM Browse](https://addons.wago.io/addons/tsmbrowse) | [Meio Shards](https://addons.wago.io/addons/meioshards) | [Meionomics](https://www.curseforge.com/wow/addons/meionomics) | [Meio Spike Check](https://addons.wago.io/addons/meiospikecheck) | [Meio BiS Extras](https://addons.wago.io/addons/meiobisextras) | [Meio Buff Thanks](https://addons.wago.io/addons/meiobuffthanks) | [Meio Flare Fixes](https://addons.wago.io/addons/meioflarefixes) | [Meio Flare Questie](https://addons.wago.io/addons/meioflarequestie) | [Meio Deaths](https://addons.wago.io/addons/meiodeaths) | [Meio Ding](https://addons.wago.io/addons/meioding) | [Meio Dungeons](https://addons.wago.io/addons/meiodungeons) | [Meio Errors](https://addons.wago.io/addons/meioerrors) | [Meio Escort](https://addons.wago.io/addons/meioescort) | [Meio Guild Race](https://addons.wago.io/addons/meioguildrace) | [Meio Quests](https://addons.wago.io/addons/meioquests) | [Meio Rares](https://addons.wago.io/addons/meiorares) | [Meio Rolls](https://addons.wago.io/addons/meiorolls)

## Licence

[MIT](LICENSE)
