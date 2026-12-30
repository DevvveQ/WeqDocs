# gpro 频道库密钥

QQ 频道（Guild）用一套独立的库：`gpro_v1-6_<uid>.db`，和 `nt_msg.db` 放在同一个
`nt_db` 目录里。**它不能按消息库那套解密** —— 头部的随机串长度和位置都不一样，派生公式也不同。

本页只记结论；想直接算，用[在线计算器](/tools/db-key#gpro-频道库)。

## 一、结论

```text
user_seed   = md5( md5(uin) + md5( sha1(uin) 的原始字节 ) )
header_seed = md5( 头部 16 字节随机串 )
db_key      = md5( header_seed + user_seed )
```

三个必须注意的点：

1. **参与运算的是 QQ 号（uin），不是文件名里的 uid。** 文件名 `<uid>` 只是给人看的。
2. `sha1(uin)` 取的是**原始 20 字节**，不是 hex 字符串。这一步弄错，结果会是一串看起来
   很像但完全解不开的 hash。
3. 头部随机串取自文件开头 **128 字节**内**首个连续 16 字节可打印 ASCII**（`0x20..0x7e`），
   位于 1024 字节私有头里（会跳过长度不足 16 字节的短可打印前缀）。

已知测试向量（可用来核对实现）：

| 输入 | 值 |
| --- | --- |
| uin | `100000004` |
| 头部随机串 | `ExampleHeaderStr` |
| 结果 | `fc2931de80b9549aa953b024894e4f68` |

::: info 测试向量是构造的

上面这组是**按本节公式现算的示例**，不是从任何真实账号的库里取出来的。
换成自己的 `uin` 与 `header` 重算，结果应当能对上 —— 对不上说明实现有偏差。

:::

## 二、算法组合也和消息库不同

| 参数 | 常见消息库 | gpro 频道库 |
| --- | --- | --- |
| 私有头 | 1024 字节 | 1024 字节 |
| Page size | 4096 | 4096 |
| KDF 迭代 | 4000 | 4000 |
| KDF 算法 | `PBKDF2_HMAC_SHA512` | `PBKDF2_HMAC_SHA512` |
| **页 HMAC** | **`HMAC_SHA1`** | **`HMAC_SHA512`** |

若口令正确仍无法打开库，通常是页 HMAC 误用了默认的 SHA1。
WeQ 的 `testDatabaseKey` 会穷举 12 种组合，`getGuildDbKey(dbPath, uin)` 直接给出这个库的密钥。

::: warning

不要用「跑一次能开就算」来判断实现正确 —— 页 HMAC 用错时，某些库能读出首页、后面才报
`NOTADB`。判断标准是 `checkDatabaseHealth` 能过。

:::

## 三、库里有什么

频道用户资料缓存表 `t_GPro_CommonUserProfile_v2` 在 PC 端位于 `guild1.db`，在安卓备份中
位于 `gpro_v1-6_<uid>.db`（表结构与读取方式见 [guild — QQ 频道](/database/guild)）。
**真正的频道消息在 `guild_msg.db`**，gpro 库偏重频道模块的用户资料与配置索引。

安卓备份目录里 `gpro_v1-6_<uid>.db` 的文件名直接携带账号 `uid`，WeQ 在推导安卓
主数据库密钥时也会优先从该文件名解析 `uid`。

## 相关

- [数据库解密流程](db-decrypt.md) —— 通用取密钥与读库流程
- [手机数据库密钥计算](/tools/db-key) —— 顺手把 gpro 密钥也算出来
