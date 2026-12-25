# Camp Revamped 0.1.9 (alpha, pre-release)

Camp Revamped is a tab in the TantaSuite window. You set a camp where you stand, and your squad mates hold that spot: they fight what comes to it, rest between fights, and one of them can go out and pull the next monster. You decide who pulls, what they pull and who takes part. Your own character is never moved.

For XI Forever Offline **v0.5.0** and **v0.5.7** (not yet tried on a v0.5.7 server). **On v0.5.7, do not update past it yet:** this alpha does not install on v0.5.8. TO CONFIRM: the version of TantaSuite, date, file name and SHA-256.

> **This is an alpha.** I have used an earlier test build in my own game. Version 0.1.8 was tested outside the game only, in part on a test server. That was on v0.5.0. On v0.5.7 only offline tests were run. This version, 0.1.9, does the same: only words inside its files are others.

![The drop-down What to pull: two monsters are ticked, then Anything clears them](docs/media/camp-what-to-pull.gif)

*A drawing with made-up mates and monsters, not a picture from the game.*

It is one of the add-ons of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet).

## Where it comes from

The camp is **XI Forever Offline's**. Holding a spot, pulling, fighting and resting there is the work of the XI Forever Offline team. The rules of my camp are code taken from their server and changed by me, and most words, choices and defaults in the window are theirs too. In their files, the space between mates is credited to a squad update that was merged into XI Forever, and the order in which monsters are pulled to a wish of Takabe. Their server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-on.

My part is the page in the window, more ways out when a mate gets stuck, and making the camp play together with GambitsRevamped. Thank you to all of them. The XI Forever team did not make this add-on and does not support it: please bring problems with it to me, not to them.

## What works and was tested

| What | Where it was tested |
|---|---|
| Set a camp, move it, Camp off. Five mates come to the spot and hold it | On a test server |
| A mate goes out, pulls a monster, and the fight is at the camp | On a test server |
| A mage steps away from a monster that stands close | On a test server |
| A puller who falls, and Camp unloaded during a pull: the mates are free again | On a test server |
| With GambitsRevamped: mates take the places of their gambits in the fight and are back at the camp after it. Nobody runs to and fro and the weapon stays out | On a test server |
| A Red Mage on a spot far from the monster stays there and keeps casting | On a test server |
| Mates rest between fights | On a test server, with an earlier version |
| A Thief steps to the place for Sneak Attack | On a test server, with an earlier version. Together with GambitsRevamped: offline |
| What to pull with several monsters ticked, pull order, Avoid links, all settings | Offline |
| The portraits and every button of the tab | Offline |
| What happens after the game refuses a walk: a mage still gets away from the monster, and the wait does not go over to the next monster | Offline |
| Camp loaded beside all the other add-ons | Offline |

A test server here means the real game server of XI Forever with mates and monsters, but without the game's window. Offline means my own tests with a pretend game.

## Not tested, or not seen in the game

- **Nobody has played this version in the game yet.** An earlier package with Camp 0.1.0 ran in my own game, but I did not write down what I tried with Camp, so I count nothing of it as seen.
- On v0.5.7: everything Camp uses is still there, and its offline tests pass with the files of v0.5.7. Camp has not run on a v0.5.7 server and was not played there.
- The tab in the game: how the drop-down and the portraits look and feel.
- A Bard at a camp who stands where the song lines of GambitsRevamped say. Neither in the game nor on a test server.
- Long sessions. The fights on the test server were short, one or two pulls each.
- Every job, every area and crowded places.

## Known faults

- **A puller can still run to a monster on a ledge** that nobody can climb to, and then gives up. XI Forever's own camps skip such a monster on v0.5.7.
- **A mate who slept is moved late.** After waking, a walk that a gambit asks for can come about ten seconds late. Camp places the mate until then, you need not do anything.
- **A press right after you log in can get lost.** Press it again.
- **Your ticks under What to pull are gone** after Camp off or after you change area. Tick them again.
- **A Thief may not use Sneak Attack or Trick Attack at a camp** when those come from XI Forever's own rules for the mate. Use Camp off if you want them there.
- **The game's own `!squad camp` and this Camp get in each other's way.** Use only one of them.

## Still being worked on

- The late walk after sleep.
- A test with a Bard at the camp.
- The name GambitsRevamped in Camp's own notes, and "they" for a mate in the texts of the tab.
- A new page for the tab. It is built, but it needs a part TantaSuite does not have yet, so you do not see it.
- Not there yet: the Valor page bonus, a chosen opener spell, the tank in the middle, Utsusemi before a pull.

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
- A mate whom a gambit had placed far from the monster, such as a Red Mage at the back, was called away after 20 seconds, walked to and fro and drew the weapon again and again. The mate is left on that spot now. *The fault and the fix were seen on a test server.*

### Removed since 0.1.0

- The plain rows of mates. The portraits took their place, without levels under them. The level stands in the Puller list.

## Known limits

- Only **New** mates can hold a camp. On v0.5.0 a Classic mate keeps XI Forever's own play, and the tab says so. On v0.5.7 every mate is a New one.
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

If you move from v0.5.0 to v0.5.7, back up the database of your game first: my Rollback takes back only what TantaSuite changed, not the update of XI Forever. How to do it, step by step, is on the page [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install) of the TantaSuite wiki (not public yet).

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

Whose work the camp is stands at the top, under **Where it comes from**.

**The source code** of this release is in the source ZIP (file name TO CONFIRM), beside the download, in the [release of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
