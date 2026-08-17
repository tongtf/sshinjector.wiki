# SSHInjector 优化 TODO

> 2026-08-16 由深度调研产出，8 项决策已与用户对齐。按推荐执行顺序排列，低风险高收益在前。

## 决策记录（已对齐）

| # | 决策点 | 结论 |
|---|--------|------|
| 1 | UDP relay 定位 | 降级声明 + 明确丢弃（不实现 UDP over SSH） |
| 2 | 背压级联 | 扩 Channel 容量 + loopback 非阻塞改造 |
| 3 | 回向路径 | 完整优化（每段 1 分配 1 拷贝 + 流式校验和） |
| 4 | SSH 全池失败 | StateFlow + 自动整体重连 |
| 5 | 装饰性全局设置 | **接入运行时全局生效**（覆盖 per-server 值） |
| 6 | 死代码 | 全部清理 |
| 7 | 开机自启 | 修复（写 lastServerId + 真机验证 FGS 约束） |
| 8 | 非 A/AAAA DNS | 保护 socket 直查系统 DNS |
| 9 | 发布节奏 | 分两批各发一版：批 1 = 项 1-6（性能+正确性，发 1.0.4）；批 2 = 项 7-13（功能+清理，发 1.0.5） |
| 10 | commit 粒度 | 每项一个 Conventional Commit（git-cliff 生成 Release Notes 更清晰） |
| 11 | 真机验证 | 无真机配合：开机自启 FGS 约束、IPv6 ND、UDP 丢弃标"代码完成+编译通过，真机待验" |
| 12 | 全局设置语义 | **全局优先 + per-server 回退**：全局值非空时生效，per-server 字段保留作回退；ServerEditScreen 加"全局覆盖中"提示 |
| 13 | 批次节奏 | 连续做完两批：批 1 发版后不停顿，直接继续批 2 |
| 14 | 版本号 | 1.0.4（批 1）/ 1.0.5（批 2） |
| 15 | 背压丢包策略 | 连接级队列满时**丢弃该连接数据包 + 依赖 TCP 重传兜底**（队列不无限增长） |
| 16 | 文档同步 | 全量：AGENTS.md + diagrams 随改随更；README（EN/RU）在功能描述相关项同步更新 |
| 17 | UDP 降级 UI | 设置页/dashboard 加"UDP/QUIC 不支持"提示文案 |
| 18 | 全局设置边界 | **0 = 未设置 → 回退 per-server**；非 0 才覆盖（mtu/keepAlive） |

## 状态

- **批 1（项 1-6）已完成**（分支 `perf/batch1`，8 个 commit 已提交本地）：单测 + ktlint/detekt/lint 全绿；真机验证通过后开始批 2。
- **批 2（项 7-13）已完成**（未提交）：SSH 失败联动、非 A/AAAA DNS 直查、UDP 降级、开机自启修复、IPv6 ND、全局设置接入、死代码清理。
- **批 3（设置页关于）已完成**（未提交）：GitHub 地址可点击打开、MIT License 全文对话框、版本号动态读取。
- **待办**：提交批 2+3 → bump 1.0.4 发版 → 真机验证（FGS 开机自启、IPv6 over tunnel、UDP 丢弃计数）。

---

## TODO（按执行顺序）

### 1. 修复 SshVpnService.onDestroy 会话泄漏（P1）

- [x] `vpn/SshVpnService.kt:114-118` onDestroy 补充 `vpnController.disconnect()` + `tunnelManager.stopAll()`
- [x] 修复服务重建后 `isVpnRunning()==true` 导致的"VPN already running"状态卡死
- **验证**：反复 connect/disconnect + force-stop 重启后 SSH 会话不再在服务器端堆积（真机待验）

### 2. 回向 relay 换 SshIoDispatcher + 消除拷贝（P0 线程）

