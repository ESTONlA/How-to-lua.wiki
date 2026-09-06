# Events

| Event | Arguments | When it fires |
| --- | --- | --- |
| `fish_hooked` | `fish_name` | A fish attaches to a fishing rod on the host. |
| `creature_killed` | `creature_name` | A creature dies on the host. |
| `boss_killed` | `boss_name` | A mini-boss or boss dies on the host. |
| `server_command` | `command_name`, `args` | A registered How to Lua command runs. |

Game events run on the host. This prevents one event from being processed once per client and keeps rewards authoritative.
