# elementType 26 — 豆腐块 / 动态提示卡（TOFU）

对应 WeQ 解析实现：`packages/codec/src/proto/msg/element.ts`（`elementType = 26`）与 `packages/codec/src/domain/msg/qq_dynamic.ts`。

好友说说、个性签名、生日礼物提醒、装扮变更、密友绑定、新好友迷你资料卡等一类卡片共用这一个 element，QQ 内部名 `TOFU`（`TofuRecordElement`），tag 段为 `481xx`。

以下结论综合了真机 `nt_msg.db` 全表扫描与 Android QQ 9.5.0 `TofuRecordElement` / `AIOTofuContentComponent` / `oidb_0xe9b` 静态交叉核验。遇到未覆盖到的 `dynamicType` / `beancurstyle` 取值时，渲染端应保留兜底展示。

---

## 一、字段

| tag | WeQ 字段名 | QQ 原生字段 | 类型 | 含义 |
| --- | --- | --- | --- | --- |
| 48172 | `dynamicType` | `busiid` | uint32 | 业务类型枚举，见下 |
| 48173 | `dynamicId` | `busiuuid` | string | 业务唯一 ID；`busiid=11` 下形如 `<peerUin>_<selfUin>` |
| 48174 | `dynamicFlag48174` | `beancurstyle` | uint32 | 卡片展示模板号，见下 |
| 48175 | `dynamicDesc` | `descriptionContent` | message | 主描述块（`48178` 标题文案、`48179` 十六进制色值） |
| 48176 | `dynamicContents`（兼容单块 `dynamicDesc2`） | `contentlist` | **repeated** message | 正文内容段列表（结构同 `48175`，支持多段带色富文本/双行正文） |
| 48180 | `dynamicCoverUrl` | `background` | string | 封面图 / 背景图 URL |
| 48181 | `dynamicZoneLogoUrl` | `icon` | string | 业务图标 URL（并非固定为 QQ 空间 logo） |
| 48182 | `dynamicPublisherUin` | `uinlist` | **repeated uint64** | 相关方 QQ 号列表，见下「48182 并非恒为发布者」 |
| 48183 | `dynamicMeta` | `busiExtra` | string | 扩展载荷，三种形态见下 |
| 48188 | `dynamicPublisherUid` | — | string（仅老客户端） | 相关方 uid，语义与 `48182` 一致 |
| 48189 | `dynamicTags` | `actionButtons` | repeated message | 快捷互动按钮列表，见下 |

### 48182（`uinlist`）并非恒为「发布者」

`48182` 在 QQ 原生定义为 `repeated uint64`（`ArrayList<Long>`），语义随 `busiid` / `beancurstyle` 变化：

- **单人发布者场景**（如 `busiid = 1/2/6/16/17`）：数组长度为 1，为对方 QQ 号。
- **双人场景**（如 `busiid = 22` 密友绑定、`15` 节日/纪念日提醒）：数组包含双方 QQ 号（例如 `[对方, 自己]`），官方 `tofu/view/h` 会与当前登录账号比对以区分双人头像。
- **以会话对方为锚点的模板**（如 `busiid = 11` / `beancurstyle = 6` 新好友迷你资料卡）：实测 `48182` 里恒为 `[自己]`（老样本的 `48188` 也是自己的 `uid`），而 `48183` 里装的是**对方**的迷你资料卡。官方 `tofu/view/d` 不读 `48182`，直接以消息外层 `MsgRecord.peerUid` / `peerUin` 作为卡片展示身份（无会话上下文时可由 `48173` `<peerUin>_<selfUin>` 反推对方，绝不把本人当主体）。

### 48174（`beancurstyle`）展示模板号

官方客户端按 `beancurstyle` 分派不同视图模板：

| `beancurstyle` | 常见 `busiid` | 对应卡片形态 | 主体身份来源 |
| --- | --- | --- | --- |
| 1 | 2 | 单图说说/动态大卡 | `uinlist[0]` |
| 2 | 1, 2 | 文字动态 / 个性签名 | `uinlist[0]` |
| 3 | 6, 15, 22 | 生日 / 纪念日 / 密友双头像卡 | `uinlist`（双人按 `selfUin` 区分） |
| 6 | 11 | 新好友迷你资料卡（MiniCard） | 会话对方（`peerUid/peerUin`） |
| 7 | 17 | 装扮变更卡 | `uinlist[0]` |
| 8 | — | 超级 QQ 秀装扮卡 | 会话对方 |
| 9 | 18 | 在线状态 / 互动卡 | 会话对方（`peerUin`） |

