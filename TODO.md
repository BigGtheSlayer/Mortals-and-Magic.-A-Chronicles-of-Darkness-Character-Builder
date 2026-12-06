# TODO.md — Phase 3 software finalisation

**Status snapshot: 6 December 2026.** The live repository must be inspected before assuming a task is finished. User confirmations establish that earlier manual edits were applied, not that every test has passed. The read-only audit is complete and implementation has been approved. The bundled core data is now aligned with the approved reference.

## First session: read-only audit

- [x] Read AGENTS.md, RULES.md and reference/approved-core-data.json. Locate the actual application, database, HTML/CSS and any supplemental library.
- [x] Run `git status --short` and inspect existing changes (do not reset them). Identify active data source and current schemas. Compare actual rules/merits/conditions/skills with the reference; distinguish genuine gaps from already applied changes.
- [x] Report findings, any discrepancies, planned files to edit, and batch order. No edits until the user asks to proceed.

## A. Previously applied — verify, do not rebuild

The user previously applied and reported completion of the character creation, Specialty, advancement reference, dice/action reference and Risk updates. Earlier merit work was also applied. There has been no comprehensive independent browser regression test.

- [ ] Four Attribute categories; 5/4/3/2 extra dots, all start at 1. Four Skill categories; 11/7/4/3, all start at 0. Independent priorities. Four ordinary Specialties, ten ordinary Merit dots, additional grants excluded from allowances.
- [ ] All 32 Skills/96 approved Specialties and descriptions. Selection only from library, at least one parent Skill dot, no duplicate. Area of Expertise replaces +1 with +2; no stacking. Universal −2 untrained penalty is a reference/helper, not negative trait ratings. Keep generation and merit grants consistent.
- [ ] Starting Integrity 7, full Willpower, Size-based Speed, editable Size, Aspirations and Mortal Touchstones. One editable Risk track 0–5 (neutral UI default zero, actual starting rating set by Storyteller).
- [ ] Existing searchable Rules page and generated Skill entries. Existing Merit Compendium, repeatable subjects, prerequisite advisories, allowed sparse ratings and usage trackers.
- [ ] Manual Beat and Experience controls; user confirmed automatic conversion works. No new award/purchase interfaces.
- [ ] Previous dice-mechanics Merit updates applied (25 trackers before Quick Draw removal). Retain Rote abilities and Merit trackers. No digital roller.

## B. Apply/verify the latest prepared data — first implementation batch

`reference/approved-core-data.json` holds complete, individually replaceable properties (`rules_sections`, `skill_definitions`, `merits`, `conditions`, `tilts`). Merge only those properties into the live data; retain section definitions, presets, equipment, names, other supernatural libraries and any unrelated user changes. Review differences first. Never replace the full database with the reference file.

- [x] `rules_sections`: 13 sections, 136 stored entries plus 32 generated Skill entries = 168 displayed entries. Complete final approved player reference, including 24 Beat reward sources. Do not introduce the old 8+ ordinary success threshold, +3 ordinary Willpower dice, 8/9-again, old Inspired or old armour rules. Combat 8+ is a success threshold, not 8-again.
- [x] `merits`: 83 unique names, 24 usage trackers. Quick Draw fixed rating 2, Wits 3 OR Dexterity 3, +3 Initiative with accessible weapon at combat start. Remove only obsolete Quick Draw retrieval tracker; preserve Close Quarters Shooting interaction. Ritual Adept 2 preserves progress, consumes attempt, Risk still applies, cannot salvage dramatic failure; rating 3 retains free Rote. Counterspell uses the threshold of the countered magical action. Preserve all other approved effects/costs/prereqs.
- [x] `conditions`: exactly 39 unique entries (20 original + 19 approved additions), no duplicate old samples. `tilts`: empty base list; keep existing optional UI where needed. No automatic penalties/rewards. Inspired +2 dice on relevant action, ends on success or failure. Prone awards no resolution Beat. Verify specific Beat opportunities and duplicate-reward safeguards.
- [x] `skill_definitions`: compare 32 keys, three names/descriptions each; already applied earlier, don't overwrite if identical. Preserve useful metadata and independently approved newer changes.
- [x] Check search for Defence, Called Shots, First Aid, Seizing the Edge, Social Maneuvering, Risk, Counterspell, each Specialty and Condition. Avoid duplicated generated Rules entries. If previous app generated general Specialty rules as well as stored ones, deduplicate by key.
- [x] Confirm the Rules wording remains neutral, concise and natural. Keep all numbers, conditions and exceptions; avoid AI-style transitions. See RULES.md for exact reference.

