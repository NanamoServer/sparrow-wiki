# 挂机检测

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/afk>

模块 `afk` · 配置 `features/afk.yml`

把一段时间没有操作的玩家标记为 AFK，空闲太久时可以踢出或送到别的服务器。群组内的其他服务器也能通过占位符看到谁在 AFK。

模块默认关闭，在 `modules.yml` 中设置 `afk: true` 开启。

## 命令与权限速查

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/afk` | 切换自己的 AFK 状态。 | `sparrow.command.afk` |
| `/afk <player> <on\|off> [-s]` | 设置本服某位玩家的 AFK 状态。 | `sparrow.command.afk.other` |

### 附加权限

| 权限 | 用途 |
| - | - |
| `sparrow.bypass.afk` | 不会被自动标记为 AFK，也不会因空闲被踢出。`/afk` 仍可使用。 |

权限插件中没有单独设置时，OP 默认拥有 `sparrow.bypass.afk`。想让 OP 也参与检测，给他把这个权限设为 `false`。

## 使用说明

```text
/afk
/afk Steve on
/afk Steve off -s
```

`/afk` 只能切换自己的状态。要改别人的状态，需要写明玩家名，再选 `on` 或 `off`。加上 `-s` 时悄悄修改：玩家收不到提示，也不执行进入或退出命令。

### 哪些操作算活动

玩家连续 `idle-time` 秒没有任何操作，就会被标记为 AFK。下面任何一种操作都会让玩家立刻回来，并重新开始计时：

- 按下或松开移动、跳跃、潜行、疾跑键
- 转动视角
- 聊天或执行命令
- 破坏、放置、攻击、使用物品，或与方块、实体交互
- 切换手持物品，在物品栏中点击，合成、交易、改名，编辑告示牌和书
- 点击对话框按钮或重生按钮

不是玩家自己做出的移动不算活动：被水流、气泡柱、活塞或其他玩家推动，受到击退，掉落，乘坐矿车，或者被服务器传送，都不会让玩家离开 AFK。一直按住某个键只在按下的那一刻算一次。`/afk` 本身不算活动，所以玩家可以用它退出 AFK。

AFK 状态由各服务器分别记录，不会保存。玩家进服或切换服务器后重新开始计时。

### 空闲踢出

`kick.time` 是从玩家最后一次活动算起的总空闲时长。到达后先执行 `timeout` 命令，然后踢出玩家；如果填写了 `kick.server`，则改为把玩家送到那台服务器，送不过去时仍然踢出。拥有 `sparrow.bypass.afk` 的玩家不会被踢出。

### 命令

`commands.enter`、`commands.leave` 和 `commands.timeout` 分别在玩家进入 AFK、回来和空闲超时时以控制台身份执行，开头的 `/` 可写可不写。命令中可以使用：

| 标签 | 内容 |
| - | - |
| `<arg:player>` | 玩家名 |
| `<arg:uuid>` | 玩家 UUID |
| `<arg:time>` | 在 `leave` 中是这次 AFK 了多久，在 `timeout` 中是空闲了多久。`enter` 中没有这个参数。 |
| `<papi:...>` | 以该玩家解析的 PlaceholderAPI 占位符 |

其他 MiniMessage 标签会原样保留，`/broadcast` 等命令仍能读取自己的格式。隐身玩家和使用 `-s` 时不执行进入与退出命令；超时命令总会执行。玩家在 AFK 状态下离开服务器时，不执行退出命令。

## PlaceholderAPI

以下占位符读取全群组的 AFK 状态，玩家在其他服务器上也能查到。

| Placeholder | 结果 |
| - | - |
| `%sparrowafk_status%` | 处于 AFK 时为 `true`，否则为 `false` |
| `%sparrowafk_time%` | 已经 AFK 了多久，不在 AFK 时为空 |

## 配置示例

```yaml
# 5 分钟没有操作即标记为 AFK; 填 -1 则只能用 /afk
idle-time: 300
# 进入和退出 AFK 时提示本人
notify-self: true

kick:
  # 超时前的总空闲秒数; 填 -1 关闭
  time: 1800
  # 不踢出, 改为送回大厅
  server: 'lobby'

commands:
  enter:
  - 'broadcast <gray><arg:player> 暂时离开了 --local'
  leave:
  - 'broadcast <gray><arg:player> 回来了, 离开了 <arg:time> --local'
  timeout: []
```
