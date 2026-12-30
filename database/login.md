# login.db — 登录账号列表

`login.db` 是**账号级全局库**（不属于任何单个账号目录）：
QQ 在这台机器上登录过的所有账号的快照列表，是 WeQ 列出本地账号的首要数据源。

对应 WeQ 解析实现：

| 文件 | 职责 |
| ---- | ---- |
| `packages/native`（Rust `nt_helper`） | `decryptLoginDb`：解密 + 解析出行 |
| `packages/service/src/bootstrap/login_db.ts` | `LOGIN_DB_KEY` 固定密钥、逐库探测和按 uin 合并 |
| `packages/service/src/account/login_account_tool.ts` | `LoginAccountToolService`：直接 SQL 读写 `login_table`（列账号、清快登 A1、删记录） |
| `packages/service/src/account/db_decrypt.ts` | `isLoginDb` 判定与解密导出 |
| `packages/service/src/bootstrap/win32_detect.ts` | 多路径合并的账号列表装配 |

---

## 一、定位与特殊性

和账号库相比，login.db 有三个特殊点：

1. **位置在全局目录，不在账号目录**：
   - Windows：`<TencentFiles>/nt_qq/global/nt_db/login.db`（单处）；
   - Linux / macOS：**两处**且都算数 ——
     `<root>/global/nt_db/login.db`（主，较大）+ `<root>/nt_qq/global/nt_db/login.db`
     （辅，较小），WeQ 按优先级合并去重（`findLoginDbs`）；
2. **SQLCipher 密钥是写死的常量**，不随账号变：
   `LOGIN_DB_KEY` 定义在 `bootstrap/login_db.ts`，解密导出复用该常量。
   加密参数（pageHmac/kdfHmac 算法）仍需 `testDatabaseKey` 探测；
3. **读取与管理双路径**：账号发现走 Rust 的 `decryptLoginDb(path, algo)`
   （实现在 `nt_helper/src/detect/login_db.rs`）直接返回行对象；登录账号管理工具
   （`LoginAccountToolService`）及数据库浏览器则通过 `executeSqlWithKey` / `executeSqlWriteWithKey`
   直接读写 `login_table`。

自动发现只读取 `login.db`，不做端口探测。
各候选库按优先级解密并合并；全部缺失或解密失败时返回空列表，不会为了枚举账号启动 QQ。
这不表示已保存的 WeQ 账号配置或手动导入的静态来源会被删除。

## 二、`login_table` 与行结构（`LoginAccount`）

核心表名为 `login_table`，每行 = 一个在这台机器登录过的账号：

| 列 | 字段 | 类型 | 含义 |
| -- | ---- | ---- | ---- |
| 1000 | `uin` | INTEGER (PK) / string | QQ 号 |
| 1001 | `uid` | TEXT / string | 长 uid（协议路由用，即账号目录名派生所用的 uid） |
| 1002 | `avatarUrl` | TEXT / string | 缓存的头像 CDN URL（可能已 404） |
| 1007 | `userName` | TEXT / string | 账号设置的显示名 |
| 1004 | `a1Key` | BLOB / string | A1 凭据缓存（可能为空或 NULL） |
| 1008 | `lastLoginAt` | INTEGER / number | 最后登录时间，unix 秒；从没登录成功过为 0 |

> `a1Key` 可能为空或过期；读到账号行不等于快速登录凭据可用，不在日志或反馈中附上它。

## 三、WeQ 的用法

- **账号发现**：解出全部行 → 去重合并 → 对每个 uin 推导账号目录
  （`nt_qq_<md5(md5(uid) + "nt_kernel")>` 规则，见静态账号密钥推导）；
- **登录历史**：`lastLoginAt` 用于排序/展示；
- **账号清理（写库）**：`LoginAccountToolService` 在无 QQ 进程运行时通过 `executeSqlWriteWithKey`
  执行移除快登（`UPDATE login_table SET "1004" = NULL WHERE "1000" = ?`）或删除登录记录
  （`DELETE FROM login_table WHERE "1000" = ?`），不动账号聊天数据目录；
- **db_explorer**：`login.db` 也在数据库浏览器可开清单里（`isLoginDb` 命中即用固定密钥），
  密钥不对时明确报「login.db 密钥不正确」；
- **导出解密**：`fastDecryptDatabase` 清单里 login 是独立一类（kind `'login'`）。

---

[← 返回数据库分析](index.md)
