# 性能与质量演进

> 记录影响架构/数据面的关键决策与优化，避免后人“好心”改回已被证明有问题的实现。
> 细节与 file:line 以 `AGENTS.md` 与 `docs/specs/` 为准。

## 2026-09 · 数据面性能重写

- **TUN 单写者**：`TunWriter` + 有界队列；控制包非阻塞、回程/DNS 必须 `writeBlocking`。
  两类语义分开后，`writeToTun` 的 `@Synchronized` 失去存在前提（不是“实测通过”）。
- **出向背压**：`kotlinx Channel` + 连接级单槽；`trySend` 失败与单槽发布在同一把锁内。
  早期的 `ArrayBlockingQueue`+挂起槽在并发下丢数据，已删除，不要复活。
- **回程窗口闸门**：按客户端窗口 + `serverSeq/ack` 放行，批量组包 + 一次写 TUN；
  修复上行被 64KB/ACK-RTT 限死的问题（SYN-ACK 回显 WS）。
- **SSH IO 专用池**：`SshIoDispatcher`（core 16 / max 176）承载阻塞 JSch 读与回程中继；
  不用 `Dispatchers.IO.limitedParallelism`（排队会破坏连通性）。

## 2026-10 · 架构审计与可观测性

- F-01：连接 key 零分配、`ParsedPacket` 惰性地址（同帧读取，越帧计数自证）、CIDR raw 匹配。
- F-02：`TunSink` 两类语义 + 单写者队列；只有真写出去才计流量。
- F-03/F-04：快照文案抽纯函数；`markEstablished` 收敛为唯一建立入口（与 close 同锁）。
- 观测面：数据面快照（60s + 断开前强制）、故障归因、SSH 池/通道、饱和回执、TUN 队列、
  DNS 映射、域名统计、资源节；日志导出成为无 adb 现场唯一证据。
- 关键教训：快照周期必须对齐真实会话时长（30–50s），否则“零快照”。

## 2026-11 · 多出口、资源档位、统计

- **多出口**：每出口独立 SSH 池 + SOCKS；`ExitRuleParser` 文本规则（应用/域名/IP/CIDR/端口/
  default），简单模式只是视图；failover + 饱和回退；DNS 提升按会话门禁。
- **域名统计**：会话级聚合（4k/8k/20k 档位）、假 IP 反查、uid 归属（SYN 时反查）、
  建议复核与叠加层、CSV；P0 不落盘。
- **资源档位**：三层（档位/分类配额/单应用）+ 自动优化 + 看门狗；SSH 管道与发送队列保持
  1MB/128 的下限（低于会重新打开会话冻结/重传风暴）。
- **DNS/IPv6**：假 IP 宽限期与复用撤销；ICMPv6 NA/RA；IPv6 UDP 校验和 0 → 0xFFFF。
- **网络切换**：`registerNetworkCallback(NOT_VPN)` + VALIDATED 首次出现；闸门先于去重；
  500ms/2s 自适应去抖；重连不落 Disconnected、不计故障。

## 2026-12 · 1.3.5 质量收口

- 测试审计：40+ 处假测试/弱断言修复；新增卫生门禁、覆盖率 ratchet、用例基线、夜间真机、
  变异冒烟、黄金/属性测试（806 单测）。
- 补测直接发现 `Icmpv6Responder` 两个真实 bug（NS 偏移、NA 长度），已修并锁死。
- 修复 `AppUsageStore` 手动分类被 AUTO 覆盖、`AppUidLabels` 失败负缓存、`RemoteLookup`
  查询 ID 零值。

## 2026-12 · 1.3.7 全量审计与 CI 闭环

- OCR 全量 627 条发现逐条复核（328 confirmed / 150 needs verify / 149 false positive），
  20 个并行批次修复；单测 806 → 927，覆盖率 31.35%，变异冒烟 11/11。
- 数据面回归修复：上行背压重排/丢包、IPv6 粘包定界、SOCKS5 通道泄漏、TunWriter 竞态、
  DNS QR/ID 校验、回程缓存/关闭语义、SessionTeardown 取消清理。
- 启动期网络误重连：系统 VALIDATED 回调晚到不再触发整会话重连（预置当前物理网络）。
- Nightly instrumented 真正跑通：`setup-android` 包名、TCG、universal APK、
  serialization 1.8.1、报告提前上传；15/15 通过。
- 新增 `scripts/ci_autofix.py`：失败归因 → 重跑/OpenCode 修复 → 门禁 → autofix PR。
- 经验：**CI 红不一定是代码错**；基础设施/配置失败必须与代码失败分开归因，否则自动修复会
  为了“修绿”改坏门禁。

## 明确不做/已否决

- **UDP 中继 / UDP ASSOCIATE**：本地代理只监听 TCP；不要加“假 UDP 中继”。非 DNS UDP 明确
  丢弃并计数；ICMP 不可达无法促使 QUIC 回退。
- **`BoundedBackpressureQueue`**：并发 bug 已删，不要重新引入。
- **curve25519 依赖**：Android 上 JSch 的 MR-JAR 变体不生效，kex 必须留 ECDH。
- **`System.gc()`**：看门狗只裁可丢缓存，绝不主动 GC。
- **删除 `largeHeap`**：1.0.0 的 crash 防护产物，先靠看门狗。
