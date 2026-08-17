# VPN 启动时序

连接建立调用链：UI → VpnService → VpnController → 隧道插件 → 远端

<svg viewBox="0 0 1100 660" xmlns="http://www.w3.org/2000/svg" font-family="'Roboto',sans-serif">
    <defs>
      <marker id="arrow" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
        <polygon points="0 0, 8 3, 0 6" fill="#535f70"/>
      </marker>
      <marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
        <polygon points="0 0, 8 3, 0 6" fill="#1565c0"/>
      </marker>
    </defs>

    <!-- lifelines -->
    <line x1="120" y1="72" x2="120" y2="600" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="360" y1="72" x2="360" y2="600" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="600" y1="72" x2="600" y2="600" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="820" y1="72" x2="820" y2="600" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="1000" y1="72" x2="1000" y2="600" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>

    <!-- activation bars -->
    <rect x="356" y="96" width="8" height="440" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="596" y="216" width="8" height="264" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="816" y="296" width="8" height="64" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>

    <!-- actors -->
    <rect x="60" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="60" y="40" width="120" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="120" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">UI</text>
    <rect x="300" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="300" y="40" width="120" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="360" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">SshVpnService</text>
    <rect x="540" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="540" y="40" width="120" height="32" rx="6" fill="rgba(21,101,192,0.08)" stroke="#1565c0" stroke-width="1"/>
    <text x="600" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">VpnController</text>
    <rect x="760" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="760" y="40" width="120" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="820" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">TunnelPlugin</text>
    <rect x="940" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="940" y="40" width="120" height="32" rx="6" fill="rgba(25,28,32,0.03)" stroke="rgba(25,28,32,0.30)" stroke-width="1" stroke-dasharray="4,3"/>
    <text x="1000" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">远端 SSH</text>

    <!-- messages -->
    <line x1="120" y1="96" x2="356" y2="96" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="238" y="90" class="msg">startForegroundService(ACTION_CONNECT)</text>

    <path d="M 364,120 H 356" fill="none" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="380" y="124" class="msg">startForeground · establishVpnInterface()</text>

    <line x1="360" y1="152" x2="596" y2="152" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="478" y="146" class="msg">setVpnInterface(fd) · setProtectFunction</text>

    <line x1="360" y1="184" x2="596" y2="184" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="478" y="178" class="msg">connect(config, password)</text>

    <path d="M 604,216 H 596" fill="none" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="616" y="220" class="msg">updateState(Connecting) · TunnelConfig.Socks5</text>

    <line x1="600" y1="248" x2="816" y2="248" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="708" y="242" class="msg">startPlugin("socks5", cfg)</text>

    <line x1="820" y1="296" x2="996" y2="296" stroke="#2e5aa8" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="860" y="290" class="msg">connect() · 会话池 ×3</text>

    <path d="M 824,328 H 816" fill="none" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="836" y="332" class="msg">Socks5ProxyServer.start(1080)</text>

    <path d="M 604,384 H 596" fill="none" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="616" y="388" class="msg">DNI 配置 · 排除路由 · cleanup/delivery 协程</text>

    <line x1="600" y1="424" x2="356" y2="424" stroke="#1565c0" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="380" y="418" class="msg">updateState(Connected) · packetLoop</text>

    <line x1="600" y1="456" x2="356" y2="456" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="392" y="450" class="msg">serviceVpnState=Connected · setActiveServer</text>

    <line x1="360" y1="496" x2="124" y2="496" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="180" y="490" class="msg">通知栏状态更新</text>

    <!-- note -->
    <text x="60" y="560" fill="#73777f" font-size="11" font-family="'Geist Mono',monospace">
失败路径：connect() catch → lastError + serviceVpnState=Failed + disconnect()（SshVpnService:189-193）
断开路径：ACTION_DISCONNECT → disconnect() → 停隧道 · 关 TUN · stopSelf
全局设置：connect() 内 mergeGlobalSettings（SshVpnService:204）合并 mtu/keepAlive/IPv6
    </text>

    <!-- legend -->
    <line x1="24" y1="606" x2="1076" y2="606" stroke="rgba(25,28,32,0.10)" stroke-width="0.8"/>
    <text x="24" y="618" fill="#535f70" font-size="8" font-family="'Geist Mono',monospace" letter-spacing="0.14em">LEGEND</text>
    <line x1="120" y1="612" x2="160" y2="612" stroke="#535f70" stroke-width="1.2"/>
    <text x="168" y="615" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">调用</text>
    <line x1="236" y1="612" x2="276" y2="612" stroke="#2e5aa8" stroke-width="1.2"/>
    <text x="284" y="615" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">网络</text>
    <line x1="352" y1="612" x2="392" y2="612" stroke="#1565c0" stroke-width="1.2"/>
    <text x="400" y="615" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">状态回传</text>
  </svg>
