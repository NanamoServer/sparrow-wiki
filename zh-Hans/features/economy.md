# 多货币经济

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/economy>

在 `modules.yml` 设置 `economy: true` 后重启。默认金币使用 `/money` 或 `/eco`，点券使用 `/point`。金币同时是默认的主货币，可以直接用 `/pay` 和 `/balance`。每种货币独立记账，新玩家余额为零。

## 命令与权限速查

权限格式为 `sparrow.command.economy.<币种 ID>.<操作>`。下表以金币为例，`/money`、`/eco` 和 `/economy money` 共用同一组权限。点券将权限中的 `money` 换成 `point`。流水查询 `history` 共用全局权限，可跨币种查账。

| 命令 | 用途 | 权限 |
| - | - | - |
| `/money`, `/money balance` | 查看自己的余额 | `sparrow.command.economy.money.inspect` |
| `/money <player>`, `/money balance <player>` | 查看指定玩家的余额 | `sparrow.command.economy.money.inspect.other` |
| `/money give <player> <amount> [reason] [-s]` | 增加余额 | `sparrow.command.economy.money.give` |
| `/money take <player> <amount> [reason] [-s]` | 扣除余额 | `sparrow.command.economy.money.take` |
| `/money set <player> <amount> [reason] [-s]` | 设置余额 | `sparrow.command.economy.money.set` |
| `/money pay <player> <amount> [note]` | 转账，可附最多 32 个字符的备注 | `sparrow.command.economy.money.pay` |
| `/money top [limit]` | 打开富豪榜 | `sparrow.command.economy.money.top` |
| `/money history all` | 查看币种流水 | `sparrow.command.economy.history` |
| `/money history player <player>` | 按玩家查账 | `sparrow.command.economy.history` |
| `/money history transaction <id>` | 查看整笔交易 | `sparrow.command.economy.history` |

当 `transfer.allow-offline-recipient` 关闭时，向离线玩家转账还需要 `sparrow.command.economy.money.pay.offline`。配置了 `transfer.permission` 时，付款人还须拥有该权限。查账列表接受 `--min`、`--max` 和 `--within`。

玩家名与 `pay`、`top` 等子命令相同时，`/money <player>` 会被当作子命令。查这名玩家请用 `/money balance <player>`。

## 主货币命令

主货币是 `economy.yml` 中 `vault.currency` 指定的币种，默认是金币。这些命令与 `/money` 下的对应命令效果相同，也使用同一组权限，不装 Vault 也能用。

| 命令 | 用途 | 权限 |
| - | - | - |
| `/pay <player> <amount> [note]` | 用主货币转账 | `sparrow.command.economy.money.pay` |
| `/balance`, `/bal` | 查看自己的主货币余额 | `sparrow.command.economy.money.inspect` |
| `/balance <player>`, `/bal <player>` | 查看指定玩家的主货币余额 | `sparrow.command.economy.money.inspect.other` |

- 将 `vault.enabled` 设为 `false` 后，这些命令都不可用。
- 主货币的 `transfer.enabled` 为 `false` 时，没有 `/pay`。
- 要改名或单独关闭，编辑 `commands.yml` 中的 `pay` 和 `balance`。

以上设置修改后都需要重启。

**升级前请检查币种别名。** 币种文件的 `commands.aliases` 不能与 Sparrow 已有的命令重名。如果其中写了 `pay`、`balance` 或 `bal`，请先删掉再升级，否则 Sparrow 无法启动，控制台会指出是哪个币种文件。

## 按币种授权

如果普通玩家可以查看自己的金币和点券，但只能查别人的金币，给普通玩家组授予以下三项权限。

| 权限 | 用途 |
| - | - |
| `sparrow.command.economy.money.inspect` | 查看自己的金币 |
| `sparrow.command.economy.point.inspect` | 查看自己的点券 |
| `sparrow.command.economy.money.inspect.other` | 查看指定玩家的金币 |

