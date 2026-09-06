# Examples

Each example below is a separate `main.lua`. Use its own mod folder and a [manifest](Manifest-Reference) with `hostOnly: true`. Reload from **Pause > Lua Mods** after edits.

## Persistent Crew Catch Counter

```lua
local catches = tonumber(htf.get_data("catches", "0")) or 0

htf.on("fish_hooked", function(fish_name)
  catches = catches + 1
  htf.set_data("catches", tostring(catches))
  htf.log("Catch " .. catches .. ": " .. fish_name)
end)

htf.button("Show catches", function()
  htf.chat("Crew catches: " .. catches)
end)
```

Counts rod attachments observed by the host. The stored count survives reloading scripts and restarting the game. It is shared across worlds on this installation, not per player.

## Boss Reward

```lua
htf.on("boss_killed", function(boss_name)
  if htf.money(100) then
    htf.chat("Defeated " .. boss_name .. ". Crew reward: $100.")
  end
end)
```

Mini-bosses also trigger this event. Environmental deaths may count. The callback does not receive killer information.

## Host Announcement Command

```lua
htf.command("crew", function(args)
  local message = table.concat(args, " ")
  if message == "" then
    htf.log("Usage: /crew message")
    return
  end
  htf.chat(string.sub(message, 1, 120))
end)
```

The host types `/crew Return to the boat`. Command arguments are split at spaces; quotation marks do not group words. Keep the manifest display name short so the message and its prefix fit the 200-character limit.

## Delayed Welcome

```lua
htf.on("player_joined", function(player_name, steam_id)
  htf.log("Joined: " .. player_name .. " (" .. steam_id .. ")")
  htf.after(2, function()
    if htf.is_host() then
      htf.chat("Welcome, " .. string.sub(player_name, 1, 40))
    end
  end)
end)
```

This is a broadcast, not a private message. The roster event includes the host and players already present on the first poll. It does not guarantee the named player is still connected two seconds later.

## Repeating Notice

```lua
htf.every(300, function()
  htf.chat("Crew notice: check your equipment before leaving.")
end)
```

Timers use unscaled time and include time spent paused. Host-only timers wait until hosting. Repeating timers resume with one callback, without replaying all missed intervals. Reloading clears and recreates the timer.
