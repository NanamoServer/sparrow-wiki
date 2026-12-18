# Heads

Source: <https://nanamoserver.github.io/sparrow-wiki/features/head>

Module `head` · Configuration `features/head.yml`

Get a head from a player name or UUID, or get a decorative head straight from a skin texture. Omit the source to get your own head.

## Two kinds of heads

| Kind | How to get it | Behavior |
| - | - | - |
| Textured head | Default | Keeps the skin from the moment it was obtained and never changes afterwards. The item is named "X's Head", and heads with the same skin stack. |
| Dynamic head | Add `--dynamic` | Always shows the player's current skin and follows skin changes. The item is named "Player Head". |

Each player's client looks up a dynamic head's skin from Mojang on its own. Clients with slow access to Mojang show the default skin at first. Players on offline-mode servers, and skins set by skin plugins, only display correctly while that player is online.

## Command and permission reference

| Command | Purpose | Default permission |
| - | - | - |
| `/head [source] [amount] [player] [--dynamic] [--force] [--silent]` | Obtain a player head or a textured head. | `sparrow.command.head[.other]` |

## Usage

```text
/head Notch
/head Notch 16 Steve
/head Notch 1 Steve --dynamic
/head 292009a4925b58f02c77dadc3ecef07ea4c7472f64e0fdc32ce5522489362680
```

The source can be a player name, a UUID, or a skin texture: the texture's Base64 value, a texture URL on `textures.minecraft.net`, or the texture hash at the end of that URL.

- A texture always gives a textured head with no name, and cannot be combined with `--dynamic`.
- Only skins hosted on `textures.minecraft.net` are accepted.
- The chat box accepts at most 256 characters, so long Base64 values get cut off. Use the texture URL or hash instead.

Amounts range from 1 to 6400. `--force` refreshes profile data. To use options such as `--dynamic` or `--force`, write out the amount and the recipient first. By default, Sparrow tries online player textures before the API. Source order, cache settings and endpoints are configurable.

## Configuration example

```yaml
# Try the online skin first, then the configured API
source-order: [online, api]
```
