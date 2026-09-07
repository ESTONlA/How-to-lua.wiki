# Architecture

Version 0.2.0 separates the plugin bootstrap from runtime, game bridges, APIs and native UI. These are separate classes with clear ownership, not partial files for one large plugin class.

| Area | Responsibility |
| --- | --- |
| `src/HowToLuaPlugin.cs` | BepInEx startup, Harmony installation, Update orchestration and teardown. |
| `src/Runtime/LuaHost.cs` | Mod discovery/dependency loading, registrations, timer scheduling and event delivery. |
| `src/Runtime/LuaMod.cs` | One mod's script state, persistent configuration and error isolation. |
| `src/Runtime/LuaManifest.cs`, `LuaRegistrations.cs` | Manifest and callback/timer/action records. |
| `src/LuaExecution.cs` | Restricted MoonSharp globals, instruction budget, manifest ID and entry-path validation. |
| `src/Runtime/GameEventQueue.cs` | Bounded FIFO queue and deferred callback-generated events. |
| `src/Runtime/LuaValues.cs` | Convert approved CLR primitives/records into independent Lua snapshots. |
| `src/Runtime/ObservedRoutine.cs` | Preserve native coroutine yields and observe natural completion. |
| `src/Api/CoreApi.cs` | Existing commands, timers, buttons, chat, money and string-data bindings. |
| `src/Api/GameApi.cs`, `PlayerApi.cs`, `WorldApi.cs`, `LuaArguments.cs` | Namespaced gameplay bindings and validated host actions. |
| `src/Game/GameHooks.cs` | Host lifecycle, player roster, original catch/death/command hooks, guarded snapshot capture. |
| `src/Game/PlayerHooks.cs`, `ItemHooks.cs`, `WorldHooks.cs` | Domain-specific Harmony patches. |
| `src/Game/GameSnapshots.cs`, `GameEventCatalog.cs` | Stable event records and allowed event names. |
| `src/UI/LuaMenu.cs` | Existing game-styled Pause > Lua Mods panel and native buttons. |

## Adding a Hook

1. Inspect the actual installed game method and its callers. A method/event name alone is not a contract; vanilla `MoneyManager.OnItemSold` also fires for unrelated balance changes.
2. Add a narrow patch to the appropriate domain file. Use the server branch of synchronized-value callbacks to avoid duplicate host/client delivery.
3. Capture only safe primitive records, inside `GameHooks.Capture` or `Snapshot`. Never put a Unity object in the event queue.
4. Add the event to `GameEventCatalog`, document its exact arguments in [Events](Events), and provide an example where useful.
5. Extend tests. `HookContractTests` reads the built plugin and installed game with Mono.Cecil, validates every Harmony target and injected parameter, and checks the expected patch-class count. Update that count when adding/removing a patch.

For pre-operation snapshots (such as item sales or boss removal), capture data in Prefix and publish it from Postfix. Notification hooks do not give Lua permission to suppress native code. If adding a cancellable policy API later, design that separately with explicit authority and timing rules.

## Adding an API

Keep bindings in `Api`, use `LuaArguments` for validation, guard host-side actions, and return plain tables through `LuaValues`. Do not register raw Unity types as MoonSharp userdata. Read-only snapshots avoid destroyed-object handles and cross-mod table mutation. Document nil/false readiness results separately from argument errors.

## Build and Verify

```powershell
dotnet build HowToLua.csproj -c Release
dotnet run --project tests/SmokeTests.csproj -c Release
./Build-Package.ps1
```

The smoke project links the actual pure runtime helpers. It checks sandbox limits, examples, snapshots, numeric/Steam ID validation, queue overflow/deferral/reset, coroutine completion/cancellation, and installed-game patch contracts. It does not emulate a running FishNet session or verify RPC delivery/UI behavior.

Keep `MoonSharp.Reference.props`: the classic `net40-client` binary avoids the missing `System.Collections 4.0.10.0` error. Packaging also executes the staged interpreter in fresh Windows PowerShell under .NET Framework. Project references and contract-test paths currently target the local Steam installation; change them together when building elsewhere.

Update README and affected Wiki pages with API changes. The Wiki is its own Git repository. Publishing it does not publish the main source repository or create a GitHub release.
