# Changes

[Home](Home) | [Install](Install) | [Using it](Using-it) | [Settings](Settings) | [With Gambits](With-Gambits) | [Troubleshooting](Troubleshooting) | Changes

## 0.1.4 for XI Forever v0.5.0

Not released yet. I tested it outside the game only.

- What to pull is a drop-down with a tick for each monster. Tick as many as you like, it stays open; the puller goes for any of them. "Anything" clears your choice. Closed, it says what you chose.
- Who holds the camp shows your mates as portraits, as in Gambits: the job picture, the name, main and support job, and what each one does. A gold frame means that mate holds the camp. Click a portrait to switch.
- With Gambits, a gambit that is ON can place a mate in a camp fight. Camp keeps the mate inside the camp and has the mate back when the monster is down. See [With Gambits](With-Gambits). Without such a gambit nothing changes.
- A mage who ends up beside the monster looks for a way out sooner.

## 0.1.0 for XI Forever v0.5.0

Not released. My first test build. I have used it in my own game. Before that it was tested with a stand-in for the game and for the monsters, and in part on XI Forever's real v0.5.0 server with no game window. The names it uses in the game were also looked up in v0.5.1, v0.5.2 and v0.5.3; nothing was run on those.

### What is in it

- A **Camp** tab: pick a spot, choose who pulls, and your New mates hold the spot, fight what comes to it and rest between pulls.
- **Set camp here**, **Move camp here**, **Camp off**, **Start** and **Pause**.
- **Pull my target**: the puller fetches the monster you target, once.
- **What to pull**: anything, or the monsters you pick, with an order if you want one. At most 40 kinds.
- One row for each mate, with what each one does. Settings are behind the three dots.
- At camp a Thief takes the place for Sneak Attack or Trick Attack when your server asks for it, and a White Mage comes in to cure.
- The next pull waits until everybody has enough HP and MP, and the tab says what it waits for.
- Install, update, undo and removal with the TantaSuite setup.
- TantaSuite's own look, so the tab follows your theme.

### Fixed during the build

- A mate whom Camp had stopped in a fight follows you again when the camp ends. This was seen on a real v0.5.0 server.
- A monster that does not come to the camp, such as a worm, is left alone for two minutes, so pulls go on. Also seen there.
- A mate who cannot reach a monster gives up on it after 20 seconds. One who was sent home or changed area gets a fresh try.
- A mate who rests gets up to cast and is not sat down again at once. A refused order no longer keeps a mate from resting, and a drink is not cut short.
- If a mate cannot be given back at once, Camp asks again every second.
- If something goes wrong with one mate, only that mate goes back to XI Forever. The camp goes on with the others.
- An order that is held up, or arrives after you changed area, is not carried out, and you are told.
- A button pressed while another is still being asked waits its turn for up to ten seconds. **Camp off** goes first.
- A press right after a log in is no longer refused at once while other add-ons still have much to send.
- A monster you picked stays on the list when none is near, so you can take it off.
- An ordered pull that cannot be finished is said in the chat.
- The puller keeps songs and cures for after the pull. **Avoid links** counts only monsters that can link. The pull also waits for Classic mates.
- Your picks and your puller are kept as before, and older settings still load.

### Known limits

- Only New mates can hold a camp.
- With Camp alone, healers cure in a fight only. Between fights they rest.
- Not there yet: the Valor page bonus, a chosen opener spell, the tank in the middle, Utsusemi before a pull.
- A Thief whose own XI Forever rules use Sneak Attack or Trick Attack may not use them while holding a camp.
- Do not use the game's own `!squad camp` at the same time.
- Right after a log in, with other add-ons loaded, a press can still come too late. Press it again. A change in TantaSuite's core is planned for that.

The camp is XI Forever's own, with the same words and defaults. Thank you to their team. Licence: GPL-3.0.
