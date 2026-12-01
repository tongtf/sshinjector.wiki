# 密钥管理流程

> 三种来源：Keystore 生成 / 导入私钥 / 向导生成（与生成同路径）；私钥不出 Keystore。

```mermaid
flowchart TD
  subgraph GENERATE["生成（ECDSA P-256 / P-384）"]
    G1["KeyPairGenerator<br/>AndroidKeyStore"] --> G2["私钥不可导出<br/>需要时 BiometricPrompt 授权"]
  end
  subgraph IMPORT["导入（OpenSSH / PEM）"]
    I1["读取私钥 + 口令"] --> I2["AES-256-GCM 加密<br/>密钥托管 Android Keystore"]
    I2 --> I3["PKCS8 解析（Ed25519 需软件实现）"]
  end
  subgraph WIZARD["一键配置"]
    W1["ServerWizard 自动生成"] --> G1
  end
  G2 --> AUTH["JSch Identity 桥接<br/>Keystore 签名"]
  I3 --> AUTH
  AUTH --> SSH["SSH 公钥认证"]
  G2 --> PUB["导出公钥（OpenSSH 格式 / 二维码）"]
  I3 --> PUB
  PUB --> DEPLOY["部署到服务器 authorized_keys<br/>（一键配置自动完成）"]
  AUTH -. 指纹变化 .-> TOFU["TOFU：拒绝连接 + 提示重置指纹"]
```

要点：

- 私钥**永不离开** Keystore；导入私钥的 PEM+口令以 AES-GCM 落盘（`ssh_import_wrapper_aes`）。
- 生物识别门禁 **fail-closed**：需要认证但不可用时拒绝连接，不放行。
- 主机指纹以 DB 为权威源；「重置主机指纹」同时清 `servers.hostKeyFingerprint` 与 known_hosts。
- 硬件密钥签名 blob 必须符合 SSH 规范（`string alg ‖ string sig`；ECDSA 内层
  `mpint r ‖ mpint s`，高位需补 0x00）——1.3.5 已补内层断言。
- JSch 在 Android 上不支持 curve25519，需要 Ed25519 时显式配置 BC 实现；host key 顺序要把
  ecdsa/rsa 放前面，避免已存指纹因协商类型变化而失配。
