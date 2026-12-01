# DNS 解析时序

> REMOTE/WHITELIST 假 IP 模式 vs SYSTEM/DOMAIN_SPLIT 受保护直查；非 A/AAAA 也走受保护 socket。

```mermaid
sequenceDiagram
  autonumber
  participant A as 客户端应用
  participant V as VpnController / UdpRelay
  participant D as DnsInterceptor
  participant P as 受保护 socket（物理网络）
  participant J as JschSshClient（可选远端解析）
  participant T as TUN 投递循环

  A->>V: UDP:53 查询
  V->>D: processDnsQuery
  alt REMOTE / WHITELIST（或 DOMAIN_SPLIT 命中规则）
    D->>D: 分配假 IP（198.18.x.x / fd00::x）<br/>写 ip↔domain 映射 + 缓存
    D-->>V: DNS 应答（A/AAAA = 假 IP）
    Note over D: 域名留到 CONNECT 时由 SSH 远端解析
  else SYSTEM / DOMAIN_SPLIT 未命中
    D->>P: 受保护 socket 查询系统 DNS
    P-->>D: 真实答案
    D-->>V: DNS 应答（真实 IP）
  end
  opt 非 A/AAAA（MX/TXT/PTR）
    D->>P: 受保护 socket 直查
    P-->>D: 答案
  end
  V->>T: pendingResponses（无限 Channel）
  T->>A: 写回 TUN
  opt 统计页「解析真实 IP」且开启远端
    D->>J: direct-tcpip 53/TCP 到 1.1.1.1 / 8.8.8.8 / 2606:4700:4700::1111
    J-->>D: DNS 应答（5s 总预算，失败静默回退本地）
  end
```

要点：

- 假 IP 计数器**无符号 clamp**；归零后 60s 宽限，复用撤销待摘除。
- 缓存只存 `NOERROR + 非空答案`，TTL 300s；空答案/SERVFAIL 不缓存。
- 会话代际：断连/重连清 `pendingQueries`/`dnsCache`，旧应答丢弃。
- 上游 DNS 必须排除 VPN 网络（白名单模式下 `activeNetwork` 是本 VPN，DNS 恒为 `10.0.0.2`）。
- 远端解析只走**池内会话**，禁止 `execSingleShot`；失败回退本地视角，全程 INFO（不污染故障归因）。
