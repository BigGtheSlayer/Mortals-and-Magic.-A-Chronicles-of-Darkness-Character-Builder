# Mortals+: Chronicles of Darkness Character Sheet Builder

Mortals+ is a browser-based character builder and live play aid for Chronicles of Darkness (Second Edition). One of the Chronicles of Darkness core rulebooks is required to use this app.

**[Open the app →](https://bonewolf22.github.io/Mortals-A-Chronicles-of-Darkness-Character-Builder/)**

---

## Supported splats

**Main splats**
- Mortal (Chronicles of Darkness core)
- Beast: The Primordial †
- Changeling: The Lost
- Demon: The Descent
- Deviant: The Renegades
- Geist: The Sin-Eaters
- Hunter: The Vigil
- Mage: The Awakening
- Mummy: The Curse †
- Promethean: The Created †
- Vampire: The Requiem
- Werewolf: The Forsaken
- Ephemeral Entities (Spirits, Ghosts, Angels, Demons, Goetia, Supernal Beings)

† These splats have no default library entries (Atavisms, Nightmares, Transmutations, Utterances, etc.). The sheet structure is complete but the ability dropdowns will show only a placeholder entry until you add content from the rulebook. Use the in-app **Library Editor** or see [CUSTOMISATION_GUIDE.md](CUSTOMISATION_GUIDE.md) for the format.

**Half-splats**
- Ghoul
- Proximi
- Wolf-Blooded

**Other**
- Mage: The Ascension (via the Mage Translation Guide)
- Horrors (Chronicles of Darkness core / Hunter: The Vigil antagonists)

---

## Features

### Character sheet

- **Attributes**: 9 attributes across Mental, Physical, Social, displayed as clickable dots with Power/Finesse/Resistance row labels. Cycle between 5-dot, 10-dot, and 15-dot display; an overflow indicator (`+N`) appears when a value exceeds the current dot max. Show numeric values toggle also available
- **Skills**: 24 skills across Mental, Physical, Social (rated 0–5), with rote checkbox and specialty field. Skill names are editable inline
- **Health track**: typed damage (Bashing / Lethal / Aggravated); click any box to cycle; auto-resizes when Stamina or Size changes
- **Willpower**: dot and box tracker with adjustable maximum
- **Derived traits**: Defence, Initiative and Speed are calculated from stats and can be overridden. The sheet lists equipped armour effects alongside those traits.
- **Beats / Experience**: 5 Beats auto-awards 1 XP; fully data-driven (splat-specific beat trackers can be added in `data.json` without code changes)
- **Tilts and Conditions**: searchable library with custom entry support
- **Aspirations**: simple line list
- **Merits**: searchable library, 5-dot or 10-dot max toggle
- **Weapons**: melee and ranged cards with full stat fields; Equipped toggle applies Initiative modifier to derived traits
- **Armor**: cards with full stat fields; Equipped toggle applies Defense and Speed penalties; per-location coverage checkboxes (Head, Torso, Arms, Legs)
- **Equipment**: cards with dice bonus, durability, size, structure
- **Notes**: free-text field with markdown support

### Splat sections

Apply a preset from the **Sheet Configuration** panel to enable all sections for a given splat. Sections can also be toggled individually. Each splat adds its own sections on top of the standard sheet:

- **Beast**: Legend/Life/Concept/Family/Hunger/Soul header, Lair (10-dot track), Satiety (10-dot track), Satiety Condition, Atavisms, Nightmares, Family Ties
- **Changeling**: Needle/Thread/Seeming/Court/Kith header, Wyrd, Clarity (dot-square track), Glamour, Favored Regalia, Frailties, Touchstones, Goblin Debt, Contracts, Pledges, Seeming Blessing/Curse, Kith Blessing
- **Demon**: Incarnation/Agenda/Catalyst header, Cover Rating, Primum, Aether, Demonic Form, Embeds, Exploits, Cipher (interactive gear diagram), Covers (identity cards with per-cover Merits), Cover Beats tracker
- **Deviant**: Origin/Clade/Forms header, Stability (dot-square track), Acclimation, Flux, Touchstones, Variations (rated by Magnitude), Scars (rated by Magnitude), Adaptations, Origins
- **Geist**: Geist/Burden/Root/Bloom/Krewe header, Synergy (labeled track with per-level labels), Plasm, Keys, Haunts, Remembrance Traits
- **Hunter**: Compact/Conspiracy header, Endowments, Tactics, Touchstones, The Code, Group Beats tracker
- **Mage**: Path/Order/Legacy/Cabal header, Arcana block (10 Arcana rated 0–5), Gnosis, Wisdom, Mana, Obsessions, Inured Spells, Rotes, Praxes, Arcana Attainments, Legacy Attainments, Arcane Beats tracker, Nimbus, Yantras, Magical Tools
- **Mummy**: Guild/Decree/Burden/Balance/Judge/Meret Name header, Sekhem (dot-square track ×10), Memory (dot-square track ×10), Pillars block (Ab/Ba/Ka/Ren/Sheut, each with permanent dots and temporary squares), Reminisce Beats tracker, Affinities, Touchstones, Utterances (rated-list)
- **Promethean**: Elpis/Torment/Lineage/Refinement/Role header, Pilgrimage, Azoth, Pyros, Transmutations, Bestowment, Refinement Condition, Fixed Alembics, Milestones, Mastered Roles, Vitriol Beats tracker
- **Vampire**: Clan/Covenant/Bloodline header, Blood Potency, Humanity, Vitae, Banes, Disciplines, Devotions, Vampire Rites
- **Werewolf**: Auspice/Tribe/Lodge/Pack header, Primal Urge, Harmony, Essence, Renown block (5 renown types), Flesh/Spirit Touchstones, live Forms reference table (calculated stats per form), Gifts, Rites
- **Ephemeral Entity**: Type/Rank/Concept header, Power/Finesse/Resistance attributes (5/10/15-dot display), Corpus track, Willpower, Essence, derived stats, Numina, Manifestations, Influences, Ban, Bane. Ghost variant adds Anchors; Supernal variant adds Arcana

**Half-splats** layer onto the standard mortal sheet and share relevant sections with their parent splat:

- **Ghoul**: Regnant's Clan/Covenant/Family identity, Disciplines (shared with Vampire), Vitae (shared with Vampire)
- **Wolf-Blooded**: Tribe/Pack identity, Tells, Tension Pool
- **Proximi**: Dynasty/Heritage Path identity, Blessings (draws from Rotes library), Mana (shared with Mage), Curse

**Other presets** are available for non-standard play:

- **Mage (Ascension)**: Uses the Mage: the Ascension Translation Guide. Replaces Awakening sections with Ascension equivalents: Spheres (10 Arcana, same dots), Arete (Gnosis), Practices (Yantras), Foci (Magical Tools), Resonance (Nimbus), Sphere Attainments. Adds a Quintessence & Paradox wheel: a circular 20-square track where Quintessence fills clockwise and Paradox counter-clockwise; increasing Paradox decrements Quintessence automatically. Avatar Essence/Affiliation/Sect identity header. Wisdom, Praxes, Obsessions, and Inured Spells off by default.
- **Horror**: For Chronicles of Darkness antagonists. Standard mortal sheet with Horror Identity (Type, Concept), Potency (dot-track), and Dread Powers (named-list)
- **Minor NPC**: Lightweight GM stat block. Enables Name/Concept/Virtue/Vice, Attributes, Other Traits, and two dice pool sections (General and Combat). All other sections hidden. Intended for quick NPC builds.

### Generation

- **Generate Mortal** uses the configured Attribute and Skill spreads and picks a random name. Choose the preset in the Generate drawer. The default spreads are 5/4/3/2 for Attributes and 11/7/4/3 for Skills.
- **Generate Ephemeral Entity**: generates a stat block scaled to the selected Rank, sampling Numina, Manifestations, Influences, Ban, and Bane from the library. Applies the Ephemeral Entity preset automatically
- **New blank sheet**: all attributes at 1, all skills at 0. Respects the selected preset

### Description formatting

Description fields support lightweight markdown:

| Syntax | Result |
|---|---|
| `**text**` | **bold** |
| `*text*` | *italic* |
| `***text***` | ***bold italic*** |

Press Enter for line breaks. Fields show rendered text by default. Click to edit, click away to save. In `data.json`, use `\n` for line breaks in JSON strings.

### Character workspace

The header keeps Health, Willpower, Defence, Initiative, Speed, Risk, and advancement controls available across the sheet. Open the Conditions summary to see effects and resolution details.

| Tab | Contents |
| --- | --- |
| Overview | Identity, Attributes, Other Traits, Integrity and Conditions |
| Skills | Mental, Physical, Social and Magical Skills, with Specialties and Rote reminders |
| Combat | Remaining Defence, equipped gear, relevant Merits and Combat rules |
| Merits | Owned Merits, prerequisites, selections and usage |
| Equipment | Weapons, armour, tools, vehicles and possessions |
| Journal | Concept, Virtue, Vice, Aspirations, Touchstones, Background and Notes |

**Abilities** appears for enabled preset-specific traits, resources and powers. Use **Settings** to apply a preset or change section visibility. **Unlock layout** enables dragging between columns within each tab. Choose **Reset layout to defaults** to restore the section arrangement.

**Start turn** restores ordinary remaining Defence and clears per-turn Merit usage. **End scene**, **End chapter** and the applicable ritual controls use their own reset periods.

### Print / Save as PDF

Open **Sheet tools** and choose **Print / Save as PDF**. Select the browser’s **Save as PDF** destination for a file. The print layout uses Letter paper and includes all enabled sections across the tabs. Active Health marks, Willpower, Risk, and advancement values appear in the printed header. Conditions and Tilts include spare lines for pencil entries.

The app compacts Attributes, Skills, gear and ability lists for print. The live layout and selected tab return when printing finishes.

### Mobile and tablet

The application navigation opens the same utility drawer on desktop, tablet and mobile. Skill and Attribute grids reflow on narrower screens. Drag-and-drop and textarea resize handles support touch input.

---

## Saving characters

Characters are saved in your **browser's local storage** with no account or server required. This means:

- Saves are local to your device and browser
- To move a character between browsers or devices, use **Export sheet** (downloads a `.json` file) and **Import sheet** on the destination browser
- Clearing browser data will delete your saves, so export important characters regularly

### Organising saved characters

The **Characters** drawer supports tags and folders.

- **Tags**: attach freeform labels to any character (e.g. `PC`, `NPC`, `active`). The filter bar searches by both name and tag. Tags are added and removed directly on each save-item row.
- **Folders** group characters by chronicle, faction or another category. They appear in **Characters** and the Storyteller **Add to scene** drawer. Create folders below the character list and use each character’s folder menu to move them.

Tags and folders are complementary: use folders for broad grouping and tags for cross-cutting labels that span folders.

---

## Storyteller Mode

Open **Storyteller** from the application navigation to manage an active scene.

The scene workspace shows all active characters as compact cards. Each card displays:

- **Health / Corpus track**: click boxes to deal damage, same as the main sheet
- **Willpower track**: spend and recover dots during play
- **Resource tracks**: all enabled resource sections (Vitae, Essence, Mana, etc.) rendered automatically for any splat
- **Derived stats**: Defence, Initiative and Speed. The rightmost marked Health box determines the wound penalty.
- **Armour**: equipped effects, scope and current Structure
- **Equipped gear, conditions, tilts, pinned traits, and instance notes**: all visible at a glance in the card header

Expand a card with the **▶ arrow** to access the full character reference, equip or unequip gear, add conditions and tilts, pin abilities to the card header, and edit instance notes.

Changes made in Storyteller Mode (damage, conditions, equipped gear, notes) exist only in the scene and **never affect the original saved character sheet**.

### Initiative tracker

The scene panel includes a built-in **Initiative Tracker**, accessible via the **Init** button in the Storyteller Mode toolbar. The tracker:

- Lists all scene instances ordered by Initiative value (highest first)
- Supports ad-hoc entries for minor NPCs not in the scene proper
- Tracks acted/unacted status per character per round with a single click
- Shows a round counter; advance with **Next Round** (resets all acted markers)
- Accepts final Initiative totals entered at the table, including exploding tens and applicable modifiers
- Persists across scene reloads

### Adding characters and managing the scene

Use **Add to scene** in the Storyteller header to open the saved character list. Each entry added to the scene is an independent instance.

Use the **− Columns +** control in the toolbar to organise cards across up to five columns. Drag cards by their title bar to move them between columns. Use **New Scene** to clear the scene and start fresh (with confirmation).

---

## Data library editor

Open **Data library**, then **Edit library**, to extend the built-in lists with custom abilities, Merits, gear and other entries.

### How it works

The library editor maintains a **supplement** layer stored in your browser alongside your characters. At startup, supplement entries are merged with the base library. Entries with the same name as a base entry **override** the base entry rather than duplicating it. The base library (`data.json`) is never modified; clearing your supplement always restores the original entries.

### Adding and editing entries

Select a section type from the dropdown (Merits, Disciplines, Weapons, etc.). The editor shows your supplement entries first, then the full base library below. For each section type, the editor presents the appropriate fields:

- **Weapons**: name, type (melee/ranged/thrown), damage, initiative modifier, strength requirement, size, availability, ranges, clip, notes
- **Armour**: name, Defence bonus, Lethal-to-Bashing conversion, Structure, Availability, scope and notes
- **Equipment**: name, dice bonus, durability, size, structure, availability, description
- **Rated ability lists** (Merits, Disciplines, Gifts, etc.): name, rating, description
- **Named ability lists** (Tilts, Conditions, Contracts, etc.): name, description

Use **Override** on any base library entry to pre-fill the add form with that entry's values. Edit what you need and save to create a supplement entry that replaces the base.

Use the **search bar** to filter entries by name across both supplement and base sections. Use the **A–Z / Recent** sort toggle to sort your supplement entries alphabetically or by most recently added.

### Adding sheet entries to the library

Any item on a character sheet that isn't already in the library shows a small **+ lib** button in its header row. Clicking it saves that entry to your supplement immediately, useful for weapons, armor, merits, or abilities you've typed in from a rulebook. The button disappears once the entry is in the library.

### Backup and sharing

Use **Export** in the library editor to download your supplement as a `supplement.json` file. Use **Import** to merge entries from a file (existing same-name entries are kept; duplicates are skipped). Export regularly, as clearing your browser data will erase your supplement.

---

## File System Storage

Mortals+ can connect folders on your device as an alternative storage location for characters and library data. This is optional. Browser storage continues to work exactly as before for users who don't connect any folders.

**Supported browsers:** Chrome and Edge only. The feature uses the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API), which is not available in Firefox or Safari. Buttons appear on unsupported browsers but clicking them explains the limitation.

