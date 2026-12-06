# 测试与质量门禁

> 适用 **v1.3.7**。目标：让“改坏原有行为”在合并前必然变红，而不是靠人记得跑测试。

## 1. 当前基线

| 项 | 数值 |
|---|---|
| JVM 单测 | **927** 个（0 skipped），CI 每次执行 |
| instrumented | 15 个，PR 只编译；夜间在模拟器执行（2026-12 已跑通 15/15） |
| 覆盖率 | overall **31.35%**；关键包保持绝对下限（routing/exit/tunnel/model 等） |
| 变异冒烟 | **11** 处关键逻辑定点改坏，11/11 被用例抓到 |

## 2. 本地命令

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17

./gradlew testDebugUnitTest           # 单测
./gradlew ktlintCheck                 # 风格
./gradlew detekt                      # 静态规则
./gradlew lintDebug                   # Android Lint
./gradlew assembleDebug               # 编译检查
./gradlew assembleDebugAndroidTest    # androidTest 编译检查（无设备）
./gradlew connectedDebugAndroidTest   # 有设备时跑真机测试
./gradlew connectedDebugAndroidTest -PuniversalApk  # x86_64 模拟器：关闭 arm ABI split

# 覆盖率（JaCoCo，按需开启，不拖慢日常单测）
./gradlew createDebugUnitTestCoverageReport -Pcoverage
python3 scripts/check_coverage.py
```

## 3. 自动化门禁（CI）

`.github/workflows/ci.yml`：

1. ktlint / detekt / lint（分开跑，避免 runner OOM）；
2. `testDebugUnitTest` + 测试数量基线（`scripts/test-baseline.json`，当前 ≥927，skipped=0）；
3. 覆盖率报告 + ratchet（`scripts/coverage-baseline.json`，按包只升不降 + 关键包绝对下限）；
4. `assembleDebugAndroidTest`（androidTest 至少能编译）；
5. 失败上传 test-results / reports / coverage artifact。

`.github/workflows/android-nightly.yml`（每日 02:00 + 手动）：

- 模拟器 API 33 跑 `connectedDebugAndroidTest`：真实 Keystore、Room 5→7 迁移、DAO CAS/事务；
- 无 KVM runner 用 `ANDROID_I_WANT_MY_TCG=yes` 软件模拟；x86_64 模拟器用 `-PuniversalApk`
  构建 universal debug APK（arm-only split 会报 `0 compatible devices`）；
- 数据面用例重复 3 次抓 flaky；
- 变异冒烟 `scripts/mutation_smoke.py`（11 处）；
- 失败时先上传 reports/androidTest-results，再跑后续步骤，避免卡住导致证据丢失。

## 4. 测试卫生与防假绿

`TestHygieneTest` 扫描 `app/src/test/**/*.kt`，禁止：

- `assertTrue(true)` 等恒真断言；
- `assertEquals(x, x)` 自比较；
- Kotlin 裸 `assert(...)`（依赖 `-ea`）；
- `@Ignore` / `Assume.`（静默跳过）；
- `runCatching { ... }.isSuccess`（吞异常）。

关键用例还要求“改坏生产必须红”，本仓库已用变异冒烟固定 **11** 组：
Icmpv6 NS 偏移、RemoteLookup 查询 ID 零保护、RoutingApplyDecision 默认关闭组合、
DNS AAAA gate、通道候选/预算、SessionTeardown、池失败退避等。

## 5. 黄金与属性测试

- `DataPlaneSnapshotTest`：`render()` **逐字节 golden**（无 adb 现场唯一观测面）；
- `PacketChecksumPropertyTest`：固定种子 500 组 IPv4 头 + 400 组 IPv4/IPv6 TCP 段校验和自洽，
  10k 次查询 ID ∈ 1..65535；
- `DomainStatsCsvTest`：列顺序冻结 + RFC4180 转义；
- `StringResourceParityTest`：四份资源 × 四 locale 的 key/空值/照抄检查。

## 6. 新增测试的约定

1. **一个用例锁一条不变量**，名字写“行为 + 条件 + 期望”；
2. 禁止条件断言（`if (x != null) { assert… }`）——先 `assertNotNull`；
3. 等待必须可观测且有界（latch/条件轮询 + deadline）；`Thread.sleep` 只能用于制造积压/持锁窗口，
   且注释说明为什么不影响结论；
4. 关键用例做一次“临时删掉生产分支 → 用例必须红”的自检；
5. 新增测试后更新 `scripts/test-baseline.json`；有意的覆盖变化更新
   `scripts/coverage-baseline.json` 并在提交说明原因。

## 7. 覆盖缺口（已知）

- Compose 屏幕 UI 测试（需要 Hilt 测试运行器 + 模拟器）；
- `SshVpnService` / `VpnController` 编排状态机（已抽 `NetworkReconnectPolicy`、
  `ConnectIntent`、`shouldCleanupFailureSession` 等纯策略兜底）；
- PIT 全量变异（以 11 条定点变异冒烟替代）。

真实平台回归仍建议发版前跑一次真机验收清单：
`docs/specs/2026-10-18-device-verification-checklist.md`（S0–S55）。
