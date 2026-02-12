# No-Life Tracker

A powerful, fully automatic game time tracking application for Windows. No-Life Tracker runs quietly in the background, detecting and logging every competitive and casual game or general software you run.

## Highlights

- **Zero-config tracking** — Automatically detects and tracks games when they come into focus
- **Idle detection** — Separates active play time from AFK time with configurable thresholds
- **Smart categorisation** — Keyword-based auto-sorting into colour-coded folders
- **Steam integration** — Sync your library, import play times, download icons, and launch via Steam
- **Statistics dashboard** — Daily playtime charts, top games, session history, and label breakdowns
- **System tray mode** — Runs as a lightweight background process (~20-25 MB RAM)
- **Portable** — All data stored alongside the executable, copy the folder to move your library
- **Excel export** — Export your entire library with session history to `.xlsx`

## Getting Started

### Requirements

- Windows 10 or later
- [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) (or use the self-contained build)

### Download

Grab the latest release from the [Releases] page.


## Usage

1. **Launch the app** — It immediately starts monitoring for games
2. **Play a game** — No-Life Tracker detects it automatically and begins tracking
3. **View your library** — See all tracked games with play times, session counts, and status labels
4. **Organise** — Drag games into folders, set status labels, merge duplicates
5. **Minimise to tray** — The app keeps tracking silently in the background


### Steam Integration

1. Open **Settings**
2. Enter your [Steam Web API Key](https://steamcommunity.com/dev/apikey) and Steam ID
3. Click **Sync Now** or just save — it syncs automatically

### Data Location

All data is stored in the `Data/` folder next to the executable:
- `Data/NoLifeTracker.db` — SQLite database
- `Data/Images/` — Game icons and custom folder images
- `Data/Backups/` — Automatic database backups

The entire application is portable — copy the folder to move it between machines.

---

## Features

### Tracking

- Real-time session recording with active time, idle time, and session counts
- Configurable idle threshold
- Idle whitelist — Exempt specific games from idle detection via right-click
- Process blocking — Exclude specific apps from auto-detection
- Configurable save frequency and polling interval

### Game Library

- Add games manually from running processes or by browsing for an executable
- Edit game details — Name, executable, label, folder, icon
- Edit play time — Manually adjust hours/minutes for games tracked elsewhere
- Merge duplicates — Merge game hours to another, transferring play time and sessions
- Auto icon extraction from executables, or browse for a custom icon
- Launch games/software directly via exe path or Steam URI
- Install detection for Steam games and local executables

### Folders & Labels

- Colour-coded folders with optional custom icons
- Keyword-based auto-categorisation by game name, exe, or install path
- Drag-and-drop games between folders
- Folder duplication with keywords
- Custom Status labels: In-Progress, Finished, On Hold, Dropped, Forever

### Views & Search

- Tile view and list view with a saved preference
- 7 sort modes: Last Played, Name, Play Time, Label, Tracking Status, Folder, Installed
- Real-time search across name, exe, status, label and folder

### Statistics

- Daily playtime chart (30-day rolling, scrollable by month, per-game tooltips)
- Top 10 most-played games bar chart
- Label distribution breakdown
- Recent sessions with start time and duration
- Average session duration

### Steam

- Library sync via Steam Web API with automatic icon download
- Installed game detection from Steam library folders
- Periodic auto-sync (configurable interval)

### Import & Export

- Gameplay Time Tracker import with full data merge
- Excel export (.xlsx) with Games, Sessions, and Daily Playtime sheets

### Emulator Support

- ROM tracking by ROM name rather than emulator exe
- Automatic ROM path extraction from emulator command-line arguments

### System

- Auto-backup on launch with configurable retention (default: 5)
- Virtualised UI, memory optimisation, SQLite WAL, batch database operations

---

## Feedback

We are open to feedback on making this software as innovative as possible while still keeping being a simple application tracking program. If there's any ideas, bugs or general enquiries; please don't hesitate to get in contact from either within the issues section here or our support discord channels/personally messaging.

**Contact:**

- **Email:** [foehammerstudiosofficial@gmail.com](mailto:foehammerstudiosofficial@gmail.com)
- **Discord:** https://discord.gg/p9VhqGg2Qp


## Tech Stack

| Component | Technology |
|---|---|
| Framework | .NET 8.0, WPF |
| Architecture | MVVM (CommunityToolkit.Mvvm) |
| Database | SQLite (Microsoft.Data.Sqlite + Dapper) |
| Excel Export | ClosedXML |
| UI Virtualisation | VirtualizingWrapPanel |

## Screenshots

<!-- Add screenshots here -->

## Licence

Copyright (c) 2026 Foehammer Studios Ltd. All rights reserved.

  This software is provided free of charge for personal and commercial use.
  You may not modify, reverse-engineer, or redistribute this software
  without prior written permission from the copyright holder.
