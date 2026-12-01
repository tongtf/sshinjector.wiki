# VPN 启动连接流程

> `MainViewModel.connect` → `SshVpnService.connect`（`connectMutex` 串行）→ `VpnController` → 隧道插件。

```mermaid
flowchart TD
  U["用户点连接"] --> INTENT{"connectIntent"}
  INTENT -- 已连同一台 --> INFO["INFO: 已连接该服务器"]
  INTENT -- 已连另一台 --> SWITCH["switchServer → autoReconnect(新配置)"]
  INTENT -- 未连接 --> STAGE0["reportConnectStage(LOAD)"]
  STAGE0 --> LOAD["读取 ServerConfig + 合并全局设置<br/>白名单/资源档位/多出口快照"]
  LOAD --> TUN["reportConnectStage(TUN)<br/>establishVpnInterface（TUN + 路由 + DNS）"]
  TUN --> TUNNEL["reportConnectStage(TUNNEL)<br/>TunnelManager.startPrimary"]
  TUNNEL --> SSH["JschSshClient.connect（3 会话池）"]
  SSH --> PROXY["Socks5ProxyServer.start（本地 SOCKS）"]
  PROXY --> STAGE1["reportConnectStage(DNS)"]
  STAGE1 --> DNS["DnsInterceptor 初始化<br/>模式/上游/保护函数"]
  DNS --> STAGE2["reportConnectStage(ROUTES)"]
  STAGE2 --> EXITS["附加出口异步启动（错峰 300ms）"]
  EXITS --> HEALTH["启动健康监控（15s 探测 + 分阶段）"]
  HEALTH --> CONNECTED["Connected"]
  TUNNEL -. 失败 .-> FAILED["Failed（带步骤归因）"]
  SSH -. 失败 .-> FAILED
  PROXY -. 失败 .-> FAILED
```

要点：

- **阶段独立**：状态卡与通知栏用同一 `StatusDisplay`；失败时 `failedStep` 优先。
- **附加出口不阻塞主连接**：启动后 `isRunning` 与出口启用状态复查；失败只 WARNING，不拆主会话。
- **切换服务器**：先写 `lastServerId` + `setActiveServer`，再走 `autoReconnect`；失败保持原会话。
- **已连接时点另一台** 不再静默 no-op；`ConnectIntent` 决定 ALREADY_CONNECTED / SWITCH / CONNECT。
