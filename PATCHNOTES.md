# Patch notes

[Back to Kaan's Bot Port](README.md)

Every update of the bot, the newest first. The dates are those on which the notes were written, in German time.

## Update 126 · 27 December 2026

- When a travel Teleport finishes without moving the character, the bot tries a walking step before another jump from that spot. Emergency teleports still work independently.
- After a blocked retreat, a healthy Nova Sorceress can attack before teleporting away from a single ordinary attacker. Immediate threats still take priority.
- Quest timing now keeps earlier splits visible when objectives are completed out of order. Personal bests are labeled separately when a split is missing.

## Update 125 · 27 December 2026

- The Sorceress first checks whether she can dodge on foot in six steps or fewer. Teleport remains available when the short route is unsafe or too slow.
- A clear next landing can stay on course when enemies appear farther ahead. Each landing is checked again for immediate danger.
- When replanning a teleport route to the same destination within three seconds, the bot remembers threats from the previous search to reduce backtracking.

## Update 124 · 27 December 2026

- The Sorceress now checks for an escape route up to 12 walkable steps beyond a retreat spot. She can follow bends and avoids blocked corners.
- She gives recently rejected destinations lower priority while keeping the last available escape open.
- A healthy Sorceress using Nova can hold her ground against approaching groups. She checks spell range before stepping closer.
- Starting a new game clears the previous game’s retreat history.
- An optional Linux movement mode is ready for testing. It stays off by default.

## Update 123 · 27 December 2026

- Early Charged Bolt and Nova Sorceresses now check whether gold and loot can pay for mana potions before settling for staff attacks.
- The return trip still requires a portal and respects potion recovery time and the 90-second limit between trips.

## Update 122 · 27 December 2026

- Meteorb can cast Frozen Orb at one or two nearby targets while Meteor is unavailable against a cold-resistant enemy. She favors shots through the pack.
- The startup check now accepts both Nova leveling paths. Each path includes the plan for the next stage and checks readiness before a reset.

## Update 121 · 27 December 2026

- Two optional Sorceress builds are available from level 75. NovaOrb uses Nova up close and Frozen Orb at range. NovaES uses Energy Shield and keeps a 25% mana reserve for defense.
- Each Nova build has its own skill plan and gear priorities, including charms and mercenary equipment. Neither build falls back to staff attacks.
- Meteorb remains the default. The two new leveling paths are still blocked by startup validation. No characters have been respecced.

## Update 120 · 27 December 2026

- The Sorceress looks several steps beyond a dodge or teleport before choosing where to land. When two spots are safe, she prefers room to move away from the pack or escape sideways.
- A narrow passage remains an option when it is the only safe way out.

## Update 119 · 27 December 2026

- On the way through the Blood Moor in Hell, the Sorceress focuses on enemies blocking her route and immediate threats. She still clears the Den of Evil.
- Against cold-resistant foes, the Sorceress can aim Meteor ahead of an approaching target and avoids swinging her staff while waiting for the spell.
- Experience earned on a failed journey no longer boosts the rating of a farming area she never reached.
- The bot remembers a nearby experience shrine during danger and checks again when safe. Retries are limited.
- The run log records why an item was picked up and why it went into storage, separately from its current evaluation.

## Update 118 · 27 December 2026

- The Sorceress checks where enemies are heading and where missiles will cross her escape route. She prefers a clear path out of the crowd with room to move again.
- A short retreat no longer ends all dodging for the fight. Under pressure she can try an alternative and interrupt a cast sequence when a new attack threatens her.
- Frozen Orb can target the main pack again after a dodge instead of turning toward a lone pursuer. Meteor aims for the expected impact area.

## Update 117 · 27 December 2026

- Frozen Orb gets priority against targets it can hurt. Filler spells leave time and mana for the next Orb. Strong cold resistance can still make fire the better choice.
- The Sorceress no longer casts Static Field or Fire Ball automatically. The leveling plan keeps their points for synergies and prerequisites.
- The Sorceress checks how fast she is actually losing life before retreating from mild poison. When she needs a cure and the portal is safe, she can go straight to town.
- The Sorceress checks nearby enemies when choosing a dodge destination. Emergency teleports check for enemies around both possible landings.
- The shield Barbarian is in preview. He starts with Bash, learns Howl, uses Battle Cry to weaken enemies and switches to War Cry in close quarters. His equipment priorities change as he levels.
- Manual stash cleanup checks old starter armor and matching spare gear against protected copies on shared pages. Other characters keep their items.

## Update 116 · 27 December 2026

- The Sorceress can blink sideways when the Ancients start a leap or whirlwind, even before they close to melee range.
- She checks for danger between casts near bosses and considers the other leaders when choosing a landing spot.
- The overlay now counts attempts and deaths per character and across runs, starting with this update.

## Update 115 · 27 December 2026

- The Sorceress cuts filler casts short for Frozen Orb and reacts to a closing boss before taking damage.
- Escape teleports skip the optional attack before takeoff.
- Surplus low runes can now draw missing ingredients from a full slot for an upgrade. Recipe reserves and runes from Pul upwards stay protected.
- Excess gems still go to the Gem Bag when no safe upgrade is available.

## Update 114 · 27 December 2026

- The Sorceress clears enemies along her route in Act I. In Acts II–V she can travel past optional fights, including when loot is nearby. Danger checks and required fights stay active.
- Approaching a boss now has its own limits so movement no longer spends attack rounds. The bot skips the reward trip to Anya when Nihlathak is visibly alive.

## Update 113 · 27 December 2026

- The Sorceress now checks the same safe distance when choosing where to fire after a retreat and when teleporting back for a shot at a pack leader.
- If walking fails, a fallback teleport also respects that distance.
- When safe, she prefers a landing within spell range. At low life, getting away still comes first.

## Update 112 · 27 December 2026

- Each class now selects its own movement, combat and safety rules. Emergency thresholds stay unchanged.
- Only the chosen class module starts. Meteor, corpse explosions and chain tactics are loaded for the builds that use them.
- Sorceress, Necromancer and Warlock have independent equipment weights and can request recipes from the shared item catalog.
- Iron Golem shield reserves stay protected even when another class is playing.

## Update 111 · 27 December 2026

- Meteor and Blizzard now use a chilled enemy’s current speed when aiming ahead.
- A newly hired mercenary can get his weapon from the stash on the same visit. Equipping an empty slot skips a 200 ms wait.
- The bot fills the mana column from the bag before buying healing potions in bulk.
- When sorting the bag, the bot takes a shorter route if every item ends up in exactly the same place.

## Update 110 · 27 December 2026

- Sorceress: she swaps her Act 1 archer for a melee mercenary from Act 2 with the Might aura, who stands in front.
- All of the old mercenary's gear goes into the stash before the swap, and back onto him if anything goes wrong.
- Every jewel is picked up now, just like runes, gems and orbs.

## Update 109 · 27 December 2026

- Helpful shrines are now used while teleporting too; until now she hopped past every one of them.
- A shrine she was interrupted at is tried again instead of being given up for good.
- Sorceress: Blizzard now goes at the group first, not at a single monster standing apart.

## Update 108 · 27 December 2026

- Sorceress: when monsters run at her, Blizzard now lands in their way, between her and them.
- Sorceress: she now attacks and casts at monsters within 20 tiles (attacks were 34, casts 23).
- Sorceress: Charged Bolt is cast from 10 tiles again instead of 16, so more of its bolts hit.
- The game's own mouse pointer stays visible after a restart as well.

## Update 107 · 27 December 2026

- Sorceress: hopping away from a pack leader, she lands where she can still shoot it, instead of hopping straight back.
- Heavy shots such as a Blood Lord's fireball now interrupt her casting, so she steps aside before the hit, not after it.
- Sorceress: monsters she has frozen get a Meteor at once.
- Sorceress: from level 1 to 25 skill points go into the main attack first, for faster early levels.
- Overlay: teleport waypoints vanish once she has passed them.
- The game's own mouse pointer is now visible while the bot plays.
- Overlay: the life and mana arcs sit further apart and no longer cover the character.

## Update 106 · 27 December 2026

- Sorceress: she stays on her target while Blizzard rains on it, instead of jumping to another monster after every cast.
- Sorceress: a monster's weak Blizzard no longer drives her out of the fight while her life is high. Fire is still left at once.
- Sorceress: Meteor now falls on any monster that stands still, even a single one, between two Blizzards.
- Meteor aims better: its real fall time in the mod is used, half of what the bot assumed before.
- Sorceress: skill points now go into Cold Mastery once Blizzard is full, for more damage with every cold spell.

## Update 105 · 27 December 2026

- Sorceress: Blizzard is now cast at single monsters too, whenever it is ready. Glacial Spike only fills the time in between.
- Sorceress: a lone champion now gets every damage spell she has, Meteor included, just like a unique or a boss.

## Update 104 · 27 December 2026

- Potions are bought a dozen per click instead of one by one: 83 instead of 149 ms per bottle, and the healing potions go back into the belt.
- Potions now lie on the right of the bag, which leaves more room for big finds. The first town visit moves them over once.
- The Gidbinn quest: she looks where its carrier fell instead of waiting at the altar.
- Aim: shots at moving monsters now follow the path the monster is really walking and stop where it stops, instead of being led too far ahead.

## Update 103 · 27 December 2026

- Stash clean-up: plain white and grey items are no longer hoarded. The bot mistook every plain cap or leather armor for one the character used to wear.
- The ones already in the stash are sold on the next visits to town. Finished runewords and bases for a planned runeword stay.
- Sorceress: mana, mana regeneration and elemental damage now count for much more when she picks her gear.
- Overlay: the quest times no longer flicker or disappear while a game panel is open, and the task tree at the top is gone (the plan at the bottom right shows the same).
- Groundwork for better aim at moving monsters: the bot now records where a target was really heading.

## Update 102 · 27 December 2026

- Found and fixed the thinking pause of almost 3 seconds at the end of every town visit.
- The belt is now refilled earlier between fights, when no monster is near, so it runs dry less often in the middle of one.
- Checking what may stand around her during an open order costs far less: it looks at the monsters first.
- The log now counts how many spells really go off in each burst, to find out whether she can cast faster.

## Update 101 · 27 December 2026

- No more thinking pauses of 2 to 4 seconds in town: the whole inventory was read again for every mana potion in her bag.
- Working out her wish list took 4.8 seconds in the test and now takes 0.2, with the same verdict on every item.
- Planning the Horadric Cube and choosing what to sell or stash now use one look at her things as well.
- Quests are now reported per difficulty, so a shopping trip to Normal no longer mixes up the quests of Nightmare.

## Update 100 · 27 December 2026

- Refilling the belt no longer stops when she drinks a potion the moment it was moved there.
- Fewer single reads of the game: two kinds of read-ahead can now be kept at the same time.
- Her wish list is worked out from one look at her things instead of several.
- Long thinking pauses in town are now written to the log with the chore they happened in, so they can be fixed next.

## Update 99 · 27 December 2026

- Less computing: where only her own character matters, the bot no longer goes through every stash page as well.
- In a fight her inventory is read once per decision instead of again and again.
- Planning the belt no longer rates everything she owns.
- The stop key is now watched in the background, with the old check as a safety net.
- The work readout now lists reads by kind, to find the next thing to speed up.

## Update 98 · 27 December 2026

- Less computing in fights: counting her potions no longer re-rates the 2,500 items in the stash every time.
- Those two potion checks used about a quarter of all computing time per minute of fighting.
- Nothing about when she drinks or goes to town has changed.

## Update 97 · 27 December 2026

- Faster thinking in fights: monsters are read from the game once per decision instead of up to eight times.
- In a test with 25 enemies, choosing a target went from 23 to 8 ms.
- The work readout now lists time spent holding keys and clicks separately, so real computing time is visible.
- New measurement: does Glacial Spike's burst also hurt the enemies next to its target?.

## Update 96 · 27 December 2026

- Shorter town visits: buying potions takes much less time per bottle.
- The Horadric Cube is no longer taken out for just a few gems, only once there are 10 or more.
- If the shots in the air are enough and nothing else is in range, the Sorceress walks on instead of firing again.
- Uniques, champions and summoners are still shot until they are down.

## Update 95 · 27 December 2026

- Faster casting: the pause before a spell cast on the spot is down from 50 to 20 ms.
- With at least half her mana the Sorceress no longer stands waiting for shots in flight to land: she takes the next enemy or fires again.
- Below half mana she saves her casts as before.
- New timing readout, so the time spent on keys and clicks can finally be measured.

## Update 94 · 27 December 2026

- Big packs: she casts Nova at once at whatever is in range, instead of waiting for one target to come closer.
- Switching targets no longer delays her next cast.
- She no longer sidesteps monsters that throw lightning when hit while her life is high and steady (Normal).
- A unique or champion next to her is no reason to back off anymore as long as her life holds.
- Named bosses, act bosses and the emergency exit work as before.

## Update 93 · 27 December 2026

- The Sorceress no longer teleports out of a pack while her life is high: she stays in and casts Nova.
- If she does step back with plenty of life, she walks instead of spending mana on Teleport.
- In Normal she stands in stray lightning while healthy, instead of hopping away from every bolt.
- She keeps enough mana for a whole fight before teleporting onwards.
- Nova is now cast from 8 tiles instead of 5.
- Nearly broken ethereal gear is no longer put on, and gets replaced before it breaks.
- Still leaves at once when her life drops fast, or next to exploding monsters.

## Update 92 · 27 December 2026

- With enough life and mana she stands her ground against ghosts and other mana drainers instead of teleporting in and out.
- Same for archers: stepping back from them gained nothing, so now she stays and casts.
- With Nova ready, a pack leader far away no longer makes her back off from plain monsters.
- Prepared for level 26: Blizzard and Meteor will fall where most enemies stand.

## Update 91 · 27 December 2026

- After a trip to town she goes back through her own portal instead of walking all the way.
- Blood Raven: her minions die first, then she does.
- No more running from a harmless Frost Nova, only from one that would really hurt.
- Walking paths keep to the middle of rooms and corridors instead of hugging the walls.
- Charged Bolt is for packs and close range, a single enemy far away gets one well aimed bolt.
- After missed casts she aims beside the target, then steps closer.
- Nova is cast from closer up, right where it hits the most.
- Early on, gear with bonuses to her main skill counts for more.
- Potions are bought on the first talk with Akara.
- Shorter mouse pauses before casts.
- Monster life bars in the overlay move smoothly now.

## Update 90 · 27 December 2026

- Sorceress: attacks every enemy she can see on screen, from further away.
- Sorceress: clears the enemies in front of a Fallen Shaman, then kills him as soon as the shot is free.
- Sorceress: out of mana on Normal, she stands and hits with her weapon as long as she can win that fight.
- All ranged classes without Teleport: life loss inside a pack is now measured correctly, so no more running from small scratches.

## Update 89 · 26 December 2026

- Bosses, uniques and champions are fought to the end, no more giving up because a fight takes long.
- New overlay: life bars with names above bosses and special enemies.
- New overlay: kill counter for the current character, with the total of all characters next to it.
- The overlay now shows what the character is doing right below it.
- Town trips for mana no longer make the bot avoid the area: back through the portal instead of walking.
- Prison of Ice is no longer run a second time after it is done.

## Update 88 · 26 December 2026

- Sorceress: casts from where she stands instead of walking up to single enemies.
- Sorceress: no longer backs away from a few weak enemies while she is healthy; real danger still makes her move.
- Sorceress: out of mana on Normal, she hits weak enemies with her weapon instead of going back to town.
- All classes: no attack click while the wrong spell is selected.
- Warlock: never keeps more than one Trickster and replaces extras with Goatmen; chains now account for Diablo's Bone Prison.
- The Sorceress run starts over from level 1 with these fixes.

## Update 87 · 26 December 2026

- Ranged enemies: he now takes a few steps aside from arrows, spikes and javelins once they really hurt him, instead of ignoring them (at most every 2.5 seconds, so no more running back and forth).

## Update 86 · 26 December 2026

- Runes, uniques, sets, gems and charms are fetched in the next lull of a fight, even with enemies further off.
- Bone Prison pieces are only attacked when they really hold him; otherwise he goes for Diablo.
- Diablo fight: keeps more distance when he backs off, and returns to the seals if he ends up in the next area.
- If a seal boss gets bound by accident, a new game starts right away.
- Warlock (summoner build): no longer teleports into groups; goes round them or fights from range.
- Warlock: may bind super uniques again, except in the Chaos Sanctuary; Hephasto, the High Council and the Countess only once their quests are done.
- Sorceress (in the works): Charged Bolt is cast from closer up in the first levels, so mana lasts longer.

## Update 85 · 26 December 2026

- Jumps out of a pack when its life falls fast, even while its demons are fighting or a potion just topped it up.
- Breaks off a spell when its life starts dropping quickly.
- Teleports aim beside an item or monster under the pointer, so fewer of them go nowhere.
- Checks for a pack before moving closer for a shot.
- Warlock: no longer binds super uniques such as the seal bosses, which kept Diablo from appearing.
- Sorceress in the works: planned through to level 99 with Frozen Orb and Meteor (still in testing).

## Update 84 · 26 December 2026

- Jumping out of a pack now comes before every small sidestep: no more shuffling out of a fire while a whole pack closes in.
- Also jumps out when its life is dropping fast with several monsters close by.
- Breaks off a series of attacks when a pack closes in.
- Sorceress in the works: Meteor from level 51, built up to level 75 (still in testing).

## Update 83 · 26 December 2026

- No more running straight back into the danger it just escaped from.
- One safe spot away from fire, lightning, heavy shots and packs together, instead of hopping from one danger into the next.
- Goes to town in time when healing potions run low.
- The overlay shows the bot's plan: what it is doing and why, for example a shopping trip to an easier difficulty.
- Shopping trips to an easier difficulty survive a bot update.
- Faster item pick-up and fewer teleports that go nowhere.
- No more waiting on the spot after a Death Mark.
- New class in the works: Sorceress, built up to level 50 and still in testing.

## Update 82 · 26 December 2026

- No more clicks while a skill cannot be cast yet: about a third less processing work and shorter pauses in fights.
- The Warlock uses the wait after a Death Mark to lay a Sigil of Lethargy, which slows the monsters on it.
- A cast that is already under way is recognised as one: no more long runs of clicks for nothing after it.

## Update 81 · 26 December 2026

- Stepping out of a dying monster's frost nova no longer leads the bot in among other monsters: with no free spot it keeps attacking.
- Up to 0.08 seconds less waiting before a teleport or blade warp, flights out of danger included.
- The bot cockpit counts the time for keys and clicks under "Keys and clicks", no longer under "Working".

## Update 80 · 26 December 2026

- After jumping out of a pack the bot now fights it from where it landed, instead of jumping back in and out without attacking.
- The Horadric Cube, the tomes and quest items stay in the character's own stash: no more half a minute lost trying to put the cube on a shared page.

## Update 79 · 26 December 2026

- The Warlock casts Death Mark more often: clicks follow each other faster.
- Death Mark and Miasma Chains no longer wait for a line free of other monsters.
- Sigils are cast at the monster itself and no longer fall short, and a second Sigil of Death can go down elsewhere sooner.
- Spells aimed at ground outside the picture land as far out as the screen allows.
- The life guard checks for danger faster, and sorting the big backpack takes less than half the time.
- Pushed about in a crowd, the bot gives up a run that gets it no closer, and a refused jump is no longer tried again on the same spot.

## Update 78 · 26 December 2026

- Gear is now crafted only once every 5 levels, starting at level 5, instead of being replaced again a few levels later.
- Orbs, gems and runes are no longer spent on rerolls that barely improve an item.
- Driven out of the area while fetching a quest item, the bot walks back and carries on instead of leaving the game.

## Update 77 · 26 December 2026

- With two or fewer healing potions in the belt, the bot now refills it from the backpack during a fight too, as soon as nothing dangerous is close.
- Charms you may only carry one of are moved one at a time, so sorting the stash no longer stops halfway.
- The run on stream now uses the bigger 16 x 16 backpack and 16 x 16 stash pages.

## Update 76 · 26 December 2026

- The Warlock waits out the short cooldown between two Goatmen instead of wasting a second on a cast that brings nothing.
- He no longer plans Miasma Chains when his skill plan has no points in them.
- The bot can now handle a 16 x 16 backpack and 16 x 16 stash pages, for the bigger grid we are testing. The run on stream still uses the old size.

## Update 75 · 26 December 2026

- The bot now gives every skill slot without a key one of its own (5 to 0, J and K), for all classes. Keys you have set are never changed.
- The shared stash is put in order in one go. In the test game it took 83 seconds for all five pages, and no item was lost.
- Items the player marks as keep or sell are handled that way. Not confirmed in game yet.
- Less waiting: shots that do nothing are given up after 1.5 seconds at most.
- No more long detours out of side paths.

## Update 74 · 26 December 2026

- New skill plan for the Warlock's end build: Summon Goatman goes to 25, as one point in it did almost no damage. After Den of Evil in Hell he resets his points and spends them by the new plan.
- The bot now changes from one build to the next by itself, for this Warlock and every new one.
- Miasma Chains are laid at bosses and all round them, and in gaps while he fights a pack that wants through. Not seen in game yet.
- He leaves a monster alone when his demons cannot reach it.
- Overlay: the small map sits right beside the bot's display.
- His demons, gear choice and curses now follow what the skills really do.

## Update 73 · 26 December 2026

- The Warlock's end build stays and fights at bosses while at least two demons stand, instead of teleporting to and fro. No hop away from one boss lands next to another.
- After a town visit in the middle of the Baal fight, the bot goes back through his own town portal straight into Baal's chamber.
- Once Baal has left his throne, the bot no longer waits for another wave of monsters.
- Several quick presses of the nudge key now count as one, so they no longer end the game.

## Update 72 · 26 December 2026

- The Warlock's end build now carries at most 20 spare mana potions and sells the rest. Before, he bought 64 at once and filled his bag.
- No more waiting for mana with potions in the bag: the bot refills his belt from the bag first, instead of standing still for up to 25 seconds.
- In a fight the belt is now refilled as soon as mana drops below 30%.

## Update 71 · 26 December 2026

- New build: from level 75 on the Warlock resets his points once at Akara and goes on as a summoner, with four demons at his side. The gear of his chains is kept.
- Bind Demon works: it is now held until the demon is bound instead of clicked, so strong enemies can be turned into servants.
- A build can now reset its points more than once, one reset per difficulty, and a reset on Nightmare is no longer repeated while shopping on Normal.
- New on the overlay: the bot's cockpit, showing what the bot spends each second on.
- The game's small map has moved to the right to make room for it.

## Update 70 · 26 December 2026

- Curses, poison and buffs are now read as they are at the moment, not as everything that was ever on the character: no more hops away from curses that wore off long ago.
- Potions, shrines and buffs are renewed once they run out.
- Out of mana with nobody near, the Warlock picks up a mana potion lying about or goes to the healer, instead of standing around for up to 25 seconds.

## Update 69 · 26 December 2026

- Warlock: chains for monsters behind a door are laid only at real doorways, and only when they are about to come through.
- Warlock: no longer throws chains at nothing next to wall ends in the open.

## Update 68 · 26 December 2026

- Warlock: at most two chains over the same monster for now, monsters without a chain come first.
- Warlock: now measures how much life monsters lose under one, two or more chains, to tune this further.

## Update 67 · 26 December 2026

- Warlock: stops hopping into packs for 30 seconds after being driven out before his chains are down.
- Warlock: no longer lands in fire or where too many monsters close in at once.
- Warlock: lays his chains before summoning another demon while one is still standing.
- Potions: buys in bulk even with stronger potions in the belt.
- Immune monsters: gives up sooner when the mercenary is not fighting them.

## Update 66 · 26 December 2026

- Warlock: lays 5 to 9 chains through a doorway and on both sides of it when a crowd is coming from behind the wall.
- Warlock: takes a few steps back on foot so his chains lie between him and the monsters.

## Update 65 · 26 December 2026

- Izual hunt: when the bot gets pushed back over the border on the way to a quest boss, it now returns to the boss's area first instead of searching the wrong map.
- Shoots through windows, bars and across water from the nearest opening instead of walking the long way round.
- Checks that a doorway is wide enough for the skill being cast, not just for a bolt.
- Blade Warp no longer gets asked for behind a corner: it takes the furthest spot with a clear line.

## Update 64 · 26 December 2026

- Warlock: against packs he now throws the full series of up to ten Miasma Chains before switching to Abyss.
- Warlock: he chains everyone in reach before walking off to a distant target.
- Warlock: in a pack he keeps chaining instead of waiting for a dying monster to drop.

## Update 63 · 26 December 2026

- Warlock: chains are now aimed at the most monsters not yet on one, so they fan out instead of piling up on one spot.
- Warlock: packs that run at him get chains while they are still coming, he no longer just watches them arrive.
- Warlock: when a wall blocks most of a pack, he takes a few steps to the side for a clear line.
- Charms: at most 40 weight in total, now for every class.
- The game's minimap stays on all the time, and the overlay keeps clear of it.

## Update 62 · 26 December 2026

- Warlock: a single ordinary monster now gets Miasma Bolts. Abyss and Miasma Chains are kept for groups.
- Warlock: he now consumes his Defiler for packs too, whenever the last one has worn off, for more magic damage.
- Blade Warp: he clicks again sooner when the game is not ready yet, so he stands around less between two warps.
- Selling: he puts his gold into the stash before the purse is full, so no more gold ends up on the ground.
- Miasma Chains first: he covers a whole pack with chains before he casts anything else.
- Healing and mana potions no longer end up in the stash.
- Quest weapons: he makes room in the bag before his own weapon comes off for Khalim's Will, and puts it back on if it ever hangs on the cursor.
- Warlock: at most 20 spare mana potions in the bag, the rest is sold, and mana on gear is worth more.
- Khalim's Will on the second weapon set: he now switches sets with the swap key, takes it off there and strikes the orb with it.

## Update 61 · 26 December 2026

- Warlock: Abyss is now cast into the middle of a pack, not just at one enemy.
- New skill points go into Enhanced Entropy first.
- That makes the poison clouds at the ends of the chains wider.

## Update 60 · 26 December 2026

- New one-time order: sell all stash gear below our level.
- The stash gets room for new loot again.
- The Warlock summons his demons again: one always gets a skill key.

## Update 59 · 26 December 2026

- Act 2 palace: after the Tainted Sun the bot now talks to Drognan and Jerhyn first, unless it sees the gate open.
- Before, it could get stuck at the closed palace gate and had to start a new game.

## Update 58 · 26 December 2026

- Faster potion shopping: the quick way to buy potions now also works when rejuvenation potions are missing from the belt. Before, 38 mana potions were bought one by one, which took 21 seconds.

## Update 57 · 26 December 2026

- Fixed: the bot could freeze next to a wall when its path led through a door and back along the other side. In the Jail the Warlock stood still for 80 seconds. It now walks around the wall.

## Update 56 · 26 December 2026

- Follow-up to update 55: the Warlock now only skips a far group he really could not get to. Before, he sometimes skipped a spot although the monster was simply gone.

## Update 55 · 26 December 2026

- Fixed: on the way to Anya the Warlock kept running back and forth to monsters he could not get to, and got stuck. He now leaves such a group alone for a while and keeps moving toward the quest.

## Update 54 · 26 December 2026

- Inside a pack the Warlock now lays his chains first instead of mixing in other spells, so he is back out sooner.

## Update 53 · 26 December 2026

- Under the hood: the bot now counts how many monsters each single Miasma Chain hits, so the next chain improvements are based on real numbers.

## Update 52 · 26 December 2026

- Warlock: when the front row of a pack stops his Miasma Chains, he now hops into the pack, lays four chains far behind it and hops back out, so they stretch over all of them.
- He only does it with high life and mana, and never into real danger or next to bosses.

## Update 51 · 26 December 2026

- Fixed: the speedrun clock tripped over itself when a new version took over, so Diablo had to restart. From now on the bot keeps playing in the same game again.
- New versions can now also take over when he leaves town on foot or by waypoint.

## Update 50 · 26 December 2026

- Warlock: he now throws his Miasma Chains as far as it takes to get behind the last row of a pack, up to the edge of the screen.
- He only jumps or steps back when there is real danger, and no longer jumps forward again right after a retreat.
- The speedrun clock got the rest of LiveSplit: its colours, a graph of the lead, possible time save, current pace, total playtime and attempts.

## Update 49 · 26 December 2026

- Warlock: against groups of three or more he now throws up to ten Miasma Chains in a row before he runs or steps back.
- Each chain aims at a different spot, and enemies not yet hit by a chain come first.
- The quest times now work like a LiveSplit speedrun clock: one clock over the whole run, splits for the game's 27 quests with their steps, sum of best and best possible time.
- Loading screens no longer count.

## Update 48 · 26 December 2026

- The bot no longer gets stuck at trees: he only clicks things in his way that can really be opened or broken.
- If a click does nothing, he tries other directions and then hops out.
- If he still stands in one place for 15 seconds, he frees himself with a town portal.

## Update 47 · 26 December 2026

- The Warlock's chains get stuck on door frames and corners less often.
- He now throws chains at groups of weaker monsters too, instead of single bolts.
- With plenty of life left he lays four chains first and only then steps back.
- The big timer on the left keeps running during side tasks such as collecting waypoints.
- If only the bot fails, Diablo stays open and the bot carries on in the same game.

## Update 46 · 26 December 2026

- The Warlock throws his chains closer together and aims for the enemies at the back, or the ground behind them.
- With room for only one demon, he now picks the Defiler.
- Items that grant demons are no longer rated too highly.
- After a trip to town he goes back through his town portal instead of walking the whole way again.
- The quest times on the left no longer stand still between two quests.
- Fixed a crash when the last enemy died just before a sigil was cast.

## Update 45 · 26 December 2026

- The Warlock now uses the demons his items give him: he keeps as many as the game allows, at any level.
- He summons them in town before he sets out, and again in a fight when one falls.
- He always keeps enough mana for his chains.
- His sigil now slows whole packs, not only champions and bosses.

## Update 44 · 26 December 2026

- The whole overlay is 25% larger: cards, writing and markers.
- The Warlock walks more on his way instead of drinking mana potions to pay for warps.
- His warps wait for the skill to be ready, so fewer clicks are lost.

## Update 43 · 26 December 2026

- The Warlock fights first and warps later: he no longer warps past monsters he can see and reach.
- A fight under way is no longer dropped just because he has the mana to warp on.

## Update 42 · 26 December 2026

- The Warlock no longer warps into closed doors and walls: he walks up and opens the door first.
- He saves his mana for the fight: under half mana he travels on foot.
- After warps that fail he walks for a while instead of trying the same spot again.
- Quicker decisions in big fights: what lies on the ground is read once, not once for every monster.

## Update 41 · 26 December 2026

- The bot now knows the level its runes demand of a runeword: no more trying on a helm in town that it cannot wear yet.
- Faster target checks in fights with many shamans.
- The Warlock now also throws his chains at open ground when that catches several monsters at once.

## Update 40 · 25 December 2026

- Warlock aims his Miasma Chains at the enemies in the back first, so the chains run through the whole pack and cross each other.
- Against groups he throws four chains, runs to one side, throws four more and runs to the other side, dragging the chains over the enemies.
- Chains are only thrown where the path is clear.

## Update 39 · 25 December 2026

- Cairn Stones: the bot now opens the key, reads the order of the stones and clicks them in that order instead of trying them all in turn.

## Update 38 · 25 December 2026

- Updates can now go live on every town visit, even on a quick selling trip.
- The new bot version takes over the open town portal, so it goes straight back to where it left off instead of walking the whole way again.

## Update 37 · 25 December 2026

- Warlock throws Miasma Chains at up to ten targets: one for each enemy first, then overlapping for more damage.
- With more than one enemy in range, chains now come before Miasma Bolt.

## Update 36 · 25 December 2026

- Pathfinding to roaming bosses like Blood Raven: the bot now follows the boss instead of walking to where it was first seen.
- On foot it no longer takes huge detours around every monster on the way. In a map replay the walk to Blood Raven dropped from about 185 steps to about 75.

## Update 35 · 25 December 2026

- Warlock: goes for every enemy it can reach in the picture, not only those close by. No more walking past a lone zombie at the edge of the screen.
- Warlock: takes the nearest group first, so he does not wake up everything at once.
- Warlock: loot waits by the same distance, it is picked up once the enemies in the picture are dealt with.

## Update 34 · 25 December 2026

- Warlock: fights first and loots later. While enemies it can fight are near, items stay on the ground, only quest items and urgently needed potions right beside him are taken.
- Warlock: falls back earlier when mana runs low and the belt has no mana potion left, refills the belt from the bag, then fights on.
- Warlock: with no mana potions left at all he goes to town in time, the healer fills his mana for free.

## Update 33 · 25 December 2026

- Selling is quick again: the bot no longer works out its best possible outfit from scratch before every single item it sells.
- What it keeps and what it sells follows the same rules as before, it just decides much faster.

## Update 32 · 25 December 2026

- Mana potions: a belt full of healing potions now makes room when mana potions are waiting in the bag, so a new Warlock can drink them.
- Shared stash: the bots now write down which character put what in there. Nobody sells or uses up another one's gear, borrowing it to wear is fine.
- Runes, gems and other stacks stay common property, and everything that was already there counts as NecroKaan's.

## Update 31 · 25 December 2026

- Shared stash: a new character below level 90 only sells from the shared tabs what he put there himself.
- Warlock: at level 1 his gear is weighed for Miasma Bolt, the spell he starts with.

## Update 30 · 25 December 2026

- Warlock: his main attacks now get their skill points first.
- Warlock: Sigil Death is cast only when it is about to kill.
- Warlock: gear is weighed by what helps his own spells, with resistances first.
- Shared stash: items with skills for another played class are no longer sold as junk.
- A gambler who cannot be found is looked for only once per game.

## Update 29 · 25 December 2026

- Fixed a stop in Hell Act 5: she no longer looks for the Halls of Pain waypoint when Nihlathak is skipped.
- Next up: the Worldstone Keep and Baal in Hell.

## Update 28 · 25 December 2026

- Overlay: the experience pace no longer starts from zero after a bot restart, so the time to level 99 stays realistic.
- Summons: she raises skeletons and mages where there is room for them, not right beside a wall, and picks another spot after a failed try.
- Stash: with her own tab full, she makes room there for the Horadric Cube instead of carrying it around.
- Act 5: once Anya is free, she gambles with her right away instead of looking for Nihlathak, who is gone by then.

## Update 27 · 25 December 2026

- Overlay: the experience line now shows how long it takes to reach level 99 at the current pace.

## Update 26 · 25 December 2026

- Diablo's Bone Prison: when it shuts her in, she now breaks a wall and runs out through the gap instead of running against it.
- While she is shut in she no longer wastes time on dodges that cannot work.

## Update 25 · 25 December 2026

- Iron Golem: with no spare shield left, she now goes out of her way for a new one, not only once he has fallen.

## Update 24 · 25 December 2026

- Stash: she now finishes sorting it in one visit instead of a few seconds at a time.
- New commands for the player: send her to town, let her wait there, or have her clear out the stash.
- Overlay: new line with difficulty and mob density.

## Update 23 · 25 December 2026

- Iron Golem: he is now allowed to block hits, with a base chance of 30 % (mod table change, still being tested).

## Update 22 · 25 December 2026

- Lost army: when most of her army is gone in the middle of a fight, she falls back, raises it again and then returns to the fight.
- She refills her army faster while fighting: up to 3 missing summons before each attack instead of 1.
- Iron Golem: she collects shields with bonuses that really help him (less physical damage, resistances, defense). 4 in the stash, 1 with her.
- Duplicate rings and amulets: only the better one stays.

## Update 21 · 25 December 2026

- Ground fire: she now treats the flames a meteor leaves behind as real fire, walks around fire instead of straight through it, and no longer steps back into it to reach her army.
- Duplicates: of two identical unique or set items, only the better one stays in the stash.
- Unidentified items in the stash go to Cain first, before she decides whether to sell them.
- Charms, rings and amulets with skills for her build are no longer sold.

## Update 20 · 25 December 2026

- Iron Golem: when he is missing, she now takes any Tower Shield, Pavise or Aegis she finds, or buys one in town. A spare shield stays in the stash.
- Horadric Cube: fixed getting stuck while combining jewels.
- Runes: loose runes next to a full stack are now combined, 9 of a kind make one that is three steps higher.

## Update 19 · 25 December 2026

- Revives survive a new game: the bot remembers which monsters she had revived and calls them back in town, strongest first.
- Faster stash cleanup: it runs before the shopping round, and she may lay things down beside the stash for more room. She keeps a list and picks everything up again.
- Better protection: anything with skills for her own class is never treated as stash junk.
- Craft messages now say what was replaced and what got better.
- Act 2: she talks to Drognan and Jerhyn first, so a closed palace gate no longer stops her.

## Update 18 · 25 December 2026

- Stash cleanup: the stash was 100% full, so she now sells the useless plain, magic and rare junk, one bag at a time.
- Safe from the cleanup: uniques, sets, runewords, runes, gems, jewels, shields and the best charms of each kind.
- Order: the stash gets sorted afterwards, so every kind of item has its own page.

## Update 17 · 25 December 2026

- Summons: up to 8 of them now gang up on one enemy before the rest pick another target (was 5).
- Town portal: fixed standing around for 10 seconds when a portal was opened right on the border of two areas.
- Travel: takes the waypoint right away when it is closer to the goal, instead of going back through an old portal first.
- Loot: uniques and set items are no longer sold, unless a better copy of the same item is owned.
- Shopping: buys Experience and Magic Find potions from Akara and always keeps 1 million gold in reserve.
- Quests: no more pointless clicking on the Gidbinn altar once it is already open.

## Update 16 · 25 December 2026

- Selling: magic and rare pieces worse than what she wears no longer stay in the bag.
- After a selling trip the change to a new bot version waits until she is back through her portal.
- Overlay: the live chat is shown on the lower left.

## Update 15 · 25 December 2026

- Doors: closed doors are recognised in their full width, and she no longer shoots at enemies behind them.
- On the way to a door she no longer stops to pick things up.
- Summons are meant to open doors themselves.

## Update 14 · 25 December 2026

- After 1.5 seconds without a shot she looks for a better place, and she may stand in the middle of her army.
- Summons no longer block each other and find longer ways. When the army is stuck, she walks ahead once.
- Summons attack up to 65 subtiles away and are called back from 70 on.
- Weak revived monsters are replaced by much stronger ones met on the way.
- Her own town portal is recognised up to 30 subtiles away.
- Sorting the stash no longer stops at potions of the same kind, and surplus gems go into the Gem Bag.

## Updates 8 to 13 · 25 December 2026

There are no separate notes for these numbers; update 13 held all of this.

- Enemies under the ground are no longer attacked, and any target that nothing works on is left after about 5 seconds.
- One cast raises the whole missing rank of skeletons or mages, first in town, then in the field too.
- She fights on beside her army at enemies that are immune to her attacks.
- She keeps a quarter less distance behind her army.
- The stash is sorted, each kind of item on its own page.
- Plain gear is sold again.
- The Horadric Cube is clicked again when the game took no notice.
- Overlay: time, best time and distance for each difficulty.

## Update 7 · 25 December 2026

- Resistances come first when she chooses her gear.
- She stays behind her army while it fights.

## Update 6 · 25 December 2026

- She is more careful with corpses of beetles that send out lightning when they die.
- With a full bag she drops what is worth least to pick up something better.
- Changing to a new bot version also works right after an escape.

## Update 5 · 25 December 2026

- She steps back towards her army instead of away from it, and waits for it on the way.
- Up to 9 revived monsters at once instead of 5.

## Update 4 · 25 December 2026

- She no longer runs ahead of her army to reach a shaman.
- No extra trips to town for ordinary finds.
- The bot starts to keep a list of every item she owns and where it lies.

## Update 3 · 25 December 2026

- In a fight she does not open a door without her army.

## Update 2 · 25 December 2026

- Before a door or the border of an area she waits for her army when enemies stand behind it.
- Helpful gear is protected from being sold.
- No walking back for ordinary finds.
- A new bot version can take over without ending the game.

## Update 1 · 25 December 2026

- The limit on the number of skeletal mages is gone.
