# 命令与权限

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/commands>

`<参数>` 必填，`[参数]` 可省略。下表是默认入口与权限，短命令也可写为 `/sparrow <命令>` 或 `/spr <命令>`。修改 `commands.yml` 后需要重启。

`[.other]` 表示指定其他玩家的分支另需 `.other` 权限。实体选择器只选择本服目标；支持跨服的命令可直接填写其他子服的玩家名。

默认多词命令使用连字符，例如 `/set-home`，对应权限为 `sparrow.command.set_home`。

## 多货币经济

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

### 主货币命令

主货币是 `economy.yml` 中 `vault.currency` 指定的币种，默认是金币。`vault.enabled` 为 `false` 时没有这些命令，详见[多货币经济](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/economy.mdx)。

| 命令 | 用途 | 权限 |
| - | - | - |
| `/pay <player> <amount> [note]` | 用主货币转账 | `sparrow.command.economy.money.pay` |
| `/balance`, `/bal` | 查看自己的主货币余额 | `sparrow.command.economy.money.inspect` |
| `/balance <player>`, `/bal <player>` | 查看指定玩家的主货币余额 | `sparrow.command.economy.money.inspect.other` |

## 插件管理

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/sparrow reload [--silent]` | 重载配置。 | `sparrow.command.admin.reload` |
| `/sparrow feature-list` | 玩家打开模块管理窗口。 | `sparrow.command.admin.feature` |
| `/sparrow feature-enable <feature>` | 立即启用模块，不保存开关。 | `sparrow.command.admin.feature` |
| `/sparrow feature-disable <feature>` | 立即停用模块，不保存开关。 | `sparrow.command.admin.feature` |
| `/sparrow routine list` | 查看[定时任务](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/routine.mdx)和下次检查时间。 | `sparrow.command.admin.routine` |
| `/sparrow routine run <任务名>` | 立即执行一次任务。 | `sparrow.command.admin.routine` |
| `/sparrow routine reload` | 重载定时任务文件。 | `sparrow.command.admin.routine` |

管理[死亡消息](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/death-messages.mdx)时，模块名填写 `death_messages`。需要在重载或重启后保留模块开关时，请修改 `modules.yml`。

### 欢迎与进退服公告

[欢迎模块](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/greetings.mdx)的默认规则使用以下权限。

| 权限 | 用途 |
| - | - |
| `sparrow.greetings.silent` | 隐藏当事人的公开进退服公告，私人欢迎照常发送。 |
| `sparrow.greetings.vip` | 老玩家上线时匹配 VIP 公告。 |

## 管理与玩家记录

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/maintenance [true\|false] [--all] [--tag <tag>]` | 切换维护状态。 | `sparrow.command.maintenance` |
| `/max-players [amount]` | 查询或修改人数上限；-1 恢复原上限。 | `sparrow.command.max_players` |
| `/kick <targets> [reason] [--silent]` | 踢出玩家，支持跨服。 | `sparrow.command.kick` |
| `/ban <player\|player-ip\|ip> <target> [reason] [--time <duration>] [--force] [--silent]` | 封禁账号或 IP。 | `sparrow.command.ban` |
| `/unban <player\|player-ip\|ip> <target> [--silent]` | 按账号或 IP 解封。 | `sparrow.command.unban` |
| `/unban-id <id> [--silent]` | 按记录 ID 解封。 | `sparrow.command.unban_id` |
| `/ban-info <id>` | 玩家打开封禁详情。 | `sparrow.command.ban_info` |
| `/ban-history <all\|player <player>\|ip <ip>> [options]` | 玩家浏览封禁历史。 | `sparrow.command.ban_history` |
| `/player-info <name-or-uuid>` | 查看玩家资料及封禁状态。 | `sparrow.command.player_info` |
| `/player-uuid <name>` | 查询玩家 UUID。 | `sparrow.command.player_uuid` |
| `/name-history <name-or-uuid>` | 查询曾用名。 | `sparrow.command.name_history` |
| `/ip-history <player <name>\|uuid <uuid>\|ip <ip>>` | 查询玩家 IP 历史或某个 IP 的使用记录。 | `sparrow.command.ip_history` |

