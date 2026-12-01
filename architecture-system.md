# SSHInjector 系统架构

> 适用于 **v1.3.5**。UI / VPN 引擎 / 本地代理 / 持久化四层；数据面与观测组件同图。

```mermaid
flowchart TB
  subgraph UI["Compose UI"]
    VM["ViewModels<br/>Dashboard / Server / Whitelist / Stats / Log / Settings / Routing / Resource"]
  end

  SVC["SshVpnService<br/>foreground VpnService"]
  VC["VpnController<br/>session / state / stats / logs"]
  TUN["TUN<br/>10.0.0.2/24 + fd00::/8"]

  PP["PacketProcessor<br/>IPv4/IPv6 framing"]
  TCP["TcpStateMachine"]
  UDP["UdpRelay"]
  DNS["DnsInterceptor"]
  ICMP["Icmpv6Responder"]

  S5["Socks5ProxyServer<br/>127.0.0.1 (NIO)"]
  TM["TunnelManager"]
  P0["Socks5TunnelPlugin<br/>main exit"]
  P1["Socks5TunnelPlugin<br/>additional exits"]
  JC["JschSshClient<br/>3-session pool"]
  SSH["SSH server<br/>direct-tcpip"]

  TW["TunWriter<br/>single writer queue"]

  ROOM["Room v7"]
  DS["DataStore"]
  STATS["DomainStatsStore"]
  RES["ResourceArbiter / AppUsageStore"]
  OBS["AppMetrics / data snapshot / StrictMode"]

  UI --> VM --> SVC --> VC
  SVC --> TUN
  VC --> PP
  PP --> TCP
  PP --> UDP
  PP --> ICMP
  UDP --> DNS
  TCP --> S5
  S5 --> TM
  TM --> P0
  TM --> P1
  P0 --> JC
  P1 --> JC
  JC --> SSH
  TCP --> TW
  DNS --> TW
  ICMP --> TW
  TW --> TUN
  VC --> ROOM
  VC --> DS
  VC --> STATS
  VC --> RES
  VC --> OBS
```

- 出向：TUN → `PacketProcessor` → `TcpStateMachine` → 本地 SOCKS5 → 插件 → JSch。
- 回程：`Socks5ProxyServer` 直通回调 → `writeTcpPayloadToTun`（窗口闸门/批量）→ `TunWriter`。
- DNS/UDP：`UdpRelay` 只处理 DNS；非 53 UDP 丢弃计数。
- 多出口：`TunnelManager` 为每个附加出口维护独立插件 + SSH 池 + SOCKS 监听。
