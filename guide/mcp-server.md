# MCP 服务器

WeQ 内置一个 **MCP（Model Context Protocol）服务器**，让外部 AI 客户端（Claude Desktop 等）
通过本地 HTTP 接口读取已授权账号的聊天数据和 QQ 邮箱。

打开位置：**设置 → 服务 → MCP 服务器**。

`list_settings` 可列出 WeQ 的设置名称、稳定 ID、所属页面、搜索别名和页面恢复范围，与设置前端、全局搜索及[设置项参考](./settings-reference.md)共用同一注册表。可按 `page` 或 `query` 筛选；它只返回公开定义，不读取当前设置值，也不修改设置。

## 1. 服务开关

- **启用 MCP 服务器**：开启后开始监听；首次开启会自动生成令牌；
- 桌面端所有账号窗口共用一个服务入口。各 MCP 会话独立选择账号；
- 关闭窗口默认只最小化到托盘，服务继续监听；完全退出 WeQ 时才停止。在本页可查看运行状态；
- 只绑 `127.0.0.1`，每个请求都需要带 **Bearer 令牌**；
- 状态行显示服务的运行情况与实际访问地址，可一键复制。
- 读取失败显示原因并可重试，不把未知状态当作已停止；未读取到状态时不能切换服务或重新生成令牌。

## 2. 连接信息

首次开启服务只会生成默认令牌，客户端还没有账号访问权限。在桌面端的「令牌可访问的账号」中，核对账号名称、号码和数据源。点击「只读授权当前账号」可将当前窗口打开的这份数据源授权给默认令牌。同一号码的其他备份不会一并授权。

也可以在每个令牌下分别设置各账号的权限。

- **不授权**：客户端无法访问该账号的这份数据源。
- **只读**：客户端可以查询这份数据源，查询仍可能访问 QQ 在线接口。
- **读取和操作**：客户端还可以用 `call_capability` 执行已登记的 QQ 操作，例如发送文本／图片／视频／语音／文件／富消息与合并转发、管理群或更新空间内容。

静态备份只提供「不授权」和「只读」。「读取和操作」适用于已登记的 QQ 操作，宿主命令、凭据、SQL 写入与支付操作没有接入该授权。

两种读取授权都允许通过 `execute_sql` 查询当前账号库中的原始数据。先用 `list_databases` 选择 `kind` 为 `account` 的库，再传入 `dbName` 和 `sql`，例如 `{"dbName":"nt_msg.db","sql":"SELECT name FROM sqlite_master LIMIT 10"}`。精简连接通过 `call_capability` 调用同名能力。只接受单条只读 `SELECT` 或 `WITH` 查询，分号只能出现在末尾。默认返回 1000 行（可通过 `maxRows` 调大至 50000 行），不开放全局 `login.db`。

为默认令牌设置账号权限后，从「连接信息」复制默认令牌或客户端配置。默认令牌生成后会显示「创建令牌」，可为不同客户端设置各自的权限。客户端使用有会话的 Streamable HTTP。

会话按空闲时间自动回收：超过 30 分钟没有请求的会话会结束；网关最多保留 128 个会话，每个令牌最多保留 32 个。达到上限时，先回收同一令牌、再回收全局最久未活动的空闲会话。所有会话都在处理请求、没有可回收的空位时，新的初始化请求才返回 HTTP 429 与 `error.data.code = "MCP_SESSION_LIMIT"`。被回收的旧会话再次请求时返回 HTTP 404 与 `MCP_SESSION_EXPIRED`，客户端按 Streamable HTTP 重新初始化即可。客户端应复用会话，并在结束时发送 `DELETE` 关闭会话。

创建新令牌后，WeQ 会定位到对应的授权子卡片。点击「复制令牌」保存，然后在卡片内设置各账号权限。
新令牌默认未授权任何账号，收起创建提示或离开设置页后无法再次查看该令牌的原文。

### 账号切换

