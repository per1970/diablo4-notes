---
title: Vault Changelog
description: Tracking additions and updates to the D4 knowledge vault.
tags:
  - diablo4
  - vault-meta
  - changelog
publish: true
date: 2026-09-16
---

# Vault Changelog

## 2026-12-06

- **Updated:** both farming notes against **three videos**. **Rob2628's live run to Paragon 300 in ~69 hours** (2026-12-06) is the first post-launch paragon measurement the vault has, and it contradicts the note it lands in: Helltide kill-farming, not Undercity, with the +100% kill-XP tree bonus load-bearing. Recorded as a head-to-head against wudijo's pre-launch "kills are a rounding error next to globes" — the globe nerf is what flips it. Added the implied **0.84 b/h** against the sheet's 1.5–2 b/h, and the tell that **58 b ÷ 37 h = 1.57 b/h** — the pre-launch rates match the old season's pace, not this one's.
- **Added:** the **Pit → Splinter → Hellfire Torch** economy to the farming note (Mekuna, 2026-12-03, live). `Cursed Merchant` sells any Splinter for **666 Artificer's Stones**; Stones scale **+1 per 5 Pit tiers** (checked against his stated values and they match); `Choron's Wager` nets **+15** a run; so **~1,000 Stones/h ≈ 40 minutes per Splinter and ~2 hours per Torch** at Pit 100. His "two Splinters an hour" corrected to the **1.5** his own numbers give.
- **Corrected:** the farming note's Splinter row, which read "may no longer exist in S16". They exist, with three sources and a colour mapping (Terror/Diablo, Destruction/Baal, Hatred/Mephisto), and the conversion is a Cube recipe — three Splinters, one of each, into **Wirt's Lucky Coin**.
- **Added:** two traps to the farming note. The **Gilded Coast fountain consumes your Wirt's Lucky Coin and returns nothing** — red portal only, roughly two hours of farming lost. And **Wirt's Lucky Coin is not the Lucky/Luckier/Luckiest Coin questline** behind the Sack of Ill Trinkets; same name, no relation, and the leveling note already documents the other one.
- **Added:** wudijo's 2026-12-03 numbers the note was missing — Iconic craft **1:9 Rogue → 1:11 Barbarian**, **2–3 M gem fragments per T12 escalation floor 3** against **25 M per Flawless Horadric** (~10–12 runs a gem), the `Infernal Deception` Horde-to-Superior-Key line, and the crafted-tag change spelled out as "persists if any crafted item is in the recipe", which is why the 3:1 laundering no longer works. Three conflicts published unresolved rather than resolved: Seal vendor price **13 M vs 30 M**, `Refuge of the Lost` **Skovos vs Scosglen**, and whether seasonal rep exists at all.
- **Note:** wudijo's 2026-12-03 video is uploaded post-launch but **recorded pre-launch** — he closes by promising a follow-up "once the season is live" and reasons from the PTR throughout. Both notes say so rather than letting the timestamp pass as verification.
- **Note:** Rob2628's ear-derived node names were checked against the census instead of transcribed. `Bursting Brutes` is **Bursting Brood**, `Gregoras Gambit` is **Grigoire's Gambit**, `Hell's Prize` is real and opens 666-Cinder chests, and `Duriel's Invasion` really does replace a Blood Maiden summon. All four confirmed in the census — independent corroboration of the route, which is why the 69-hour figure is worth trusting more than a single playtime counter normally would be.
- **Corrected:** the systems note's "nothing states whether Splinters are still obtainable elsewhere" — answered, with the three sources cited. And **Mekuna** added to `sources.yaml`.
- **Added:** the **18 War Plans Tactics nodes** to the activity-tree census, each with its rank cap and effect text. This closes the last of the five handover items — all five are now closed in writing. The cap is **not** uniform: **16 nodes cap at rank 3**, but `Escalation Dungeons` and `Greater Helltide` cap at **rank 1**. Against a 12-point budget the maximum spend is 16 × 3 + 2 × 1 = **50 ranks**, so the budget is always a selection and no branch can be maxed.
- **Corrected:** the systems note's "Cap per node — 3 points, so 12 points fill exactly four nodes". True for the 16 ranked nodes; false for the two add-ons, which take one point each and cannot be ranked further.
- **Note:** the database prints one percentage per Tactics node — 200% for the six activity and seven reward nodes, 300% for Jewelry, Weapon and Armor. Read against the vault's 200/400/600 ladder that is the **first-rank** value, which makes the 300 group climb 300/600/900% — a higher ladder no page states, marked as inference in the note.
- **Note:** the ninth page against the original eight-page fetch ceiling, spent on `/database/war-plans/war-plan-tactics` with approval.

## 2026-12-03

- **Added:** Reference - Season 16 Activity Trees (node census) (`draft: true`) — all **100** nodes of the seven War Plans activity trees at patch 3.3.0 (Whispers 14, Nightmare Dungeons 13, Helltide 17, Undercity 11, Lair Bosses 17, Hordes 15, Pit 13), each with max rank, exclusive-choice partner and the database's tooltip text, plus the ten exclusive-choice groups in one table and a cell-by-cell diff against the seven-tier route table.
- **Note:** Four of the five open items close. `Bursting Brood` exists (Helltide, 1 point, Maggots and Pangs of Duriel drop Boss Trophies). `Finely Tuned` exists (Undercity, 1 point, Tuning Prisms at max Attunement). `Ultimate Nemesis` exists and its tooltip names the toll: **3 Superior Lair Keys**, +5 Monster Power inside, 10 Hoard Chests of loot on the kill, gated behind clearing the Greater Nemesis Lair. Every one of the 100 activity nodes is `max. rank 1` — a 7-point tree buys exactly 7 nodes, and the "cap 3 per node" rule is Tactics-only.
- **Note:** The fifth stays open. Tactics add-on max rank needs the `/war-plan-tactics` database page, which was the ninth fetch against an eight-page ceiling; listed with the in-game check instead of fetched.
- **Note:** Three live-note discrepancies found while writing the census, and deliberately left out of that commit (fixed in the publication entry below): the route table's Undercity tier-7 `Pathfinder` is `Thief's Gambit` in the 3.3.0 tree (and the caps disagree — "max +4" against "equal to your current base Attunement"); the Helltide warning counts five exclusive nodes when the database flags seven and `Crimson Scent` is missing from the list; and `Cursed Machines` is a mechanic under `Cursed Offerings`, not a node. Also flagged: the systems note's "wudijo's setups are still in draft" sentence is now stale, since that flag was cleared in the working tree the same day.
- **Note:** Single source — d4guides.gg's War Plans database, whose seven tree pages all self-date `Patch 3.3.0 Updated: Dec 1, 2026`. One source cannot be `confirmed`, so the note carries `confidence: community-consensus`. Nothing verified in-game; the two inferred exclusive groups and the Altar-of-Avarice prerequisite are marked `[!question]` with the in-game check named.
- **Corrected:** the census itself, before publishing — the route table's **Reward** column *is* the Tree of Whispers tree, not a branch it omits. Totals move from 41-of-42 cells and 44 nodes omitted to **47 of 49 cells** and **53 of 100 nodes** omitted, the Whispers row gains its own omissions list, the Undercity's count goes 4 → 5 (`Pathfinder` names no node, so it covers none), and **Chaotic Fervor** joins Pathfinder as a cell naming a node the tree does not have — the tree has `Chaotic Favor`. Caught by re-reading the route table against the tree instead of trusting the first pass.
- **Published:** cleared `draft:` on the census and on wudijo's War Plans setups, added hub bullets for both under Endgame Systems, and fixed the three discrepancies the census recorded against the systems note — all in one commit, so no live note ever links a draft. The fixes: Helltide's exclusivity restated as **seven** flagged nodes in two pairs plus one three-way with **Crimson Scent** named; **Bursting Brood** placed as a real 1-point Helltide node; **Pathfinder → Thief's Gambit** with the cap caveat ("base Attunement", not a flat +4); **Finely Tuned** confirmed present on an 11-node Undercity tree; and **Cursed Machines** marked a mechanic under `Cursed Offerings` rather than a node. The systems note also drops its now-false "wudijo's setups are still in draft" line and links both new notes.

