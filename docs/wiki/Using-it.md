# Using it

[Home](Home) | [Install](Install) | Using it | [Settings](Settings) | [With GambitsRevamped](With-GambitsRevamped) | [Troubleshooting](Troubleshooting) | [Changes](Changes)

The moving pictures are drawings by the add-on's own code, made outside the game. Names and monsters in them are made up.

## A first camp: one fight

You need two or more squad mates beside you. One of them has to be a fighter, such as a Warrior or a Paladin. Stand in a field with easy monsters, a little away from other players.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **Camp**. No such tab? Open **+ Add-ons** and press **Load** beside CampRevamped.
   *You see your mates as portraits, with **Will hold** under each one.*
2. Stand where the fight should be and press **Set camp here**.
   *A line says "Camp set here." Your mates walk to the spot. Under the portraits stands **Walking**, then **Holding**.*
3. Open **Puller** and choose your fighter.
   *New buttons appear. The line under them says **Paused**: nothing is pulled yet.*
4. Press **Start**.
   *The line says **Pulling**: your fighter goes out and brings a monster. Then it says **Fighting**, and everybody fights at the camp. After the fight the next pull waits until everybody has enough HP and MP.*
5. Press **Camp off**.
   *A line says "Camp lifted. Your squad follows you again."*

That was it. You can fight along, or just stand there: Camp never moves your own character.

![A first camp: set it, choose a puller, Start, one fight, Camp off](../media/camp-first-time.gif)

*A drawing with made-up mates, not a picture from the game.*

**Nobody goes out?** The line under the buttons says what the pull waits for. If there is nothing of a good level near you, move on and press **Move camp here**.

**To stop it:** press **Pause** for no more pulls, or **Camp off** to end the camp. In a hurry, type `/suite safe`.

More about this window follows below.

![Set camp here: the mates walk to the spot and hold it](../media/camp-set.gif)

## The top of the page

The title is **Camp**. The three dots at its right (tooltip **Settings**) open [the Camp settings](Settings). The settings icon in the top strip of the TantaSuite window is a different thing: it is for theme, size and motion.

## Buttons

Which buttons you see depends on the camp.

| Button | When you see it | What it does |
|---|---|---|
| **Set camp here** | No camp | Sets the camp where you stand. It takes every New mate who is out and not left out. The note beside it says: "Takes every New mate below who is not left out." |
| **Start** | A mate pulls and pulls are paused | The puller starts pulling. A new camp is paused until you press this. |
| **Pause** | A mate pulls and pulls are not paused | No new pull starts. The squad still holds the camp. A puller still on the way out comes back; one already bringing a monster finishes the trip. |
| **Pull my target** | A camp, and a mate is the puller | The puller fetches the monster you have targeted, once. It also works while pulls are paused. The tooltip says: "Your puller fetches the monster you have targeted, once". |
| **Move camp here** | A camp | Moves the camp to where you stand. Puller, settings, your monster list and pause stay as they are. |
| **Camp off** | A camp | Ends the camp. Your mates follow you again. |

**Pull my target** does not wait for HP or MP, and it ignores the pull levels, your monster list and **Avoid links**. The monster has to be alive, nobody else's, within the **Pull range** and reachable on foot.

After a press the page first says what it is doing: "Setting camp...", "Starting the pulls...", "Pausing the pulls...", "Sending your puller...", "Moving camp..." or "Lifting camp...". Then it says what came of it. See [Troubleshooting](Troubleshooting).

### An evening at camp

![Start, a pull, the fight, waiting for MP, the next pull, Pause](../media/camp-evening.gif)

### Pull my target

![A press on Pull my target sends the puller for one monster while pulls are paused](../media/camp-pull.gif)

### Move camp here and Camp off

![The camp moves to the player, then Camp off sends the mates back](../media/camp-move-and-off.gif)

## Puller

![The Puller list with You and five mates; then a mate is the puller and Start appears](../media/camp-puller.gif)

**Puller** is a list: **You**, or one of the New mates who is not left out, shown as name, job and level. **A mate who is not here** means your saved puller is not in the list right now.

With **You** as puller there is no **Start**, **Pause** or **Pull my target**, and no **What to pull**. You bring the monsters to the camp.

## What to pull

You see this with a camp set and a mate as puller.

![The drop-down What to pull: two monsters are ticked, then Anything clears them](../media/camp-what-to-pull.gif)

A drop-down says what the puller goes for: "Anything of a good level", or the names of the monsters you chose.

Open it to see the monsters around the camp. It stays open, so you can tick as many as you like:

