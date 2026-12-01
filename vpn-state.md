# VPN 连接状态机

> `VpnStatus` 只保留 5 个使用态；重连（`forReconnect=true`）不落 `Disconnected`、不计故障。

```mermaid
stateDiagram-v2
  [*] --> Disconnected
  Disconnected --> Connecting: 用户连接 / 开机自启
  Connecting --> Connected: TUN + SSH 池 + 本地代理 + DNS + 路由就绪
  Connecting --> Failed: 建连失败（带 HealthStep 归因）
  Connected --> Disconnecting: 用户断开
  Disconnecting --> Disconnected: 资源清理完成
  Disconnecting --> Disconnected: forceReset（超过 3s）
  Connected --> Connecting: 网络切换 / 切换服务器 / SSH 池失败 autoReconnect
  Failed --> Connecting: 新网络 VALIDATED / 用户重试
```

要点：

- **连接阶段细分**：`LOAD → TUN → TUNNEL → DNS → ROUTES`，状态卡与通知栏同源。
- **自动重连**：`autoReconnect` 复用拆接口/重建/健康监控/通知路径；先写 `lastServerId`，
  再判断“用户已主动断开”（0 则跳过）。
- **闸门**：网络事件必须 `isVpnRunning()`、非 `isReconnecting`、状态 Connected（或 Failed 恢复）；
  闸门在去重之前，被闸掉的事件不消费 `NetworkSwitchDecider` 状态。
- **去抖**：丢失且有其它 VALIDATED 网络 500ms；否则 2s；`reconnectDeadline` 只允许提前。
- **池失败**：10s 退避，避免死服务器无限重连；`poolFailReconnectPending` 让 Failed 观察者跳过清理。
