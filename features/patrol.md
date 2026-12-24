# Patrol

Source: <https://nanamoserver.github.io/sparrow-wiki/features/patrol>

Module `patrol` · Configuration `features/patrol.yml`

Teleport to players across the network one after another, or send a player an anonymous activity check to see whether they are AFK.

## Command and permission reference

| Command | Purpose | Default permission |
| - | - | - |
| `/patrol [targets]` | Cycle through players for patrol, including across servers. | `sparrow.command.patrol` |
| `/pmsg <player>` | Send an anonymous activity check to a player, including across servers. | `sparrow.command.pmsg` |

### Additional permissions

| Permission | Purpose |
| - | - |
| `sparrow.bypass.patrol` | Exclude from patrol. Does not block `/pmsg`. |

Without a permission plugin setting, OPs have `sparrow.bypass.patrol` and are never selected. To include an OP in patrols, set the permission to `false` for them.

## Usage

```text
/patrol
/patrol Steve
/patrol @a
/pmsg Steve
```

### Patrol players

`/patrol` can only be used by players. Without a target, it chooses from everyone online across the network. With a target, it chooses only from that range: a player name can be on any server, while selectors such as `@a` cover only the current server. You are never selected yourself.

Players who have never been patrolled come first, followed by those patrolled longest ago. All staff on all servers share the same rotation. A player counts as patrolled once selected, even if the teleport then fails.

The module must also be enabled on the target's server. Whether spectators are skipped depends on `skip-spectators` on that server.

With `spectator-on-arrival` enabled, you switch to spectator mode after arriving. Your previous game mode is not restored automatically, so change it back yourself when you finish. This setting is read from the server where you run the command.

### Check whether a player is AFK

`/pmsg` asks the player to move their character and plays a repeating sound. The message does not show who sent it. It can also be run from the console.

By default, the sound plays up to 10 times, once every half second. It stops when the player moves more than half a block or changes worlds. Checking the same player again restarts the sound. You are not told whether the player responded.

The sound settings come from the player's server. If the module is disabled there, the player receives nothing, although you still see that the request was sent.

## Configuration example

```yaml
# Skip spectators when selecting a patrol target
skip-spectators: true
# Switch the patroller to spectator mode on arrival
spectator-on-arrival: false

# Activity checks with /pmsg
pmsg:
  sound:
    key: minecraft:entity.experience_orb.pickup
    volume: 1.0
    pitch: 2.0
    source: MASTER
  # Maximum number of sounds, including the first; at least 1
  sound-count: 10
  # Ticks between sounds, 20 per second; at least 1
  sound-interval: 10
  # Stop the sound when the player moves more than half a block or changes worlds
  cancel-on-move: true
```
