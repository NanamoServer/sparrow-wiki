# 玩家头颅

原文：<https://nanamoserver.github.io/sparrow-wiki/zh-Hans/features/head>

模块 `head` · 配置 `features/head.yml`

根据玩家名称或 UUID 获取头颅，也可以直接用皮肤纹理获取装饰头颅。省略来源时获取自己的头颅。

## 两种头颅

| 类型 | 获取方式 | 特点 |
| - | - | - |
| 纹理头 | 默认 | 保存获取时的皮肤，之后不再变化。物品名显示“某某的头”，同一皮肤的头颅可以堆叠。 |
| 可变头 | 加上 `--dynamic` | 始终显示这位玩家当前的皮肤，玩家换皮肤后头颅随之变化。物品名显示“玩家的头”。 |

可变头的皮肤由每位玩家的客户端自行向 Mojang 查询：客户端访问 Mojang 较慢时，会先显示默认皮肤；离线模式服务器上的玩家，以及由皮肤插件设置的皮肤，只在这位玩家在线时才能正确显示。

## 命令与权限速查

| 命令 | 用途 | 默认权限 |
| - | - | - |
| `/head [source] [amount] [player] [--dynamic] [--force] [--silent]` | 获取玩家头颅或纹理头颅。 | `sparrow.command.head[.other]` |

## 使用说明

```text
/head Notch
/head Notch 16 Steve
/head Notch 1 Steve --dynamic
/head 292009a4925b58f02c77dadc3ecef07ea4c7472f64e0fdc32ce5522489362680
```

来源可以是玩家名、UUID，也可以是皮肤纹理：纹理的 Base64、`textures.minecraft.net` 上的纹理网址，或者网址末尾的那串纹理哈希。

- 用纹理获取的都是纹理头，没有名字，不能配合 `--dynamic` 使用。
- 只接受 `textures.minecraft.net` 上的皮肤。
- 聊天框最多输入 256 个字符，过长的 Base64 会被截断，这时改用纹理网址或哈希。

数量范围为 1–6400。`--force` 强制刷新资料。使用 `--dynamic`、`--force` 等选项时，需要先写出数量和接收玩家。默认先使用在线玩家的皮肤，再查询 API。获取顺序、缓存和接口地址在配置文件中调整。

## 配置示例

```yaml
# 先取在线玩家的皮肤，再向接口查询
source-order: [online, api]
```
