# TCP 数据通路流程

> 一条连接从 SYN 到双向中继；回程走**直通回调**（不绕本地 SOCKS 往返）。

```mermaid
flowchart TD
  SYN["客户端 SYN"] --> KEY["五元组 key<br/>TcpConnection 建表"]
  KEY --> SYNACK["SYN-ACK（MSS + 可选 WS 回显）"]
  SYNACK --> FORWARD["forwardThroughLocalSocks<br/>本地 SOCKS 127.0.0.1"]
  FORWARD --> HS["SOCKS5 握手 + 认证（2s 预算）"]
  HS --> CONNECT["CONNECT（15s 预算）"]
  CONNECT --> SELECT["TunnelManager.selectExit<br/>规则/应用/域名/CIDR/端口"]
  SELECT --> CH["createDirectChannel<br/>9s 总预算 + 3s/候选"]
  CH --> EST["markEstablished<br/>（与 close 同锁复查 Closed）"]
  EST --> RELAY["Relaying"]
  RELAY --> UP["上行：eventLoop → Channel(128) → writer → SSH"]
  RELAY --> DOWN["回程：SSH read → TUN 回调<br/>→ 窗口闸门 → 批量写 TUN"]
  UP --> CLOSE{"关闭事件"}
  DOWN --> CLOSE
  CLOSE -- 客户端 FIN --> ACK["ACK 覆盖 FIN"]
  CLOSE -- 远端 clean EOF --> FIN["回程排空 → FIN+ACK"]
  CLOSE -- 会话丢失 --> RST1["RST + 单独计数"]
  CLOSE -- 本栈断开 / 异常 --> RST2["RST"]
```

关键点：

- **窗口闸门**：回程容量 = `(clientWindow << wscale) - (serverSeq - clientAck)`；
  批量 64 段，先 flush 再等下一次窗口；`flowLock` 内只等待，TUN 写在锁外。
- **回程缓存**：SYN-ACK 未写出 / flush 期间的段进 `pendingReturn`（上限随档位）；
  入队判据是 `synAckWritten`，不是 `synAckSeq`（后者组包时就置位）。
- **假 IP 配对**：`markEstablished` 同时 acquire；`closeTcpConnection` 释放并按活动连接数
  决定是否释放 DNS 映射（同域并发 TCP 不能提前删）。
- **关闭幂等**：`closeTcpConnection` 开头 `synchronized(conn)` 占位，尾部按 identity 删 map；
  1 参 `remove(key)` 会误删同五元组新连接。
