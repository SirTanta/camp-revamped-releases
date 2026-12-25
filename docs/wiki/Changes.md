# Changes

[Home](Home) | [Install](Install) | [Using it](Using-it) | [Settings](Settings) | [With GambitsRevamped](With-GambitsRevamped) | [Troubleshooting](Troubleshooting) | Changes

## 0.1.9 for XI Forever v0.5.0 and v0.5.7 (not yet tried on a v0.5.7 server)

It does what 0.1.8 does. Only words inside the files are others.

Not released yet. I tested it outside the game only, in part on a test server, both on v0.5.0. With the files of v0.5.7 only offline tests were run.

### New and changed since 0.1.0, my last test build

- **Pull more than one kind of monster at once.** What to pull is a drop-down with a tick for each monster. It stays open while you tick, and the puller goes for any of them. "Anything" clears your choice. Closed, it names what you chose. *Not tried in the game yet.*
- **Your mates as portraits.** Who holds the camp shows the job picture, the name, main and support job, and what each mate does. A gold frame means the mate holds the camp. *Not tried in the game yet.*
- **Places from your gambits.** With GambitsRevamped, a gambit that is ON can place a mate in a camp fight: behind the monster, at the back, or at a song's distance. Camp keeps the mate inside the camp, and has the mate back when the monster is down, for the next pull, or when the mate strays too far. Without such a gambit nothing changes. *Tried on a test server, not in the game yet.*
- **Out of the way sooner.** A mage who ends up beside the monster looks for a way out every second at first, no longer every three. *Not tried in the game yet.*

### Fixed since 0.1.0

- In a camp fight every walk a gambit asked for was refused. *Tried on a test server.*
- A mate placed by a gambit stepped to and fro behind the monster and drew the weapon again and again. The mate now comes straight back from GambitsRevamped to Camp. *Tried on a test server.*
- A mate put the weapon away each time the game refused a walk that a gambit asked for. *Tried on a test server.*
- After such a refused walk a mage could stay beside the monster until it fell. Camp walks the mage out now. *Tested offline only.*
- The wait after refused walks went over to the next monster, so a mate reached the place of a gambit there up to 15 seconds late. *Tested offline only.*
- A mate whom a gambit had placed far from the monster, such as a Red Mage at the back, was called away after 20 seconds, walked to and fro and drew the weapon again and again. The mate is left on that spot now. *The fault and the fix were seen on a test server.*

### Removed since 0.1.0

- The plain rows of mates. The portraits took their place, without levels under them. The level stands in the Puller list.

### Everything it does, in this first release

**The camp**
- Set a camp where you stand, move it, or lift it with **Camp off**. Your New mates hold the spot, a few yalms from the middle, and fight what comes to it.
- **Start** and **Pause** for the pulls. A new camp waits for **Start**. While paused, the squad still holds the camp.
- If you stay on another floor for a few seconds, the camp moves there.
- **Camp off**, changing area, unloading Camp, `/suite safe` or logging out gives every mate back to XI Forever. Loading Camp does nothing by itself.

**Pulling**
- The puller is you or one of your mates.
- **Pull my target**: the puller fetches the monster you target, once, also while pulls are paused. If that is not possible, Camp says why.
- **What to pull**: anything of a good level, or up to 40 kinds you choose, with an order if you want one.
- **Pull range**, **pull levels**, and **Avoid links**, which counts only monsters that can link.
- The next pull waits until everybody has enough HP and MP, and the tab says what it waits for. It can also wait for you.
- The puller leaves notorious monsters alone, and monsters within 10 yalms of a player outside your party.
- A puller who gets hurt on the way out gives the pull up. A monster that does not come along, such as a worm, is left alone for two minutes.

**In a fight and after it**
- Front line mates stand close, mages, Bards and archers keep a distance. A White Mage comes closer when a cure needs it.
- A Thief takes the place for Sneak Attack or Trick Attack where your server asks for it. Camp only places the Thief.
- A mate who cannot reach a monster gives up on it after 20 seconds. One who cannot get to the camp is let go, and taken back when near again.
- **Rest at camp**: mates sit down between fights when they are low, and get up to cast, to walk and to fight.
- If something goes wrong with one mate, only that mate goes back to XI Forever. The camp goes on with the others.

**The tab**
- A portrait for each mate, with what each one does. Click one to leave a mate out.
- One line says how the camp stands and why the next pull waits. Every press is answered on the page.
- A press that comes too late, or after you changed area, is not carried out, and you are told. **Camp off** goes before all that waits.
- Settings with **Back** and **Refresh** behind the three dots. Your settings, your puller and your choice of mates are kept.
- It follows the theme and letter size of TantaSuite, and can stand in a window of its own.
- Your own character is never moved, never made to fight and never given a target.

The camp itself was tried on a test server with five mates, in earlier versions. I have used an earlier test build in my own game.

### Known limits

- A puller can still run to a monster on a ledge that nobody can climb to, and then gives up. XI Forever's own camps skip such a monster on v0.5.7.
- Those of 0.1.0 below still count.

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