填写玩家名或 UUID 时，即使查的是自己，也需要该币种的 `inspect.other`。如果要保密点券余额，还要检查玩家组是否继承了点券查询权限、点券排行榜权限 `sparrow.command.economy.point.top` 或全局流水权限。

**旧服升级**时，除 `sparrow.command.economy.history` 外，原有全局操作权限已失效。请按币种重新授权。例如，将 `sparrow.command.economy.inspect.other` 换成 `sparrow.command.economy.money.inspect.other` 即可只开放金币查询。自定义币种使用配置文件名去掉 `.yml` 后的 ID。

## 余额显示

默认情况下，查看自己和指定玩家的余额都按币种的 `balance.precision` 显示。指定玩家时，语言文件中的 `command.economy.inspect` 用 `<arg:0>` 显示玩家名，用 `<arg:1>` 显示格式化余额。加入 `<arg:2>` 后，所有能使用该命令的玩家都能看到实际余额。

升级不会覆盖已有语言文件。如果仍显示实际余额，请在 `plugins/Sparrow/translations/` 下对应语言的文件中，删除该消息里包含 `<arg:2>` 的整个括号及其内容。

## 默认配置

**经济模块配置文件**

- `plugins/Sparrow`
  - `modules.yml` — 在这里启用 economy 模块。
  - `features`
    - `economy`
      - `economy.yml` — 设置查账页大小、流水保留天数和主货币。
      - `currencies`
        - `money.yml` — 金币的显示格式、命令别名和转账规则。
        - `point.yml` — 点券默认显示整数，并关闭玩家转账。

### economy.yml

```yaml
vault:
  enabled: true  # 启用主货币命令，安装 Vault 时同时启用兼容。
  currency: "money"  # 主货币，填写币种文件名，不带 .yml。

history:
  retention-days: 90  # 从成交时间起算，0 表示永久保留。
  page-size: 15  # 每页展示的流水条数，至少为 1。
```

安装 Vault 时，使用 Vault 的商店等插件会通过 `vault.currency` 指定的币种收付款。这里填币种 ID，例如 `money`。`history.retention-days` 从成交时间起算，设为 `0` 可永久保留流水。`history.page-size` 控制查账窗口每页行数，至少为 `1`。

### money.yml

```yaml
display:
  name: "金币"  # 玩家看到的币种名称。
  symbol: "￥"  # 模板使用 <symbol> 时显示。
  format: "<gold><amount> <name></gold>"  # 完整金额模板。
  short-format: "<amount> <name>"  # 缩写模板，可显示 K、M、B。
  group-thousands: true  # 格式化金额时使用千分位。

commands:
  aliases: [money, eco]  # 命令别名，不带斜杠。

balance:
  precision: 2  # 可选 0～2；2 表示显示到小数点后两位。

transfer:
  enabled: true  # 允许玩家使用 pay 转账。
  allow-offline-recipient: false  # false 要求普通付款人的收款对象在任一服在线。
  permission: ""  # 留空表示不额外要求付款权限。
  send-sound: ""  # 默认关闭付款提示音。
  receive-sound: "minecraft:entity.experience_orb.pickup,0.6,1.2"  # 在线收款提示音。
```

### point.yml

```yaml
display:
  name: "点券"  # 玩家看到的币种名称。
  symbol: "★"  # 模板使用 <symbol> 时显示。
  format: "<aqua><amount> <name></aqua>"  # 完整金额模板。
  short-format: "<amount> <name>"  # 缩写模板，可显示 K、M、B。
  group-thousands: true  # 格式化金额时使用千分位。

commands:
  aliases: [point]  # 命令别名，不带斜杠。

balance:
  precision: 0  # 只显示整数，实际余额保留四位。

transfer:
  enabled: false  # 关闭玩家转账，管理员仍可增扣。
  allow-offline-recipient: false  # false 要求普通付款人的收款对象在任一服在线。
  permission: ""
  send-sound: ""  # 默认关闭付款提示音。
  receive-sound: "minecraft:entity.experience_orb.pickup,0.6,1.2"  # 在线收款提示音。
```

