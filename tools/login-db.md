# login.db 在线检查

`login.db` 是 QQ 的账号列表库，WeQ 打开启动页时读的就是它。它比消息库小得多，但**布局和
密钥来源跟消息库不一样**，也是「为什么我的号没出现在启动页」这类问题的第一现场。

<LoginDbInspector />

## 这两个值决定一切

| 值 | Android / iOS | 桌面端 |
| --- | --- | --- |
| 文件布局 | 页前有 1024 字节私有头 | 同样有 |
| 密钥 | 固定预登录密钥 `LOGIN_DB_KEY` | 同左（全局固定预登录密钥，无需扫内存） |
| 算法组合 | 页 / KDF HMAC 需按文件探测 | 页 / KDF HMAC 需按文件探测 |

## 在 WeQ 里读

针对本机的 `login.db`，直接用固定预登录密钥 `LOGIN_DB_KEY` 探测算法后走原生模块即可，不用自己解密：

```ts
// LOGIN_DB_KEY 由 @weq/service 导出，为 login.db 固定预登录密钥
const algo = await nt.testDatabaseKey(loginDbPath, LOGIN_DB_KEY); // 先探测算法组合
if (algo.success) {
  const accounts = nt.decryptLoginDb(loginDbPath, {
    pageHmacAlgorithm: algo.pageHmacAlgorithm,
    kdfHmacAlgorithm: algo.kdfHmacAlgorithm,
  });
  // accounts: uin / uid / avatarUrl / userName / a1Key / lastLoginAt
}
```

`decryptLoginDb` 走的是 offset VFS：**不产出明文文件**，读出来的就是 `login_table` 的行。
需要固定布局的明文库时，才用 `fastDecryptDatabase` / `safeDecryptDatabase`。

::: info

Linux / macOS 上的 `login.db` 有两份：

- `<数据根>/global/nt_db/login.db`（主，较大）
- `<数据根>/nt_qq/global/nt_db/login.db`（备，较小）

WeQ 两份都读，合并时优先主库。只读一份会出现「号少了几个」的现象。

:::

## 相关

- [login.db 表结构](/database/login) —— `login_table` 的列
- [凭据管理](/guide/wonderful-tools) —— 密钥扫描、其它设备密钥
- [数据库解密流程](/develop/principles/db-decrypt)
