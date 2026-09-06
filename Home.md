# How to Lua

How to Lua is a Lua scripting framework for How to Fish. It loads mods from the BepInEx plugin directory and provides a narrow, host-aware API for game events, commands, timers, shared rewards, chat, and persistent data.

## Start Here

1. [Installation](Installation)
2. [Creating a Mod](Creating-a-Mod)
3. [Lua API](Lua-API)
4. [Events](Events)

The framework is intentionally sandboxed. Lua mods cannot access arbitrary CLR types, Harmony, raw Unity game objects, or the filesystem through the framework.
