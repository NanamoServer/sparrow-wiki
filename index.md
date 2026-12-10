# Introduction

Source: <https://nanamoserver.github.io/sparrow-wiki/>

Sparrow provides everyday administration commands, homes, warps, teleport requests, random teleportation and [custom death messages](https://nanamoserver.github.io/sparrow-wiki/features/death-messages.mdx) for Paper and Folia.

Use [Commands and permissions](https://nanamoserver.github.io/sparrow-wiki/commands.mdx) as a quick reference. Feature pages cover usage and essential configuration; developers can start with the [Teleport API](https://nanamoserver.github.io/sparrow-wiki/api/teleport.mdx).

## Configuration

| File | Contents |
| - | - |
| `config.yml` | Database, Redis and other base settings. |
| `server.yml` | This server's ID, tags, and world and region aliases. |
| `commands.yml` | Command entry points, switches and permissions; restart after editing. |
| `modules.yml` | Feature module switches. |
| `features/` | Separate configuration files for each module. |

Use `/spr feature-list` in game to open the module list. Select a module to check its state and hot toggle support. Its detail dialog offers a toggle when permitted. `/spr feature-enable <module>` and `/spr feature-disable <module>` change the current state without saving it. Edit `modules.yml` to keep your choice after a reload or restart. Run `/spr reload` after editing settings; its feedback identifies changes that need a restart.

## World and region aliases

Set the names players see for this server's worlds and for areas within them in `server.yml`:

```yaml
world-aliases:
  world: Ancient Lands
region-aliases:
  - world: world
    name: Capital
    area:
      from: [-200, -200]
      to: [200, 200]
  - world: world
    name: Dungeon
    area:
      from: [100, -64, 100]
      to: [300, 0, 300]
```

Homes, warps, player information and teleport feedback show the world alias wherever a world appears; worlds without an alias show as "Unknown world". Region aliases are available to death messages as `<arg:region>`.

- `from` and `to` are two opposite corners of the region, in either order. Blocks on the boundary belong to the region.
- Write both corners as `[x, z]` to cover the full height, or both as `[x, y, z]` to include only that height range. The coordinate order matches the F3 screen.
- When regions overlap, the one listed first wins. For example, list a district before the city that contains it.
- Run `/spr reload` after editing; other backends show the new aliases as well.

Cross-server features require shared database and Redis connections, plus the Sparrow companion plugin on the proxy. PlaceholderAPI is optional for text placeholders; LuckPerms provides permission lookups. Cross-server respawn needs a plugin that syncs the death state between servers, such as SparrowSync.
