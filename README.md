<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fingerprint Attendance System</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0a0a0f;
    --paper: #f5f0e8;
    --accent: #00ff88;
    --accent2: #ff3366;
    --accent3: #00aaff;
    --mid: #1a1a2e;
    --line: rgba(0,255,136,0.3);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--ink);
    color: var(--paper);
    font-family: 'Space Mono', monospace;
    overflow-x: hidden;
    position: relative;
  }

  /* Grid background */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,255,136,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,255,136,0.04) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  .container {
    max-width: 960px;
    margin: 0 auto;
    padding: 60px 32px;
    position: relative;
    z-index: 1;
  }

  /* ── HERO ── */
  .hero {
    text-align: center;
    padding: 80px 0 60px;
    position: relative;
  }

  .fingerprint-ring {
    width: 140px;
    height: 140px;
    margin: 0 auto 32px;
    position: relative;
  }

  .fingerprint-ring svg {
    width: 100%;
    height: 100%;
    animation: spin 20s linear infinite;
  }

  .fingerprint-core {
    position: absolute;
    inset: 20px;
    border-radius: 50%;
    background: var(--ink);
    border: 2px solid var(--accent);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 42px;
    box-shadow: 0 0 30px rgba(0,255,136,0.4), inset 0 0 20px rgba(0,255,136,0.1);
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes spin { to { transform: rotate(360deg); } }
  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 30px rgba(0,255,136,0.4), inset 0 0 20px rgba(0,255,136,0.1); }
    50% { box-shadow: 0 0 60px rgba(0,255,136,0.7), inset 0 0 40px rgba(0,255,136,0.2); }
  }

  .hero-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(28px, 5vw, 52px);
    font-weight: 800;
    letter-spacing: -1px;
    line-height: 1.1;
    margin-bottom: 16px;
  }

  .hero-title .line1 { color: var(--paper); }
  .hero-title .line2 {
    color: var(--accent);
    text-shadow: 0 0 30px rgba(0,255,136,0.5);
  }

  .hero-subtitle {
    color: rgba(245,240,232,0.5);
    font-size: 13px;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 32px;
  }

  .badge-row {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 16px;
  }

  .badge {
    padding: 4px 14px;
    border-radius: 2px;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
  }
  .badge-green { background: var(--accent); color: var(--ink); }
  .badge-blue { background: var(--accent3); color: var(--ink); }
  .badge-red { background: var(--accent2); color: white; }
  .badge-outline { border: 1px solid rgba(245,240,232,0.3); color: rgba(245,240,232,0.6); }

  /* ── SECTION ── */
  section {
    margin: 60px 0;
  }

  .section-header {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 28px;
  }

  .section-tag {
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent);
    border: 1px solid var(--accent);
    padding: 4px 10px;
    border-radius: 2px;
  }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--paper);
  }

  .divider {
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, rgba(0,255,136,0.3), transparent);
  }

  /* ── PROGRESS BARS ── */
  .progress-grid {
    display: grid;
    gap: 14px;
  }

  .progress-item {
    display: grid;
    grid-template-columns: 220px 1fr 40px;
    align-items: center;
    gap: 16px;
  }

  .progress-label {
    font-size: 12px;
    letter-spacing: 1px;
    color: rgba(245,240,232,0.7);
  }

  .progress-bar {
    height: 6px;
    background: rgba(245,240,232,0.08);
    border-radius: 0;
    overflow: hidden;
    position: relative;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
    border-radius: 0;
    position: relative;
    animation: fillBar 1.5s ease-out both;
  }

  .progress-fill::after {
    content: '';
    position: absolute;
    right: 0;
    top: -3px;
    width: 2px;
    height: 12px;
    background: white;
    box-shadow: 0 0 8px white;
  }

  @keyframes fillBar {
    from { width: 0 !important; }
  }

  .progress-pct {
    font-size: 11px;
    color: var(--accent);
    text-align: right;
  }

  /* ── FEATURES GRID ── */
  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1px;
    background: rgba(0,255,136,0.1);
    border: 1px solid rgba(0,255,136,0.15);
  }

  .feature-card {
    background: rgba(10,10,15,0.95);
    padding: 24px;
    transition: background 0.2s;
    position: relative;
    overflow: hidden;
  }

  .feature-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), transparent);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }

  .feature-card:hover::before { transform: scaleX(1); }
  .feature-card:hover { background: rgba(0,255,136,0.03); }

  .feature-icon { font-size: 28px; margin-bottom: 12px; }
  .feature-name {
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: rgba(245,240,232,0.8);
    font-weight: 700;
  }

  /* ── WORKFLOW ── */
  .workflow {
    display: flex;
    align-items: flex-start;
    gap: 0;
    overflow-x: auto;
    padding-bottom: 8px;
  }

  .workflow-node {
    flex-shrink: 0;
    text-align: center;
  }

  .node-box {
    background: var(--ink);
    border: 1px solid rgba(0,255,136,0.3);
    padding: 12px 20px;
    font-size: 11px;
    letter-spacing: 1px;
    text-transform: uppercase;
    white-space: nowrap;
    position: relative;
    transition: border-color 0.2s, box-shadow 0.2s;
  }

  .node-box:hover {
    border-color: var(--accent);
    box-shadow: 0 0 20px rgba(0,255,136,0.2);
  }

  .node-box.primary {
    border-color: var(--accent);
    color: var(--accent);
    box-shadow: 0 0 20px rgba(0,255,136,0.15);
  }

  .node-arrow {
    padding: 12px 8px;
    color: rgba(0,255,136,0.4);
    font-size: 16px;
    display: flex;
    align-items: center;
    margin-top: 0;
  }

  .node-sub-row {
    display: flex;
    gap: 0;
    margin-top: 16px;
  }

  /* ── TECH STACK ── */
  .tech-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
  }

  .tech-table th {
    text-align: left;
    padding: 10px 16px;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent);
    border-bottom: 1px solid rgba(0,255,136,0.2);
  }

  .tech-table td {
    padding: 12px 16px;
    border-bottom: 1px solid rgba(245,240,232,0.05);
    color: rgba(245,240,232,0.7);
  }

  .tech-table tr:hover td {
    background: rgba(0,255,136,0.03);
    color: var(--paper);
  }

  .tech-table td:first-child {
    color: var(--accent3);
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
    font-size: 11px;
  }

  /* ── FILE TREE ── */
  .file-tree {
    background: rgba(245,240,232,0.03);
    border: 1px solid rgba(0,255,136,0.1);
    padding: 24px;
    font-size: 13px;
    line-height: 2;
  }

  .tree-line { display: flex; align-items: center; gap: 8px; }
  .tree-indent { padding-left: 20px; }
  .tree-indent2 { padding-left: 40px; }
  .t-dir { color: var(--accent3); }
  .t-py { color: #ffcc00; }
  .t-html { color: #ff7043; }
  .t-css { color: #00aaff; }
  .t-js { color: #ffcc00; }
  .t-txt { color: rgba(245,240,232,0.4); }
  .t-md { color: var(--accent); }

  /* ── INSTALL STEPS ── */
  .install-steps { display: grid; gap: 12px; }

  .install-step {
    display: grid;
    grid-template-columns: 40px 1fr;
    gap: 16px;
    align-items: start;
  }

  .step-num {
    width: 36px;
    height: 36px;
    border: 1px solid var(--accent);
    color: var(--accent);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: 700;
    flex-shrink: 0;
  }

  .step-content { padding-top: 6px; }
  .step-title {
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--paper);
    margin-bottom: 6px;
  }

  .code-block {
    background: rgba(0,0,0,0.5);
    border: 1px solid rgba(0,255,136,0.15);
    border-left: 3px solid var(--accent);
    padding: 10px 14px;
    font-size: 12px;
    color: var(--accent);
    font-family: 'Space Mono', monospace;
  }

  /* ── CREDENTIALS ── */
  .creds-box {
    border: 1px solid rgba(255,51,102,0.4);
    background: rgba(255,51,102,0.05);
    padding: 24px;
    position: relative;
  }

  .creds-box::before {
    content: '⚠ SECURITY NOTICE';
    position: absolute;
    top: -10px;
    left: 20px;
    background: var(--ink);
    padding: 0 10px;
    font-size: 10px;
    letter-spacing: 2px;
    color: var(--accent2);
  }

  .cred-row {
    display: flex;
    gap: 20px;
    margin-bottom: 10px;
  }

  .cred-key {
    font-size: 11px;
    letter-spacing: 1px;
    color: rgba(245,240,232,0.4);
    width: 100px;
    text-transform: uppercase;
  }

  .cred-val {
    font-size: 13px;
    color: var(--accent);
  }

  /* ── SECURITY BARS ── */
  .security-grid { display: grid; gap: 10px; }
  .security-item {
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .sec-label {
    font-size: 11px;
    letter-spacing: 1px;
    width: 240px;
    color: rgba(245,240,232,0.6);
    text-transform: uppercase;
    flex-shrink: 0;
  }
  .sec-dots {
    display: flex;
    gap: 4px;
  }
  .dot {
    width: 14px;
    height: 14px;
    background: var(--accent);
    opacity: 0.15;
    clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
  }
  .dot.active {
    opacity: 1;
    box-shadow: 0 0 8px rgba(0,255,136,0.6);
    animation: blink 2s ease-in-out infinite;
  }
  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.6; }
  }

  /* ── ROADMAP ── */
  .roadmap-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 8px;
  }

  .roadmap-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    border: 1px solid rgba(245,240,232,0.06);
    font-size: 12px;
    letter-spacing: 0.5px;
    color: rgba(245,240,232,0.6);
    transition: all 0.2s;
  }

  .roadmap-item:hover {
    border-color: rgba(0,255,136,0.2);
    color: var(--paper);
    background: rgba(0,255,136,0.03);
  }

  .roadmap-check {
    width: 16px;
    height: 16px;
    border: 1px solid rgba(0,255,136,0.4);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 9px;
    color: var(--accent);
    flex-shrink: 0;
  }

  /* ── AUTHOR ── */
  .author-card {
    display: flex;
    align-items: center;
    gap: 28px;
    background: rgba(245,240,232,0.02);
    border: 1px solid rgba(0,255,136,0.15);
    padding: 28px 32px;
  }

  .author-avatar {
    width: 72px;
    height: 72px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent3));
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Syne', sans-serif;
    font-size: 28px;
    font-weight: 800;
    color: var(--ink);
    flex-shrink: 0;
  }

  .author-name {
    font-family: 'Syne', sans-serif;
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 4px;
  }

  .author-role {
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: rgba(245,240,232,0.4);
    margin-bottom: 12px;
  }

  .skill-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }

  .skill-pill {
    font-size: 10px;
    padding: 3px 10px;
    border: 1px solid rgba(0,170,255,0.4);
    color: var(--accent3);
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  /* ── FOOTER ── */
  .footer {
    text-align: center;
    padding: 40px 0;
    border-top: 1px solid rgba(0,255,136,0.1);
    margin-top: 40px;
  }

  .star-cta {
    font-family: 'Syne', sans-serif;
    font-size: 16px;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: 2px;
    text-shadow: 0 0 20px rgba(0,255,136,0.4);
    margin-bottom: 16px;
  }

  .footer-sub {
    font-size: 11px;
    letter-spacing: 2px;
    color: rgba(245,240,232,0.3);
    text-transform: uppercase;
  }

  @media (max-width: 600px) {
    .progress-item { grid-template-columns: 1fr; }
    .progress-pct { text-align: left; }
    .install-step { grid-template-columns: 1fr; }
    .author-card { flex-direction: column; }
    .workflow { flex-direction: column; align-items: center; }
    .node-arrow { transform: rotate(90deg); }
  }
</style>
</head>
<body>
<div class="container">

  <!-- HERO -->
  <div class="hero">
    <div class="fingerprint-ring">
      <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="46" stroke="rgba(0,255,136,0.2)" stroke-width="1" stroke-dasharray="4 4"/>
        <circle cx="50" cy="50" r="38" stroke="rgba(0,255,136,0.3)" stroke-width="1" stroke-dasharray="2 6"/>
        <circle cx="50" cy="50" r="30" stroke="rgba(0,170,255,0.3)" stroke-width="1" stroke-dasharray="3 5"/>
      </svg>
      <div class="fingerprint-core">🖐</div>
    </div>

    <h1 class="hero-title">
      <div class="line1">FINGERPRINT</div>
      <div class="line2">ATTENDANCE SYSTEM</div>
    </h1>
    <p class="hero-subtitle">Biometric · Flask · SQLite · Python</p>
    <div class="badge-row">
      <span class="badge badge-green">Python 3</span>
      <span class="badge badge-blue">Flask</span>
      <span class="badge badge-outline">SQLite</span>
      <span class="badge badge-outline">MIT License</span>
      <span class="badge badge-red">v1.0</span>
    </div>
    <p style="font-size:12px; color:rgba(245,240,232,0.35); letter-spacing:1px;">
      A modern web app to automate attendance — reducing manual work, improving accuracy, enabling real-time tracking.
    </p>
  </div>

  <!-- CAPABILITIES -->
  <section>
    <div class="section-header">
      <span class="section-tag">01</span>
      <span class="section-title">System Capabilities</span>
      <div class="divider"></div>
    </div>
    <div class="progress-grid">
      <div class="progress-item">
        <span class="progress-label">Login System</span>
        <div class="progress-bar"><div class="progress-fill" style="width:100%"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Student Management</span>
        <div class="progress-bar"><div class="progress-fill" style="width:100%"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Attendance Tracking</span>
        <div class="progress-bar"><div class="progress-fill" style="width:95%"></div></div>
        <span class="progress-pct">95%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Report Generation</span>
        <div class="progress-bar"><div class="progress-fill" style="width:90%"></div></div>
        <span class="progress-pct">90%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Security Implementation</span>
        <div class="progress-bar"><div class="progress-fill" style="width:100%"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">UI Responsiveness</span>
        <div class="progress-bar"><div class="progress-fill" style="width:95%"></div></div>
        <span class="progress-pct">95%</span>
      </div>
    </div>
  </section>

  <!-- FEATURES -->
  <section>
    <div class="section-header">
      <span class="section-tag">02</span>
      <span class="section-title">Core Features</span>
      <div class="divider"></div>
    </div>
    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">🔐</div>
        <div class="feature-name">Secure Admin Login</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">👨‍🎓</div>
        <div class="feature-name">Student Registration</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🖐</div>
        <div class="feature-name">Fingerprint Simulation</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📊</div>
        <div class="feature-name">Real-Time Dashboard</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📁</div>
        <div class="feature-name">CSV Report Export</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🛡</div>
        <div class="feature-name">Password Hashing</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📱</div>
        <div class="feature-name">Responsive UI</div>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⚡</div>
        <div class="feature-name">Fast SQLite DB</div>
      </div>
    </div>
  </section>

  <!-- WORKFLOW -->
  <section>
    <div class="section-header">
      <span class="section-tag">03</span>
      <span class="section-title">System Workflow</span>
      <div class="divider"></div>
    </div>
    <div style="overflow-x:auto;">
      <div style="display:flex; flex-direction:column; align-items:center; gap:0; min-width:500px;">
        <div class="node-box primary">LOGIN</div>
        <div style="width:1px; height:20px; background:rgba(0,255,136,0.4);"></div>
        <div class="node-box primary">DASHBOARD</div>
        <div style="width:1px; height:20px; background:rgba(0,255,136,0.4);"></div>
        <div style="display:flex; gap:0; align-items:flex-start; position:relative;">
          <div style="position:absolute; top:0; left:16%; right:16%; height:1px; background:rgba(0,255,136,0.2);"></div>
          <div style="display:flex; flex-direction:column; align-items:center; gap:0;">
            <div style="width:1px; height:20px; background:rgba(0,255,136,0.2);"></div>
            <div class="node-box">STUDENT MODULE</div>
          </div>
          <div style="width:60px;"></div>
          <div style="display:flex; flex-direction:column; align-items:center; gap:0;">
            <div style="width:1px; height:20px; background:rgba(0,255,136,0.2);"></div>
            <div class="node-box">ATTENDANCE MODULE</div>
            <div style="width:1px; height:20px; background:rgba(0,255,136,0.2);"></div>
            <div class="node-box">FINGERPRINT SIMULATION</div>
            <div style="width:1px; height:20px; background:rgba(0,255,136,0.2);"></div>
            <div class="node-box primary">MARK PRESENT ✓</div>
          </div>
          <div style="width:60px;"></div>
          <div style="display:flex; flex-direction:column; align-items:center; gap:0;">
            <div style="width:1px; height:20px; background:rgba(0,255,136,0.2);"></div>
            <div class="node-box">REPORTS MODULE</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- TECH STACK -->
  <section>
    <div class="section-header">
      <span class="section-tag">04</span>
      <span class="section-title">Technology Stack</span>
      <div class="divider"></div>
    </div>
    <table class="tech-table">
      <thead>
        <tr>
          <th>Layer</th>
          <th>Technology</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>Backend</td><td>Python 3 + Flask Framework</td></tr>
        <tr><td>Frontend</td><td>HTML5 + CSS3 + Vanilla JavaScript</td></tr>
        <tr><td>Database</td><td>SQLite3 (Lightweight, File-based)</td></tr>
        <tr><td>Security</td><td>Hashlib + Flask Session Management</td></tr>
        <tr><td>Server</td><td>Flask Development Server</td></tr>
      </tbody>
    </table>
  </section>

  <!-- FILE STRUCTURE -->
  <section>
    <div class="section-header">
      <span class="section-tag">05</span>
      <span class="section-title">Project Structure</span>
      <div class="divider"></div>
    </div>
    <div class="file-tree">
      <div class="tree-line"><span class="t-dir">📁 attendance_app/</span></div>
      <div class="tree-indent">
        <div class="tree-line"><span class="t-py">🐍 app.py</span></div>
        <div class="tree-line"><span class="t-py">🐍 database_setup.py</span></div>
        <div class="tree-line"><span class="t-txt">📄 requirements.txt</span></div>
        <div class="tree-line"><span class="t-dir">📁 templates/</span></div>
        <div class="tree-indent">
          <div class="tree-line"><span class="t-html">🌐 base.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 login.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 dashboard.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 students.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 attendance.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 reports.html</span></div>
          <div class="tree-line"><span class="t-html">🌐 classes.html</span></div>
        </div>
        <div class="tree-line"><span class="t-dir">📁 static/</span></div>
        <div class="tree-indent">
          <div class="tree-line"><span class="t-css">🎨 css/style.css</span></div>
          <div class="tree-line"><span class="t-js">⚡ js/script.js</span></div>
        </div>
        <div class="tree-line"><span class="t-md">📄 README.md</span></div>
      </div>
    </div>
  </section>

  <!-- INSTALLATION -->
  <section>
    <div class="section-header">
      <span class="section-tag">06</span>
      <span class="section-title">Installation Guide</span>
      <div class="divider"></div>
    </div>
    <div class="install-steps">
      <div class="install-step">
        <div class="step-num">01</div>
        <div class="step-content">
          <div class="step-title">Clone Repository</div>
          <div class="code-block">git clone https://github.com/your-username/fingerprint-attendance-system.git<br>cd fingerprint-attendance-system</div>
        </div>
      </div>
      <div class="install-step">
        <div class="step-num">02</div>
        <div class="step-content">
          <div class="step-title">Install Dependencies</div>
          <div class="code-block">pip install -r requirements.txt</div>
        </div>
      </div>
      <div class="install-step">
        <div class="step-num">03</div>
        <div class="step-content">
          <div class="step-title">Initialize Database</div>
          <div class="code-block">python database_setup.py</div>
        </div>
      </div>
      <div class="install-step">
        <div class="step-num">04</div>
        <div class="step-content">
          <div class="step-title">Run Application</div>
          <div class="code-block">python app.py</div>
        </div>
      </div>
      <div class="install-step">
        <div class="step-num">05</div>
        <div class="step-content">
          <div class="step-title">Open in Browser</div>
          <div class="code-block">http://localhost:5000</div>
        </div>
      </div>
    </div>

    <div style="margin-top: 24px;">
      <div class="creds-box">
        <div class="cred-row"><span class="cred-key">Username</span><span class="cred-val">admin</span></div>
        <div class="cred-row"><span class="cred-key">Password</span><span class="cred-val">admin123</span></div>
        <p style="font-size:11px; color:rgba(255,51,102,0.7); letter-spacing:1px; margin-top:4px;">⚠ CHANGE CREDENTIALS BEFORE DEPLOYMENT</p>
      </div>
    </div>
  </section>

  <!-- SECURITY -->
  <section>
    <div class="section-header">
      <span class="section-tag">07</span>
      <span class="section-title">Security Implementation</span>
      <div class="divider"></div>
    </div>
    <div class="security-grid">
      <div class="security-item">
        <span class="sec-label">Session Authentication</span>
        <div class="sec-dots">
          <div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div>
        </div>
      </div>
      <div class="security-item">
        <span class="sec-label">Route Protection</span>
        <div class="sec-dots">
          <div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div>
        </div>
      </div>
      <div class="security-item">
        <span class="sec-label">Password Hashing</span>
        <div class="sec-dots">
          <div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div>
        </div>
      </div>
      <div class="security-item">
        <span class="sec-label">SQL Injection Prevention</span>
        <div class="sec-dots">
          <div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div>
        </div>
      </div>
      <div class="security-item">
        <span class="sec-label">Input Validation</span>
        <div class="sec-dots">
          <div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div><div class="dot active"></div>
        </div>
      </div>
    </div>
    <div style="display:flex; gap:20px; margin-top:20px; flex-wrap:wrap;">
      <span style="font-size:11px; color:rgba(0,255,136,0.7);">✔ Encrypted Password Storage</span>
      <span style="font-size:11px; color:rgba(0,255,136,0.7);">✔ Safe Database Queries</span>
      <span style="font-size:11px; color:rgba(0,255,136,0.7);">✔ Protected Admin Routes</span>
    </div>
  </section>

  <!-- ROADMAP -->
  <section>
    <div class="section-header">
      <span class="section-tag">08</span>
      <span class="section-title">Future Roadmap</span>
      <div class="divider"></div>
    </div>
    <div class="roadmap-grid">
      <div class="roadmap-item"><div class="roadmap-check">☐</div>Role-Based Access Control</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>Mobile Application Version</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>Cloud Database Integration</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>REST API Development</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>Face Recognition Module</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>AI-Based Attendance Analytics</div>
      <div class="roadmap-item"><div class="roadmap-check">☐</div>Real Biometric Device Support</div>
    </div>
  </section>

  <!-- CONTRIBUTING -->
  <section>
    <div class="section-header">
      <span class="section-tag">09</span>
      <span class="section-title">Contributing</span>
      <div class="divider"></div>
    </div>
    <div style="display:flex; gap:8px; flex-wrap:wrap;">
      <div style="background:rgba(245,240,232,0.03); border:1px solid rgba(245,240,232,0.08); padding:16px 20px; font-size:12px; color:rgba(245,240,232,0.5); flex:1; min-width:160px;">
        <div style="color:var(--accent); font-weight:700; margin-bottom:4px; letter-spacing:1px; font-size:10px; text-transform:uppercase;">Step 1</div>
        Fork the Repository
      </div>
      <div style="background:rgba(245,240,232,0.03); border:1px solid rgba(245,240,232,0.08); padding:16px 20px; font-size:12px; color:rgba(245,240,232,0.5); flex:1; min-width:160px;">
        <div style="color:var(--accent); font-weight:700; margin-bottom:4px; letter-spacing:1px; font-size:10px; text-transform:uppercase;">Step 2</div>
        Create Feature Branch
      </div>
      <div style="background:rgba(245,240,232,0.03); border:1px solid rgba(245,240,232,0.08); padding:16px 20px; font-size:12px; color:rgba(245,240,232,0.5); flex:1; min-width:160px;">
        <div style="color:var(--accent); font-weight:700; margin-bottom:4px; letter-spacing:1px; font-size:10px; text-transform:uppercase;">Step 3</div>
        Commit Changes
      </div>
      <div style="background:rgba(245,240,232,0.03); border:1px solid rgba(245,240,232,0.08); padding:16px 20px; font-size:12px; color:rgba(245,240,232,0.5); flex:1; min-width:160px;">
        <div style="color:var(--accent); font-weight:700; margin-bottom:4px; letter-spacing:1px; font-size:10px; text-transform:uppercase;">Step 4</div>
        Push & Pull Request
      </div>
    </div>
  </section>

  <!-- AUTHOR -->
  <section>
    <div class="section-header">
      <span class="section-tag">10</span>
      <span class="section-title">Author</span>
      <div class="divider"></div>
    </div>
    <div class="author-card">
      <div class="author-avatar">SS</div>
      <div>
        <div class="author-name">Shruti Sinha</div>
        <div class="author-role">Computer Science Student</div>
        <div class="skill-pills">
          <span class="skill-pill">Python</span>
          <span class="skill-pill">Flask</span>
          <span class="skill-pill">Machine Learning</span>
          <span class="skill-pill">Web Development</span>
          <span class="skill-pill">Database Design</span>
        </div>
      </div>
    </div>
  </section>

  <!-- LICENSE -->
  <div style="text-align:center; padding: 16px; border:1px solid rgba(245,240,232,0.06); font-size:11px; color:rgba(245,240,232,0.3); letter-spacing:2px; text-transform:uppercase; margin-bottom:40px;">
    Released under the MIT License
  </div>

  <!-- FOOTER -->
  <div class="footer">
    <div class="star-cta">⭐ IF YOU LIKE THIS PROJECT, PLEASE GIVE IT A STAR ⭐</div>
    <div class="footer-sub">✨ THANK YOU FOR VISITING ✨</div>
  </div>

</div>
</body>
</html>
