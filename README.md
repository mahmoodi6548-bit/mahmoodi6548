<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>CHAINLINK NODE v5.2</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    /* disable zoom */
    html, body {
      touch-action: pan-y; 
      max-width: 100%;
      overflow-x: hidden;
      background: #0b0e1a;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 12px 10px 30px;
      background: radial-gradient(circle at 20% 20%, #0f1a2b, #070a12 80%);
    }

    /* main container – mobile first 390px */
    .app {
      max-width: 390px;
      width: 100%;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
      position: relative;
    }

    /* glassmorphism + neon border */
    .glass {
      background: rgba(8, 18, 34, 0.65);
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      border: 1px solid rgba(0, 255, 255, 0.25);
      border-radius: 28px;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.8), 0 0 15px rgba(0, 255, 255, 0.2);
      padding: 18px 16px;
      transition: box-shadow 0.2s;
    }

    .glass-title {
      background: rgba(8, 18, 34, 0.5);
      backdrop-filter: blur(2px);
      -webkit-backdrop-filter: blur(2px);
      border: 1px solid rgba(0, 255, 255, 0.15);
      border-radius: 20px;
      padding: 14px 16px;
    }

    /* ----- HEADER ----- */
    .header {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
    }

    .title-group {
      display: flex;
      flex-direction: column;
    }

    .neon-title {
      font-size: 26px;
      font-weight: 700;
      letter-spacing: 0.5px;
      background: linear-gradient(135deg, #a0f0ff, #00ffff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 12px rgba(0, 255, 255, 0.5);
      line-height: 1.1;
    }

    .subtitle {
      font-size: 12px;
      font-weight: 400;
      color: #7e9bb5;
      letter-spacing: 1px;
      margin-top: 2px;
      text-transform: uppercase;
    }

    .badge-group {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: flex-end;
      margin-top: 4px;
    }

    .badge {
      background: rgba(0, 255, 255, 0.08);
      border: 1px solid #00ffff66;
      border-radius: 40px;
      padding: 2px 12px;
      font-size: 8px;
      font-weight: 600;
      color: #b0f0ff;
      letter-spacing: 0.4px;
      text-transform: uppercase;
      backdrop-filter: blur(2px);
      box-shadow: 0 0 8px #00ffff33;
      white-space: nowrap;
    }

    /* license */
    .license-card {
      text-align: center;
      padding: 8px 10px;
      margin: 4px 0 2px;
      border-radius: 40px;
      background: rgba(0, 255, 255, 0.03);
      border: 1px solid #00ffff55;
      box-shadow: 0 0 20px #00ffff22;
      font-size: 13px;
      font-weight: 500;
      color: #b0f5ff;
      letter-spacing: 0.5px;
      backdrop-filter: blur(2px);
    }

    /* status row */
    .status-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 4px 0 0;
    }

    .status-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .online-indicator {
      display: flex;
      align-items: center;
      gap: 6px;
      color: #b0e0ff;
      font-size: 12px;
      font-weight: 500;
    }

    .dot {
      width: 10px;
      height: 10px;
      background: #00ff88;
      border-radius: 50%;
      box-shadow: 0 0 12px #00ff88aa;
      animation: pulse-dot 2s infinite;
    }

    @keyframes pulse-dot {
      0% { opacity: 0.6; transform: scale(0.9); }
      50% { opacity: 1; transform: scale(1.2); }
      100% { opacity: 0.6; transform: scale(0.9); }
    }

    .peer-counter {
      color: #7e9bb5;
      font-size: 12px;
    }

    .help-icon {
      width: 28px;
      height: 28px;
      border-radius: 30px;
      background: rgba(0, 255, 255, 0.06);
      border: 1px solid #00ffff44;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #8ab5d0;
      font-weight: 700;
      font-size: 16px;
      cursor: default;
    }

    /* main stat */
    .stat-card {
      text-align: center;
      padding: 14px 10px 12px;
    }

    .stat-number {
      font-size: 64px;
      font-weight: 700;
      color: #e0f5ff;
      text-shadow: 0 0 25px #00ffff88, 0 0 60px #00ffff33;
      letter-spacing: 4px;
      line-height: 1;
    }

    .stat-label {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      color: #82aecb;
      font-size: 13px;
      font-weight: 500;
      letter-spacing: 2px;
      margin-top: 2px;
    }

    .search-icon {
      font-size: 18px;
      opacity: 0.8;
    }

    /* chain selection */
    .chain-section {
      padding: 10px 12px 14px;
    }

    .chain-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .chain-title {
      color: #b0e5ff;
      font-size: 15px;
      font-weight: 600;
      letter-spacing: 1px;
    }

    .chain-meta {
      color: #5f85a0;
      font-size: 11px;
      font-weight: 400;
    }

    .chain-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 8px;
      justify-content: flex-start;
    }

    .coin-btn {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      width: 54px;
      height: 54px;
      background: #0b1422;
      border-radius: 60px;
      border: 1.5px solid #1c3a4a;
      color: #6f8fa8;
      font-weight: 600;
      font-size: 11px;
      transition: 0.15s;
      box-shadow: 0 0 4px #00ffff22;
      cursor: default;
      letter-spacing: 0.3px;
    }

    .coin-btn.active {
      border-color: #00ffff;
      box-shadow: 0 0 22px #00ffff88, 0 0 8px #00ffff66;
      color: #d0f5ff;
      background: #0c1f30;
    }

    .coin-icon {
      font-size: 18px;
      margin-bottom: 2px;
      filter: drop-shadow(0 0 4px #00ffff44);
    }

    /* live feed */
    .feed-panel {
      padding: 14px 14px 12px;
    }

    .feed-content {
      background: #03070fcc;
      border-radius: 18px;
      padding: 12px 14px;
      border: 1px solid #00ffff33;
      box-shadow: inset 0 0 30px #00000088;
      font-family: 'JetBrains Mono', 'Fira Code', monospace;
      font-size: 10px;
      color: #a0d0e0;
      display: flex;
      flex-direction: column;
      gap: 6px;
      min-height: 150px;
    }

    .feed-line {
      display: flex;
      flex-wrap: wrap;
      border-bottom: 1px solid #00ffff0a;
      padding: 4px 0;
      letter-spacing: 0.3px;
    }

    .feed-line .highlight {
      color: #00ffff;
      font-weight: 600;
      text-shadow: 0 0 8px #00ffff66;
    }

    .feed-status {
      color: #7e9bb5;
      font-size: 11px;
      margin-top: 8px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-top: 1px solid #00ffff1a;
      padding-top: 8px;
    }

    .start-btn {
      width: 100%;
      padding: 14px 0;
      background: transparent;
      border: 1.5px solid #00ffffaa;
      border-radius: 60px;
      color: #aaf0ff;
      font-weight: 700;
      font-size: 17px;
      letter-spacing: 3px;
      text-shadow: 0 0 20px #00ffff66;
      box-shadow: 0 0 32px #00ffff33;
      background: rgba(0, 255, 255, 0.02);
      backdrop-filter: blur(2px);
      transition: 0.2s;
      cursor: pointer;
      margin: 4px 0 2px;
    }

    .start-btn:active {
      transform: scale(0.97);
      background: #00ffff18;
    }

    /* assets */
    .assets-card {
      padding: 12px 16px 16px;
    }

    .assets-title {
      color: #9ad0f0;
      font-size: 16px;
      font-weight: 600;
      letter-spacing: 2px;
      text-align: center;
      text-shadow: 0 0 18px #00ffff66;
      margin-bottom: 14px;
    }

    .asset-code-box {
      background: #060d1a;
      border-radius: 30px;
      padding: 14px 12px;
      border: 1px solid #00ffff44;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }

    .code-label {
      color: #b0d0e8;
      font-size: 15px;
      font-weight: 500;
    }

    .code-value {
      color: #e0f5ff;
      font-size: 22px;
      font-weight: 700;
      letter-spacing: 2px;
      text-shadow: 0 0 20px #00ffff77;
    }

    .asset-meta {
      display: flex;
      gap: 28px;
      justify-content: center;
      color: #8aadc5;
      font-size: 13px;
      margin: 6px 0 12px;
    }

    .input-group {
      display: flex;
      gap: 8px;
      margin-top: 6px;
    }

    .input-group input {
      flex: 1;
      background: #0b1422;
      border: 1px solid #1e4055;
      border-radius: 40px;
      padding: 12px 16px;
      color: #d0f0ff;
      font-size: 14px;
      outline: none;
      transition: 0.2s;
      min-width: 0;
    }

    .input-group input:focus {
      border-color: #00ffffaa;
      box-shadow: 0 0 20px #00ffff33;
    }

    .input-group button {
      background: rgba(0, 255, 255, 0.06);
      border: 1px solid #00ffff88;
      border-radius: 40px;
      padding: 0 22px;
      color: #b0f0ff;
      font-weight: 700;
      font-size: 14px;
      letter-spacing: 1px;
      transition: 0.15s;
      cursor: pointer;
      white-space: nowrap;
    }

    .input-group button:active {
      background: #00ffff22;
    }

    .error-msg {
      color: #ff5e7a;
      font-size: 12px;
      margin-top: 6px;
      min-height: 18px;
      text-shadow: 0 0 12px #ff005566;
      padding-left: 6px;
    }

    .bottom-actions {
      display: flex;
      gap: 12px;
      margin-top: 6px;
    }

    .bottom-btn {
      flex: 1;
      padding: 12px 0;
      background: transparent;
      border: 1px solid #00ffff55;
      border-radius: 40px;
      color: #b0e0f5;
      font-weight: 600;
      font-size: 14px;
      letter-spacing: 1px;
      transition: 0.15s;
      cursor: pointer;
      background: rgba(0, 255, 255, 0.02);
      backdrop-filter: blur(2px);
      text-align: center;
    }

    .bottom-btn:active {
      background: #00ffff18;
    }

    .hidden {
      display: none !important;
    }

    .text-cyan {
      color: #00ffff;
    }

    /* small adjustments */
    .mt-1 { margin-top: 6px; }
    .mb-1 { margin-bottom: 4px; }
    .gap-1 { gap: 4px; }

    /* scroll / feed animation */
    .feed-line {
      opacity: 0.9;
    }

    .feed-panel.running .feed-line {
      animation: flicker 3s infinite alternate;
    }

    @keyframes flicker {
      0% { opacity: 0.7; }
      100% { opacity: 1; }
    }

    .glow-pulse {
      animation: glow-pulse 2.4s infinite;
    }

    @keyframes glow-pulse {
      0% { box-shadow: 0 0 8px #00ffff33; }
      50% { box-shadow: 0 0 28px #00ffff88; }
      100% { box-shadow: 0 0 8px #00ffff33; }
    }
  </style>
</head>
<body>
<div class="app" id="app">

  <!-- HEADER -->
  <div class="glass header">
    <div class="header-top">
      <div class="title-group">
        <div class="neon-title">CHAINLINK NODE v5.2</div>
        <div class="subtitle">Distributed Ledger Observer</div>
      </div>
      <div class="badge-group">
        <span class="badge">NODE VERIFIED</span>
        <span class="badge">P2P ENCRYPTED</span>
        <span class="badge">NOISE XX</span>
      </div>
    </div>
  </div>

  <!-- LICENSE -->
  <div class="license-card" id="licenseDisplay">Licensed to: LIC-Z4ZO-XVJM-VPZB</div>

  <!-- STATUS ROW -->
  <div class="glass" style="padding: 10px 16px;">
    <div class="status-row">
      <div class="status-left">
        <span class="online-indicator"><span class="dot"></span> Online</span>
        <span class="peer-counter" id="peerCounter">Peers: 0</span>
      </div>
      <div class="help-icon">?</div>
    </div>
  </div>

  <!-- MAIN STAT -->
  <div class="glass stat-card">
    <div class="stat-number" id="blockCounter">0</div>
    <div class="stat-label">
      <span>BLOCKS PROCESSED</span>
      <span class="search-icon">⌕</span>
    </div>
  </div>

  <!-- CHAIN SELECTION -->
  <div class="glass chain-section">
    <div class="chain-header">
      <span class="chain-title">SELECT CHAIN</span>
      <span class="chain-meta" id="chainMeta">1 selected • 0 slots remaining</span>
    </div>
    <div class="chain-buttons" id="chainButtons">
      <div class="coin-btn" data-chain="BTC"><span class="coin-icon">₿</span>BTC</div>
      <div class="coin-btn" data-chain="ETH"><span class="coin-icon">⟠</span>ETH</div>
      <div class="coin-btn active" data-chain="BNB"><span class="coin-icon">◆</span>BNB</div>
      <div class="coin-btn" data-chain="TRX"><span class="coin-icon">↕</span>TRX</div>
      <div class="coin-btn" data-chain="LTC"><span class="coin-icon">Ł</span>LTC</div>
      <div class="coin-btn" data-chain="SOL"><span class="coin-icon">◎</span>SOL</div>
      <div class="coin-btn" data-chain="MATIC"><span class="coin-icon">◈</span>MATIC</div>
      <div class="coin-btn" data-chain="AVAX"><span class="coin-icon">▲</span>AVAX</div>
    </div>
  </div>

  <!-- LIVE FEED -->
  <div class="glass feed-panel" id="feedPanel">
    <div class="feed-content" id="feedContent">
      <div class="feed-line">[MERKLE] Merkle root verification <span class="highlight">[BNB]</span> block #5247612</div>
      <div class="feed-line">[TXPOOL] TX pool hydration • BNB block #5181472</div>
      <div class="feed-line">[ROUTE] Mesh routing • BNB p2p block #4694267</div>
      <div class="feed-line">[DECODE] Decode block fingerprint <span class="highlight">[BNB]</span> block #5973873</div>
      <div class="feed-status" id="feedStatus">⏸ Observer paused</div>
    </div>
  </div>

  <!-- START BUTTON -->
  <button class="start-btn" id="startBtn">▶ START OBSERVER</button>

  <!-- DETECTED ASSETS -->
  <div class="glass assets-card">
    <div class="assets-title">▼ DETECTED ASSETS ▼</div>
    <div class="asset-code-box">
      <span class="code-label">Your Code:</span>
      <span class="code-value" id="assetCode">98001</span>
    </div>
    <div class="asset-meta">
      <span id="assetPeers">Peers: 0</span>
      <span id="assetSlots">Slots: 1/3</span>
    </div>

    <div class="input-group">
      <input type="text" id="codeInput" placeholder="Enter 5-digit code" maxlength="5" inputmode="numeric">
      <button id="addBtn">ADD</button>
    </div>
    <div class="error-msg" id="errorMsg"></div>

    <div class="bottom-actions">
      <button class="bottom-btn" id="unlockBtn">UNLOCK ASSETS</button>
      <button class="bottom-btn" id="nodeInfoBtn">NODE INFO</button>
    </div>
  </div>
</div>

<script>
  (function() {
    // ----- state -----
    let running = false;
    let blockCount = 0;  // start from 0
    let peerCount = Math.floor(Math.random() * 400) + 500; // random 500-900
    let slotsUsed = 1; // 1/3
    let selectedChain = 'BNB';
    let feedInterval = null;
    let blockInterval = null;
    let peerInterval = null;

    const feedLines = [
      '[MERKLE] Merkle root verification [CHAIN] block #BLOCK',
      '[TXPOOL] TX pool hydration • CHAIN block #BLOCK',
      '[ROUTE] Mesh routing • CHAIN p2p block #BLOCK',
      '[DECODE] Decode block fingerprint [CHAIN] block #BLOCK'
    ];

    // DOM
    const blockEl = document.getElementById('blockCounter');
    const peerCounterEl = document.getElementById('peerCounter');
    const chainMetaEl = document.getElementById('chainMeta');
    const feedStatus = document.getElementById('feedStatus');
    const feedContent = document.getElementById('feedContent');
    const startBtn = document.getElementById('startBtn');
    const feedPanel = document.getElementById('feedPanel');
    const assetCode = document.getElementById('assetCode');
    const assetPeers = document.getElementById('assetPeers');
    const assetSlots = document.getElementById('assetSlots');
    const codeInput = document.getElementById('codeInput');
    const addBtn = document.getElementById('addBtn');
    const errorMsg = document.getElementById('errorMsg');
    const unlockBtn = document.getElementById('unlockBtn');
    const nodeInfoBtn = document.getElementById('nodeInfoBtn');
    const licenseDisplay = document.getElementById('licenseDisplay');

    // chain buttons
    const coinBtns = document.querySelectorAll('.coin-btn');

    // ----- helpers -----
    function generateRandomLicense() {
      const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
      let parts = [];
      for (let i = 0; i < 4; i++) {
        let part = '';
        for (let j = 0; j < 4; j++) {
          part += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        parts.push(part);
      }
      return `LIC-${parts[0]}-${parts[1]}-${parts[2]}-${parts[3]}`;
    }

    function updateLicense() {
      licenseDisplay.textContent = `Licensed to: ${generateRandomLicense()}`;
    }

    function updateChainMeta() {
      chainMetaEl.textContent = `1 selected • ${3 - slotsUsed} slots remaining`;
    }

    function updatePeerAndSlots() {
      peerCounterEl.textContent = `Peers: ${peerCount}`;
      assetPeers.textContent = `Peers: ${peerCount}`;
      assetSlots.textContent = `Slots: ${slotsUsed}/3`;
    }

    function updateBlockCounter() {
      blockEl.textContent = blockCount;
    }

    // set active chain
    function setActiveChain(chain) {
      coinBtns.forEach(btn => {
        const ch = btn.dataset.chain;
        if (ch === chain) {
          btn.classList.add('active');
        } else {
          btn.classList.remove('active');
        }
      });
      selectedChain = chain;
      // update feed lines with new chain
      updateFeedChain(chain);
    }

    function updateFeedChain(chain) {
      const lines = feedContent.querySelectorAll('.feed-line');
      if (lines.length >= 4) {
        const chainUpper = chain.toUpperCase();
        lines.forEach((line, idx) => {
          let text = line.textContent;
          const parts = feedLines[idx % feedLines.length]
            .replace(/\[CHAIN\]/g, `[${chainUpper}]`)
            .replace(/• CHAIN/g, `• ${chainUpper}`);
          const blockNum = 4000000 + Math.floor(Math.random() * 2000000);
          const finalText = parts.replace(/#BLOCK/g, `#${blockNum}`);
          const highlighted = finalText.replace(/\[([A-Z]+)\]/g, (match, p1) => {
            return `<span class="highlight">[${p1}]</span>`;
          });
          line.innerHTML = highlighted;
        });
      }
    }

    // generate random feed line (for animation)
    function getRandomFeedLine() {
      const chain = selectedChain.toUpperCase();
      const idx = Math.floor(Math.random() * feedLines.length);
      let line = feedLines[idx]
        .replace(/\[CHAIN\]/g, `[${chain}]`)
        .replace(/• CHAIN/g, `• ${chain}`);
      const blockNum = 4000000 + Math.floor(Math.random() * 2000000);
      line = line.replace(/#BLOCK/g, `#${blockNum}`);
      return line.replace(/\[([A-Z]+)\]/g, (match, p1) => `<span class="highlight">[${p1}]</span>`);
    }

    // add new feed line (first in, last out)
    function addFeedLine() {
      const lines = feedContent.querySelectorAll('.feed-line');
      if (lines.length >= 6) {
        const last = lines[lines.length - 1];
        if (last) last.remove();
      }
      const newLine = document.createElement('div');
      newLine.className = 'feed-line';
      newLine.innerHTML = getRandomFeedLine();
      const statusDiv = feedContent.querySelector('.feed-status');
      feedContent.insertBefore(newLine, statusDiv);
    }

    // reset feed to default lines
    function resetFeed(chain) {
      const status = feedContent.querySelector('.feed-status');
      feedContent.querySelectorAll('.feed-line').forEach(el => el.remove());
      const defaultLines = [
        `[MERKLE] Merkle root verification <span class="highlight">[${chain}]</span> block #5247612`,
        `[TXPOOL] TX pool hydration • ${chain} block #5181472`,
        `[ROUTE] Mesh routing • ${chain} p2p block #4694267`,
        `[DECODE] Decode block fingerprint <span class="highlight">[${chain}]</span> block #5973873`
      ];
      defaultLines.forEach(text => {
        const div = document.createElement('div');
        div.className = 'feed-line';
        div.innerHTML = text;
        feedContent.insertBefore(div, status);
      });
    }

    // ----- start / stop observer -----
    function startObserver() {
      if (running) return;
      running = true;
      feedStatus.innerHTML = '▶ Observer running';
      feedPanel.classList.add('running');
      startBtn.textContent = '⏹ STOP OBSERVER';
      
      // reset block count to 0 when starting
      blockCount = 0;
      updateBlockCounter();
      
      // reset feed lines with current chain
      resetFeed(selectedChain.toUpperCase());
      
      // start intervals
      if (feedInterval) clearInterval(feedInterval);
      feedInterval = setInterval(() => {
        addFeedLine();
      }, 1800);

      if (blockInterval) clearInterval(blockInterval);
      blockInterval = setInterval(() => {
        blockCount += 1;
        updateBlockCounter();
      }, 2400);

      // peer random update
      if (peerInterval) clearInterval(peerInterval);
      peerInterval = setInterval(() => {
        // random peer between 500-900
        peerCount = Math.floor(Math.random() * 400) + 500;
        updatePeerAndSlots();
      }, 3000);
    }

    function stopObserver() {
      if (!running) return;
      running = false;
      feedStatus.innerHTML = '⏸ Observer paused';
      feedPanel.classList.remove('running');
      startBtn.textContent = '▶ START OBSERVER';
      if (feedInterval) clearInterval(feedInterval);
      if (blockInterval) clearInterval(blockInterval);
      if (peerInterval) clearInterval(peerInterval);
      feedInterval = null;
      blockInterval = null;
      peerInterval = null;
    }

    function toggleObserver() {
      if (running) stopObserver();
      else startObserver();
    }

    // ----- add code validation -----
    function validateAndAddCode() {
      const val = codeInput.value.trim();
      if (!/^\d{5}$/.test(val)) {
        errorMsg.textContent = 'Enter a valid 5-digit code';
        return;
      }
      errorMsg.textContent = '';
      assetCode.textContent = val;
      if (slotsUsed < 3) {
        slotsUsed = Math.min(3, slotsUsed + 1);
        updateChainMeta();
        updatePeerAndSlots();
      }
      codeInput.value = '';
    }

    // ----- init -----
    function init() {
      // set initial random license
      updateLicense();
      
      // set default active BNB
      setActiveChain('BNB');
      resetFeed('BNB');
      updateChainMeta();
      updatePeerAndSlots();
      updateBlockCounter(); // blockCount = 0

      // chain click
      coinBtns.forEach(btn => {
        btn.addEventListener('click', function(e) {
          const chain = this.dataset.chain;
          setActiveChain(chain);
          if (!running) {
            resetFeed(chain.toUpperCase());
          }
          updateChainMeta();
        });
      });

      startBtn.addEventListener('click', toggleObserver);

      addBtn.addEventListener('click', validateAndAddCode);
      codeInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') validateAndAddCode();
      });

      // bottom buttons (dummy actions)
      unlockBtn.addEventListener('click', function() {
        alert('🔓 UNLOCK ASSETS (simulated)');
      });
      nodeInfoBtn.addEventListener('click', function() {
        alert('📡 NODE INFO • Chainlink v5.2\nPeer count: ' + peerCount + '\nSlots: ' + slotsUsed + '/3');
      });

      // update license every 10 seconds
      setInterval(updateLicense, 10000);
    }

    init();
  })();
</script>
</body>
</html>
