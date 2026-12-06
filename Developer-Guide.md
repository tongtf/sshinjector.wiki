# 开发指南

> 面向 **v1.3.7**。架构与实现细节以仓库根 **`AGENTS.md`** 为最终事实源；本页是给新开发者的导览。

## 1. 项目概览

- **单模块** `app/`，包名 **`cn.srv0.sshinjector`**（不是 `com.*`）。
- **minSdk 33 / targetSdk 35 / compileSdk 37**；Kotlin 2.4.20、AGP 9.3.1、Hilt 2.60.1（KSP）、
  Room 2.8.4、Compose Material3、jsch `com.github.mwiede:jsch:2.28.7`、dnsjava 3.6.5。
- 数据通路：`VpnService TUN → PacketProcessor → TcpStateMachine/UdpRelay → 本地 SOCKS5
  (127.0.0.1:1080) → TunnelManager/Socks5TunnelPlugin → JSch ChannelDirectTCPIP → 远端`。
- 隧道插件当前只有 `socks5`；多出口 = 多个插件实例（每出口一套 SOCKS 监听 + SSH 池）。

## 2. 构建与验证

**必须 JDK 17**（更高版本可能失败）：

```bash
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew testDebugUnitTest
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew assembleDebug
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew ktlintCheck detekt
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew lintDebug
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew assembleRelease
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew bundleRelease
# x86_64 模拟器 (Nightly): 关闭 arm ABI split，安装 universal debug APK
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew connectedDebugAndroidTest -PuniversalApk
```

- 托管 runner 无 `/dev/kvm` 时需 `ANDROID_I_WANT_MY_TCG=yes`，否则 emulator 拒绝 `-accel off`。
- Room 2.8.4 的 `room-migration` 用 kotlinx-serialization 1.8.1 生成 serializers；根
  `build.gradle.kts` 已把 core/json/bom 统一 force 到 1.8.1（1.7.3 会 `AbstractMethodError`）。

- 产物按 ABI 拆分：`sshinjector-<version>-arm64-v8a[-debug].apk` / `...-armeabi-v7a...`；
  AAB 为 `sshinjector-<version>-release.aab`；**脚本引用一律用 glob，不要写死版本号**。
- 版本号单源：`app/build.gradle.kts` 顶部的 `appVersionCode` / `appVersionName`。
- 签名：仓库根 `keystore.properties` + `keystore/release.jks`（均 gitignored），或 CI 的
  `KEYSTORE_*` / `RELEASE_KEYSTORE_B64`；缺失时回退本机 debug key 并告警。CI 的 Release
  构建会用 `apksigner` 校验指纹，防止误发 debug 签名包。

## 3. 架构分层

| 层 | 位置 | 职责 |
|---|---|---|
| UI | `ui/` | Compose 屏幕 + ViewModel；ViewModel 不解析资源文案（用哨兵 + 页面映射） |
| 领域 | `domain/` | `VpnController`、`ServerRepository`、统计/路由/资源纯逻辑、`AppMetrics` |
| 数据 | `data/` | Room v7、DataStore、JSch、Keystore、ServerProvisioner、Tunnel 插件 |
| 系统 | `vpn/` | `SshVpnService`（前台服务、TUN）、`BootReceiver` |
| DI | `di/` | `AppModule`（@Provides）+ `TunnelModule`（@Binds @IntoMap @StringKey） |

**核心组件**：

- `VpnController`：会话生命周期、状态机、统计聚合、日志出口、DNS 投递、健康评估。
- `SshVpnService`：`VpnService` 接口、TUN 建立、白名单/路由、前台通知、重连调度。
- `PacketProcessor`：IPv4/IPv6 定界、协议分派、连接 key、ICMPv6。
- `TcpStateMachine`：SYN/SYN-ACK/ACK、连接表、回程窗口闸门、关闭语义、假 IP 配对。
- `Socks5ProxyServer`：NIO Selector、SOCKS5 握手/认证/CONNECT、出向 Channel 背压、回程直通。
- `TunnelManager` + `Socks5TunnelPlugin`：多出口启动/停止/健康/身份复查；每出口独立 SSH 池。
- `JschSshClient`：3 会话池、keepAlive、往返探活、通道预算、池失败重建。
- `TunWriter/TunSink`：单写者队列；控制包非阻塞、回程/DNS 必须 `writeBlocking`。
- `DnsInterceptor`：四种传输模式、假 IP 生命周期、缓存、非 A/AAAA 受保护查询。
- `DomainStatsStore`：会话级域名统计；`ResourceArbiter`/`AutoTuner`：资源档位与用量。

## 4. 数据面关键不变量（改动前必读）

1. **上行/回程记账与序号**：`forwardedBytes` 的“写 + 记账”在同一连接写锁内；回程
   `serverSeq` 分配 + TUN 写与关闭包共用 `downlinkLock`。
2. **回程窗口闸门**：`awaitFlowCapacity` 在 `flowLock` 内等待（1s 超时兜底），TUN 写必须在锁外；
   批量写先 flush 再等下一次窗口。
3. **`pendingReturn`**：SYN-ACK 未写出 / flush 期间的回程排队；队列访问只在 `pendingReturnLock`；
   溢出必须计数上报（禁止静默丢）。
4. **关闭语义**：`REMOTE_CLEAN` → FIN+ACK；`SESSION_LOST` → RST 且单独计数；`LOCAL_ABORT` → RST。
   远端 clean EOF 必须先排空回程队列再 close。