## Storage and output fixes from the audit

- [x] Preserve folder and browser supplements when connecting, merging and editing. Keep concurrent file writes in order.
- [x] Save pending edits to the correct character, keep the active sheet on a rejected import and expose folder-only characters in Storyteller Mode.
- [x] Use manually entered final Initiative totals in Storyteller Mode. Preserve sorting and acted markers.

## C. Armour schema and UI — main outstanding coding task

Replace default General/Ballistic armour with Defence bonuses and Lethal-to-Bashing conversion. See RULES.md > Equipment, Resources and Availability > Armour for six original examples. These are the approved examples only; remove conflicting Plate sample rather than inventing values. Sports Helmet has no specified numerical bonus and prevents head-targeted Stunned; Military Helmet benefits apply to head attacks only. Do not apply a head-only bonus to global Defence. Armour at zero Structure is ineffective. Conversion does not remove damage. No new armour layering or stacking rules were approved.

- [x] Inspect all references to `armor_general`, `armor_ballistic`, `defense_penalty`, `coverage`, `calcGearMods` and associated derived outputs. Older snapshot used them in character editor, Storyteller, equipment library editor, copy text, print, and derived coverage row. Relevant historical function names: `addArmor`, `renderArmorList`, `calcGearMods`, `updateDerived`, `LIB_FIELD_SCHEMAS`. Locate live equivalents before editing.
- [x] Propose a simple coordinated schema with Defence bonus, Lethal-to-Bashing amount, Structure (editable current/max if useful), Availability and scope/notes. The exact field names and layout are technical decisions; avoid adding unapproved mechanics. Consider retaining existing coverage metadata for display if useful, but do not invent stacking or body-location rules. No automatic damage conversion.
- [x] Update six approved armour examples, picker/editor, library schema, equipped stats and shared derived calculation where unambiguous; update Storyteller instances, coverage display, print and text/export output. Retain unrelated weapon Initiative and gear functionality.
- [ ] Verify only effective equipped armour contributes; ensure head-only conditions and Sports Helmet effect are clearly displayed. If the live app automatically combines multiple armour values, flag this for approval rather than defining new stacking rules. Do not silently reinterpret armour-piercing or the Heavy Weapons Warding Stance / Martial Arts Focused Attack wording; these remain mechanical clarification points if implementation requires a decision.
- [x] Exercise equip/unequip, zero Structure, head-only scope, save/reload, compact print rendering and Storyteller calculations with disposable fixtures.
- [ ] Verify the custom armour editor, compact print preview and Storyteller controls in a browser.

## D. Equipment and health / derived traits

- [x] Keep catalogue work limited: full setting-specific equipment, armour and vehicle catalogue belongs to Phase 4. Retain five significant starting items, Availability, Resources chapter tracker and approved procurement rules. No alternate Wits + Resources purchase roll. No automatic purchase restrictions.
- [ ] Verify object Structure = Durability × Size + 5, vehicle Structure = Size × Durability + 10 as reference; item-specific ratings override formulas. Equipment/weapon/vehicle data and editors should reflect approved fields; no universal collision damage quantity. Remove obsolete equipment 9-again effects in active data, replacing them with +1 attack die for relevant items. Do not overhaul unrelated splat abilities without approval.
- [x] Check Health = Stamina + Size and derived updates (Health, max WP, Defence, Initiative modifier, Speed), including existing overrides and Storyteller instances. Health damage severity A/L/B and wound penalty thresholds −1/−2/−3 at third-last/second-last/final occupied box, not cumulative. Retain manual health editing; no new automated injury upgrading subsystem. Wound penalties do not apply to rolls to remain conscious. Preserve natural healing rules as reference.
- [x] Ensure Size changes immediately recalculate Health/Speed; derived values reflect Attribute and Skill edits. Preserve explicit overrides and other character presets.

