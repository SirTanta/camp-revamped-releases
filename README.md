# Camp Revamped

**Pick a spot. Your mates hold it, pull, fight and rest.**

A free, unofficial add-on of TantaSuite for **XI Forever Offline v0.5.0**. Version 0.1.6, an alpha. The download is not public yet.

> **This is an alpha.** I have used an earlier test build in my own game. This version, 0.1.6, was tested outside the game only, in part on a test server.

![The Camp tab through an evening: Start, a pull, the fight, waiting for MP, the next pull, Pause](docs/media/camp-evening.gif)

*A drawing with made-up mates and monsters, not a picture from the game.*

## What it is

Camp Revamped is a tab in the TantaSuite window. You set a camp where you stand, and your squad mates hold that spot: they fight what comes to it, rest between fights, and one of them can go out and pull the next monster. You decide who pulls, what they pull and who takes part. Your own character is never moved.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: pick a spot, choose who pulls and what, and let the squad do the rest.

## What it does

- Set a camp where you stand. Your mates hold it and fight what comes to it.
- You pull, or one of your mates does. A new camp waits until you press **Start**.
- **Pull my target:** the puller fetches the monster you target, once.
- **What to pull:** tick the monsters, as many as you like, or take anything of a good level.
- **Who holds the camp:** your mates as portraits, with what each one does. Click one to leave a mate out.
- The next pull waits until everybody has enough HP and MP, and the tab says what it waits for.
- With Gambits, a gambit that is ON can place a mate in a camp fight, and Camp keeps the mate inside the camp. It worked on a test server. I have not seen it in the game yet.

Every button and window, each with a moving picture: [the wiki](https://github.com/SirTanta/camp-revamped-releases/wiki).

## What you need

- XI Forever Offline v0.5.0, both the game and the server, on Windows. The setup does not install on another version.
- TantaSuite 0.1.7. This add-on is a tab in its window and does not run without it.
- New squad mates.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **CampRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_CampRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

More: [Install](https://github.com/SirTanta/camp-revamped-releases/wiki/Install).

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

## Known limits

- Only **New** mates can hold a camp. A Classic mate keeps XI Forever's own play, and the tab says so.
- With Camp alone your healers cure in a fight only. Between fights they rest.
- Do not use the game's own `!squad camp` at the same time.
- Your ticks under What to pull belong to the camp. **Camp off**, or changing area, clears them.
- A press right after a login can come too late. Press it again.
- Not there yet: the Valor page bonus, a chosen opener spell, the tank in the middle, Utsusemi before a pull.
- A Thief whose own XI Forever rules use Sneak Attack or Trick Attack may not use them while holding a camp.
- It needs the TantaSuite it is delivered with.
- After **Camp off** a mate who stands where nobody can walk down, such as a hill, can stay behind. Walk closer, change area, or send the mate home and call again.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki (not public yet). Not every step is done for it yet.

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/camp-revamped-releases/issues) (not public yet). Say which version you have, what you did and what happened.

If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

The camp itself is the work of the XI Forever team, lifted from the Squads of XI Forever Offline v0.5.0. Thank you to them, and to Phoenix and LandSandBoat, on which their server stands.

**The source code** of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download, in the [release of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text is in [LICENSE](LICENSE), the credits are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
