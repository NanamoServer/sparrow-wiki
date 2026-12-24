# 玩家巡查

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/patrol>

模块 `patrol` · 配置 `features/patrol.yml`

依次传送到群组服玩家身边巡查，也可以向玩家发送匿名查岗提示，确认对方是否在挂机。

## 命令与权限速查

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/patrol [targets]` | 轮流巡查玩家，支持跨服。 | `sparrow.command.patrol` |
| `/pmsg <player>` | 向玩家发送匿名查岗提示，支持跨服。 | `sparrow.command.pmsg` |

### 附加权限

| 权限 | 用途 |
| - | - |
| `sparrow.bypass.patrol` | 不被巡查选中。不影响 `/pmsg`。 |

权限插件中没有单独设置时，OP 默认拥有 `sparrow.bypass.patrol`，不会被选中。想让 OP 也能被巡查，给他把这个权限设为 `false`。

## 使用说明

```text
/patrol
/patrol Steve
/patrol @a
/pmsg Steve
```

### 巡查玩家

`/patrol` 只能由玩家使用。省略目标时，从全群组的在线玩家中选择；填写目标时，只在指定范围内选择：玩家名可以是任意服务器上的玩家，`@a` 等选择器只包含本服玩家。不会选中你自己。

从未被巡查过的玩家优先，其次是最久没被巡查的玩家。所有服务器的管理员共用同一份巡查顺序。玩家被选中后就算巡查过一次，即使随后传送失败也一样。

目标所在的服务器也需要开启本模块。是否跳过旁观者，以目标所在服务器的 `skip-spectators` 为准。

开启 `spectator-on-arrival` 后，你到达时会切换为旁观模式。原来的游戏模式不会自动恢复，巡查结束后需要自己改回。这一项以执行命令时所在服务器的配置为准。

### 查岗

`/pmsg` 会提示玩家移动一下角色，并重复播放提示音。提示中不显示是谁发送的。控制台也可以使用。

默认每半秒响一次，最多 10 次。玩家移动超过半格或切换世界后停止响铃。对同一名玩家再次查岗时，响铃从头开始。玩家是否有反应不会通知你。

提示音以玩家所在服务器的配置为准。那台服务器没有开启本模块时，玩家收不到提示，但你仍会看到请求已发送。

## 配置示例

```yaml
# 选择巡查目标时跳过旁观者
skip-spectators: true
# 巡查员到达后切换为旁观模式
spectator-on-arrival: false

# /pmsg 查岗
pmsg:
  sound:
    key: minecraft:entity.experience_orb.pickup
    volume: 1.0
    pitch: 2.0
    source: MASTER
  # 提示音最多播放几次, 包含第一声, 最小为 1
  sound-count: 10
  # 两次提示音的间隔, 单位 tick, 20 tick 为 1 秒, 最小为 1
  sound-interval: 10
  # 玩家移动超过半格或切换世界时停止响铃
  cancel-on-move: true
```