- `list_accounts` 列出本令牌可访问的账号数据源，以 `configId` 区分在线库和静态备份。`open: true` 表示可用 `select_open_account` 直接选择。
- `switch_account` 等到目标账号就绪后返回，只改变当前 MCP 会话。目标尚未运行时，WeQ 会打开独立窗口。一个令牌只授权了一个账号时，可直接调用查询；有多个可用账号时先选账号。
- 后台任务可用 `select_open_account` 选择已打开的授权数据源。参数同为 `configId`，目标未打开时返回错误。
- 同一令牌的不同会话可以分别访问不同账号。更改令牌授权后，受影响的客户端需重新连接。切号会使当前会话原来的下载票据失效。

| 项 | 说明 |
| --- | --- |
| **端口** | 修改后立即重启服务（若正在运行）。端口被占用时最多尝试 20 个候选端口，自动跳过其他 WeQ 服务的预留范围，并在提示里告知实际端口 |
| **令牌** | 可显示 / 隐藏 / 复制；可**重新生成** |
| **客户端配置** | 可粘贴的客户端配置 JSON 片段 |

## 3. 一键安装到本机 AI 客户端

- **扫描本机已安装的 MCP 客户端**：列出各客户端的安装状态；
- 每个客户端显示状态：**已是最新** / **需更新** / **可安装**；
- 勾选后点安装，WeQ 会把自身写入选中的客户端（会**自动启用服务，不重复安装**）；
- 安装完成提示「重启 AI 客户端后即可在对话中调用 WeQ 工具」；
- 支持重新扫描。
- DeepSeek Harness 写入 home 级 `cordis.patch.yml`（默认 `~/.dsh/cordis.patch.yml`，遵循 `DSH_HOME`）中一个独立的 `insert` 块，不改动其它 patch 条目、注释或 `!!js` 表达式。

### 连接排障

401 响应的 JSON-RPC `error.data.reason` 区分三类错误：`auth_header_missing` 表示请求缺少或为空的 `Authorization` 请求头，`auth_header_invalid` 表示它不是 `Bearer <令牌>` 形式，`token_unknown` 表示令牌不匹配或已重新生成。按原因修正后，再从 **设置 → 服务 → MCP 服务器 → 连接信息** 复制当前令牌并更新客户端配置。401 同时带有 `WWW-Authenticate: Bearer`。

带旧会话 ID 的请求收到 404 且 `error.data.code` 为 `MCP_SESSION_EXPIRED` 时，说明会话因空闲或名额回收已结束，重新初始化即可。初始化收到 429 且 `error.data.code` 为 `MCP_SESSION_LIMIT` 时，说明当前令牌或网关的会话都在处理请求；按错误提示关闭闲置的 MCP 客户端，等待当前请求结束后重试，空闲会话也会自动回收。

::: info

持有令牌即可读取已授权账号的聊天数据与可访问邮箱。请妥善保管令牌，不要把监听地址和令牌暴露到公网。

:::

<a id="feature-maintenance.message-performance"></a>

## 4. 消息性能快照

`get_message_performance` 只读取当前账号的性能统计，不触发聊天查询。
普通启动返回排队、原生等待及阶段汇总；以 `WEQ_DATABASE_DIAGNOSTICS=1` 启动时，
额外返回匿名请求编号、查询指纹、源码调用点和在途关联。
逐查询记录有界且只保留在内存，不包含正文、SQL、参数或账号/会话标识。

`get_messages`、`get_dataline_messages` 和 `get_guild_direct_messages` 翻页时，把上一页的 `nextBefore` 原样传给 `before`。游标是字符串，不是消息序号；它可以在同序号的多条消息之间续读。旧的数字序号游标仍可使用，但按原来的序号范围查询。
`list_dataline_conversations` 从本地数据线消息表发现设备会话，即使会话已经离开最近列表也能找到。

`get_messages` 在 `includeIds: true` 时附带 `elementCount` 与存在的 `deletedKind`、`recall` 标记。群消息原生 `@全体` 以 `mentionAll` 标出，`only` 表示除了全体提醒、空白文本和回复引用之外没有其他元素，`with_content` 表示同时有其他内容；键入同样的字样不生成该字段。`get_message_details` 也返回 `mentionAll`。