## 2026-12-01

- **Added:** Reference - Season 16 Farming Sources (`draft: true`) — the `S16 How to farm EVERYTHING` tab in full: sourcing for Horadric items, keys, tributes, Aspects, Mythics and the Spark economy, every crafting material, gems, gold, runes and target-farmable Uniques; plus the Corrupted Roots zone map and the escalation loot multipliers (×2/×3/×4).
- **Published:** cleared `draft: true` on Reference - Season 16 Farming Sources after the user read it, and added its hub bullet under Loot & Economy in the same commit. With that, all four Season 16 source tabs the vault uses are live: `S16 LevelingParagon` (leveling note), `S16 War Plans` (systems note), `S16 How to farm EVERYTHING` (farming note), plus the video behind them.
- **Updated:** Reference - Season 16 Systems & War Plans — added the seven-tier node layout for all six activity trees and the reward nodes (`S16 War Plans` tab), which the patch-notes text never contained; it is the table that shows Jade Epiphany sitting at Undercity point 1. Also records where the sheet disagrees with the notes' Last Gasp/Finely Tuned swap.
- **Added:** Reference - Season 16 Paragon Farming (`draft: true`) — paragon XP/h for Undercity (~1.5–2 b/h) against Hellwyrm farming (~1–1.5 b/h), the P279/P300 totals (29 b / 58 b, so the last 21 levels are half the grind), Hellwyrm spawn rules (fixed spots, 50%+ threat, 10 s global cooldown, no despawn while solo), per-zone spot density, and why Season 16's +100% kill-XP boon is not Season 15's splinter.
- **Updated:** Guide - Season 16 Leveling 1-70 — re-ranked the three routes on wudijo's target times (Undercity 1.5–2.5 h, War Plans XP 2.5–3 h, Hellwyrm 2–3 h), added the XP-globe rule as its own section, replaced the four-node Undercity unlock with the measured three-run/one-point version, added the gold-and-vendors and Lucky Coin sections, and quantified the Normal→Hard jump at +75% XP.
- **Updated:** Guide - Season 16 Leveling 1-70 — three corrections against the previous text: Jade Epiphany costs **1** War Plans point, not 4; the Hellwyrm route is **demoted** from highest ceiling after wudijo reports the Season 15 nerf; and the two caption-derived node names (`Wretched Vermin`, `Fall of the Fell`) are confirmed in the author's own tree table.
- **Note:** Both writes rest on one new source pair — wudijo's 2026-11-30 leveling video and his public Season 16 compendium sheet (updated 2026-11-29, read via XLSX export, tabs `S16 LevelingParagon` and `S16 War Plans`). Nothing is verified in-game; Season 16 launches 2026-12-01 18:30 CET, after this batch.
- **Published:** cleared `draft: true` on Reference - Season 16 Paragon Farming after the user read it, and added its inbound links in the same commit — a hub bullet under Endgame Systems, a link from the leveling note's level-70 checklist row and its cross-links, and the hub's "A measured leveling route" claim updated from six unresolved items to nine.
- **Note:** The leveling-note edit, the hub edits and the new note sit in one commit, so the push that publishes the paragon note publishes all three at once. That is the intended ordering — no live note ever linked a draft — but it means the leveling-note corrections reach the site in the same deploy rather than earlier.
- **Note:** wudijo's two sheet tabs contradict each other on Helltide node order (Hellmouth at pick 1 and Wretched Vermin at pick 3 in `S16 War Plans`; "Rank 1: Wretched Vermin" in `S16 LevelingParagon`). Recorded as unresolved in the note rather than guessed.

