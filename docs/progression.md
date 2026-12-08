# Level and growth

*Built in roadmap item E-2.8. Design rule: GDD 2.4 is still open; this follows the D-2.2 memo's recommendation and is marked provisional until the decision lands.*

**Since the soul webs (2026-10-03):** the two-region skill tree this page describes is the legacy path. A soul with rows in `DT_KitAbilities` (all ten souls of the second kit schema, the Creepy and the Corpse included) plays by its webs instead, and this tree acts only with `Slime.SoulWebs 0`. Level, experience, dying and regeneration below are unchanged. See [Soul webs](soul-webs.md).

## The idea

Your character has a level. Level 1 is the same for everyone: a fixed amount of health and mana. Each level above 1 adds a fixed amount from your character, plus a smaller amount from every soul you have slotted, primary or secondary. Souls do not change where you start; they change how fast you grow.

The formula, in words: maximum health is the base health plus, for every level above 1, the character's health growth and the health growth of each slotted soul. Maximum mana works the same way with the mana numbers.

Two things follow from the formula being recomputed rather than banked:

- **Swapping a soul is free of history.** Slot a different soul at level 20 and your maximum recomputes as if that soul had been there all along. Nothing depends on the order you wore souls in.
- **Swapping keeps your fraction.** At half health, swapping to a soul with more growth leaves you at half of the new maximum, not at a fixed number.

A level gained by experience shows a gold line on the toast card, "LEVEL 7 · 1 SKILL POINT" (E-2.293; a level set by a dev command or a soul swap shows none). A level change fills health and mana to the new maximum. Whether a level-up should heal is still open; filling is the placeholder.

## Experience