### `dynamicType`（`busiid`）枚举

| 值 | 对应场景 | 样本 `48175.mainDesc` |
| --- | --- | --- |
| 1 | 好友更新个性签名 | `更新了个签` |
| 2 | 好友发布说说/动态 | `发布了动态` |
| 6 | 好友生日礼物提醒 | `好友生日·MM月DD日` |
| 11 | 新好友迷你资料卡（MiniCard） | （空，正文在 base64 编码的 `48183` `oidb_0xe9b$RspBody` 里） |
| 13 | 匿名提问被回答 | `回答了匿名提问` |
| 15 | 节日/纪念日提醒 | `提醒` |
| 16 | 点赞类互动提醒 | `""` |
| 17 | 好友更换装扮（气泡/字体/头像动作/来电等） | `更换了个性气泡` / `更换了个性字体` 等 |
| 18 | 互动/在线状态提醒 | `""` |
| 22 | 密友绑定提醒 | `密友绑定提醒·点击绑定` |

## 二、描述块（`48175` / `48176`）

两者均对应 `TofuContent`：

| tag | 字段名 | 类型 | 含义 |
| --- | --- | --- | --- |
| 48178 | `mainDesc` | string | 文案正文 |
| 48179 | `subDesc` | string | **十六进制颜色**（如 `#878B99`、`#1A1C1E`），不是副标题文字；纯文本复制、导出和摘要不得把它拼进正文 |

`48176`（`contentlist`）为 `repeated`，多段时按顺序拼接正文。

## 三、快捷互动按钮（`48189`，repeated）

对应 `TofuActionButton`：

| tag | 字段名 | 类型 | 含义 |
| --- | --- | --- | --- |
| 48191 | `flag48191` | bool | 高亮/推荐标记 |
| 48192 | `tagId` | uint32 | 按钮 ID |
| 48193 | `tagContent` | string | 按钮文案（如「生日快乐」「贴贴」「真好看」「想要同款」） |

## 四、`dynamicMeta`（`48183` / `busiExtra`）的三种形态

1. **空字符串**——个签与轻量提醒类（`1`/`16`/`18` 等）。
2. **JSON 对象**——常见字段：
   - `jumpUrl` / `jump_h5`：可直接打开的 https 链接（如生日礼物、密友绑定、装扮详情）。
   - `jump_schema`：`mqqapi://qzoneschema/?schema=<base64>`，解码后为 `mqzone://arouse/detail?appid=...&uin=...&cellid=...`，已验证 `appid=311` 可直接跳转应用内说说详情。
3. **base64 编码的 `oidb_0xe9b$RspBody`**——见于 `dynamicType = 11`（`beancurstyle = 6` 新好友迷你资料卡）：
   - `field 2`（`msg_basic_profile`）：`1=age`、`2=gender`（1=男 2=女 0/255=未知）、`3=place`（学校/地区）、`4=addfrd_src`（加好友来源）、`5=comm_frd_num`。
   - `field 3`（`rpt_msg_label`）：repeated `{ 1=bytes_name }`（如共同好友数、常驻地、星座、兴趣标签）。
   - `field 4`（`msg_qzone_info`）：`1=space_name`、`2=update_content`、`3=str_newly_img_url`（repeated 空间近照 URL）。
   - `field 5`（`rpt_msg_selected_pic`）：精选照片 URL（`1..4` 分别为 small/medium/big/ori）。
   - `field 6`（`rpt_bytes_longnick`）：repeated QQ `RichStatus` TLV 字节流（`0x02`/`0x04`/`0x03` 为可读签名文案，`0x90`/`0x91`/`0x92` 等为元数据）。
   - `field 7`（`rpt_msg_quests`）：匿名问答列表（`1=str_id` 内部 ID 不应展示、`2=str_quest`、`4=uint64_time`、`5=str_ans`）。
   - `field 8`（`msg_circle_info`）：`1=rpt_msg_imgs`、`2=ext`（内部开关 JSON 如 `{"qzone_first":true}`，不应展示）。

## 五、观测到但未建模的字段

以下 tag 在较老客户端样本里出现，无额外展示价值，故意不建模：

- `45003`、`48171`：恒等于外层 `elementType`（26）。
- `48184`、`48185`、`48186`：bool，实测恒为 `false`。

---

[← 返回消息段索引](../index.md#消息段element索引)
