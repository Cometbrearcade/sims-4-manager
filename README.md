<div align="center">
<h1>Sims 4 Manager</h1>
<p><strong>Single-player utility for sims 4 manager</strong></p>
<p>Find broken, duplicate and conflicting packages before they reach your saves.</p>

<a href="https://cometbrearcade.github.io/sims-4-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://cometbrearcade.github.io/sims-4-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://cometbrearcade.github.io/sims-4-manager/"><img src="assets/hero.svg" alt="Sims 4 Manager preview banner" width="920"></a>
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
<summary>Which Sims 4 Manager version does this work with?</summary>

The panel is not wired into the Sims 4 Manager binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Sims 4 Manager online protection notice Sims 4 Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Sims 4 Manager files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Sims 4 Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Not affiliated

Sims 4 Manager is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>1.0.0 · 2026 · MIT</sub>
