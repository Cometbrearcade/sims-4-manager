<div align="center">
<h1>Sims 4 Save Manager</h1>
<p><strong>Windows companion for sims 4 manager</strong></p>
<p>Find broken, duplicate and conflicting packages before they reach your saves.</p>

<a href="https://cometbrearcade.github.io/sims-4-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-3f5b74?style=flat-square" alt="Get the build"></a>
<a href="https://cometbrearcade.github.io/sims-4-manager/"><img src="https://img.shields.io/badge/landing-page-3f5b74?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-3f5b74?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-3f5b74?style=flat-square" alt="MIT license">
</div>

## In one screen

Sims 4 Save Manager is a compact Windows companion aimed at **sims 4 manager**. It reads and writes only your own files, targets single-player use, and leaves multiplayer traffic completely alone.

## Why it exists

The niche is small and specific, so the tool stays small and specific too. One install, one set of local files, one documented behaviour.

- **Readable state.** Every toggle shows its current value without a second window.
- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Reversible.** Any change can be undone before the next launch.

## Start here

1. **Scan the Mods folder.** Choose the folder your mods live in and run a scan; broken reads, duplicates and shared-value overrides come.
2. **Clear the easy wins.** Work through duplicates first, then the broken list, then the conflict pairs, marking items to move rather than.
3. **Snapshot and launch.** Create a restore point, let the organizer sort save slots by household, then start the game and check.

That is the whole flow - no second launcher, no background agent, no follow-up download.

## Everything included

| Feature | What it does |
|---|---|
| **Broken mod scan** | Point the scanner at your Mods folder and it lists every package that fails a structural read, grouped by folder so you. |
| **Duplicate package finder** | The same package copied across three subfolders shows up once, with each location listed, so you can delete the repeats and stop. |
| **Conflict report** | Overrides that touch the same gameplay values are paired in a report with the folders they came from, letting you decide which. |
| **Outdated mod check** | Each package is compared against its recorded version and last edit date, so mods built for older game patches surface in a. |
| **Save folder organizer** | Save slots are sorted by household and world, with the ones you played recently kept at the top, and unused slots moved. |
| **Restore points** | Before any cleanup, a restore point captures the current state of the saves and the mod list, so a bad sweep can. |

## Out of scope

- Keep a copy of your saves on separate storage before the first scan; the tool moves.
- Use it with single-player saves you own; sharing mod lists or save sets with other players.
- A clean scan does not guarantee the game will run without errors; test each change in.
- Respect mod authors' terms when you copy, remove or reinstall their work, and credit the creators.
- Restore points are only as recent as your last scan, so create one before each session.

Use it in offline and single-player modes only. The tool has no path to other players, no server access and no way to skip ownership checks.

## Release channel

The release lives at [https://cometbrearcade.github.io/sims-4-manager/](https://cometbrearcade.github.io/sims-4-manager/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Give it admin rights the first time if the chosen folder is protected, then run it normally.

## What you need

| Item | Detail |
|---|---|
| System | Windows 10 / 11 desktop, x64 |
| Space | One folder you can write to; profiles stay inside it |
| Extras | Nothing to install alongside it |
| Windows 10 or 11, 64-bit |
| The Sims 4 installed with mods enabled in. |
| Read and write access to your Mods folder. |
| At least one save slot you are willing. |

## Common questions

<details>
<summary>Does the Sims 4 Manager change my save files on its own?</summary>

Only when you confirm a move. Scans are read-only, and the organizer asks before it relocates a slot; restore points record the state beforehand so you.
</details>
<details>
<summary>How does the conflict report decide two mods clash?</summary>

It compares the gameplay values each package overrides and flags pairs that write to the same value.
</details>
<details>
<summary>Will duplicates always be safe to remove?</summary>

Two copies of the same package usually are, but check the report first: one copy may sit in a folder tied to a specific save, and.
</details>
<details>
<summary>What counts as an outdated mod?</summary>

The check compares the version and edit date recorded for each package against the game build you have installed, then lists anything older, so you can.
</details>
<details>
<summary>Can I undo a save folder cleanup?</summary>

Yes, up to the last restore point. It keeps the previous layout of your save slots and the mod list from that moment, and rolling back.
</details>
<details>
<summary>Does it work with mods from every source?</summary>

It reads standard package files wherever they sit under your mods folder, including subfolders several levels deep.
</details>

## Wording around the tool

sims 4 manager, sims 4 mod conflict checker, sims 4 duplicate mods, sims 4 save backup tool, sims 4 broken mod scanner, sims 4 save folder organizer, sims 4 outdated mods list, sims-4, sims-4-mods, sims-4-saves, mod-manager, mod-conflicts, duplicate-mods, save-backup, restore-points, save-organizer, mod-scanner

## Not affiliated

Independent work, no sponsorship, no endorsement. Trademarks mentioned belong to whoever owns them. Use it in the modes the game permits and keep a copy of your settings.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
