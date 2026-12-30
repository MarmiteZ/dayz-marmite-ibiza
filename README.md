# Marmite-Dayz-Mission-Files

Sanitized DayZ server Admin and mpmissions files for the MetaMarmite maps.

This repository is public. Admin passwords are redacted, and credentials, player data, persistence, logs and backups are not included.

## Maps

| Map | Admin | mpmissions |
|---|---|---|
| Chernarus | `Chernarus/Admin` | `Chernarus/mpmissions/marmite.chernarusplus` |
| DeerIsle | `DeerIsle/Admin` | `DeerIsle/mpmissions/marmite.deerisle` |
| Ibiza | `Ibiza/Admin` | `Ibiza/mpmissions/marmite.marmite_ibiza` |
| Nasdara | `Nasdara/Admin` | `Nasdara/mpmissions/marmite.nasdara` |
| Nyheim | `Nyheim/Admin` | `Nyheim/mpmissions/marmite.nyheim` |

## Passwords and excluded data

- `passwordAdmin` in each `Admin/serverDZ.cfg` is set to `CHANGE_ME`. Replace it with your own admin password before starting a server.
- VPP `credentials.txt`, BattlEye `BEServer*.cfg` files and BattlEye binaries are excluded.
- Player data, persistence (`storage_*`, `terje_storage`), logs and backups are excluded.

## Install

1. Copy the map's `Admin` folder to the server profile folder used by `-profiles=`.
2. Copy the mission folder (for example `marmite.marmite_ibiza`) into the server `mpmissions` folder.
3. Set `template` in `serverDZ.cfg` to that mission folder name.
4. Set `passwordAdmin` to your own admin password. It is stored here as `CHANGE_ME`.

Map mods are on Steam Workshop. Changelog and news: https://www.metamarmite.com/
