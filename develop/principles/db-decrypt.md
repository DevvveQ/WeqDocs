# 数据库解密流程

NTQQ 的数据库是 **SQLCipher v4**，文件开头还叠了一段 QQ 自己加的包装头。
WeQ 不去改库、不改 QQ 进程内存，而是拿到 raw master key 之后通过一个
**offset VFS** 透明跳过文件头，把「已解密的库」直接当普通 SQLite 读。

本篇讲清三件事：密钥从哪来、算法怎么定、读的时候怎么绕过包装头。
具体接口签名见[nt_helper.node 接口文档](/develop/nt-helper-interface)。

## 一、文件布局

一个 QQ 库文件大致是：

```
偏移 0x000 ┌─────────────────────────┐
           │  QQ 包装头（1024 字节）  │  不参与 SQLCipher 分页
偏移 0x400 ├─────────────────────────┤
           │  SQLCipher 第 1 页       │  含 16 字节 salt（前 16 字节）
           │  ...                     │
           └─────────────────────────┘
```

这 1024 字节不是 SQLCipher 规范的一部分，是腾讯加的。标准 SQLite 工具打开
QQ 库会直接报 `file is not a database`，原因就在这一段。

因此 WeQ 的做法是**不改文件**：native 侧注册一个 offset VFS，把逻辑偏移整体
平移 1024 字节，SQLite 看到的就是一个从 0 开始的正常库。

> 包装头长度不是硬编码的全局常量。`login.db` 等库的布局不同，nt_helper 会从
> 文件头自动识别，同一进程可以同时打开 QQ 布局与标准布局两类库，不需要子进程。
> 保留页按文件设置：QQ 布局保留 `262144`，标准布局保留 `262145`。

## 二、密钥从哪来

raw master key 是 16 字节，不是用户密码。WeQ 有多条获取路径，按可用性排序：

| 路径 | 前提 | 特点 |
| --- | --- | --- |
| 纯协议 `quickLogin` | `login.db` 里有缓存的 a1 + 设备 guid | **不读内存、不注入、不提权**，登录服务器换票据后顺带发 OIDB `0xcde_2` 取 `dbKey` |
| 纯协议 `qrLogin` | 无需本地缓存 a1，手机扫码确认 | 同为纯协议登录，换票据后可同连接发 OIDB `0xcde_2` 取 `dbKey` |
| `scanKeyFromDatabase` | QQ 正在运行 | 零注入内存扫描，先用 `dbPath` 过滤候选，锚点/簇扫描失败时回退全内存扫描 |
| 离线计算 | Android 等外部来源 | 不依赖本机 QQ 进程 |

主推第一条：它对 QQ 进程零影响，用户也不需要重启 QQ 或预先登录。
内存扫描是 QQ 在线时的补充手段，不是首选。

扫描出来的候选**必须校验**：不是所有 16 字节串都是密钥。校验方式是拿候选去
试解库，能通过页 HMAC 的才算数 —— 见下一节。

## 三、算法组合：page-HMAC × KDF-HMAC

SQLCipher v4 有两个独立的 HMAC 用途，容易混：

- **KDF-HMAC**：PBKDF2 派生密钥时用什么摘要
- **page-HMAC**：每页的完整性校验用什么摘要

两者在 QQ 的不同库上**可以不一致**。实测常见消息库是
`KDF=PBKDF2_HMAC_SHA512` + `page=HMAC_SHA1`，而 `gpro` 频道库是
`KDF=PBKDF2_HMAC_SHA512` + `page=HMAC_SHA512`（对比见 [gpro 频道库密钥](gpro-database.md)）。

所以 `CipherAlgo` 是一个二元组：

```js
{ pageHmacAlgorithm: 'SHA1', kdfHmacAlgorithm: 'SHA1' }
// page: 'none' | 'SHA1' | 'SHA256' | 'SHA512'
// kdf : 'SHA1' | 'SHA256' | 'SHA512'
```

`pageHmacAlgorithm: 'none'` 是一档特殊值 —— 库没开页 HMAC，此时**不能**
把「坏页清单为空」当成「库是好的」，只是这张地图没意义。

不知道算法时先用 `testDatabaseKey` 探测，它会穷举 **12 种组合**
（4 种 page × 3 种 KDF），返回能解开的那一组。

## 四、读库

拿到 `(raw key, algo)` 之后，原生侧按 `dbPath` 维护**有界只读连接池**与独立写连接，
每条连接只在初始化时驱动一次 PRAGMA 解密序列：

1. 常规并发读取走 `executeDatabaseRead`（支持取消与读取预算）；直接调用时也可首次
   `executeSqlWithKey(dbPath, sql, key, algo)`，随后同一 `dbPath` 复用 `executeSql(dbPath, sql)`；
2. 登出或释放句柄时调用 `closeDb(dbPath)`。

