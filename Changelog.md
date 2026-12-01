# 版本变更

> 完整变更与构建产物见 [GitHub Releases](https://github.com/tongtf/sshinjector/releases)。
> Release notes 由 git-cliff 从 Conventional Commits 生成。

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

> 各版本的精确提交列表：`git log v1.3.4..v1.3.5 --oneline`。
