# Commands and permissions

Source: <https://nanamoserver.github.io/sparrow-wiki/commands>

`<argument>` is required; `[argument]` is optional. These are the default entry points and permissions. Short commands also accept `/sparrow <command>` or `/spr <command>`. Restart after editing `commands.yml`.

`[.other]` marks branches that additionally require `.other` when specifying another player. Entity selectors only select local targets; commands with cross-server support also accept a player name from another backend.

Default multiword commands use hyphens, as in `/set-home`. Its permission is `sparrow.command.set_home`.

## Multi-currency economy

Permissions follow `sparrow.command.economy.<currency ID>.<action>`. The examples use `money`. The commands `/money`, `/eco` and `/economy money` share the same permissions. For points, replace `money` with `point`. The global `history` permission covers transaction records across all currencies.

| Command | Purpose | Permission |
| - | - | - |
| `/money`, `/money balance` | Show your balance | `sparrow.command.economy.money.inspect` |
| `/money <player>`, `/money balance <player>` | Show a player’s balance | `sparrow.command.economy.money.inspect.other` |
| `/money give <player> <amount> [reason] [-s]` | Credit a wallet | `sparrow.command.economy.money.give` |
| `/money take <player> <amount> [reason] [-s]` | Debit a wallet | `sparrow.command.economy.money.take` |
| `/money set <player> <amount> [reason] [-s]` | Set a wallet balance | `sparrow.command.economy.money.set` |
| `/money pay <player> <amount> [note]` | Pay a player with an optional note of up to 32 characters | `sparrow.command.economy.money.pay` |
| `/money top [limit]` | Open the rich list | `sparrow.command.economy.money.top` |
| `/money history all` | Browse currency history | `sparrow.command.economy.history` |
| `/money history player <player>` | Filter history by player | `sparrow.command.economy.history` |
| `/money history transaction <id>` | Inspect one transaction | `sparrow.command.economy.history` |

When `transfer.allow-offline-recipient` is off, paying an offline player also requires `sparrow.command.economy.money.pay.offline`. If `transfer.permission` is set, the sender also needs that permission. History lists accept `--min`, `--max` and `--within`.

### Primary currency commands

