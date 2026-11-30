# PlayerDataKit

A Swift Package for reading Minecraft Java Edition save data and presenting an "all players × all game instances" stats dashboard in SwiftUI. This package is maintained for [Swift Craft Launcher](https://github.com/suhang12332/Swift-Craft-Launcher).

## Features

- Scans multiple game instances and discovers `saves` directories
- Aggregates per-player stats by UUID (play time, deaths, kills, advancements, distance, and more)
- Parses `stats/*.json`, `advancements/*.json`, and `level.dat` (NBT + gzip)
- SwiftUI report panel with player/save filters, leaderboards, share charts, and heatmaps
- Injectable player name and avatar providers for launcher account integration
- Localized UI strings (default `zh-Hans`)
- No networking logic

## Entry Points

- `AllPlayersMultiGameStatsController`: loading, filtering, and state for the stats panel
- `AllPlayersMultiGameStatsHeaderContent`: title and player/save pickers
- `AllPlayersMultiGameStatsReportSection`: full SwiftUI report section
- `GameInstanceReportEntries.build(sources:savesDirectoryName:)`: builds report entries from instance roots
- `MinecraftPlayerIdentity`: player UUID normalization helpers

## Requirements

- Swift 6
- macOS 14
