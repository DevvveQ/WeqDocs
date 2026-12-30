# emoji.db — 表情

QQ 表情的本地库。WeQ 解析六张表：**内置系统表情元数据**、**商城表情包清单**、
**商城表情明细**、**收藏自定义表情**、**最近使用表情**和**关联 GIF 表情**。
单条消息里实际用到的表情走消息表的 face/mface 消息段（见
[face](nt_msg/elements/face.md) / [mface](nt_msg/elements/mface.md)），那张表存的是引用，这里是定义与本地目录。

对应 WeQ 解析实现：

| 文件 | 职责 |
| ---- | ---- |
| `packages/db/src/emoji/base_sys_emoji.ts` | `base_sys_emoji_table` → `SysEmoji` |
| `packages/db/src/emoji/market_emoticon_package.ts` | `market_emoticon_package_table` → `MarketEmoticonPackage` |
| `packages/db/src/emoji/market_emoticon.ts` | `market_emoticon_table` → `MarketEmoticon` |
| `packages/db/src/emoji/fav_emoji.ts` | `fav_emoji_info_storage_table` → `FavEmoji` |
| `packages/db/src/emoji/emoji_com_used.ts` | `emoji_com_used_table` → `RecentEmojiState`（读写） |
| `packages/db/src/emoji/related_emoji.ts` | `related_emoji_emoji_table` → `RelatedEmoji` |
| `packages/codec/src/proto/emoji/emoji_com_used.ts` | `emoji_com_used_table.48902` 的 protobuf schema |

---

## 一、`base_sys_emoji_table` — 内置表情元数据

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 81211 | `id` | INTEGER | 表情 ID（faceElement 的 faceId 回指这里） | 已验证 |
| 81212 | `desc` | TEXT | 外显文字（`[微笑]`；部分行直接是 emoji 字符） | 已验证 |
| 81214 | `unicodeId` | INTEGER | Unicode 字符表情的 face_id（如 😊 = 128522）；0/空 = 非此类 | 已验证 |
| 81215 | `stickerType` | INTEGER | 贴纸类型（对应 `QFaceExtra.stickerType`，发超级/动态表情时透传） | 已验证 |
| 81216 | `packId` | TEXT | 超级/动态表情所属表情包 id（`QFaceExtra.packId`）；0/空 = 无 | 已验证 |
| 81217 | `stickerId` | TEXT | 超级/动态表情在该包内的贴纸 id（`QFaceExtra.stickerId`）；0/空 = 无 | 已验证 |
| 81221 | `special` | INTEGER | `0` 正常 / `1` 特殊类表情 | 观测一致 |
| 81226 | `emojiType` | INTEGER | `1` 系统表情 / `2` emoji 表情 / `3` 动态可变表情（掷骰子等） | 观测一致 |
| 81266 | `category` | TEXT | 分类名（如「小黄脸表情」「emoji 表情」），可空 | 观测一致 |
| 81229 | `staticUrl` | TEXT | 静态图片下载地址 | 已验证 |
| 81230 | `apngUrl` | TEXT | APNG 动图下载地址（emoji 类无此链接） | 观测一致 |

`81218` 是 81229/81230 下载链接的 protobuf 包，无解析价值，跳过。`81216`/`81217` 同时非空且非 0 时，`SysEmoji.sticker` 置为 `true`。

### Unicode 字符表情（关键点）

`81214` 有值且非 0 的行是「Unicode 字符表情」（😊 这类）。它们会以 faceElement /
贴表情的形式被发送，**但没有本地图片资源** —— 前端必须按 Unicode 字符直接渲染：

```sql
SELECT … FROM base_sys_emoji_table WHERE "81214" IS NOT NULL AND "81214" != 0;
```

WeQ 的读法（整表）：

```sql
SELECT "81211","81212","81214","81216","81217","81221","81226","81266","81229","81230","81215"
FROM base_sys_emoji_table;
```

## 二、`market_emoticon_package_table` — 商城表情包清单

每行 = 用户添加到本地的**一个表情包**（不是单个表情）。纯 SQLite，无 protobuf。

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 80943 | `packId` | TEXT | 表情包 id，**主键**，等同 mface element 的 `emojiPackId` | 已验证 |
| 80947 | `name` | TEXT | 表情包名称（如 `3D萌弹PUPU鹅`） | 已验证 |
| 80948 | `summary` | TEXT | 描述文案 | 观测一致 |
| 80963 | `addTime` | INTEGER | 添加时间（unix 秒），列表排序键 | 已验证 |
| 80970 | `sizeInfoJson` | TEXT | 尺寸列表 JSON，如 `[{"Height":300,"Width":300}]` | 观测一致 |

