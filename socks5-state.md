# SOCKS5 连接状态机

> `Socks5ProxyServer` 的 NIO eventLoop + 连接级状态；出向 Channel 背压、回程直通。

```mermaid
stateDiagram-v2
  [*] --> Handshake
  Handshake --> Auth: 方法协商（仅 0x02 用户名密码）
  Handshake --> Closed: 不支持的方法 / 超时
  Auth --> Connecting: 认证通过 + CONNECT 请求
  Auth --> Closed: 凭据错误
  Connecting --> Relaying: SSH 通道就绪 + 成功应答
  Connecting --> Closed: 建连失败 / 超时 / 线程池饱和
  Relaying --> Closed: RST / 异常 / 本栈断开 / 会话丢失
  Relaying --> Draining: 远端 clean EOF
  Draining --> Closed: 回程队列排空后关闭
```

关键点：

- **Connecting 窗口**：置 `Connecting` 后立刻 `suspendLocalRead()`，客户端上行留在内核接收缓冲
  （TCP 反向背压）；`onTargetConnected` **先**置 `Relaying` + 放开 `OP_READ`，**再**写成功应答。
  顺序反了会让“发完请求就等”的连接永久卡住。
- **出向背压**：Channel（容量 128）+ 连接级单槽；`trySend` 失败时暂停 `OP_READ`；
  `enqueueData` 与 `enqueuePreconnectedData` 的竞态由 `backpressureLock` 保护。
- **回程**：注册 TUN 回调后直写 `TcpStateMachine`（跳过本地 SOCKS 往返）；
  远端 EOF 通过 `TargetEof`（`REMOTE_CLEAN` / `SESSION_LOST` / `LOCAL_ABORT`）上报。
- **关闭**：clean EOF 先 `closeWhenReturnFlushed()`，排空回程再关；RST/异常直接关。
- **超时预算**：本地 SOCKS 握手 2s；CONNECT 等 SSH 建通道 15s；`SshIoDispatcher.isSaturated()`
  在建连前拒绝（0x05），避免 CallerRuns 冻结 eventLoop。
