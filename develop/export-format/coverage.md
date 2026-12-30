# 源码覆盖矩阵

状态：生产接入与字段覆盖对照。七个领域已接入 `weq-export/1.0` 正式归档（JSON / JSONL / JSONL.GZ）
与查看器，但统一封装通过不等于全部来源字段均已完成残余提取；外部返回的完整字段集仍需结合
来源夹具与真机抽查持续核验，不能从 TypeScript 接口反推来源没有其他字段。

| 内容 | 当前源码入口（仓库相对路径） | 已有实现（含正式归档接入） | 尚需补齐的字段/残余覆盖 | 来源本身未提供/未核实 |
| --- | --- | --- | --- | --- |
| 普通消息 | packages/service/src/account/export/{types,message_source,json_meta_exporter,archive_message,archive_native}.ts；packages/db/src/msg/export_source.ts | 正式归档读写、动态 SQL 全列枚举（`pragma_table_info`）、codec 前原生 wire 提取、已消费映射与未知残余 | 跨版本/非常见元素的持续字段对账 | 已丢数据库行、服务端已失效历史不可凭空恢复 |
| 消息原生属性 | packages/db/src/msg/{types,c2c,group,export_source}.ts；packages/codec/src/domain/msg/row_to_message.ts；packages/service/src/account/export/archive_native.ts | `readMessageSourceRows` 枚举全列，`extractNativeProto` 保留未知 tag、错误 wire 与未消费尾字节 | 其他平台/QQ 版本新增列持续核验 | 不假定固定列集 |
| 合并转发/漫游 | packages/service/src/account/export/{message_source,task_manager,forward_expand,archive_message}.ts；account/forward.ts | 本地 40900、在线转发、展开节点、漫游与正式 `forward` 节点输出 | 嵌套转发节点全量原生残余与多源版本精细关联 | 过期/不可访问卡片正文不保证取得 |
| 数据线/服务号/公众号 | packages/service/src/account/export/{message_source,archive_message}.ts | 专用迭代来源与正式归档输出 | 各专用来源行属性与残余完整核验 | 不套普通私聊 SQL 或宣称全历史 |
| 频道私聊 | packages/db/src/guild/types.ts；packages/service/src/account/export/{guild_source,archive_message}.ts | nodeId、tinyId、guildId、消息、装扮与正式归档输出 | 频道全列和资料缓存残余核验 | 频道群聊不在当前读取范围 |
| 空间说说/互动 | packages/service/src/account/web/{index,qzone,qzone_interaction,qzone_detail}.ts；account/export/{qzone_export,qzone_history,archive_domain}.ts | `writeQzoneArchive` 输出 JSON/JSONL/JSONL.GZ 及正式增量更新；`account/web/index.ts` 与 `routers/qzone.ts` 已接日志/留言板/分享/访客在线读取 | 解析前原始字段清单、按对象拆分页残余、日志/留言板/分享/访客正式归档导出 | 缺失评论不能以计数补造 |
| 空间相册 | packages/service/src/account/web/qzone_album.ts；account/export/{qzone_albums,qzone_media_store,archive_domain}.ts | `DomainArchive` 输出 `albums/index.{json,jsonl,jsonl.gz}` 分卷、父子 schema 与内容 hash 复用 | 相册/照片解析前全字段与多变体残余 | 视频可能只有封面，Live Photo 分类不靠 URL 猜 |
| 收藏本地 | packages/db/src/collection/{collection,assemble}.ts | Author/PicInfo/FileInfo 与八类 summary、详情缓存表读取 | 绕过拍平行直接提取全列、非 schema 字段与未消费尾部 | 本地只有摘要不证明全文可得 |
| 收藏网络与详情缓存 | packages/service/src/account/{collection_detail_store,collection_history,collection_media}.ts；account/export/{collection_export,archive_domain}.ts | `writeCollectionArchive` 输出 JSON/JSONL/JSONL.GZ 及正式增量更新、原件/预览回执 | 按 CID 切分原始响应、已知字段去重与残余分离 | 未解析二进制详情中的附件尚不能证明枚举完整 |
| 邮箱 | packages/service/src/account/mail/{types,wire,client,export,attachments}.ts；account/export/archive_domain.ts | `DomainArchive` 输出 `index.{json,jsonl,jsonl.gz}`、保留原始 HTML 与附件回执，并另存 `body.html` 视图 | `wire.ts` 转换前残余、CID 内联资源映射、目录/状态完整属性 | 原始完整头、MIME/EML 未核实，不能承诺已有 |
| 联系人/群/成员 | packages/service/src/account/export/{contacts_export,archive_domain}.ts | `writeDirectoryArchive` 输出 JSON/JSONL/JSONL.GZ 与正式增量更新，并附带底层原始资料 `native` | 未读数据库列与 BLOB 残余逐列对账、禁止格式化字段逆映射 | 目录不证明在线在群，未缓存资料不猜 |
| 本地生成对话 | packages/service/src/account/{generated_content,generated_search}.ts；account/export/{generated_export,generated_resources,archive_domain}.ts | `writeGeneratedArchive` 输出 JSON/JSONL/JSONL.GZ 与正式增量更新，保留 `local-generated`、steps/actions/toolsUsed 及资源回执 | 模型/用量等持久参数标准化与未知步骤残余拆分 | 未持久流式消息、未保存模型过程不可重建 |
| 群文件/群相册 | apps/desktop/src/main/ipc/routers；packages/service/src/account/export/{task_manager,archive_directory}.ts | 目录/相册下载、`writeResourceDirectoryArchive` 输出 JSON/JSONL/JSONL.GZ 正式清单与失败回执 | 冻结原目录全字段与资源来源观察残余 | 过期/无权限原件不保证取得 |
| 表情与装扮 | packages/service/src/account/export/{emoji_export,sysface_export,dress_export,archive_directory}.ts；account/favorite_emoji_export.ts | 本地/商城/收藏资源与分类导出，资源清单接入 `resource-directory` | 目录全属性、多变体与 unknown 字段残余 | 商城目录不是已拥有/已下载清单 |
| 报告/机器人与生成附件 | packages/service/src/account/export/{generated_resources,archive_directory}.ts；apps/desktop/src/shared/analytics_export.ts；packages/service/src/account/agentlab_export.ts | 现成文件、导出元数据、附件句柄与 `resource-directory` 映射 | 全部附属元数据的统一回执覆盖 | 不新增生成器/部署恢复，不把截图当原统计数据 |
| 正式增量/查看器 | packages/service/src/account/export/{archive,archive_stream,archive_update,archive_bundle_update,archive_compression,archive_lock,archive_viewer,viewer,message_journal,baseline,task_manager}.ts；apps/desktop/src/main/export_viewer.ts | 正式 JSON/JSONL/JSONL.GZ 读写、原位原子更新、批次提交链、独占锁、分块压缩、查看器流式读取与旧 `MessageJournal` 兼容 | 真实断电/掉盘/盘满压测与旧格式批量迁入工具 | 跨平台文件系统极端故障尚待实测 |
| 历史 PCQQ/移动端/云端 | ChatsArchiveTools/scripts/pcqq_msg0_decode.py 及已有历史规范化来源 | 规范 schema 与合成夹具已覆盖历史字段、身份与资源绑定 | legacy 属性、identity/provenance/旧引用的生产迁移提取器 | 已知字段不全等于已知语义；read 等仍 partial/opaque |
| 历史空间日志/留言/分享/收藏/访问 | packages/service/src/account/web/index.ts；apps/desktop/src/main/ipc/routers/qzone.ts；已有历史规范化来源 | 日志、留言板、分享（含独立 JSON 导出）与访客已有在线读取器；`qzone.schema.json` 支持全部历史实体 | 历史迁移与日志/留言/分享/访客接入正式 `weq-export/1.0` 归档导出 | 空间收藏（`favorite`）尚无在线采集实现 |
| 历史资源及多归档 | 旧 TAR/CAS/资源关系和变体引用 | `archive-set.schema.json` 与资源 bindings/derivation 契约已就绪 | bindings/derivation/来源 locator 生产提取与 archive set 读取器 | 未实际提取、转码或迁移；合成 codec 字段不证明真实解码 |

## 全量覆盖的后续验收方法

1. 在来源提取层枚举所选记录的全部 SQL 列、protobuf 片段、JSON 叶字段及缓存附件变体，
   保留类型、出现次数和未消费区间的清单。不能只枚举“当前接口声明了哪些属性”。
2. 每个来源片段对账到规范化字段或残余；已知值有可核对的转换规则，未知片段字节相同。
   相同字段不得在两处重复保存；不同源值分版本。声明无信息的包装须给出具体规则。
3. 以含未知tag、重复tag、错误wire、损坏尾部、旧列和新列的合成来源做反例；黄金预期
   不复制当前渲染器输出，避免提取器与测试共享同一个“来源只有这些字段”的假设。
4. 确认精确范围不夹带未选对象；按字段、正文、附件分别结算。来源核验未完成时写
   unknown/partial，不将 schema 校验通过写成业务数据已经完整。
