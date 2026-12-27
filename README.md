# Kaan's Bot Port

**A native C# bot for offline Diablo II: Resurrected on Linux, playing the Reimagined mod.**

[State](#state) · [Release](#release) · [Patch notes](PATCHNOTES.md) · [What it does](#what-it-does) · [In game](#in-game) · [Mods](#mods) · [Compatibility](#compatibility) · [Credits](#credits)

**Community:** [Discord server](https://discord.gg/D8GwDK7H9R) for questions, ideas, bug reports and patch notes

One .NET program reads the offline game's state, decides in C# and plays through clicks and keystrokes inside a dedicated
Gamescope window. It needs no script engine and no scripts folder.

![Level 97 in Hell: the army of skeletons, mages, revived monsters and golems fights on the Arreat Plateau, with quest times on the left and stats, skills and plan on the right](images/arreat-plateau.jpg)

> **Development build · offline single player only.** This page holds the description and the screenshots. The source code and
> the mod package are not public at the moment.

## State

As of 27 December 2026 (bot update 124). What each update changed is in the
[patch notes](PATCHNOTES.md).

- A summoner Necromancer started at level 1 with it and has finished Normal, Nightmare and Hell. Baal died in Hell on
  25 December 2026 at 21:55, with her at level 97. She died a few times on the way.
- A Warlock started at level 1 on 25 December 2026 at 22:11 and has finished all three difficulties too: Normal at 04:51 the
  next morning, Nightmare at 13:58, and Baal in Hell at 23:19 on 26 December 2026, at level 96.
- The first Sorceress started at level 1 on 26 December 2026 at 23:51, finished Normal at 06:23 the next morning without a single death, finished Nightmare at 16:09 on 27 December and reached level 82 in the Den of Evil on Hell.
- The Necromancer plays the Iron Golem build with a large army of skeletons, mages and revived monsters. The Warlock fights with Miasma Chains
  and Abyss, and with the demons his items let him summon.
- The first Sorceress started with Charged Bolt and Nova, used Blizzard and Meteor from level 26, then switched to Frozen Orb and Meteor at level 75.
- A new Sorceress, NovaES, started on Normal on 27 December 2026. She is following the Nova and Frozen Orb leveling path, with Energy Shield as the endgame goal.
- The shield Barbarian is in preview. His opening attack is Bash, followed by Howl and later War Cry.
- The rewrite is not finished. Doorways and gaps a character could shoot through are not always recognised; work on that goes on.

## Release

**A public release is coming.** There is nothing to download yet.

The control center has to be built first: the user interface from which players will run the bot. It is not available at the
moment. There is no release date yet. News about it will be posted here and on the
[Discord server](https://discord.gg/D8GwDK7H9R).

## What it does

| Situation | Response |
| --- | --- |
| Gear, charms, runes or gems lie in the shared stash | Every character uses them. Runewords, runes, gems and jewels are kept there. Uniques and set items are sold only when a better copy of the same one is owned. |
| Gold is plenty | She buys Experience and Magic Find potions and always keeps 1 million gold in reserve. |
| Parts for the Horadric Cube are there | Fills sockets, enchants, upgrades and makes gear when the result is worth its parts. Runes from Pul up and the mod's tokens are never used. |
| The mod's Gem Bag and Keychain are of use | It buys a Gem Bag when gold is plenty and puts in the gems a recipe worth its parts needs. Keys go into the Keychain, not seen in game yet. |
| A find does not fit, but enough cells lie free apart | The bag is packed closer on the spot, while no enemy is near. |
| A unique charm may be carried only once in its group | It carries the better one and leaves the other. Not seen in game yet. |
| Her gear gives a helpful skill of another class | It is cast beside the build's own, once no enemy is near. Not seen in game yet. |
| Enemies close in on her in a fight | She steps back while her summons hold them: on foot, as a teleport would call the army off its fight. |
| Her army fights | She stays behind it, picks up finds that lie near and free, and raises what is missing. |
| Many skeletons are missing | One cast raises all of them, and those that stand stay. Works in town and in the field; single ones are still raised one by one in a fight. |
| Most of the army falls in the middle of a fight | She falls back on foot, raises it again and returns. Seldom seen in game yet. |
| A new game starts | The revived monsters of the last one are called back in town, the strongest first. |
| The Iron Golem is missing | She makes him from a tower shield, pavise or aegis, found or bought. Those with bonuses that help him are kept in reserve. |
| Enemies are immune to her attacks | She stays with her army and supports it. Being tuned. |
| Summons walk round corners | They use the game's own A* path search. They can still get stuck behind walls; work on that goes on. |
| A monster casts a nova where it dies | She keeps her distance from it. Being tuned. |
| Fire or poison lies on the ground | She steps just out of it, walks round it and does not go back in while it lasts. Flames left by a meteor count too. Still being tuned. |
| The shared stash is in disorder | Each kind of item goes to its own page, in one visit to town. What its own full page has no room for lies on another one. |
| The stash is full | She sells the plain, magic and rare junk in it. Uniques, sets, runewords, runes, gems, jewels and shields are left out of that. |
| Loose runes lie beside a full stack | Nine of a kind are combined into one three steps higher. |
| The bag is full and a better find lies there | She drops what was only going to be sold. |
| A find lies far off | Ordinary finds are left. She turns back only for uniques, set items, runes, gems and the like. |
| A new version of the bot is ready | It takes over in town while the game keeps running. |
| Quests are timed | The overlay is a speedrun clock in the manner of LiveSplit: one clock over the whole run, splits for the game's 27 quests, best possible time and the lead over the best run. |
| The player wants to see how far she is | The overlay shows the plan, the pace, and how long level 99 will take at that pace. |
| The player wants her in town | Commands send her to town, let her wait there, or have her clear out the stash. |
| Her gear gives Teleport | She uses it on the way. |
| She hangs somewhere | Press **Insert** in the game's window: she drops what she is at and tries again. The third press in a row starts a new game. Not seen in game yet. |
| The player wants runs to Baal | She does as many as asked for, then goes back to where she played. Being tested. |
| No quest of Hell is left that can be done | She farms gear, a new game for each trip, where the drops are expected to better it most in the time. Not seen in game yet. |
| A shaman stands behind his Fallen | He is killed first, or he raises them again. |
| A Diablo seal stays shut | The place is cleared and the seal clicked again, twice at most. Not seen in game yet. |
| Diablo shuts her in a Bone Prison | She breaks a piece of it, with a corpse's blast when one lies near, and runs out through the gap. Not seen in game yet. |
| The Warlock meets a pack | He throws up to ten Miasma Chains in a row, each at another spot, at the enemies in the back or the ground behind them. |
| Every enemy near the Warlock has chains on it | At most two chains go over the same enemy, and those without one come first. New in update 68, still being measured. |
| A pack comes through a doorway | The Warlock lays chains through it and to both sides. New in update 66, still being corrected. |
| His chains lie between the enemies and the Warlock | He takes a few steps back on foot, so that they have to walk over them. |
| The front row stops his chains | With plenty of life and mana he hops into the pack, lays chains far behind it and hops back out. |
| Several enemies stand together | Abyss goes where the most of them stand. New in update 61, still being measured. |
| The Warlock's items grant demons | He keeps as many as the game allows and calls them again when one falls. |
| The Warlock's mana runs low | He falls back, refills his belt from the bag, or goes to town in time. Under half mana he travels on foot. |
| Enemies he can reach are in the picture | The Warlock fights first and picks up later. |
| Several characters use the shared stash | The bots write down who put what in there. Nobody sells or uses up another one's gear. |
| The player wants the stash emptied | A one-time order sells all stored gear below the character's level. |
| A cinematic plays | It is skipped. |
| Someone gives a quest speech | It is skipped. If the quest does not move on, it is heard in full the next time. |
| Life falls faster than the potions heal | The game is left through Save and Exit, and the bot tries again. |

Seen in game on 24 December 2026: rubies set into two pieces of armor, and unique boots, rings and a pair of enchanted gloves
made in the cube for the mercenary.

## In game

[![The Warlock in the Flayer Jungle in Nightmare: his Miasma Chains run through a pack of Flayers](images/warlock-chains.jpg)](images/warlock-chains.jpg)

*The Warlock at level 65 in Nightmare: his Miasma Chains run through a pack of Flayers.*

| In Hell, against the Summoner | In Lut Gholein, with the army | Fighting Devourers in the Canyon of the Magi | At the stash, crafting in the cube |
| --- | --- | --- | --- |
| [![Level 95 in Hell: the army fights the Summoner in the Arcane Sanctuary](images/summoner.jpg)](images/summoner.jpg) | [![The Necromancer and the summoned army in Lut Gholein](images/lut-gholein.jpg)](images/lut-gholein.jpg) | [![A Devourer dies between the summons in the Canyon of the Magi](images/canyon-of-the-magi.jpg)](images/canyon-of-the-magi.jpg) | [![The stash and the thirteen by ten inventory with the Horadric Cube](images/stash.jpg)](images/stash.jpg) |

## Mods

The bot plays one combined package, **`ReimaginedKaan5x`**. It is built from these mods:

| Mod | Version | What it brings |
| --- | --- | --- |
| [D2R Reimagined](https://www.nexusmods.com/diablo2resurrected/mods/503) | 3.1.0 | The base: skills, items, cube recipes, mercenary gear and a larger stash and backpack. |
| [Increase Monster Density](https://www.nexusmods.com/diablo2resurrected/mods/184) | 1.1 | More monsters. Played with 2×. The 5 in the package's name is from its first build. |
| [Perfect Drops](https://www.nexusmods.com/diablo2resurrected/mods/182) | 1.11 | Items drop with their best rolls. |
| [Summon Skeleton Warrior and Mages without a Corpse in Town](https://www.nexusmods.com/diablo2resurrected/mods/1152) | 1.0.25 | Skeletons and mages are raised without a corpse. Adapted to Reimagined. |

Changed on top of them:

- The backpack holds 16 × 16 cells instead of 10 × 8, and each stash page 16 × 16 instead of 16 × 13.
- The number of skeleton warriors grows with the skill's level.
- Skeletal mages have no fixed upper limit any more.
- One cast can raise the whole rank of skeletons or mages that is missing.
- The magic find, experience and sunder potions last 2 hours instead of 2 minutes.
- Carrying many charms has no penalty.
- The Iron Golem may block, with a base chance of 30 %. Still being tested.


## Compatibility

| | Works with | Notes |
| --- | --- | --- |
| Game | Diablo II: Resurrected 3.4.95041 from Steam, offline | Other versions are untested. A game update can stop the bot. |
| Mod | `ReimaginedKaan5x`, made from Reimagined 3.1.0 | The bot checks the mod's tables at the start and refuses any other mod, plain Reimagined included. |
| Without mods | Early testing | So far one Necromancer has been played from level 1 through the Den of Evil; nothing beyond that has been tried. |
| Monster density | Any whole multiple of Reimagined's own | 2× is played. |
| Class | Necromancer, Warlock, Sorceress, Barbarian (preview) | The Necromancer and the Warlock have played through all three difficulties. The Sorceress has reached Hell. |
| System | Linux with Proton and Gamescope | Played with Proton-CachyOS 11.0 and Gamescope 3.17.0. The bot does not run on Windows. |
| Screen | 3840 × 2160 at 60 Hz | Other sizes are untested. |
| Online play | No | Offline single player only. |

Combining other mods with the package is untested. Installing the listed mods one over the other does not give the same
package: they replace each other's tables. All packages made from Reimagined 3.1.0 share the save folder `ReimaginedThree`,
so back it up first.

## Credits

Based on [ffMathy/d2dotnet](https://github.com/ffMathy/d2dotnet) (MIT license). The predecessor ran the scripts of
[blizzhackers/kolbot-SoloPlay](https://github.com/blizzhackers/kolbot-SoloPlay) (GNU GPL version 3).

Diablo II: Resurrected and the in-game artwork shown in the screenshots belong to their respective rights holders. This is an
independent fan project.
