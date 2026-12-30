# 测试约定

## 日常开发选择最小充分验证

验证用于解决本次改动的具体不确定性，不按提交类型凑检查项。开始时先看行为是否变化、
影响哪些调用方、已有测试是否覆盖，再选成本最低且能判断结果的方式；不要求为每次修复新增测试。

| 改动 | 日常默认 | 何时扩展 |
|---|---|---|
| 文案、图标、局部样式、重复展示／入口增删、普通文档 | 检查差异、引用及受影响内容；不新增自动化 | 只有换行、遮挡、焦点、布局等无法从源码判断时，查看对应界面 |
| 局部逻辑、简单映射、已有流程的小修复 | 优先复用相关已有用例；无值得长期维护的行为断言时不另建测试 | 现有覆盖缺失且错误可能反复出现时，在同领域用例中补充 |
| 数据写入／迁移、SQL、协议、并发、状态机、失败恢复、共享契约 | 对真实行为和关键失败分支补足针对性回归 | 跨模块影响、实际失败或尚未解决的具体风险需要时，扩大检查范围 |
| 构建、打包、平台集成 | 验证受影响的入口或平台 | 只有改到平台专有行为才启动对应模拟器／设备，不默认跨平台重建 |

- **不强制测试先行。** 复杂、易复发的 bug 可先写最小失败用例；明确的小问题可直接修复，
  不为满足流程专门创建测试框架、夹具或一次性浏览器工程。
- **不叠加重复证据。** 单测、类型检查、构建、浏览器、设计扫描和文档检查不是每次都要跑的清单。
  同一个属性已被低成本方式确认，不再换一层重复断言；确有不同风险时才组合使用。
- **浏览器按需。** 真实绘制、布局、滚动、焦点或输入交互问题才需要相应的渲染验证；
  优先复用已有页面／夹具和浏览器，不为图标或措辞变化另写脚本。不默认枚举宽度 × 主题 × 背景 × 平台；
  选择与问题有关的代表状态，只有更改共用样式或发现差异时才扩展。
- **命令范围和任务一致。** 优先指定用例／文件，其次相关模块；只有明确需要才跑整包或全仓。
  工作区含其他任务时，`test:changed` 会包含那些改动，不能当作本任务选择器。
  lint／格式化只处理本次文件；类型或接口有变化再选对应类型检查。
- **有充分证据就停止。** 不再为「更放心」补跑一层检查；新失败或未解决的具体问题才继续。
  报告简述实际验证与有关缺项即可，不为写验收回执增加验证。普通文字修改不默认构建文档站或扫描历史全库。
- **自动化保护行为，不冻结实现。** 优先复用或扩展已有用例，不另建平行脚本；
  不为固定措辞、CSS 类名、DOM 形状或源码包含／不包含某字符串单独建立长期测试。
  重复、过时、只锁实现的断言可在核对调用与覆盖后移除；不要为了通过失败检查而删测试。

这些约定不缩减 CI 的执行范围，也不取消协议黄金样本、真实 SQLite 查询、迁移反例及失败恢复等高价值覆盖。
新增测试文件应确有独立夹具、模块隔离或可维护性需要；永久保留浏览器脚本应有可重复出现的渲染／交互风险。

| 层 | 位置 | 要真 QQ 吗 | 进 CI 吗 | 干什么用 |
|---|---|---|---|---|
| **单测** | `packages/*/test/*.test.ts`、`apps/desktop/test/*.test.ts` | 否 | ✅ 全量分片，见下文 | 离线、可重复、有断言 |

---

## 单测 `test/`

vitest 跑，**不许碰 QQ 数据库、不许联网**。各 Vitest 包声明 `test: vitest run`；
Web 服务端使用 `tsx` 执行离线断言。数据用抓包/dump 出来的黄金样本硬编码在文件里；
需要 DB 行为的用 `@weq/testkit` 的 `createSqliteStub()`（node:sqlite 假绑定）对
**明文 SQLite 夹具**跑真的 src 代码路径。

```bash
pnpm test                        # 全量收集失败，包并发 2、每包最多 2 个 worker
pnpm test:fail-fast              # 本地全量范围，首个失败后尽早停止排队测试
pnpm test:changed                # 全工作区 Git 改动相关；Web 仍跑完整服务端断言，不是本任务选择器
pnpm --filter @weq/codec test     # 单个包
pnpm --filter @weq/codec test:watch
pnpm --filter @weq/desktop test   # 桌面端主/渲染进程的纯逻辑单测
pnpm --filter @weq/desktop exec vitest run test/startup_settings.test.ts # 指定已有文件
```