`get_chat_image_file` 用 `kind`、`conv`、`msgId`、`imageIndex`（从 0 数图片元素）读取本机图片路径。缺少原图时沿 WeQ 已配置的下载链路尝试补图，失败可返回已缓存的缩略图。`variant` 区分 `original` 与 `thumbnail`，找不到返回 `found: false`。文件消息中的图片若有 QQ 本机缩略图或可取图的文件 token，也占同一图片序号；优先返回已验证可读的缩略图；QQ 未声明路径或声明路径已失效时，按原消息的私聊或群文件场景补取缩略图，标为 `sourceKind: file`，不会用文件 token 走图片 CDN。路径在 WeQ 主机上；该工具不调用 OCR 或视觉模型。

`get_message_details` 的文件图片元素在 `includePayload: true` 时以 `thumbnailDeclared: true` 标明 QQ 声明了本机缩略图，仅带可补取文件 token 时标为 `thumbnailFetchable: true`，不返回未校验路径；`includeMedia: true` 的媒体详情只读本地（不联网），返回已验证可读的 QQ 本机缩略图或已缓存的 WeQ 缩略图，不把缩略图填进原文件 `localPath`。该工具也可回查回复引用，并对常见 Ark 卡片提取标题、来源与摘要。若在同一会话的本地记录中唯一定位到原消息，回复元素的 `payload.original` 返回 `msgId`、`msgSeq`、`sendTime`（Unix 秒），均为字符串。用同一个 `kind`、`conv` 和 `original.msgId` 读取原消息；`payload.origMsgId` 是 QQ 的引用字段，不能当作消息主键。没有 `original` 时，`quoteText` 只是引文预览，不会联网补拉。

`get_message_details` 默认 `includeDecoration: true` 附带该消息在本地列 `40801` 记录的装扮信息（气泡、字体、挂件、字体原始值与字号特效），并在 `reactions` 中保留贴表情类型（`emojiType` / `emojiTypeLabel`）。

`fetch_history_window` 支持按会话与 `msgSeq` 窗口在线拉取漫游历史（单次最多约 30 条，结果写入漫游缓存），私聊支持传 `uid` 或 QQ 号；每条返回附带 `msgId`、`sendTime`、`senderUid`（及私聊 `clientSeq`）供 `get_message_details` 回查。`get_message_details` 按 `msgSeq` 查询在本地主表未命中时也会回退漫游缓存。`list_buddies` / `search_buddies` 附带好友分组名称 `categoryName`，`list_groups` / `search_groups` / `get_group_info` 附带当前账号群内角色 `selfRole`，`get_group_essence` 传 `online: true` 可在线分页拉取实时群精华与正文摘要。

## 5. 功能目录

