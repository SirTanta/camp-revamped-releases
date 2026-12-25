# Troubleshooting

[Home](Home) | [Install](Install) | [Using it](Using-it) | [Settings](Settings) | [With GambitsRevamped](With-GambitsRevamped) | Troubleshooting | [Changes](Changes)

If something is wrong, press **Camp off**, or type `/suite safe`. Both are built to give your mates back to XI Forever.

Words like "Aldo", "Mandragora" or numbers below stand for whatever your game shows.

## The tab does not work

| Message | What to do |
|---|---|
| "Asking the server..." | Wait up to ten seconds. |
| "No answer from the server." / "Camp needs its server part. After installing it, restart the game server." | Restart the game server, then press **Refresh**. If it stays, install again. |
| "Its server part is missing. Install it again, then start the game again." | Do that. |
| "It did not start. What went wrong is written in errors.log." | Look in `Ashita\config\addons\TantaSuite\errors.log`. Install again. |
| "Something went wrong in Camp. The details are in errors.log." | Press **OK** or **Try again**. The details are in the same file. |
| "Only the window part of this add-on is installed." | Install again with the setup. |
| "The server says: ..." | The server's reason follows. |
| "... needs contract ... of TantaSuite and this one has ... Update the older of the two." | Get the newest TantaSuite and Camp and install both. |
| "This window and the game server are from different versions of TantaSuite. Install TantaSuite again, then start the game again." | Do that. |
| "The game server does not answer. Start the game again. If that does not help, install TantaSuite again." | Do that. |
| "Log in with a character first." / "Connecting..." | Log in and wait a moment. |
| "Mates cannot be taken right now: ..." | The reason follows. |
| "Safe mode is on." | Press **Load my list** on **+ Add-ons**. If the game or server stopped while add-ons were starting, safe mode turns on by itself. |
| "Your saved Camp settings could not be read: these are the defaults. The old file is kept." | Set your settings again. |

## After you press a button

| Message | What to do |
|---|---|
| "No answer from the server. Try again." | Press again. |
| "That came too late and was not done. Press again." | Press again. Right after a log in, with other add-ons loaded, this can happen more than once: wait a little and press again. |
| "The next press came too late. Press it again." | Press the second button again. |
| "You changed area, so nothing was done. Press again." | Press again. |
| "There is no camp any more. Set one first." | Press **Set camp here**. |
| "Set a camp first, then order the pull." / "Set a camp first, then pick what to pull." | Press **Set camp here**. |
| "Where you stand cannot be read right now. Try again." | Try again. |
| "Something went wrong in Camp (the server log says what)." | Look in the server log for lines with `[camp]`. |
| "Your list is full: 40 kinds. Take one off first." | Open **What to pull** and untick one. |

Good news messages: "Camp set here. Your squad holds this spot and fights whatever comes within 20 yalms of it." (followed by "You pull: bring monsters here, or pick a mate as Puller." or "Nothing is pulled until you press Start."), "Camp moved here. Same puller and settings." (or with "(still paused)"), "Pulling starts.", "Pulls paused (the squad still holds camp)." and "Aldo pulls Mandragora by your order and brings it to camp." If a mate is low, that last one adds it, for example ", though Mina is at 40% MP".

## Pull my target

