# Multi-currency economy

Source: <https://nanamoserver.github.io/sparrow-wiki/features/economy>

Set `economy: true` in `modules.yml` and restart. Use `/money` or `/eco` for money and `/point` for points. Money is also the default primary currency, so `/pay` and `/balance` work with it directly. Each wallet starts at zero for each currency.

## Command and permission reference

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

If a player’s name matches a subcommand such as `pay` or `top`, `/money <player>` runs the subcommand. Use `/money balance <player>` for that player.

## Primary currency commands

The primary currency is the one set by `vault.currency` in `economy.yml`, money by default. These commands do the same as their `/money` counterparts, use the same permissions and work without Vault installed.

| Command | Purpose | Permission |
| - | - | - |
| `/pay <player> <amount> [note]` | Pay a player with the primary currency | `sparrow.command.economy.money.pay` |
| `/balance`, `/bal` | Show your primary currency balance | `sparrow.command.economy.money.inspect` |
| `/balance <player>`, `/bal <player>` | Show a player’s primary currency balance | `sparrow.command.economy.money.inspect.other` |

- Set `vault.enabled` to `false` to turn all of them off.
- `/pay` is unavailable when `transfer.enabled` is `false` for the primary currency.
- To rename or disable a command, edit `pay` and `balance` in `commands.yml`.

Restart after changing any of these settings.

**Check currency aliases before upgrading.** Names in a currency’s `commands.aliases` cannot match an existing Sparrow command. Remove `pay`, `balance` and `bal` from them before upgrading. Otherwise Sparrow will not start, and the console names the currency file at fault.

## Grant access by currency

To let players see their own money and points but only check other players’ money, grant the player group these three permissions.

| Permission | Access |
| - | - |
| `sparrow.command.economy.money.inspect` | View your own money |
| `sparrow.command.economy.point.inspect` | View your own points |
| `sparrow.command.economy.money.inspect.other` | Check a named player’s money |

Supplying a name or UUID requires `inspect.other` for that currency, even for your own account. To keep points private, check whether the group inherits access to other players’ points, the points leaderboard (`sparrow.command.economy.point.top`) or global transaction history.

**When upgrading**, grant permissions separately for each currency. Of the old global operation permissions, only `sparrow.command.economy.history` still works. For example, replace `sparrow.command.economy.inspect.other` with `sparrow.command.economy.money.inspect.other` to allow balance checks for money only. For a custom currency, use its configuration filename without `.yml` as the ID.

## Balance display

By default, both personal and targeted balance queries use the currency’s `balance.precision` setting. For targeted queries, the `command.economy.inspect` message uses `<arg:0>` for the player name and `<arg:1>` for the formatted balance. Adding `<arg:2>` reveals the exact balance to everyone who can run that query.

Upgrades preserve existing language files. If exact balances still appear, edit the relevant files in `plugins/Sparrow/translations/` and remove the entire parenthetical phrase containing `<arg:2>` from that message.

## Default configuration

**Economy configuration files**

- `plugins/Sparrow`
  - `modules.yml` — Enable the economy module here.
  - `features`
    - `economy`
      - `economy.yml` — Set history page size, retention and the primary currency.
      - `currencies`
        - `money.yml` — Display format, command aliases and transfer rules for money.
        - `point.yml` — Points display as whole numbers and disable player transfers by default.

### economy.yml

```yaml
vault:
  enabled: true  # Enable primary currency commands, plus the integration when Vault is installed.
  currency: "money"  # Primary currency; use the file name without .yml.

history:
  retention-days: 90  # Days from the transaction date; 0 keeps records indefinitely.
  page-size: 15  # History rows per page; minimum 1.
```

With Vault installed, shops and other Vault integrations charge and credit the currency selected by `vault.currency`. Enter its file ID, such as `money`. History retention is measured from the transaction date. Set `history.retention-days` to `0` to keep records indefinitely. `history.page-size` sets the number of rows per history page and must be at least 1.

### money.yml

```yaml
display:
  name: "金币"  # Currency name shown to players.
  symbol: "￥"  # Shown wherever the template uses <symbol>.
  format: "<gold><amount> <name></gold>"  # Full amount format.
  short-format: "<amount> <name>"  # Compact format using K, M or B.
  group-thousands: true  # Group digits in formatted amounts.

commands:
  aliases: [money, eco]  # Command names without the slash.

balance:
  precision: 2  # Use 0 to 2; 2 displays two decimal places.

transfer:
  enabled: true  # Allow player payments with pay.
  allow-offline-recipient: false  # When false, ordinary players can pay recipients online on any backend.
  permission: ""  # Leave empty to require no additional payment permission.
  send-sound: ""  # The sender hears no sound by default.
  receive-sound: "minecraft:entity.experience_orb.pickup,0.6,1.2"  # Sound for online recipients.
```

