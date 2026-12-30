# buddy_msg_fts.db / group_msg_fts.db — 消息全文搜索

QQ 自带的**消息全文搜索索引**，两个独立的库：

| 库 | 内容表 | 覆盖范围 |
| -- | ------ | -------- |
| `buddy_msg_fts.db` | `buddy_msg_fts` | 私聊消息文本 |
| `group_msg_fts.db` | `group_msg_fts` | 群聊消息文本 |

两个库的**表结构、列布局完全一致**，只是数据范围不同。位置都在账号目录的
`nt_db/` 子目录下（和 `nt_msg.db` 同目录）。

对应 WeQ 解析实现：

| 文件 | 职责 |
| ---- | ---- |
| `packages/db/src/msg/buddy_msg_fts.ts` | 私聊搜索（`BuddyMsgFtsDb`） |
| `packages/db/src/msg/group_msg_fts.ts` | 群聊搜索（`GroupMsgFtsDb`） |
| `packages/db/src/msg/source_search.ts` | 直读 QQ 源 FTS5 索引（`SourceMsgSearchDb`，现行主链路） |
| `packages/db/src/msg/source_search_contract.ts` | 源库 FTS5 虚表结构与分词器契约校验 |
| `packages/db/src/msg/search_index.ts` | 历史遗留的自建 trigram 副本索引（`MsgSearchIndexDb`，运行时已退役） |
| `packages/service/src/common/search_index_retirement.ts` | 安全退役并清理历史自建索引目录 |
| `packages/db/src/msg/types.ts` | `BuddyMsgFtsHit` 命中结构 |
| `packages/service/src/account/msg_search.ts` | service 层组装（uid → sortNo 翻译等） |

---

## 一、一个库里有两样东西

以 `buddy_msg_fts.db` 为例：

- `buddy_msg_fts` —— **普通内容表**：拍平的消息文本 + 身份键列；
- `buddy_msg_fts_fts` —— 建在内容表上的 **FTS5 虚表**，声明
  `tokenize = 'pinyin_letter 0'`（少数来源为 `trigram`）。

### 如何查询 QQ 的 FTS5 表

`nt_helper` 原生 SQLite 构建已注册兼容 `pinyin_letter 0` 查询的分词器（通过
`weq_qq_pinyin0_query_version() = 'qq-char0-ascii-query-v1'` 校验）以及大小写折叠辅助函数
`weq_trigram_contains`。因此现行检索优先通过 `SourceMsgSearchDb` **直接向
`buddy_msg_fts_fts` / `group_msg_fts_fts` 发起 `MATCH` 粗筛**，再用内容表条件精确过滤，
无需把整库解密复制成明文副本。

如果目标库结构不满足 FTS 契约、存在未索引缺口或原生能力不可用，查询自动回退到内容表上的
`LIKE '%kw%'` 扫描，再由 JS 按相关性启发式重排，保证搜索功能始终可用。

## 二、列结构

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 40001 | `msgId` | INTEGER | 消息 id，UNIQUE，回指 `c2c/group_msg_table` | 已验证 |
| 40003 | `msgSeq` | INTEGER | 会话内 seq，**与主消息表同值**，可直接驱动跳转 | 已验证 |
| 40010 | `chatType` | INTEGER | 会话类型（1 = c2c，2 = 群） | 已验证 |
| 40020 | `senderUid` | TEXT | 发送者 uid | 已验证 |
| 40021 | `targetUid` | TEXT | 会话标识（对端 uid / 群号）——**无索引** | 已验证 |
| 40027 | `sortNo` | INTEGER | 会话分区键，**有索引**：私聊 = `c2c_msg_table.40027` 的 sortNo，群聊 = 群号 | 已验证 |
| 40050 | `sendTime` | INTEGER | 发送时间（unix 秒），候选池的排序键 | 已验证 |
| 41701 | `content` | TEXT | **拍平的可搜索正文**（已无 40800 protobuf，纯文本） | 已验证 |
| 41702 | `fileName` | TEXT | 文件名（文件消息才有），单独可搜 | 观测一致 |

