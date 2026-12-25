# Kaan's Bot Port

**A native C# bot for offline Diablo II: Resurrected on Linux, playing the Reimagined mod.**

[State](#state) · [What it does](#what-it-does) · [In game](#in-game) · [Mods](#mods) · [Compatibility](#compatibility) · [Credits](#credits)

**Community:** [Discord server](https://discord.gg/D8GwDK7H9R) for questions, ideas, bug reports and patch notes

One .NET program reads the offline game's state, decides in C# and plays through clicks and keystrokes inside a dedicated
Gamescope window. It needs no script engine and no scripts folder.

![Level 95 in Hell: the Necromancer and the army fight the Summoner in the Arcane Sanctuary, with quest times on the left and stats, skills and plan on the right](images/summoner.jpg)

> **Development build · offline single player only.** This page holds the description and the screenshots. The source code and
> the mod package are not public at the moment.

## State

As of 25 December 2026, 16:20.

- A summoner Necromancer started at level 1 with it and has finished Normal and Nightmare. Baal died in Nightmare on
  25 December 2026, with her at level 82.
- She is level 95 in Hell now. Act 1 is done up to Andariel, and in Act 2 the Summoner is dead. The Seven Tombs are next.
  She has died in Hell a few times on the way.
- She plays the Iron Golem build with a large army of skeletons, mages and revived monsters.
- The Warlock module exists. Work on it is paused.
- The other classes have no module yet.
- The rewrite is not finished, and Hell has not been played through yet.

## What it does

| Situation | Response |
| --- | --- |
| Gear, charms, runes or gems lie in the shared stash | Every character uses them. Nothing from the shared pages is sold. |
| Parts for the Horadric Cube are there | Fills sockets, enchants, upgrades and makes gear when the result is worth its parts. Runes from Pul up and the mod's tokens are never used. |
| The mod's Gem Bag and Keychain are of use | It buys a Gem Bag when gold is plenty and puts in the gems a recipe worth its parts needs. Keys go into the Keychain, not seen in game yet. |
| A find does not fit, but enough cells lie free apart | The bag is packed closer on the spot, while no enemy is near. Not seen in game yet. |
| A unique charm may be carried only once in its group | It carries the better one and leaves the other. Not seen in game yet. |
| Her gear gives a helpful skill of another class | It is cast beside the build's own, once no enemy is near. Not seen in game yet. |
| Enemies close in on her in a fight | She steps back while her summons hold them: on foot, as a teleport would call the army off its fight. |
| Her army fights | She stays behind it, picks up finds that lie near and free, and raises what is missing. |
| Many skeletons are missing | One cast raises all of them, and those that stand stay. Works in town and in the field; single ones are still raised one by one in a fight. |
| Enemies are immune to her attacks | She stays with her army and supports it. Being tuned. |
| Summons walk round corners | They use the game's own A* path search. They can still get stuck behind walls; work on that goes on. |
| A monster casts a nova where it dies | She keeps her distance from it. Being tuned. |
| Fire or poison lies on the ground | She steps just out of it and does not go back in while it lasts. Still being tuned. |
| The shared stash is in disorder | Each kind of item goes to its own page, a few seconds at each visit to town. The first big clean-up stopped early in game; a fix is being made. |
| The bag is full and a better find lies there | She drops what was only going to be sold. |
| A find lies far off | Ordinary finds are left. She turns back only for uniques, set items, runes, gems and the like. |
| A new version of the bot is ready | It takes over in town while the game keeps running. |
| Quests are timed | The overlay shows each quest's time against its best one, like a speedrun's splits. |
| Her gear gives Teleport | She uses it on the way. |
| She hangs somewhere | Press **Insert** in the game's window: she drops what she is at and tries again. The third press in a row starts a new game. Not seen in game yet. |
| The player wants runs to Baal | She does as many as asked for, then goes back to where she played. Being tested. |
| No quest of Hell is left that can be done | She farms gear, a new game for each trip, where the drops are expected to better it most in the time. Not seen in game yet. |
| A shaman stands behind his Fallen | He is killed first, or he raises them again. |
| A Diablo seal stays shut | The place is cleared and the seal clicked again, twice at most. Not seen in game yet. |
| A cinematic plays | It is skipped. |
| Someone gives a quest speech | It is skipped. If the quest does not move on, it is heard in full the next time. |
| Life falls faster than the potions heal | The game is left through Save and Exit, and the bot tries again. |

Seen in game on 24 December 2026: rubies set into two pieces of armor, and unique boots, rings and a pair of enchanted gloves
made in the cube for the mercenary.

## In game

| In Lut Gholein, with the army | Fighting Devourers in the Canyon of the Magi | At the stash, crafting in the cube |
| --- | --- | --- |
| [![The Necromancer and the summoned army in Lut Gholein](images/lut-gholein.jpg)](images/lut-gholein.jpg) | [![A Devourer dies between the summons in the Canyon of the Magi](images/canyon-of-the-magi.jpg)](images/canyon-of-the-magi.jpg) | [![The stash and the thirteen by ten inventory with the Horadric Cube](images/stash.jpg)](images/stash.jpg) |

## Mods

The bot plays one combined package, **`ReimaginedKaan5x`**. It is built from these mods:

| Mod | Version | What it brings |
| --- | --- | --- |
| [D2R Reimagined](https://www.nexusmods.com/diablo2resurrected/mods/503) | 3.1.0 | The base: skills, items, cube recipes, mercenary gear and a larger stash and backpack. |
| [Increase Monster Density](https://www.nexusmods.com/diablo2resurrected/mods/184) | 1.1 | More monsters. Played with 2×. The 5 in the package's name is from its first build. |
| [Perfect Drops](https://www.nexusmods.com/diablo2resurrected/mods/182) | 1.11 | Items drop with their best rolls. |
| [Summon Skeleton Warrior and Mages without a Corpse in Town](https://www.nexusmods.com/diablo2resurrected/mods/1152) | 1.0.25 | Skeletons and mages are raised without a corpse. Adapted to Reimagined. |

Changed on top of them:

- The backpack holds 13 × 10 cells instead of 10 × 8.
- The number of skeleton warriors grows with the skill's level.
- Skeletal mages have no fixed upper limit any more.
- One cast can raise the whole rank of skeletons or mages that is missing.
- The magic find, experience and sunder potions last 2 hours instead of 2 minutes.
- Carrying many charms has no penalty.


## Compatibility

| | Works with | Notes |
| --- | --- | --- |
| Game | Diablo II: Resurrected 3.4.95041 from Steam, offline | Other versions are untested. A game update can stop the bot. |
| Mod | `ReimaginedKaan5x`, made from Reimagined 3.1.0 | The bot checks the mod's tables at the start and refuses any other mod, plain Reimagined included. |
| Without mods | Early testing | So far one Necromancer has been played from level 1 through the Den of Evil; nothing beyond that has been tried. |
| Monster density | Any whole multiple of Reimagined's own | 2× is played. |
| Class | Necromancer | The Warlock's module is paused. |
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