`apps/desktop` 的单测默认跑在 **happy-dom** 环境（`apps/desktop/vitest.config.ts`），
因为渲染进程的投影器直接吃 `DOMParser`。不依赖 DOM 的主进程、协议边界和纯逻辑测试，
在文件第一行声明 `// @vitest-environment node`，避免逐文件初始化浏览器模拟环境。
环境以实际调用路径为准，不能仅凭文件名判定；间接使用 DOM 的解析器仍保留 happy-dom。
桌面端使用线程池，保留 Vitest 默认的逐文件隔离，不共享 mock 和模块状态。

`test:changed` 适用于工作区改动范围与本次目标一致的情况，不作为日常必跑步骤，也不替代 CI 全量范围；可在对应包运行
`pnpm --filter @weq/desktop test --changed=dev` 指定对比基准。
`ci:local` 默认继续汇总各步骤，`ci:local --fail-fast` 同时启用单测内部的失败即停。
各包单测直接读取工作区源码，不依赖其他包预先构建；根入口不按包依赖排序，
避免无谓串行等待，以及上游测试失败后下游测试未执行。完整模式还会继续运行其余包。

不打标签时，可在 GitHub Actions 的 `Release` 工作流中选中已同步的候选分支，启用
`package_candidate`（可选同时启用 `all_platforms` 并行预检五平台桌面和独立 Web）。默认对该提交运行完整 CI 和 Windows 安装包构建，用包内的 native 和进程验证数据库维护流程，
并核对发布索引的签名密钥，不创建、上传或公开 Release。正式打包与发布仍由标签触发。

## CI 分片

Actions 将 desktop 拆为 4 片，使用 Vitest 的 `--shard=i/4 --pool=forks --maxWorkers=4`；
service 在独立任务中整包运行（`--maxWorkers=4`，不拆分）；其余包（包括 Web 服务端断言）在 `core` 任务中完整运行。
desktop 的自定义 sequencer 按文件成本从高到低，把文件放入当前总成本最低的一片，
每片内也先执行高成本文件。不指定 `--shard` 的本地运行
仍使用 Vitest 默认排序。
不减少测试范围、不关闭文件隔离、不重试掩盖失败。矩阵不因某片失败取消其余片，
最终由稳定名称 `test` 汇总门禁检查全部任务；失败、取消或意外跳过均不能通过。
本地 `pnpm test` / `test:fail-fast` 保持原有的低资源入口，不启动多片并发。

可单独复现某片：

```bash
pnpm --filter @weq/desktop test --shard=1/4 --pool=forks --maxWorkers=4
pnpm --filter @weq/service test --maxWorkers=4
node --test scripts/test-ci.test.mjs
```

每片输出用例 JSON 报告和 `test-timings.json` 文件成本报告，保存 7 天，
Actions 步骤摘要列出失败文件及用例执行时间最长的文件。
报告中的文件起止时间不等于整个分片耗时；验收 2～3 分钟目标时，以实际 Actions
完整运行的墙钟耗时为准，同时检查排队和依赖安装，不用本机分片时间直接宣称达标。

desktop 的成本基线在 `apps/desktop/test/ci-timings.json`，单位为毫秒，
包含 worker 准备、环境初始化、模块收集、setup 和用例执行，不能只用用例时间替代。
所有 runner 读取同一份已提交基线，保证分配一致；新增文件使用已知成本的中位数，
删除文件的旧记录不参与分配，不因缺少记录跳过测试。成本总和不是并行运行的墙钟时间。
初始基线来自本机双 worker 实测，跨平台表现需以 Linux Actions 为准。
其中两个仅 macOS 执行的原生测试不记录本机成本，仍完整参与分片，
用中位数估计它们在 Linux 上的收集成本，避免原生签名等开销影响 Linux 的分配。

更新基线时，在空闲环境运行完整 desktop 测试并输出成本报告，确认测试结果和覆盖范围后，
用报告替换基线并重新运行 `node --test scripts/test-ci.test.mjs`；也可合并同一提交所有
desktop 分片的 `test-timings.json` 中的 `files`，不能只取某一片当完整基线。

```bash
mkdir -p tmp
WEQ_TEST_TIMINGS="$PWD/tmp/desktop-timings.json" pnpm --filter @weq/desktop test \
  --maxWorkers=2 --reporter=default \
  --reporter=../../scripts/test-timing-reporter.mjs
```

## CI 类型检查

类型检查（TypeScript 7 / `tsgo`）将四组检查合并在单个 `ubuntu-latest` runner 内顺序执行：桌面主进程（`typecheck:node`）、桌面渲染（`typecheck:web`）、Web 服务端、`packages/*`，由稳定任务名 `typecheck` 报告结果。根目录 `pnpm typecheck` 保留原来的本地入口。

