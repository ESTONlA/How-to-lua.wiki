# Installation

1. Install BepInEx 5 into the How to Fish game folder.
2. Copy `HowToLua.dll` and `MoonSharp.Interpreter.dll` to `BepInEx/plugins/HowToLua/`.
3. Place each Lua mod in its own folder inside `BepInEx/plugins/HowToLua/mods/`.
4. Launch the game. Pause and open **Lua Mods** to inspect the load state or reload scripts.

The host needs How to Lua for host-owned events and commands. Client-only support is deliberately limited in the first release.

Lua mod data is stored as `BepInEx/config/HowToLua.<mod-id>.cfg`.

## Folder Layout

Use the game directory containing `How to Fish.exe`. For the default Steam installation, that is often:

```text
C:\Program Files (x86)\Steam\steamapps\common\How to Fish\How to Fish
```

The final layout should be:

```text
How to Fish/
  How to Fish.exe
  BepInEx/
    plugins/
      HowToLua/
        HowToLua.dll
        MoonSharp.Interpreter.dll
        mods/
          welcome-example/
            manifest.json
            main.lua
```

Lua folders must be directly inside `mods`. An extra folder such as `mods/downloaded-archive/welcome-example/` will prevent discovery. The loader looks for `mods` next to `HowToLua.dll`.

## Try the Bundled Example

1. Extract the framework package into the game directory so its `BepInEx` folder merges with the existing one.
2. Copy the package's `examples/welcome` folder into `BepInEx/plugins/HowToLua/mods/`. The example is optional and is not enabled merely by extracting the package.
3. Launch the game and host a session.
4. Open **Pause > Lua Mods** and check that **Welcome Example** is loaded.
5. Return to gameplay and enter `/bonus` in chat. This example awards $25 to the shared balance each time the host runs it.
6. Under **Mods / Actions**, use **Welcome Example: Show catch count** to broadcast the stored catch count.

The example tracks fish hooked after its handler loads. It does not import previous catches or identify the player who hooked a fish.

## Updating and Removing Mods

Restart the game after replacing either DLL. Lua-only edits can be applied with **Reload Lua Mods**. Reload affects every Lua mod, including its timers and local variables; saved data remains.

When upgrading from 0.1.0, replace **both** DLLs using the 0.1.1 package. Its MoonSharp DLL uses the `net40-client` build; the old `netstandard1.6` DLL triggers a missing `System.Collections 4.0.10.0` error. A full game restart is required to unload the old assembly. No Lua scripts or data need to be deleted.

To remove a Lua mod, move its folder outside `mods`, then reload. Its saved `.cfg` file remains until you remove it separately. Back up that file before resetting data.

## Who Needs It?

For the current host-side events, commands, chat messages, and shared rewards, the host installs the framework and scripts. Other players receive normal game chat and money updates. They do not gain the Lua Mods page unless they install the framework themselves. `hostOnly: false` permits local timers/actions on clients, but does not distribute scripts, synchronize Lua data, or let clients execute host commands.

See [Troubleshooting](Troubleshooting) if the menu, script, or dependency does not load.