Killing a field monster earns experience for every player who shares the kill (E-2.303, GDD 5.6, Jon 2026-12-08: "Each sharer gets full XP"): the same players who get its drops, everyone whose own hit or minion took some of its health, plus the killer. Each of them earns the full reward, never a split, at their own level-gap share (below). They earn it also when something that is not a player finished the monster, and also when they are dead at the time; a player who left the session earns nothing, and a player with no pawn at all earns nothing and the server logs a warning (Jon 2026-12-08: "Narrow the rule to 'dead'"). A take-over (Bewitch, a minion taking the monster over) pays its taker alone, as before (Jon 2026-12-08: "Taker alone, as built"). Each monster type has a fixed reward in its data row, 20 for now. Experience counts toward the next level only: you need 100 times your current level to move up, and the counter starts again from zero when you do, so level 2 costs 100, level 3 costs 200, and so on. There is a level cap, 50 for now, past which nothing accrues. A level-up fills health and mana like any other level change. A monster that kills a player earns nothing. For engineers: `AFieldMonster::PayKillXP` pays each player `AFieldMonster::EvaluateKillXPReceivers` names (the drops' `EvaluateDropRecipients` list, or the taker alone on a take-over) through the pawn the player's controller holds, and `AwardKillXP` pays that pawn `EvaluateKillXP` of the reward; tests `Equipment/Tests/SharedKillXPTest.cpp` (`SandboxARPG.Progression.SharedKillXP`). None of this is saved between sessions.

Every monster has a level (since E-2.160, provisional on the 2026-09-23 zone-level research note): the forest's corpses 1 and 2, the Beach 4 to 6, the Fields 9 and 10, the Jungle 13 and 14, the Pass 17 and 18, each elite two above its zone. The level sits in front of the monster's name on its plate. A kill pays its full reward while you are within 5 levels of the monster, above or below; past that the reward shrinks, 81 % at a gap of 6, then 62, 43, 24, and 5 % at 10 or more, never below 1 point. Soul fragments are never reduced by the gap. The log line of a reduced kill ends with `[level gap: monster L<n>, <paid> of <full> XP]`.

## One character level again (E-2.239)

On Jon's ruling of 2026-10-20 ("we decided to scrap individual soul levels. there is one character level which raises based off of xp, the level integer will still be shown on an equipped soul but once another soul is equipped the level transfers (as do levels for the passive/active tree)") the character has one level again, raised by experience as above. Your primary and secondary souls show that level on their orbs in the inventory; a soul in the bag shows no number. Equip another soul and the level stays: your health, mana and the points you can spend in that soul's webs come from the same level. What each soul's webs hold stays that soul's own (reading, Jon's to confirm): equipping the Corpse at level 14 gives it 13 active and 7 passive points to spend, whatever the Creepy took.

The per-soul levels of E-2.223 (each soul its own level and experience, a new soul starting at half your best, the secondary earning half) are off: `Slime.SoulLevels` defaults to 0 and the code stays behind it at 1 until it is removed. The D-2.16 memo's section 3 and Jon's answers of 2026-10-12 are superseded by this ruling. A saved character holds one level, which is now simply the character's.

For engineers: `Level` is `ReplicatedUsing = OnRep_Level`, which broadcasts `OnSoulLevelsChanged`, as the authority does at every level change, so a joiner's inventory orbs follow a level-up. `GetSoulLevel` returns the character level while the switch is 0. Held by `SandboxARPG.Progression.SoulLevels.OffByDefault`.

## Dying

Death costs a tenth of the experience you had gathered toward the next level, rounded to the nearest point, and never a level: at 60 of 200 you lose 6 and stand at 54. With nothing gathered you lose nothing. Your screen dims with "You died", the points lost, and a three-second count, then you are back at the start of the level with full health and mana and everything you carried. The share is a placeholder from the design memo; where you come back is the level's start until the town exists.

Since E-2.46 the death screen ends in a choice rather than a timer: after the countdown, two buttons, **Checkpoint** and **Town**. Checkpoint puts you at the start of the zone you died in, the entrance you came in through, or the forest's start if you never left it; Town puts you at the town's gate from the forest. You stay dead until you choose. Either way you come back with full health and mana.

## The numbers right now

Placeholders from the memo, to be tuned in play. They live in a data table and on the soul assets, not in code.

| Value | Placeholder |
|---|---|
| Character base health | 100 |
| Character health growth per level | 10 |
| Character base mana | 50 |
| Character mana growth per level | 5 |
| Creepy soul health growth per level | 5 |
| Creepy soul mana growth per level | 2 |
| Experience per field monster kill | 20 |
| Experience to leave level L | 100 × L |
| Level cap | 50 |
| Experience lost on death | 10% of progress toward the next level |
| Corpse soul growth | 0 (not set yet) |

Worked example at level 10 with the Creepy as primary and nothing in the secondary slot: health 100 + (10 + 5) × 9 = 235, mana 50 + (5 + 2) × 9 = 113.

## What you see

You spawn with full health and mana at level 1, so the orbs on the [HUD](hud.md) are full from the start. Above the ability bar a thin gold bar fills with your experience and a number beside it shows your level; both move only after the server has confirmed the kill. Equipping or removing a soul at level 1 changes nothing. At higher levels the maxima move with your souls.

Field monsters are not on this system. Their health, mana and defense are rows on the monster's own data ([Field monsters](field-monsters.md)).

## The skill tree

Each soul carries one tree with two halves. The **skill region** is live while the soul is your primary and holds its four moves and the nodes that change them; the **passive region** is live while the soul is your secondary and holds defence, sustain and movement. Since the passive-trees pass of 2026-09-26 (E-2.102 to E-2.109, CT-2.20) both trees are complete on paper: 26 Creepy nodes and 27 Corpse nodes. Since the tree-verbs pass of 2026-09-27 (E-2.123 to E-2.125, CT-2.37) every node has its rule built: the five that waited on the control ailments (Reeking Shroud, Sure Footed, Heavy Bones, Grave Hands' slow, Molt's cleanse) run on the new family, Still Hunter recovers cooldowns as well as mana, and the two passive-region actives have a clip and an icon.

**Points.** You get one skill point per level from level 2, one pool, spent on either tree (Jon's rule of 2026-09-26; the D-8.2 memo said one of each kind and Duilio decides). Level 1 has none: a fresh soul fires only its **basic attack** on the left button (Bite for the Creepy, Claw for the Corpse), always granted, never in the tree, drawn with one generic icon. **Every move of the kit unlocks by taking its node**, the first one included (Jon, 2026-09-28: "level one character should only have the basic attack available"; until then the first skill node came free with the soul), so your level-2 point opens Venom Rake or Grave Clutch and the rest follow from it. Field monsters are not bound by this: they have no tree and fire their moves as before (`Slime.MovesUnlockByNode`, on by default; 0 gives GDD 2.3 as written, the whole moveset on equip). The picker lists only what is unlocked; a locked move pressed by console is refused naming its node.

**Exclusive pairs.** Some nodes cannot be taken together (Long Claws and Frenzy, Quick Spit and Corrosive Spit, Wide Fork and Festering Rend, Clinging Shroud and Reeking Shroud, since E-2.121): with one taken the other reads "Cannot go with ..." on the screen, and a respec of the first frees the second.

**What nodes do.** A node with numbers changes your attributes while its soul sits in the slot (Bone, Chitin, Thick Hide, Marrow Reserve, Slow Blood, Shamble, which now moves your walk speed). A node with overrides changes a move's numbers or shape while allocated (Long Claws, Frenzy, Quick Spit, Corrosive Spit, Wide Fork, Festering Rend, Clinging Shroud, Skittering; Restless Marrow, Deep Splinter, Both Hands, Bone Choir's decay). A node with a verb acts on an event: a landed claw (Marrow Claws, Tear, Buried Splinters), a fracture (Shrapnel, Brittle Bone, Bone Choir), a hit on you (Caustic Blood, Ossuary), a kill (Marrow Tithe, Grave Dust, Rot Feeder, Carrion), a health threshold (Rigor, Molt), standing still (Still Hunter's mana half), an enemy near you (Festering Shroud's contact stack, Miasma), Bone Ward starting (Warding Bones), the hands landing (Rising Dead leaves them in the ground), or the hit that would kill you (Unfinished; Hive Heart defers half of every hit and shrugs poison; the deferred half is paid back over four seconds as hits of its own that skip mitigation, since the half was mitigated when it was withheld, E-2.134). Skitter and Lurch are moves the passive region grants outside the primary's kit; they show in the picker with their own icons while their node is taken, and play the body's dash clip (the body is another soul's while they are live, so each soul asset carries one dash clip for any node-granted dash).

**Poison** is the Creepy's ailment (E-2.109, on the D-3.5 memo): every application is its own stack with its own clock, ticking through the same damage path as a hit with no roll and no crit; one attacker holds at most five on one target, a sixth replacing the oldest; Rend copies the target's stacks with their remaining time, Festering Rend refreshes them instead, Carrion spreads a dying carrier's, Virulence and Slow Venom change your cap, duration and tick. The numbers are `DT_CombatRules` rows and the move rows.

The tree screen (P) shows one region per tab, node icons on the move nodes, the point pool, and Respec for testing. Spending is pick then confirm (E-2.137): click every node you want (each turns amber, and nodes those picks open up light as available), the points line shows how many are picked, then Confirm spends them all in one go, or Cancel drops them. Click a picked node again to drop it; a pick that a later pick depends on stays until that one is dropped. The server checks the picks in the order you made them and takes all of them or none. In respec mode the line under a node's detail says why a clicked node cannot be given back (another taken node still needs it), and after Confirm or Allocate it ends on the node's real state (E-2.129). Everything here is provisional on D-8.2, D-3.5 and, for the control verbs, D-3.7.

## Regeneration

Since E-2.45 health and mana come back on their own. Once a second the server adds each character's regeneration rate to the current value, up to the maximum, and never while the character is dead. The base health rate is the `BaseHealthRegen` row of the character rules table (0). Since E-2.302 (2026-11-14) the base mana rate is a share of your maximum mana instead of a flat 2: 4 % of maximum mana a second (the `BaseManaRegenShare` row, 0.04), so a level-10 Corpse with 95 mana gets 3.8 a second, and a gem line of maximum mana raises regeneration too. A gem line such as Mana regeneration or a self-buff such as Bone Ward adds its flat amount on top. The design memo says characters have no base regeneration at all, so both rows are a playtest placeholder and the memo's answer is 0 in both.

## For testers

Kills raise the level on their own; two console commands on the host shortcut it:

- `Slime.SetLevel 10` sets the local player's level, clears experience and fills health and mana. Add a pawn name at the end to set another player's.
- `Slime.AddXP 250` awards experience with any level-ups it pays for, and logs the result. Same optional pawn name.
- Every kill logs `XP: <pawn> +20 for <monster> (L1 20/100)`; every death logs `<pawn>: died; lost 6 XP (L2 54/200); respawn choice open in 3.0 s` and the choice `respawn: <pawn> at Zone1/FromTown (checkpoint)`.
- `Slime.ShowAttributes` shows the resulting maxima on every monster.
- Skill tree: `Slime.SetLevel 4` gives three points of the one pool; `P` opens the screen; allocate Thick Hide with the Creepy secondary and `Slime.ShowAttributes` shows Armour 40. The host log prints `SkillTree: <pawn> allocated <soul>/<node> (points left N)` or `refused ...: <reason>`. Without the screen: `Slime.AllocateNode DA_Soul_Creepy ThickHide` allocates through the same rule the click reaches (a pawn name third for another player), `Slime.ShowTree` lists every node of every held soul as allocated, available or locked with the reason, `Slime.EquipSoul DA_Soul_Corpse secondary` fills the secondary slot, and `Slime.UseMove CreepySkitter` fires a node-granted move. All authority only, compiled out of Shipping.
- Regeneration: `Slime.SetAttribute Mana 0` and watch the orb climb 4 % of maximum mana per second (`BaseManaRegenShare`); equip a gem with a Mana regeneration line and it climbs faster.

The table `DT_CharacterRules` must exist under `Content/Data`; if it is missing, the log warns and every base value falls back to zero.

## What is waiting on design

- The decision itself (D-2.2): whether base stats come from the character, the soul, or both.
- The experience numbers: reward per kill, the curve, whether a cap exists. (Whether experience is shared in a group was decided by Jon on 2026-12-08, above.)
- Ability points per level and what they buy (D-8.2).
- Whether a level-up heals.
- How soul upgrades (D-4.1) interact with growth without counting it twice.

## For engineers

`Source/SandboxARPG/Progression/ProgressionComponent.*` on the player pawn: a replicated `Level` and `RecomputeVitals`, run on the authority at possession, on every soul slot change and on every level change; it derives only for player-controlled pawns. `Progression/CharacterRules.*` reads `DT_CharacterRules` by row name through a config path in `DefaultGame.ini`, the same pattern as the combat rules table. Growth rows are `HealthGrowth` and `ManaGrowth` on `USoulDefinition`. The write goes through `UMonsterAbilitySystemComponent::SetVitalMaxima`, so the GAS surface stays inside the wrapper. The tree is `Progression/SoulTree.*` (the node row, `FSoulTreeNode`, and read helpers), `Progression/SoulTreeComponent.*` on the pawn (allocations per soul, replicated; points derived from the level; `RequestAllocate` and the validated server RPC; effects through `ApplyModifierSet` while the soul is slotted), `UI/SkillTreeScreen.*` (the screen, C++ UMG) and `AMonsterHUD::ToggleSkillTree`. A soul names its table in `USoulDefinition::Tree`. Regeneration is `InitRegen` (the base health rate and, since E-2.302, the `BaseManaRegenShare` row, seeded by `RecomputeVitals` for players only) and a one-second timer, `TickRegen`, both on `UMonsterAbilitySystemComponent`; it reads the current `HealthRegen` and `ManaRegen` attributes (the mana rate is `EvaluateManaRegen`: the flat `ManaRegen` attribute + share x live `MaxMana`) and writes the vitals' base values like every other vital write. `Progression/ProgressionConsoleCommands.cpp` holds `Slime.SetLevel`, compiled out of Shipping.

## Ability levels (E-2.301, 2026-11-14)

Every ability has a level, 1 to 20, worth 8 % damage a level on its own hits. The character level sets two things about it: the floor every ability stands at (1, plus one for every ten character levels) and the most any ability may reach (level 11 at character level 20, then one level per eight character levels). A soul's stage raises the level of the main ability you pick at the soul-keeper, and of a secondary from stage IV; see [The soul-keeper](soul-keeper.md). The numbers are placeholders (the register's `ability levels` row).

Since E-2.302 (2026-11-14) an ability also costs more mana as it levels: 5 % more a level above 1 (level 2 costs x1.05, level 11 x1.50, level 20 x1.95), so Bone Spear's 14 is 14.7 at level 2. Only the press cost moves; channel and upkeep costs do not.

For engineers: `FAbilityLevelRules` and `UAbilityLevelTable` in `Source/SandboxARPG/Progression/AbilityLevelRules.*`; `UProgressionComponent::GetAbilityLevel` reads `GetLevel()` (the character level) and the soul's keeper entry. The cost is the `CostFactor` column of `Data/DT_AbilityLevels.csv` (`FAbilityLevelRules::EvaluateCostFactor`), applied to `ManaCost` in `USoulWebComponent::ResolveMove` for a player's pawn after the max-mana-share cost and before the cost-less lines, off with `Slime.AbilityLevels 0`. Test `SandboxARPG.Progression.LevelScale.CostPerAbilityLevel`.

## Your level scales your damage (E-2.302, 2026-11-14)

Your own hits grow with your character level: x1.092 a level up to level 20, then x1.042 a level, to level 100 (x1.42 at level 5, x2.21 at 10, x5.32 at 20, x5.55 at 21). Monsters' life and damage grow with their level too, so a monster of your own level takes about the same number of hits at level 20 as at level 5 (about 5 for a Normal, 14 for an Elite and 16 for a lair Elite with an unspecialised ability and gems of the zone's tier). It applies to the base of the hit (the move's damage and your flat lines) beside the ability level's factor; your minions, thorns and monsters do not take it. See [Combat](combat.md). The numbers are placeholders (the register's `ability levels` row).

For engineers: `Data/DT_LevelScale.csv` (rows `1` to `100`, `DamageFactor`), written by `python scripts/gen_level_scale.py` (`--check` compares) and made into `Content/Data/DT_LevelScale` by `scripts/editor/make_level_scale_table.py`; config `LevelScaleTable` on `[/Script/SandboxARPG.AbilityLevelTable]`; `FAbilityLevelRules::EvaluateLevelScale` (a level past the top holds the top row, an empty table x1) and `UMonsterAbilitySystemComponent::EvaluateHitLevelScale` under the gate of `EvaluateHitAbilityLevel` plus not thorns. Switch `Slime.LevelScale` (default 1). Log `Hit: <pawn>'s <row> is at character level N: its base xF (level scale)`. Tests `SandboxARPG.Progression.LevelScale.*`.
