# Settings

[Home](Home) | [Install](Install) | [Using it](Using-it) | Settings | [With GambitsRevamped](With-GambitsRevamped) | [Troubleshooting](Troubleshooting) | [Changes](Changes)

Press the three dots on the **Camp** tab. The page is called **Camp settings**. **Back** returns to the camp. The icon beside it (**Refresh**) sends your settings to the server again.

Settings are saved for each character and apply to the camp you have and to later ones.

![The Camp settings page from top to bottom](../media/camp-settings.gif)

## The next pull waits for

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Ready HP** | No wait, 30%, 40%, 50%, 60%, 70%, 80%, 90% | 60% | HP everyone needs before the next pull. You hold a pull with it only while you are not resting. |
| **Healer MP** | As the others, 20%, 30%, 40%, 50%, 60%, 80% | As the others | MP a White Mage needs before the next pull. **As the others** uses **Others MP** for a White Mage mate. |
| **Others MP** | No wait, 10%, 20%, 30%, 40%, 50%, 60%, 70%, 80% | 30% | MP the other mates need before the next pull. Somebody without MP is never short of it. |
| **Next pull at** | Off, 25%, 40%, 50%, 60%, 75% | Off | Lets the puller fetch the next monster when the one being fought is down to this much HP. It happens only with one monster on the party, not on the puller, and everyone ready. Tooltip: "Enemy HP at which the puller fetches the next monster". |
| **Wait for me** | On or off (a tick box) | Off | On: the puller also waits while you rest, or while your HP is under **Ready HP** or your MP under **Others MP**. Off: it keeps pulling while you rest. |

## What the puller goes for

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Pull range** | 30, 45, 60, 90, 120, 200 yalms | 60 yalms | How far from the camp the puller looks. |
| **Pull levels from** | 15 below, 10 below, 8 below, 6 below, 4 below, 2 below, Same level, 2 above, 4 above, 6 above, 8 above, 10 above | 6 below | The lowest monster level the puller takes. Only choices not above **Pull levels up to** are offered. |
| **Pull levels up to** | The same list | 2 above | The highest monster level the puller takes. Only choices not below **Pull levels from** are offered. |
| **Counted from** | Lowest in the party, You | Lowest in the party | Which level the two above count from: the lowest of you and your mates who are up, or your own. With **You**, a lower mate may meet monsters that are too strong. |
| **Opener** | Auto, Ranged, Spell, Provoke | Auto | How the puller opens on the monster. See below. |
| **Avoid links** | Off, 8, 12, 16, 20, 25 yalms | Off | A distance: the puller never picks a monster with another that could link within that distance. Pulls can come slower. Off: it prefers a monster standing alone, but takes others when nothing else is close. Tooltip: "Never pull a monster with another one this close to it. Pulls can come slower". |
| **Priority** | On or off (a tick box) | Off | On: a monster higher on your list counts as a few yalms closer (8 per place, at most 24). A much closer monster still wins. Off: the nearest one on the list. Tooltip: "On: a picked monster higher on the list counts as a few yalms closer". |
| **Place of** (monster name) | 1 up to the number of monsters on your list | The order you picked them | Shown with **Priority** on and two or more monsters on the list. Sets the order. This belongs to the camp, not to your saved settings. |

With **Priority** on and fewer than two monsters picked, the page says: "Pick two or more monsters under What to pull to give them an order."

The pull levels do not apply to monsters you picked. See [Using it](Using-it#what-to-pull).

### Opener

- **Auto:** a pull spell or song if the mate has one ready, else a shot with a ranged weapon.
- **Ranged:** a shot, else a pull spell.
- **Spell:** a pull spell, else a shot.
- **Provoke:** Provoke, if the mate can use it, else as **Auto**.

If nothing works, the puller walks in and attacks. The same happens while another add-on controls the mate's actions.

## At camp

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Fight radius** | 5, 10, 15, 20 yalms | 20 yalms | How far from the camp your mates fight. A monster on somebody who left that circle is still fought for some way. A small radius keeps the fight on the spot. |
| **Rest at camp** | On or off (a tick box) | On | Mates sit and rest between fights. |

## What else is saved

Your **Puller** and who you left out are saved too. Saved settings are kept in `Ashita\config\addons\TantaSuite`, in the folder of your character.