与主消息库的关系：这张表是 `nt_msg.db` 消息行的**投影索引** ——
只存身份键 + 拍平文本，没有消息体。命中后拿 `40001`/`40003` 回消息表取原始行。

### 快慢路径的约定与主消息表一致

- 私聊按会话过滤**必须走 `40027`（sortNo，有索引）**，调用方先用 `UidMap`
  把 uid 翻译成 sortNo；`40021`（uid）无索引，只作翻译不到时的兜底；
- 群聊 `40027` 就是群号，无需翻译。

## 三、搜索的实现要点

候选池策略（两张表相同）：按相关性排序时 `LIMIT = min(10000, max(limit × 20, 100))`
（`RELEVANCE_HARD_POOL_CAP = 10_000`）；按时间排序（`sort: 'recent'`）时封顶 `50_000`
（`RECENT_HARD_POOL_CAP = 50_000`）。先粗取候选池，相关性重排后再裁到 `limit`，
避免热词拖爆内存或误截断高分页请求。

私聊与群聊两张表（`BuddyMsgFtsDb` / `GroupMsgFtsDb`）均支持两类专用查询：

- **按文件名搜**（`searchFiles` / `searchFilesByKeyword`）：只匹配 `41702`；
- **热词的会话排行**（`topConversationsByKeyword`）：`GROUP BY 40027` 统计命中数取 Top ——
  内层 `LIMIT 200000` 有界扫描，超热词的计数是近似值，但 Top 会话足够正确（私聊分区键
  为 sortNo，调用方经 `UidMap` 反查 uid）。

WeQ 的回退 `LIKE` 读法：

```sql
SELECT "40001","40010","40021","40020","41701","40050","41702","40003"
FROM group_msg_fts
WHERE "40027" = ? AND ("41701" LIKE ? ESCAPE '\' OR "41702" LIKE ? ESCAPE '\')
ORDER BY "40050" DESC
LIMIT ?;
```

## 四、直读 QQ 源 FTS5 索引（`SourceMsgSearchDb`）

`UnifiedSearchService` 现行使用 `SourceMsgSearchDb` 直接查询 QQ 源库，
**不解密复制整库、不自建派生库、不做增量同步**：

1. **只读契约校验**（`probe`）：在同一次只读查询里读取 `schema_version`、`pragma_table_info`
   与 `*_fts` 的 `CREATE VIRTUAL TABLE` DDL，经 `sourceFtsContract` 核验主键 `41700`、
   内容表绑定及分词器（`pinyin_letter 0` 或 `trigram`），再检查 `*_fts_docsize` 与内容表的覆盖度；
2. **FTS5 锚点粗筛 + 精确过滤**：把搜索词抽成 FTS 锚点短语后在 `*_fts` 上执行 `MATCH`
   （`likeCandidates` / `page` / `topPartitions`），同时补并少量尚未入 `*_fts_docsize` 的缺口行，
   再对候选行做 `LIKE` 或 `weq_trigram_contains` 精确匹配；
3. **版本变更与降级**：每次查询一并核对文件 `dev:ino`、`-wal`/`-journal` 修订与 `schema_version`，
   来源变化或索引不可用时自动失效并回退内容表 `LIKE` 扫描。

> **历史说明**：早期版本曾通过 `MsgSearchIndexDb`（`packages/db/src/msg/search_index.ts`）
> 解密源库并在本地自建 `weq_fts_idx` trigram FTS5 副本库。该方案已从运行时退役，
> 旧的 `buddy_msg_fts/index.db`、`group_msg_fts/index.db` 缓存目录由
> `retireSearchIndex`（`packages/service/src/common/search_index_retirement.ts`）校验后自动清理。
>
> 导入的静态备份目录可能根本没有 fts 库 —— 这是常态而非错误，
> 路径解析返回 `null`，搜索降级为不可用或走主库扫描。

---

[← 返回数据库分析](index.md)
