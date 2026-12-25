# Camp Revamped

**Pick a spot. Your mates hold it, pull, fight and rest.** Version 0.1.9, for XI Forever Offline **v0.5.0** and **v0.5.7** (not yet tried on a v0.5.7 server). **On v0.5.7, do not update past it yet:** this alpha does not install on v0.5.8.

> **This is an alpha.** I have used an earlier test build in my own game. Version 0.1.8 was tested outside the game only, in part on a test server. That was on v0.5.0. On v0.5.7 only offline tests were run. This version, 0.1.9, does the same: only words inside its files are others.

![The Camp tab through an evening: Start, a pull, the fight, waiting for MP, the next pull, Pause](../media/camp-evening.gif)

*A drawing with made-up mates and monsters, not a picture from the game.*

## What it is

Camp Revamped is a tab in the TantaSuite window. You set a camp where you stand, and your squad mates hold that spot: they fight what comes to it, rest between fights, and one of them can go out and pull the next monster. You decide who pulls, what they pull and who takes part. Your own character is never moved.

It is one of the add-ons of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet).

## Where it comes from

The camp is **XI Forever Offline's**. Holding a spot, pulling, fighting and resting there is the work of the XI Forever Offline team. The rules of my camp are code taken from their server and changed by me, and most words, choices and defaults in the window are theirs too. In their files, the space between mates is credited to a squad update that was merged into XI Forever, and the order in which monsters are pulled to a wish of Takabe. Their server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-on.

My part is the page in the window, more ways out when a mate gets stuck, and making the camp play together with GambitsRevamped. Thank you to all of them. The XI Forever team did not make this add-on and does not support it: please bring problems with it to me, not to them.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: pick a spot, choose who pulls and what, and let the squad do the rest.

## Start here

| Page | What is in it |
|---|---|
| [Install](Install) | What you need, how to install, update and remove |
| [Using it](Using-it) | Every button, list and word of the Camp tab, step by step |
| [Settings](Settings) | Every setting, its choices and its default |
| [With GambitsRevamped](With-GambitsRevamped) | What changes when GambitsRevamped plays your mates at camp |
| [Troubleshooting](Troubleshooting) | The messages you can see and what to do |
| [Changes](Changes) | What is new in each version |

## Good to know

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

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki (not public yet). Not every step is done for it yet.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Whose work the camp is stands at the top, under **Where it comes from**.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