- [x] `Socks5ProxyServer.kt:669` `startRelayFromTarget` 从 `Dispatchers.IO` 改跑 `SshIoDispatcher`
- [x] callback 签名 `(ByteArray)` → `(ByteArray, offset, len)`，复用连接级 64KB buffer，删掉 `Socks5ProxyServer.kt:696` 的 `copyOf`
- [x] 顺带处理 `TcpStateMachine.kt:410, 474` 同类 `Dispatchers.IO` 启动点（fallback relay 一并换 `SshIoDispatcher`，注入经 `PacketProcessor`）
- **验证**：`SshIoDispatcherTest` 通过；并发 64 连接不再耗尽 IO 池（真机待验）

### 3. JSch 通道参数调优（低风险）

- [x] `JschSshClient.kt` 设 `setTcpNoDelay(true)`（SSH 通道小包降低 RTT）
- [x] 设 `setSendMaxPacketSize`（64KB），大吞吐减少 SSH 层分片开销
- [x] `setChannelWindowSize` 反射（`:534-554`）缓存 Method 引用，去掉每连接 `declaredMethods` 遍历
- **验证**：连接建立、大文件下载正常（真机待验）

### 4. 每包开销优化（P1）

- [x] 热点路径只累加 `AtomicLong`，独立协程 100ms 节流发布 `PacketStats`（`PacketStats.addPacket/addError` + `PacketProcessor` 统计协程）与 `connectionStats`（`VpnController.statsFlushLoop`）
- [x] `VpnController.kt` 每包 `Log.d`/`debugBytes` 加 `isLoggable` 守卫（release 不再构建字符串）
- [x] `excludedRoutes` 为空且非 DOMAIN_SPLIT 时短路 `extractDstIp`（每包省 2 分配 2 拷贝）
- [x] `IpPacketParser.kt` IPv6 扩展头 `setOf` 提为常量
- **验证**：功能回归 + 吞吐对比（真机待验）

### 5. 背压级联改造（P0 结构性）

- [x] `Socks5ProxyServer.kt` `toSshChannel` 容量 32 → 256
- [x] `TcpStateMachine` loopback socket 握手后切非阻塞；`forwardToSocks` 写不下丢弃段返回 false，调用方**不推进 forwardedBytes、不回 ACK**，浏览器 TCP 重传兜底 —— 背压停留在单连接，packetLoop 不再被拖死
- **验证**：`Socks5BackpressureTest` 通过；慢 SSH 场景下其他连接不受影响（真机待验）

### 6. 回向路径完整优化（P0 吞吐核心）

- [x] `writeTcpPayloadToTun` 切片零拷贝 + `buildTcpResponsePacket` 直接 `put(payload, off, len)`、返回 buffer 本体（每段 1 分配 1 拷贝）
- [x] `ChecksumCalculator.tcpChecksum` 流式 16-bit 和（无伪头临时 buffer），新增 `ChecksumCalculatorTest`（旧实现黄金对照 200 组 + RFC 自洽 100 组 + 奇数长度）
- [x] `buildAckPacket` / `buildSynAckPacket` 同步去掉 `copyOfRange`
- **验证**：`ChecksumCalculatorTest` 通过；64KB 下载块分配/拷贝次数显著下降（真机待验）

### 7. SSH 全池失败联动（P1）

- [x] `JschSshClient.kt:444-451` 暴露连接状态 StateFlow（成功/失败/重连中）
- [x] `SshVpnService` 监听：全池 Failed 时触发整体重连（带退避），UI 同步更新
- **验证**：拔网/杀 SSH 进程后 UI 进入重连状态并自动恢复

### 8. 非 A/AAAA DNS 查询直查（P1）

- [x] `DnsInterceptor` REMOTE 模式对 MX/TXT/PTR 等非 A/AAAA 查询走保护 socket 直发系统 DNS（复用 SYSTEM 模式逻辑），回填响应到 TUN
- [x] 处理 `UdpRelay.kt:135-138` 返回值吞包问题
- **验证**：`dig MX` 类查询有响应

### 9. UDP relay 降级（P1 诚实声明）