- Tick a monster to add it, untick it to take it off. At the right you see its levels and how many are up: "level 10 to 12, 3 up", "none up" or "none near the camp".
- **Anything** clears your choice. The puller then takes any monster inside your pull levels.
- With more than eight monsters there is a **Search** box.
- Click anywhere else to close it.

The puller takes any of the monsters you chose, the nearest good one first.

- With monsters on your list the pull levels do not apply. The puller takes those monsters, up to 25 levels above the level your pull levels are counted from.
- You can pick at most 40 kinds.
- The puller does not pick notorious monsters.
- The list belongs to the camp. **Camp off** empties it.
- To give your list an order, turn on **Priority** in [Settings](Settings).

## Who holds the camp

![Portraits of five mates; a click leaves one out, another takes the mate back in](../media/camp-portraits.gif)

Each mate who is out has a portrait: the job picture, the name, main and support job, and what the mate does now. A gold frame means the mate holds the camp, or will when you set one. Click a portrait to leave a New mate out, or to take the mate in again. The choice is saved. If you leave out your puller, **Puller** goes back to **You**.

The tooltip says the same in full. With more mates than fit, the two triangles turn the page.

With no mate out the page says: "No mate is out. Call your squad in the Squads tab."

| Words under the portrait | Meaning |
|---|---|
| **Will hold** | No camp yet. This mate is taken when you set one. |
| **Left out** | You left this mate out. |
| **Classic** | A Classic mate. It cannot hold a camp. Tooltip: "Only New mates can hold a camp". |
| **On the way** | Not ready or not here yet. |
| **Holding** | Standing at the camp, ready. |
| **Puller** | Your puller, at the camp and ready. |
| **Walking** | On the way to its own place at the camp. |
| **Fights** | Fighting the camp's monster. |
| **Rests** | Sitting to get HP and MP back. |
| **Pulls** | Out fetching a monster. |
| **Fallen** | Knocked out. |
| **Stuck** | Gave up walking there. The mate follows you again, and is taken back once near the camp. |
| **Squads is moving her** (or another add-on's name) | Something else is moving this mate right now. |

If a mate cannot be taken for another reason, the tooltip shows that reason in full.

## The line under the buttons

It says how the camp stands. "N pulls" counts the pulls sent since the camp was set.

| Words | Meaning |
|---|---|
| **No camp** / "Your mates hold the spot and fight what comes to it." | No camp is set. |
| **Ready** / "You pull. 0 pulls, 3 yalms from you" | You are the puller. |
| **Ready** / "2 pulls, 3 yalms from you" | A mate pulls and nothing is holding the next pull back. |
| **Paused** / "Start: Aldo pulls. ..." | Press **Start** to begin. You also see this during a fight while pulls are paused. |
| **Pulling** / "Aldo brings one. ..." | The puller is out. ("The puller" stands there when the name is not known.) |
| **Fighting** / "2 pulls, 3 yalms from you" | The squad is fighting. |
| "Waiting for ...", "Not pulling: ...", "Next pull at ..." | Why the next pull waits. See [Troubleshooting](Troubleshooting). |

## A window of its own

The first icon at the top right of the TantaSuite window, **Pop out**, puts Camp in a window of its own. It stays open while you use another tab.

![Camp in its own small window, ready and then fighting](../media/camp-own-window.gif)

## What happens at camp

- Each mate takes a place a few yalms from the middle of the camp.
- A monster being pulled is left alone until it is near the camp. Your own monster comes first.
- Front line mates fight close to the monster. WHM, BLM, RDM, RNG, SMN, COR, SCH, GEO and BRD keep a distance. A White Mage comes closer when needed to cure the one the monster is on.
- Where your server asks for those places, a Thief steps behind the monster for Sneak Attack, or behind the one it fights for Trick Attack. Camp only places the Thief. It does not use the abilities.
- Between fights, with **Rest at camp** on, a mate sits when the next pull waits for that mate, when HP is under 80% or MP under 75%, or when you rest. A mate who sat down gets up when full (and you are up), when a fight starts, or to walk or cast.
- The puller waits a few seconds after a fight before the next pull.
- The puller prefers a monster standing alone, and leaves alone monsters within 10 yalms of a player outside your party.
- A puller who drops under 40% HP on the way out gives up that pull. If the camp is attacked, a puller with no monster yet comes back to help.
- If you stay on another floor for a few seconds, with no pull out and not fighting, the camp moves there.

## When the camp ends

**Camp off**, changing area, unloading Camp, safe mode or logging out ends the camp, and your mates go back to XI Forever. If you are knocked out, the camp stays and nothing new is pulled.
