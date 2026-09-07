# How to Lua

How to Lua is a Lua scripting framework for How to Fish. It loads mods from the BepInEx plugin directory and provides a restricted, host-aware API for gameplay events, player actions, world snapshots, commands, timers, shared rewards, chat and persistent data.

## Start Here

1. [Installation](Installation)
2. [Creating a Mod](Creating-a-Mod)
3. [Manifest Reference](Manifest-Reference)
4. [Lua API](Lua-API)
5. [Events](Events)
6. [Examples](Examples)
7. [Troubleshooting](Troubleshooting)
8. [Player and World API](Player-and-World-API)
9. [Architecture](Architecture)

## Current Features

- Load and reload Lua mods without compiling C#.
- Register local-host chat commands and native action buttons.
- Subscribe to 27 hooks covering players, vitals, items, sales, economy, bosses, islands and server lifecycle.
- Query plain player/item/world snapshot tables; heal, feed and teleport living players through host actions.
- Schedule delayed and repeating callbacks.
- Broadcast chat, award shared money, and store per-mod string data.
- Declare dependencies by mod ID, with separate Lua states for each mod.

Open **Pause > Lua Mods** to inspect loaded scripts. **Mods / Actions** switches to registered buttons; **Previous** and **Next** change pages. The framework automatically loads valid mod folders unless `AutoLoadMods` is disabled in its BepInEx configuration.

The framework exposes restricted Lua globals. Scripts cannot access arbitrary CLR types, Harmony, or raw Unity game objects. Persistent data is available through a per-mod API.

This is beta 0.2.0. The expanded hooks and actions need in-game multiplayer testing. Automated tests cover Lua execution, queue semantics, snapshots and Harmony targets against the installed game DLL. Lua callbacks have an instruction limit but no hard memory quota; use trusted scripts.

0.2.0 adds 21 events, player/world APIs, independent per-mod event snapshots and deferred bounded delivery. The original six events keep their leading arguments. Source is split into Runtime, Api, Game and UI modules. Prefab spawning, custom network messages, JSON persistence, and version-range dependencies are not implemented.

Documentation describes the source plugin version **0.2.0**, regardless of the version chosen in an individual Lua manifest. Source and examples live in the [How to Lua repository](https://github.com/ESTONlA/How-to-lua).

The MoonSharp compatibility fix from 0.1.1 remains included. Update both framework DLLs and restart the game; see [Troubleshooting](Troubleshooting).
