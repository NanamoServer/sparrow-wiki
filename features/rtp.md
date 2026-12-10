# Random teleport

Source: <https://nanamoserver.github.io/sparrow-wiki/features/rtp>

Module `rtp` · Configuration `features/rtp.yml`

Find a safe location within a region, including on another backend. The traveler must be on this server.

## Command and permission reference

| Command | Purpose | Default permission |
| - | - | - |
| `/rtp <player> <region> [--silent]` | Teleport randomly within a configured region. | `sparrow.command.rtp[.other]` |
| `/rtp-range <player> <server> <world> <min-radius> <max-radius> [options]` | Teleport randomly within a specified square range. | `sparrow.command.rtp_range[.other]` |

### Additional permissions

| Permission | Purpose |
| - | - |
| `sparrow.rtp.staff / sparrow.rtp.vip` | Default RTP cooldown and warmup overrides. |
| `regions.<name>.permission` | Configurable permission to enter this region |

## Usage

```yaml
regions:
  wild:
    server: survival
    permission: sparrow.rtp.wild  # Permission required for this example region
    area:
      world:
        - from: [-5000, -5000]
          to: [5000, 5000]
        - from: [6000, 60, -500]  # Land only where the feet are in a block from Y 60 to 120
          to: [7000, 120, 500]
```

```text
/rtp Steve wild
/rtp-range Steve survival world 500 5000 --center-x 0 --center-z 0
```

Omit `server` to use this server; omit `permission` for unrestricted region access. A region can contain multiple worlds, and each world can list several ranges, which may overlap.

`from` and `to` are two opposite corners of a range, in either order. Blocks on the boundary belong to the range. Write both corners as `[x, z]` to use the full world height. Write both as `[x, y, z]` to require the block containing the player's feet to have a Y between them: with `60` to `120`, standing on a slab at Y 120 is allowed, but standing on top of a full block at Y 120 is not.

`rtp-range` uses a square ring, or a full square when the minimum radius is `0`. The center defaults to `(0, 0)`. `--min-y` and `--max-y` take whole numbers, limit the feet block in the same way, and must be provided together. Both commands share the RTP cooldown and accept `--silent` / `-s`.

See [Teleport options](https://nanamoserver.github.io/sparrow-wiki/teleport/overview.mdx) for cooldowns and warmups, and [Landing rules](https://nanamoserver.github.io/sparrow-wiki/teleport/processors.mdx) for destination selection.
