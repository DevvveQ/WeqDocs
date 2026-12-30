# 图文 Ark 卡片发送（OIDB 0xdc2_34）

当前 WeQ 仅在 **Windows（`win32`）** 开放此专用发送路径（包括群反馈的 Issue／PR 卡片），Linux 与 macOS 受平台下发规则限制而禁用（见 `apps/desktop/src/shared/qq_action_availability.ts`）。对应 MCP 工具已移除。

> 实现：`vendor/weqbot/packages/protocol/src/oidb/misc/send-tuwen-ark.ts`（协议层）、
> `packages/service/src/account/flash_transfer.ts`（`sendTuwenArk` / `sendTuwenArkToGroup`）。
>
> 走这条路的调用方：群反馈的 GitHub issue/PR 卡片（`group_feedback.submitIssueArk`）与
> 输入框 Ark 面板的**「图文」**（`account.sendTuwenArk`）。面板的「自定义 JSON」仍是
> 客户端拼 JSON 当 `lightApp` 发（`account.sendArkCard`），与这条协议不是一回事。

## 一、它是什么

`0xdc2_34` 是一条 **IM 发送协议**：构造一张「自定义图文卡片」（标题 + 描述 + 摘要
+ 跳转链接 + 预览图）直接下发到私聊或群聊。请求形状由 Android QQ 9.3.25 抓包 RE 得到
（见源文件头注释），固定字段：

```
appInfo: { appId: 100446242, field2: 1, field3: 0, field5: {field1: 1},
           targetId, content: { flag: 1, title, desc, summary, jumpUrl, previewUrl } }
meta:    { peerType, targetId }        # peerType: 0 = C2C, 1 = 群聊
```

`peerType` / `field3` / `previewUrl` 是 `pb_optional`，**0 / 空值也必须上 wire**，否则
服务端按字段缺失处理。

## 二、响应不是「空 ack」——必须检查业务错误码

这条协议**没有 message_id**（因此无法撤回 / 设精华），但它同样**不是**只有
`errorCode=0` 的空 ack：

服务端把「消息下发结果」放在 **body 的 `result`（tag 1）** 里，而 OIDB **外层**
`errorCode` 即使在下发失败时也仍然是 `0`。只看 OIDB 外层 retCode 会把「服务端拒绝下发」当成「发送成功」（静默假成功）。

WeQ 的实现把 `result` 里的业务错误码解出来并向上返回：

```ts
const result = await SendTuwenArk.invoke(nt, pid, params);
if (result.errorCode !== 0) {
  // 服务端拒绝：result.errorCode / result.errorMessage / result.detail
}
```

`SendTuwenArk.deserialize` 解出的字段：

| tag | 字段 | 说明 |
| --- | ---- | ---- |
| `result.4` | `errorCode` | 0 = 已下发；非 0 = 服务端拒绝 |
| `result.5` | `errorMessage` | 服务端英文描述，如 `imagent service_error:319_...` |
| `result.6.1` | `detail.message` | 中文文案，如 `消息下发失败(错误码:901501)` |
| `result.6.6` | `detail.source` | 错误来源，如 `imagent error` |

IPC 入口 `account.sendTuwenArk` 与 `group_feedback.submitIssueArk` 同样据此透出
`{ ok: false, errorCode, errMsg, hint }`，不将服务端拒绝误报为成功。

## 三、平台限制：Linux / macOS 发不出去

**现状**：只有 Windows 版 QQ 的 imagent 下发规则接受此 `appId`；在 Linux 与 macOS NTQQ 上，这条协议会被服务端拒绝：

```
errorCode = 901501
errorMessage = imagent service_error:319_[oidb] rule type not match appid
detail.message = 消息下发失败(错误码:901501)
```

**原因**：`appId = 100446242` 在非 Windows 端 imagent 的下发规则（rule type）里未登记，
`rule type not match appid` 表示该 `appId` 不属于当前平台的下发规则。WeQ 因此通过
`qqActionUnavailableOn('sendTuwenArk', process.platform)` 仅在 `win32` 放行，非 Windows 端直接提示仅支持 Windows 版 QQ。

> 要在 Linux / macOS 上补齐支持，需要先确认对应端 imagent 接受的 `appId` / `rule type`，
> 再将 `AppInfo` 与 `content` 的字段对齐到那条规则。

**后续方向**：

1. 抓一次 **Linux / macOS 端自身成功发出的** 图文卡片（同协议 `0xdc2_34`），比对
   `appId` / `field2` / `field3` / `field5` / `content` 的实际取值；
2. 若对应端不走 `0xdc2_34`（例如改走 `0x93d7` 闪传或 markdown 卡片），就在
   `vendor/weqbot/packages/protocol` 里补对应协议，而不是硬套不兼容的 `appId`。

## 四、MCP 状态

早期的 `send_tuwen_ark` MCP 工具已从 `apps/desktop/src/main/mcp/tools.ts` 与
`tool_permissions.ts` 移除；当前仅保留桌面／Web 界面的 Windows 专用 IPC 路径。

---

[← 返回开发者入口](index.md)