`/player-info`、`/name-history` 和 `/ip-history` 仅限玩家使用。在资料窗口中，按权限可查看曾用名、IP 和封禁记录，或传送到玩家退出时的位置。在 IP 历史窗口中点击地址可查看用过它的玩家。

## 玩家与实体

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/give <player> <item> [count]` | 发放原版或 CraftEngine 物品，支持跨服。 | `sparrow.command.give` |
| `/heal [player [--value <amount>]]` | 恢复生命值，并补满饥饿值和饱和度；不清除效果。 | `sparrow.command.heal[.other]` |
| `/feed [player [--value <amount>]]` | 恢复饥饿值。 | `sparrow.command.feed[.other]` |
| `/air <player> [--value <amount>]` | 设置剩余氧气；省略数值时补满。 | `sparrow.command.air` |
| `/fly [player [enabled]]` | 切换飞行，或为指定玩家设置开关。 | `sparrow.command.fly[.other]` |
| `/fly-speed <speed> [player]` | 设置飞行速度，范围 -1 到 1。 | `sparrow.command.fly_speed[.other]` |
| `/walk-speed <speed> [player]` | 设置行走速度，范围 -1 到 1。 | `sparrow.command.walk_speed[.other]` |
| `/burn <time> [targets]` | 点燃实体；时长可写 5s。 | `sparrow.command.burn[.other]` |
| `/extinguish [targets]` | 熄灭实体身上的火。 | `sparrow.command.extinguish[.other]` |
| `/smite <targets> [--effect]` | 雷击实体；--effect 仅显示效果。 | `sparrow.command.smite` |
| `/look <face <face>\|location <x> <y> <z>\|entity <entity>> [targets]` | 调整朝向。 | `sparrow.command.look[.other]` |
| `/knockback <x> <y> <z> [player]` | 设置击退方向和速度。 | `sparrow.command.knockback[.other]` |
| `/hat [player]` | 将一件主手物品戴在头上。 | `sparrow.command.hat[.other]` |
| `/respawn [player]` | 让已死亡的玩家重生。 | `sparrow.command.respawn[.other]` |
| `/afk [player <on\|off> [-s]]` | 切换自己的 [AFK](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/afk.mdx) 状态，或设置本服玩家的状态。 | `sparrow.command.afk[.other]` |
| `/suicide` | 自杀。 | `sparrow.command.suicide` |
| `/patrol [targets]` | 轮流巡查玩家，支持跨服。 | `sparrow.command.patrol` |
| `/pmsg <player>` | 向玩家发送匿名[查岗](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/patrol.mdx)提示，支持跨服。 | `sparrow.command.pmsg` |
| `/force-say <player> <text>` | 让本服玩家发言。 | `sparrow.command.force_say` |
| `/sudo <player> <command>` | 让玩家以自己的权限执行命令，支持跨服。 | `sparrow.command.sudo` |

## 传送

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/world <world> [targets] [--location <x> <y> <z>] [--unsafe]` | 前往本服指定世界。 | `sparrow.command.world[.other]` |
| `/top-block [targets]` | 前往当前方块列的顶部。 | `sparrow.command.top_block[.other]` |
| `/tp-offline <player> [target] [--silent]` | 将自己或本服 target 送到玩家记录的退出位置。 | `sparrow.command.tp_offline` |
| `/sparrow tp [targets] <destination> [-s]` | 按原版 `/tp` 的方式，将自己或本服实体传送到本服实体身边。 | `sparrow.command.tp[.other]` |
| `/sparrow tppos <x> <y> <z> [targets] [--rotation <yaw> <pitch>] [--facing <x> <y> <z>\|--facing-entity <entity>] [-s]` | 将自己或本服实体传送到当前世界的坐标。 | `sparrow.command.tppos[.other]` |
| `/server <server> [targets]` | 切换子服。 | `sparrow.command.server[.other]` |
| `/spawn` | 前往配置中的出生点。 | `sparrow.command.spawn` |
| `/back [player] [--unsafe] [--silent]` | 返回上一次传送前的位置。 | `sparrow.command.back[.other]` |
| `/death-back [player] [--unsafe] [--silent]` | 返回上一次死亡位置。 | `sparrow.command.death-back[.other]` |
| `/rtp <player> <region> [--silent]` | 在配置的区域内随机传送。 | `sparrow.command.rtp[.other]` |
| `/rtp-range <player> <server> <world> <min-radius> <max-radius> [options]` | 在指定方形范围内随机传送。 | `sparrow.command.rtp_range[.other]` |
| `/warp <name> [player]` | 前往传送点，支持跨服玩家。 | `sparrow.command.warp[.other]` |
| `/set-warp <name>` | 在当前位置新建传送点。 | `sparrow.command.set_warp` |
| `/del-warp <name>` | 删除传送点。 | `sparrow.command.del_warp` |
| `/warp-list` | 玩家打开可见传送点列表。 | `sparrow.command.warp_list` |
| `/edit-warp <name> [rename <new_name>\|relocate]` | 查看、改名或移动传送点。 | `sparrow.command.edit_warp` |
| `/home [name]` | 前往自己的家；player.name 可访问他人的家。 | `sparrow.command.home[.other]` |
| `/set-home [name]` | 在当前位置新建家，默认名称为 home。 | `sparrow.command.set_home` |
| `/del-home <name>` | 删除家；支持 player.name。 | `sparrow.command.del_home[.other]` |
| `/home-list [owner]` | 玩家打开自己或他人的家列表。 | `sparrow.command.home_list[.other]` |
| `/edit-home <name> [rename <new_name>\|relocate]` | 查看、改名或移动家；支持 player.name。 | `sparrow.command.edit_home[.other]` |
| `/sparrow del-all-homes [--player <player>] [--server <server>] [--world <world>]` | 控制台批量删除，至少一个筛选条件，无确认。 | `sparrow.command.del_all_homes` |
| `/tpa <player>` | 请求传送到对方。 | `sparrow.command.tpa` |
| `/tpa-here <player>` | 请求对方传送到自己。 | `sparrow.command.tpa_here` |
| `/tpa-accept [player]` | 接受请求，省略玩家时选择最新请求。 | `sparrow.command.tpa_accept` |
| `/tpa-deny [player]` | 拒绝请求，省略玩家时选择最新请求。 | `sparrow.command.tpa_deny` |
| `/tpa-cancel [player]` | 撤销发出的请求，省略玩家时撤销全部。 | `sparrow.command.tpa_cancel` |

