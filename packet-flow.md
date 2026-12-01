# 数据包处理流程

> `VpnController.packetLoop` 读 TUN → 定界 → `PacketProcessor` 分派；多包粘连按 IP 头总长度切分。

```mermaid
flowchart TD
  TUN["TUN read (buffer)"] --> PARSE["IpPacketParser<br/>版本/头长/总长/五元组"]
  PARSE --> VALID{"定界有效?"}
  VALID -- 否 --> DROP["丢弃 + 残留/空丢包计数"]
  VALID -- 是 --> PROTO{"IP protocol"}
  PROTO -- 6 TCP --> TCP["TcpStateMachine.processTcpPacket"]
  PROTO -- 17 UDP --> UDP{"dstPort == 53?"}
  PROTO -- 58 ICMPv6 --> ICMP["Icmpv6Responder<br/>NS→NA / RS→RA"]
  PROTO -- 其他 --> DROP2["丢弃（不支持的协议）"]
  UDP -- 是 --> DNS["DnsInterceptor<br/>假 IP / 受保护直查 / 缓存"]
  UDP -- 否 --> QUIC["非 DNS UDP 丢弃 + 计数<br/>（QUIC/游戏，预期行为）"]
  TCP --> NEW{"已有连接?"}
  NEW -- 否 + SYN --> CREATE["建连：本地 SOCKS5 + SSH direct-tcpip"]
  NEW -- 是 --> EST["已建立：上行/回程/ACK/FIN"]
  CREATE --> TUNOUT["TunWriter（单写者）"]
  DNS --> TUNOUT
  ICMP --> TUNOUT
  EST --> TUNOUT
```

- 一次 TUN read 可能粘连多包：IPv4 用 `bytes[2..3]`，IPv6 用 `bytes[4..5] + 40` 定界。
- 连接 key 由 `srcLow/dstLow/srcPort/dstPort` 位拼装，零分配；`ParsedPacket` 地址同帧惰性物化。
- 回程/控制包都经 `TunWriter` 单写者队列；回程数据与 DNS 用 `writeBlocking`（不可丢），
  SYN-ACK/ACK/关闭包用非阻塞 `write`（可丢，靠重传）。
