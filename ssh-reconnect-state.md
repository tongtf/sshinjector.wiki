# SSH 会话池与重连

> 每出口一个 `JschSshClient`；池大小 3，会话共享；keepAlive 与往返探活独立。

```mermaid
flowchart TD
  START["connect(config)"] --> POOL{"池中健康会话?"}
  POOL -- 有 --> USE["createDirectChannel<br/>预算 9s / 单候选 3s"]
  POOL -- 无 --> CREATE["建立 3 条 SSH 会话"]
  CREATE --> OK{"至少 1 条成功?"}
  OK -- 是 --> USE
  OK -- 否 --> FAIL["池失败<br/>health=Failed"]
  USE --> CH{"通道打开?"}
  CH -- 是 --> RELAY["交给 Socks5ProxyServer 中继"]
  CH -- 否 --> REJECT["SOCKS rep=5 / 返回失败"]
  FAIL --> DEBOUNCE["10s 退避<br/>POOL_FAIL_RECONNECT_BACKOFF_MS"]
  DEBOUNCE --> RECONNECT["SshVpnService.autoReconnect<br/>disconnect(forReconnect=true) + 重建"]
  RECONNECT --> CREATE
```

要点（详见 `AGENTS.md`）：

- **keepAlive = 0 表示关闭**：`intervalSeconds <= 0` 不启动协程（不要 `delay(0)` 忙循环）。
- **往返探活**：`verifySessionRoundTrip` 三态（OK / UNAVAILABLE / FAILED）；`UNAVAILABLE`
  （exec 受限但 socket 可写）**不判死会话**，避免 OpenWrt/dropbear 一次正常失败导致整池雪崩。
- **通道预算两层**：总预算 9s + 单候选份额 3s；只留总预算会让首个坏候选吃满 9s。
- **开通道超时的会话后置 30s**：否则“越坏越优先”，同一个坏会话反复烧光预算。
- **网络切换**：不经过 `Disconnected`；`autoReconnect` 走 `connectMutex`，与 connect/disconnect 串行。
- **会话池全失败**：由 `checkPoolHealth` 触发 `SshVpnService.autoReconnect`；10s 退避防死循环。
