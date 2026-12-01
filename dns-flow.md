# DNS 拦截流程

> `DnsInterceptor` 四种传输模式；假 IP 把域名留到 SSH 远端解析，避免 DNS 泄露。

```mermaid
flowchart TD
  Q["UDP:53 查询"] --> MODE{"传输模式"}
  MODE -- REMOTE / WHITELIST --> FAKE["分配假 IP<br/>198.18.0.0/15 或 fd00::/8<br/>记录 ip↔domain"]
  MODE -- SYSTEM --> LOCAL["受保护 socket 查询系统 DNS"]
  MODE -- DOMAIN_SPLIT --> RULE{"域名命中多出口规则?"}
  RULE -- 是 --> FAKE
  RULE -- 否 --> LOCAL
  FAKE --> TYPE{"查询类型"}
  LOCAL --> CLIENT["回包给客户端"]
  TYPE -- A/AAAA --> ANSWER["回假 IP（缓存 300s，仅成功答案）"]
  TYPE -- MX/TXT/PTR 等 --> PROT["受保护 socket 直查<br/>（REMOTE 也走这条）"]
  ANSWER --> CLIENT
  PROT --> CLIENT
  CLIENT --> DELIVER["pendingResponses Channel<br/>dnsResponseDeliveryLoop → TUN"]
```

要点：

- 假 IP 生命周期按**活动连接数**：归零登记 60s 宽限；复用撤销待摘除；宽限到期才删两张表。
- 计数器 clamp 必须**无符号**（198.18 高位为 1，Int 为负会回绕到 0 → 池“耗尽”）。
- 会话代际：断连/重连时 `resetSessionState`，旧应答按代际丢弃。
- 非 A/AAAA 查询在 REMOTE 模式下也必须能解析（受保护 socket），否则 MX/TXT 全失败。
- **上游 DNS 必须来自物理网络**：白名单模式下 `activeNetwork` 是本 VPN，DNS 恒为 `10.0.0.2`；
  必须遍历 `allNetworks` 排除 `TRANSPORT_VPN`，并过滤 `10.0.0.2` 兜底。
- 白名单空名单 → 退化为 SYSTEM（否则假 IP 无路由，整机断网）。