与 mface 消息段的关联：消息里的 mface 带着表情包 id + 表情 id，
清单负责把 id 翻译成包名/描述；单个表情的图片资源不在库里，按 mface 的 CDN 规则取。

清单读取时会 `LEFT JOIN market_emoticon_table` 选取每个包首个 32 位 hex hash 作为封面（`coverHash`）；
缺少明细表时回退为单表查询：

```sql
SELECT p."80943",p."80947",p."80948",p."80963",p."80970", c.coverHash
FROM market_emoticon_package_table p
LEFT JOIN (
  SELECT e."80943" AS packId, MIN(e."80920") AS coverHash
  FROM market_emoticon_table e
  WHERE length(e."80920") = 32 AND e."80920" NOT GLOB '*[^0-9A-Fa-f]*'
  GROUP BY e."80943"
) c ON c.packId = p."80943"
ORDER BY p."80963" DESC;   -- 最近添加在前
```

## 三、`market_emoticon_table` — 商城表情逐张明细

每行 = 已添加商城表情包中的**一张表情**，图片字节仍按 mface 规则经本地缓存或 CDN 获取。

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 80920 | `hash` | TEXT | 表情图片 hash（也是 CDN 路径中的 hash） | 已验证 |
| 80943 | `packId` | TEXT | 所属表情包 id（对应 `market_emoticon_package_table.80943`） | 已验证 |
| 80921 | `name` | TEXT | 表情名称 | 已验证 |
| 80930 | `keywords` | TEXT | 关键词 JSON 数组字符串，可空 | 观测一致 |

## 四、`fav_emoji_info_storage_table` — 收藏自定义表情

每行 = 用户收藏的一张自定义表情，按 `80001 ASC` 排序与 QQ 面板顺序一致。

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 80002 | `id` | TEXT | 主键，形如 `<batch>_0_0_0_<HASH>_0_0` | 已验证 |
| 80001 | `order` | INTEGER | 面板排序号（0 起递增，越小越靠前） | 已验证 |
| 1002 | `batchId` | TEXT | 收藏批次（Unix 秒时间戳字符串） | 观测一致 |
| 80011 | `hash` | TEXT | 图片 hash | 已验证 |
| 80012 | `oriPath` | TEXT | 原图本地绝对路径（`personal_emoji/Ori/<hash>.<ext>`） | 已验证 |
| 80014 | `thumbPath` | TEXT | 缩略图本地绝对路径，可空 | 观测一致 |
| 80010 | `remoteUrl` | TEXT | 在线 CDN 地址，可空 | 观测一致 |

## 五、`emoji_com_used_table` — 最近使用表情（读写）

单行 KV 表（`48901 = 'emoji_com_used_key'`），`48902` 为 protobuf（`EmojiComUsed`）：

```text
48902 (BLOB)
└── 48902  EmojiComUsedInner
    ├── 80751  updatedAt     uint64   最后更新时间（Unix 秒）
    └── 80760  items[]       repeated 最近使用条目（最新在前）
        ├── 80770  faceId      uint32 表情 ID（对应 base_sys_emoji_table.81211）
        ├── 80772  sourceType  uint32 QQ 内部来源/分类枚举，原样保留
        ├── 80773  usedAt      uint64 使用时间（Unix 毫秒）
        ├── 80774  unicode     uint32 1 = Unicode 字符表情
        └── 80775  extra       bytes  Unicode 表情存 UTF-8 字符，否则多为空或 faceId 字符串
```

`EmojiComUsedDb` 同时支持读取（`list`）与更新（`record`，去重置顶并裁剪至最多 60 条）。

## 六、`related_emoji_emoji_table` — 关联表情 / GIF

每行 = 某关键词下的一张关联 GIF，按权重 `81045 DESC` 读取。

| 列 | 字段名 | 类型 | 含义 | 置信度 |
| -- | ------ | ---- | ---- | ------ |
| 81054 | `id` | TEXT | 主键，形如 `<gifHash><关键词>` | 已验证 |
| 81030 | `gifHash` | TEXT | GIF hash（本地文件名 `<hash>.gif`） | 已验证 |
| 81033 | `keyword` | TEXT | 关键词 / 标签 | 已验证 |
| 81029 | `remoteUrl` | TEXT | 在线 CDN 地址 | 观测一致 |
| 81051 | `localPath` | TEXT | 本地绝对路径（`emoji-related/emoji/<md5(关键词)>/<hash>.gif`） | 已验证 |
| 81045 | `weight` | INTEGER | 权重 / 热度（越大越优先） | 观测一致 |

## 七、未解析部分

- 表情商店/推荐相关缓存；
- 其它未触碰的表。

---

[← 返回数据库分析](index.md)
