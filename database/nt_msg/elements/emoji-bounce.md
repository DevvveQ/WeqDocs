# elementType 27 — 弹射表情

对应 WeQ 解析实现：`packages/codec/src/proto/msg/element.ts`（`elementType = 27`）。

表情弹射（QQ 内部名 FACEBUBBLE）—— 会「弹进」聊天窗口的动画表情。tag 段为 `521xx`。

---

## 一、字段

下列字段常见于 EMOJI_BOUNCE element；其中 52138 / 52139 在新版样本中可能缺席，
由解码层按 `emojiBounceCount` 与 `emojiBounceName` 合成摘要兜底。

| tag | 字段名 | 类型 | 含义 |
| --- | ------ | ---- | ---- |
| 52132 | `emojiBounceId` | uint32 | 外层 id / 类型标记；旧版曾直接写 faceId，新版样本恒为 13，仅作兼容回退 |
| 52133 | `emojiBounceCount` | uint32 | 弹射个数（旧注释误作未知 bool 标志） |
| 52134 | `emojiBounceName` | string | 弹射表情名称 |
| 52137 | `emojiBounceDetail` | message | 嵌套详情，见下 |
| 52138 | `emojiBounceTextSummary` | string | 文本总结（含弹射个数），新版样本可能缺席 |
| 52139 | `emojiBouncePcText` | string | 电脑端显示文本，新版样本可能缺席 |

## 二、`emojiBounceDetail`（52137）

新版 QQ 把真实表情 id 放在 52142，`name` 与 52143/52144 是名字冗余；
52142 非零时优先于外层 52132 作为表情 id。

| tag | 字段名 | 类型 | 含义 |
| --- | ------ | ---- | ---- |
| 52142 | `flag52142` | uint32 | 真实表情 id（非零时覆盖外层 52132） |
| 52143 | `name` | string | 名称（同 52134） |
| 52144 | `textSummary` | string | 名字冗余副本（WeqBot `EMOJI_BOUNCE_DETAIL.name2`） |

---

[← 返回消息段索引](../index.md#消息段element索引)
