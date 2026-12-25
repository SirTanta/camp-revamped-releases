# Camp Revamped 0.1.8 (alpha)

Camp Revamped is a tab in the TantaSuite window. You set a camp where you stand, and your squad mates hold that spot: they fight what comes to it, rest between fights, and one of them can go out and pull the next monster. You decide who pulls, what they pull and who takes part. Your own character is never moved.

For XI Forever Offline v0.5.0, in TantaSuite 0.1.7. TO CONFIRM: date, file name and SHA-256.

> **This is an alpha.** I have used an earlier test build in my own game. This version, 0.1.8, was tested outside the game only. The version before it, 0.1.7, was also tried on a test server.

![The drop-down What to pull: two monsters are ticked, then Anything clears them](docs/media/camp-what-to-pull.gif)

*A drawing with made-up mates and monsters, not a picture from the game.*

## What is new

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
- A mate whom a gambit had placed far from the monster, such as a Red Mage at the back, was called away after 20 seconds, walked to and fro and drew the weapon again and again. The mate is left on that spot now. *The fault was seen on a test server, the fix is tested offline only.*

### Removed since 0.1.0

- The plain rows of mates. The portraits took their place, without levels under them. The level stands in the Puller list.

## Known limits

- Only **New** mates can hold a camp. A Classic mate keeps XI Forever's own play, and the tab says so.
- With Camp alone your healers cure in a fight only. Between fights they rest.
- Do not use the game's own `!squad camp` at the same time.
- Your ticks under What to pull belong to the camp. **Camp off**, or changing area, clears them.
- A press right after a login can come too late. Press it again.
- Not there yet: the Valor page bonus, a chosen opener spell, the tank in the middle, Utsusemi before a pull.
- A Thief whose own XI Forever rules use Sneak Attack or Trick Attack may not use them while holding a camp.
- It needs the TantaSuite it is delivered with.

## How this release was checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki (not public yet). Not every step is done for it yet.

## Install and the way back

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **CampRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_CampRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/camp-revamped-releases/issues) (not public yet). Say which version you have, what you did and what happened.

If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

The camp itself is the work of the XI Forever team, lifted from the Squads of XI Forever Offline v0.5.0. Thank you to them, and to Phoenix and LandSandBoat, on which their server stands.

**The source code** of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download, in the [release of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
