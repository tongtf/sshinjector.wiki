# SSHInjector Wiki

> **Android 14+ SSH SOCKS5 代理应用** — VpnService 捕获流量，应用内 SOCKS5 服务端经 SSH `direct-tcpip` 隧道转发，仅让选定应用流量走代理。

**仓库：[github.com/tongtf/sshinjector](https://github.com/tongtf/sshinjector)** · **版本：1.0.5** · **License: MIT**

---

## 📚 文档导航

### 🧭 使用
- [**使用指南**](User-Guide) — 安装、快速开始、服务器管理、密钥、白名单、设置、故障排查、FAQ
- [**服务器配置**](Server-Setup) — 服务器端手动配置：隧道账号、chroot 隔离、sshd 加固、发行版差异、回滚
- [**Diagram 图集**](Diagrams) — 架构 / 状态机 / 流程 / 时序 / 甘特图全套图

### 🛠 开发
- [**开发指南**](Developer-Guide) — 构建、质量门、架构、测试、关键陷阱（面向开发者）
- [**优化记录**](Optimization-History) — 批1-3 优化历程、决策记录、审计修复与 ABI 拆分

---

## ✨ 核心功能

| 功能 | 说明 |
|------|------|
| **SSH 密钥认证** | ECDSA P-256 密钥存于 Android Keystore，生物识别解锁，应用内生成/导入/复制公钥 |
| **SOCKS5 代理** | TCP CONNECT 代理，支持 IPv4/IPv6/域名（UDP 已降级：非 53 端口明确丢弃） |
| **白名单模式** | 仅选中应用走代理，其他直连 |
| **双栈网络** | TUN 接口分配 IPv4 + IPv6 双栈地址 |
| **远端 DNS 解析** | REMOTE 模式假 IP 伪造 + CONNECT 时域名直连；非 A/AAAA 查询保护 socket 直查 |
| **自动重连** | 网络切换自动重连；SSH 会话池全失败 → VPN 整体重连 |
| **全局设置** | MTU/保活/IPv6 全局优先，per-server 回退 |
| **开机自启** | 最近连接服务器持久化，BootReceiver 恢复连接 |
| **Material 3 UI** | 仪表盘、服务器管理、白名单、设置、密钥管理、关于 |

---

## 🏗 架构速览

```
UI Layer (Compose)      Dashboard / ServerList / Whitelist / Settings / KeyManager
        ↓
Domain Layer            VpnController · ServerRepository · KeyManager
        ↓
Data Layer              Room · DataStore · SshKeyManager · JschSshClient
                        TunnelManager · Socks5ProxyServer · PacketProcessor · DnsInterceptor
```

数据通路：`VpnService TUN → PacketProcessor → TcpStateMachine/UdpRelay → 本地 SOCKS5 → JSch direct-tcpip → 远端`

> 详细数据流见 [Diagrams](Diagrams) 与 [开发指南](Developer-Guide) 中的架构章节。

---

## 📦 快速安装

1. 从 [GitHub Releases](https://github.com/tongtf/sshinjector/releases) 下载对应 ABI 的 APK（`sshinjector-1.0.5-arm64-v8a.apk` 等）
2. 安装并启动
3. 添加服务器 → 生成密钥 → 部署公钥 → 连接

> 详细步骤见 [使用指南](User-Guide)。

---

*Wiki 由项目 `docs/` 目录整理同步。问题反馈：[GitHub Issues](https://github.com/tongtf/sshinjector/issues)*