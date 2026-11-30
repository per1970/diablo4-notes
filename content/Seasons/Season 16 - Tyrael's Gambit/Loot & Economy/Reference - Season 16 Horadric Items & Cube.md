---
title: Reference - Season 16 Horadric Items & Cube
description: Horadric items in Diablo IV patch 3.3.0 (Season 16) — what the new Legendary class does, the Horadric Transmutation recipe, the Armor/Weapon affix split, every class's rewritten Seal affix, and the Damage Reduction fix that ended PTR's 100%-DR Barbarian.
tags:
  - diablo4
  - season16
  - horadric
  - crafting
  - talisman
season: 16
expansion: Lord of Hatred
publish: true
draft: false
date: 2026-11-29
last_refreshed: 2026-11-29
confidence: mixed
sources_checked:
  - Blizzard News 3.3.0 patch notes (text supplied 2026-11-29)
  - Blizzard News S16 announcement 24316979 (fetched 2026-11-29)
---

> [!info] Horadric items — the season's gear system
> A new Legendary class dropping from the Úllo Sar, carrying affixes that key off a named Talisman set. Jewellery versions **count as one more piece of that set**; armour and weapon versions add a bonus gated behind having a 2-piece. Since the PTR the affix pool has been split into Armor and Weapon categories, and every class's existing Seal affix has been rewritten — most of them converted from additive `+7-10% Damage while X` to multiplicative `+7-10%[x]` on a *different* condition.

## What Horadric items are

| Property | Detail |
|---|---|
| Source | Úllo Sar death cult, the season's antagonists. 3.3.0 **increases the Horadric item drop rate** |
| Item class | Legendary |
| Jewellery affix | Increases the **set bonus count by 1** for one specific Talisman set. Unlike Seal of the Diamond Mind, you need only **1 charm equipped** from that set to receive its 2-piece bonus |
| Armour and weapon affix | Effect that activates at a **minimum of a 2-piece** bonus from a defined Talisman set — skill ranks, damage, defensive stats |
| Affix placement | Affixes now use a consistent sort order and appear **above** the item's base Legendary power |
| Pool split | Since the PTR, Horadric affixes are divided into **Armor** and **Weapon** categories. Blizzard's stated reason is to encourage choice and cap the impact of the strongest effects |
| Recycle rule | A 3-to-1 Cube recipe now **preserves the Horadric property** when all three inputs are Horadric items |

## Horadric Transmutation — the new recipe

The only new Cube recipe in 3.3.0, and the reason to bank Set Charms:

| Field | Value |
|---|---|
| Input | A Legendary |
| Output | The same item as a **Horadric item**, retaining all existing properties |
| Cost | **5 Set Charms** |
| Secondary function | Re-rolls the **affix range** on an item that is already Horadric |
| Restriction | Affix re-roll **does not function with Jewelry** |
| Why it matters | Deterministic: it converts what you already own rather than rolling a new drop, so a good base with a bad row is not a dead item |

> [!question] What the notes do not say
> Whether the 5 Set Charms are consumed per Transmutation, whether the recipe accepts Crafted, Mythic or already-modified items, and whether "re-rolls affix range" means a full re-roll of which affix you get or only the numeric value within the current roll. The wording supports the latter — but confirm on a spare item before using it on anything you care about.

## Every class's Seal affix, rewritten

The pattern is not a simple bucket swap. In most cases the **trigger condition changed too**, which moves which builds can use the item at all.

| Class | Seal | Before | Now |
|---|---|---|---|
| Barbarian | Arms of Arreat | +7–10% Damage when swapping weapons | **+7–10%[x] Vulnerable Damage** |
| Barbarian | Bul-Kathos Pride | +5–12% Damage while Call of the Ancients is active | **+7–10%[x] Direct Damage** |
| Barbarian | Berserker's Crucible | +7–10% Damage while Berserking | **+7–10%[x] Elite damage** |
| Druid | Might of the Den Mother | +7–10% Damage while Berserking | **+7–10%[x]** Damage while Berserking |
| Druid | Song of the Old Mountain | +7–10% Damage while Fortified | **+7–10%[x] Damage while Healthy** |
| Necromancer | Word of the Blood Binder | +7–10% Damage for 4s after picking up a Blood Orb | **+7–10%[x] Damage while Healthy** |
| Necromancer | Radament's Desecration | +7–10% Damage against Cursed enemies | **+7–10%[x] Damage to Crowd Controlled enemies** |
| Paladin | Cathan's Dauntless Faith | +7–10% Damage to Weakened enemies | **+7–10%[x]** Damage to Weakened enemies |
| Rogue | Way of the Blurring Blade — Seal of Serration | +7–10% Critical Strike Damage | **+7–10%[x]** Critical Strike Damage |
| Rogue | Way of the Blurring Blade — Seal of Cruelty | +7–10% Damage to Nearby enemies | **+7–10%[x] Damage to Close enemies** |
| Rogue | Applied Alchemy | +7–10% Damage to Crowd Controlled enemies | **+7–10%[x]** Damage to Crowd Controlled enemies |
| Sorcerer | Habacalva's Cauldron | +7–10% Damage to Burning enemies | **+7–10%[x] Damage over Time** |
| Warlock | Flesh of Abaddon | +7–10% Demonform Damage Bonus | **+7–10%[x]** Demonform Damage Bonus |
| Warlock | Shadow of Harash | +7–10% Damage while in Shadowform | **+7–10%[x]** Damage while in Shadowform |