## E. Deferred merit UI and general usability

These are improvements previously proposed and deferred, not all mandatory mechanics changes. Inspect and prioritise with the user; avoid unnecessary UI complexity.

- [x] Remove duplicate Professional Training information; show selected profession, Asset Skills, Contacts, Specialties and skill-dot grant once. Keep all granted benefits and locks intact. Independent and training Contacts may overlap (distinct within each card), combined cap 5; training grants cost no extra Merit dots. Distinguish granted Contacts from purchased ones.
- [ ] Consolidate prerequisite indicators; preserve selection-specific requirements and advisory status.
- [ ] Improve selected subject formatting and collapsed-card labels for repeatable merits (e.g. Library — Arcana, Language — Elvish). Do not rename canonical internal merit names. Improve usage tracker labels (e.g. per session, per Extended Action) while keeping stable keys/reset semantics.
- [ ] Verify selection dialogs are centred and do not reopen for ordinary rating changes where no new/invalid selections need resolution. Professional Training grant edits and rating changes remain correct.
- [x] Include selected subjects, granted benefits, Risk and relevant gear stats in print and text output.
- [ ] Check compact/mobile layouts and section navigation in a browser.
- [ ] Review equipment compendium needs: reuse searchable library/reference architecture. No expansive catalogue now. Remove genuinely unused code/CSS only after checking references. Do not discard unrelated features or presets.

## Tabbed character workspace

- [x] Move character management and settings into a shared drawer. Expose generation, Rules, the Merit Compendium, data libraries and Storyteller Mode through application navigation.
- [x] Map configurable sections to Overview, Skills, Combat, Merits, Equipment, Journal and conditional Abilities. Keep Conditions below Other Traits and place narrative identity fields in Journal.
- [x] Share Health or Corpus, Willpower, Risk, advancement, and remaining Defence across the tabs. Start Turn restores ordinary Defence and resets per-turn Merit usage.
- [x] Show equipped armour and weapons, conditional protection, and relevant Merit tracking in Combat. Keep Tools, Vehicles and Possessions editable in Equipment.
- [x] Verify the six default tabs, header controls, settings drawer, shared trackers, autosave, JSON round trips and layout at 1424 px and 390 px in offline Chromium. Across 21 presets, 147 configurable sections rendered without duplicate IDs. Additional checks exercised Mortal and Entity generation, adding a saved character to a Storyteller scene, keyboard navigation and folder confirmation.
- [x] Generate a Chromium PDF from the Skills tab and confirm it contains Attributes, Skills, Conditions, selected Merit subjects, gear, Background and other Journal content.
- [ ] Verify native folder selection and permissions with a real folder, compressed share URLs with their external library loaded, and touch drag-and-drop on a physical device. Armour stacking and the legacy armour-related Merit interactions still need rules decisions.

## Final interface refinement

- [x] Put Attributes and Skills together on Overview, move Integrity to the top of Journal and show the damage legend beside Health.
- [x] Use the searchable picker and previews for sheet libraries and Storyteller items. Show selected Specialties separately from Rote reminders.
- [x] Add collapsible Rules sections, Skill categories, contextual references and state-derived reset feedback.
- [x] Exercise the refined controls in offline Chrome, including cancellation, chapter and ritual scopes, a saved Storyteller instance, persistence and cross-tab print renderers.
- [ ] Check the refinements on a physical touch device and retest native folder permissions and share links.

## Visual consistency pass

- [x] Restore the original sheet typography and damage marks. Align the persistent traits, compact the Attribute grid, distinguish Rote and Specialty controls, and standardise the item pickers.
- [x] Place Identity after Integrity in Journal. Show starting allocations and allowances through one Sheet Tools setting, off by default.
- [x] Verify the layout and controls in offline Chromium at 1424 px and 390 px.
- [ ] Check the presentation on a physical touch device.

