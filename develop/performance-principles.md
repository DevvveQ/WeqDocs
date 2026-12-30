# 性能原则

以下原则适用于 WeQ 桌面端、Web 端与共享服务层的热路径实现和性能排查，按需查阅。

## 变更传播与增量刷新

- 变更通知携带已知的会话、成员、字段或版本，仅刷新相关读取及派生结果。
- 未知变化先校准活动项，并合并低频对账。

## 前台工作边界与资源释放

- 让前台工作随可见范围或实际变化量增长。
- 保留等值对象引用，给查询输入、挂载数量、缓存与在途任务设置上限，离开时释放或取消无用工作。

## 任务拆分与主线程隔离

- 大任务拆成可让出的批次，重计算和持久化使用已有隔离手段。
- 主线程接收小进度与按需结果，高频媒体复用二进制通道。

### 主线程卸载与 Worker 分工

桌面主进程与渲染层按职责拆分独立 Worker，避免图像处理、压缩归档、本地 SQLite 与实时音视频编码阻塞事件循环：

| 入口 | 宿主侧 | 职责与边界 |
| --- | --- | --- |
| `apps/desktop/src/main/image_worker.ts` | 主进程子进程 | 基于 `sharp`（`concurrency(1)`）执行图片缩略图、格式转码、BMP 预览解码与 APNG 帧信息解析；打包态直接复用 `app.asar.unpacked/node_modules/sharp`，不重复打包 |
| `apps/desktop/src/main/compute_worker.ts`（构建产物 `computeWorker.mjs`） | 主进程 `worker_threads` | 按需启动、空闲自毁的统一计算线程，承载 `zxing-wasm` 二维码解码、ZIP 打包解压、聊天与正式归档序列化、HTML/ChatLab 渲染、原生 Proto 提取与哈希；严禁导入 `nt_helper.node`、`@weq/native` 或 `sharp` |
| `apps/desktop/src/main/aux_sqlite_worker.ts` | 主进程辅助 SQLite 线程 | 通过 `@weq/db/aux-sqlite-worker` 托管非主库辅助 SQLite 引擎（消息设备来源 `MessageDeviceSourceEngine`、表情回应事件 `ReactionEventEngine`、总览统计 `OverviewStatisticsEngine`） |
| `apps/desktop/src/renderer/src/lib/callAudio.worklet.js` | 渲染层 `AudioWorklet` | 静态纯 JS 模块（满足严格 `script-src 'self'` CSP），注册 `weq-call-capture`（16 kHz 单声道 20 ms / 320 采样 PCM16 切帧）与 `weq-call-playback`（按发言人维护 200 ms 有界环形缓冲混音）及约 15 Hz 响度汇报 |
| `apps/desktop/src/renderer/src/lib/videoCapture.worker.ts` | 渲染层 Web Worker | 使用 `OffscreenCanvas` 承担 `drawImage`、`rgbaToI420` 转换及群通话双分辨率缩放，主线程仅转移零拷贝 `VideoFrame` / `ImageBitmap` |

## 基准对照与长尾排查

- 用相同数据、操作和可重复并发负载对照热路径。
- 先核对采样基线和实际运行版本，再看输入、切会话和滚动的长尾，分开记录排队与执行、实机与夹具。
