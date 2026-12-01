# VPN 启动时序

> 连接建立调用链：UI → VpnService → VpnController → 隧道插件 → 远端。

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户 / MainViewModel
  participant S as SshVpnService
  participant C as VpnController
  participant T as TunnelManager
  participant J as JschSshClient
  participant P as Socks5ProxyServer
  participant H as HealthMonitor

  U->>S: connect(serverId)
  S->>S: connectMutex.lock
  S->>C: reportConnectStage(LOAD)
  C->>C: 读取 ServerConfig / 合并全局设置 / 白名单 / 档位 / 多出口快照
  S->>C: reportConnectStage(TUN)
  C->>S: establishVpnInterface（TUN + 路由 + DNS）
  S->>C: reportConnectStage(TUNNEL)
  S->>T: startPrimary(config)
  T->>J: connect(sshConfig) ×3
  J-->>T: 池就绪（≥1 条）
  T->>P: start(socksPort, 127.0.0.1)
  P-->>T: boundPort
  T-->>S: Ready
  S->>C: reportConnectStage(DNS)
  C->>C: DnsInterceptor 初始化（模式/上游/protect）
  S->>C: reportConnectStage(ROUTES)
  C->>C: 排除路由 / DNS 路由
  S->>T: 异步启动附加出口（错峰 300ms）
  S->>H: startHealthMonitor（15s + 分阶段）
  H-->>U: 状态：已连接（探测通过）
  Note over S,J: 任一步失败 → Failed（带 HealthStep）；<br/>池失败优先走 10s 退避重连
```

关键顺序：

1. `connectMutex` 串行所有会话变更；锁内只调 `disconnectInternal` / `rebuildVpnInterfaceInternal`。
2. 先 `establishVpnInterface` 成功，再套用白名单/DNS 策略（顺序反了会留下半应用态）。
3. 附加出口启动**不阻塞**主连接；失败只 WARNING。
4. 健康监控在隧道就绪后启动，避免在旧接口上探测导致误降级。