CI 仅缓存 `apps/web/*.tsbuildinfo` 与 `packages/*/*.tsbuildinfo` 编译图（desktop 两个配置在 TypeScript 7 下全量检查更快，已关闭 `incremental`），不缓存通过结论，每次仍执行全部四组 `tsc --noEmit`。
缓存按系统、架构、Node 版本、锁文件、workspace 清单和 TS 配置隔离，
每个提交保存一份，通过同配置前缀复用上一轮状态。缓存缺失时执行正常冷检查，
源码变化由 TypeScript 增量失效机制重新检查；编排测试还实际编译依赖变化、文件删除和
编译选项收紧的反例，避免缓存掩盖错误。

## 样式浏览器回归

以下是已有可选工具的目录，不是每次 UI 修改的验收清单。按上面的日常验证规则选择相关入口；
脚本内的历史场景矩阵不要求在每次局部修改时完整重跑，也不构成新增同类脚本的理由。

`apps/desktop/test/browser/run-style-consistency.mjs` 使用真实渲染组件和样式、合成数据及
离线 tRPC 替身，阻止外部网络请求；验证消息卡片、灰条、闪传选择框、群精华和空间/频道入口。
覆盖深浅模式、跟随系统、自定义主题色、六种背景及桌面/窄屏，检查实际计算样式、对比度、
标题栏作用域和横向溢出。此项需按需手动运行，不属于 Vitest 门禁。

```bash
node apps/desktop/test/browser/run-style-consistency.mjs
```

联系人关系回归使用 `node apps/desktop/test/browser/run-contact-relationship.mjs`，验证真实名片、列表和搜索结果的关系标识、长名称布局与主题取色，覆盖深浅色／跟随系统、六种背景和桌面／窄屏。沿用上述 Playwright 与浏览器路径变量，可用 `WEQ_RELATIONSHIP_ARTIFACTS` 指定截图目录；测试仅使用合成联系人，不连接 QQ。

Playwright 由根 workspace 精确锁定版本，不依赖 Codex 或其他外部工具的运行库。
首次安装依赖后，按需准备对应浏览器；已有匹配缓存会直接复用，不重复下载：

```bash
pnpm browser:install             # 准备锁定版本的 Chromium 和 WebKit
pnpm browser:check               # 逐一启动两种引擎，创建 context/page 并检查页面内容
pnpm browser:check webkit        # 只检查本次需要的引擎
```

依赖升级后重新运行准备命令；只需一种引擎时可运行 `pnpm exec playwright install chromium`
或 `pnpm exec playwright install webkit`。Linux 缺少系统依赖时，使用 Playwright 的
`install --with-deps`。不要把其他 revision 的浏览器可执行文件强行交给当前运行库。

`scripts/browser-runtime.mjs` 提供共用 `launchBrowser(name)`，供 Remote 启动、后台加载和
手机页面退出夹具使用；这些入口始终使用项目运行库与配套引擎，不读取旧的
`WEQ_PLAYWRIGHT_IMPORT`、`WEQ_*_EXECUTABLE` 路径覆盖。启动日志包含实际版本、引擎路径，
环境检查失败带有 `[browser:environment]` 标签。其余旧脚本默认同样解析项目依赖，
但仍保留各自的路径覆盖兼容逻辑，运行前应取消历史手工设置的路径变量。

`WEQ_STYLE_ARTIFACTS` 可指定样式检查的截图目录。
脚本结束后关闭自己创建的浏览器和测试服务，不使用真实 QQ 数据。

桌面竖屏回归使用 `node apps/desktop/test/browser/run-desktop-portrait.mjs`，挂载真实
`ChatShell`、标题栏和会话控制器，覆盖 360/440/600/760/800/1180px、最小窗口高度、
四套组件风格及深浅主题，检查单栏切换、正文宽度、返回列表、主页及底部导航。
单栏直接使用 Remote 的 `MobileWebNavigation` 与 `mobile-web.css`，不加载独立桌面竖屏样式；
检查底栏导航、宽窄切换后的草稿保留，以及桌面原生窗口栏的空间预留。
设置 `WEQ_PORTRAIT_TARGET=web` 可用相同夹具检查 Remote/Web 构建，
`WEQ_PORTRAIT_NATIVE=1` 模拟 macOS 原生窗口按钮的预加载接口（不冒称真实系统按钮验收）。
桌面模式夹具只从 `styles/index.css` 加载模板样式，不再单独重复引入 `im-template/styles.css`，
避免后加载的模板规则掩盖真实入口中的桌面覆盖规则。沿用上述 Playwright 与浏览器路径变量，
`WEQ_PORTRAIT_ARTIFACTS` 可指定截图目录。