### point.yml

```yaml
display:
  name: "点券"  # Currency name shown to players.
  symbol: "★"  # Shown wherever the template uses <symbol>.
  format: "<aqua><amount> <name></aqua>"  # Full amount format.
  short-format: "<amount> <name>"  # Compact format using K, M or B.
  group-thousands: true  # Group digits in formatted amounts.

commands:
  aliases: [point]  # Command names without the slash.

balance:
  precision: 0  # Display whole numbers; wallets retain four decimals.

transfer:
  enabled: false  # Disable player transfers; admins can still credit or debit wallets.
  allow-offline-recipient: false  # When false, ordinary players can pay recipients online on any backend.
  permission: ""
  send-sound: ""  # The sender hears no sound by default.
  receive-sound: "minecraft:entity.experience_orb.pickup,0.6,1.2"  # Sound for online recipients.
```

## Configure a currency

Edit currency files under `plugins/Sparrow/features/economy/currencies/`. The file name is the currency ID. To rename money for players, edit `display.name` in `money.yml`. Set command names in `commands.aliases`. Both `display.format` and `display.short-format` accept `<amount>`, `<name>` and `<symbol>`. `balance.precision` accepts 0 through 2. At precision 2, a balance of 123.4993 displays as 123.49.

`transfer.enabled` controls player transfers. Money allows them by default and points disable them. Set `transfer.permission` to require an additional permission. With `transfer.allow-offline-recipient` off (the default), players can still pay someone online on another backend. Administrators can credit or debit offline wallets. Online targets receive a notice unless the administrator appends `--silent` or `-s`.

## Transfer notes and sounds

For example, `/money pay Steve 100 diamond purchase` sends Steve 100 coins with the note “diamond purchase”. Everything after the amount is plain text. Spaces are allowed and no quotes are needed. If the note exceeds **32 characters**, Sparrow rejects the entire transfer.

After a successful payment, the sender and the online recipient each see the other player’s name, the amount, their own balance and the note in one message. If there is no note, the message omits it. The Reason column in the full history shows the note or `—` when blank. Open the transaction to see the sender, recipient and any note.

### Configure sounds per currency

Set `send-sound` and `receive-sound` under `transfer` in each currency file. By default, only the online recipient hears the experience orb pickup sound. Existing files without these settings use the same defaults.

Use the format `sound ID,volume,pitch`. For example, set `send-sound: "minecraft:block.note_block.hat,0.5,1.0"` to give the sender an audible confirmation. Custom resource pack sounds are supported. Set either sound to `""` or its volume to `0` to disable it.

Only successful player payments through `pay` trigger these sounds. For cross-server transfers, each player hears the sound configured on their own server. Offline recipients hear no sound when they return. Failed payments, administrator balance changes and transfers through the API are silent.

## Rankings and transaction history

`/money top` shows the top 50 positive balances across the network, including offline players. Request 1–1000 wallets, ten per page. Reopen the dialog to refresh the ranking.

Use `/money history player Alex --min 10 --within 7d` to see Alex’s money transactions of at least 10 over the past seven days. Open a transfer to see the payer and recipient. Returning restores the filtered page. In `features/economy/economy.yml`, `history.page-size` defaults to 15 and `history.retention-days` to 90.

![Transaction list with credits in green and debits in red](https://nanamoserver.github.io/sparrow-wiki/img/features/currency-history.png)

Use `/economy history all` to include every player and currency. Select a row to inspect that transaction.

## PlaceholderAPI

These examples use the default money configuration and a wallet balance of `12345.6789`. Use the placeholders for a player online on the local backend. An offline player or a wallet that is not ready returns empty text.

| Placeholder | Output | Example |
| - | - | - |
| `%sparroweco_balance_money%` | Plain number at the currency’s display precision, without grouping | `12345.67` |
| `%sparroweco_integer_balance_money%` | Rounded down to a whole number | `12345` |
| `%sparroweco_formatted_balance_money%` | Plain text from `display.format` | `12,345.67 金币` |
| `%sparroweco_short_balance_money%` | Plain text from `display.short-format`, abbreviated with K, M or B | `12.34K 金币` |

Replace the final `money` with `point` for points, for example `%sparroweco_balance_point%`. In Sparrow MiniMessage text, write `<papi:sparroweco_formatted_balance_money>`. Use the percent-delimited form in other plugins that accept PlaceholderAPI placeholders.

[Commands and permissions](https://nanamoserver.github.io/sparrow-wiki/commands.mdx) · [Economy API](https://nanamoserver.github.io/sparrow-wiki/api/economy.mdx)
