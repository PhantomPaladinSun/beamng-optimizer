<div align="center">
<h1>BeamNG Optimizer</h1>
<p><strong>Local-first helper: beamng optimizer windows</strong></p>
<p>FPS benchmark, graphics presets and CPU/GPU monitoring in one offline panel.</p>

<a href="https://phantompaladinsun.github.io/beamng-optimizer/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://phantompaladinsun.github.io/beamng-optimizer/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://phantompaladinsun.github.io/beamng-optimizer/"><img src="assets/hero.svg" alt="BeamNG Optimizer preview banner" width="920"></a>
</div>

## Overview

BeamNG Optimizer covers **beamng optimizer windows** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the whole thing assumes an offline, single-player session.

## Fetch the app

The current build is distributed from the project landing page:

**[https://phantompaladinsun.github.io/beamng-optimizer/](https://phantompaladinsun.github.io/beamng-optimizer/)**

Open the page, select **Download** and follow the on-screen note. The page always points at version 1.0.0, so there is no second copy to hunt for. Keep it bookmarked for updates.

Launch normally first. If the settings folder is read-only, close the app, run it as administrator once, and let it create the folder.

## What you get

| Feature | What it does |
|---|---|
| **FPS benchmark** | The panel row for FPS benchmark keeps every BeamNG value on disk: add an entry, edit it later, and the change is written before you move on. |
| **graphics presets** | Anything filed under graphics presets stays tied to BeamNG — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **CPU/GPU monitoring** | Use CPU/GPU monitoring without touching anything else: type a number or a name and the BeamNG board stores it on the spot, no extra dialogs. |
| **stutter diagnostics** | Entries collected for stutter diagnostics sort by date or name, so an old BeamNG run is easy to pull up and line up against the current one. |
| **config backup** | config backup stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Test run log** | The data behind Test run log lives in a plain file inside the app folder, so your BeamNG notes survive a move to another PC. |

## What it avoids

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Reversible.** Any change can be undone before the next launch.
- **Local data.** Entries never leave the machine.
- **Readable state.** Every toggle shows its current value without a second window.

## How it works

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for BeamNG ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your BeamNG entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to BeamNG or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

Each entry is written when you change it, so closing the window early loses nothing.

## The boundaries

- The tool never touches the game process and sends nothing online while you keep the panel open during a BeamNG session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play BeamNG with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## What has to be there

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Common questions

<details>
<summary>Which BeamNG version does this work with?</summary>

The panel is not wired into the BeamNG binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will BeamNG online protection notice BeamNG Optimizer?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits BeamNG files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to BeamNG Optimizer itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Trademarks

BeamNG Optimizer is maintained separately from any studio. Trademarks referenced belong to their owners. Stick to supported offline modes and save a backup first.

<sub>1.0.0 · 2026 · MIT</sub>
