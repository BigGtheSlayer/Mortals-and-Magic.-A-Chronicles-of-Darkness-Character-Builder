# AGENTS.md — Worlds of Darkness character sheet

## Project and scope

This repository is the character sheet, compendium and searchable rules reference for a customised, setting-independent tabletop RPG based on Chronicles of Darkness (the original personal rules were titled *Worlds of Darkness*). Ghosts of Iron is the eventual campaign, set in a later industrialised Keoland in the Ghosts of Saltmarsh world. Campaign content must remain separate from the reusable ruleset.

The approved core mechanics design is complete. We are in Phase 3: software finalisation and testing. Phase 4 is campaign development. Gameplay balance still needs playtesting.

Read `RULES.md` for the approved mechanics and definitions, and `TODO.md` for implementation status and priorities. `reference/approved-core-data.json` contains the latest prepared library and Rules blocks in the existing JSON schema. It is a reference/merge input, **not a replacement for the entire live database**. The reference files are a snapshot as of 6 December 2026; a later explicit user decision supersedes them.

## Working agreement

- Inspect the actual repository before editing. The latest live files have not been independently reviewed in ChatGPT; earlier source snapshots may be stale.
- For the first session, inspect only and report discrepancies and the proposed implementation order. Wait for the user's implementation instruction before editing.
- Work in small, coherent batches; edit the existing files directly, not wholesale replacement applications. Reuse working helpers and UI. Review `git status` and relevant diffs before and after each batch; never overwrite unrelated user edits.
- Prefer data-driven rules, library definitions and configuration. Maintain stable Skill keys, Merit names and usage tracker keys, except for explicitly approved removals. Do not create competing systems or duplicate functions.
- Do not change a rule, rebalance a Merit, add an ability, invent equipment ratings or resolve an ambiguous mechanical interaction without approval. Flag real conflicts and give the user a specific decision point. Ordinary edge cases remain at Storyteller discretion.
- Use a conventional tabletop rulebook style in player-facing text. Plain language, short paragraphs, consistent terminology, clear headings, useful tables and examples. Avoid rhetorical transitions, dramatic headings, promotional phrasing, unnecessary repetition and references to coding/development in player rules. Use British English in new display text (Defence, armour, manoeuvre); preserve existing code identifiers and database keys unless a coordinated schema change is needed.
- Keep the sheet editable. Prerequisites and starting allowances are advisory for normal editing. Random character generation should respect requirements. Storyteller-approved exceptions remain possible.
- Report exact files changed, tests run and their results, and any issues not tested. Do not describe a test as passed if it was not run. Update `TODO.md` after an approved batch; don't silently revise approved rules.

## Explicit non-goals

- **No digital dice roller**, probability calculator, automated outcome resolver or virtual tabletop combat system.
- One editable persistent Risk track (0–5). Situational/voluntary Risk is managed manually at the table. No separate Risk controls or automatic accumulation/recovery.
- Retain the existing manual Beat and Experience controls and automatic five-Beats-to-one-Experience conversion. No Award Beats popup, automatic rewards, XP purchasing mode or automated Professional Training rewards unless the user explicitly reopens that decision.
- No automatic Condition penalties/resolution, damage resolution, Doors, chase, action economy or temporary Defence trackers. Support reference and existing manual sheet controls.
- No legacy player characters: campaign has not begun, test characters can be recreated. Do not spend time writing save migrations or retaining obsolete schemas for old test saves. Still test saving/loading and import/export with current characters; do not delete personal files, unrelated data, or supported presets.
- No universal mana, spell slots, concentration checks, magical exhaustion, casting range tables or new grappling/covering-fire subsystem.
- No setting-specific campaign design in this phase. The equipment catalogue supplied by the user on 18 December 2026 is approved and replaces the earlier limited catalogue; do not add further items or invent ratings without approval.

## Existing architecture (verify in live repo)

The available older snapshot is a browser-based JavaScript application with `app.js`, `data.json`, `index.html` and CSS. Do not assume exact paths, function bodies, or current implementation without opening the live files.

- `loadDB()` loads data and section definitions; `window._DB_RAW` is base data, `DB` contains libraries, and `STATE` is the current sheet. `SECTION_DEFS`, `SECTION_MAP`, `SKILLS`, `ALL_SKILLS`, `SKILL_LABELS`, `SKILL_SPECIALTIES` support dynamic rendering.
- A connected local data folder can take precedence over hosted `data.json`; supplemental libraries can override named entries. Diagnose stale definitions by checking the active data source, not by adding duplicate content. Never discard supplemental data without permission.
- The Rules page is an existing searchable, expandable dialog using `DB.rulesSections`, `rulesReferenceSections()`, `populateRulesCategories()`, `renderRulesPage()` and the `rules_sections` array. Skill reference entries are generated from `skill_definitions`; avoid duplicate entries. Rules are reference-only.
- Skills use string arrays for Specialties and description mappings. Merit subjects and granted benefits have existing identity/grant bookkeeping. Rating constraints, repeatability, tracker reset keys, and Professional Training benefits must remain functional.
- Shared derived-trait helpers accept optional character objects so Storyteller instances can use the same logic. Inspect editor, Storyteller, library editor, print, copy-text and export paths when changing data schemas.
- Supported presets (since 18 December 2026): Mortal for player characters; Ephemeral Entity (with Ghost and Supernal variants), Horror and Minor NPC for Storyteller characters. The supernatural splat presets were removed at the user's request. Preserve the remaining presets and entity tools; their legacy mechanics have not all been rebalanced by this Mortal review, so flag discrepancies rather than redesigning them. Keep the colour themes; theme keys are stored in saves, so rename only their display labels.

## Testing and safety

Validate JavaScript syntax, JSON parsing and uniqueness/counts. Use focused tests for derived calculations, library schema, generation, and tracker reset behaviour; perform browser checks where possible. Test mobile/desktop and existing save/import/export flows. See `TODO.md` for acceptance checks.

Use workspace-scoped access. Do not install dependencies, access credentials, enable unrestricted permissions, delete files outside the task, or make network/deployment changes without approval. Do not commit or push automatically unless the user explicitly requests it. Keep project documentation and reference artifacts out of a public deployment if the user wants the design materials private.
