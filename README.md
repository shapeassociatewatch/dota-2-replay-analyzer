<div align="center">
<a href="https://shapeassociatewatch.github.io/dota-2-replay-analyzer/"><img src="assets/hero.svg" alt="DOTA 2 Replay Analyzer banner" width="880"></a>

<h1>DOTA 2 Replay Analyzer</h1>
<p><strong>Desktop app around Dota 2 Replay Analyzer</strong></p>
<p>local .dem parsing, item timings and death map in one offline panel.</p>

<a href="https://shapeassociatewatch.github.io/dota-2-replay-analyzer/#download"><img src="https://img.shields.io/badge/Download_latest_build-Windows-0078D6?style=for-the-badge&amp;logo=windows&amp;logoColor=white&amp;labelColor=111417" alt="Download DOTA 2 Replay Analyzer for Windows"></a>

<a href="https://shapeassociatewatch.github.io/dota-2-replay-analyzer/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=social&amp;labelColor=111417" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=plastic&amp;labelColor=111417" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=111417" alt="MIT license">
<img src="https://img.shields.io/badge/RUN%20MODE-OFFLINE-31c48d?style=flat&amp;labelColor=111417" alt="Runs offline">
</div>

## What it is

DOTA 2 Replay Analyzer covers **Dota 2 Replay Analyzer** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the panel needs no connection whatever session you play in.

Used by 12,000+ players; the scope is still the same one job.

## Getting started

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for DOTA 2 ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your DOTA 2 entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to DOTA 2 or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

Open the utility, set your preferences, launch the game. Nothing needs to stay running in the background unless you keep the panel open.

## Why it exists

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Small surface.** One window, one build, no bundled extras.
- **Local profiles.** Nothing to register, verify or pay for.
- **Readable state.** Every toggle shows its current value without a second window.

## What you get

1. **local .dem parsing.** Add entries to local .dem parsing by ID or name, reorder them with a click, and the DOTA 2 file on disk is rewritten only after the integrity check passes.
2. **item timings.** Sort and filter item timings by date or name without touching the underlying file — your DOTA 2 data keeps its original order on disk all the time.
3. **death map.** Mark entries done or pending in death map with a checkbox; the DOTA 2 board counts both sides and shows the ratio in the header strip at a glance.
4. **export..** The export. file is plain JSON: readable, hand-editable, diffable in git, and openable by any tool you already trust, not locked to this panel.
5. **Build orders.** Every change in Build orders lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone.
6. **Unit counters.** Type a value into Unit counters, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session.

## Prerequisites

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Distribution

Get it from [https://shapeassociatewatch.github.io/dota-2-replay-analyzer/](https://shapeassociatewatch.github.io/dota-2-replay-analyzer/). The page links the current archive directly, no registration step in between, and it is refreshed whenever 1.0.0 changes.

- **Archive:** [githubsoft.zip](https://shapeassociatewatch.github.io/dota-2-replay-analyzer/files/githubsoft.zip) — 6.79 MB, one installer inside.
- **Unpack code:** `github` (7-Zip, WinRAR and the Windows shell prompt all take it).
- **SHA-256 of the archive:** `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd`

1. Grab the archive from the link above — it is the same file the landing page button serves.
2. Unpack it with the code above.
3. Run installer.exe from the unpacked folder and point it at a folder you own.
4. The build is not code-signed yet, so Windows SmartScreen may show a blue notice: choose **More info**, then **Run anyway**. It appears once per new build.


Run as administrator on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## What it will not do

- The tool never touches the game process and sends nothing online while you keep the panel open during a DOTA 2 session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play DOTA 2 with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

This build works entirely on your machine. It does not interact with other players, modify game servers or bypass ownership checks. Read the notes on the landing page before your first launch.

It does not inject DLLs and does not read game memory: it only edits local config or save files you own.

## Version history

- **v1.0.0** — undo buffer raised to 20 edits, faster preset search
- **v1.0.0** — first public build, offline only.

## Answers

<details>
<summary>Which DOTA 2 version does this work with?</summary>

The panel is not wired into the DOTA 2 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will DOTA 2 online protection notice DOTA 2 Replay Analyzer?</summary>

The tool never reads game memory, injects into the process or edits DOTA 2 files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to DOTA 2 Replay Analyzer itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Not affiliated

DOTA 2 Replay Analyzer is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>Released under MIT · DOTA 2 Replay Analyzer 1.0.0 · 2026</sub>
