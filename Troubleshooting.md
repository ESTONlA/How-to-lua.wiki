# Troubleshooting

The primary diagnostic file is `BepInEx/LogOutput.log` in the game directory. Search for `How to Lua`, the Lua mod ID, `Cannot read`, `Cannot load`, or a Lua exception. The **Lua Mods** panel shows loaded mods and runtime errors; some manifest and dependency failures are logged before a panel entry can be created.

## No Lua Mods Button

Confirm BepInEx itself loads and both `HowToLua.dll` and `MoonSharp.Interpreter.dll` are together in the plugin folder. Restart after replacing DLLs. Host a session and open the gameplay Pause menu; this beta does not add a main-menu launcher.

Check the log for the framework startup line and any Harmony patch errors. A successful build does not prove compatibility with a changed game version.

## No Mods Found

Each mod must be a direct child of the `mods` folder beside `HowToLua.dll`. Check that Windows has not named your files `main.lua.txt` or `manifest.json.txt`. The bundled example remains optional under the ZIP's `examples` folder until you move it into `mods`.

## Cannot Read or Load a Mod

Check the exact logged error and the [manifest rules](Manifest-Reference): valid JSON, supported lowercase ID, nonempty name, existing entry file, correct dependency IDs, and file-size limits. A missing or cyclic dependency blocks loading. Only one folder can use each ID.

## Command Does Nothing

Use the host's local chat input and include the slash, such as `/bonus`. A client typing the same message does not invoke a command on the host. The command's owning mod must be loaded and free of runtime errors.

Two Lua mods cannot register the same command. Names are normalized to lowercase; the callback receives only the argument table, not a player object. Check logs for registration conflicts.

## Money or Chat Does Nothing

Both actions need an active host. Startup code may run before hosting, so prefer event, timer, command, or button callbacks. Money also requires a local player and initialized economy. `htf.money(amount)` returns false when these conditions are not met.

Rewards change the shared server balance. Other players do not need the Lua mod to receive normal game money/chat updates.

## Button Is Missing or Disabled

Switch from the mod list to **Mods / Actions** and check the remaining pages. Host-only buttons are disabled on clients. Runtime failures remove the mod's actions; fix the script and reload. Registration allows up to 16 buttons per mod with 1-48 character labels.

## Instruction Limit Exceeded

The entry script and each callback may execute up to 50,000 Lua instructions. Infinite loops and sufficiently long callbacks are stopped. Divide work into short callbacks scheduled with `htf.after`; callbacks cannot yield and `coroutine` is unavailable.

## Nil Function or Unsupported API

Use the functions in [Lua API](Lua-API). The current API uses `htf.chat(message)`, `htf.money(amount)`, and `htf.command(name, callback)`, not nested functions such as `htf.chat.broadcast` or `htf.command.register`.

`io`, `os`, `debug`, `require`, `dofile`, `loadfile`, and `coroutine` are not exposed. There is no arbitrary C# access, prefab spawn API, or custom network API in this beta.

## Saved Data Looks Wrong

Values are strings: use `tonumber(value)` for arithmetic. Files are keyed by mod ID and shared across this installation's worlds. Lua-only reloads preserve those files but reset ordinary Lua variables. Stop the game before manually editing saved data and back up the file first.

## Reporting a Problem

Include the framework and game versions, whether you are hosting, the manifest, the smallest failing Lua snippet, and the relevant exception with its stack trace. Remove private notes, Steam IDs, and unrelated server data before posting logs.