## 容器与物品

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/workbench [player] [--title <text>]` | 打开工作台。 | `sparrow.command.workbench[.other]` |
| `/anvil [player] [--title <text>]` | 打开铁砧。 | `sparrow.command.anvil[.other]` |
| `/grindstone [player] [--title <text>]` | 打开砂轮。 | `sparrow.command.grindstone[.other]` |
| `/smithing-table [player] [--title <text>]` | 打开锻造台。 | `sparrow.command.smithing_table[.other]` |
| `/stonecutter [player] [--title <text>]` | 打开切石机。 | `sparrow.command.stonecutter[.other]` |
| `/cartography-table [player] [--title <text>]` | 打开制图台。 | `sparrow.command.cartography_table[.other]` |
| `/enchantment-table [player] [--title <text>]` | 打开附魔台。 | `sparrow.command.enchantment_table[.other]` |
| `/loom [player] [--title <text>]` | 打开织布机。 | `sparrow.command.loom[.other]` |
| `/ender-chest [player] [--title <text>]` | 让玩家打开自己的末影箱。 | `sparrow.command.ender_chest[.other]` |
| `/clear-inv <player>` | 清空背包、装备、光标与合成栏。 | `sparrow.command.clear_inv` |
| `/clear-ender <player>` | 清空末影箱。 | `sparrow.command.clear_ender` |
| `/repair <player> [--slot <slot>] [--value <amount>]` | 修理装备栏物品，默认主手、完全修复。 | `sparrow.command.repair` |
| `/repair-all <player>` | 修复背包和装备。 | `sparrow.command.repair_all` |
| `/item-damage <player> <value>` | 设置主手物品损耗值。 | `sparrow.command.item_damage` |
| `/enchant <player> <enchantment> [level] [--slot <slot>] [--check]` | 修改附魔；负等级移除，--check 检查原版限制。 | `sparrow.command.enchant` |
| `/item-name [name] [--json]` | 查看或修改自己的主手 item\_name。 | `sparrow.command.item_name` |
| `/custom-name [name] [--json]` | 查看或修改自己的主手 custom\_name。 | `sparrow.command.custom_name` |
| `/item-lore editor` | 玩家打开主手物品的多行描述编辑器。 | `sparrow.command.item_lore` |
| `/item-lore edit --operation <operation> [--player <player>] [--slot <slot>] [--line <line>] [--lore <text>]` | 编辑指定装备栏的物品描述，默认自己和主手。 | `sparrow.command.item_lore[.other]` |
| `/custom-model-data [value]` | 查看或修改第一个自定义模型浮点值。 | `sparrow.command.custom_model_data` |
| `/color <color> [player]` | 修改主手物品染色。 | `sparrow.command.color[.other]` |
| `/more [amount] [player] [--silent]` | 补充或复制主手物品。 | `sparrow.command.more` |
| `/head [source] [amount] [player] [--dynamic] [--force] [--silent]` | 获取玩家头颅或纹理头颅。 | `sparrow.command.head[.other]` |

## 路标追踪

用 `--viewer <player>` 为其他玩家显示或停止标记时，额外需要 `sparrow.command.waypoint.other`。追踪其他玩家供自己查看只需基础权限。详见 [Waypoint API 的命令选项与示例](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/api/waypoint.mdx#路标命令)。

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/waypoint track pos <x> <y> <z> [--world <world>] [options]` | 标记固定坐标。 | `sparrow.command.waypoint[.other]` |
| `/waypoint track player <player> [options]` | 跟随本服玩家。 | `sparrow.command.waypoint[.other]` |
| `/waypoint track entity <entity> [options]` | 跟随已加载的实体。 | `sparrow.command.waypoint[.other]` |
| `/waypoint stop [--viewer <player>] [--id <id>]` | 停止指定 ID 的命令追踪，默认停止 `default`。 | `sparrow.command.waypoint[.other]` |