## 2026-11-30

- **Added:** Guide - Season 16 Leveling 1-70 (three War Plans paths to 70 from Cliptis's 2026-11-30 video and the two guides dated 2026-11-29 — War Plans, Helltide Maggots, Undercity Jade Epiphany — plus the expansion-free fallback, the chest-XP rule that reconciles the guides, the level-70 Pit gate, and six claims left marked unresolved)
- **Published:** cleared `draft: true` on the leveling note and linked it from the Season 16 hub; the hub's "no leveling route exists" line replaced with the pre-launch caveat.

## 2026-11-29

- **Added:** Season 16 folder scaffold (`Seasons/Season 16 - Tyrael's Gambit/`) with hub index — Season of Tyrael's Gambit, patch 3.3.0 build 74415, launches 2026-12-01 18:30 CET (9:30 a.m. PT), pre-download Nov 30. S15 rolled to Previous Season.
- **Added:** Reference - Season 16 Class Changes 3.3.0 (all eight classes before→after; Druid tag-inheritance removal and the Resolve/Fortify split; gear, Aspect, Unique and Talisman deltas; seven damaged lines in Blizzard's own text flagged rather than repaired)
- **Added:** Reference - Season 16 Horadric Items & Cube (Horadric Transmutation at 5 Set Charms, the Armor/Weapon affix split, fourteen Seal rewrites across seven classes, five set-fragment rewrites, and the additive→inverse-multiplicative Damage Reduction change that ended PTR's 100%-DR Barbarian)
- **Added:** Reference - Season 16 Systems & War Plans (War Plans Tactics, Tyrael's Boons, Marks of Wisdom, every retuned Lair Boss / Undercity / Pit / Whisper node, the Helltide schedule rebuild, Season 15 carry-forward, seasonal ranks)
- **Reverted:** Root `index.md` — the Current Season → Season 16 switch was pushed while the S16 hub was still `draft: true`, which published a 404 link from the home page. The hub link stays on Season 15 until the S16 drafts are cleared, then the switch goes in as one edit.
- **Updated:** `~/.hermes/scripts/d4/schema.json` — `current_season` 15 → 16 (machine contract only; publishes nothing)
- **Note:** All four Season 16 notes ship with `draft: true`. They were written ~36 hours before launch from Blizzard's published notes; nothing is verified in-game, and every note carries `confidence: mixed` for that reason.
- **Note:** The vault's Season 15 record stops at 3.2.1. The live build on 2026-11-29 is reported as 3.2.4, so patches 3.2.2 through 3.2.4 are undocumented here.

## 2026-09-16

- **Added:** Season 15 folder scaffold (`Seasons/Season 15 - Hell's Legacy/`) with a hub index — Season of Hell's Legacy, patch 3.2.1 build 73552, launched 2026-09-15. S14 rolled to Previous Season.
- **Added:** Guide - Season 15 Leveling 1-70 (War-Plan Helltide 1–24 → Undercity Jade Epiphany to 70, the 3.2.1 Helltide-opening nerf, starter picks; Maxroll has no S15 route yet)
- **Added:** Guide - Season 15 Tier List & Starters (Maxroll / Icy Veins / Mobalytics / Rob2628 side by side, all disagreements named, class-level-vs-build-level methodology gap)
- **Added:** Reference - Season 15 Class Changes 3.2.1 (all eight classes quantified; core stat scalar Barbarian 1.1 → 0.8, Druid/Necro/Paladin/Sorcerer 1.25 → 1.625; item, drop-rate and economy deltas; the four documented PTR-versus-launch reversals)
- **Added:** Guide - Season 15 War Plans & Progression (account-wide shared reputation, node priorities still valid from S13/S14, first-week activity order, Pit T150 1800% → 2700%, Tower unchanged, Whispers gold ≈35M → ≈100M at Torment XII)
- **Added:** Guide - Season 15 Prime Evils & Splinter Lanes (Diablo/Baal/Mephisto encounters and locations, the Splinter of Evil choice, per-lane activity amplification, named reputation nodes)
- **Added:** Guide - Season 15 Waking Nightmares (three dungeon types, ~1 min overworld portals, brazier-based difficulty; the season's least-documented system, confidence: speculation)
- **Added:** Reference - Season 15 New Systems (Rebirth, Horadric Post, all nine Legacy Uniques, 16 new Unique Charms, the shadow-dropped Runewords that appear in no patch note)
- **Added:** Reference - Season 15 Soul Splinters (all eight splinters with boons and drawbacks, max 3 in jewellery, Amalgamation, and the upgrade costs that are unpublished everywhere)
- **Added:** Guide - Season 15 Mythic Crafting & Loot Economy (three Mythic routes, Upgrade Direct 1:1, Iconic Mythic launch reversal, 3.2.1 drop-rate changes, gem/fragment cost cuts, sell-versus-salvage, SSF still disabled)
- **Updated:** `Templates/Diablo 4 Note.md` — season 15 / season15 tag
- **Fixed:** Root `index.md` — Current Season now points at Season 15, Season 14 moved to Archived
- **Note:** Season 15 content is day-2 data. Tier lists and the Waking Nightmares note carry a refresh due ≈2026-09-30.

## 2026-07-07

- **Updated:** Guide - Season 14 Horadric Cube Crafting — S14 stealth change: +All Skills on amulet guaranteed method (3x Adept's Prism), All Resistance force trick (2x Chromatic Prism), enchanter lock trick to protect GAs
- **Updated:** Guide - Season 14 Endgame Farming Meta — added Icy Veins Rupture+Helltide War Plan stacking strategy with full node list (Hellmouth, Writhe and Rot, Corrupted Roots, etc.), confirmed best simultaneous XP+key farm
- **Updated:** Guide - Season 14 Gem Fragment Farming — wudijo confirms ~2.5M fragments per Escalation NMD run, T2/T3 escalation scaling
- **Updated:** Reference - Season 14 General Tips & PSAs — new Mythic 3.0 System Problems section: drop rate nerfs (tributes ~30%, bosses nerfed), Rank 1 HC SSF testimony (9 Fragments from 100 keys), Resplendent Spark dead-end, Crafted mythic pool confusion, Iconic mythics only from Blacksmith

## 2026-07-06

- **Added:** Guide - Season 14 Gold Farming (overlapping ruptures as new gold king, Hordes direct gold, sell-vs-salvage for S14, War Plan setup, optimal gold loop)
- **Added:** Guide - Season 14 Echoing Hatred (wave-survival arena — access, Overwhelm mechanics, S14 changes, build tier list, strategy)
- **Updated:** Guide - Season 14 War Plans Best Nodes (P4wnyhof July 6 video — Pit Butcher discovery, Lair of Runes, Night Terrors cross-activity synergy, threat management, Hat Rotten Feast, quantified NMD reserves, Undercity Initiative vs Trials debate, Astaroth warning, per-activity final tree setups)
- **Fixed:** Guide - Season 14 War Plans Best Nodes — table rendering (separator column-count mismatches causing broken tables on web)
- **Fixed:** Guide - Season 14 War Plans Best Nodes — corrected all node names against Fextralife in-game data (22 errors): Greeves Gambit→Grigoire's Gambit, removed fake "Knight Penance", Amalgam of Rage→Dog of Astaroth, Writhe and Rote→Write and Rot, Bursting Blood→Bursting Brood, Finality Tune→Finely Tuned, Cthon/Chthon→Choron, Haste Mastery→Choron's Shortcut, Orb Thieves→Damned Thieves, Hat Rotten→Headrotten, complete Hordes table rewrite (community shorthand→real names)

## 2026-07-03

- **Added:** Guide - Season 14 Horadric Cube Crafting (Mythic crafting, Transfiguration, Tuning Prisms, all recipes, material farming)
- **Added:** Guide - Season 14 Gem Fragment Farming (S14 gem overhaul, NM Gem Reserve meta, Escalating NM Horadric chests, lossless conversion)
- **Added:** Guide - Season 14 Endgame Farming Meta (overlapping Rifts, Paragon 300 strategy, Realmwalker/Deathtoll loop, XP/hr comparison)
- **Added:** Reference - Season 14 General Tips & PSAs (undocumented changes, crafting traps, post-70 checklist, economy tricks — 20 tips)
- **Updated:** Guide - Season 14 War Plans Best Nodes (day 2-3 meta: Corrupted Roots loop, Branching Pathways, Meat Brothers mindcage engine, passive mythic farming, Pit/Hordes sections, Prankster nerf)
- **Restructured:** Moved all content into season-based folders (`Seasons/S14/`, `Seasons/S13/`) for season-aware left navigation
- **Added:** Root `index.md` as season-agnostic hub — links to current and archived seasons
- **Added:** `Mechanics/` folder for cross-season evergreen references (NMD affixes)
- **Moved:** All S13 notes from flat topic folders into `Seasons/Season 13 - Reckoning/`
- **Moved:** All S14 notes from flat topic folders into `Seasons/Season 14 - Death Awakening/`
- **Updated:** Quartz config `pageTitle` → "D4 Vault"
- **Updated:** S13 & S14 index pages with breadcrumb links back to hub

## 2026-07-02

- Added: S14 index page replacing S13 index (now archived)
- Archived: S13 index moved to "Diablo 4 - Season 13 Index (Archived)" — linked from S14 index
- Added: Guide - Season 14 Leveling 1-70 (Helltide Maggot farming, Undercity Jade Epiphany, group play, early setup checklist)
- Added: Guide - Season 14 War Plans Best Nodes (party sync, activity-by-activity rankings, leveling vs endgame priorities)
- Added: sources.yaml — source registry with 18 creators/sites and topic-to-source mapping
- Updated: Template with S14 tags, confidence/last_refreshed/sources_checked fields

## 2026-05-25

- **Added:** `Guide - Gear Crafting from Temis Vendors` (vendor map, full crafting pipeline, masterwork-before-temper trick, per-slot strategies)
- **Updated:** `Guide - War Plans Best Tree Nodes` (TP mechanics section, On the House node, nemesis reset tip)
- **Updated:** `Reference - Horadric Cube Recipes` (Forgotten Souls section, Cube Tips & Tricks with F4 hotkey + mod locking, corrected Upgrade to Unique recipe, expanded Aspect Farming with Opal Reserve/slot optimization, Masterwork Before Tempering section)
- **Updated:** `Reference - Horadric Cube Transfiguration` (Early-game transfiguration section)
- **Updated:** `Index` (added new note entry)

## 2026-05-22 (Batch 2)

- **Added:** `Advanced - Weapon Transfigure Gambling` (gamble-first GA weapon Transfigure method, Gem Strength chase, 333% benchmark, Entropic prism trap)
- **Added:** `Guide - Corrupted Roots NMD Farming` (shrine cycling, Gauntlet/Nemesis/Conviction stacking, escalation sigil variant, root farming)
- **Updated:** `Guide - Damage Multipliers and Affix Strategy` (Curio vendor boss/salvage caches, bottom Temis vendor breakdown)
- **Updated:** `Reference - Horadric Cube Recipes` (Aspect farming from Purveyor — roll 1H weapons, upgrade to legendary)
- **Updated:** `Index` (added 2 new entries)

## 2026-05-22 (Batch 1)

- **Added:** `Guide - Damage Multipliers and Affix Strategy` (damage buckets, Occultist lock technique, ring/glove/amulet crafting, Rahier mercenary)
- **Updated:** `Guide - Talisman Charms and Seals Perfecting` (Why Skill Ranks Are the #1 Damage Scaler section, fast reroll trick)
- **Updated:** `Paragon Board Strategy` (concrete Paladin Zeal legendary node example with numbers)
- **Updated:** `Guide - War Plans Best Tree Nodes` (major update: War Plan rerolls for Mythic quality, keys route, Profane Mind Cages, Portal Prankster mythic numbers, Lair of Plenty, Chorn's Soul vs Flesh)
- **Updated:** `Index` (added new note entry)
- **Added:** `Changelog.md` (this file)
