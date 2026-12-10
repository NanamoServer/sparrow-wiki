# 随机传送

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/rtp>

模块 `rtp` · 配置 `features/rtp.yml`

在指定区域内寻找安全落点，支持跨服目的地。被传送玩家须在本服。

## 命令与权限速查

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/rtp <player> <region> [--silent]` | 在配置的区域内随机传送。 | `sparrow.command.rtp[.other]` |
| `/rtp-range <player> <server> <world> <min-radius> <max-radius> [options]` | 在指定方形范围内随机传送。 | `sparrow.command.rtp_range[.other]` |

### 附加权限

| 权限 | 用途 |
| - | - |
| `sparrow.rtp.staff / sparrow.rtp.vip` | RTP 默认冷却与倒计时覆盖。 |
| `regions.<name>.permission` | 由服主指定，限制使用该区域 |

## 使用说明

```yaml
regions:
  wild:
    server: survival
    permission: sparrow.rtp.wild  # 示例区域所需的权限
    area:
      world:
        - from: [-5000, -5000]
          to: [5000, 5000]
        - from: [6000, 60, -500]  # 只在脚位于 Y 60 到 120 的方块时落点
          to: [7000, 120, 500]
```

```text
/rtp Steve wild
/rtp-range Steve survival world 500 5000 --center-x 0 --center-z 0
```

`server` 省略时使用本服，`permission` 省略时不限制区域权限。一个区域可包含多个世界，每个世界可列出多个范围，范围之间可以重叠。

`from` 和 `to` 是范围的两个对角，先写哪个都可以，边界上的方块也算在范围内。两个角都写 `[x, z]` 时使用世界的全部高度；都写 `[x, y, z]` 时，玩家脚所在方块的 Y 须在两者之间，例如 `60` 到 `120` 时，站在 Y 为 120 的半砖上可以，站在 Y 为 120 的完整方块顶上则超出范围。

`rtp-range` 使用方形环带，最小半径为 `0` 时为完整正方形。中心默认 `(0, 0)`；`--min-y` 与 `--max-y` 填整数，按同样的方式限制脚所在方块的 Y，必须一起提供。两条命令共用 RTP 冷却，支持 `--silent` / `-s`。

冷却和倒计时见[传送选项](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/teleport/overview.mdx)，落点选择见[落点规则](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/teleport/processors.mdx)。
