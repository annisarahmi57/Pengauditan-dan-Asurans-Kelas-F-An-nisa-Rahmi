<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anatomi Interaktif Mesin Inspeksi Audit — PT NDU (P1) & PT Solaria (P2)</title>
  <style>
    :root {
      --bg-color: #13111c;
      --card-bg: #1e1b2e;
      --card-inner: #161324;
      --text-color: #f4f2ff;
      --text-muted: #a69ec4;
      --accent-lilac: #a78bfa;
      --accent-lilac-deep: #7c3aed;
      --accent-green: #34d399;
      --accent-red: #f87171;
      --accent-amber: #fbbf24;
      --accent-blue: #38bdf8;
      --border-color: #342e52;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    body {
      background: radial-gradient(circle at top right, #231d3b 0%, var(--bg-color) 65%);
      color: var(--text-color);
      padding: 20px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    header {
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 16px 22px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
    }
    .header-left h1 {
      font-size: 1.35rem;
      color: var(--accent-lilac);
      letter-spacing: 0.3px;
      margin-bottom: 4px;
    }
    .header-left p {
      font-size: 0.85rem;
      color: var(--text-muted);
    }
    .header-badges {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }
    .badge {
      padding: 5px 11px;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: 600;
      border: 1px solid var(--border-color);
      background: var(--card-inner);
      color: #ddd6fe;
    }
    .mode-switch {
      display: flex;
      background: var(--card-inner);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 4px;
      gap: 4px;
    }
    .mode-btn {
      background: transparent;
      color: var(--text-muted);
      border: none;
      padding: 7px 14px;
      border-radius: 7px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .mode-btn.active {
      background: var(--accent-lilac-deep);
      color: #ffffff;
      box-shadow: 0 2px 8px rgba(124, 58, 237, 0.45);
    }

    .main-container {
      display: grid;
      grid-template-columns: 1.85fr 1.15fr;
      gap: 18px;
      align-items: start;
    }
    @media (max-width: 960px) {
      .main-container { grid-template-columns: 1fr; }
    }

    /* Framed Anatomy Card */
    .interactive-viewport {
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      position: relative;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    .frame-meta-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'Consolas', monospace;
      font-size: 0.78rem;
      color: var(--text-muted);
      border-bottom: 1px dashed var(--border-color);
      padding-bottom: 8px;
    }
    .frame-meta-top .fig-id {
      color: var(--accent-lilac);
      font-weight: bold;
    }

    svg {
      width: 100%;
      height: auto;
      max-height: 455px;
      filter: drop-shadow(0 14px 18px rgba(0, 0, 0, 0.45));
      user-select: none;
    }
    .iso-part {
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), filter 0.25s ease;
      cursor: pointer;
      transform-box: fill-box;
      transform-origin: center;
    }
    .iso-part:hover {
      filter: brightness(1.22) drop-shadow(0 0 12px rgba(167, 139, 250, 0.45));
      transform: translateY(-4px);
    }
    .iso-part.selected {
      filter: brightness(1.3) drop-shadow(0 0 16px rgba(167, 139, 250, 0.75));
      transform: translateY(-6px);
    }

    .laser-beam {
      stroke: var(--accent-red);
      stroke-width: 2.8;
      stroke-dasharray: 6 4;
      animation: laserPulse 0.9s infinite linear;
    }
    @keyframes laserPulse {
      from { stroke-dashoffset: 20; }
      to { stroke-dashoffset: 0; }
    }
    .pulse-ring {
      animation: pulseRing 2s infinite ease-in-out;
      transform-box: fill-box;
      transform-origin: center;
    }
    @keyframes pulseRing {
      0%, 100% { opacity: 0.9; transform: scale(1); }
      50% { opacity: 0.35; transform: scale(1.16); }
    }

    .inspector-popup {
      background: rgba(22, 19, 36, 0.96);
      border: 1px solid var(--accent-lilac);
      border-left: 4px solid var(--accent-lilac);
      border-radius: 10px;
      padding: 14px 16px;
      animation: fadeIn 0.25s ease;
    }
    .inspector-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      gap: 8px;
      flex-wrap: wrap;
    }
    .inspector-popup h4 {
      color: var(--accent-amber);
      font-size: 0.96rem;
    }
    .inspector-tag {
      font-family: monospace;
      font-size: 0.74rem;
      padding: 2px 8px;
      border-radius: 6px;
      background: #2e264d;
      color: #ddd6fe;
    }
    .inspector-popup p {
      font-size: 0.83rem;
      color: #d8d3ec;
      line-height: 1.5;
      margin-bottom: 8px;
    }
    .inspector-aje {
      font-family: monospace;
      font-size: 0.8rem;
      background: #0d0b14;
      border: 1px solid var(--border-color);
      padding: 8px 10px;
      border-radius: 7px;
      color: var(--accent-green);
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .frame-meta-bottom {
      display: flex;
      justify-content: space-between;
      font-family: 'Consolas', monospace;
      font-size: 0.75rem;
      color: var(--text-muted);
      padding-top: 6px;
      border-top: 1px dashed var(--border-color);
    }

    /* Controls & Live Readout Panel */
    .controls-panel {
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    .controls-panel h2 {
      font-size: 0.98rem;
      color: var(--accent-lilac);
      border-bottom: 1px solid var(--border-color);
      padding-bottom: 7px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .module-card {
      background: var(--card-inner);
      border: 1px solid var(--border-color);
      border-radius: 9px;
      padding: 10px 12px;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .module-card:hover {
      border-color: var(--accent-lilac);
      transform: translateX(3px);
    }
    .module-card.active {
      border-color: var(--accent-lilac);
      background: #272042;
      box-shadow: 0 0 0 1px rgba(167, 139, 250, 0.35);
    }
    .module-card h3 {
      font-size: 0.88rem;
      color: var(--accent-amber);
      margin-bottom: 3px;
    }
    .module-card p {
      font-size: 0.77rem;
      color: var(--text-muted);
      line-height: 1.35;
    }

    .aje-toggles {
      background: var(--card-inner);
      border: 1px solid var(--border-color);
      border-radius: 9px;
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .aje-toggles label {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.78rem;
      color: #e2ddf7;
      cursor: pointer;
    }
    .aje-toggles input[type="checkbox"] {
      accent-color: var(--accent-lilac);
      width: 15px;
      height: 15px;
    }

    .readout-box {
      background: #0d0b14;
      border: 1px solid var(--accent-lilac-deep);
      border-radius: 10px;
      padding: 13px 14px;
      font-family: 'Consolas', monospace;
    }
    .readout-row {
      display: flex;
      justify-content: space-between;
      margin-bottom: 6px;
      font-size: 0.81rem;
      gap: 8px;
    }
    .readout-row.divider {
      border-top: 1px solid #2c2547;
      padding-top: 6px;
      margin-top: 6px;
    }
    .readout-val { font-weight: bold; text-align: right; }
    .val-green { color: var(--accent-green); }
    .val-red { color: var(--accent-red); }
    .val-amber { color: var(--accent-amber); }
    .val-blue { color: var(--accent-blue); }
    .val-lilac { color: var(--accent-lilac); }

    .hidden { display: none !important; }
    footer {
      text-align: center;
      font-size: 0.76rem;
      color: var(--text-muted);
      padding: 4px;
    }
  </style>
</head>
<body>

  <header>
    <div class="header-left">
      <h1>MESIN INSPEKSI AUDIT SIKLUS PENJUALAN & SAMPLING</h1>
      <p>Simulasi Anatomi Isometrik & Rekonsiliasi KKP Real-Time — Kontinuitas Pertemuan 1 (PT NDU) & Pertemuan 2 (PT Solaria)</p>
    </div>
    <div class="header-badges">
      <span class="badge">KKP Indeks A.100</span>
      <span class="badge">SA 315 / 320 / 330 / 450 / 500 / 530</span>
      <div class="mode-switch">
        <button class="mode-btn active" id="btnCaseP1" onclick="switchCase('P1')">Kasus P1: PT NDU (2023)</button>
        <button class="mode-btn" id="btnCaseP2" onclick="switchCase('P2')">Kasus P2: PT Solaria (2024)</button>
      </div>
    </div>
  </header>

  <div class="main-container">
    <!-- VIEWPORT VISUAL ISOMETRIK -->
    <div class="interactive-viewport">
      <div class="frame-meta-top">
        <span class="fig-id" id="figIdLabel">FIG. 01 — AUDIT INSPECTION RIG (PT NDU)</span>
        <span id="figStdLabel">ARENS CH. 14 | PSAK 72 | MATERIALITAS PM Rp 68,5 JT</span>
      </div>

      <!-- SVG MESIN ISOMETRIK -->
      <svg viewBox="0 0 820 470" id="anatomySvg" aria-label="Mesin Inspeksi Audit Isometrik">
        <defs>
          <linearGradient id="baseTop" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#282242" />
            <stop offset="100%" stop-color="#19152b" />
          </linearGradient>
          <linearGradient id="railGrad" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#4c4375" />
            <stop offset="100%" stop-color="#7c6fb0" />
          </linearGradient>
        </defs>

        <!-- Rubber Leveling Feet (4 corners) -->
        <ellipse cx="120" cy="285" rx="16" ry="8" fill="#090710" />
        <ellipse cx="410" cy="432" rx="18" ry="9" fill="#090710" />
        <ellipse cx="700" cy="285" rx="16" ry="8" fill="#090710" />

        <!-- Heavy Milled Baseplate (Isometric Deck) -->
        <polygon points="100,245 410,95 720,245 410,395" fill="url(#baseTop)" stroke="#4c4375" stroke-width="2.5" />
        <polygon points="100,245 410,395 410,425 100,275" fill="#141024" stroke="#312a4d" stroke-width="1.5" />
        <polygon points="720,245 410,395 410,425 720,275" fill="#0c0a17" stroke="#251f3b" stroke-width="1.5" />

        <!-- Corner Fastener Bolts -->
        <circle cx="132" cy="245" r="3.5" fill="#94a3b8" />
        <circle cx="410" cy="112" r="3.5" fill="#94a3b8" />
        <circle cx="688" cy="245" r="3.5" fill="#94a3b8" />
        <circle cx="410" cy="378" r="3.5" fill="#94a3b8" />

        <!-- Calibrated Isometric Grid & Conveyor Tracks -->
        <path d="M 190,201 L 500,351 M 280,158 L 590,308 M 360,119 L 670,269" stroke="#352e54" stroke-width="1" stroke-dasharray="4 4" />
        <path d="M 190,289 L 500,139 M 280,332 L 590,182 M 360,371 L 670,221" stroke="#352e54" stroke-width="1" stroke-dasharray="4 4" />

        <!-- Linear Guide Rails Connecting Modules -->
        <line x1="255" y1="215" x2="395" y2="147" stroke="url(#railGrad)" stroke-width="5" stroke-linecap="round" />
        <line x1="415" y1="157" x2="535" y2="215" stroke="url(#railGrad)" stroke-width="5" stroke-linecap="round" />
        <line x1="515" y1="245" x2="395" y2="303" stroke="url(#railGrad)" stroke-width="5" stroke-linecap="round" />
        <line x1="265" y1="235" x2="375" y2="288" stroke="url(#railGrad)" stroke-width="4" stroke-dasharray="6 4" />

        <!-- MODUL 1: Cutoff & Sham Sales Ejector (Left) -->
        <g id="mod1" class="iso-part selected" onclick="selectModule(1)">
          <!-- Pedestal -->
          <polygon points="185,222 255,188 310,215 240,249" fill="#f87171" stroke="#fecaca" stroke-width="1" />
          <polygon points="185,222 240,249 240,288 185,261" fill="#dc2626" />
          <polygon points="310,215 240,249 240,288 310,254" fill="#991b1b" />
          <!-- Laser Turret Head -->
          <polygon points="222,192 252,177 278,190 248,205" fill="#fca5a5" />
          <polygon points="222,192 248,205 248,220 222,207" fill="#ef4444" />
          <polygon points="278,190 248,205 248,220 278,205" fill="#b91c1c" />
          <line x1="250" y1="130" x2="250" y2="188" class="laser-beam" />
          <circle cx="250" cy="188" r="7" fill="#fef08a" class="pulse-ring" />
          <text x="152" y="168" fill="#fca5a5" font-size="11.5" font-weight="bold" id="svgLabel1">M1: Sham Sales &amp; Cutoff</text>
          <text x="152" y="182" fill="#e2e8f0" font-size="9.5" id="svgSub1">INV-9903 / INV-9904</text>
        </g>

        <!-- MODUL 2: Completeness & Cutoff Scanner (Top Center) -->
        <g id="mod2" class="iso-part" onclick="selectModule(2)">
          <polygon points="355,142 425,108 480,135 410,169" fill="#38bdf8" stroke="#bae6fd" stroke-width="1" />
          <polygon points="355,142 410,169 410,206 355,179" fill="#0284c7" />
          <polygon points="480,135 410,169 410,206 480,172" fill="#0369a1" />
          <!-- Dial Indicator Gauge -->
          <circle cx="418" cy="138" r="14" fill="#0f172a" stroke="#7dd3fc" stroke-width="2" />
          <line x1="418" y1="138" x2="426" y2="130" stroke="#34d399" stroke-width="2.2" stroke-linecap="round" />
          <circle cx="418" cy="138" r="2.5" fill="#38bdf8" />
          <text x="355" y="92" fill="#7dd3fc" font-size="11.5" font-weight="bold" id="svgLabel2">M2: Completeness Caliper</text>
          <text x="355" y="105" fill="#e2e8f0" font-size="9.5" id="svgSub2">BL-5504 &amp; RR-3168</text>
        </g>

        <!-- MODUL 3: Credit Memo & Write-off Valve (Right) -->
        <g id="mod3" class="iso-part" onclick="selectModule(3)">
          <polygon points="505,215 575,181 630,208 560,242" fill="#fbbf24" stroke="#fef3c7" stroke-width="1" />
          <polygon points="505,215 560,242 560,279 505,252" fill="#d97706" />
          <polygon points="630,208 560,242 560,279 630,245" fill="#92400e" />
          <!-- Knurled Pressure Knob -->
          <ellipse cx="568" cy="206" rx="16" ry="9" fill="#fef08a" stroke="#b45309" stroke-width="1.5" />
          <rect x="562" y="191" width="12" height="15" fill="#f59e0b" />
          <ellipse cx="568" cy="191" rx="10" ry="5" fill="#fde68a" />
          <text x="515" y="168" fill="#fde68a" font-size="11.5" font-weight="bold" id="svgLabel3">M3: Retur &amp; Write-off Valve</text>
          <text x="515" y="181" fill="#e2e8f0" font-size="9.5" id="svgSub3">MC-402 &amp; WO-088</text>
        </g>

        <!-- MODUL 4: Cash Lapping & SoD Chrono-Trap (Bottom Center) -->
        <g id="mod4" class="iso-part" onclick="selectModule(4)">
          <polygon points="345,286 415,252 470,279 400,313" fill="#a78bfa" stroke="#ede9fe" stroke-width="1" />
          <polygon points="345,286 400,313 400,350 345,323" fill="#7c3aed" />
          <polygon points="470,279 400,313 400,350 470,316" fill="#5b21b6" />
          <!-- Lapping Status LED & Ring -->
          <circle cx="408" cy="283" r="12" fill="#1e1b4b" stroke="#ddd6fe" stroke-width="2" />
          <circle cx="408" cy="283" r="6" fill="#fbbf24" class="pulse-ring" />
          <text x="330" y="370" fill="#ddd6fe" font-size="11.5" font-weight="bold" id="svgLabel4">M4: Lapping &amp; SoD Timer</text>
          <text x="330" y="384" fill="#cbd5e1" font-size="9.5" id="svgSub4">Sdri. Rina | CR-1102</text>
        </g>

        <!-- Central Materiality Core Gauge -->
        <g>
          <polygon points="375,212 410,195 445,212 410,229" fill="#0f172a" stroke="#a78bfa" stroke-width="1.5" />
          <text x="410" y="216" text-anchor="middle" fill="#34d399" font-size="9.5" font-weight="bold" id="coreGaugeTxt">KKP A.100</text>
        </g>
      </svg>

      <!-- Dynamic Popup Inspector -->
      <div id="inspectorPopup" class="inspector-popup">
        <div class="inspector-header">
          <h4 id="popupTitle">Memuat Modul...</h4>
          <span class="inspector-tag" id="popupTag">REF KKP</span>
        </div>
        <p id="popupDesc"></p>
        <div class="inspector-aje" id="popupAje"></div>
      </div>

      <div class="frame-meta-bottom">
        <span>INTERAKSI: Klik modul SVG / kartu panel / toggle AJE</span>
        <span id="bottomStatusReadout">STATUS: MATERIAL MISSTATEMENT DETECTED</span>
      </div>
    </div>

    <!-- PANEL KONTROL & LIVE AUDIT READOUT -->
    <div class="controls-panel">
      <!-- PANEL P1: PT NDU -->
      <div id="panelP1">
        <h2>
          <span>Modul Inspeksi — PT NDU (P1)</span>
          <span style="font-size:0.74rem; color:#94a3b8;">31 Des 2023</span>
        </h2>

        <div style="display:flex; flex-direction:column; gap:8px; margin-top:10px;">
          <div class="module-card active" id="cardP1_1" onclick="selectModule(1)">
            <h3>1. Ejector Sham Sales &amp; Cutoff (AJE-01 &amp; 02)</h3>
            <p>INV-9903 Fiktif tanpa BL (-Rp 450 jt) &amp; INV-9904 kirim Jan 2024 (-Rp 310 jt).</p>
          </div>
          <div class="module-card" id="cardP1_2" onclick="selectModule(2)">
            <h3>2. Caliper Completeness &amp; AP (AJE-03 &amp; 04)</h3>
            <p>BL-5504 Unbilled (+Rp 180 jt) &amp; RR-3168 Unrecorded AP FOB Shipping Point (Rp 275 jt).</p>
          </div>
          <div class="module-card" id="cardP1_3" onclick="selectModule(3)">
            <h3>3. Katup Retur Fiktif &amp; Write-off (AJE-05)</h3>
            <p>MC-402 Retur fiktif tanpa RR (+Rp 95 jt) &amp; WO-088 penghapusan tanpa otorisasi (Rp 60 jt).</p>
          </div>
          <div class="module-card" id="cardP1_4" onclick="selectModule(4)">
            <h3>4. Pewaktu Lapping Kas &amp; SoD (SA 315)</h3>
            <p>Perangkapan fungsi kasir-piutang Sdri. Rina (Pelanggan A Rp 120 jt vs Pelanggan B Rp 210 jt).</p>
          </div>
        </div>

        <h2 style="margin-top:14px;">Simulasi Toggle Proposed AJE (KKP A.100)</h2>
        <div class="aje-toggles" style="margin-top:8px;">
          <label><input type="checkbox" id="tAje1" checked onchange="recalcNdu()"> AJE-01: Eliminasi INV-9903 (-Rp 450 jt)</label>
          <label><input type="checkbox" id="tAje2" checked onchange="recalcNdu()"> AJE-02: Cutoff INV-9904 (-Rp 310 jt)</label>
          <label><input type="checkbox" id="tAje3" checked onchange="recalcNdu()"> AJE-03: Unbilled BL-5504 (+Rp 180 jt)</label>
          <label><input type="checkbox" id="tAje4" checked onchange="recalcNdu()"> AJE-04: Unrecorded AP / COGS RR-3168 (-Rp 275 jt EBT)</label>
          <label><input type="checkbox" id="tAje5" checked onchange="recalcNdu()"> AJE-05: Batal Retur Fiktif MC-402 (+Rp 95 jt)</label>
        </div>

        <h2 style="margin-top:14px;">Live Audit Readout — PT NDU</h2>
        <div class="readout-box" style="margin-top:8px;">
          <div class="readout-row">
            <span>Penjualan Bruto Draft:</span>
            <span class="readout-val">Rp 8.450.000.000</span>
          </div>
          <div class="readout-row">
            <span>Penjualan Bruto Audited:</span>
            <span class="readout-val val-green" id="nduSalesAud">Rp 7.870.000.000</span>
          </div>
          <div class="readout-row">
            <span>Piutang Usaha Audited:</span>
            <span class="readout-val val-blue" id="nduArAud">Rp 1.365.000.000</span>
          </div>
          <div class="readout-row">
            <span>Utang Usaha Audited:</span>
            <span class="readout-val val-amber" id="nduApAud">Rp 1.395.000.000</span>
          </div>
          <div class="readout-row divider">
            <span>Dampak AJE Netto (EBT):</span>
            <span class="readout-val val-red" id="nduEbtDiff">-Rp 760.000.000</span>
          </div>
          <div class="readout-row">
            <span>EBT Audited (Draft 1,37 M):</span>
            <span class="readout-val val-lilac" id="nduEbtAud">Rp 610.000.000</span>
          </div>
          <div class="readout-row divider">
            <span>PM / TE (SA 320):</span>
            <span class="readout-val" style="color:#cbd5e1;">Rp 68,5 jt / Rp 51,375 jt</span>
          </div>
          <div class="readout-row">
            <span>Rekomendasi Opini (SA 700):</span>
            <span class="readout-val val-green" id="nduOpinion">WTP (Jika AJE Disetujui)</span>
          </div>
        </div>
      </div>

      <!-- PANEL P2: PT SOLARIA JAYA UTAMA -->
      <div id="panelP2" class="hidden">
        <h2>
          <span>Modul Sampling — PT Solaria (P2)</span>
          <span style="font-size:0.74rem; color:#94a3b8;">31 Des 2024</span>
        </h2>

        <div style="display:flex; flex-direction:column; gap:8px; margin-top:10px;">
          <div class="module-card active" id="cardP2_1" onclick="selectModule(1)">
            <h3>1. Atribut 1: Otorisasi Kredit (d = 2)</h3>
            <p>INV-2024-00801 (Rp 320 jt) &amp; INV-2024-00802 (Rp 280 jt) tanpa paraf Manajer Kredit.</p>
          </div>
          <div class="module-card" id="cardP2_2" onclick="selectModule(2)">
            <h3>2. Atribut 2: Bukti Surat Jalan / BOL (d = 1)</h3>
            <p>INV-2024-00803 (PT Buana Agung, Rp 150 jt) tidak memiliki SJL-2024-0803.</p>
          </div>
          <div class="module-card" id="cardP2_3" onclick="selectModule(3)">
            <h3>3. Dilema Kontroler: Replace Sampel?</h3>
            <p>Klien klaim kesalahan klerikal cuti melahirkan &amp; minta ganti 3 sampel → DITOLAK (SA 530).</p>
          </div>
          <div class="module-card" id="cardP2_4" onclick="selectModule(4)">
            <h3>4. Rekonsiliasi GL &amp; Sub-Ledger Piutang</h3>
            <p>Penjualan Netto Rp 57,6 M (PPN 11% Rp 6,336 M), Piutang Rp 12,5 M (4 pelanggan tie-in).</p>
          </div>
        </div>

        <h2 style="margin-top:14px;">Live Sampling Readout — PT Solaria</h2>
        <div class="readout-box" style="margin-top:8px;">
          <div class="readout-row">
            <span>Populasi (N) / Sampel (n):</span>
            <span class="readout-val">5.760 / 80 Faktur</span>
          </div>
          <div class="readout-row">
            <span>ARO / TER / EPER:</span>
            <span class="readout-val val-blue">5,0% / 6,0% / 1,0%</span>
          </div>
          <div class="readout-row divider">
            <span>Total Pengecualian (d):</span>
            <span class="readout-val val-amber">3 (Atrib 1: 2 | Atrib 2: 1)</span>
          </div>
          <div class="readout-row">
            <span>SER Gabungan (3 / 80):</span>
            <span class="readout-val val-amber">3,75% (&gt; EPER 1,0%)</span>
          </div>
          <div class="readout-row">
            <span>CUER Gabungan (ARO 5%):</span>
            <span class="readout-val val-red">9.41% (&gt; TER 6,0%)</span>
          </div>
          <div class="readout-row">
            <span>CUER Atribut 1 (d=2) / 2 (d=1):</span>
            <span class="readout-val val-lilac">7.66% / 5.79%</span>
          </div>
          <div class="readout-row divider">
            <span>Keputusan Audit (SA 530):</span>
            <span class="readout-val val-red">TOLAK CR RENDAH → PERLUAS TDB</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <footer>
    Pengauditan dan Asurans 2 — Pertemuan 3 | Disusun oleh: An'nisa Rahmi (Akuntansi S1, Universitas Diponegoro) | Acuan: SA IAPI, PSAK 72, Arens Ed. 18 (Bab 14 &amp; 15)
  </footer>

  <script>
    let activeCase = 'P1';
    let activeMod = 1;

    const dataP1 = {
      1: {
        title: "Modul 1: Ejector Penjualan Fiktif & Cutoff Prematur",
        tag: "KKP A.101 & A.102 | Occurrence & Cutoff",
        desc: "Vouching Jurnal Penjualan Desember 2023 mengungkap INV-9903 (PT Fiktif Jaya, Rp 450.000.000) tanpa Bill of Lading/pesanan pelanggan (Sham Sales, PSAK 72 & SA 240) serta INV-9904 (PT Kirana Utama, Rp 310.000.000) yang barangnya baru dikirim 4 Januari 2024 via BL-5503 (Premature Revenue).",
        aje: "AJE-01: Dr Penjualan (4010) Rp 450.000.000 / Cr Piutang Usaha (1020) Rp 450.000.000 | AJE-02: Dr Penjualan (4010) Rp 310.000.000 / Cr Piutang Usaha (1020) Rp 310.000.000"
      },
      2: {
        title: "Modul 2: Caliper Kelengkapan Pengiriman & Utang Belum Tercatat",
        tag: "KKP A.103 & B.201 | Completeness",
        desc: "Tracing dokumen pengiriman mengungkap BL-5504 (dikirim 29 Des 2023, Rp 180.000.000) belum dibuatkan faktur (Unbilled Shipment). Sementara itu, penerimaan barang RR-3168 (PO-1090, Rp 275.000.000, FOB Shipping Point) diterima 31 Des 2023 tetapi utang usahanya baru dijurnal Januari 2024.",
        aje: "AJE-03: Dr Piutang Usaha (1020) Rp 180.000.000 / Cr Penjualan (4010) Rp 180.000.000 | AJE-04: Dr COGS (5010) Rp 275.000.000 / Cr Utang Usaha (2010) Rp 275.000.000"
      },
      3: {
        title: "Modul 3: Katup Otorisasi Retur Fiktif & Penghapusan Piutang",
        tag: "KKP A.104 | Authorization & Valuation",
        desc: "Memo Kredit MC-402 atas nama PT Bina Sejahtera (Rp 95.000.000) diterbitkan 20 Des 2023 tanpa Laporan Penerimaan Barang Retur (Receiving Report). Selain itu, WO-088 (Toko Usaha Bersama, Rp 60.000.000) dihapuskan tanpa otorisasi memadai sehingga memerlukan investigasi lanjutan.",
        aje: "AJE-05: Dr Piutang Usaha (1020) Rp 95.000.000 / Cr Retur & Potongan Penjualan (4020) Rp 95.000.000 (Catatan Audit: WO-088 Rp 60 jt dievaluasi terpisah)"
      },
      4: {
        title: "Modul 4: Pewaktu Lapping Kas & Pemisahan Tugas (SoD)",
        tag: "SA 315 & SA 240 | Segregation of Duties",
        desc: "Sdri. Rina merangkap penerimaan kas, pencatatan buku pembantu piutang, dan rekonsiliasi bank. Pelunasan Pelanggan A (CR-1102 Rp 85 jt; saldo terpengaruh Rp 120 jt) ditunda dan ditutup memakai setoran Pelanggan B (Rp 210 jt). Risiko kecurangan (fraud risk) tinggi.",
        aje: "Rekomendasi Manajemen: Pisahkan fungsi kasir, pembukuan A/R, & rekonsiliasi bank; jalankan Proof of Cash Receipts dan konfirmasi positif piutang (SA 505)."
      }
    };

    const dataP2 = {
      1: {
        title: "Atribut 1: Deviasi Otorisasi Batas Kredit (2 dari 80 Sampel)",
        tag: "SA 530 | Arens Ch. 15 (TOC)",
        desc: "Dari 80 faktur sampel PT Solaria Jaya Utama (N=5.760), ditemukan 2 transaksi bernilai material (>Rp 250 jt) tanpa paraf Manajer Kredit: INV-2024-00801 (PT Megah Retail Utama, DPP Rp 320 jt) dan INV-2024-00802 (PT Mitra Nusantara Agung, DPP Rp 280 jt). SER Atribut 1 = 2,50%, CUER = 7.66% (> TER 6,0%).",
        aje: "Kesimpulan TOC Atribut 1: Pengendalian otorisasi kredit TIDAK EFEKTIF (CUER 7.66% > TER 6,0%). Naikkan Control Risk & perluas pengujian kolektibilitas piutang."
      },
      2: {
        title: "Atribut 2: Ketiadaan Bukti Pengiriman / Surat Jalan (1 dari 80 Sampel)",
        tag: "SA 530 & SA 500 | Occurrence",
        desc: "Faktur INV-2024-00803 (PT Buana Agung Sejahtera, DPP Rp 150 jt, PPN Rp 16,5 jt, Total Rp 166,5 jt) tidak didukung Surat Jalan SJL-2024-0803. Meski CUER parsial Atribut 2 (5.79%) sedikit di bawah TER (6,0%), deviasi ini bersifat kualitatif kritis karena mengindikasikan potensi penjualan fiktif.",
        aje: "Tindakan Auditor: Lakukan pengujian substantif lanjutan (konfirmasi langsung ke PT Buana Agung & inspeksi mutasi gudang Perangkat Otomasi C3 — 150 unit)."
      },
      3: {
        title: "Evaluasi Dilema Klien: Permintaan Replace 3 Sampel",
        tag: "SA 530 Par. 11–14 | Sampling vs Non-Sampling Risk",
        desc: "Kontroler PT Solaria mengklaim 3 deviasi hanyalah 'kesalahan klerikal terisolasi' saat staf cuti melahirkan dan meminta auditor mengganti 3 sampel tersebut. Mengganti sampel melanggar prinsip probabilitas acak, menciptakan bias seleksi, dan memicu Non-Sampling Risk serius.",
        aje: "Keputusan Auditor: TOLAK penggantian sampel. Evaluasi tetap menggunakan d=3 (SER 3,75%, CUER gabungan 9.41% > TER 6,0%)."
      },
      4: {
        title: "Rekonsiliasi Buku Besar & Sub-Ledger Piutang PT Solaria",
        tag: "Tie-In Verification | 31 Des 2024",
        desc: "Saldo Piutang Usaha Gross Rp 12.500.000.000 di GL telah cocok silang (tie-in) dengan 4 pelanggan utama (Megah Retail Rp 3,5 M, Mitra Nusantara Rp 4,2 M, Surya Abadi Rp 2,8 M, Buana Agung Rp 2,0 M). Semua pelanggan melampaui batas limit kredit masing-masing sehingga memperbesar risiko penurunan nilai piutang.",
        aje: "Catatan Perbaikan KKP P2: Penjualan Bersih (DPP) terekspos Rp 57,6 M (PPN 11% = Rp 6,336 M), Kas & Bank Rp 8,45 M, Penyisihan Piutang Rp 625 jt, Utang PPN Rp 1,8 M."
      }
    };

    const svgLabels = {
      P1: [
        ["M1: Sham Sales & Cutoff", "INV-9903 / INV-9904"],
        ["M2: Completeness Caliper", "BL-5504 & RR-3168"],
        ["M3: Retur & Write-off Valve", "MC-402 & WO-088"],
        ["M4: Lapping & SoD Timer", "Sdri. Rina | CR-1102"]
      ],
      P2: [
        ["M1: Credit Auth Valve", "d=2 | INV-00801/802"],
        ["M2: BOL Match Caliper", "d=1 | INV-00803"],
        ["M3: Bias Guard Gate", "Tolak Replace Sampel"],
        ["M4: Sub-Ledger Tie-In", "AR Rp 12,5 M (4 Cust)"]
      ]
    };

    function switchCase(c) {
      activeCase = c;
      document.getElementById('btnCaseP1').classList.toggle('active', c === 'P1');
      document.getElementById('btnCaseP2').classList.toggle('active', c === 'P2');
      document.getElementById('panelP1').classList.toggle('hidden', c !== 'P1');
      document.getElementById('panelP2').classList.toggle('hidden', c !== 'P2');

      document.getElementById('figIdLabel').innerText = c === 'P1'
        ? "FIG. 01 — AUDIT INSPECTION RIG (PT NUSANTARA DISTRIBUSI UTAMA)"
        : "FIG. 02 — ATTRIBUTE SAMPLING RIG (PT SOLARIA JAYA UTAMA)";
      document.getElementById('figStdLabel').innerText = c === 'P1'
        ? "ARENS CH. 14 | PSAK 72 | MATERIALITAS PM Rp 68,5 JT"
        : "ARENS CH. 15 | SA 530 | N=5.760, n=80, TER=6,0%";
      document.getElementById('coreGaugeTxt').textContent = c === 'P1' ? "KKP A.100" : "SA 530";
      document.getElementById('bottomStatusReadout').innerText = c === 'P1'
        ? "STATUS: 5 PROPOSED AJE (> TE Rp 51,375 JT)"
        : "STATUS: CUER 9.41% > TER 6,0% (CONTROL INEFFECTIVE)";

      for (let i = 1; i <= 4; i++) {
        document.getElementById(`svgLabel${i}`).textContent = svgLabels[c][i - 1][0];
        document.getElementById(`svgSub${i}`).textContent = svgLabels[c][i - 1][1];
      }
      selectModule(1);
    }

    function selectModule(modId) {
      activeMod = modId;
      for (let i = 1; i <= 4; i++) {
        const g = document.getElementById(`mod${i}`);
        if (g) g.classList.toggle('selected', i === modId);
        const card = document.getElementById(`card${activeCase}_${i}`);
        if (card) card.classList.toggle('active', i === modId);
      }
      const dataset = activeCase === 'P1' ? dataP1 : dataP2;
      const mod = dataset[modId];
      document.getElementById('popupTitle').innerText = mod.title;
      document.getElementById('popupTag').innerText = mod.tag;
      document.getElementById('popupDesc').innerText = mod.desc;
      document.getElementById('popupAje').innerText = mod.aje;
    }

    function fmtRp(val) {
      const sign = val < 0 ? "-" : "";
      return sign + "Rp " + Math.abs(val).toLocaleString('id-ID');
    }

    function recalcNdu() {
      let sales = 8450000000;
      let ar = 1850000000;
      let ap = 1120000000;
      let ebt = 1370000000;

      const c1 = document.getElementById('tAje1').checked;
      const c2 = document.getElementById('tAje2').checked;
      const c3 = document.getElementById('tAje3').checked;
      const c4 = document.getElementById('tAje4').checked;
      const c5 = document.getElementById('tAje5').checked;

      if (c1) { sales -= 450000000; ar -= 450000000; ebt -= 450000000; }
      if (c2) { sales -= 310000000; ar -= 310000000; ebt -= 310000000; }
      if (c3) { sales += 180000000; ar += 180000000; ebt += 180000000; }
      if (c4) { ap += 275000000; ebt -= 275000000; }
      if (c5) { ar += 95000000; ebt += 95000000; }

      const diffEbt = ebt - 1370000000;
      document.getElementById('nduSalesAud').innerText = fmtRp(sales);
      document.getElementById('nduArAud').innerText = fmtRp(ar);
      document.getElementById('nduApAud').innerText = fmtRp(ap);
      document.getElementById('nduEbtDiff').innerText = fmtRp(diffEbt);
      document.getElementById('nduEbtAud').innerText = fmtRp(ebt);

      const allChecked = c1 && c2 && c3 && c4 && c5;
      const opEl = document.getElementById('nduOpinion');
      if (allChecked) {
        opEl.innerText = "WTP / Unmodified (AJE Lengkap)";
        opEl.className = "readout-val val-green";
      } else {
        opEl.innerText = "Modifikasi (WDP / Tidak Wajar)";
        opEl.className = "readout-val val-red";
      }
    }

    window.onload = function() {
      selectModule(1);
      recalcNdu();
    };
  </script>
</body>
</html>
