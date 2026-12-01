# 服务器一键配置流程

> `ServerWizard → ServerProvisioner`；脚本 SHA-256 本机 + 远端双重校验，凭证只用于本次配置、不入库。

```mermaid
flowchart TD
  W["向导 4 步：服务器 / 登录 / 配置 / 完成"] --> KEY["本地生成 ECDSA P-256 密钥对<br/>（受生物识别设置保护）"]
  KEY --> PRIV["权限探测<br/>root → sudo -n → sudo -S（密码走 stdin）"]
  PRIV -- 都失败 --> LOCALONLY["LocalOnly：仅保存本机配置<br/>需手动部署公钥"]
  PRIV -- 成功 --> HASH["读取 assets 脚本<br/>比对 SETUP_SCRIPT_SHA256"]
  HASH -- 不符 --> TAMPER["TamperDetected：中止"]
  HASH -- 通过 --> UP1["上传脚本 /tmp/sshinjector_setup_<runId>.sh<br/>远端 sha256sum 比对"]
  UP1 --> UP2["上传公钥（stdin，不拼 shell）"]
  UP2 --> EXEC["执行脚本（sh 脚本 公钥路径）"]
  EXEC --> VERIFY["验证：id sshproxy +<br/>grep 'Match User sshproxy' 或 dropbear marker"]
  VERIFY --> BACKEND{"后端"}
  BACKEND -- OpenSSH --> FULL["完整加固：chroot / 仅公钥 /<br/>chattr +i / sshd -t + reload"]
  BACKEND -- dropbear/OpenWrt --> BASIC["基础模式：建号 + 锁密码 + 公钥<br/>marker /etc/dropbear/sshinjector.configured"]
  FULL --> SAVE["保存服务器：用户名 sshproxy<br/>密钥指向生成的 key"]
  BASIC --> SAVE
  SAVE --> DONE["完成（含 6 个子步骤状态）"]
```

- 入口：**设置 → 服务器管理 → 右上角「+」→「一键服务器配置」**（首页「+」是手动添加）。
- `runId` 每次向导生成，所有 exec 复用同一路径（旧实现用 shell `$$` 会因新会话失配）。
- 无 root/sudo 时仍生成密钥并允许保存，只是需要手动部署公钥。
- 服务端手动命令、幂等与回滚见 [[Server-Setup]]。
