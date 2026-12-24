# crx_tornado

**Author:** I_AM_FULLYCRX (`fullcrxstiano_7`)  
**Version:** 1.0.0  
**Framework:** Standalone (Compatible with QBCore, ESX, QBox, and vMenu)

A synchronized, multi-vortex tornado system for FiveM featuring real-time server-side pathing, look-at raycast spawning, dynamic red map blips, hourly weather-based auto-spawns, and automatic 30-minute dissipation.

---

## Features

- **Server-Synchronized Multi-Vortex System:** Supports up to 10 simultaneous tornadoes (`Config.VortexLimit`) with identical movement and suction physics synced across all connected clients.
- **Look-At Raycast Spawning (`/tornado`):** Spawns a tornado directly on the surface/ground wherever your camera is aiming (up to 500m away) and sends it moving forward.
- **Dynamic Red Map Blip:** Automatically places a red tracking blip on the map for every active tornado and removes it once dissipated.
- **Hourly Weather-Based Auto-Spawner:** Rolls once every hour with a **5% base chance** to spawn a tornado at a random map location, increasing by **20x (100% chance)** during `RAIN`, `THUNDER`, or `FOGGY` weather (supports `qb-weathersync`, `Renewed-Weathersync`, and native weather fallback).
- **30-Minute Automatic Despawn:** Every spawned tornado automatically expires and clears after 30 minutes (`Config.TornadoLifetimeMinutes`).
- **Dynamic Weather & Physics:** Automatically shifts weather to `THUNDER` while active, restores weather afterward, and pulls/ragdolls nearby vehicles, peds, and players inside the vortex radius.

---

## Installation

1. Download or place the `crx_tornado` folder inside your server's `resources` directory.
2. Verify the folder structure matches:

```text
crx_tornado/
├── fxmanifest.lua
├── config.lua
├── shared/
│   └── helpers.lua
├── client/
│   ├── particle.lua
│   ├── vortex.lua
│   └── main.lua
└── server/
    └── main.lua
```

3. Add the following to your `server.cfg`:

```cfg
add_ace group.admin crx.tornado allow
ensure crx_tornado
```

4. Restart your server or run `refresh` followed by `ensure crx_tornado` in your server console.

---

## Commands

All commands require the `crx.tornado` ACE permission (`Config.AdminAce`) by default.

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/tornado` | *None* | Spawns a tornado directly where you are looking and sends it moving forward. |
| `/spawntornado` | `[count]` | Spawns `1` (or `[count]`) tornadoes around your current coordinates. |
| `/stoptornado` | *None* | Immediately stops and removes all active tornadoes. |
| `/cleartornado` | *None* | Alias for `/stoptornado` — clears all active tornadoes. |

---

## Configuration (`config.lua`)

Key settings you can customize in `config.lua`:

- **Commands & Permissions:** `Config.AdminAce`, `Config.CommandSpawn`, `Config.CommandFront`, `Config.CommandStop`, `Config.CommandClear`
- **Lifetime & Limits:** `Config.MultiVortex`, `Config.VortexLimit`, `Config.TornadoLifetimeMinutes` (default `30`), `Config.MaxLookDistance` (default `500.0`)
- **Hourly Auto-Spawner:** `Config.AutoSpawnEnabled`, `Config.AutoSpawnIntervalMinutes` (default `60`), `Config.BaseSpawnChance` (`0.05`), `Config.StormWeatherMultiplier` (`20.0`), and `Config.AutoSpawnLocations`
- **Map Blip:** `Config.ShowBlip`, `Config.BlipSprite`, `Config.BlipColor` (`1` = Red), `Config.BlipScale`, `Config.BlipLabel`
- **Physics & Visuals:** `Config.ThrowVehicles`, `Config.ThrowPeds`, `Config.ThrowPlayers`, `Config.MaxEntityDist`, `Config.HorizontalPullForce`, `Config.VerticalPullForce`, and particle layer settings

---

## Server Exports

Trigger or clear tornadoes from external scripts (such as custom weather or admin events):

```lua
-- Spawn a tornado at specific coordinates (destination is optional)
local vortexId = exports['crx_tornado']:SpawnTornado(vec3(x, y, z), vec3(destX, destY, destZ))

-- Clear all active tornadoes
exports['crx_tornado']:ClearTornadoes()
```
