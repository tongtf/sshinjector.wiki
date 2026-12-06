# Diagram 图集

> 全部图为 **Mermaid 源码**（GitHub / GitHub Wiki 原生渲染），随代码更新；不再使用过期 PNG。
> 最后同步：**2026-12-01 · v1.3.5（v1.3.7 数据通路未变）**。实现细节以仓库根 `AGENTS.md` 为准。

## 🗺 架构

- [[architecture-system]] — 系统架构：UI / VPN 引擎 / 本地代理 / 持久化 + 观测

## 🔁 状态机

- [[vpn-state]] — VPN 连接状态机（Disconnected ↔ Connecting ↔ Connected ↔ Disconnecting + Failed）
- [[socks5-state]] — SOCKS5 连接状态机（握手 → 认证 → Connecting → Relaying → 关闭）
- [[ssh-reconnect-state]] — SSH 池 / 通道预算 / 池失败重连

## 🔀 流程

- [[packet-flow]] — TUN 读 → 协议分派（TCP / UDP / ICMPv6 / DNS）
- [[vpn-connect-flow]] — 启动连接：阶段、附加出口、失败归因
- [[tcp-flow]] — SYN → 本地 SOCKS → SSH 通道 → 回程直通
- [[dns-flow]] — REMOTE / SYSTEM / WHITELIST / DOMAIN_SPLIT
- [[provisioning-flow]] — 一键配置 6 步（含 dropbear 分支）
- [[key-flow]] — Keystore / 导入加密 / JSch 认证 / 公钥导出

## 📈 时序

- [[vpn-start-sequence]] — UI → Service → Controller → Tunnel → SSH → SOCKS
- [[tcp-data-sequence]] — 出向背压 / 回程直通 / 窗口闸门 / 关闭语义
- [[dns-sequence]] — 假 IP vs 受保护直查 vs 远端解析

> 旧版 PNG（`images/`）已删除：它们停留在 2026-10-08，图中仍有 “Android 14+ / 3 会话线性退避”
> 等过期信息。