## 设置币种

在 `plugins/Sparrow/features/economy/currencies/` 中编辑币种文件。文件名是币种 ID；想把金币改叫「云币」，只改 `money.yml` 的 `display.name`。`commands.aliases` 决定命令名，`display.format` 和 `display.short-format` 可以使用 `<amount>`、`<name>`、`<symbol>`。`balance.precision` 支持 0～2；设为 2 时，实际余额 123.4993 显示为 123.49。

`transfer.enabled` 控制玩家转账；默认金币可转，点券不可转。`transfer.permission` 可以额外限制付款人。`transfer.allow-offline-recipient` 默认关闭，玩家仍可向其他服的在线玩家转账。管理员可以给离线钱包增扣款；给在线目标增扣时，对方会收到通知，命令末尾加 `--silent` 或 `-s` 可静默操作。

## 转账备注与提示音

例如，输入 `/money pay Steve 100 购买钻石`，即可向 Steve 转账 100 金币并附上「购买钻石」。金额后面的文字都是备注，可以包含空格，无需加引号。备注按纯文本显示，最多 **32 个字符**，超长时整笔转账会被拒绝。

转账成功后，付款人和在线收款人都能在同一条通知中看到对方的名字、金额、自己的余额和备注。省略备注时，通知中也会省略这部分。全服流水的「原因」列直接显示备注，未填写时显示 `—`。点开交易详情可查看付款人、收款人和备注。

### 按币种设置提示音

在各币种文件的 `transfer` 下设置 `send-sound` 和 `receive-sound`。默认只有在线收款人听到经验球拾取声。旧配置缺少这两项时也使用相同的默认值。

音效格式为 `音效 ID,音量,音调`。例如，设置 `send-sound: "minecraft:block.note_block.hat,0.5,1.0"` 可以让付款人也听到提示音。支持资源包中的自定义音效。将对应项设为 `""` 或把音量设为 `0` 即可关闭。

只有玩家使用 `pay` 成功转账时才播放提示音。跨服转账时，双方分别使用各自所在服务器的币种配置。离线收款人上线后不会补播。转账失败、管理员调整余额和其他插件通过 API 转账都不会触发这些音效。

## 富豪榜与查账

`/money top` 默认取全服前 50 个正余额钱包，包含离线玩家。可指定 1～1000 人，每页 10 人。翻页时名次固定，重新打开可看最新排名。

管理员可用 `/money history player Alex --min 10 --within 7d` 查看 Alex 最近 7 天金额至少为 10 的金币流水。点开转账能看到付款人和收款人，返回后保留原筛选和页码。主配置 `features/economy/economy.yml` 中，`history.page-size` 默认 15，`history.retention-days` 默认 90。

![资金流水列表，绿色为入账，红色为扣款](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/img/features/currency-history.png)

用 `/economy history all` 查看全部玩家和币种的流水。点击一行可查看这笔交易的详情。

## PlaceholderAPI

下面以默认金币配置、实际余额 `12345.6789` 为例。占位符用于本服在线玩家；玩家离线或余额尚未就绪时返回空文本。

| 占位符 | 输出规则 | 示例 |
| - | - | - |
| `%sparroweco_balance_money%` | 按币种展示精度截断的纯数字，无千分位 | `12345.67` |
| `%sparroweco_integer_balance_money%` | 向下取整，无小数位 | `12345` |
| `%sparroweco_formatted_balance_money%` | 套用 `display.format`，输出纯文本 | `12,345.67 金币` |
| `%sparroweco_short_balance_money%` | 套用 `display.short-format`，以 K、M、B 缩写 | `12.34K 金币` |

查点券时把末尾的 `money` 换成 `point`，例如 `%sparroweco_balance_point%`。在 Sparrow 自己的 MiniMessage 文本中写 `<papi:sparroweco_formatted_balance_money>`；其他支持 PlaceholderAPI 的插件使用表中的百分号写法。

[命令与权限](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/commands.mdx) · [货币经济 API](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/api/economy.mdx)
