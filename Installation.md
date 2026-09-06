# Installation

1. Install BepInEx 5 into the How to Fish game folder.
2. Copy `HowToLua.dll` and `MoonSharp.Interpreter.dll` to `BepInEx/plugins/HowToLua/`.
3. Place each Lua mod in its own folder inside `BepInEx/plugins/HowToLua/mods/`.
4. Launch the game. Pause and open **Lua Mods** to inspect the load state or reload scripts.

The host needs How to Lua for host-owned events and commands. Client-only support is deliberately limited in the first release.

Lua mod data is stored as `BepInEx/config/HowToLua.<mod-id>.cfg`.
