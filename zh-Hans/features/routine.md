# 定时任务

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/routine>

模块 `routine` · 配置 `features/routine/`

在固定时刻或每隔一段时间自动执行公告、控制台命令等操作。执行的内容和附加条件使用 CraftEngine 的函数与条件编写。

模块默认开启。在 `modules.yml` 中设置 `routine: false` 可关闭全部定时任务。

## 命令与权限速查

三条命令共用权限 `sparrow.command.admin.routine`。

| 命令 | 用途 |
| - | - |
| `/spr routine list` | 列出本服全部任务和下次检查时间，停用的任务显示为“已停用”。 |
| `/spr routine run <任务名>` | 立即执行一次任务的内容，停用的任务也可以执行。 |
| `/spr routine reload` | 重新读取全部任务文件。 |

## 创建第一个任务

`features/routine/` 目录下每个 `.yml` 文件是一个任务，去掉 `.yml` 的文件名就是任务名。任务名可以用中文，不能包含空格或 `@`。子目录中的文件不会读取。

首次启动时会生成一份带注释的 `example.yml`，默认停用。新建任务时：

1. 在目录中新建 `每日公告.yml`，写入下面的内容。

   ```yaml
   enabled: true

   triggers:
     - at: '20:00'

   functions:
     - type: message
       target: all
       messages:
         - '<gold>晚上好！今晚的活动已经开始。'
   ```

2. 执行 `/spr routine reload`。

3. 执行 `/spr routine list` 核对下次检查时间。

4. 执行 `/spr routine run 每日公告` 查看效果。这会真实执行一次，在线玩家都会收到消息。

| 配置项 | 说明 |
| - | - |
| `enabled` | 是否自动执行，省略时为 `true`。 |
| `triggers` | 什么时候执行，至少一条规则。每条规则在 `at` 和 `interval` 中选一个，可以附加 `conditions`。 |
| `functions` | 执行什么，至少一项，按顺序执行。所有规则共用这份列表。 |

## 固定时刻：at

`at` 按服务器的系统时区计算，有两种写法：

- `时:分` 或 `时:分:秒`，每天执行。省略秒时为 0 秒。
- `月 日 星期 时:分` 或 `月 日 星期 时:分:秒`，只在符合的日期执行。

| 字段 | 取值 |
| - | - |
| 月 | `1` 到 `12` |
| 日 | `1` 到 `31`，或 `L` 表示当月最后一天 |
| 星期 | `1` 到 `7`，周一是 `1`，周日是 `7` |
| 时 | `0` 到 `23` |
| 分、秒 | `0` 到 `59` |

每个字段都可以使用以下符号：

| 符号 | 含义 | 示例 |
| - | - | - |
| `*` | 任意值 | `*:00` 每个整点 |
| `,` | 列出多个值 | `12,20:00` 每天 12:00 和 20:00 |
| `-` | 连续范围 | `* * 1-5 09:30` 周一至周五 9:30 |
| `/` | 步长，写在 `*` 或范围后面 | `*:*/15` 每小时的 0、15、30、45 分 |

更多例子：

| 写法 | 执行时间 |
| - | - |
| `* * 6,7 20:00` | 每周六、周日 20:00 |
| `* 1 * 00:00` | 每月 1 日零点 |
| `* L * 23:59:59` | 每月最后一秒 |
| `12 25 * 00:00` | 每年 12 月 25 日零点 |

月、日、星期必须同时符合。例如 `* 1 1 08:00` 只在“1 日恰好是周一”时执行。当月没有的日期会跳过，每月 31 日的任务在 4 月不会执行。

请给 `at` 的值加上引号，否则以 `*` 开头的写法会导致文件读取失败。

## 固定或随机间隔：interval

| 写法 | 含义 |
| - | - |
| `30m` | 每 30 分钟 |
| `1h30m` | 每 1 小时 30 分钟，也可以写成 `1.5h` |
| `15m~30m` | 每轮在 15 到 30 分钟之间随机选取 |

单位有 `y`、`mo`、`w`、`d`、`h`、`m`、`s`、`ms`，其中 `mo` 按 30 天、`y` 按 365 天计算。间隔不能短于 1 秒。

