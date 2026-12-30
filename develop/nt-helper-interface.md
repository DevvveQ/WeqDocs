# nt_helper.node 接口文档

> `nt_helper.node` 是一个用 Rust（napi-rs）编译的原生 N-API 模块，已经把「QQ 进程检测、数据库解密 / 直查 / 导出、ptlogin2 cookie、只读内存取会话物料、原生 SSO 发包、商城表情 / 字体 / 装扮资源」这些重活全部封装好了。Node 侧（主进程、`@weq/db`、`@weqbot/protocol`、各种 worker）**直接加载调用即可**，不要重新实现里面的任何一个能力。
>
> 下面每个接口往下翻——如果在写代码时发现某件事「看起来很底层」，大概率这里已经提供了现成函数。先搜文档，再决定要不要动手。

---

## 1. 模块总览

- **加载方式**：纯 Node 原生模块（N-API），`require()` / `createRequire()` 直接加载，无需 rebuild、无需 Electron 主线程。
- **文件名来源**：Cargo `[lib] name = "nt_helper"`，`crate-type = ["cdylib"]`，产物以 `nt_helper.node` 落在 `native/<platform>/<arch>/` 下。
- **命名约定**：导出函数一律为 **camelCase**（NAPI 自动由 Rust 的 snake_case 转换），下文的接口名均为直接可用的 JS 名称。返回的对象字段同理（`page_hmac_algorithm` → `pageHmacAlgorithm`）。
- **异步**：`async` 原生函数在 Node 侧返回 **Promise**；内部用 `spawn_blocking` 把耗时工作丢到阻塞线程池，不阻塞 JS 事件循环。
- **跨平台**：同一套 JS 接口，Windows / Linux / macOS 全部可用；个别接口输入与行为按平台有差异，下面逐个标注。

### 1.1 加载与初始化（必须先做）

```ts
import { createRequire } from 'node:module';
const requireFn = createRequire(__filename);
const nt = requireFn('native/linux/x64/nt_helper.node');
```

