# nt_msg.db — 消息数据库

`nt_msg.db` 是 NTQQ 存贮**聊天记录本体**的数据库：消息行、会话列表、未读状态都在这里。
本栏目的内容全部由 WeQ 依据自己的解析实现手写维护。

## 表一览

| 表 | 内容 | 文档 |
| -- | ---- | ---- |
| `c2c_msg_table` | 好友单聊消息 | [消息行](row.md) |
| `group_msg_table` | 群聊消息（结构同 c2c，多 40062 贴表情列） | [消息行](row.md)、[40062](40062.md) |
| `dataline_msg_table` | 数据线消息（我的手机 / 电脑 / 平板，结构同 c2c） | [消息行](row.md) |
| `recent_contact_v3_table` | 会话列表 | [recent-contact](recent-contact.md) |
| `recent_contact_top_table` | 置顶会话 | [recent-contact-top](recent-contact-top.md) |
| `hidden_session_storage_table_v1` | 隐藏会话 | [hidden-session](hidden-session.md) |
| `recent_contact_delete_storage` | 删除会话 | [deleted-session](deleted-session.md) |
| `msg_unread_info_table` | 未读信息 + 提醒高亮 | [unread-info](unread-info.md) |
| `nt_uid_mapping_table` | uid ↔ uin ↔ sortNo 目录 | [下见](#nt_uid_mapping_table) |
| `draft_storage_table_v1` | 草稿：输入了但还没点发送的内容（WeQ 读写） | [draft-storage](draft-storage.md) |
| `ai_session_table` / `ai_assistant_msg_table` | QQ AI 助手（小Q，chatType 45）的会话与消息，只读 | [ai-assistant](ai-assistant.md) |
| `service_assistant_contact` | 服务号会话目录（`41102` appId 为主键，见 `packages/db/src/contact/service_assistant_contact.ts`） | — |
| `service_assistant_msg_table` | 服务号消息（布局同 c2c，按 `40035` appId 分区） | [消息行](row.md) |
| `search_history` | QQ 最近搜索命中列表（`100210`/`100211`，见 `packages/db/src/contact/search_history.ts`） | — |
| `weq_recall_log` | WeQ 防撤回拦截记录表（实时账号启用防撤回时由 WeQ 建表） | [防撤回](../../guide/anti-recall.md) |

### 消息行

三张消息表的**列布局完全一致**，差别只在会话分区键（c2c 按 sortNo 分区、群按群号）。
逐列的字段表见 [消息行解析](row.md)；一行里最复杂的几个列：

| 列    | 名称                 | 结构                              | 说明                                                   |
| ----- | -------------------- | --------------------------------- | ------------------------------------------------------ |
| 40800 | 消息正文（MsgBody）  | `repeated ElementWire`            | 一条消息的富文本消息段序列，见 [40800 解析](40800.md) |
| 40801 | 消息装扮信息 | `MsgDressBody` | 气泡 / 聊天字体 / 挂件等装扮信息，见 [40801 解析](40801.md) |
| 40900 | 消息缓存（MsgCache） | `repeated MsgCache`（可递归嵌套） | 转发/引用时缓存的源消息快照，见 [40900 解析](40900.md) |
| 40062 | 贴表情（仅群聊） | `repeated EmojiSticker` | 群消息上的表情回应，见 [40062 解析](40062.md) |

> 📖 建议先读 [40800 解析](40800.md) 的前半部分 —— 「扁平信封」与「文件族共用字段」
> 两节是理解所有消息段的前提，各消息段文档不再重复这些内容。

### nt_uid_mapping_table

账号级的身份目录，三列：

| 列 | 含义 |
| -- | ---- |
| 48901 | sortNo —— 该账号给每个交互过的对端分配的 1 起递增小整数 |
| 48902 | uid —— 其它地方通用的不透明对端标识 |
| 1002 | uin —— 对端 QQ 号 |

它之所以重要：`c2c_msg_table` 的**会话分区列是 `40027`（= 这里的 sortNo）**，
所有有用的复合索引都建在它上面（`(40027,40003)` 等）；而应用层是按 uid 找会话的，
`40021` 恰恰**没有索引**。所以走快路径查 c2c 消息，必须先 uid → sortNo 翻译一次。
这张表很小且稳定，WeQ 在会话启动时整表读进内存（`UidMap`）常驻。

### WeQ 建的派生索引

QQ 给两张消息表建的复合索引**全部以会话键打头**（`(40027,40003)`、`(40027,40058)`…）。
这对「按会话翻消息」是够的，但**跨全库、按时间窗**的统计（年度报告）与按 uid 直接查私聊/数据线消息一条都用不上 ——
只能全表扫描并回表。WeQ 因此在开实时账号后于后台就地补建几类覆盖索引（并在启用防撤回时为 `weq_recall_log` 建检索索引）：

| 索引名 | 表 | 列 | 服务于 |
| ------ | -- | -- | ------ |
| `weq_annual_sendtime_src_group` | `group_msg_table` | `(40050,40013)` | 年度报告方向与作息统计（建新后删除旧 `weq_annual_sendtime_dir_group`） |
| `weq_annual_sendtime_src_c2c` | `c2c_msg_table` | `(40050,40013)` | 同上（私聊侧，建新后删除旧 `weq_annual_sendtime_dir_c2c`） |
| `weq_read_uid_seq_c2c` | `c2c_msg_table` | `(40021,40003,40050,40001)` | 按对端 uid 覆盖读取私聊序号与时间（`packages/db/src/msg/message_read_index.ts`） |
| `weq_read_uid_seq_dataline` | `dataline_msg_table` | `(40021,40003,40050,40001)` | 按设备 uid 覆盖读取数据线序号与时间（同上） |
| `weq_recall_by_time` | `weq_recall_log` | `(recall_ts)` | 防撤回记录按时间排序与增量查询（`packages/db/src/msg/anti_recall.ts`） |
| `weq_recall_by_conversation_seq` | `weq_recall_log` | `(table_kind,conv,orig_seq)` | 防撤回记录按会话与原序号检索未读撤回（同上） |

过滤列（sendTime）与发送来源列（sendType）都在索引里，查询退化成一次索引区间扫描，
不再碰表本体（群表 `countByDirection` 另行复用 QQ 既有 `group_msg_table_idx40011_40012_40027`
扣除同步占位空壳，避免把过滤表达式塞进主扫描引发回表）。这与[搜索的 FTS 索引](../fts.md)
**不是一回事**：这些都是就地 `CREATE INDEX` 的普通 B-tree，**SQLite 自己维护**，
QQ 写入时自动更新，WeQ 没有任何同步逻辑。

与 QQ 共存时，QQ 原有消息表的表结构不动，仅多出这几个 index 对象（防撤回启用时另增 `weq_recall_log` 表与触发器），`PRAGMA
integrity_check` 照常 `ok`，QQ 运行中 INSERT / UPDATE / DELETE 后索引即时一致；
`PRAGMA schema_version` 会 +1，但那是 SQLite 每次 DDL 的正常行为，不是 QQ 的校验
指纹（QQ 自己也在持续改它）。代价是每次写入的一点写放大（30 万行插入 1.12s → 1.25s）
与索引占用的空间（约表体的 1–2%）。

> 与[防撤回](../../guide/anti-recall.md)一样，这属于「WeQ 往 QQ 的实时库里写 DDL」。
> 只对实时账号生效；导入的静态备份（PC 快照 / 手机备份）**不写**，保持原样。

---

## 消息段（Element）索引

`40800` 由若干消息段（Element）组成，每段以 `elementType` 区分类型。各类型的字段解析见下；
未观测到的 elementType（12/15/19/20/22/24/25/29；其中 13 已有基础 schema 待补充样本）不单独成篇，
完整枚举见 [40800 解析 / elementType 全表](40800.md#elementtype-全表)。

| elementType | 名称                  | 文档                                        |
| ----------- | --------------------- | ------------------------------------------- |
| 1           | 文本 / @              | [text](elements/text.md)                  |
| 2           | 图片                  | [pic](elements/pic.md)                    |
| 3           | 文件                  | [file](elements/file.md)                  |
| 4           | 语音                  | [ptt](elements/ptt.md)                    |
| 5           | 视频                  | [video](elements/video.md)                |
| 6           | 系统表情              | [face](elements/face.md)                  |
| 7           | 回复引用              | [reply](elements/reply.md)                |
| 8           | 灰字提示              | [gray-tip](elements/gray-tip.md)          |
| 9           | 红包 / 转账           | [wallet](elements/wallet.md)              |
| 10          | ARK 卡片              | [ark](elements/ark.md)                    |
| 11          | 商城表情              | [mface](elements/mface.md)                |
| 13          | 结构化长消息          | 复用合并转发字段，见 [40800 解析](40800.md#elementtype-全表) |
| 14          | Markdown              | [markdown](elements/markdown.md)          |
| 16          | 合并转发              | [multi-msg](elements/multi-msg.md)        |
| 17          | 内联键盘（机器人按钮）| 见 [40800 解析](40800.md#elementtype-全表) |
| 18          | 群礼物（QUNGIFT）     | 与 ARK 共现，仅解析不渲染，见 [40800 解析](40800.md#elementtype-全表) |
| 21          | 通话记录              | [call](elements/call.md)                  |
| 23          | 在线文件              | [online-file](elements/online-file.md)    |
| 26          | 空间动态提示          | [qq-dynamic](elements/qq-dynamic.md)      |
| 27          | 弹射表情              | [emoji-bounce](elements/emoji-bounce.md)  |
| 28          | 位置共享              | 仅一个字段，见 [40800 解析](40800.md#elementtype-全表) |
| 30          | 在线文件夹            | [online-folder](elements/online-folder.md)|
| 43          | 推荐消息              | [ai-assistant](ai-assistant.md#四推荐消息43与操作栏44) |
| 44          | 操作栏                | [ai-assistant](ai-assistant.md#四推荐消息43与操作栏44) |
| 49          | 泡泡视频（BUBBLE_VIDEO） | 复用 [video](elements/video.md) 字段，另含 `45428 templateName` |

---

[← 返回数据库分析](../index.md)