- **Spiritborn has no Seal in this list.** Whether that is a gap in the notes or a deliberate absence is not stated.
- One Druid affix is not a rewrite at all: the **Rampage duration** affix is **replaced** by **'of Stoicism'**, granting increased Damage Reduction per stack of Stoicism.
- Two tooltips were corrected without a number change: the Necromancer **Bone Skill Damage** affix now states that its bonus is multiplicative, and the Rogue **Damage from Behind** affix now identifies the listed value as Damage.

## Set-fragment affixes also rewritten

The notes list these under Horadric Affixes. They read like base Talisman-set affixes rather than Horadric-only rolls — see the flag below.

| Set | Affix | Before | Now |
|---|---|---|---|
| Red Wolf Moon (5-piece) | Of Lupine Protection | +10–17% Armor while in Werewolf form | **+11–15% Damage Reduction while Healthy** |
| Nafain's Bestiary | Of the Raven | +3 to Ravens | **Ravens passively attack 70–100% faster** |
| Nafain's Bestiary | Of the Wolf | +3 to Wolves | **Wolves gain 1–2 additional charges** |
| Nafain's Bestiary | Of the Vine → renamed **Of the Pack** | +3 to Vine Creeper | **+1–2.5% Damage Reduction per Companion** |
| Den Mother | Of Ursine Protection | +10–17% Armor while in Werebear form | **+11–15% Damage Reduction** |

> [!warning] Ambiguous scope
> These five are filed under "Horadric Affixes" but the names are those of the Druid Talisman sets' own affixes. Whether the rewrite applies to every copy of the affix, or only to copies rolled on Horadric items, is **not stated**. Check an existing charm before assuming your Red Wolf Moon charmed armour changed.

## Damage Reduction: additive → inverse multiplicative

The PTR story that drove this patch's most consequential defensive change:

| Source changed | Type |
|---|---|
| Battle Fervor's Aspect | Aspect |
| Berserker's Crucible | Charm Set |
| Damage Reduction While Berserking | Horadric Affix |

Blizzard, verbatim: "These changes were made to address an issue where Barbarians could achieve 100% Damage Reduction in PTR."

All three now combine **inverse multiplicatively** rather than additively. The practical consequence is the one that matters: three 40% sources no longer sum to 120% and cap out at immunity — they multiply to roughly 78% reduction. Any Barbarian plan built on the PTR's additive stack is dead.

## Bug fixes

| Fix | Effect |
|---|---|
| Song of the Old Mountain affix | Did not increase Petrify duration, and did not stack correctly across multiple items |
| Rush of the Red Wolf Moon affix | **Increased** rather than reduced the time to trigger Feral Rage. Trigger time now has a **1-second minimum** |
| Druid Horadric damage vs Crowd Controlled | Bonus was not applied correctly |
| Necromancer Horadric Movement Speed during Quintessence | Did not stack or update correctly |
| Paladin Horadric affix, damage to Weakened enemies | Bonus was not applied at all |
| Warlock Horadric Dominance Generation | Multiple sources did not stack correctly |
| Horadric quality | Could incorrectly add **Legendary Aspect ranks** |

## Open questions

- **What is a Horadric Gem?** The War Plans update mentions the Master Mercer vendor now has "a greater chance to get Horadric Gems". No section of the 3.3.0 notes defines the item.
- **Do Horadric affixes stack with the Talisman set bonus they reference, or replace it?** Nothing states the interaction for an item that already sits inside the set.
- **Does the Armor/Weapon split mean one item cannot hold both categories?** The notes say the pool is split to "limit the impact of some of the more powerful effects" but do not state a per-item cap.
- **Jewellery Transmutation.** "Affix re-roll does not function with Jewelry" implies jewellery *can* be transmuted but cannot have its range rerolled. Not confirmed.

## Sources

- [Blizzard News — Diablo IV Patch Notes, 3.3.0 Build #74415](https://news.blizzard.com/en-us/article/24316980/diablo-iv-patch-notes) — the Horadric Items section, Seal affixes, set-fragment affixes, Damage Reduction change and bug fixes
- [Blizzard News — Advance the War Against Death in Season of Tyrael's Gambit](https://news.blizzard.com/en-us/article/24316979/advance-the-war-against-death-in-season-of-tyraels-gambit) — "Supercharge Talisman Sets with Horadric Items": the jewellery set-count rule, the 2-piece gate, and the PTR split into Weapon and Armor

---

← Back to [[Seasons/Season 16 - Tyrael's Gambit/index|Season 16 Index]]
