# Camp Revamped

**Pick a spot. Your mates hold it, pull, fight and rest.**

A free, unofficial add-on of TantaSuite. Version 0.1.9, an alpha, in TantaSuite 0.1.8.

For XI Forever Offline **v0.5.0** and **v0.5.7** (TantaSuite 0.1.8 was tried there in the game only briefly).

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

**Download:** it comes in TantaSuite, all in one, on its [Releases page](https://github.com/SirTanta/tantasuite-releases/releases). There is no separate file here.

> **This is an alpha.** I have used an earlier test build (0.1.0) in my own game. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. On the test server with v0.5.0 it passed all 31 checks of a camp with five mates and all 25 checks of a camp together with GambitsRevamped. One more test, a mate on a spot far from the monster, ran with 0.1.8 and passed all 18 checks. The code of the two is the same, only words inside the files are others.

**What ran where.** XI Forever v0.5.0: on a test server, with mates and fights, without the game's window. v0.5.7: the files were compared, the offline tests ran with them, and the server was started with TantaSuite in it. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7.

![The Camp tab through an evening: Start, a pull, the fight, waiting for MP, the next pull, Pause](docs/media/camp-evening.gif)

*A drawing with made-up mates and monsters, not a picture from the game.*

## What it is

Camp Revamped is a tab in the TantaSuite window. You set a camp where you stand, and your squad mates hold that spot: they fight what comes to it, rest between fights, and one of them can go out and pull the next monster. You decide who pulls, what they pull and who takes part. Your own character is never moved.

It is one of the add-ons of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases).

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. Its page: [TantaSuite](https://github.com/SirTanta/tantasuite-releases). Help for all of it: [the wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | In the wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## Where it comes from

The camp is **XI Forever Offline's**. Holding a spot, pulling, fighting and resting there is the work of the XI Forever Offline team. The rules of my camp are code taken from their server and changed by me, and most words, choices and defaults in the window are theirs too. In their files, the space between mates is credited to a squad update that was merged into XI Forever, and the order in which monsters are pulled to a wish of Takabe. Their server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-on.

My part is the page in the window, more ways out when a mate gets stuck, and making the camp play together with GambitsRevamped. Thank you to all of them. The XI Forever team did not make this add-on and does not support it: please bring problems with it to me, not to them.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: pick a spot, choose who pulls and what, and let the squad do the rest.

## What it does

- Set a camp where you stand. Your mates hold it and fight what comes to it.
- You pull, or one of your mates does. A new camp waits until you press **Start**.
- **Pull my target:** the puller fetches the monster you target, once.
- **What to pull:** tick the monsters, as many as you like, or take anything of a good level.
- **Who holds the camp:** your mates as portraits, with what each one does. Click one to leave a mate out.
- The next pull waits until everybody has enough HP and MP, and the tab says what it waits for.
- With GambitsRevamped, a gambit that is ON can place a mate in a camp fight, and Camp keeps the mate inside the camp. It worked on a test server. I have not seen it in the game yet.

Every button and window, each with a moving picture: [the wiki](https://github.com/SirTanta/camp-revamped-releases/wiki).

## What you need

- XI Forever Offline v0.5.0 or v0.5.7 (TantaSuite 0.1.8 was tried there in the game only briefly), the game and the server in the same version, on Windows. The setup does not install on another version.
- [TantaSuite 0.1.8](https://github.com/SirTanta/tantasuite-releases/releases). This add-on is a tab in its window and does not run without it.
- New squad mates. On v0.5.7 every mate is a New one.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **CampRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_CampRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

More: [Install](https://github.com/SirTanta/camp-revamped-releases/wiki/Install).

New to it? [One fight at a camp](https://github.com/SirTanta/camp-revamped-releases/wiki/Using-it), in five steps.

**Stay on the version of XI Forever you have.** On v0.5.0 stay there, on v0.5.7 stay there: the Update button of the launcher gives v0.5.8, and this alpha does not install on it. More: [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install) in the TantaSuite wiki.

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

The setup can refuse a way back after an update of XI Forever or when a saved copy is damaged. **Remove everything** takes TantaSuite out then. More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- **Camp:** how your mates behave at a camp still has bugs. I am working on them.
- **Sneak Attack and Trick Attack:** how they work together still has bugs. I am working on them.
- Only **New** mates can hold a camp. On v0.5.0 a Classic mate keeps XI Forever's own play, and the tab says so. On v0.5.7 every mate is a New one.
- With Camp alone your healers cure in a fight only. Between fights they rest.
- Do not use the game's own `!squad camp` at the same time.
- A puller can still run to a monster on a ledge that nobody can climb to, and then gives up. XI Forever's own camps skip such a monster on v0.5.7.
- Your ticks under What to pull belong to the camp. **Camp off**, or changing area, clears them.
- A press right after a login can come too late. Press it again.
- Not there yet: the Valor page bonus, a chosen opener spell, the tank in the middle, Utsusemi before a pull.
- A Thief whose own XI Forever rules use Sneak Attack or Trick Attack may not use them while holding a camp.
- It needs the TantaSuite it is delivered with.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki. Not every step is done for it yet.

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say which version you have, what you did and what happened.

If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Whose work the camp is stands at the top, under **Where it comes from**.

**The source code** of this release is in the file `TantaSuite-0.1.8-source.zip`, beside the download, in the [release of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases). It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text is in [LICENSE](LICENSE), the credits are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