消息装扮加载回归使用 `node apps/desktop/test/browser/run-decoration-readiness.mjs`，复用真实消息装扮 Hook 与聊天样式。覆盖 390/1200px、深浅主题及双方消息：延迟字体与未缓存底图时消息始终可见；让图片预解码永不完成，检查 48 行首次提交就应用本地气泡，截图像素中确实出现底图，并报告与未缓存场景的首次提交耗时。沿用上述 Playwright 与浏览器路径变量，可用 `WEQ_DECORATION_ARTIFACTS` 指定截图目录。脚本只在这个故意挂起字体的夹具中跳过 Playwright 截图前的字体等待。资源来自合成 PNG 和仓库已有字体，不连接 QQ。

同一脚本还覆盖字体已加载后卸载所有消息、再在屏幕外挂载历史行并滚入：断言历史行首次提交已带字体、字体请求不重复，滚动后的实际文字截图像素与已加载消息一致。单测补充可见性回调尚未到达、离屏返回、版本变更、失败及迟到加载、闲置缓存上限和淘汰、文档隔离，以及保留字体时动画帧仍释放。

组件风格与独立密度使用 `node apps/desktop/test/browser/run-component-appearance.mjs`，
覆盖 QQ NT 默认与简约／立体风格、两种密度、深浅色、六种背景和桌面／窄屏，检查简约保留基础控件形态、三个风格并排展示，以及键盘选择、刷新恢复、
跟随系统和真实会话虚拟列表行高。立体风格额外检查分段选项、功能页导航和搜索框、任务浮层、提示框，以及真实 ChatPane 的消息气泡、头像与主导航；整页模式不继承弹窗外框和阴影。Playwright 与浏览器路径沿用上述变量，
截图目录由 `WEQ_APPEARANCE_ARTIFACTS` 指定；可加 `--quick` 仅检查桌面和最窄视口的纯净背景（保留深浅色）。

会话进入与下沿保持回归使用真实 ChatPane 和意图感知组件，合成延迟结果，覆盖短列表与
虚拟长列表、深浅色、桌面与窄屏、自动跟随开关、异步增高和窗口缩小；主动向上滚动后
必须保留阅读锚点。Playwright 与浏览器路径沿用上面的环境变量。

```bash
node apps/desktop/test/browser/run-conversation-entry.mjs
```

HTML 导出图片比例可运行 `node apps/desktop/test/browser/run-export-image-ratio.mjs` 回归，覆盖聊天图片、说明文字、表情、转发、Markdown、空间单图/多图以及桌面/窄屏与深浅色；仅使用内联合成图片，不联网、不读取 QQ。Playwright 与浏览器路径沿用上面的环境变量，`WEQ_IMAGE_RATIO_ARTIFACTS` 可指定截图目录。

## 原生文本编辑菜单

`node scripts/smoke-edit-context-menu.mjs` 使用当前安装的 Electron 启动独立离线测试窗口，
覆盖普通、搜索、密码、数字、多行及富文本输入框的真实右键事件，只读输入框和消息区互不接管，
并检查原生复制/剪切命令的 DOM 事件、文本撤销/重做/全选/删除及深浅色系统菜单。粘贴入口与状态由单测检查，
不依赖用户当前剪贴板内容执行原生粘贴。测试不连接 QQ，
不使用真实应用资料，拦截剪贴板事件以避免读写用户剪贴板；完成后关闭测试进程并删除临时资料。

## 合并与夹具

- 同领域、同依赖且没有模块 mock 的小测试可合并成一个文件，各自的 `describe` 保留局部夹具和 hook 作用域，减少重复 worker 启动和依赖加载。
- 不合并具有不同 `vi.mock` / `vi.hoisted` 契约的文件，避免 mock 提升后互相污染；不关闭隔离来提速。
- 同一设置面板中独立开关的默认值、保存、恢复、失败和禁用检查可按阶段共享挂载；断言携带开关名称，接口映射仍逐项校验。不同生命周期、异步竞争和安全边界继续单独测试。
- 配置持久化夹具复用 `packages/service/test/support/user_config.ts`：每个测试创建独立临时目录，结束后清理；旧配置通过原始 JSON 输入，不调用规范化函数生成预期值。
- 保留协议黄金样本、真实 SQLite 查询、迁移反例和失败恢复等独立价值；清理重复或仅锁定实现的断言按前述维护规则处理，不以缩短超时、放宽断言或跳过失败掩盖问题。

编写单测时注意两条边界：

- **断言别复制常量的字面量**。早期测试曾把 QQ 版本号写死成 `'8.8.17.5770'`，
  src 里升到 `9.3.5.37250` 后测试就成了假警报。要断言就 import 那个常量。
- **拿「未声明字段」举例时挑个远离已用区间的 tag**。`registry.test.ts` 曾用 tag 47608 当
  未知字段，后来 47608 被建模成 `surpriseId`，测试就炸了。

---

[← 返回开发者入口](index.md)
