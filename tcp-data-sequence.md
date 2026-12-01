# TCP 数据通路时序

> 一条连接从 SYN 到双向中继；出向背压 + 回程直通 + 窗口闸门。

```mermaid
sequenceDiagram
  autonumber
  participant B as 客户端（浏览器）
  participant T as TcpStateMachine
  participant S as Socks5ProxyServer
  participant J as JschSshClient
  participant R as SSH 远端
  participant W as TunWriter

  B->>T: SYN
  T->>B: SYN-ACK（MSS + 可选 WS 回显）
  T->>S: forwardThroughLocalSocks（本地 SOCKS5）
  S->>S: 握手 + 认证（2s）
  S->>J: CONNECT 请求
  J->>R: createDirectChannel（9s 总预算 / 3s 单候选）
  R-->>J: 通道就绪
  J-->>S: 通道
  S-->>T: 成功应答（0x00）
  Note over S,T: 先置 Relaying + 放开 OP_READ，再写应答
  B->>S: 上行数据
  S->>J: Channel(128) → writer（挂起，不占线程）
  J->>R: SSH 数据
  R-->>S: 回程数据
  S->>T: TUN 回调（zero-copy 视图）
  T->>T: awaitFlowCapacity（窗口闸门）
  T->>W: writeBlockingBatch（≤64 段）
  W->>B: TUN 回程段
  B->>T: ACK（推进 clientAck）
  T->>T: 唤醒闸门
  Note over B,T: 客户端 FIN → 回 ACK（覆盖 FIN 序号）
  Note over S,T: 远端 clean EOF → 排空回程 → FIN+ACK；<br/>会话丢失 → RST（SESSION_LOST 单独计数）
```

关键点：

- 回程不绕本地 SOCKS 往返：`registerTunCallback(clientPort)` 后直写 TUN。
- `pendingReturn` 在 SYN-ACK 未写出/flush 期间承接回程；溢出必须计数上报。
- 每段回程 1 次分配 + 1 次拷贝；IPv6 段上限 1440，IPv4 1460。
- 关闭包与 `serverSeq` 推进共用 `downlinkLock`，防止 FIN/RST 抢在更早数据前写出。