- [x] `Socks5TunnelPlugin.kt:36` 移除 `TunnelCapability.UDP` 声明
- [x] `UdpRelay.kt` 非 53 端口 UDP：明确丢弃 + 计数/日志（不再假装转发）
- [x] `UdpRelay.kt:37` `SOCKS_PORT=1080` 硬编码改配置注入（或删除死代码）
- [x] 清理 `Socks5ProxyServer` UDP ASSOCIATE 空壳响应相关死代码
- **验证**：编译 + QUIC 流量被明确丢弃而非静默

### 10. 开机自启修复（P2）

- [x] 连接成功后写 `SettingsDataStore.setLastServerId`（`SettingsDataStore.kt:106-108` 目前零调用者），断开清理
- [x] `BootReceiver.kt` 链路恢复；真机验证 Android 14+ BOOT_COMPLETED 启动 FGS 的 specialUse 约束
- **验证**：重启手机后自动连接

### 11. IPv6 假 IP 邻居发现（P2）

- [x] `Icmpv6Responder.kt:65` 对 `fd00::2+` 假 IP 的 NS 请求回 NA（维护假 IP 表）
- **验证**：IPv6 over tunnel 可达

### 12. 全局设置接入运行时（行为变更，P2）

- [x] 全局 mtu / keepAlive / enableIPv6 从设置页读取并在运行时生效（**覆盖 per-server 值**，`SshVpnService.kt:268` / `JschSshClient.kt:330` / `buildVpnBuilder`）
- [x] 文档同步：README/AGENTS.md 描述新语义
- **验证**：改全局设置后重连生效

### 13. 死代码与隐患清理（P3）

- [x] 删除 `pendingConnect`/`completeDeferredConnect` 不可达链路（`TcpStateMachine.kt:65, 162-167, 503-653`，含 200 行 SNI/HTTP 解析）
- [x] 删除 `VpnStatus.Authenticating/EstablishingTunnel/Reconnecting` 与 `VpnState.isReconnecting`（`DomainModels.kt:56-67`）
- [x] 删除无消费 DataStore key：`route_config`、`notification_enabled`、`log_level`、`theme` 相关
- [x] `SshVpnService.kt:202-221` ACTION_REBUILD 在 VPN 未运行时泄漏 TUN fd → 加前置判断
- [x] `VpnController.kt:707-716` `dnsResponseDeliveryLoop` 10ms 轮询改 Channel 唤醒
- [x] `DnsInterceptor.kt:169-170` 假 IP 计数器随映射表清理重置（防池耗尽）
- [x] `MainViewModel.kt:753` UI 显示 proxyAddress 改为实际 socksPort
- **验证**：`testDebugUnitTest` + `assembleDebug` + 三件套质量门（ktlint/detekt/lint）全绿

---

## 收尾

- [x] 更新 `docs/diagrams/index.html`（背压、回向路径、UDP、状态机变化）
- [x] 更新 AGENTS.md 中过时描述（UDP、装饰性设置、死代码备注）
- [x] 每个 TODO 完成后跑：`JAVA_HOME=/usr/lib/jvm/jdk-17.0.19+10 ./gradlew testDebugUnitTest assembleDebug`

---

## 追加记录（v1.0.5 发布后）

- [x] **审计修复（dev-workflow audit）**：`DnsInterceptor.resetFakeIpCounters` 加下限 clamp——映射表全驱逐后计数器不得低于分配基线（IPv4 `198.18.0.0`，IPv6 `fd00::2`，`fd00::1` 是 VPN 网关）。原实现可能重置到 0 导致假 IP 落段外/撞网关。
- [x] **ABI 拆分打包**：`splits.abi` 按平台产出 `sshinjector-<version>-<abi>.apk`（arm64-v8a / armeabi-v7a / x86_64，去掉 x86）；`isUniversalApk=false`；CI 与 GitHub Release 附件改用 glob `apk/{debug,release}/*.apk`。debug 带 `-debug` 后缀。
- [x] **文档图清理**：删除过时的 `docs/diagrams/udp-flow.html`（描述已删除的 NIO/SOCKS5 关联），`dns-sequence.html` 同步为 Channel 语义。