## Overview layout and Merit allowance

- [x] Put Attributes and Other Traits side by side on desktop, with full-width Skills and Conditions below. Stack the trait sections on narrower screens.
- [x] Derive the read-only Specialty indicator from owned Specialties. Verify ordinary and Professional Training grants and removals.
- [x] Add the editable starting Merit dot allowance to the Merits heading. Exclude granted dots and keep the counter advisory.
- [x] Verify desktop and mobile layouts, generation, deliberate Attribute maximum overrides, save/reload and JSON round trips in offline Chromium.
- [ ] Check the refined Overview on a physical touch device.

## F. Regression and completion criteria

- [x] Syntax check all edited JS (`node --check app.js` if applicable), parse JSON and assert counts, unique names/keys, valid rating options, tracker unlocks and reset values. Run existing tests if present; create focused checks where useful.
- [x] Generate many disposable mortals: 5/4/3/2 Attribute extra dots and 11/7/4/3 Skills independently assigned; 4 ordinary Specialties and 10 ordinary Merit dots; trained Specialty parent, no duplicates, valid merit rating/prerequisites, grant accounting correct, Integrity 7 and full Willpower, Risk track and Touchstones visible.
- [ ] Test sparse ratings (Meditative Mind 1/2/4, Crack Driver 2/3), fixed Quick Draw 2, progressive and repeatable merits; Language duplicate rejection; Library skill filter; Area of Expertise, Fighting Finesse and Professional Training (including grant removal, overlap Contacts, no double grants). Test all reset modes: turn, scene, chapter, ritual, manual.
- [ ] Test Risk 0–5, Willpower, manual Beats and XP (4 Beats + 1 gives 0 Beats and +1 XP), health/wound display, derived values, armour effects/display, Conditions selection, Rules and Compendium filters/search, character editing and current saves/import/export/print, Storyteller mode and unrelated presets.
- [ ] Browser test desktop/mobile, inspect console errors. Test active local data folder versus hosted data and supplement overrides if used. Hard refresh after deployment when needed. No automatic git push.
- [ ] Review `git diff`; report changes, tests actually run, failures/unverified paths, and remaining decisions. Update TODO status and return a concise handover before moving to Phase 4.

## Rules source and unresolved decisions

Priority: latest explicit user approvals > final Phase 2 handover > supplementary original rules handover > original PDF for retained context. The prepared reference reflects these sources; compare with live newer changes. Do not treat obsolete original rules as current when superseded. The original PDF's material benchmarks (wood/hard plastic/thick glass 1, stone/aluminium 2, steel/iron 3, +1 reinforced layer) were retained from its page 9 image; no exhaustive material table. Its old Integrity modifier image has overlapping ranges and is not used in the approved Breaking Point rule. Some unrelated supernatural powers still refer to older dice qualities or exceptional thresholds: flag instead of making new mechanics. Original PDF contains additional Storyteller/cosmology/investigation guidance outside the reviewed core player rules. Do not force that setting-specific material into the new core reference.

Known scope boundaries: the sheet lists effective armour pieces individually when stacking is ambiguous. Armour stacking, Warding Stance, Focused Attack and armour-piercing still need a rules decision. No defined universal grappling or Covering Fire manoeuvre; no automatic stacking of overlapping environmental exposure rules; no universal collision quantity or chase tie algorithm. Armour stacking and some merit references to armour need clarification if relevant. Ordinary Storyteller judgement resolves unspecified edge cases. No legacy save migrations.

## Phase 4 — after software finalisation

Ghosts of Iron: industrialised Keoland, many years after Ghosts of Saltmarsh. Same world, new characters. Develop setting, factions, corporations, recurring employers, linked modular jobs, overarching plot and a convincing reason for characters to travel together. Then build the setting-specific equipment catalogue and playtest balance. Do not begin this work in the current implementation batch.
