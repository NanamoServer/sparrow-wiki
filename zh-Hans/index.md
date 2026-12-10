# 简介

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/>

Sparrow 提供日常管理命令，以及家、传送点、传送请求、随机传送和[自定义死亡消息](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/death-messages.mdx)等功能，支持 Paper 和 Folia。

[命令与权限](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/commands.mdx)用于速查，功能页列出用法和必要配置。开发接入见[传送 API](https://nanamoserver.github.io/sparrow-wiki/zh-Hans/api/teleport.mdx)。

## 配置入口

| 文件 | 内容 |
| - | - |
| `config.yml` | 数据库、Redis 等基础配置。 |
| `server.yml` | 当前服务器的 ID、标签，以及世界与区域别名。 |
| `commands.yml` | 命令入口、开关和权限；修改后重启。 |
| `modules.yml` | 功能模块开关。 |
| `features/` | 各模块的独立配置。 |

用 `/spr feature-list` 在游戏中打开模块列表，选择模块可查看状态及热启停支持。有对应命令权限时可在详情中切换模块。`/spr feature-enable <模块>` 和 `/spr feature-disable <模块>` 只切换当前状态，不保存开关。需要在重载或重启后保留选择时，请修改 `modules.yml`。配置修改后执行 `/spr reload`，需要重启的设置以命令反馈为准。

## 世界与区域别名

在 `server.yml` 中为本服的世界和世界中的区域设置玩家看到的名称：

```yaml
world-aliases:
  world: 古云大陆
region-aliases:
  - world: world
    name: 主城
    area:
      from: [-200, -200]
      to: [200, 200]
  - world: world
    name: 地下城
    area:
      from: [100, -64, 100]
      to: [300, 0, 300]
```

家、传送点、玩家信息和传送反馈中出现世界时显示世界别名，没有设置别名的世界显示为“未知世界”。区域别名用于死亡消息的 `<arg:region>`。

- `from` 和 `to` 是区域的两个对角，先写哪个都可以，边界上的方块也算在区域内。
- 两个角都写 `[x, z]` 时，区域覆盖从底到顶的整个高度；都写 `[x, y, z]` 时，只包含这段高度，坐标顺序与 F3 中显示的一致。
- 区域重叠时采用先写的一条，例如把城中的小区域写在整座城的前面。
- 修改后执行 `/spr reload`，其他子服也会随之显示新的别名。

跨服功能需要子服共用数据库和 Redis，并在代理端安装 Sparrow 配套插件。PlaceholderAPI 是文本占位符的可选依赖；LuckPerms 用于权限查询。跨服复活需要能在服务器之间同步死亡状态的插件，例如 SparrowSync。