## 消息与显示

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/broadcast <message> [--silent]` | 向群组服广播消息。 | `sparrow.command.broadcast` |
| `/actionbar <targets> <message> [--silent]` | 发送快捷栏消息。 | `sparrow.command.actionbar` |
| `/title <targets> <fadeIn> <stay> <fadeOut> <message> [--silent]` | 发送标题，时间单位为 tick。 | `sparrow.command.title` |
| `/toast <targets> <type> <item> <message> [--silent]` | 显示成就提示。 | `sparrow.command.toast` |
| `/totem-animation <targets> <item> [--silent]` | 使用指定物品播放图腾动画。 | `sparrow.command.totem_animation` |
| `/clear-chat [player]` | 清屏，省略玩家时对本服全体生效。 | `sparrow.command.clear_chat` |
| `/demo [player]` | 显示试玩提示。 | `sparrow.command.demo` |
| `/credits [player]` | 显示终末之诗。 | `sparrow.command.credits` |
| `/distance [--max-distance <distance>] [--disable-marker]` | 测量视线距离。 | `sparrow.command.distance` |
| `/highlight [targets] [options]` | 显示区域方块轮廓。 | `sparrow.command.highlight` |

## 补充用法

- `ban-history` 支持 `--active`、`--within <时长>`、`--operator <名称>`，在对话框中翻页。详见[封禁](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/ban.mdx)。
- `rtp-range` 支持 `--center-x`、`--center-z`、`--min-y`、`--max-y`、`--silent`，详见[随机传送](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/rtp.mdx)。
- `edit-home` 和 `edit-warp` 的 `rename`、`relocate` 分别需要在基础权限后追加 `.rename`、`.relocate`。编辑他人的家还需要 `.other`。
- 参见[高亮命令参数](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/highlight.mdx)和[高亮 API](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/api/highlight.mdx)。
- `tp` 和 `tppos` 的坐标和 `--rotation` 支持 `~`、`^`，以命令源为基准计算，`execute positioned/at/in` 同样生效。不写 `--rotation` 时目标保持各自的朝向。`--facing-entity` 朝向本服实体的脚部。只有目标中包含自己以外的实体时才需要 `.other`。

消息与物品文本使用 MiniMessage。PlaceholderAPI 用 `<papi:占位符>` 或 `<papi:占位符:默认值>`；`item-name` 和 `custom-name` 可用 `--json` 输入 JSON。

### 物品描述

`/item-lore editor` 中每行对应一条描述。清空后保存可移除全部描述。命令行可用 `/item-lore edit --operation insert --lore <gold>宝藏` 追加一行。行号从 1 开始，只有 `insert` 可省略 `--line`。其他操作为 `edit`、`remove`、`up`、`down`。`insert` 和 `edit` 都需要通过 `--lore` 提供 MiniMessage 文本。控制台须用 `--player` 指定本服在线玩家，编辑他人需要 `sparrow.command.item_lore.other`。

## 其他权限

| 权限 | 用途 |
| - | - |
| `sparrow.bypass.maintenance` | 维护期间允许进入。 |
| `sparrow.bypass.afk` | 不会被自动标记为 AFK，也不会因空闲被踢出。 |
| 每种[电梯](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/elevator.mdx)的 `use_permission` | 将配置的权限节点授予可以乘坐这类电梯的玩家。默认留空，所有人均可使用。 |
| `sparrow.bypass.player_limit` | 满员时允许进入。 |
| `sparrow.bypass.patrol` | 不被巡查选中。 |
| `sparrow.notify.ban` | 接收封禁与解封通知。 |
| `sparrow.bypass.tpa_cooldown` | 跳过请求间隔和拒绝后的等待。 |
| `sparrow.home.limit.<数量> / sparrow.home.limit.unlimited` | 覆盖家的数量限制。 |
| `sparrow.warp.use.<小写名称>` | 启用 permission-restrict 后允许使用对应传送点。 |
| `sparrow.back.staff / sparrow.back.vip` | Back 默认冷却与倒计时覆盖。 |
| `sparrow.deathback.staff / sparrow.deathback.vip` | DeathBack 默认冷却与倒计时覆盖。 |
| `sparrow.rtp.staff / sparrow.rtp.vip` | RTP 默认冷却与倒计时覆盖。 |
| `sparrow.tpa.staff / sparrow.tpa.vip` | TPA 默认传送冷却与倒计时覆盖。 |
| `sparrow.home.teleport.staff / sparrow.home.teleport.vip` | Home 默认冷却与倒计时覆盖。 |
| `sparrow.warp.teleport.staff / sparrow.warp.teleport.vip` | Warp 默认冷却与倒计时覆盖。 |
| `sparrow.spawn.staff` | Spawn 默认冷却与倒计时覆盖。 |

传送覆盖权限可在各功能的 `teleport-options.overrides` 中修改；RTP 区域权限由 `regions.<名称>.permission` 指定。

## 在线时间统计

[在线时间统计详情](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/online-time.mdx)

报表仅限游戏内使用。下表中的 `/spr analytics` 也可以写成 `/sparrow analytics`。

| 命令 | 用途 | 权限 |
| - | - | - |
| `/spr analytics` | 每日活跃概览 | `sparrow.command.analytics` |
| `/spr analytics new [date]` | 新玩家名单 | `sparrow.command.analytics` |
| `/spr analytics retention` | 精确日留存 | `sparrow.command.analytics` |
| `/spr analytics player <player>` | 玩家在线记录 | `sparrow.command.analytics` |
| `/spr analytics calendar <player> [month]` | 指定月份在线记录 | `sparrow.command.analytics` |