The primary currency is the one set by `vault.currency` in `economy.yml`, money by default. These commands are unavailable when `vault.enabled` is `false`. See [Multi-currency economy](https://nanamoserver.github.io/sparrow-wiki/features/economy.mdx).

| Command | Purpose | Permission |
| - | - | - |
| `/pay <player> <amount> [note]` | Pay a player with the primary currency | `sparrow.command.economy.money.pay` |
| `/balance`, `/bal` | Show your primary currency balance | `sparrow.command.economy.money.inspect` |
| `/balance <player>`, `/bal <player>` | Show a player’s primary currency balance | `sparrow.command.economy.money.inspect.other` |

## Plugin management

| Command | Purpose | Default permission |
| - | - | - |
| `/sparrow reload [--silent]` | Reload configuration. | `sparrow.command.admin.reload` |
| `/sparrow feature-list` | Open the module management dialog (players only). | `sparrow.command.admin.feature` |
| `/sparrow feature-enable <feature>` | Enable a module immediately without saving its switch. | `sparrow.command.admin.feature` |
| `/sparrow feature-disable <feature>` | Disable a module immediately without saving its switch. | `sparrow.command.admin.feature` |
| `/sparrow routine list` | List [scheduled routines](https://nanamoserver.github.io/sparrow-wiki/features/routine.mdx) and their next check times. | `sparrow.command.admin.routine` |
| `/sparrow routine run <name>` | Run a routine once, right now. | `sparrow.command.admin.routine` |
| `/sparrow routine reload` | Reload routine files. | `sparrow.command.admin.routine` |

Use `death_messages` as the feature name to manage [Death messages](https://nanamoserver.github.io/sparrow-wiki/features/death-messages.mdx). Edit `modules.yml` to keep module switches after a reload or restart.

### Welcomes and network announcements

The default [greetings rules](https://nanamoserver.github.io/sparrow-wiki/features/greetings.mdx) use these permissions.

| Permission | Purpose |
| - | - |
| `sparrow.greetings.silent` | Suppress the player's public announcements. Private welcomes still apply. |
| `sparrow.greetings.vip` | Select the VIP login announcement for a returning player. |

## Administration and player records

| Command | Purpose | Default permission |
| - | - | - |
| `/maintenance [true\|false] [--all] [--tag <tag>]` | Change maintenance mode. | `sparrow.command.maintenance` |
| `/max-players [amount]` | View or change the player limit; -1 restores the original limit. | `sparrow.command.max_players` |
| `/kick <targets> [reason] [--silent]` | Kick players, including across servers. | `sparrow.command.kick` |
| `/ban <player\|player-ip\|ip> <target> [reason] [--time <duration>] [--force] [--silent]` | Ban an account or IP. | `sparrow.command.ban` |
| `/unban <player\|player-ip\|ip> <target> [--silent]` | Lift an account or IP ban. | `sparrow.command.unban` |
| `/unban-id <id> [--silent]` | Revoke a ban by record ID. | `sparrow.command.unban_id` |
| `/ban-info <id>` | Open a ban record (players only). | `sparrow.command.ban_info` |
| `/ban-history <all\|player <player>\|ip <ip>> [options]` | Browse ban history (players only). | `sparrow.command.ban_history` |
| `/player-info <name-or-uuid>` | View player records and ban status. | `sparrow.command.player_info` |
| `/player-uuid <name>` | Look up a player's UUID. | `sparrow.command.player_uuid` |
| `/name-history <name-or-uuid>` | View name history. | `sparrow.command.name_history` |
| `/ip-history <player <name>\|uuid <uuid>\|ip <ip>>` | View a player's IP history or records for an IP. | `sparrow.command.ip_history` |

`/player-info`, `/name-history` and `/ip-history` open player-only dialogs. From a profile, the available actions depend on your permissions. You can open name, IP or ban history, or travel to the recorded logout location. Select an IP in the history dialog to see which players used it.

## Players and entities

| Command | Purpose | Default permission |
| - | - | - |
| `/give <player> <item> [count]` | Give vanilla or CraftEngine items, including across servers. | `sparrow.command.give` |
| `/heal [player [--value <amount>]]` | Restore health and fill hunger and saturation; effects are unchanged. | `sparrow.command.heal[.other]` |
| `/feed [player [--value <amount>]]` | Restore food level. | `sparrow.command.feed[.other]` |
| `/air <player> [--value <amount>]` | Set remaining air; omit the value to refill it. | `sparrow.command.air` |
| `/fly [player [enabled]]` | Toggle flight or set it for a named player. | `sparrow.command.fly[.other]` |
| `/fly-speed <speed> [player]` | Set flight speed from -1 to 1. | `sparrow.command.fly_speed[.other]` |
| `/walk-speed <speed> [player]` | Set walking speed from -1 to 1. | `sparrow.command.walk_speed[.other]` |
| `/burn <time> [targets]` | Set entities on fire; durations accept units such as 5s. | `sparrow.command.burn[.other]` |
| `/extinguish [targets]` | Extinguish entities. | `sparrow.command.extinguish[.other]` |
| `/smite <targets> [--effect]` | Strike entities with lightning; --effect is visual only. | `sparrow.command.smite` |
| `/look <face <face>\|location <x> <y> <z>\|entity <entity>> [targets]` | Change facing direction. | `sparrow.command.look[.other]` |
| `/knockback <x> <y> <z> [player]` | Apply knockback. | `sparrow.command.knockback[.other]` |
| `/hat [player]` | Wear one main-hand item as a hat. | `sparrow.command.hat[.other]` |
| `/respawn [player]` | Respawn a dead player. | `sparrow.command.respawn[.other]` |
| `/afk [player <on\|off> [-s]]` | Toggle your own [AFK](https://nanamoserver.github.io/sparrow-wiki/features/afk.mdx) status, or set it for a local player. | `sparrow.command.afk[.other]` |
| `/suicide` | Kill yourself. | `sparrow.command.suicide` |
| `/patrol [targets]` | Cycle through players for patrol, including across servers. | `sparrow.command.patrol` |
| `/pmsg <player>` | Send an anonymous [activity check](https://nanamoserver.github.io/sparrow-wiki/features/patrol.mdx) to a player, including across servers. | `sparrow.command.pmsg` |
| `/force-say <player> <text>` | Make a local player send a chat message. | `sparrow.command.force_say` |
| `/sudo <player> <command>` | Make a player execute a command with their own permissions, including across servers. | `sparrow.command.sudo` |

## Teleportation

| Command | Purpose | Default permission |
| - | - | - |
| `/world <world> [targets] [--location <x> <y> <z>] [--unsafe]` | Travel to a world on this server. | `sparrow.command.world[.other]` |
| `/top-block [targets]` | Move to the top of the current block column. | `sparrow.command.top_block[.other]` |
| `/tp-offline <player> [target] [--silent]` | Send yourself or a local target to a player's recorded logout location. | `sparrow.command.tp_offline` |
| `/sparrow tp [targets] <destination> [-s]` | Teleport yourself or local entities to a local entity, as vanilla `/tp` does. | `sparrow.command.tp[.other]` |
| `/sparrow tppos <x> <y> <z> [targets] [--rotation <yaw> <pitch>] [--facing <x> <y> <z>\|--facing-entity <entity>] [-s]` | Teleport yourself or local entities to coordinates in the current world. | `sparrow.command.tppos[.other]` |
| `/server <server> [targets]` | Transfer to another backend. | `sparrow.command.server[.other]` |
| `/spawn` | Travel to the configured spawn. | `sparrow.command.spawn` |
| `/back [player] [--unsafe] [--silent]` | Return to the previous teleport departure point. | `sparrow.command.back[.other]` |
| `/death-back [player] [--unsafe] [--silent]` | Return to the last death location. | `sparrow.command.death-back[.other]` |
| `/rtp <player> <region> [--silent]` | Teleport randomly within a configured region. | `sparrow.command.rtp[.other]` |
| `/rtp-range <player> <server> <world> <min-radius> <max-radius> [options]` | Teleport randomly within a specified square range. | `sparrow.command.rtp_range[.other]` |
| `/warp <name> [player]` | Travel to a warp, with support for cross-server players. | `sparrow.command.warp[.other]` |
| `/set-warp <name>` | Create a warp at your position. | `sparrow.command.set_warp` |
| `/del-warp <name>` | Delete a warp. | `sparrow.command.del_warp` |
| `/warp-list` | Open the list of visible warps (players only). | `sparrow.command.warp_list` |
| `/edit-warp <name> [rename <new_name>\|relocate]` | View, rename or relocate a warp. | `sparrow.command.edit_warp` |
| `/home [name]` | Travel to your home; player.name selects another owner's home. | `sparrow.command.home[.other]` |
| `/set-home [name]` | Create a home at your position; the default name is home. | `sparrow.command.set_home` |
| `/del-home <name>` | Delete a home; accepts player.name. | `sparrow.command.del_home[.other]` |
| `/home-list [owner]` | Open your or another owner’s home list (players only). | `sparrow.command.home_list[.other]` |
| `/edit-home <name> [rename <new_name>\|relocate]` | View, rename or relocate a home; accepts player.name. | `sparrow.command.edit_home[.other]` |
| `/sparrow del-all-homes [--player <player>] [--server <server>] [--world <world>]` | Bulk delete from console; at least one filter, no confirmation. | `sparrow.command.del_all_homes` |
| `/tpa <player>` | Ask to teleport to another player. | `sparrow.command.tpa` |
| `/tpa-here <player>` | Ask another player to teleport to you. | `sparrow.command.tpa_here` |
| `/tpa-accept [player]` | Accept a request; defaults to the most recent one. | `sparrow.command.tpa_accept` |
| `/tpa-deny [player]` | Deny a request; defaults to the most recent one. | `sparrow.command.tpa_deny` |
| `/tpa-cancel [player]` | Cancel an outgoing request; omit the player to cancel all. | `sparrow.command.tpa_cancel` |

## Containers and items

| Command | Purpose | Default permission |
| - | - | - |
| `/workbench [player] [--title <text>]` | Open a crafting table. | `sparrow.command.workbench[.other]` |
| `/anvil [player] [--title <text>]` | Open an anvil. | `sparrow.command.anvil[.other]` |
| `/grindstone [player] [--title <text>]` | Open a grindstone. | `sparrow.command.grindstone[.other]` |
| `/smithing-table [player] [--title <text>]` | Open a smithing table. | `sparrow.command.smithing_table[.other]` |
| `/stonecutter [player] [--title <text>]` | Open a stonecutter. | `sparrow.command.stonecutter[.other]` |
| `/cartography-table [player] [--title <text>]` | Open a cartography table. | `sparrow.command.cartography_table[.other]` |
| `/enchantment-table [player] [--title <text>]` | Open an enchanting table. | `sparrow.command.enchantment_table[.other]` |
| `/loom [player] [--title <text>]` | Open a loom. | `sparrow.command.loom[.other]` |
| `/ender-chest [player] [--title <text>]` | Have the player open their own ender chest. | `sparrow.command.ender_chest[.other]` |
| `/clear-inv <player>` | Clear inventory, equipment, cursor and crafting slots. | `sparrow.command.clear_inv` |
| `/clear-ender <player>` | Clear an ender chest. | `sparrow.command.clear_ender` |
| `/repair <player> [--slot <slot>] [--value <amount>]` | Repair an equipment slot; defaults to a full main-hand repair. | `sparrow.command.repair` |
| `/repair-all <player>` | Repair inventory and equipment. | `sparrow.command.repair_all` |
| `/item-damage <player> <value>` | Set main-hand item damage. | `sparrow.command.item_damage` |
| `/enchant <player> <enchantment> [level] [--slot <slot>] [--check]` | Edit an enchantment; negative levels remove it, --check applies vanilla limits. | `sparrow.command.enchant` |
| `/item-name [name] [--json]` | View or edit your main-hand item\_name. | `sparrow.command.item_name` |
| `/custom-name [name] [--json]` | View or edit your main-hand custom\_name. | `sparrow.command.custom_name` |
| `/item-lore editor` | Open the multiline editor for your main-hand item (players only). | `sparrow.command.item_lore` |
| `/item-lore edit --operation <operation> [--player <player>] [--slot <slot>] [--line <line>] [--lore <text>]` | Edit lore in the selected slot. Defaults to yourself and your main hand. | `sparrow.command.item_lore[.other]` |
| `/custom-model-data [value]` | View or edit the first custom model data float. | `sparrow.command.custom_model_data` |
| `/color <color> [player]` | Dye the main-hand item. | `sparrow.command.color[.other]` |
| `/more [amount] [player] [--silent]` | Replenish or copy the main-hand item. | `sparrow.command.more` |
| `/head [source] [amount] [player] [--dynamic] [--force] [--silent]` | Obtain a player head or a textured head. | `sparrow.command.head[.other]` |

## Waypoints

Showing or stopping a marker for another viewer with `--viewer <player>` requires `sparrow.command.waypoint.other` in addition to the base permission. Following another player yourself only requires the base permission. See [command options and examples](https://nanamoserver.github.io/sparrow-wiki/api/waypoint.mdx#waypoint-commands).

| Command | Purpose | Permission |
| - | - | - |
| `/waypoint track pos <x> <y> <z> [--world <world>] [options]` | Mark a fixed position. | `sparrow.command.waypoint[.other]` |
| `/waypoint track player <player> [options]` | Follow a player on this server. | `sparrow.command.waypoint[.other]` |
| `/waypoint track entity <entity> [options]` | Follow a loaded entity. | `sparrow.command.waypoint[.other]` |
| `/waypoint stop [--viewer <player>] [--id <id>]` | Stop the command waypoint with this ID (default `default`). | `sparrow.command.waypoint[.other]` |

## Messages and displays

| Command | Purpose | Default permission |
| - | - | - |
| `/broadcast <message> [--silent]` | Broadcast a message across the network. | `sparrow.command.broadcast` |
| `/actionbar <targets> <message> [--silent]` | Send an action bar. | `sparrow.command.actionbar` |
| `/title <targets> <fadeIn> <stay> <fadeOut> <message> [--silent]` | Send a title; durations are in ticks. | `sparrow.command.title` |
| `/toast <targets> <type> <item> <message> [--silent]` | Display an advancement toast. | `sparrow.command.toast` |
| `/totem-animation <targets> <item> [--silent]` | Play a totem animation using the specified item. | `sparrow.command.totem_animation` |
| `/clear-chat [player]` | Clear chat; defaults to everyone on this server. | `sparrow.command.clear_chat` |
| `/demo [player]` | Show the demo screen. | `sparrow.command.demo` |
| `/credits [player]` | Show the credits. | `sparrow.command.credits` |
| `/distance [--max-distance <distance>] [--disable-marker]` | Measure the distance along your line of sight. | `sparrow.command.distance` |
| `/highlight [targets] [options]` | Highlight a region's blocks. | `sparrow.command.highlight` |

## Additional syntax

- `ban-history` accepts `--active`, `--within <duration>` and `--operator <name>`. Turn pages in the dialog. See [Bans](https://nanamoserver.github.io/sparrow-wiki/features/ban.mdx).
- `rtp-range` accepts `--center-x`, `--center-z`, `--min-y`, `--max-y` and `--silent`; see [Random teleport](https://nanamoserver.github.io/sparrow-wiki/features/rtp.mdx).
- The `rename` and `relocate` branches of `edit-home` and `edit-warp` require `.rename` and `.relocate` appended to the base permission. Editing another owner's home also requires `.other`.
- See the [command options](https://nanamoserver.github.io/sparrow-wiki/features/highlight.mdx) and the [Highlight API](https://nanamoserver.github.io/sparrow-wiki/api/highlight.mdx).
- `tp` and `tppos` Coordinates and `--rotation` accept `~` and `^`, measured from the command source, so `execute positioned/at/in` applies. Without `--rotation`, targets keep their own facing. `--facing-entity` faces the feet of a local entity. `.other` is required only when the targets include someone other than yourself.

Messages and item text use MiniMessage. Use `<papi:placeholder>` or `<papi:placeholder:default>` for PlaceholderAPI. `item-name` and `custom-name` accept JSON with `--json`.

### Item lore

In `/item-lore editor`, each line is one lore entry. Clear the editor and save to remove all lore. To append a line, use `/item-lore edit --operation insert --lore <gold>Treasure`. Line numbers start at 1. Only `insert` can omit `--line`. The other operations are `edit`, `remove`, `up` and `down`. Both `insert` and `edit` require MiniMessage text in `--lore`. From console, specify a local online player with `--player`. Editing another player requires `sparrow.command.item_lore.other`.

## Other permissions

| Permission | Purpose |
| - | - |
| `sparrow.bypass.maintenance` | Allow entry during maintenance. |
| `sparrow.bypass.afk` | Never marked AFK automatically or kicked for idling. |
| Configured [elevator](https://nanamoserver.github.io/sparrow-wiki/features/elevator.mdx) `use_permission` | Grant this node to ride that block type. Empty by default, allowing everyone. |
| `sparrow.bypass.player_limit` | Allow entry when full. |
| `sparrow.bypass.patrol` | Exclude from patrol. |
| `sparrow.notify.ban` | Receive ban and unban notices. |
| `sparrow.bypass.tpa_cooldown` | Skip request and denial cooldowns. |
| `sparrow.home.limit.<amount> / sparrow.home.limit.unlimited` | Override the home limit. |
| `sparrow.warp.use.<lowercase-name>` | Allow access to a warp when permission-restrict is enabled. |
| `sparrow.back.staff / sparrow.back.vip` | Default Back cooldown and warmup overrides. |
| `sparrow.deathback.staff / sparrow.deathback.vip` | Default DeathBack cooldown and warmup overrides. |
| `sparrow.rtp.staff / sparrow.rtp.vip` | Default RTP cooldown and warmup overrides. |
| `sparrow.tpa.staff / sparrow.tpa.vip` | Default TPA teleport cooldown and warmup overrides. |
| `sparrow.home.teleport.staff / sparrow.home.teleport.vip` | Default Home cooldown and warmup overrides. |
| `sparrow.warp.teleport.staff / sparrow.warp.teleport.vip` | Default Warp cooldown and warmup overrides. |
| `sparrow.spawn.staff` | Default Spawn cooldown and warmup override. |

Teleport override permissions are configurable in each feature's `teleport-options.overrides`; RTP region permissions use `regions.<name>.permission`.

## Online time

[Online time guide](https://nanamoserver.github.io/sparrow-wiki/features/online-time.mdx)

Reports are available in game only. You can also use `/sparrow analytics` in place of `/spr analytics`.

| Command | Purpose | Permission |
| - | - | - |
| `/spr analytics` | Open overview | `sparrow.command.analytics` |
| `/spr analytics new [date]` | New registrations | `sparrow.command.analytics` |
| `/spr analytics retention` | Exact-day retention | `sparrow.command.analytics` |
| `/spr analytics player <player>` | Player records | `sparrow.command.analytics` |
| `/spr analytics calendar <player> [month]` | Records for a month | `sparrow.command.analytics` |
