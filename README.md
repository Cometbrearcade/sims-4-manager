<div align="center">
<h1>Sims 4 Manager</h1>
<p><strong>Single-player utility for sims 4 manager</strong></p>
<p>Find broken, duplicate and conflicting packages before they reach your saves.</p>

<a href="https://cometbrearcade.github.io/sims-4-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-3f5b74?style=flat-square" alt="Get the build"></a>
<a href="https://cometbrearcade.github.io/sims-4-manager/"><img src="https://img.shields.io/badge/landing-page-3f5b74?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-3f5b74?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-3f5b74?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://cometbrearcade.github.io/sims-4-manager/"><img src="assets/hero.svg" alt="Sims 4 Manager panel preview" width="920"></a>
</div>

## Purpose

The scope of Sims 4 Manager is deliberately narrow: **sims 4 manager**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Setup

1. **Scan the Mods folder.** Choose the folder your mods live in and run a scan; broken reads, duplicates and shared-value overrides come back as three separate lists.
2. **Clear the easy wins.** Work through duplicates first, then the broken list, then the conflict pairs, marking items to move rather than delete until the report is empty.
3. **Snapshot and launch.** Create a restore point, let the organizer sort save slots by household, then start the game and check that your current household loads with the mods you kept.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## Scope decisions

It exists because the simple version stopped being available: no update daemon, no telemetry switch to hunt for, no trial tier.

- **Readable state.** Every toggle shows its current value without a second window.
- **Focused scope.** Six features, one purpose, no filler tabs.
- **Quiet by default.** No notifications, no autostart clutter.

## Toolset

| Feature | What it does |
|---|---|
| **Broken mod scan** | Point the scanner at your Mods folder and it lists every package that fails a structural read, grouped by folder so you can clear the worst offenders first. |
| **Duplicate package finder** | The same package copied across three subfolders shows up once, with each location listed, so you can delete the repeats and stop the game loading the same content twice. |
| **Conflict report** | Overrides that touch the same gameplay values are paired in a report with the folders they came from, letting you decide which version stays before a save gets touched. |
| **Outdated mod check** | Each package is compared against its recorded version and last edit date, so mods built for older game patches surface in a short list you can review. |
| **Save folder organizer** | Save slots are sorted by household and world, with the ones you played recently kept at the top, and unused slots moved into a holding folder instead of being deleted. |
| **Restore points** | Before any cleanup, a restore point captures the current state of the saves and the mod list, so a bad sweep can be rolled back to the exact moment before it. |

## Environment

| Item | Detail |
|---|---|
| System | Windows 10 / 11 desktop, x64 |
| Space | One folder you can write to; profiles stay inside it |
| Extras | Nothing to install alongside it |

## Where the build lives

The current build is distributed from the project landing page:

**[https://cometbrearcade.github.io/sims-4-manager/](https://cometbrearcade.github.io/sims-4-manager/)**

Open the page, select **Download** and follow the on-screen note. The page always points at version 1.0.0, so there is no second copy to hunt for. Keep it bookmarked for updates.

If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## Scope and limits

- Keep a copy of your saves on separate storage before the first scan; the tool moves content, it cannot undo a game-side problem.
- Use it with single-player saves you own; sharing mod lists or save sets with other players is your call and your responsibility.
- A clean scan does not guarantee the game will run without errors; test each change in a throwaway save before touching a long-running household.
- Respect mod authors' terms when you copy, remove or reinstall their work, and credit the creators whose packages you keep.
- Restore points are only as recent as your last scan, so create one before each session where you plan to change the mod list.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## Asked often

<details>
<summary>Does the Sims 4 Manager change my save files on its own?</summary>

Only when you confirm a move. Scans are read-only, and the organizer asks before it relocates a slot; restore points record the state beforehand so you can step back. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>How does the conflict report decide two mods clash?</summary>

It compares the gameplay values each package overrides and flags pairs that write to the same value. The report shows both folders so you can pick the version you want to keep.
</details>
<details>
<summary>Will duplicates always be safe to remove?</summary>

Two copies of the same package usually are, but check the report first: one copy may sit in a folder tied to a specific save, and removing it changes what that household loads.
</details>
<details>
<summary>What counts as an outdated mod?</summary>

The check compares the version and edit date recorded for each package against the game build you have installed, then lists anything older, so you can look up updates from the original creators.
</details>
<details>
<summary>Can I undo a save folder cleanup?</summary>

Yes, up to the last restore point. It keeps the previous layout of your save slots and the mod list from that moment, and rolling back returns both without needing to re-download anything.
</details>
<details>
<summary>Does it work with mods from every source?</summary>

It reads standard package files wherever they sit under your mods folder, including subfolders several levels deep. Content stored in other formats is listed but not inspected. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>

## Not affiliated

Sims 4 Manager is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>1.0.0 · 2026 · MIT</sub>
