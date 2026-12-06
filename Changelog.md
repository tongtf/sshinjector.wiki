# 版本变更

> 完整变更与构建产物见 [GitHub Releases](https://github.com/tongtf/sshinjector/releases)。
> Release notes 由 git-cliff 从 Conventional Commits 生成。

## v1.3.7（2026-12-06）

**全量审计与修复**

- OCR 全量扫描 627 条发现，逐条人工复核：328 CONFIRMED / 150 NEEDS_VERIFY / 149 FALSE_POSITIVE，
  其中 225 条功能性缺陷进入修复清单；20 个并行批次落地。
- 单测 **806 → 927**（0 skipped）；覆盖率 **31.35%**；变异冒烟 **11/11** 被捕获。

**数据面 / 隧道**

- 上行背压重排与丢包、IPv6 粘包载荷定界、SOCKS5 异常通道泄漏、TunWriter 入队/关闭竞态。
- DNS 响应 QR/ID 校验（防串包/伪造）、非 A/AAAA 缓存 tag、protect 失败不再污染故障归因。
- 回程窗口/批量写/关闭语义、客户端半关闭先排空回程、`SessionTeardown` 取消时仍完成清理。
- 路由规则去重按网段归一、513 条上限拒绝写入、URL/CIDR 占位地址校验。
- 网络切换启动期误重连修复（系统 VALIDATED 回调晚到不再触发整会话重连）。

**SSH / 密钥 / 数据层**

- 服务器端点变化时指纹清空并入事务；known_hosts 读失败 fail-closed（不再静默 re-TOFU）。
- 导入密钥大小在写入前校验；生成别名改 UUID；exec `stderr` 从 sink 正确读取。
- Room 迁移 SQL 兼容 SQLite 3.32；Room 2.8.4 的 serialization 统一 1.8.1（修复 instrumented
  `AbstractMethodError`）。
- 域名/广告名单原子写、取消恢复状态、统计聚合/CSV/UID 归属边界修复。

**UI / 资源 / 观测**

- 多个 ViewModel 的代际/Mutex/取消/loading 修复；滑块与输入草稿不再逐帧落库或旋转丢失。
- 域名统计/多出口/白名单/服务器编辑等页面的竞态与空状态修复。
- 数据面快照与故障归因继续作为无 adb 现场唯一证据。

**CI / 工程**

- Nightly instrumented 修复：`setup-android` 包名、TCG 软件模拟、universal APK、报告提前上传。
- 新增 `scripts/ci_autofix.py`：GitHub Actions 失败监控 + 归因 + OpenCode 修复 + 门禁 + PR。
- CI artifact 409、覆盖率基线、AdBlock 测试 flake 修复。

## v1.3.6（2026-12-01）

- 使用帮助改为应用内可搜索离线手册。
- 首次引导 / 主操作 / 确认提示优化；服务器表单补齐填写提示；全局覆盖提示四语资源。
- Release notes 在 git-cliff 失败时回退 `git log` 生成。

## v1.3.5（2026-12-01）

**质量与回归防护**

- 修复测试套件中的 40+ 处假测试/无效断言/名不副实；新增 `TestHygieneTest` 门禁。
- 新增覆盖率 ratchet（JaCoCo，按包只升不降 + 关键包绝对下限）、测试数量基线。
- 新增夜间模拟器 `connectedDebugAndroidTest`（真实 Keystore / Room 迁移）与变异冒烟脚本。
- 单测从 729 → 806，0 skipped；新增黄金快照与随机属性测试。

**真实缺陷修复**

- `Icmpv6Responder`：NS Target Address 偏移 `+4 → +8`；NA 的 flags+reserved 5 → 4 字节。
  修复前 IPv6 假 IP 的邻居发现实际不可用（NA 要么不发出、要么 BufferOverflow）。
- `AppUsageStore`：自动优化不再覆盖 MANUAL 行的显式分类。
- `AppUidLabels`：解析失败结果不再永久缓存（应用刚安装/更新时不会整会话显示 `uid N`）。
- `RemoteLookup`：查询 ID 归一化，保证 1..65535、0 不出现。
- 修复用量刷盘失败中断断开链的问题。

**其他**

- 补 5 个零覆盖类的不变量测试（Socks5TunnelPlugin / RoutingRuleEditor / RoutingTableStore /
  JschTunnelChannel / PacketWriter）。
- 统计页筛选/排序、复核页状态机抽纯逻辑并补测。

## v1.3.4（2026-11-29）

- **minSdk 34 → 33**：支持仍停留在 Android 13 的厂商 ROM（此前会被安装器显示为“解析失败”）。
- 修复假 IP 宽限期误摘映射；SSH 会话断开单独归类为 `SESSION_LOST`（不再伪装成远端正常关闭）。
- guava 升级到 33.7.2（CVE-2026-102554）。

## v1.3.3（2026-11）

- 多出口规则**简单模式**：默认出口 + 应用例外 + 域名例外；高级文本模式保留 IP/CIDR/端口。
- 统计页/日志页「一键出口」、路由建议、规则导入导出与撤销。

## v1.3.2（2026-11）

- 热修 15 项：DNS 查询 ID 回绕、出口对账与快照、白名单空集、SYN-ACK 写失败、批量写失败、
  状态可见性等。
- 远端 clean EOF 先排空回程队列再关闭，修复无 Content-Length 响应偶发丢尾包。

## 更早版本

- v1.3.0–v1.3.1：多出口路由、出口健康与 failover。
- v1.2.x：域名访问统计、应用 uid 归属、远端解析、资源档位/用量/自动优化。
- v1.0.x：核心 VPN/SSH/SOCKS5、一键服务器配置、白名单、DNS 假 IP。

> 各版本的精确提交列表：`git log v1.3.6..v1.3.7 --oneline`。
