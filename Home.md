# How to Lua

How to Lua is a Lua scripting framework for How to Fish. It loads mods from the BepInEx plugin directory and provides a narrow, host-aware API for game events, commands, timers, shared rewards, chat, and persistent data.

## Start Here

1. [Installation](Installation)
2. [Creating a Mod](Creating-a-Mod)
3. [Lua API](Lua-API)
4. [Events](Events)

The framework exposes restricted Lua globals. Scripts cannot access arbitrary CLR types, Harmony, or raw Unity game objects. Persistent data is available through a per-mod API.

This is beta 0.1.0. Native menu and multiplayer behavior need in-game testing. Lua callbacks have an instruction limit but no hard memory quota; use trusted scripts.

Current additions include native mod action buttons, manifest dependencies, and player join/leave events. Prefab spawning, custom network messages, JSON tables, and version-range dependencies are not implemented.