| Message | What to do |
|---|---|
| "You are the puller, so there is nobody to send: choose a mate as Puller first." | Choose a mate as **Puller**. |
| "Target a monster first, then order the pull." | Target a monster. |
| "Mandragora is dead: there is nothing to pull." | Target another one. |
| "A pull is under way: order the next one when it is back (one pull at a time)." | Wait. |
| "Aldo is knocked out and cannot pull." | Raise Aldo, or choose another puller. |
| "Aldo cannot be sent: ..." | The reason follows, see [the puller's reasons](#why-the-puller-cannot-go). |
| "Mandragora is far past the Pull range of 60 yalms." / "Mandragora is 70 yalms from camp, past the Pull range of 60 yalms." | Raise **Pull range**, move the camp, or pick a nearer monster. |
| "Mandragora is fighting your party already." / "Mandragora is fought by someone else: it cannot be pulled." | Pick another monster. |
| "There is no way on foot to Mandragora from camp: it cannot be pulled." | Move the camp or pick another. |
| "The ordered pull was dropped: Mandragora is gone or taken." | Target another one. |
| "The ordered pull was dropped: the puller did not go." | Try again. |
| "The ordered pull was dropped: you chose another puller." | Press **Pull my target** again. |
| "The ordered pull was given up." | The puller did not bring it. Try again. |

## Why the next pull waits

These show under the buttons.

| Message | What to do |
|---|---|
| "Waiting for you: knocked out" | Get raised or go home. |
| "Waiting for you: HP 40% (needs 60%, Ready HP)" | Heal, rest, or lower **Ready HP**. |
| "Waiting for you: HP ..., MP ... (Wait for me is on: needs ... HP, ... MP, not resting)" | Get up when full, or turn **Wait for me** off. |
| "Waiting for Mina: MP 20%, needs 50% (Healer MP)" | Wait, or lower **Healer MP**. |
| "Waiting for you (healer): MP 20%, needs 50% (Healer MP)" | You are a White Mage and low on MP. Rest, or lower **Healer MP**. |
| "Waiting for Mina: MP 22%, needs 30% (Others MP)" (also with HP) | Wait, or lower the setting named. If it ends with "Rest at camp is off", turn **Rest at camp** on. |
| "Waiting for Mina: fallen. Raise her, or dismiss and call her" | Do that. |
| "Waiting for Aldo to pull: ..." | See [the puller's reasons](#why-the-puller-cannot-go). |
| "Not pulling: you are still engaged" / "Not pulling: Aldo is still engaged" | Finish the fight or disengage. |
| "Not pulling: Mandragora is still on the party at camp" | Defeat it. |
| "Next pull at 50%: ..." | Shows what **Next pull at** is waiting for. |
| "Waiting for pops: nothing to pull within 60 yalms (looking for level 10-18; Pull levels changes that)" | Wait, widen the pull levels, raise **Pull range** or move the camp. |
| "Waiting for pops: no Mandragora up to level 40 within 60 yalms" | Wait, or change your list. |

A pops message that ends with, for example, "(2 skipped: another monster within 12 yalms, Avoid links)" means **Avoid links** is leaving monsters out.

### Why the puller cannot go

| Reason | Meaning |
|---|---|
| "On the way" | Not here or not ready yet. |
| "Fallen" | Knocked out. |
| "Cannot get to the camp" | Gave up walking to the camp. |
| "Squads is moving her" (or the name of another add-on) | Something else is moving the mate. |
| "switched off under Who holds the camp" | Click the mate's portrait to take the mate in, or choose another puller. |
| "not out" | Call the mate, or choose another puller. |

## Chat lines

| Line | Meaning |
|---|---|
| "Camp lifted. Your squad follows you again." | The camp is off. |
| "Camp lifted: you left the area. Your squad follows you again." | Set a new camp where you are. |
| "Camp lifted: something went wrong in Camp (the server log says what). Your squad follows you again." | Look in the server log for `[camp]`. |
| "Mina does not hold the camp: something went wrong with this mate (the server log says what)." | Only that mate went back to XI Forever, and the camp goes on. The mate is tried again a little later. If it keeps happening, look at the server log. |
| "Camp lifted: the server read its files again. Your squad follows you again." | Set the camp again. |
| "Camp moved to the floor you are on. The monsters around you are the ones it pulls now." | Nothing to do. |
| "Aldo cannot get to the camp and follows you again." | Aldo is taken back once near the camp. |
| "Aldo does not hold the camp: ..." | The reason follows. |

The puller also reports in your chat, with its name in front: "pulling Mandragora", "getting one", "brb with a Mandragora", "pull incoming soon", "too hurt, dropping it - help", "too hurt, help!", "cant get to it, trying another one", "cant get to it, coming back", "too far round, coming back", "it does not come, trying another one", "camp is under attack, coming back to help" and "stuck, fighting it here".

## Other things

- **Nothing is pulled.** A new camp is paused. Press **Start**. With **You** as puller, you bring the monsters.
- **Healers do not cure between fights.** With Camp alone this is expected. They rest instead.
- **A Classic mate does not stay.** Only New mates can hold a camp. On v0.5.7 every mate is a New one.
- **The puller runs to a monster high up and comes back without it.** Nobody can climb there. Choose other monsters under **What to pull**, or move the camp.
- **Mates act strangely with a camp.** Do not use the game's own `!squad camp` at the same time.
- **The setup says "Close the game first" or "Close the game server first".** Close what it names. Nothing was changed.
- **The setup says this XI Forever is another version.** This Camp is for v0.5.0 and v0.5.7 (not yet tried on a v0.5.7 server). It does not install on v0.5.8.

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/camp-revamped-releases/issues) (not public yet). Say which version you have, what you did and what happened.

If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

See also [Using it](Using-it) and [Settings](Settings).