5. **假 IP 生命周期**：按活动连接数 acquire/release；归零后宽限期 60s；复用要撤销待摘除；
   `markEstablished` 是唯一建立入口（与 close 同锁复查 Closed）。
6. **SOCKS5 连接窗口**：`Connecting` 期间立即 `suspendLocalRead()`；`onTargetConnected` 先置
   `Relaying` + 放开 OP_READ，再写成功应答（顺序反了会永久卡单请求连接）。
7. **背压**：`kotlinx Channel` + 连接级单槽；`trySend` 失败与单槽发布必须在同一把
   `backpressureLock` 内；`OP_READ` 的 RMW 也走该锁。
8. **DNS**：假 IP 计数器无符号 clamp、会话代际丢弃旧应答、缓存只存成功答案；上游 DNS 必须
   排除 VPN 网络（白名单模式下 `activeNetwork` 就是本 VPN）。
9. **多出口**：DNS 提升只看规则文本（不看出口健康）；会话开始时的开关决定本次是否提升；
   `selectExit` 按 failover/饱和回退。
10. **TUN 写**：只有真正写出才计流量；控制包队列满丢弃是背压，不算 TUN 写失败。

## 5. 观测与诊断

- `VpnController.addLog` 是唯一落盘出口；`AppMetrics` 按静态前缀对 WARNING/ERROR 归因，
  每 60s + 断开时输出「故障归因」。
- 数据面快照：60s 周期 + 断开前强制一条；含速率、TCP/UDP/ICMPv6、背压丢弃、回程缓存、
  闸门等待、SSH 池/通道、TUN 写队列、DNS 映射、域名统计、资源节。
- `StrictModeReporter`（仅 debug）：`attachBaseContext` 最早安装，会话边界聚合成一行 DEBUG。
- 日志页支持复制/导出到 `Download/`；无 adb 时这是唯一证据出口。

## 6. 测试与质量门禁

当前 **927** 个 JVM 单测；CI 分离执行 ktlint / detekt / lint / 单测 / 覆盖率 / androidTest 编译。
详见 [[Testing]]。核心门禁：

- `TestHygieneTest`：禁止恒真断言、自比较、裸 `assert`、`@Ignore`/`Assume`、`runCatching.isSuccess`。
- 测试数量基线 `scripts/test-baseline.json`：删用例必须显式改基线。
- 覆盖率 ratchet `scripts/coverage-baseline.json`：按包只升不降 + 关键包绝对下限。
- 夜间模拟器跑真实 Keystore/Room 迁移；变异冒烟验证关键用例会红。

## 7. 发布流程

```bash
# 1. 改 app/build.gradle.kts 顶部 versionCode/versionName
# 2. 提交
git commit -am "chore: bump version to X.Y.Z"
git push origin main
# 3. 打 tag 触发 CI: lint/test → assembleRelease/bundleRelease →
#    签名指纹断言 → GitHub Release（APK ×2 + AAB）
git tag vX.Y.Z && git push origin vX.Y.Z
```

CI：`.github/workflows/ci.yml`（PR/main）+ `.github/workflows/android-nightly.yml`（每日真机）。

### CI 失败自动修复

`scripts/ci_autofix.py` 是本地 watcher（launchd 模板
`scripts/com.tongtf.sshinjector.ci-autofix.plist.example`）：

1. 轮询同仓 `main` 上 `CI/CD` / `Android Nightly` 的失败 run；
2. 归因：CI 配置 → 只通知；基础设施 → 自动重跑一次；测试失败 → 先重跑排除 flaky；
3. 代码问题 → 独立 worktree 调 OpenCode，跑 `testDebugUnitTest/ktlint/detekt/lintDebug` +
   测试基线 → 通过后 push `autofix/ci-*` 并开 PR；
4. **不自动 merge、不直接 push main**；diff 上限 25 文件 / 800 行。

手动 dry-run：`python3 scripts/ci_autofix.py --once --dry-run`；完整说明见
`docs/specs/ci-autofix.md`。

## 8. 常见坑（摘要，完整版见 `AGENTS.md`）

- **Android 上 JSch 的 curve25519 不可用**：KEX 白名单必须含 ECDH（nistp256/384/521），
  否则连 OpenSSH 10 会 `Algorithm negotiation fail`。
- **Play 下载卡「等待中」**：可能是服务器 `/etc/gai.conf` 强制 IPv4 优先，而 Google Play
  CDN 的 IPv4:443 在部分 VPS 段不可用；注释 `precedence ::ffff:0:0/96 100` 后恢复（详情见
  [[Troubleshooting]]）。
- **keepAlive = 0 是关闭心跳**，不是 `delay(0)` 忙循环。
- **minSdk 33 的前台服务类型**：`specialUse` 是 API 34 才有的值，13 上必须走
  `ServiceCompat.startForeground(..., 0)`。
- **白名单空名单**：必须退化为 SYSTEM DNS 直连，否则假 IP 无路由 → 断网。
- **JSch 一条 Session 只有一个读线程**：`max_input_buffer_size` 必须 1MB，否则一个慢消费者
  会冻结整条会话的所有通道。
- **多语言**：用户可见文案不硬编码；四份 `values{,-en,-ru,-zh-rCN}` 同步；`HealthStep`/
  `ConnectStage` 持 `@StringRes`。