间隔从任务加载时开始计时，启动后不会立即执行。重启服务器、`/spr reload` 和 `/spr routine reload` 都会重新计时。如果服务器每天重启，`24h` 的间隔可能永远等不到，这类任务请改用 `at`。

## 附加条件

在规则中加入 `conditions`，时间到了还要满足全部条件才会执行。未通过时跳过这一次，等待该规则的下一个时间。

```yaml
triggers:
  # 每天 20:00 一定执行
  - at: '20:00'
  # 每 30 分钟有一半机会执行
  - interval: '30m'
    conditions:
      - type: random
        value: 0.5
```

条件只对所在的规则生效。多条规则在同一时刻到点时，从上到下检查，任务最多执行一次。

全部条件类型见 [CraftEngine 条件文档](https://xiao-momi.github.io/craft-engine-wiki/zh-Hans/reference/conditions/)。

## 执行内容

全部函数类型见 [CraftEngine 函数文档](https://xiao-momi.github.io/craft-engine-wiki/zh-Hans/reference/functions/)。定时任务不是由某位玩家触发的，编写时注意：

- `message`、`title`、`actionbar` 等面向玩家的函数需要写 `target: all`，发给本服全部在线玩家。不写时没有人会收到。
- `command` 默认由控制台执行。
- 依赖玩家、方块或物品的条件和函数，例如检查手持物品，不适合直接用在定时任务中。

### 变量

条件和函数中可以使用以下变量：

| 变量 | 内容 |
| - | - |
| `<var:routine.id>` | 任务名 |
| `<var:routine.trigger>` | 触发方式：`at`、`interval`，手动执行时为 `manual` |
| `<var:routine.index>` | 触发的是第几条规则，从 1 开始；手动执行时为 0 |
| `<var:routine.count>` | 第几次自动执行，从 1 开始；手动执行时显示下一次的序号 |

执行次数不会保存，重启或重载后重新从 1 开始。因条件未通过而跳过的不计入次数。

## 手动执行

`/spr routine run` 跳过时间规则和规则中的 `conditions`，直接执行 `functions`。函数自身的条件仍然有效。手动执行不影响下次执行时间，也不增加执行次数。

命令、奖励和备份等操作会真实生效，测试前请确认内容。

## 重载与出错

- 任意一个任务文件有错误时，整次重载都不生效，原有任务照常运行。`/spr routine reload` 会指出出错的文件和位置。
- 服务器启动时遇到错误，则所有任务都不会运行。按控制台提示改好文件，再执行 `/spr routine reload`。
- 任务执行中出错时，控制台会输出错误，本次剩余的内容不再执行，下次仍按计划执行。
- 服务器关闭期间错过的任务不会补做。
- 删除任务文件或设置 `enabled: false` 后，需要重载才会停止。

## 多台子服

每台子服只运行自己目录中的任务，互不影响。用 `broadcast` 命令发送全服公告的任务只放在一台子服上，否则玩家会收到多条相同的公告。

## 配置示例

### 全服公告

```yaml
triggers:
  - at: '* * 6,7 19:50'

functions:
  - type: command
    command: 'sparrow broadcast <gold>周末活动将在十分钟后开始！'
```

### 随机公告

每 10 到 20 分钟从三条公告中随机选一条，发给本服玩家，可能连续选中同一条。增加公告时，把 `1~3` 的上限改为公告总数，并继续编号。

```yaml
triggers:
  - interval: '10m~20m'

functions:
  - type: set_variable
    name: tip
    value_type: int
    number: '1~3'
  - type: when
    source: '<var:tip>'
    cases:
      - when: '1'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>使用 <yellow>/home <gray>返回家中。'
      - when: '2'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>使用 <yellow>/tpa <gray>请求传送到好友身边。'
      - when: '3'
        functions:
          - type: message
            target: all
            messages:
              - '<gray>使用 <yellow>/back <gray>返回传送前的位置。'
```

### 每小时保存世界

```yaml
triggers:
  - at: '*:00'

functions:
  - type: command
    command: 'save-all'
```