### Why use it

- **More storage**: browser local storage is limited to ~5 MB per origin. A connected folder has no such limit
- **Data safety**: files in a connected folder survive browser data clears, unlike local storage
- **Cloud sync**: point Mortals+ at a OneDrive, Dropbox, or Google Drive folder to share character sheets across devices or with other players in a group

### Three independent folder connections

Each connection is optional and independent:

- **Characters folder** (Character Sheet panel): each saved character is written as a named `.json` file (e.g. `Elise Varro.json`). Characters from the folder and browser storage appear in a single unified list; the folder copy takes priority if both exist under the same name
- **data.json folder** (Data Library panel): point this at a folder containing a custom `data.json` to override the built-in library at startup. Useful for groups maintaining a shared homebrew library. Requires a page reload to take effect after connecting or disconnecting. If the file is malformed or missing, Mortals+ falls back to the built-in library and shows a persistent warning
- **Supplement folder** (Data Library panel): your Library Editor entries are saved as `supplemental.json` in this folder in addition to browser storage. The folder copy is applied on top of the browser supplement at startup, with folder entries winning on name conflicts

### Connecting a folder

Click the relevant **📁 Connect** button in the Character Sheet or Data Library panel. A one-time advisory will explain the write access implications and recommend using a dedicated subfolder (e.g. a folder named `Mortals+` inside your OneDrive). After acknowledging, your browser's native folder picker opens.