> 仓库里**不带** `native/**/nt_helper.node`（历史太大，已拆到
> [nt_helper_release](https://github.com/DevvveQ/nt_helper_release) 分发）。
> 新克隆运行 `pnpm dev` 自动准备锚定的发布版；独立维护时用 `pnpm native:fetch`，默认也取固定 tag，不是 latest。
> 装扮索引另由应用按需获取，本地 native 源码模式仍使用自己的配套资源。细节见
> [原生二进制与装扮资源的分发](native-artifacts.md)。

所有功能函数在真正干活前都会内部调用 `logger::init_logger()` 与**环境校验**（有效期检查）。务必按下面的顺序初始化：

1. **先 `setLogPath`**（可选但建议）：配置日志路径，否则日志落到默认位置。
2. **再 `getInitStatus()`**：返回初始化状态；
   - `0` = 可用，继续；
   - 非 `0` = 环境校验失败（构建过期 / 损坏 / 源码改动被检测到），此时多数接口会**直接抛错**（`"Environment validation failed"`）或返回一个默认的“失败”值，详见 §2.
3. `getInitStatus()` 可以且**应该**在每次加载 `require` 之后调用一次，作为对「模块是否可用」的硬性检查（如 `attach_worker.ts` 的做法）。

> **dev 构建无时间戳 → 跳过校验**：本地 `cargo/npm build` 出的 `.node` 不带 `BUILD_TIMESTAMP`，`getInitStatus()` 直接返回 `0`，没有任何有效期 / LICENSE 限制；带时间戳的 CI release 构建才会走有效期检查。有效期长度只由 nt_helper 的 Rust 定义一处，查询用 `getBuildInfo()`（返回 `buildTime` / `expireTime` / `validitySecs` / `isDev`）。

---

## 2. 环境与工具函数

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `getInitStatus()` | — | `number` | 全局初始化状态：`0`=可用，`-1`=过期，`-200`=损坏，`-201`=被篡改，`99`=未知。 |
| `getBuildInfo()` | — | `BuildInfo` | 构建时间 / 有效期窗口：`{ buildTime: number \| null; expireTime: number \| null; validitySecs: number; isDev: boolean; authorizationInterface: number; hostAuthorization: string; dressKeyIds: string[] }`（Unix 秒）。`expireTime = buildTime + validitySecs`。有效期长度只在 native 侧定义一处。**不经过初始化校验**，过期后仍可查询（用于驱动更新提示）。`authorizationInterface` 是[权限助手接口版本](long-term-authorization.md)，`hostAuthorization` 反映当前进程宿主授权状态，`dressKeyIds` 列出内置 NTDR v2 密钥标识。 |
| `beginHostAuth(publicKey)` / `authenticateHost(nonce, signature)` / `getHostCapabilities()` | 公钥 / 挑战与签名 / — | `Buffer \| null` / `boolean` / `HostCapabilities` | 宿主身份认证与能力查询；固定签名宿主（桌面、Web 与 WeqBot SEA 宿主）启动后借此向 native 证明来源并声明可调用的能力范围。 |
| `getNetworkCost()` | — | `NetworkCost` | 查询本机当前网络计费／受限状态（`constrained` / `metered` / `unknown` 等），供省流量策略消费。 |
| `setLogPath(path)` | `path: string` | `void` | 配置日志输出路径；内部 `logger::set_log_path`。**同步**，不返回 Promise。 |
| `setDebugLog(enabled)` / `isDebugLogEnabled()` | `boolean` | `void` / `boolean` | 运行时可切底层调试日志（`trace` 级），不用重启、不用改环境变量。报文与认证数据只记状态和长度，不写原始字节。默认关闭。 |
| `resolveAppidFromMajor(majorPath)` | `majorPath: string` | `AppidInfo` | 从 QQ NT 的 `resources/app/major.node` 直接扫描出 `appid` / `qua` / `version` / `build`，所见即所得，无静态版本表。**同步**。 |
| `resolveQqRuntimeModules(pid)` | `pid: number` | `QqRuntimeModules \| null` | 从运行中的 QQ 进程解析出 `wrapper.node` / `major.node` 等运行时模块路径。`null` = 模块没找到或不适用。给了 `pid` 就不用猜安装路径。 |
| `convertFont(inputPath, outputPath, options?)` | 俩字符串路径 + 可选 `ConvertFontOptions` | `string` | FTF → 标准 TTF 转换（**同步**版）；本来就是 TTF 则直接拷贝。耗时场景用 `convertFontAsync`（语义、返回值相同，丢到阻塞线程池）。默认还会把 `brsh`/`cglf` 编译成彩色字体（`COLR` v1 + `CPAL` v0）、把 `eimg` 炫彩帧导到 `<输出名>_assets/`（`frame_<槽位>.png`）、并用本机 `ots-sanitize` 预检产物。返回说明消息，如 `converted FTF to TTF; exported 109 eimg frame(s) (350x141) to …; OTS ok`。 |
| `getFontPipelineVersion()` | — | `number` | native 侧字体转换链的版本号（`font::FONT_PIPELINE_VERSION`）：改 `src/font/**` 的产物字节就 +1。宿主把产出 `fonts/<id>.ttf` 时的这个号写进 sidecar，读缓存时对不上就地重解，native 修复字体表处理后无需宿主手工 bump 版本号。 |
| `getMarketFaceKey(packetId)` | `packetId: string` | `Promise<MarketFaceKey \| null>` | 恢复商城表情包 QQTEA 密钥（自包含：抓 android.json 提示 → xydata 快路径 → 采样爆破）。返回 `null` 表示拿不到。 |
| `queryDressResourceUrl(dtype, itemId, name, identity?)` | 三个字符串 + 可选身份 | `DressResourceUrl \| null` | 纯本地查装扮资源下载 URL（font/bubble/widget × 部件名），不联网、不依赖协议。`null` = 本地索引缺失、密钥不匹配或未命中；索引下载与在线协议补全由共享服务层编排。 |
| `getDressResourceKeyId()` / `getDressResourceKeyIds()` | — | `string` / `string[]` | 查询当前 native 活跃／全部内置装扮密钥标识（NTDR v2）。 |
| `validateDressResourceIndexes(dir, identity?)` / `reloadDressResourceIndexes(dir, identity?)` / `clearDressResourceIndexes()` | 目录路径 + 可选身份 | `Promise<unknown>` / `Promise<unknown>` / `void` | 异步校验、原子热重载与清空内存中的装扮索引缓存（失败保留旧缓存）。 |

装扮业务复用 `@weq/service` 的 `DressSharedCache` 与索引管理器，不应在各调用方重复实现下载。
native 的上述同步函数自身不会自动取索引；共享服务按固定清单下载、校验和迁移旧索引，在线 QQ 协议不等待后台下载。
发布版和本地源码构建的资源来源区别见[分发说明](native-artifacts.md#装扮索引按需获取)。

**携带数据的封箱类型**

- `AppidInfo = { appid: string; qua?: string; version?: string; build?: string }`
- `BuildInfo = { buildTime?: number; expireTime?: number; validitySecs: number; isDev: boolean; authorizationInterface: number; hostAuthorization: string; dressKeyIds: string[] }`
- `MarketFaceKey = { timestamp: number; key: string; source: 'xydata' | 'brute-force' }`
- `DressResourceUrl = { url: string; size: number }`
- `ConvertFontOptions = { color?: boolean; colorChars?: string; assetsDir?: string; checkOts?: boolean }`（缺省即全开；`assetsDir: ''` 关图包，`color: false` 关彩色，`checkOts: false` 关校验）。早于该开关的 nt_helper 会忽略第三个参数（只做转换），调用方不必探测版本。

---

## 3. QQ 进程 / 登录状态检测

这些是**纯只读探测**，不注入、不改库。注意：大部分 probe 函数失败时**不抛错**，而是返回带 `success` / `msg` 字段的“失败”对象（不满足某先决条件时会返回与真实失败相同形状的默认值），调用方按字段判断即可。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `probePtLoginPort(pid)` | `pid: number` | `PtLoginPortProbeResult` | 探测 pt_login 端口（奇数 HTTPS / 偶数 HTTP，优先 HTTPS）。 |
| `probeDbLock(dbPath)` | `dbPath: string` | `DbLockProbeResult` | 反查哪些进程占用了数据库文件（`success`+`locked`+`holders`）。Windows 用 Restart Manager，Unix 用 fcntl 写锁探测。只读。 |
| `isQqLoggedIn(dbPath)` | 该账号 `nt_msg.db` 的绝对路径 | `boolean` | 某账号是否登录中。**三端同一套机制**：只看这个库有没有被 QQ 独占持有（Windows 打开句柄 / Unix POSIX advisory 写锁），命名互斥体、端口探测那套已删。数据目录由调用方解析，native 不猜。 |

**返回类型**

- `PtLoginPortProbeResult = { success: boolean; msg: string; port: number }`
- `DbLockProbeResult = { success: boolean; msg: string; locked: boolean; holders: DbLockHolder[] }`
- `DbLockHolder = { pid: number; name: string }`

桌面常规轮询在 macOS 使用 `@weq/platform` 的有界异步 `pgrep` + `lsof` 探测，仍要求
QQ 进程实际持有该账号的 `nt_msg.db`，不以进程存在或端口信息代替账号归属。
同账号并发调用合并，不同账号独立探测，最多保留 8 个未退出的探测任务。
探测超时、启动失败和异常退出通过拒绝 Promise 表示“未能确认”，不返回离线结果；
正常查无持有者才返回 `null`。账号监控遇到单次空结果会在下一轮复核，连续两次未发现
才清理在线凭据；已确认在线后遇到探测错误，最多保留 30 秒状态并暂停本轮采集，
持续不可用则转离线，防止永久复用旧凭据。失败记录 `online-probe-failed`，下线记录
`reason`（`no-db-holder` 或 `probe-unavailable`），便于区分真正未发现与探测故障。

QQ 运行态未读计数另有三个可选导出：`getQqUnreadCapability()`、
`readQqUnreadCounts({ pid, databasePath, targets?, timeoutMs? })`、`clearQqUnreadCache(pid?)`。
当前提供五组平台布局：macOS arm64（QQNT `7.0.3-54395`）、macOS x64（`7.0.1-52892`）、
Linux x64 / arm64（`3.2.35-54395`）与 Windows x64（QQ `9.9.37-54395`），
实际加载模块、进程代和账号持库关系由 native 核验；缺失目标不等于零，快照没有 QQ 有效阅读位置。
WeQ 仅显式诊断调用内存路径，不接管数据库小表角标；来源和验证范围见[未读计数来源](unread-count-sources.md)。

### 3.1 纯协议登录（装号 / 取密钥）

登录已与 QQ 进程解耦：**不读内存、不注入、不提权**，直接把 `login.db` 里缓存的 a1（扫码路径不需要）
和设备 guid 传给 native，由 native 直连登录服务器（`wtlogin`）换 a2/d2/d2key。有 a1 → 快登
（服务端判异常设备时转手机点确认）；无 a1 → 扫码。快登失败由调用方回退到扫码。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `quickLogin(options, onEvent?)` | `QuickLoginOptions` + 进度回调 | `Promise<QuickLoginResult>` | 用缓存 a1 换票据；`keyMeta` 给了就顺带发 `0xcde_2` 取 `dbKey`。 |
| `qrLogin(options, onEvent?)` | 同上（`a1` 可留空） | `Promise<QuickLoginResult>` | 出二维码等扫码/确认，再走经典 `wtlogin.login` 换票据；同样顺带 dbkey / pskey。 |

**`QuickLoginOptions`**：`uin` / `a1` / `guid` / `appId` / `subAppId` / `os` / `platform` /
`deviceName` / `kernelVersion`（`appId` 是 EasyLogin 常量、`subAppId` 必须扫描 `major.node`），
另可选 `appName` / `qua` / `clientVersion` / `wrapperPath`（签名用）/ `uid` /
`keyMeta`（`nt_msg.db` 头 `0x2f..0xaf` 的 128 字节）/ `pskeyDomains`。

**`QuickLoginResult`**：`a2` / `d2` / `d2Key` / `uin`，外加 `dbKey?`（`0xcde_2` 结果）与
`pskey?: Record<string, string>`（`0x102a_0` 结果，域 → p_skey；未请求或没拿到时缺省）。
`pskeyDomains` 走的是**同一条登录连接**、属尽力而为：取不到只记日志，不会让登录失败。
**一个域名一轮请求**（服务端一轮只回一个域，真机抓包里客户端也每轮只带一个域），所以两个域就是两轮
`0x102a_0`。WeQ 侧默认要 `vip.qq.com`（首页装扮 `zb.vip.qq.com` 用）与 `qzone.qq.com`
（QQ 空间 Web CGI / 空间窗口用），另取 `pd.qq.com`（QQ 频道）。

`onEvent(err, event)` 推送进度：`state`（阶段文案）、`unusual-device`（异常设备需确认，
带 `unusualDeviceCheckSig` / `unusualDeviceQrSig` / `uinToken`）、`qr-code`
（`qrUrl` / `qrImage`）、`qr-state`（`state` / `stateCode` / `uin`）。

### 3.2 ptlogin2 凭据与邮箱会话

凭据获取的 **HTTP 流程只有 native 这一份实现**，TS 侧负责按作用域缓存并调用，
不要自己发 xlogin / jump 请求或解析 JSONP。

`skey` 与域无关。在线模式在 SSO 会话就绪后通过 OIDB `0x102a_1` 获取 ClientKey，
执行一次 Web 跳转并缓存全局 `skey`。该跳转落在 QZone，只缓存 QZone 专属 CookieJar。
跳转过程中拿到的 `p_skey` 不作为业务凭据返回。

各域 `p_skey` 按需单独获取：在线和完整模式默认通过 OIDB `0x102a_0`，显式声明为
pt_login 来源的域（当前为 `ti.qq.com`、`yundong.qq.com`）直接走 pt_login，不会先发 OIDB；其他域的
OIDB 失败不会回退到 pt_login。邮箱登录仍使用 QQ 客户端专用 delegateCode 换取 `sid`，
`mail.qq.com` 提醒票据也只通过 OIDB 获取，不回退到 pt_login。

只读 / 本地档位可在「QQ 能力档位」中显式开启默认关闭的本地 pt_login 选项。只有在
低于在线档位且开关已开启时，才探测端口并直接请求 skey 或目标域 p_skey。客户端
跳转与 OIDB p_skey 获取不会互相回退。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `ptFetchOidbPskey(pid, domain)` | `pid` / 域 | `Promise<PtFetchPskeyResult>` | 只发 OIDB `0x102a_0`，不做 pt_login 回退。 |
| `ptFetchWebSkey(uin, clientKey, keyIndex)` | 账号与 OIDB ClientKey | `Promise<PtFetchWebSkeyResult>` | 执行一次 QZone Web 跳转，返回全局 skey 与 QZone CookieJar，不返回跳转中的 p_skey。票据在 `/jump` 与 `check_sig` 下发后即生效，落地页 503 或网络失败不影响结果；跳转未下发完整票据时报 clientKey 失效或被拒。 |
| `ptFetchClientKey(pid, uin)` | `pid` / `uin` | `Promise<PtClientKeyResult>` | 只发 OIDB `0x102a_1`。 |
| `ptFetchJumpUrl(pid, uin, landingUrl)` | `pid` / `uin` / https 落地页 | `Promise<PtJumpUrlResult>` | 生成一次性免登录跳转地址；`clientKey` 只应在本次点击使用。 |
| `ptFetchMailDelegateCode(pid, uin)` | `pid` / `uin` | `Promise<PtMailDelegateCodeResult>` | 通过客户端获取邮箱登录 `delegateCode`，后续由 TS 共享传输层完成 `auth_type=7` 换取 `sid`，并独立经 OIDB 获取 `mail.qq.com` 提醒票据 `panelPskey`（旧版内置 HTTP 的 `ptFetchMailSession` 已移除）。 |

**返回类型**

- `PtFetchPskeyResult = { success; msg; skey; pskey; cookie }`。pt_login 返回域专属 CookieJar；OIDB 返回的 `skey` 与 `cookie` 为空。
- `PtFetchWebSkeyResult = { success; msg; skey; cookie }`
- `PtClientKeyResult = { success; msg; clientKey; keyIndex; ttlSeconds }`
- `PtJumpUrlResult = { success; msg; url; clientKey; keyIndex }`
- `PtMailDelegateCodeResult = { success; msg; delegateCode; errorKind? }`

`ptFetchWebSkey.cookie` 只属于 QZone；`ptFetchPskey.cookie` 只属于所请求的域，
不得跨域复用。`panelPskey` 是邮箱面板提醒专用票据，独立使用 `mail.qq.com` p_skey。
`ptFetchPskey(port, uin, domain)` 支持 `qun.qq.com` / `qzone.qq.com` / `pd.qq.com` /
`vip.qq.com` / `ti.qq.com` / `yundong.qq.com`。`ptFetchSkey(port, uin)` / `ptFetchPskey(port, uin, domain)`
用于低档位显式启用的 pt_login 路径，以及在线模式下声明为 pt_login 来源的域。

---

## 4. 数据库密钥获取与校验

获取 QQ NT 加密库的解密密钥，三条路线都在这里，**优先复用，别自己重写内存扫描**。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `scanKeyFromDatabase(dbPath, pid)` | `dbPath: string`, `pid: number` | `Promise<KeyScanResult>` | **零注入**内存扫描拿 raw master key，用 `dbPath` 过滤候选。扫描逻辑移植自 x_key_scanner（含强力模式：锚点/簇扫描失败时回退扫整个内存），候选并行校验。 |
| `scanKeyFromDatabaseWithProgress(dbPath, pid, onProgress?)` | 同上 + 进度回调 | `Promise<KeyScanResult>` | 同上，额外通过 `onProgress(err, progress)` 持续回报两阶段进度。**可选能力**（老产物没有，调用方需回退到 `scanKeyFromDatabase`）。 |
| `testDatabaseKey(dbPath, key)` | `dbPath`, `key` | `Promise<KeyTestResult>` | 试 `key` 是否能解开库，**穷举 page-HMAC × KDF-HMAC 全部 12 种组合**，返回能解开的那组算法。用于不知道 `algo` 时先探测一次。 |
| `decryptLoginDb(loginDbPath, algo)` | 路径 + `CipherAlgo` | `LoginAccount[]`（同步） | 走 offset VFS 解密 `login.db` 拿缓存登录账号，不落临时明文文件。`algo` 可先用 `testDatabaseKey` 探测。 |
| `getGuildDbKey(dbPath, uin)` | 路径 + `uin` | `string`（同步） | 计算 QQ 频道（gpro）库的密钥：读库内 16 字节 salt + 特定 md5 公式。算法结论见 [gpro 频道库密钥](principles/gpro-database.md)。 |

两种 `scanKeyFromDatabase*` 接口只读数据库前 **5120 字节**（QQ 包装头 + 首个加密页）
用于候选校验，**不整库分配内存**；短文件或读取错误直接返回失败。所以它可以安全地
在 10 GiB 级的库上用，也不会因为大库把 Electron 进程打死。

**返回类型**

- `KeyScanResult = { success: boolean; key?: string; keyContextHex?: string; error?: string }`
  - `key`：恢复出的 16 字节 raw master key；`keyContextHex`：密钥前后各 256 字节内存窗口的 hex（定位佐证）。
- `KeyScanProgress = { phase: string; percent: number; message: string }`
  - `phase`：`'anchor'`（锚点/簇扫描）或 `'strong'`（回退全内存扫描）；`percent` 是**当前阶段内**的 0–100（阶段切换会从 0 重新开始），`message` 是给用户看的短句。
- `KeyTestResult = { success: boolean; pageHmacAlgorithm?: string; kdfHmacAlgorithm?: string }`
  - 成功时 `pageHmacAlgorithm` ∈ `'none' | 'SHA1' | 'SHA256' | 'SHA512'`，`kdfHmacAlgorithm` ∈ `'SHA1' | 'SHA256' | 'SHA512'`。
- `LoginAccount = { uin: string; uid: string; avatarUrl: string; userName: string; a1Key: string; lastLoginAt: number }`

---

## 5. 加密库直查 / 解密 / 导出（`@weq/db` 的基础）

对 QQ NT 加密库（SQLCipher v4 + 1024 字节 wrapper 头）的读写与导出。全部走自定义 **offset VFS** 透明跳过文件头，**连接默认缓存**：每条连接只在创建时初始化解密，后续借用复用句柄。`better-sqlite3` 在 running code 里零引用，读库统一走这里。

SQLite 的保留页按**文件**设置：QQ 库因 1024 字节头保留 `262144`，标准 SQLite 保留 `262145`。nt_helper 从文件头自动识别布局，同一进程可以同时打开两类库与解密产物，不再需要子进程。

多连接入口的 `timing` 分别返回 `nativeQueueMs`（阻塞线程池等待）、`connectionWaitMs`（读取池等待）、`connectionOpenMs`（开库与解密初始化）和 `executionMs`（准备语句及读取行）。不能把 native Promise 总等待冒称 SQL 执行。`budgetMs` 为 1–50 毫秒，仅在 SQL 开始后计时；请求另有 120 秒期限。严格与宽容连接不混用，但共同计入同库上限；进程只读连接最多 32 条，空闲一分钟后由周期回收器释放。每次原生调用持有一个独占借用，分块扫描内的多步读取保持在该连接内，返回后清理查询钩子和遗留事务。JS 对旧 native 保持单路调度。普通写入独占同库队列。独立连接建索引时可并行处理新到的短读取，其他写入仍需等待。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `executeDatabaseRead(input)`（可选） | `dbPath`、`sql`、`requestId`，可选 `params` / `key` / `algo` / `bulk` / `budgetMs` / `level` / `scan` | `Promise<DatabaseReadResult>` | 同库有界多连接入口；普通、短预算、宽容查询与扫描共用容量，`level` / `scan` 沿用原有语义。返回 `rows`、`salvage` 或 `scan`；SQL 错误在 `error` 中返回，调用方恢复为原来的拒绝语义。 |
| `configureDatabaseReads(concurrency)`（可选） | 1–8 的整数 | `void` | 进程级同库只读上限，默认 4；调低不打断在途读取。 |
| `cancelDatabaseRead(requestId)`（可选） | 本次读取 ID | `boolean` | 仅取消此 ID 对应的请求；完成后 ID 注销，不中断复用连接的下一次查询。 |
| `executeSql(dbPath, sql, params?, layout?)` | 路径 + SQL + 可选参数 + 可选布局 | `Promise<SqlValue[][]>` | 只读查询（offset VFS，无密钥）。注意：这只适用于无需 SQLCipher 密钥的库；带密钥的库首次需要用 `executeSqlWithKey` 领证，之后才能用 `executeSql` 复用。`layout`（`'qq'` / `'standard'`）缺省时按文件头自动识别。 |
| `executeSqlBudgeted(dbPath, sql, params, budgetMs, key?, algo?)` | 路径 + SQL + 参数 + 毫秒预算 + 可选密钥 / 算法 | `Promise<SqlValue[][]>` | 带**时间预算**的查询：长查询到点就中止并报错，用来保护启动期 / UI 线程不被慢查询拖死。 |
| `executeSqlWithKey(dbPath, sql, key, algo, params?, layout?)` | + `key` + `CipherAlgo` + 可选布局 | `Promise<SqlValue[][]>` | 带密钥查询。**密钥只消费一次**：首个调用驱动 PRAGMA cipher 舞步并缓存连接，之后可省略密钥用 `executeSql`。 |
| `tryCreateIndex(dbPath, index, table, column, key?, algo?)`（可选） | 路径、索引名、表名、列名，可传密钥和算法 | `Promise<boolean>` | 宿主先等数据库空闲。独立短连接执行 `CREATE INDEX IF NOT EXISTS`，成功返回 `true`，遇锁直接返回 `false`，其他错误抛出。旧组件缺少此入口时跳过自动补建。 |
| `executeSqlWrite(dbPath, sql, params?)` | 同上（写） | `Promise<number>` | 用 `BEGIN IMMEDIATE` 开启写事务，返回受影响行数。调用方负责选择时机并备份。 |
| `executeSqlWriteWithKey(...)` | + `key` + `algo` | `Promise<number>` | 带密钥的写操作。 |
| `closeDb(dbPath)` | 路径 | `number` | 关闭该路径所有缓存连接，返回关闭数。登出 / 释放文件句柄时调用。 |
| `closeAllDb()` | — | `number` | 关闭全部缓存连接。 |
| `fastDecryptDatabase(dbPath, outPath, key, algo)` | 路径们 + key + algo | `void` | 快速解密为**标准布局**的明文 SQLite（直接落盘），可直接被任何 SQLite 工具打开。 |
| `safeDecryptDatabase(dbPath, outPath, key, algo)` | 同上 | `void` | 安全解密：所有读走 SQLite（offset VFS + `sqlcipher_export`），长导出期间不怕 QQ checkpoint 撕页；无中间文件。产物同样是**标准布局**明文。 |
| `fastDecryptDatabaseAsync` / `safeDecryptDatabaseAsync` | 同上 | `Promise<void>` | 上面两个的**异步版**：丢进阻塞线程池，不占调用方线程。UI 触发的导出优先用它。 |
| `checkpointWal(dbPath, key, algo)` | 路径 + key + algo | `Promise<WalCheckpointResult>` | 把 `-wal` 里的帧并回主库。报告里的 `merged` 是**结论**：为 `false` 时那批改动还没进主文件，不能声称「修复包含了全部消息」。 |
| `checkDatabaseHealth(dbPath, key, algo, onProgress?)` | 路径 + key + algo + 可选进度回调 | `Promise<DatabaseHealthResult>` | 完整 `PRAGMA integrity_check` 体检；页结构与引用、各表记录与索引对应、索引条目数量复核分别回报真实进度，整体失败时仍逐表定位。 |
| `recoverDatabase(options, onProgress?)` | `RecoverOptions`，必须提供已完成的 `sourceScan` | `Promise<RecoverReport>` | 直接消费同一维护锁内的页扫描，执行解密、SQLite recover、重新加密、补 QQ 头与产物自检；不再扫描源库，缺扫描结果直接拒绝。源库只读，是否提交产物由宿主决定。`sourceLayout` / `targetLayout` 默认 `qq`，布局迁移传 `standard` → `qq`，报告回显实际布局。 |
| `recoverDatabaseStreaming(options, onProgress?)` | 同上 | `Promise<RecoverReport>` | 流式重建变体：按需读取密文页执行重建，不先产出完整明文临时副本，大幅降低磁盘峰值占用。 |
| `assessDatabaseQuickRepair(dbPath, key, algo, scan, sourceLayout, references, onProgress?)`（可选） | 同一维护锁内的页扫描、源库布局和可用历史备份路径 | `Promise<QuickRepairAssessment>` | 与快修执行共用页扫描资格判断。核验坏页依据后探测原库卷的克隆能力，满足条件时返回 `budgetBytes`。失败原因包括 `scan-ineligible`（页检查结果超出快修范围）、`page-evidence-missing`（缺少可核验的坏页依据）、`clone-unavailable`（原库卷无法克隆）。`evidence` 可供宿主显示已核验的空闲叶页、备份匹配页和单字节修正候选。 |
| `repairDatabaseQuick(options, onProgress?)` / `probeDatabaseCloneBudget(source, targetDir)` / `cloneDatabaseRepairBackup(source, target)` | 快修参数 / 源库与目标路径 | `Promise<RecoverReport>` / `Promise<CloneBudget>` / `Promise<void>` | 基于同卷 CoW 克隆执行物理页级快速修复，以及克隆空间预算探测与备份克隆。 |
| `beginDatabaseMaintenance(id, targets)` | 会话标识 + 此数据源全部目标的路径、密钥、算法 | `Promise<MaintenanceDatabase[]>` | 专用持锁进程中取得 SQLite 保留锁、WAL 写入及检查点锁；准备时合并 WAL，无法合并的库单独返回未就绪原因。禁止在普通主进程直接创建持续锁。 |
| `protectDatabaseMaintenanceProduct(id, dbPath, product)` | 已持锁源库 + 本轮临时产物 | `void` | 先给产物加保留锁，再允许宿主替换；原文件锁继续保留到账号维护结束。 |
| `endDatabaseMaintenance(id)` | 会话标识 | `boolean` | 统一释放本次账号维护的源库与产物锁。 |
| `setDatabaseMaintenanceWriteBarrier(id, paths, enabled)` | 会话标识 + 目标路径 + 状态 | `void` | 宿主进程快速拦截原生写连接，不等待 SQLite busy 超时；持锁进程实际退出后才撤销。 |
| `databaseRepairStorageVersion()`（可选） | 无 | `number` | 返回 1 表示重建后提前释放明文源库、通过 offset VFS 直接加密带头产物；方法缺失按旧模块预算预检。能力标记与实际加载模块绑定，不以应用版本推断。 |
| `executeSqlSalvage(dbPath, sql, params?, level?)` | 路径 + SQL + 可选参数 + 宽容级别 | `Promise<SalvageQueryOutcome>` | 宽容只读查询（独立的 salvage 连接）。**不因“损坏”抛异常**，而是返回 `ok:false` + 错误码，由调用方决定放弃还是切更小的一段；其它错误照旧抛。级别 ≥ 1 时遇到损坏会换访问路径（`NOT INDEXED`）重试。 |
| `executeSqlSalvageWithKey(dbPath, sql, key, algo, params?, level?)` | 同上 + key + algo | 同上 | 带密钥版本，语义相同。 |
| `executeSqlSalvageScan(dbPath, sql, params, options, level?)` | + `SalvageScanOptions` | `Promise<SalvageScanOutcome>` | 分块容错扫描（L2/L3）：读不出来的块先换访问路径、再二分到 `minSpan`，仍坏就记成“跳过区间”；`ok:false`（超预算 / 未授权 L2 / 表被隔离）时行集被清空，不许把部分数据当完整数据用。 |
| `executeSqlSalvageScanWithKey(...)` | 同上 + key + algo | 同上 | 带密钥版本。 |
| `closeSalvageDb(dbPath)` | 路径 | `number` | **只**释放该库的 salvage 只读连接（严格连接一律不动），并清掉该库的 L3 隔离记录。用户把宽容级别调回严格时用它。 |
| `scanBadPages(dbPath, key, algo, onProgress?)` | 路径 + key + algo + 可选进度回调 | `Promise<BadPageScanResult>` | 逐页复算页 HMAC，产出物理坏页清单（“坏页地图”）。回调包含实际已处理页数、总页数及累计坏页／全零页数。⚠ `usedHmac=false` 时 `badPages` 必为空，这仅表示该库未开页 HMAC（或为明文库，见 `plaintext`），不代表库健康，坏页清单无参考意义。只读密文。 |
| `scanBadPagesFrom(dbPath, key, algo, firstPage, onProgress, onCheckpoint)`（可选） | 路径 + key + algo + 起始页 + 进度与检查点回调 | `Promise<BadPageScanResult>` | 从指定的 1-based 页继续到文件末尾。每批回报连续页区间 `[firstPage, nextPage)` 及新增坏页和全零页。返回整库页数及本次扫描区间的异常页，调用方核对原库身份后合并前缀。 |
| `listQuarantinedTables()` | — | `QuarantinedTable[]` | 当前被 L3（整表放弃）隔离的表。**进程内**状态，条目默认 300 秒自动失效（到点自动再试）。 |
| `clearQuarantinedTables(dbPath?, table?)` | 可选两级过滤 | `number` | 清掉隔离记录让那些表立刻再试。只给 `dbPath` → 清该库；再加 `table` → 只清那一张；都不给 → 全清。 |

数据库维护进度回调遵循 N-API 的 `(error, progress)` 约定。`DatabaseProgress` 包含 `step`、`message` 和可选的 `completed`、`total`、`unit`、`objectName`、`badPages`、`zeroPages`；计数是实际工作量，`total` 缺省表示没有可靠分母。`recoverDatabase` 保留旧的 `phase`／估算 `percent`／`message`，并在 `detail` 中补充同一结构的页扫描、解密、字段解析及产物检查进度。字段计数不是消息条数，当前遇到的最大页号也不是已处理页数。原生线程通常每 200ms 最多回报一次，步骤切换及末次页计数始终回报；不改变最终报告的判断口径。旧组件未提供这些回调或 `detail` 时，应用仅展示阶段与耗时，不从旧估算值补造百分比。

普通重建和流式重建还可在 `Repair` 阶段回报 `rebuiltBytes`，表示主产物当前的逻辑字节数，扣除 QQ 文件头及日志。宿主可用它更新重建进度条。快速修复用 `detail` 回报实际写入页数。

维护编排在 `DatabaseMaintenance` 中按账号与数据源管理，窗口不拥有任务生命周期。持锁、扫描／深度检查、临时重建分别使用独立进程：POSIX 记录锁属于进程，若主进程持锁后又为备份、哈希打开并关闭同一文件的其他 fd，会意外释放锁，因此不能把持续锁迁回普通业务进程。持锁进程准备好后持续接收产物保护与结束命令；父进程退出、stdin 关闭时释放锁。意外退出会结束本次维护，旧报告保留，但旧结果不能继续提交修复。

页签名检查每 4,096 页及扫描结束时回报检查点，宿主在本轮维护内保留连续批次，暂停后核对原库身份再续扫。检查点只在内存中保留，整库页检查完成后才产生可供修复使用的扫描结果。旧原生模块沿用整库页扫描。

常规扫描先收集修复必需的页信息与布局，深度体检再执行额外结构检查。已完成结果留在维护会话中，停止额外检查不撤销它们。扫描和重建进程都等真实退出后才算停止；重建尚未提交时可以中断并清理本次私有目录，已经提交成功的数据库不回退，单库失败不阻止后续库。扫描结束保持锁等待决定，修复批次结束统一释放。

修复页和任务详情共用阶段时间线及步骤快照；百分比仅用于有可靠分母的当前步骤，账号显示完成库数，不拼接整体进度。备份与哈希异步分块回报，修复产物检查、替换和报告保存结束后才完成本轮任务；等待决定停止执行计时。每次主动执行使用新的报告标识，结果保存在数据源的 `db_repair` 历史目录，不跟随重建缓存位置移动，也不因查看、关窗或重启自动清理。

整库结构检查保留 SQLite 原有完整检查，不以逐表检查代替。`integrity-pages` 按实际检查的页数显示 `pages` 进度；该轮扫描顺带统计各 root 的记录数和 B-tree 页数，不额外执行全库计数查询。`integrity-records-<root>` 按已检查记录数显示 `records` 进度，`integrity-index-<root>` 按索引计数复核实际遍历的 B-tree 页数显示 `pages` 进度，`objectName` 给出对应表或索引。各步骤的百分比独立，某一步到 100% 不表示整库体检结束。损坏导致分母不可靠时省略 `total`，错误上限、取消或执行异常导致提前退出时不补发完成计数；旧原生组件继续显示不定进度。

QQ 专用分词器不可用时仍检查可用的普通表，但必须返回 `complete: false` 及 `unverifiedTables`，并回报 `integrity-unverified` 步骤。`healthy: true` 此时仅表示已检查部分正常，不代表整库全部通过；深度体检标记部分完成，未核验项保留可见，常规扫描结果仍可用于后续操作。修复产物的 `verification` 同样保留这些字段，报告不得把缺少核验能力写成相关结构已修复。

调用解密接口前使用 `@weq/native` 的 `selectDatabaseDecryptMethod(dbPath, mode)`：
它保留用户指定的安全模式，并把 ≥ 512 MiB 的快速解密请求切换到安全模式。
搜索索引重建和数据库导出共用该选择逻辑，避免快速接口整库分配内存导致 Electron
进程崩溃（worker 线程也不能隔离原生内存分配失败）。

### 5.1 参数类型 `CipherAlgo`

几乎所有带密钥操作都要传 `algo`（page-HMAC × KDF-HMAC 组合）。**先用 `testDatabaseKey` 探测未知库**得到这对算法，再喂给本节的各函数：

```js
{ pageHmacAlgorithm: 'SHA1', kdfHmacAlgorithm: 'SHA1' }
// page: 'none' | 'SHA1' | 'SHA256' | 'SHA512'
// kdf : 'SHA1' | 'SHA256' | 'SHA512'
```

字符串大小写不敏感。

### 5.2 SQL 参数与返回值 `SqlValue`

只读连接额外注册 QQ 搜索查询适配：`weq_qq_pinyin0_query_version()`、
`weq_trigram_contains(body, keyword)` 与 `weq_trigram_equivalents(scalar)`。
它们与 `pinyin_letter 0` 查询分词器共用内置 SQLite，不用于写回或重建 QQ 文档索引。
旧 native 不提供这些函数时，宿主能力探测失败并退回已有读取路径。

`params` 支持 `null | bigint | number | string | Buffer | Uint8Array`；返回行内每个单元格为：

- NULL → `null`
- INTEGER → `bigint`（保留完整 i64 精度，QQ 的 µs/ns 时间戳不会溢出）
- REAL → `number`
- TEXT → `string`
- BLOB → `Buffer`

```
executeSqlWithKey 返回行示例：
[
  [1n, "文本", Buffer.from([...]), 123n],
  ...
]
```

### 5.3 返回类型

`KeyTestResult` / `DatabaseHealthResult = { healthy: boolean; corruptedTables: string[] }`。

`WalCheckpointResult = { busy: number; log: number; checkpointed: number; walBytes: number; merged: boolean }`：`busy == 1` 表示被其他连接挡住，`merged` 是「帧是否已全部回主库」的结论。

### 5.4 损坏宽容（salvage）等级与契约

上面四个 `*Salvage*` 接口是同一套降级机制的四档，级别由调用方给定，native 不自行升级。低层接口仍支持 0–3；应用日常读取固定使用无损的级别 1，不再读取旧账号级别。私聊／群聊导出的任务私有消息源使用级别 2 做分块扫描，但在接受含未读区间的结果前等待任务内确认；拒绝时不交付部分行，也不记成已跳过。应用不再启用级别 3 的全局整表隔离，无法继续分块读取时由任务单独决定是否结束该表，不影响其他任务。设置只保留数据库检查与修复入口，未读范围进入对应任务日志及完整性报告。

| 级别 | 含义 | 会丢数据吗 | 生效范围 |
| ---- | ---- | ---------- | -------- |
| 0 | 严格：任何错误原样报出 | —（默认） | 默认路径 |
| 1 | 换访问路径（`NOT INDEXED`），只改 SQLite 的访问方式 | **不会** | 走宽容入口的读查询 |
| 2 | 跳过坏页覆盖的行区间（分块扫描） | 会 | **只有**满足下面第 1 条契约的查询（WeQ 接在导出链路上） |
| 3 | 整表放弃：隔离读不动的表，保证其它表可用 | 会 | 在级别 2 的基础上启用，`(db_path, table)` 粒度 |

#### 5.4.1 能救什么、救不了什么（2026-09-20 真实损坏库实测）

以下边界来自真实损坏库实测：

* **聚合查询救不了，级别再高也一样**。SQLite 没有“跳过坏页继续执行”的开关 —— 任何语句
  一旦碰到坏页就整条以 `SQLITE_CORRUPT` 中止。实测同一条 `GROUP BY` 聚合在级别 0 / 1 / 2 / 3
  下都是 `kind=corrupt, code=11, 0 行`（约 120–230 ms）。年度报告、群分析这类整表聚合因此
  **完全不受宽容级别影响**，只有修复数据库才能恢复。
* **级别 1 只在“坏在索引上”时有救**。它的做法是把语句改写成 `NOT INDEXED` 重试一次；
  若坏的是**数据页本身**，换哪条路都要读那一页 —— 实测坏页同时在索引路径与全表路径上时，
  重试 121 ms 后仍然失败。
* **级别 2 的代价按“坏键”线性增长**：二分地板是 `span = 1`，一个读不出来的键约 **215 ms**
  （两次 native 尝试，~110 ms/次）。所以一个 4096 宽的导出窗口若横跨很宽的坏区间，第一块
  就要十几分钟才走得完；`maxSkippedSpan` 决定的是“要假死多久才肯放弃”。WeQ 的驱动层因此
  **故意收紧到 20 / 500**（native 那份 256 / 8192 的默认值留给明确要求长扫的场景），
  约 108 秒就会干净地按严格语义失败。
* **级别 2 的“跳过”是键轴上的，不是行上的**：`GROUP BY` / JOIN 这类没有整数键轴的查询
  无法切块，契约对不上时是**报错**，不会给出一份“看着完整、其实位置不明”的结果。
* **级别 3 的隔离粒度是整张表**：`(db_path, table)` 连续失败 3 次（`DEFAULT_MAX_FAILURES`）
  即隔离，存活 300 s（`DEFAULT_TTL_SECS`）。隔离期内这张表**所有**读都会短路返回
  `quarantined` —— 包括本来健康的会话，所以界面必须说清这一点。

几条必须遵守的契约：

1. **分块扫描的 SQL 契约**（native 不解析 SQL）：末两个 `?` 是区间边界 `(lo, hi]`、结果按
   key 升序、**第一列必须是整数 key**（一般是 `rowid`）。`seekSql`（已知键探针）的过滤条件
   必须与扫描语句一字不差，否则会按契约违规报错。
2. **只有损坏进宽容路径**：按 native 返回的**错误码**判定（11 = CORRUPT / 26 = NOTADB），
   不看错误文案；开库失败、`BUSY`、权限、语法错一律照旧抛。
3. **`skipped` / `skippedSpan` 不是行数**：区间内部有多少行读不出来就无从得知，而键跨度
   也不是行数上界（同一个键可能对应多行 —— 共享 `seq` 的灰条、贴表情）。报告里只能说
   “这一段读不出来”，不能说“最多丢 N 行”。
4. **预算是上界，不是许可**：`maxSkippedRanges` / `maxSkippedSpan` 用尽（native 默认 256 / 8192，
   相邻同类区间会先合并）就按严格语义**整体失败**，绝不“越救越多”。驱动层默认更紧（20 / 500，
   理由见 5.4.1）。 **跨度按区间几何（`hi - lo`）累计**，不照抄 native 单次返回的 `skippedSpan`：
   后者会把本次调用里已经知道的区间再算一遍；同一段坏区间被相邻窗口各报一次时，账本只记
   新增的那一截（实测 7 键的洞会被重复上报成 2 处 / 跨度 14）。
5. **`quarantined` 与损坏分开**：`ok=false && quarantined=true` 表示“这次根本**没查**”，
   `errorKind` 是 `"quarantined"`、`errorCode` 为 `null` —— 调用方的账本/报告必须与
   “替代路径也救不回来”分开计数。

---

## 6. 内存取会话物料与原生 SSO 发包

拿在线数据（图片 rkey、cookie、skey 等）的链路只有两步，都在 native 里：**① 只读 QQ 进程内存取出该会话的 a2 / d2 / d2key；② native 自己组帧、签名、直连 QQ 服务器收发**。发包**不再经过**「注入 hook + unix socket / named pipe 管道转发」那套（hook 传输层已删），也就没有「等 hook 就绪」这一环。

::: warning 登录取密钥不走这条链路

装号 / 取密钥走**纯协议** `quickLogin` / `qrLogin`（`wtlogin` 快登或扫码），从 `login.db` 取缓存的 a1 + 设备 guid 直连登录服务器换 a2/d2/d2key，再顺带发 OIDB `0xcde_2` 取 dbKey；不读内存、不注入、不提权。这条 attach 链路仍服务于**在线实例**功能（图片 rkey / 装扮 / 红包 / 抓包等）：`prepareInstanceAttach`（读内存拿 a2/d2/d2key + 登记原生 SSO 会话）→ `fetchKeyFromInstance`（发包 OIDB 0xcde_2 取 dbKey）。**登记是必备的一步** —— `sendOidbPacket` / `sendPacket` 只认已登记的 pid，`setSsoSession` 之前第一包必然报「还没有登记 SSO 会话」。登记用的 uid 从 `login.db` 解析、guid 从 QQ 数据根离线算（都无需额外权限）。

:::

读内存这一步仍有权限门槛：Linux 要 root（或 `CAP_SYS_PTRACE`）且 `/proc/sys/kernel/yama/ptrace_scope` 放行；macOS 要 root **且**目标未开强化运行时保护（QQ 开了，所以得先关 SIP）；Windows 要管理员。macOS 上 SIP 开着时读内存无解（`task_for_pid` 连 root 都拒），因此在线实例功能在此之前不可用 —— 但登录本身已与内存解耦，纯协议即可完成。

::: info Linux 先试免密

Linux 宿主**总是先试免密直连**：`yama ptrace_scope=0`（或 `CAP_SYS_PTRACE`）时同用户 attach 直接成功，不弹窗、不要密码；只有内核真的拒了（EPERM/EACCES）才回到提权。引导弹窗里的「不再提醒」**只静音该弹窗**，不影响这个顺序——被拒后仍会尝试提权。顺序钉在 `packages/service/src/bootstrap/attach_flow.ts`（有单测）。

:::
>
::: warning 例外

**root 读不到安装目录**的宿主（AppImage —— payload 在没开 `allow_other` 的 FUSE 挂载上；以及单用户 FUSE 家目录）跑不了 elevated worker，连 `exec` 我们自己的二进制都是 EACCES（`env: "…": 权限不够`）。这类宿主改为「root 只临时放开 yama ptrace 保护 → 非特权进程自己读 → 写回原值」，见 `apps/desktop/src/main/attach_elevation.ts` 的 `escalateViaPtraceScope`。

:::

### 6.1 取物料

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `scanSessionMaterial(pid, uin?, uid?)` | pid + 账号 uin / uid（可选） | `Promise<SessionMaterial>` | 运行时 RTTI 自举、零硬编码 RVA，读出该会话的 a2 / d2 / d2key 与 `SecToken`（a2/d2/d2key 是十六进制串，`SecToken` 是 12 字符 base64 原文；没扫到的项为 `undefined`，不影响其它项）。`uin` / `uid` 只用于给 `SecToken` 的候选消歧（Windows 的记录附近带 uid，macOS/Linux 带 uin）。失败时 reject，错误信息本身就是提权/版本变化的诊断提示。 |
| `readDeviceGuid(dataRoot)` | QQ 数据根路径 | `string \| null` | 离线算出设备 guid（32 位小写 hex）。**不需要任何权限、不碰进程**；算不出返回 `null`。 |
| `writeDeviceGuid(dataRoot)` | QQ 数据根路径 | `string \| null` | 随机换一个设备 guid 并写回数据目录，返回新值。三端各改写自己那份来源（Linux `machine-info` 的 MAC / macOS `machineid-info` 的 machine_id / Windows `Registry20` 或 `Registry2.0.db`）。与 `readDeviceGuid` 一样**同步**——只改文件，不 await 任何东西。**调用方必须先确认没有 QQ 实例在跑**（在线时会被 QQ 覆盖回去）；不需要权限。老产物没有这个方法，调用方要按"旧产物"处理。 |
| `setSsoSession(pid, session, wrapperPath?)` | 物料 + `wrapper.node` 路径 | `Promise<void>` | 登记这一场会话。**只存不连**：不读内存、不发包时一个 socket 都不存在；TCP 等到第一次发包才建，闲置一分钟丢弃，断了下次发包自动重连。 |
| `hasSsoSession(pid)` / `clearSsoSession(pid)` | pid | `Promise<boolean>` | 诊断 / 忘掉物料（账号下线、QQ 重启时调用，会一并关掉可能存在的连接）。 |

- `SessionMaterial = { a2?: string; d2?: string; d2Key?: string; secToken?: string }`
  `secToken` 只对**需要签名的命令**有意义，缺它不阻塞发包；但本地缓存复用的判据（`canReuseSessionMaterial`）要求它也在，否则升级后老物料会一直复用、签名始终缺 token。
- 扫描 resolve 不代表物料完整：attach 缓存只保留三项均为有效 hex 且 d2key 为 16 字节的结果，部分结果原样返回、不跨扫描合并。账号 monitor 即使已有未过期的 rkey/clientKey，也会补齐当前 PID 的物料；失败按 30 秒起、最长 5 分钟退避重试。uid/guid 暂缺只检查账号配置及补读离线设备身份，不读内存、不弹密码框；仅用户明确取消授权会暂停本 PID 的自动重试。原生登记完成后仍通过 `onlineCredentialsReady` 通知界面重查实际能力，不把提交密码当作成功。
- 桌面端能力查询同时返回账号身份是否齐全、是否需要重新读内存，以及 `hasSsoSession` 确认的 `ssoReady`。在线能力受限仅在当前 PID 的有效物料、账号/设备身份和原生登记都就绪后解除；查询不触发内存读取或网络请求，异步查询期间切号会拒绝旧结果。
- `credentialsPending` 包括正在读取、等待授权、原生登记和未取消的自动重试，不包括登记完成后的网络取票。界面保留「正在启用 QQ 在线能力」及常驻进度；提交授权后须等新的状态查询完成，不用提交前缓存的就绪状态提前结束。
- 长期授权助手存在但需要修复（协议/接口/有效期/通道不匹配）时，`attach` 不再静默回退：监视器把 `credentialsPending` 置为 false，并通过 `credentialsIssue` 把原因交给「在线能力受限」详情；后台仍按退避重试，修复后自动恢复。
- SIP 开启且直接读取、长期助手均未取得调试读取权限时，桌面端抛出 `DebugReadUnavailableError`；监视器保留退避重试，但等待期间的 `credentialsPending` 为 false，让界面显示 QQ 调试副本引导，不持续冒称正在启用。实际读取及登记中的进度判定不变。
- 前端授权请求优先于 `credentialsPending`：存在尚未提交的密码或 ptrace 引导请求时显示「待提权」，标题栏、详情和横幅均暂停进入中进度；最后一项请求处理后才恢复进入中。横幅原地更新，避免退场动画残留相反的阶段提示。
- `SsoSessionConfig = { uin; a2: Buffer; d2: Buffer; d2Key: Buffer; guid; uid; subAppId; secToken?; qua?; clientConnSeq?; traceParent? }`（`traceParent` 只给离线比对用）。
  `secToken` / `qua` 是签名三件套里**本进程算不出来**的两项：签名函数跑在 WeQ 里、没有 QQ 的登录会话，产出的 `SecToken` / `SecExtra` 恒为空。前者由 `scanSessionMaterial` 从 QQ 内存扫出，后者由 `major.node` 解析的 QUA 本地拼成；两者都缺时退回签名函数的空产出（旧行为），不会报错。
  ⚠️ `subAppId` **必须等于当前运行 QQ 构建的 appid**（`major.node` 里
  `QQAppId/537xxxxxx`，`resolveAppidFromMajor` 扫出来的那个值）；QQ 每次更新
  都会换 appid，用错值服务端一律回 `Reply status error: -10003 身份验证失败`。
  WeQ 侧见 `packages/service/src/account/sso_session.ts` 的 `resolveSubAppId`
  （不传就动态解析，兜底常量只是应急）。

::: info 刻意不做上线注册与心跳

纯协议框架（如 Lagrange）作为单机唯一客户端运行，必须自行发 `SsoInfoSync` 上线并维持心跳。WeQ 的 a2/d2/d2key 取自同机 QQ 进程内存，在线状态与心跳由 QQ 本体维持；再注册一次会让服务端看到「同设备 guid + 同一份 d2 的第二个客户端」。这里只借凭据发包，其余交给 QQ。

:::

### 6.2 发包与签名（会话接口与按 PID 兼容）

原生发包同时提供**独立会话接口**（`openSession` / `closeSession` / `getSession` / `attachPushSink` / `attachStatusSink` + `sendOidbPacket` / `sendPacket`）与**按 PID 借用接口**（`setSsoSession` + `sendOidbPacketByPid` / `sendPacketByPid`）。WeQ 侧经 `packages/native/src/process_transport.ts` 包装后，会在业务调用面把 `sendOidbPacketByPid` / `sendPacketByPid` 映射回 `sendOidbPacket` / `sendPacket`，保留原有的按 `pid` 传参习惯。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `openSession(config)` / `closeSession(sessionId, reason?)` / `getSession(sessionId)` | 会话配置 / `sessionId` | `Promise<number>` / `Promise<boolean>` / `SessionInfo \| null` | 管理独立原生 SSO 长连接会话；`attachPushSink` / `detachPushSink` 与 `attachStatusSink` / `detachStatusSink` 订阅下行推送与连接状态。 |
| `sendOidbPacket(sessionId, command, subCommand, body, isUid, needSign?, mode?, requestType?)` | 会话 ID + OIDB 命令/子命令/protobuf body/isUid + 可选签名与 `requestType` | `Promise<Buffer>` | **通用 OIDB 发包**（会话版）：任何 OIDB 请求都行，无需改 native。`isUid=true` 走 UIN-form 变体（reserved=1）。`needSign`（缺省 true）与 `mode`（签名器 VM mode，缺省 3）由 `@weqbot/protocol` 的签名策略解析后传入。 |
| `sendPacket(sessionId, cmd, body, needSign?, mode?, requestType?)` | 会话 ID + 完整 SSO 命令串 + protobuf body | `Promise<Buffer>` | 通用原始发包（会话版），给**不是 OIDB 的 trpc 服务**用（命令串如 `QunAlbum.trpc.qzone.webapp_qun_media.QunMedia.GetMediaList`）。`needSign` / `mode` 同上。 |
| `sendOidbPacketByPid(pid, command, subCommand, body, isUid, needSign?, mode?)` / `sendPacketByPid(pid, cmd, body, needSign?, mode?)` | 已通过 `setSsoSession` 登记的 `pid` + 同上 | `Promise<Buffer>` | 按在线 QQ 进程 `pid` 借用凭据发包；经 `packages/native/src/process_transport.ts` 包装后对外暴露为进程级 `sendOidbPacket` / `sendPacket`。 |
| `resetPacketSequence(minStart?)` / `currentPacketSequence()` | 可选下限 / — | `number` | 全局发包序号。重连 / 换会话时先 `resetPacketSequence()` 回收起点；`currentPacketSequence()` 仅供诊断。 |
| `locateSignFunction(wrapperPath)` / `signPacket(wrapperPath, cmd, src, seq)` | `wrapper.node` 路径 + 命令 + 明文 + 序号 | RVA / `SignOutput` | `wrapper.node` 签名函数的定位与调用：`needSign` 的命令靠它算 `SecSign`（以及本进程里恒为空的 `SecToken / SecExtra`）。离线逐字节核对抓包用 `buildSsoPacket(req)`。 |
| `warmupSigner(wrapperPath, signCoreRva?, vmRva?)` / `checkSigner(wrapperPath, repeat?)` | `wrapper.node` 路径 + 可选 RVA / 重复次数 | `Promise<boolean>` / `SignCheckReport` | 预热签名器与自检：首次调用要建 VM 解释器，几百毫秒；`checkSigner` 为同步调用，返回稳定性诊断报告。 |
| `signerRvas(wrapperPath)` | `wrapper.node` 路径 | `SignerRvas \| null` | 只探测、不预热：返回签名核心与 VM 的 RVA，供诊断页展示。 |
| `scanSignList(wrapperPath, target)` / `signListScannerVersion()` | `wrapper.node` 路径 + 目标平台 / — | `Promise<SignScanResult>` / `string` | 只读静态扫描当前 `wrapper.node` 内置的需要签名命令集合（不执行 `wrapper`、不计算签名）；`signListScannerVersion()` 同步返回扫描器版本用于缓存失效与能力校验。 |
| `signPacketWithToken(wrapperPath, cmd, src, tokenHex, extraHex, mode?)` | + 外部传入的 token / extra | `SignOutput` | 已有 `SecToken` / `SecExtra` 时直接签名（不需要自己算）。 |
| `signRedBagRequest(signInput)` | 待签字节 | `Buffer` | 红包请求的专用签名，与主签名链分开。 |

原生发包按会话 / PID 复用连接。已开始发送的请求超过 30 秒仍未收到应答时，回收该连接并唤醒其余等待者；凭据登记保留，后续请求懒建新连接，不自动重发旧请求。超时仍返回 `sso_request_outcome_unknown_timeout`，表示无法确认本次动作是否已生效；正常收到的业务拒绝不因此断线。该恢复行为需要包含此修复的 native，只有更新 WeQ 的 TypeScript 代码或刷新页面不会替换已加载的原生产物。

::: warning `needSign` 动态命令表与回退

QQ 的签名集合**按平台及 QQ 版本不同**（Linux / Windows / macOS）。运行时由 `packages/service/src/bootstrap/sign_policy_runtime.ts` 通过 `resolveNativeSignScanner` 同步核对 `scanSignList` 与 `signListScannerVersion`，按当前 `wrapper.node` 的 SHA-256 与扫描器版本缓存动态命令表并绑定到 `@weqbot/protocol` 的 `SignPolicyRegistry`（普通链路按 PID 绑定，群通话按独立 `group:<id>` 键与请求级 resolver 绑定，避免数字空间撞号）。当旧 native 缺少扫描能力、扫描失败或尚未完成时，自动回退到同平台的内置签名快照，不跨平台混用；业务代码不要绕过 `transport.ts` 直接调原生发包接口。

:::

::: info OIDB 业务协议通常在 TypeScript

常规 OIDB 命令的请求构造与解析在 `@weqbot/protocol` + `@weq/service` 中实现，通过上面的通用
接口发包。Web 凭据是例外，账号级 skey 跳转和按域 OIDB p_skey 由上文列出的 native 接口
提供。新增常规 OIDB 业务继续走 `sendOidbPacket` / `sendPacket` + TS schema。

:::

::: warning 唯一的例外是登录流程自己

`quickLogin` / `qrLogin` 在换到 a2/d2/d2key 的那条连接上顺带发 `0xcde_2`（dbkey）与
`0x102a_0`（`pskeyDomains` → `p_skey`，一域一轮，默认 `vip.qq.com`、`qzone.qq.com`、
`pd.qq.com`）。
这两步必须在登录连接里完成（会话物料刚拿到、连接还热），所以留在 native；除此之外的业务
命令一律走上面的通用接口，不要在 login 里继续加。

:::

---

### 6.3 本机 QQ 同步代理

桌面主进程的 `qq_sync` 模块通过独立 `qqSyncWorker.mjs` 提供本地 HTTP CONNECT／SOCKS5 转发。存在活跃 QQ 隧道时，监护进程保持子进程可用，主进程重启后按私有控制配置接续；没有活跃隧道时，桌面端和独立 Web 服务端退出会发送 `shutdown`（`ifEmpty: true`）一并停止监护与工作进程，并保留 `enabled` 供下次启动恢复。控制通道在 Unix 使用 socket，在 Windows 使用 named pipe。默认代理端口为 19081。

端口通过 `bootstrap.setQqClientSyncPort` 修改，保存在宿主数据目录的 `qq-client-sync/config.json`。worker 的控制协议 v3 先绑定新的 `127.0.0.1` 端口，再原子写入配置，然后停止旧端口接收新连接。已建立的隧道留在同一 worker 内继续转发。启动端口被占用时，私有控制通道仍可接收端口设置。

协议层 `@weqbot/protocol/qq-sync` 提供服务端方向 MSF／SSO 封装及普通私聊 `528/8`、群聊 `732/1` 已读通知。当前会话凭据经私有控制通道登记到内存，以账号和进程／密钥代次绑定已解码的 QQ 连接。完整帧边界与正常下行共享写入顺序，连接变化后旧模板失效。

`AccountQqSync` 在发送成功缓存回调与已读确认回调上创建任务。本人消息在对应会话及序号窗口内按发送者和 random 匹配服务端历史原文，补投前后核对 QQ 本地记录；已读合并到每个会话最新确认水位，并丢弃已被后续阅读或手动未读覆盖的任务。队列按账号落盘，重试保留固定消息身份。转发器以业务身份去重，重建加密帧不会改变任务身份。

同一套 worker 随桌面与独立 Web 服务端打包。控制协议 v8 新增 `shutdown`（`ifEmpty?: boolean`）；控制请求 `set-enabled` 将总开关保存在同一份配置中，停用时停止监听、断开转发隧道并退出工作与监护进程。代理关闭且未运行时，停用与修改端口直接原子更新配置而不启动后台进程。首次使用默认关闭，旧配置缺少 `enabled` 时按开启处理。关闭期间仍可保存端口，账号同步队列保留待处理任务。

## 7. 网卡抓包（capture）

> 非侵入式、不注入：直接读网卡 → TCP 重组 → MSF 帧切分 → 用**调用方传入的 d2key**
> 做 TEA 解密（native 不再自己扫密钥）。

### 7.1 为什么是「会话 + 游标」而不是一次抓 N 秒

`pcap_open_live` + 装 BPF 过滤要几十到几百毫秒，而被抓的应答可能个位数毫秒就回来
（例如 QQ 语音转录：请求 → 立即 ack → 真正的结果稍后由服务端 push 推回）。先发包
再开抓，**首包必漏**。所以抓包是一条**可提前 armed 的长生命周期会话**：

```text
startCapture(pid)                       // 直到网卡已打开、BPF 已装、读循环即将开始才 resolve
  → 调用方发包（setSsoSession / sendOidbPacket / sendPacket …）
  → takeFrames(pid, { waitMs: 10_000 })  // 等到窗口结束，一次性取回全部帧，自己筛
  → stopCapture(pid)
```

取帧是**环形缓冲 + 游标**的拉模型：native 侧保证不漏，环形满了会如实把 `dropped`
报出来；`onFrame` 回调只是同一份数据的**可选**推送通道，JS 慢顶多丢投递，不影响
环形缓冲里的真相。会话按 `pid` 索引，与 `setSsoSession` 一致；多个 QQ 进程可各抓各的。

### 7.2 接口

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `probeCaptureSupport()` | — | `CaptureSupport` | 抓包后端是否就绪。Windows 检查 Npcap（`wpcap.dll`）；Linux/macOS 后端一定在，能否抓到取决于 `elevated`（权限）。`hint` 是缺后端/缺权限时的引导。 |
| `startCapture(pid, options?, onFrame?)` | pid + 可选 `CaptureOptions` + 可选回调 | `Promise<CaptureSession>` | 开启（或替换）抓包会话。**请在发包之前调用** —— 它直到网卡已打开、BPF 已装、读循环即将开始才 resolve。 |
| `takeFrames(pid, options?)` | pid + 可选 `TakeOptions` | `Promise<FrameBatch>` | 取帧。`waitMs > 0` 时一直收集到窗口结束再返回。 |
| `stopCapture(pid)` | pid | `Promise<CaptureStats>` | 停止并释放，返回统计。 |

桌面应用的 `startAccountCapture` 另返回应用层 `sessionId`，UI 和在线转写在轮询、停止时回传它。它不是 nt_helper 原生选项：原生仍按 pid 管理和替换会话。应用层串行化同 pid 的启动/停止，并在轮询前后检查身份，避免旧窗口关闭或迟到结果影响后来建立的会话。旧 IPC 请求可不带此字段，兼容原参数；新调用方应始终使用返回的 ID。会话 ID 仅在运行期间持有，不写入账号配置或设置备份。

**类型**

- `CaptureOptions = { d2Key?; iface?; port?; ringFrames?; pcapFile?; transport? }`
  - `d2Key`（**注意大写 `K`**，NAPI 将 Rust 字段转为驼峰 `d2Key`，写成小写 `d2key` 会被静默忽略并导致解密失败）：32 字符 hex；省略时回退到该 pid 已登记的 `setSsoSession` 物料里的 d2key。
  - `iface`：默认 `auto`（自动选默认路由出口网卡），也可填 `eth0`/`en0`/Npcap 设备名。
  - `port`：默认 `auto`（持续按 MSF 帧签名识别，端口中途切换也不漏）；也可 `14000` / `14000,443,80` / `auto,443`。
  - `ringFrames`：环形缓冲帧数上限（默认 512）。
- `CaptureSession = { pid; iface; port; linktype }`
- `TakeOptions = { cursor?; waitMs?; minFrames?; maxFrames?; matchCmd? }`
- `CapturedFrame = { cursor; ts; direction; proto; encryptType; seq; cmd?; body?: Buffer; plain?: Buffer; raw: Buffer; udp?: CapturedUdp }`
  - `cmd` / `body` / `plain` 在 TEA 解密 + SSO 头解析成功后才有；`raw` 永远是完整原始帧（含 4 字节长度前缀）。
  - `body` 是**解密后的 protobuf 原始字节**，展开交给 `@weqbot/protocol` —— native 不引 protobuf 描述符。
- `FrameBatch = { frames; nextCursor; dropped; kernelLost; discardedStreams }`：`dropped` 是**累计**溢出淘汰帧数；`nextCursor` 下次原样传回来即可续取。
- `CaptureStats = { frames; dropped; kernelLost; packets; discardedStreams }`
- `CaptureSupport = { available; backend; elevated; hint }`

### 7.3 语音转录（异步结果）的用法

服务端的异步推送落在 `startCapture` 之后，所以「请求 → 监听 10 秒 → 自己筛」是安全的：

```ts
await nt.startCapture(pid, { d2Key });        // 先 armed（早于发包；字段名严格为 d2Key）
try {
  await nt.sendPacketByPid(pid, 'pttTrans.TransC2CPttReq', body);
  const batch = await nt.takeFrames(pid, { waitMs: 10_000 });  // 窗口内全部帧
  // batch.frames 里自己按 cmd / body 筛出 TransC2CPttRsp 与 OlPushService.MsgPush
} finally {
  await nt.stopCapture(pid);
}
```

### 7.4 权限与依赖

- **Linux**：需要 root 或 `CAP_NET_RAW`（与 attach 同档）；产物静态链接 libpcap，不依赖用户机的 `libpcap.so.*`。
- **macOS**：需要 root（BPF 设备默认 root 可读）。
- **Windows**：需要管理员 **且** 已安装 [Npcap](https://npcap.com/)；缺失时 `probeCaptureSupport()` 返回 `available: false` + 安装引导。

### 7.5 WeQ 侧怎么拿到这个权限（提权子进程）

Electron **不能以 root 运行**，而抓包要 root —— 所以桌面端把「抓包会话」整段放进一个
临时 root 子进程，主进程只做代理：

```text
渲染层点「开始抓包」
  → 主进程（wonderful_tools.captureStart）先登记 SSO 会话（读内存拿 d2key）
  → sudo -S 起 captureWorker.mjs（ELECTRON_RUN_AS_NODE，见 src/main/capture_elevation.ts）
  → 子进程 require nt_helper.node，拿到 {port, token} hello 后走环回套接字协议
  → 主进程把 start / take / stop 原样转给子进程（协议见 src/main/capture_protocol.ts）
```

要点：

- 密码来自**渲染层自绘的密码框**（`elev::request-password`，macOS 姿势的 `sudo -S`，不走 polkit）；
  起子进程前先 `sudo -n true` 探一次缓存，刚刚读过内存的机器不会再弹第二个框。
- 协议走 **127.0.0.1 环回套接字**而不是 stdin/stdout：`sudo -S` 要从 stdin 读密码，复用同一条
  管道会被 sudo 的缓冲读写吃掉。hello 里的随机 `token` 是门禁（端口只有本机可达）。
- 子进程是**另一个 native 实例**，主进程 `setSsoSession` 注册的物料它看不见，所以 `start`
  必须显式带 `d2key`；`setcap cap_net_raw,cap_net_admin+eip <binary>` 也能免掉提权，
  但不改系统是默认选择。
- 生命周期：主进程持着环回连接，断开（退出 / 崩溃）时子进程自己停会话再退出；退出时会
  主动 `dispose`。**不会**把 root 抓包留在后台。

### 7.6 UDP 抓包（同一套接口，`transport: 'udp'`）

UDP 复用上面的 start / take / stop，只多一个选项：

| 字段 | 说明 |
| --- | --- |
| `CaptureOptions.transport` | `'tcp'`（默认，MSF 帧解密）或 `'udp'` |
| `CapturedFrame.udp` | UDP 五元组 + 载荷；TCP 帧为 null |

UDP 模式下 `cmd` / `body` / `plain` 恒为空，`raw` 是完整 IP 包。**不解析任何业务
协议** —— 载荷原样交给调用方。

**两个内核行为约束**：

1. **socket 必须在目标 cgroup 内创建**。`cgroup/sendmsg` 只对属于被 attach 的
   cgroup 的 socket 生效，而 socket 归属创建它时进程所在的 cgroup —— 事后移动进程
   无效。所以会话要在目标进程创建 socket **之前** armed；已存在的 socket 由
   `seed_existing`（`pidfd_getfd` + `SO_COOKIE`）补登记。
2. **`sendmsg(2)` ≠ `sendto(2)`**。`cgroup/sendmsg4|6` 只拦 `sendmsg`。实测 QQ 的
   avsdk 用的是 `sendmsg`，所以能抓到；若哪天改用 `sendto`，只能靠 `seed_existing`
   兜底。

另有一个独立接口，用于抓包面板的进程选择：

```ts
listProcessesWithModule(moduleHint: string): ProcessScanEntry[]
//   ProcessScanEntry = { pid, ppid, name, cmdline, modules: string[] }
```

列出所有映射了路径含 `moduleHint` 的库的进程（大小写不敏感）。传 `"avsdk"` 就是
「找 QQ 的通话媒体进程」（Chromium 的 `--type=ppapi` 子进程）。只读进程元数据
（maps / 模块列表），不附加、不读内存、不联网。老产物没有这个导出，调用方先用
`typeof` 探测。

---

## 8. 通话与媒体编解码

私聊语音使用 QQ 安装目录的 Opus 实现。桌面私聊摄像头支持 T265 编码 H.265 和 WebCodecs 编码 H.264。屏幕共享、Web 端和群聊上行使用 H.264。
私聊接收支持 H.264 和 H.265。群聊音频通过 `silk-wasm` 收发 16 kHz 单声道 SILK 帧。

`modulesDir` 传 QQ 的 `resources/app`（Linux 下的 `avsdk/libAVSDKPlugin.so` 也在这个目录树里）。
每个编解码器**进程内只打开一次**，重复调用幂等；挂断时对应 `close*`。

桌面私聊按 GCS `bt=19` 的 `f2.f1.f1` 选择摄像头编码，并读取该子消息的 f2 至 f5（高度、宽度、帧率、千比特每秒）。摄像头按目标尺寸居中裁剪，屏幕共享沿用独立档位。值为 6 时，渲染层通过二进制 IPC 发送 I420，主进程调用 T265。值为 5 或 T265 初始化、编码失败时，使用 WebCodecs 发送 H.264。切换时更新采集标识并从关键帧开始发送。

`bt=15` 的 f1、f2 为连续统计窗口的起止时间，分别包含 Unix 秒与毫秒低 32 位。f18 按本次 GCS 和实际启用的直连通道填写，不复制样本地址。f20 回填最近一次 `bt=19` 的头部 typeId，即使没有视频档位也更新。视频未发帧的周期将 f40、f42 置零。

每两秒发送的 `bt=15` 在 `f61` 记录本周期最后发出的编码（5 或 6），`f62` 高 16 位记录高度、低 16 位记录宽度。未发帧时两项均为零。`f6` 和 `f7` 暂按本周期收到的视频分片数填写，两者在丢包时的区别待确认。入房 f11 和周期上报 f120 使用同一本地 IPv4，未加载的配置版本按三个空串发送。视频通话使用带宽估算版本 1，f86、f87 暂用周期内收发的媒体字节数估算，原生通道统计单位仍待核实。

编码帧通过二进制通道送往 `CallSession` 封包，Web 端使用 tRPC。采集标识随开关和切换来源更新，
旧采集帧会被丢弃。摄像头使用 320×240、10 fps、200 kbps 的初始规格。

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `openCallCodec(modulesDir)` / `closeCallCodec()` / `isCallCodecOpen()` | QQ `resources/app` | `Promise<void>` / `void` / `boolean` | 语音编解码器。 |
| `encodeCallFrame(pcm)` | **640 字节** 16 kHz 单声道 16-bit PCM（小端） | `Buffer`（Opus） | 一帧固定 20 ms（320 采样），**不接受其它长度** —— 服务端按 20 ms 排帧。 |
| `decodeCallFrame(opus)` | 一帧 Opus | `Buffer`（640 字节 PCM） | 反过来解一帧。 |
| `openVideoEncoder(modulesDir, width?, height?, fps?, bitrateKbps?, keyint?, allIntra?)` / `closeVideoEncoder()` / `isVideoEncoderOpen()` | 可选参数缺省用与客户端一致的 640×360 / 15 fps / 400 kbps | `Promise<void>` / `void` / `boolean` | 原生 H.265 / `t265` 视频编码接口。 |
| `encodeVideoFrame(y, u, v)` | I420 三个平面（Y 全尺寸，U/V 各 1/4） | `VideoFrameResult \| null` | Annex B 裸流。编码器还在 lookahead 里攒帧时返回 `null`，下一帧再取。 |

`VideoFrameResult = { data: Buffer; keyframe: boolean }`（含 `00 00 00 01` 起始码）。

---

## 9. 平台相关 / 其它

| JS 函数 | 参数 | 返回 | 说明 |
| ---- | ---- | ---- | ---- |
| `checkWindowsHelloAvailability()` / `checkWindowsHelloAvailabilityAsync()` | — | `WindowsHelloAvailabilityInfo` / `Promise<WindowsHelloAvailabilityInfo>` | 查询 Windows Hello 可用性（`{ code: number; available: boolean }`）。同步版直接返回结构体，异步版返回 `Promise`；非 Windows 恒返回 `NotSupported(100)`。 |
| `verifyWindowsHello(message, hwnd?)` / `verifyWindowsHelloAsync(message, hwnd?)` | 提示文案 + 可选 `hwnd`（预留） | `WindowsHelloVerifyInfo` / `Promise<WindowsHelloVerifyInfo>` | Windows Hello 弹窗验证（`{ code: number; success: boolean }`）。同步版直接返回结构体，异步版返回 `Promise`。**实现细节勿改**：native 在专用 MTA 线程执行 WinRT 异步，避免 Electron STA 主线程死锁。 |

---

## 10. 常见坑 & 约定

1. **先 `getInitStatus()` 再干活**：环境校验失败时，`check_init!` 类函数会抛 `EnvIrreversiblyError` / `"Environment validation failed"`；`check_init_or_default!` 类则返回“失败默认值”（如 probe 返回 `success:false`）而非抛错。调用方两种都要处理。
2. **`setLogPath` 尽早调用**：每个接口内部都会 `logger::init_logger()`，日志目标取决于当时配置。默认只记 info 及以上事件；高频路径（`probeDbLock`、`closeDb`、`testDatabaseKey`、逐包接收、端口探测）都在 debug 级。排查时用 `setDebugLog(true)` 运行时抬到 `trace`（**首选**，不用重启、不用改环境变量），或启动前设 `WEQ_LOG_LEVEL=debug|trace`（`error` / `warn` / `off` 也可）。loader 侧的逐文件资产校验同理，用 `WEQ_NATIVE_DEBUG=1` 打开。
3. **连接缓存**：`executeSql*` 对同一 `dbPath` 缓存连接。登出 / 换号记得 `closeDb` / `closeAllDb` 释放句柄与密钥。
4. **SQL 只读优先**：`executeSql` 注释明确“SELECT only recommended”；写接口存在且可用，但改动 QQ 运行时数据库前务必先备份。
5. **`algo` 别假设**：QQ NT 各库、各客户端版本的 page/KDF HMAC 不固定。未知库一律先 `testDatabaseKey`，得到 `CipherAlgo` 再喂给其它函数；不要硬编码 `SHA1/SHA1`。
6. **在线发包需先登记物料**：`sendOidbPacket` / `sendPacket` 的前提是「该 pid 已 `setSsoSession` 登记过、且物料来自在线 QQ」。
7. **常规 OIDB 业务命令去 TS 找**：见 `vendor/weqbot/packages/protocol` 与 `packages/service`；Web 凭据接口见本页
   §3.2，不要为这些接口另写第二套流程。
8. **不要重复造轮子**：上面列的每一项 native 能力都已实现并经过验证。给 WeQ 加功能前，先在本页 / `packages/db` / `vendor/weqbot/packages/protocol` 里找现成能力

---

## 11. 相关链接

- 源码：私有仓 `DevvveQ/nt_helper`（Rust / napi-rs），入口 `src/lib.rs`
- 使用示例：`apps/desktop/src/main/attach_worker.ts`（加载 + 初始化 + 调用）
- 数据库层封装：`packages/db`（基于 `executeSqlWithKey` 等）
- 纯协议登录（装号 / 取密钥）：`packages/service/src/bootstrap/key.ts` + `nt_helper` 的 `quickLogin` / `qrLogin`

[← 返回开发者入口](index.md)
