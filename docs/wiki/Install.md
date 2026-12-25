# Install

[Home](Home) | Install | [Using it](Using-it) | [Settings](Settings) | [With GambitsRevamped](With-GambitsRevamped) | [Troubleshooting](Troubleshooting) | [Changes](Changes)

**The download is not public yet.** These steps are for the setup of the TantaSuite alpha (version TO CONFIRM).

## What you need

- **XI Forever Offline v0.5.0 or v0.5.7 (not yet tried on a v0.5.7 server)**, the game and the server in the same version, on Windows. The setup does not install on another version.
- **TantaSuite.** Camp is a tab in its window and does not run without it. The setup installs both.
- At least one **New** mate. Classic mates cannot hold a camp. On v0.5.7 every mate is a New one.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **CampRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_CampRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

If there is no **Camp** tab, open **+ Add-ons** in the window and press **Load** at **CampRevamped**.

Loading Camp takes no mate by itself. Nothing happens until you press **Set camp here**.

Keep the unpacked folder: the way back is in its setup.

## Update

Close the game and the launcher. Start the setup of the newer package, leave **CampRevamped** on **ON** and press **Install selected**. Your settings stay.

## Take it back

- **In the game, right now:** press **Camp off**. Or type `/suite safe`: every add-on is unloaded and your mates go back to XI Forever.
- **Only Camp:** switch **CampRevamped** to **OFF** in the setup and press **Install selected**.
- **The last change:** open **More actions** in the setup and choose **Rollback**. It puts everything back as it was before the last change of the setup.
- **Everything:** press **Back to how it was before TantaSuite** in the setup.

Your saved settings are in `Ashita\config\addons\TantaSuite`.

## Before you update XI Forever

**If you are on v0.5.7, do not update past it yet.** Update and Repair in the XI Forever launcher move the game to its newest version. That is v0.5.8 now, and this alpha does not install on it. This TantaSuite is for v0.5.0 and v0.5.7 (not yet tried on a v0.5.7 server) only. If you move from v0.5.0 to v0.5.7, back up the database of your game first: my Rollback takes back only what TantaSuite changed, not the update of XI Forever. How to do it, step by step, is on the page [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install) of the TantaSuite wiki (not public yet).
