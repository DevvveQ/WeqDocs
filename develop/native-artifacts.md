# 原生二进制与装扮资源的分发

`nt_helper.node`（5 个平台）和装扮离线索引分别分发，二进制与大索引不进入 WeQ 的 Git 历史。
native 从 [`DevvveQ/nt_helper_release`](https://github.com/DevvveQ/nt_helper_release) 获取；
装扮索引从 [`DevvveQ/dress-resources`](https://github.com/DevvveQ/dress-resources) 的明确版本 Release 获取。
桌面与 Web 安装包只保留索引清单、排名及界面素材，不携带三份 `.dat`。

## 为什么要拆出去

这两类文件每次 native 构建都会变：`.node` 是 5 个平台各十几 MB 的 Rust cdylib，
`*.dat` 是重新 AES 加密过的几十 MB 的包。历史上每次构建都往主仓 PR 一次，
把 `.git` 顶到 538 MB —— 其中 1204 MB（未压缩内容）是 `native/**`、222 MB 是 `dress/*.dat`。
清洗后仓库降到 **61 MB**。

## 目录与来源

| 路径 | 是否入库 | 来源 | 更新方式 |
| --- | --- | --- | --- |
| `native/<platform>/<arch>/nt_helper.node` | 否 | `DevvveQ/nt_helper` 的 Rust 构建 | `pnpm native:fetch` |
| `native/<platform>/<arch>/weq-authorization-helper[.exe]` | 否 | 同一私有仓的独立 Rust target | 清单包含助手时由 `pnpm native:fetch` 获取 |
| `resources/dress/index-manifest.json` | 是 | 已验证的独立资源 Release | 同步更新资源版本、native commit、体积及哈希 |
| `cache/dress_shared/index/<资源 tag>/{bubble,widget,font}.dat` | 否 | `DevvveQ/dress-resources` Release | 通过增强包显式准备，普通浏览不触发下载 |
| `resources/dress/screen/**`、`ranking-*.json` | 是 | 手工整理的静态素材 | 正常提交 |
| `resources/dress/*_resources` | 否 | `scripts/fetch_dress_resources.ts` 抓取 | 本地生成，喂给 native 构建 |

## 两条硬约束

1. **`.node` 与 `.dat` 必须同源。** `.dat` 的 AES key 由 nt_helper 的构建 commit 派生
   （`DRESS_KEY_SEED`，见 nt_helper 的 `build.rs`）并烘焙进 `.node`。跨版本混用会让
   `queryDressResourceUrl()` 永远返回 `null` —— 装扮离线查询静默退化成联网协议。
   当前保留现有加密格式，因此资源清单的 `nativeCommit` 必须与 native 锚点一致。
   独立分发不等于任意版本可混用；打包前会校验两份锚点。
2. **`.node` 有有效期。** CI 构建带 `BUILD_TIMESTAMP`，`getInitStatus()` 在过期后返回
   `-1`；本地 `cargo` / `napi` 自编的不带时间戳，不受此限。有效期长度**只由 nt_helper
   的 Rust 定义一处**（`common::BUILD_VALIDITY_SECS`），二进制通过 `getBuildInfo()`
   自报 `buildTime` / `expireTime`；WeQ 侧（脚本、CI、UI）一律按这个时间戳判断，不抄天数。
   所以发布时间到了就得换一份新的，而 `--require-fresh`（剩余不足 1/5 有效期）会把过期
   构建挡在打包之前。

## 版本锚：`native/pinned.json`

长期授权的公开/私有边界、可选产物清单及兼容规则见[长期授权集成](long-term-authorization.md)。旧 tag 没有助手时仍能正常取回 `.node`，不据此声称长期授权可用。

桌面 release 额外使用 `--require-authorization` 强制检查助手；Web 使用 `--no-authorization` 避免携带仅供本机桌面管理的可执行文件。升级锚点时应对同一明确 tag 使用 `--require-fresh --require-authorization --verify --write-pin`，校验失败不会写锚点。

`pnpm native:fetch` **默认取的是 `native/pinned.json` 里锚定的那个 tag**，不是 latest。

为什么：WeQ 的代码是照着某一份 native 构建写的（类型、能力、甚至装扮资源的 AES 密钥都由
它决定）。一直跟着 latest 漂，会在"WeQ 已经用到新字段、而本地那份还是旧的"这类情况下
静默降级 —— 比如 native 新增了分块扫描的键探针，旧构建不认识它，只会退化成慢路径。
锚文件是这个仓库里**唯一**一处"我们认哪一份 native"的记录，改动它是一次显式提交。

```json
{ "tag": "nt-helper-20260918-5c4d8b2", "commit": "5c4d8b2…", "pinnedAt": "2026-09-19", "note": "…" }
```

native 内容校验靠该 tag 的 `manifest.json`；`commit` 还用于检查装扮索引的密钥来源，
`note` 是人工说明。升级 native 时应同步确认 `resources/dress/index-manifest.json`。
升级锚点的完整流程：

```bash
# 先从发布清单确定要验证的明确 tag，以下两步始终使用同一个 tag。
pnpm native:fetch --version <tag> --require-fresh --require-authorization --verify
# 跑与 native 升级直接相关的回归；确认后写锚点。
pnpm native:fetch --version <tag> --require-fresh --require-authorization --verify --write-pin
# 同步验证并更新 resources/dress/index-manifest.json，再提交两份版本锚与必要源码变更。
# 不提交下载的二进制或装扮包。
```

`--latest` 可用于发现或试用新构建，不应在验证和写锚点两步间重新解析不同的 latest。
默认 fetch 始终取锚定 tag，重复下载不会延长其有效期。

`pnpm native:check` 发现本地与锚点不一致（缺失 / 落后 / 内容被换过 / 已过期）就退出码 1，
并会提醒上游有没有更新的构建。手动丢一份自编 `.node` 进去也躲不过：sha256 对不上。

## dev 用法

普通开发直接运行 `pnpm dev`：发布版模式准备并验证 native，不预下载大索引；装扮索引通过增强包准备。已完整安装的 native 可离线复用。本地源码模式仍编译并验证配套三类资源，不尝试用发布版密钥索引补齐本地构建。切换来源、源码指纹和失败恢复见[一行命令开发启动](dev-startup.md)。

```bash
pnpm native:fetch                 # 本机平台 native（锚定的 tag）
pnpm native:fetch --with-dress    # 显式取旧版配套索引，非普通启动必需
pnpm native:check                 # 只比对：缺失 / 落后 / 被改 / 已过期 → 退出码 1
pnpm native:preflight             # 桌面发布预检：只读检查新鲜度、完整性与权限助手
pnpm native:fetch --all           # 五个平台全量（全平台测试、做镜像时用）
pnpm native:fetch --platform linux-arm64
pnpm native:fetch --latest        # 忽略锚点，取上游最新（试用新构建用）
pnpm native:fetch --dress-only    # 只补装扮资源
pnpm native:fetch --verify        # 装完 require 一次并跑 getInitStatus()
pnpm native:fetch --no-authorization # 独立 Web 不下载权限助手
pnpm native:fetch --version nt-helper-20260916-86cb5a4
pnpm native:fetch --from-dir ./dist   # 从本地目录装（离线 / 镜像；目录里要有 manifest.json）
```

| 环境变量 | 作用 |
| --- | --- |
| `NT_HELPER_RELEASE_REPO` | 覆盖发布仓，默认 `DevvveQ/nt_helper_release` |
| `NT_HELPER_RELEASE_BASE_URL` | 覆盖下载前缀（镜像 / 代理），默认 GitHub Releases |
| `NT_HELPER_VERSION` | 钉死 tag，等价于 `--version`（CI 里临时试构建用） |
| `NT_HELPER_RETRIES` | 单次请求最多尝试几次，默认 8（含第一次） |
| `NT_HELPER_HTTP_TIMEOUT_MS` | 单次请求无响应多久算超时，默认 60000 |
| `HTTPS_PROXY` / `HTTP_PROXY` | 出网代理（另支持 `NO_PROXY`）。脚本自己读这几个变量走 CONNECT 隧道 —— Node 内置 `fetch` 不认它们，Clash 之类只开 HTTP 代理又没开 TUN 时直连 GitHub 会超时 |

GitHub Releases 的 `github.com/.../releases/download/...` 会 302 到 CDN，这条链路会间歇性
返回 504。脚本因此把
manifest 与每个资产都按「整次尝试」重试：5xx / 429 / 408 / 网络超时按指数退避（2s 起、30s
封顶、带抖动），404 / 401 这类不重试。重试日志会打在 stderr，不影响 `--quiet` 之外的输出。

拉完之后 `native/.installed.json` 记着当前装的是哪个 tag、哪些文件、各自 sha256；
它是机器相关状态，已被 gitignore（**入库的那个是 `native/pinned.json`**，见上一节）。

## 装扮索引按需获取

应用内固定清单提供基础版本，统一更新控制器从已发布描述选择新版；增强包页显式准备三类索引，普通按款查询不触发下载。
同宿主各账号、桌面、Web 和 Remote 共用文件与任务。下载仍固定明确 tag、体积及 SHA-256，且检查最低 WeQ 版本和 native 密钥来源。
索引在工作线程完整读取后成套重载，失败保留旧缓存；进度、暂停和重试统一显示在任务列表。默认自动检查、手动安装，详见[增强包更新与兼容](enhancement-updates.md)。

已缓存素材直接使用，不等待索引下载；旧索引仍存在且摘要匹配时后台复制迁入全局缓存，保留原件。
旧安装目录已被更新器替换时，无法事后找回已删除的 bundled 索引，但现有素材缓存不会重下。
QQ 在线协议与后台索引下载互不阻塞；QQ 不在线时，可通过索引获取素材地址。
索引只记录地址，不包含全部素材，完全断网且从未缓存的字体或图片仍无法下载。

原生文件及安装记录在暂存区验证后成套替换；中途写入失败恢复旧内容，验证失败不改版本锚。
发布工作流清理前实际核查 Release 的 draft 状态，不因后续索引推送失败删除正式版本。

## 当前发布链路

NTDR v2 的加密打包在 `dress-resources` 的 **Release resource enhancements** 中进行。该工作流每 90 分钟巡检私有 `DevvveQ/nt_helper` 的 `main` 分支 `resources/dress/` 目录，仅在三份采集文件的 blob 摘要、活跃密钥或最低 WeQ 版本变化时检出快照、加密打包并更新统一签名索引 `weq-resource-feed`；也可以手动触发并指定完整提交 SHA（留空则取 `main` 最新采集提交）。应用按 `keyId` 选择已内置的密钥，数据更新可脱离 native 发版独立生效，但新密钥须先随正式 native 提供给目标客户端。下方链路继续提供 2.7.x 的 NTDR v1 资产与初始兼容清单。

```
DevvveQ/nt_helper (私有源码)
  Release：将指定 ref 转发到公开构建仓
    -> DevvveQ/nt_helper_release / Release
       固定源码 commit，单次加工加密索引，五平台构建和配套读取验证
       -> nt_helper-<日期>-<短 SHA> Release
          .node × 5、权限助手 × 5、装扮 .dat × 3、manifest.json、SHA256SUMS

DevvveQ/dress-resources / Release dress indexes
  读取明确 native tag 的公开清单和三份 .dat，验证后原样分发
    -> dress-<短 SHA> Release
       .dat × 3、index-manifest.json、SHA256SUMS

WeQ 构建
  native/pinned.json -> 下载本平台 native 及所需助手
  resources/dress/index-manifest.json -> 随包保留，不预下载索引
  两份清单的 native commit 必须匹配；运行时按类别获取 .dat
```

当前阶段独立的是分发，资源生成仍沿用 native 构建与原加密格式；不表示资源已能脱离 native commit 任意更新。
资源仓仅保存发布工具、格式契约和测试，大索引只放 Release，不进入 Git 历史。

native 发布工作流先由独立任务加工一套三类索引，保持 NTDR v1、Brotli q9、AES-256-CBC 和 commit 派生密钥不变。五平台编译通过 `NT_HELPER_PACK_DRESS=0` 只嵌入同源密钥，不再各自重复压缩、加密；每个平台实际验证 addon 能读取本轮共享索引，发布前再比对草稿资产与共享文件。中转仅含加密索引与来源／哈希清单，按 artifact ID 下载，收尾清理，最长保留一天。发布入口及最终资产契约不变；这不是解除资源与 native commit 的绑定。新工作流要求私有源码版本已包含内部加工工具，旧 ref 不自动改用其他来源。

明确版本的下载入口（不需要 API 或 token）：

```
https://github.com/DevvveQ/nt_helper_release/releases/download/<tag>/<asset>
https://github.com/DevvveQ/dress-resources/releases/download/<资源 tag>/index-manifest.json
https://github.com/DevvveQ/dress-resources/releases/download/<资源 tag>/dress-<类别>.dat
```

native 仓的 `latest/download/manifest.json` 可用于发现新构建，不是 WeQ 默认获取来源。
native `manifest.json` 结构：

```json
{
  "tag": "nt-helper-20260916-86cb5a4",
  "commit": "<nt_helper commit sha>",
  "builtAt": "2026-09-16T05:12:33Z",
  "runId": "1234567890",
  "source": "DevvveQ/nt_helper@<sha>",
  "dressKeySeed": "<sha>",
  "platforms": {
    "linux-x64": { "asset": "nt_helper-linux-x64.node", "sha256": "…", "size": 13924216 }
  },
  "dress": { "bubble": { "asset": "dress-bubble.dat", "sha256": "…", "size": 24530053 } }
}
```

native 发布仓使用 `GITHUB_TOKEN` 发布资产及提交 `latest.json`，工作流需要 `contents: write`；
`latest.json` 提交使用 `github-actions[bot]` 身份。私有源码的 ref 解析和拉取使用 `NT_HELPER_TOKEN`，
私仓分发入口使用 `RELEASE_DISPATCH_TOKEN` 触发公开构建仓。
独立资源仓只读取已发布的公开资产，使用自己的 `GITHUB_TOKEN` 发布，不需要拉取私有源码。

### 升级独立索引

WeQ 2.8+ 客户端使用 `weq-resource-feed` 里的 NTDR v2 装扮索引，由 `dress-resources` 的 **Release resource enhancements** 每 90 分钟自动跟进 `nt_helper` 的采集提交；如需立刻发版或调整最低 WeQ 版本，可手动运行该工作流（`packs=dress` 或 `both`，`dress_source` 可留空）。

若同步维护 2.7.x 兼容清单及仓内初始锚点（NTDR v1），按以下步骤操作：

1. 选择已验证的明确 native tag，在资源仓运行 `Release dress indexes`，填写 `native_tag`。
2. 资源工作流默认 `preflight_only=true`，仅获取和校验；关闭该选项才发布。两种模式都不会重爬或重新加密索引。
3. 资源发布后，使用同一 Release 的 `index-manifest.json` 更新 WeQ 固定清单，核对 `nativeCommit` 与 native 锚点一致。
4. 运行本地清单检查，再使用对应正式 addon 做真实下载和离线复用验收；后一个命令会联网，不接入普通离线单测。

```bash
node --input-type=module -e 'import { checkDressManifest } from "./scripts/dress-artifacts.mjs"; checkDressManifest(process.cwd());'
pnpm exec tsx scripts/check-dress-index.ts --addon /absolute/path/to/nt_helper.node
```

## WeQ 的 release 流水线

`.github/workflows/release.yml` 的五个平台桌面 job 在安装依赖后执行：

```yaml
- name: Fetch nt_helper native artifacts
  run: node scripts/fetch-native.mjs --require-fresh --require-authorization --verify
```

Web 发布矩阵改用 `--require-fresh --no-authorization --verify`，压缩包显式排除权限助手。
CI 的 Web 构建冒烟仍执行 `--require-fresh --verify`，不等同于桌面 release 的助手门禁。
桌面打包另在 `afterPack` / `afterSign` 校验实际包内双产物，详见[长期授权集成](long-term-authorization.md)。

每个 runner 只取自己平台那一份 native 与所需助手，不下载三份 `.dat`（**按 `native/pinned.json` 锚定的 tag**，
不是 latest）。`--require-fresh` 在剩余有效期不足 1/5 时失败，锚点过旧时会在
打包前终止，避免产出无法启动的安装包；`--verify` 在 runner 上真的 `require()` 一次
并跑 `getInitStatus()`，二进制有问题当场失败，而不是等用户装上才发现。

桌面发布还用包内组件在合成数据库上验证页检查续作、快修资格核验、流式重建和重建进度。
临时卷支持同卷克隆时执行实际快修，其余情况下核对组件能报告克隆不可用。

`pnpm native:fetch --write-pin` 会把二进制自报的 `builtAt` / `expiresAt` 一起写进
`native/pinned.json`；WeQ 的 Release 说明就取这两个值（不再单独跑构建去问）。

需要跑最新的 native 构建前，先把锚点升级（见上一节），否则 CI 打出来的仍是旧的那份。

## 增强包专用引擎

本地文字识别、语音转写及意图／画像的专用运行时不属于基础应用内置资源。Sharp、resvg 等日常依赖仍内置；增强包使用独立引擎目录，既不依赖用户机器编译，也不通过全局安装 Node 包加载。

- `scripts/prepare-enhancement-engines.mjs` 从目标构建机的冻结依赖准备 CPU 运行时，只收集匹配平台的 JS 加载文件、原生绑定、动态库及必要许可证；输出位于 `apps/desktop/.artifacts/enhancements/<平台>-<架构>/`。
- 构建前钩子生成该目标的 `manifest.json`，供打包验证和发布清单生成使用；运行时下载只采用在线发布清单及其已校验缓存，不读取本机生成的下载描述。独立压缩资产按兼容配方及内容身份命名，发布流程在实际加载检查通过后单独上传；本地生成不代表已经发布。
- 文字识别与意图／画像共用 ONNX 1.30.0；语音使用 Sherpa 1.13.3 及其配套运行库，不强行共用另一个 ONNX 版本。Laya 与分词组件随 ONNX 配方准备。平台矩阵按固定依赖包的实际二进制目录确定，而不是照抄上游通用说明。
- 运行时下载到 `enhancements/engines/`，校验完整压缩包哈希、每个文件的长度和哈希，拒绝归档中的未知文件及链接条目。匹配动态库的兼容别名通过本地硬链接复原，只计一次实际文件占用。
- macOS 原生文件在构建机完成 ad-hoc 签名后才计算哈希；不会在用户机器签名、编译或全局移除隔离属性。正常流式下载不从浏览器复制文件属性，下载后的实际加载仍由独立进程确认。
- OCR、语音和意图 worker 通过 `WEQ_ENHANCEMENT_RUNTIME` 定位专用模块。引擎的基础检查执行真实 ONNX CPU Identity 推理；能力包准备还加载所属模型并执行一次实际推理，最后才原子写入就绪回执。
- 四个包共用检查和安装设置，不再单独自动更新引擎；新资源校验与实际推理通过后才切换，切换等待已有推理完成。明确卸载状态持久化，共享引擎及自放 QWeQ 模型仍需的资源保留。候选引擎不因存在校验回执就提前接管业务。

原模型目录保留并复用，更新候选在 `models/.versions/` 准备，通过活动记录切换路径。OCR、语音与 Laya 共用 `ModelStore` 的下载及 Range 身份检查。装扮索引按版本准备、验证和重载，三类下载阶段更新同一个包任务；具体装扮素材清理仍保留索引。正式发布前还检查配套 native 的异步索引更新接口，不能用旧模块搭配新管理入口发布。

本地打包由 `scripts/package-desktop.mjs` 复用发布流程的精简 manifest，在临时 appDir 中仅克隆构建产物，不替换开发目录的 `package.json`，也不复制整个工作区或依赖树。`pnpm --filter @weq/desktop build:unpack` 使用同一路径。

可以分别验证资产和完整模型：

```bash
node scripts/prepare-enhancement-engines.mjs
node scripts/verify-enhancement-engines.mjs
node scripts/verify-enhancement-engines.mjs --models-root "$MODEL_ROOT"
```

验证脚本在临时用户目录走真实流式下载、安装及子进程推理，模型仅从指定目录读取，不访问 QQ 数据库。它关闭自己创建的 HTTP 服务和 worker，并清理临时安装。平台、Node 与 Electron 版本随回执输出；未运行过的平台不据此视为验证通过。

## 固定签名宿主与动态签名命令表

- **固定 Bot 宿主隔离**：`pnpm build:weqbot-host`（`scripts/build-weqbot-host.mjs`）使用 Node SEA 构建桌面固定 WeqBot 宿主，并在 `apps/desktop/.artifacts/weqbot-host-<platform>-<arch>.json` 写入源码提交与文件 SHA-256 绑定记录；macOS 另由 `scripts/sign-macos-weqbot-host.mjs` 校验绑定并完成签名，桌面打包前置阶段（`scripts/prepare-desktop-package.mjs`）核对预构建宿主绑定。打包后的固定工作进程统一经 `packages/native/src/fixed_worker.ts`（`fixedWorkerInvocation`）启动，仅允许白名单内的固定入口，不回落到外部 `node -e` 或任意脚本。
- **动态签名命令表采集**：`qq-version-watch.yml` 在提取新版 QQ `wrapper.node` 后调用 `node scripts/scan-qq-sign-list.mjs`（通过隔离工作进程 `scripts/scan-qq-sign-list-worker.mjs` 加载已校验的 pinned `nt_helper`，执行只读 `scanSignList`），不执行 `wrapper` 或计算签名，严格校验版本与排序后产出签名命令表；客户端运行时同步按当前 `wrapper.node` 切换或回退内置表（详见 [nt_helper.node 接口文档](nt-helper-interface.md) §6.2）。
