# Events

| Event | Arguments | When it fires |
| --- | --- | --- |
| `fish_hooked` | `fish_name` | A fish attaches to a fishing rod on the host. |
| `creature_killed` | `creature_name` | A creature dies on the host. |
| `boss_killed` | `boss_name` | A mini-boss or boss dies on the host. |
| `server_command` | `command_name`, `args` | A registered How to Lua command runs. |
| `player_joined` | `name`, `steam_id` | Host roster polling first observes a player with a nonzero Steam ID. |
| `player_left` | `name`, `steam_id` | A previously observed player leaves the host roster. |

Game events run on the host. This prevents one event from being processed once per client and keeps rewards authoritative.

`fish_hooked` means attachment to a rod, not landing or selling the fish. It fires at most once per fish instance during a host session. Death events use a server health transition from positive HP to zero or below; they do not identify the killer and may include environmental deaths. A boss also triggers `creature_killed`.

Roster checks run once per second and include the host. Existing players are observed as joins on the first poll. Very short connections between polls can be missed. Steam IDs are strings; zero-ID/LAN players are not reported by these two events.

Commands are local-host chat commands only. Client chat does not invoke them. Each listener receives its own argument table for `server_command`.