> **Use a dedicated folder.** Do not point Mortals+ at a general-purpose folder like Documents or a cloud storage root. Mortals+ will write `.json` files directly into the chosen folder and may overwrite existing files whose names match character names or the reserved filenames `supplemental.json` and `data.json`.

### Sessions and permissions

Folder connections are remembered between sessions using IndexedDB (not browser local storage). The browser requires one click of approval per session to re-grant access to a connected folder. A clickable prompt appears at the bottom of the screen when this is needed. On Chrome 122+, the browser's permission dialog offers an **Allow on every visit** option that eliminates this prompt permanently.

### How saving works

When a folder is connected, every save writes to **both** the folder and browser storage. Browser storage acts as a live fallback: if the folder becomes unavailable your data is still there. Status messages notify you if either write fails.

### Notes

- Changes made directly to files in the connected folder (e.g. via a text editor or synced from another device) are picked up on the next page load, not in real time
- Folder characters do not carry tags or folder-group assignments from browser storage. Those are browser-local metadata, and characters loaded from a folder will appear ungrouped

---

## Contributing

Everything that can be customised lives in **`data.json`**. No code changes are needed for most additions. See [CUSTOMISATION_GUIDE.md](CUSTOMISATION_GUIDE.md) for a full walkthrough, from adding a single merit to building a complete new splat.

For code contributions, the frontend is split across three files with no build step or external dependencies:

- `index.html`: HTML structure and external resource references
- `style.css`: all styling: colour tokens, themes, layout, responsive breakpoints, print stylesheet
- `app.js`: all application logic: no external libraries or frameworks
- `data.json`: all configuration and content

Run locally using the **Live Server** VS Code extension (`Go Live` button). Do not open `index.html` directly via `file://` as the `fetch('./data.json')` call will be blocked by browser security.

---

## License

Fan tool. Chronicles of Darkness is a trademark of Paradox Interactive AB. Not affiliated with or endorsed by Paradox Interactive. Forks are welcome provided they are not used for commercial gain.

Skull images are from https://mrgone.rocksolidshells.com/
