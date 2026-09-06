# How to Lua

How to Lua is a Lua scripting framework for How to Fish. It loads mods from the BepInEx plugin directory and provides a narrow, host-aware API for game events, commands, timers, shared rewards, chat, and persistent data.

## Start Here

1. [Installation](Installation)
2. [Creating a Mod](Creating-a-Mod)
3. [Manifest Reference](Manifest-Reference)
4. [Lua API](Lua-API)
5. [Events](Events)
6. [Examples](Examples)
7. [Troubleshooting](Troubleshooting)

## Current Features

- Load and reload Lua mods without compiling C#.
- Register local-host chat commands and native action buttons.
- Listen for fish hooks, creature and boss deaths, and player joins/leaves.
- Schedule delayed and repeating callbacks.
- Broadcast chat, award shared money, and store per-mod string data.
- Declare dependencies by mod ID, with separate Lua states for each mod.

Open **Pause > Lua Mods** to inspect loaded scripts. **Mods / Actions** switches to registered buttons; **Previous** and **Next** change pages. The framework automatically loads valid mod folders unless `AutoLoadMods` is disabled in its BepInEx configuration.

The framework exposes restricted Lua globals. Scripts cannot access arbitrary CLR types, Harmony, or raw Unity game objects. Persistent data is available through a per-mod API.

This is beta 0.1.1. Native menu and multiplayer behavior need in-game testing. Lua callbacks have an instruction limit but no hard memory quota; use trusted scripts.

Current additions include native mod action buttons, manifest dependencies, and player join/leave events. Prefab spawning, custom network messages, JSON tables, and version-range dependencies are not implemented.

Documentation describes the source plugin version **0.1.1**, regardless of the version chosen in an individual Lua manifest. Source and examples live in the [How to Lua repository](https://github.com/ESTONlA/How-to-lua).

0.1.1 fixes the MoonSharp `System.Collections 4.0.10.0` load error by packaging its classic .NET 4 binary. Update both framework DLLs and restart the game; see [Troubleshooting](Troubleshooting).
