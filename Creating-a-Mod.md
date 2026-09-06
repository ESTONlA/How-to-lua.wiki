# Creating a Mod

Create one folder per mod:

```text
mods/my-first-mod/
  manifest.json
  main.lua
```

Example manifest:

```json
{
  "id": "my-first-mod",
  "name": "My First Mod",
  "version": "1.0.0",
  "author": "Your Name",
  "entry": "main.lua",
  "hostOnly": true
}
```

Example script:

```lua
htf.on("creature_killed", function(creature_name)
  htf.chat("Defeated " .. creature_name)
end)

htf.command("hello", function(args)
  htf.chat("Hello from Lua.")
end)
```

Reload from the **Lua Mods** Pause-menu page after editing. A failed script is isolated and reported in BepInEx output.
