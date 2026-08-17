# Diagram 图集

> 基于代码事实梳理的架构、状态机、流程与时序图。每个图均对照源码调用链（file:line）生成，图集随代码演进同步更新。

## 🗺 架构

- [[architecture-system]] — 系统架构：UI / VPN 引擎 / 本地代理与持久化三层

## 🔁 状态机

- [[vpn-state]] — VPN 连接状态机：Disconnected ↔ Connecting ↔ Connected ↔ Disconnecting + Failed（含 SSH 池全失败 → 自动重连）
- [[socks5-state]] — SOCKS5 连接状态机：握手 → 请求 → 中继 → 关闭
- [[ssh-reconnect-state]] — SSH 会话池重连状态机：3 会话池 · 线性退避 ≤5 次 · Pool Failed

## 🔀 流程

- [[packet-flow]] — 数据包处理流程：TUN 读 → 协议分派（TCP/UDP/ICMPv6/DNS）
- [[vpn-connect-flow]] — VPN 启动连接流程：门控 → 前台服务 → TUN → 隧道 → Connected
- [[tcp-flow]] — TCP 数据通路流程：SYN → SOCKS5 通道 → 回向直通
- [[dns-flow]] — DNS 拦截流程：REMOTE 假 IP / SYSTEM 直查 / 非 A-AAAA 直查
- [[provisioning-flow]] — 服务器一键配置流程
- [[key-flow]] — 密钥管理流程：Keystore / AES-GCM / 三来源

## 📈 时序

- [[vpn-start-sequence]] — VPN 启动时序调用链
- [[tcp-data-sequence]] — TCP 数据通路时序（出向背压 / 回向直通）
- [[dns-sequence]] — DNS 解析时序（REMOTE vs SYSTEM）

## 📅 甘特图

- [[timeline-gantt]] — 开发任务并行度：4 条并行泳道 · 串行依赖 / 批次门禁