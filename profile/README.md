# Gameplay Time Tracker

Gameplay Time Tracker records how long you play each game, launches your games, and backs up their save files.

> **The current stable release is [v2.0.0](https://github.com/GameplayTimeTracker/gtt-desktop/releases/tag/v2.0.0)**,
> a Windows app. Version 3 is a full rewrite for Windows and Linux. It is built in milestones and is not released yet.

## The apps

**GTT Desktop** (Windows and Linux; Tauri, Rust, Vue 3)

- automatic playtime tracking with a full session history and stats
- game launcher
- SteamGridDB artwork
- a theme engine where every surface can be customized
- local save backups
- JSON export and import, and a database backup on exit
- import of your v2 data

**GTT Cloud** (optional, self-hosted Docker image; Rust, Postgres, Vue 3)

- sync of sessions and save backups between your PCs
- a web UI with user roles
- "now playing" for friends on the same server, with private sessions
- a shared SteamGridDB proxy, so users do not need their own API key

## Repositories

| Repository | Contents |
|---|---|
| [gtt-desktop](https://github.com/GameplayTimeTracker/gtt-desktop) | GTT Desktop and the shared Vue package `@gtt/ui` |
| [gtt-server](https://github.com/GameplayTimeTracker/gtt-server) | GTT Cloud: the server and its web UI |
| [gtt-common](https://github.com/GameplayTimeTracker/gtt-common) | The wire types and the SteamGridDB client that both use |

The design documents and the roadmap are the same in all three repositories:
[docs/](https://github.com/GameplayTimeTracker/gtt-desktop/tree/rewrite/docs).

All code is licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html).