运行时不引入 `better-sqlite3`：QQ 加密库统一走 `nt_helper` 原生池，WeQ 自身维护的
明文缓存与元数据 SQLite（如联系人历史、漫游缓存、任务归档、统计库等）则直接使用
Node 内置 `node:sqlite`。

## 五、解密落盘

需要一份「任何 SQLite 工具都能打开」的明文库时，有两个接口：

| 接口 | 做法 | 适用 |
| --- | --- | --- |
| `fastDecryptDatabase` | 按 4096 字节物理页流式解密落盘 | 快，内存恒定，但导出期间 QQ 若 checkpoint 可能撕页，且不重排保留页 |
| `safeDecryptDatabase` | 读走 SQLite，`sqlcipher_export` 导出 | 长导出不怕并发写，无中间文件，产出标准 SQLite 页布局 |

两个产物都会去掉 QQ 的 1024 字节包装头。区别在于页布局：`fastDecryptDatabase` 按物理页
原样写出，保留源库的页号与 reserve 区（超过 1 GiB 的 QQ 库仍保持保留页 `262144`）；
`safeDecryptDatabase` 通过 `FileLayout::STANDARD` 写出真正的标准 SQLite 页布局（保留页
`262145`）。

> 业务侧通过 `selectDatabaseDecryptMethod(dbPath, mode)` 选择解密方式：对 ≥ 512 MiB
> 的库仍保守切换到 `safeDecryptDatabase`，兼顾长耗时导出期间的并发安全与大库标准页布局。

## 六、手机消息备份（`msgbackup`）解密

QQ 手机聊天备份目录（`<账号>/nt_data/msgbackup/<32 位大写 hex>/`）采用另一套文件加密，
同样不修改原始备份目录，解密后的副本与媒体摘要均留在 WeQ 缓存中：

1. **包装头与取密钥**：正式库包含 1024 字节包装头（`SQLite header 3\0` + `MSG0`）。
   - 新版 NT `msgbackup` 在 `MSG0` 后携带 protobuf `key_meta`（128 hex），通过在线 QQ 发
     OIDB `0xcde_2` 换取 16 字节原始密钥；
   - 旧版 PCQQ TD/MSG0（`Msg3.0.db` 系）在 `MSG0` 后携带 `TD` 头与 `bufSvrSealEnc`（按长度
     取反 XOR 解码后为 61 字节），通过原始 SSO 命令 `sso_cryptsvr.0x12c`（不套 OIDB、不签名）
     换取 16 字节密钥。
2. **页级 / 字段级解密**：正式库在 1024 字节头之后是 8192 字节一页、逐页独立 XXTEA（6 轮）
   加密的标准 SQLite 页流；临时库本身是可直接打开的 SQLite，仅 `msg.chatUin`、`extensionData`、
   `extraData` 与 `res.extraData` 为大端 TEA-16 反馈模式密文。
3. **落盘自检**：解密产物在落盘前必须通过 `SQLite format 3\0` 文件头校验和 `PRAGMA quick_check`
   返回 `ok`，任意库失败都会中止导入，不留半成品。

## 七、库坏了怎么办

QQ 库偶尔会有物理坏页（`SQLITE_CORRUPT` / `SQLITE_NOTADB`）。
WeQ 的处理分三档，逐级放宽：

1. **严格**：正常连接，坏就报错。
2. **宽容（salvage）**：`executeSqlSalvage*` 不因损坏抛异常，返回 `ok:false` + 错误码，
   由调用方决定放弃还是缩小范围；级别 ≥ 1 时换访问路径（`NOT INDEXED`）重试。
3. **分块扫描**：`executeSqlSalvageScan*` 读不出的块先换路径、再二分到 `minSpan`，
   仍坏就记成「跳过区间」。在降级预算内返回读出的存活行与 `skipped` 跳过区间清单
   （`ok:true, degraded:true`）；超出预算、未授权跳过（`level < 2`）或该表已被隔离时返回
   `ok:false` 并清空行集 —— 不许把未交代缺口的残缺结果当完整结果用。

要重建整个库则走 `recoverDatabase`（或按需读加密页、不落完整明文副本的 `recoverDatabaseStreaming`）：
先在同一维护锁内完成常规坏页扫描并传入 `source_scan`，随后依次执行解密（或流式读页）→
SQLite recover → 经 offset VFS 直接写入带 QQ 头的重新加密产物 → 自检，源库全程只读。

## 八、相关

- [nt_helper.node 接口文档](/develop/nt-helper-interface) — 全部函数签名与返回类型
- [gpro 频道库密钥](gpro-database.md) — 算法组合不一致的实例
- [商城表情的解密](mface-decrypt.md) — 另一套独立的加密体系
- [数据库一览](/database/) — 各库的表结构

---

[← 返回原理总览](index.md)
