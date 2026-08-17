# TCP 数据通路时序

一条连接从 SYN 到双向中继 · 出向背压 + 回向直通

<svg viewBox="0 0 1100 800" xmlns="http://www.w3.org/2000/svg" font-family="'Roboto',sans-serif">
    <defs>
      <marker id="arrow" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
        <polygon points="0 0, 8 3, 0 6" fill="#535f70"/>
      </marker>
      <marker id="arrow-dash" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
        <polygon points="0 0, 8 3, 0 6" fill="#73777f"/>
      </marker>
      <marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
        <polygon points="0 0, 8 3, 0 6" fill="#1565c0"/>
      </marker>
    </defs>

    <!-- lifelines -->
    <line x1="120" y1="72" x2="120" y2="740" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="360" y1="72" x2="360" y2="740" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="600" y1="72" x2="600" y2="740" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="820" y1="72" x2="820" y2="740" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>
    <line x1="1000" y1="72" x2="1000" y2="740" stroke="rgba(25,28,32,0.20)" stroke-width="1" stroke-dasharray="3,3"/>

    <!-- activation bars -->
    <rect x="356" y="96" width="8" height="330" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="596" y="168" width="8" height="220" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="816" y="288" width="8" height="80" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="596" y="496" width="8" height="200" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="816" y="536" width="8" height="120" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>
    <rect x="356" y="456" width="8" height="280" fill="rgba(25,28,32,0.06)" stroke="#535f70" stroke-width="0.8"/>

    <!-- actors -->
    <rect x="48" y="40" width="144" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="48" y="40" width="144" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="120" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">App · TUN</text>
    <rect x="288" y="40" width="144" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="288" y="40" width="144" height="32" rx="6" fill="rgba(21,101,192,0.08)" stroke="#1565c0" stroke-width="1"/>
    <text x="360" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">TcpStateMachine</text>
    <rect x="528" y="40" width="144" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="528" y="40" width="144" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="600" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">Socks5ProxyServer</text>
    <rect x="748" y="40" width="144" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="748" y="40" width="144" height="32" rx="6" fill="#ffffff" stroke="#191c20" stroke-width="1"/>
    <text x="820" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">JschSshClient</text>
    <rect x="940" y="40" width="120" height="32" rx="6" fill="#f8f9ff"/>
    <rect x="940" y="40" width="120" height="32" rx="6" fill="rgba(25,28,32,0.03)" stroke="rgba(25,28,32,0.30)" stroke-width="1" stroke-dasharray="4,3"/>
    <text x="1000" y="60" fill="#191c20" font-size="11" font-weight="600" text-anchor="middle">远端 SSH</text>

    <!-- establish -->
    <line x1="120" y1="96" x2="356" y2="96" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="238" y="90" class="msg">SYN 包</text>
    <path d="M 364,128 H 356" fill="none" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="380" y="132" class="msg">分配连接 · SynSent</text>
    <line x1="360" y1="168" x2="596" y2="168" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="432" y="162" class="msg">SocketChannel → 127.0.0.1:1080</text>
    <line x1="360" y1="208" x2="596" y2="208" stroke="#73777f" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arrow-dash)"/>
    <text x="408" y="202" class="msg">registerTunCallback(localPort)</text>
    <line x1="360" y1="248" x2="596" y2="248" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="416" y="242" class="msg">SOCKS5 握手 + CONNECT(域名/IP)</text>
    <line x1="600" y1="288" x2="816" y2="288" stroke="#2e5aa8" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="672" y="282" class="msg">createDirectChannel(host, port)</text>
    <line x1="820" y1="328" x2="996" y2="328" stroke="#2e5aa8" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="856" y="322" class="msg">channel.connect()</text>
    <line x1="600" y1="368" x2="364" y2="368" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="412" y="362" class="msg">rep=0 · Established</text>
    <line x1="360" y1="408" x2="124" y2="408" stroke="#1565c0" stroke-width="1.2" marker-end="url(#arrow-accent)"/>
    <text x="168" y="402" class="msg">SYN-ACK → TUN</text>

    <!-- outgoing data -->
    <line x1="120" y1="456" x2="356" y2="456" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="238" y="450" class="msg">数据包（payload）</text>
    <line x1="360" y1="496" x2="596" y2="496" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="428" y="490" class="msg">forwardToSocks · 写 socket</text>
    <line x1="600" y1="536" x2="816" y2="536" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="660" y="530" class="msg">enqueueToSsh → Channel(256)</text>
    <line x1="820" y1="576" x2="996" y2="576" stroke="#2e5aa8" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="852" y="570" class="msg">write + flush</text>

    <!-- return path -->
    <line x1="1000" y1="616" x2="824" y2="616" stroke="#2e5aa8" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="880" y="610" class="msg">input.read（阻塞 · ssh-io）</text>
    <line x1="820" y1="656" x2="604" y2="656" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="660" y="650" class="msg">relayFromTarget 读回向</text>
    <line x1="600" y1="696" x2="364" y2="696" stroke="#1565c0" stroke-width="1.2" marker-end="url(#arrow-accent)"/>
    <text x="424" y="690" class="msg">callback(data, off, len) · 零拷贝</text>
    <line x1="360" y1="736" x2="124" y2="736" stroke="#535f70" stroke-width="1.2" marker-end="url(#arrow)"/>
    <text x="164" y="730" class="msg">buildTcpResponsePacket → TUN</text>

    <!-- legend -->
    <line x1="24" y1="768" x2="1076" y2="768" stroke="rgba(25,28,32,0.10)" stroke-width="0.8"/>
    <text x="24" y="780" fill="#535f70" font-size="8" font-family="'Geist Mono',monospace" letter-spacing="0.14em">LEGEND</text>
    <line x1="120" y1="774" x2="160" y2="774" stroke="#535f70" stroke-width="1.2"/>
    <text x="168" y="777" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">调用 / 数据</text>
    <line x1="244" y1="774" x2="284" y2="774" stroke="#2e5aa8" stroke-width="1.2"/>
    <text x="292" y="777" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">网络 / SSH</text>
    <line x1="352" y1="774" x2="392" y2="774" stroke="#1565c0" stroke-width="1.2"/>
    <text x="400" y="777" fill="#73777f" font-size="9" font-family="'Geist Mono',monospace">回向直通</text>
  </svg>