使用 `list_features` 按名称、别名、拼音、稳定 ID、领域或类别搜索，再用 `get_feature` 查稳定 ID 的详情。两者同时返回结构化数据与 JSON 文本。
已收录的能力、导航和各模式注册情况见[功能参考与工具索引](./features.md#工具索引)。
列表默认每页 20 项，最多 500 项，按返回的 `nextOffset` 继续翻页。
已知用户使用哪个客户端时，可以指定 `desktop`、`web` 或 `remote`。

例如先查询「默认聊天模型」，再查询 `setting:llm-default-model`，可分别看到设置位置和当前默认模型是否可用。
群相册的详情会指出需要群上下文。`tools[].exposed` 表示关联工具是否注册在当前连接，具体查询仍受账号和运行条件影响。外部 MCP 返回入口描述，用户可在 WeQ 中打开对应页面。

### 按需查询和调用

桌面 MCP 支持两种地址，使用同一个端口和 Bearer 令牌。

| 地址路径 | 客户端加载的工具 |
| --- | --- |
| `/mcp` | 兼容已有配置，保留原来的直接查询工具，并提供按需目录 |
| `/mcp/compact` | 八个工具，涵盖账号选择、功能查找及能力发现和调用 |

新接入的通用助手可以点设置页的「复制精简地址」，已有自动化仍可使用原地址。使用流程如下。

1. 连接并选择账号。仅授权一个数据源时可直接查询，多账号按 `configId` 选择。
2. 调用 `list_capabilities`。传 `source: "weq"`（默认）查看应用能力，传 `source: "onebot"` 查看当前账号在线的 OneBot 动作。可用 `group` 或 `query` 缩小范围。默认每页 15 项，最多 2000 项，使用 `nextOffset` 续页。列表只返回名称、简述、领域和操作级别。
3. 调用 `get_capability`，传相同的 `source` 和所选 `name`，取得单项说明与 `inputSchema`。
4. 调用 `call_capability`，传相同的 `source`、`name` 及对象 `arguments`。单次内联响应预算默认 240,000 字符（可通过 `WEQ_MCP_MAX_RESPONSE_CHARS` 调整）；超出时完整 JSON 自动落盘到仅当前用户可读的本机临时文件，返回 `_spilled: true`、`filePath`、裁剪预览与分页游标，本机客户端可直接读取或继续翻页。

例如可按关键词 `search_global_content` 查找当前账号的应用搜索，再按类别查找 `file`、`qzone` 或 `mailMessage`。传 `sources: ["assistant"]` 与 `category: "chatRecord"` 可查助手记录。搜索使用 WeQ 的现有索引和当前数据源范围。

OneBot 来源需要当前在线账号已经启用 [OneBot](./onebot-cc-connect.md)。它沿用 daemon 的实际注册、参数校验与回执，同一个动作是否上线取决于当前后端。精简地址无需再配置外部 OneBot HTTP 地址或令牌。在账号授予「读取和操作」权限后，可通过 WeQ 能力调用 `send_file_message` / `send_media_message` / `send_rich_message` / `send_forward_message` 或 OneBot `upload_private_file` / `upload_group_file` 发送本地文件与富媒体；`send_msg`、`send_qzone_msg` 和 `_send_group_notice` 仍保持纯文本参数校验。遇到写入结果不确定时，先查实际状态再决定是否重试。

## 6. QQ 邮箱

- `list_mail_folders` 列出文件夹。`list_mail_messages` 按文件夹从第 0 页起查询；传 `keyword` 时走 QQ 邮箱在线搜索，不限于该文件夹。
- `get_mail_message` 对已读邮件直接返回完整正文。未读邮件默认只做只读预览并保留未读状态，正文不可用时会返回 `bodyAvailable: false`、`bodyUnavailableReason: "unreadPreview"`、`hint` 与 `nextAction`；需要正文时按 `nextAction` 传 `allowMarkRead: true` 重试（QQ 邮箱服务端可能将该邮件标为已读）。会话邮件的 `thread` 返回子邮件列表（`bodyUnavailableReason: "thread"`），按子邮件 id 逐封读取。可用的附件会附下载 ID。提供正文时，传 `linkHosts: ["example.com"]` 可提取指定主机的 HTTPS 链接。
- `download_mail_attachment` 按附件 `id` 返回 `downloadPath`，客户端对同一个 MCP 服务地址发起 `GET`，并在请求头携带同一个 Bearer 令牌。支持已知大小且不超过 64 MiB 的文件；工具不写客户端磁盘，其他附件可在 QQ 邮箱界面下载。

邮件工具复用当前账号的 WeQ 邮箱连接，无法访问时报告实际错误，不从聊天里的邮箱提醒猜正文。切换账号后，旧附件 ID 不再可用。

## 7. 群资源与本地搜索

- 先用 `find_contact` 确认群号或私聊 `uid`；`find_contact` 同时扫描最近会话、全量好友录、本地资料缓存与全部群聊（不受最近 200 会话或 500 好友截断限制）。`exactGroups: true` 只查精确群名、备注或群号，同名时用群号区分。`list_group_files` 从根目录开始，传 `folderId` 浏览子目录，传 `nextOffset` 读同一目录的下一页。
- `find_contact` 的模糊查询以及 `search_buddies`、`search_groups` 支持按全拼、首字母、备注或号码搜索全量本地候选；`list_conversations` 支持 `kind="c2c"|"group"` 过滤与 `offset` 翻页。
- 用 `list_group_files` 返回的 `groupCode`、`folderId` 和文件的 `fileId` 调用 `download_group_file`。该工具需要 QQ 在线，不依赖 OneBot；下载方法见下一节。
- `get_group_albums` 返回相册 ID。以同一 `groupId` 和相册 `albumId` 调用 `get_group_album_photos`，用 `nextCursor` 分页读取照片和视频。群目录与相册媒体需要 QQ 在线；离线及服务端失败不会作为空列表返回。
- `search_local_resources` 一次搜索一种来源：`chatAttachment`（聊天附件）、`groupFile`（已观察到的群文件）、`collection`（本地收藏）。同时返回结构化数据与 JSON 文本；`status: unavailable` 表示该来源未覆盖，`coverage.limited` 表示存在候选上限。`nextOffset` 仅延续相同关键词与来源的本地查询。
- 聊天附件的 `target` 可交给 `get_message_details`；群文件按 `target.groupCode`、`target.folderId` 浏览并用 `target.fileId` 区分同名文件；收藏的 `cid` 可交给 `get_local_collection`。本地查询不联网补历史。
- `search_messages` 和 `search_in_conversation` 查询 QQ 本地消息索引，支持 `mineOnly`、`sender`、`startDate` / `endDate`、`extraKeywords`（多词 AND）、`convs`（限定会话）及 `sort="recent"` 下的 `before` 游标无漏翻页。用返回的 `kind`、`conv` 和命中的 `msgId` 可调用 `get_message_details`，或直接用 `get_messages` 的 `aroundMsgId` + `context` 跳转并读取前后对话上下文。`find_people_who_mentioned` 支持 `mineOnly`、`startDate`/`endDate`、`samplesPerPerson` 并附带 `sampleConv`/`sampleMsgId`。刚收到或未进入索引的消息可按会话读取。
- `get_messages_by_date` 直接查询某个北京时间日期的本地消息。`hasMore` 为 `true` 时，保持同一会话和 `date`，把 `nextBefore` 传给 `before` 继续向前翻页。
- `get_daily_digest` 默认通过全量本地 SQL 聚合统计当天全部群聊与私聊消息及北京小时分布（并为前列会话附带最新一条摘要），`coverage` 如实说明覆盖范围。

## 8. 聊天媒体与转发

- 读取私聊或群聊消息时设 `includeIds: true`，把同一个 `kind`、`conv` 和 `msgId` 传给 `download_chat_file`（普通附件）、`download_chat_voice`（WAV）或 `download_chat_video`（视频原片）。同一消息有多个同类元素时，用从 0 开始的 `fileIndex`、`voiceIndex` 或 `videoIndex`，默认取第一个。本地缺文件时复用 WeQ 已有的在线链路。
- 用同一个 MCP 服务地址和 Bearer 令牌对返回的 `downloadPath` 发起 `GET`。路径在 5 分钟内有效，切换账号后失效。每个文件上限 64 MiB；视频不可用时不会用封面代替原片。
- `transcribe_voice_message` 默认优先复用消息内已有转写（`refresh: true` 时跳过），再按 WeQ 设置顺序在 QQ 官方在线转写（需 QQ 在线且已连接同步代理或具备免提权抓包权限）与本地模型间回退；走本地通道且本机缓存缺失时，自动按 rkey/OIDB 补拉语音。也可用 `engine` 指定 `online` 或 `local`。结果只返回本次调用，不写回 QQ 聊天记录。
- `ocr_image_text` 对指定聊天消息中的图片执行文字识别（普通图片在线优先，不可用时回退本地 PP-OCR；文件图片仅用已验证的缩略图走本地 OCR，缺失时可按原消息场景补取，复用独立识别缓存）；外部 MCP 仅支持按聊天消息定位，不接受本机任意文件路径。
- `get_forward_messages` 优先读取本地合并转发缓存。传入 `kind`、`msgId` 和对应的 `conv` 后，在没有缓存时可从该消息在线补拉；只传 `kind` 和 `msgId` 仍只查本地。

---

下一步 → [语音转文字](voice-transcribe.md)
