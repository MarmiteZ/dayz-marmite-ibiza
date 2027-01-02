# Marmite DayZ Mission Files

Welcome! This repository contains the Marmite (MetaMarmite) DayZ server mission files and profile configs for five maps. You can use these files to run the same setup on your own server, then tweak things to suit your community.

## Maps

Each map has its own folder. Pick the map you want to run and use both folders listed for it.

| Map | Profile configs | Mission folder |
|---|---|---|
| Chernarus | `Chernarus/Admin` | `Chernarus/mpmissions/marmite.chernarusplus` |
| DeerIsle | `DeerIsle/Admin` | `DeerIsle/mpmissions/marmite.deerisle` |
| Ibiza | `Ibiza/Admin` | `Ibiza/mpmissions/marmite.marmite_ibiza` |
| Nasdara | `Nasdara/Admin` | `Nasdara/mpmissions/marmite.nasdara` |
| Nyheim | `Nyheim/Admin` | `Nyheim/mpmissions/marmite.nyheim` |

## What's in each folder

- **`Admin/`**: Server profile configs, including a `serverDZ.cfg` template and the settings for DayZ Expansion (`ExpansionMod/`), TerjeMods (`TerjeSettings/`) and the Marmite mods (`Marmite/`), along with settings for other server features.
- **`mpmissions/`**: The mission and Central Economy (CE) files for that map, such as loot types, events, spawn points, animal territories and the mission's `init.c`.

## Required mods

- **[DayZ Expansion](https://steamcommunity.com/sharedfiles/filedetails/?id=2572331007)**: Use the DayZ Expansion Bundle together with [DayZ-Expansion-Licensed](https://steamcommunity.com/sharedfiles/filedetails/?id=2116157322) and the other dependencies listed on its Workshop page.
- **TerjeMods (Terje)**: Install [Terje-Core](https://steamcommunity.com/sharedfiles/filedetails/?id=3649957186) along with the Terje modules, including [Terje-Medicine](https://steamcommunity.com/sharedfiles/filedetails/?id=3649957536), [Terje-Skills](https://steamcommunity.com/sharedfiles/filedetails/?id=3649958397), [Terje-StartScreen](https://steamcommunity.com/sharedfiles/filedetails/?id=3649959402) and [Terje-Radiation](https://steamcommunity.com/sharedfiles/filedetails/?id=3649958757).
- **[Marmite Server Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3859660511)**: The MetaMarmite mods bundled into one package. Load the pack instead of the individual mods included in it.

Map mods are separate from the Server Pack. Install any map mod your chosen map needs from Steam Workshop.

## Optional mods

These add a winter look and feel. You can run the missions without them.

- **[Marmite Whiteout](https://steamcommunity.com/sharedfiles/filedetails/?id=3856721845)**: Snow-covered ground, falling snow and winter snowstorms.
- **[Marmite Thin Spread](https://steamcommunity.com/sharedfiles/filedetails/?id=3856690099)**: Light, patchy snow for a late autumn or early winter look.

Use only one of these two at a time, as they cannot be enabled together.

## How to use

1. Stop your server and back up its existing mission and profile folders.
2. Copy the chosen map's mission folder (for example, `marmite.nyheim`) into your server's `mpmissions` folder.
3. Copy that map's `Admin` folder to your server and use it as the profile folder with `-profiles=`. If you already have a profile folder, copy the contents of `Admin` into it.
4. Move or copy `serverDZ.cfg` to where your server expects its config, or point the server's `-config=` option at it.
5. Set `template` in `serverDZ.cfg` to the mission folder name, for example `template="marmite.nyheim";`.
6. Change `passwordAdmin` in `serverDZ.cfg` from `CHANGE_ME` to your own admin password, and review the other server settings.
7. Load the required mods, their dependencies and any map mod through the server's `-mod=` option. Add an optional winter mod if you want one, copy the mods' signing keys into the server's `keys` folder, then start the server.

## Passwords and excluded data

This repository is public, so the files here have been cleaned up before sharing.

- Admin passwords are redacted. `passwordAdmin` in each `Admin/serverDZ.cfg` is set to `CHANGE_ME`.
- VPP `credentials.txt`, BattlEye `BEServer*.cfg` files and BattlEye binaries are excluded.
- Persistence (`storage_*`, `terje_storage`), logs, player data and backups are excluded.

## Join the community

Have a question, found a bug, or just want to say hello? [Join the MetaMarmite Discord](https://discord.gg/xndZf7eUtf). We'd love to see you there!

If these files and mods are useful to you and you'd like to help keep the project going, you can [support MetaMarmite on Tipleo](https://tipleo.com/@metamarmite). Thank you!

For changelogs and news, visit [metamarmite.com](https://www.metamarmite.com).

## 🔒 Permissions

This work is owned by Meta Marmite. You may use it as provided, but you may not modify, unpack, repack, reupload or redistribute it, or reuse any part of it in another mod or map, without my prior permission. Server owners may still change the settings provided for configuration. To request permission, contact Meta Marmite through Discord.
