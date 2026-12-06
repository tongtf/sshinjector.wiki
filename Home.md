# SSHInjector Wiki

> **Android 13+ SSH SOCKS5 代理应用** — VpnService 捕获流量，应用内 SOCKS5 服务端经 SSH
> `direct-tcpip` 隧道转发，可只让选定应用走代理；支持多出口分流、域名统计、资源档位与用量限制。

**仓库**：[github.com/tongtf/sshinjector](https://github.com/tongtf/sshinjector) ·
**版本**：**v1.3.7**（versionCode 28） · **License**：MIT

---

## 📚 导航

### 使用
- [[User-Guide]] — 安装、快速开始、服务器/密钥/白名单、连接状态、设置、故障排查、FAQ
- [[Multi-Exit-Routing]] — 多出口：规则语法、简单/高级模式、failover、DNS 提升
- [[Domain-Statistics]] — 域名统计：连接/流量/应用归属、建议复核、真实 IP、CSV
- [[Resource-Profiles]] — 档位 / 分类配额 / 单应用上限 / 自动优化 / 用量保留
- [[Troubleshooting]] — 现场排障：状态归因、日志快照、常见坑
- [[FAQ]] — 常见问题
- [[Server-Setup]] — 服务端配置：隧道账号、chroot、sshd 加固、dropbear/OpenWrt、回滚

### 开发
- [[Developer-Guide]] — 构建、架构、数据流、关键不变量、发布流程
- [[Testing]] — 927 单测、覆盖率 ratchet、夜间真机、变异冒烟 11/11
- [[Diagrams]] — 架构 / 状态机 / 流程 / 时序（Mermaid，随代码更新）
- [[Changelog]] — 版本变更摘要
- [[Optimization-History]] — 性能与质量演进记录

---

## ✨ 核心功能

| 功能 | 说明 |
|------|------|
| **SSH 密钥认证** | ECDSA P-256 默认；支持 P-384 / RSA 4096 / Ed25519 导入。私钥存 Android Keystore，可生物识别保护 |
| **SOCKS5 代理** | TCP CONNECT，支持 IPv4 / IPv6 / 域名；**不做 UDP 中继**（非 DNS UDP 明确丢弃并计数） |
| **白名单模式** | 仅选中应用进 TUN；名单为空自动退化为本地直连，避免假 IP 无路由断网 |
| **多出口路由** | 默认出口 + 附加出口；按应用 / 域名 / IP / CIDR / 端口分流，支持 failover 与一键路由建议 |
| **远端 DNS** | REMOTE/WHITELIST 回假 IP（`198.18.x.x` / `fd00::x`），域名留到远端解析；SYSTEM/DOMAIN_SPLIT 用受保护 socket |
| **域名访问统计** | 连接数/失败数/上下行/应用 uid；建议复核后写名单；本地/远端真实 IP；CSV 导出 |
| **资源档位** | LITE/DAY/BULK 三档 + 分类配额 + 单应用上限 + 自动优化 + 看门狗 |
| **健康检测** | 每 15s 端到端探测 + 分阶段（TUN/DNS/转发）归因；失败只降级显示，不断连 |
| **应用内日志** | 导出到 `Download/`；含数据面快照与「故障归因」，无 adb 也能排障 |
| **IPv6** | 双栈 TUN、假 IP `fd00::/8`、ICMPv6 NA/RA 邻居发现 |

> **UDP 说明**：本应用是 TCP SOCKS5 代理，不实现 UDP ASSOCIATE。DNS（UDP:53）被拦截处理；
> 其余 UDP（QUIC/游戏）进入 TUN 后丢弃并计数。QUIC 不会因 ICMP 错误回退 TCP，相关应用会自行重试。

---

## 🏗 数据通路（速览）

```
VpnService TUN
   → PacketProcessor（IPv4/IPv6 定界、五元组）
      → TcpStateMachine ──→ 本地 SOCKS5 (127.0.0.1)
      │                        → TunnelManager / Socks5TunnelPlugin
      │                        → JschSshClient 会话池 → SSH direct-tcpip
      └──→ UdpRelay（DNS）/ Icmpv6Responder / DnsInterceptor
   ← TunWriter（单写者队列）← 回程直通 / DNS 应答
```

端口/状态/流程的完整图见 [[Diagrams]]；实现细节与不变量见 [[Developer-Guide]]。

---

## 🚀 快速开始

1. 从 [GitHub Releases](https://github.com/tongtf/sshinjector/releases) 下载对应 ABI 的 APK
   （`sshinjector-1.3.7-arm64-v8a-release.apk` / `...-armeabi-v7a-release.apk`）。
2. 添加服务器：
   - **一键配置**：设置 → 服务器管理 → 右上角「+」→「一键服务器配置」（推荐）；
   - **手动添加**：填主机/端口/用户名，生成或导入密钥，自行部署公钥。
3. 配置白名单（可选）、多出口（可选）、资源档位（可选）。
4. 首页点「连接」，授权 VPN；状态显示「已连接」= 端到端探测通过，不只是隧道建立。

> 详细步骤见 [[User-Guide]]；服务端命令与回滚见 [[Server-Setup]]。

---

## 🧪 质量与回归

- **927** 个 JVM 单测（0 skipped），CI 每次执行；
- 覆盖率按包 ratchet（关键包有绝对下限）；
- `TestHygieneTest` 禁止假断言/静默跳过；
- 夜间模拟器跑真实 Keystore / Room 迁移（2026-12 已实际跑通 15/15）；
- 变异冒烟 11/11 验证关键用例真的会红；
- `scripts/ci_autofix.py` 可监控 CI 失败并生成 autofix PR（不自动 merge）。

细节与命令见 [[Testing]]。

---

*Wiki 内容与仓库 `docs/` + `AGENTS.md` 同步；问题反馈：[GitHub Issues](https://github.com/tongtf/sshinjector/issues)。*
