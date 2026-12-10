# AFK

Source: <https://nanamoserver.github.io/sparrow-wiki/features/afk>

Module `afk` · Configuration `features/afk.yml`

Mark idle players as AFK, and optionally kick them or send them to another server after a long idle period. Other servers in the network can see who is AFK through placeholders.

The module is off by default. Set `afk: true` in `modules.yml` to turn it on.

## Command and permission reference

| Command | Purpose | Default permission |
| - | - | - |
| `/afk` | Toggle your own AFK status. | `sparrow.command.afk` |
| `/afk <player> <on\|off> [-s]` | Set the AFK status of a player on this server. | `sparrow.command.afk.other` |

### Additional permissions

| Permission | Purpose |
| - | - |
| `sparrow.bypass.afk` | Never marked AFK automatically and never kicked for idling. `/afk` still works. |

Without a permission plugin setting, OPs have `sparrow.bypass.afk`. To include an OP in idle checks, set the permission to `false` for them.

## Usage

```text
/afk
/afk Steve on
/afk Steve off -s
```

`/afk` only toggles your own status. To change someone else's status, name the player and choose `on` or `off`. `-s` changes the status quietly: the player gets no message, and the enter or leave commands are not run.

### What counts as activity

A player who has done nothing for `idle-time` seconds is marked AFK. Any of the following brings them back right away and restarts the idle timer:

- Pressing or releasing a movement key, jump, sneak or sprint
- Turning the camera
- Chatting or running a command
- Breaking, placing, attacking, using an item or interacting with a block or entity
- Changing the held item, clicking in an inventory, crafting, trading, renaming or editing signs and books
- Clicking a dialog button or the respawn button

Movement the player did not make does not count. Being pushed by water, bubble columns, pistons or other players, taking knockback, falling, riding a minecart or being teleported by the server all leave the player AFK. Holding a key down counts once, when it is pressed. `/afk` itself does not count, so a player can use it to leave AFK.

AFK status is tracked per server and is not saved. A player who joins or switches servers starts with a fresh idle timer.

### Idle kick

`kick.time` is the total idle time, counted from the player's last activity, before the timeout. When it is reached, the `timeout` commands run first. The player is then kicked, or sent to the server in `kick.server` if one is set. If the transfer fails, the player is kicked instead. Players with `sparrow.bypass.afk` are never kicked.

### Commands

`commands.enter`, `commands.leave` and `commands.timeout` run as the console when a player goes AFK, comes back and times out. A leading `/` is optional. They accept:

| Tag | Value |
| - | - |
| `<arg:player>` | Player name |
| `<arg:uuid>` | Player UUID |
| `<arg:time>` | In `leave`, how long the player was AFK; in `timeout`, how long they were idle. Not available in `enter`. |
| `<papi:...>` | A PlaceholderAPI placeholder for this player |

Other MiniMessage tags are kept as written, so commands such as `/broadcast` can still read their own formatting. The enter and leave commands are skipped for vanished players and when `-s` is used. The timeout commands always run. A player who leaves the server while AFK does not trigger the leave commands.

## PlaceholderAPI

These placeholders read the network-wide AFK status, so they also work for a player on another server.

| Placeholder | Result |
| - | - |
| `%sparrowafk_status%` | `true` if the player is AFK, otherwise `false` |
| `%sparrowafk_time%` | How long the player has been AFK; empty when not AFK |

## Configuration example

```yaml
# Mark players AFK after 5 minutes; -1 leaves only /afk
idle-time: 300
# Tell the player when they go AFK and come back
notify-self: true

kick:
  # Total idle seconds before the timeout; -1 turns it off
  time: 1800
  # Send the player to the lobby instead of kicking them
  server: 'lobby'

commands:
  enter:
  - 'broadcast <gray><arg:player> is now AFK --local'
  leave:
  - 'broadcast <gray><arg:player> is back after <arg:time> --local'
  timeout: []
```
