<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fingerprint Attendance System — README</title>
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

  html { scroll-behavior: smooth; }

  body {
    background: var(--ink);
    color: var(--paper);
    font-family: 'Space Mono', monospace;
    overflow-x: hidden;
    position: relative;
  }

  /* ── ANIMATED GRID BG ── */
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
    animation: gridShift 20s linear infinite;
  }
  @keyframes gridShift {
    0%   { background-position: 0 0; }
    100% { background-position: 40px 40px; }
  }

  /* ── SCANNING LINE ── */
  body::after {
    content: '';
    position: fixed;
    left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent 0%, rgba(0,255,136,0.6) 50%, transparent 100%);
    box-shadow: 0 0 12px rgba(0,255,136,0.4);
    z-index: 1;
    pointer-events: none;
    animation: pageScan 6s linear infinite;
  }
  @keyframes pageScan {
    0%   { top: -4px; opacity: 0; }
    5%   { opacity: 1; }
    95%  { opacity: 1; }
    100% { top: 100vh; opacity: 0; }
  }

  .container {
    max-width: 960px;
    margin: 0 auto;
    padding: 60px 32px 80px;
    position: relative;
    z-index: 2;
  }

  /* ════════════════════════════
     HERO
  ════════════════════════════ */
  .hero {
    text-align: center;
    padding: 80px 0 60px;
    position: relative;
    animation: heroFadeIn 1.2s ease both;
  }
  @keyframes heroFadeIn {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* Fingerprint ring */
  .fp-ring-wrap {
    width: 160px;
    height: 160px;
    margin: 0 auto 36px;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .fp-orbit {
    position: absolute;
    border-radius: 50%;
    border: 1px dashed rgba(0,255,136,0.3);
  }
  .fp-orbit-1 { inset: 0; animation: spinCW 16s linear infinite; }
  .fp-orbit-2 { inset: 14px; border-color: rgba(0,170,255,0.2); animation: spinCCW 22s linear infinite; border-style: solid; }
  .fp-orbit-3 { inset: 28px; border-color: rgba(0,255,136,0.15); animation: spinCW 30s linear infinite; }

  .fp-orbit-1::before,
  .fp-orbit-2::after,
  .fp-orbit-3::before {
    content: '';
    position: absolute;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: 0 0 8px var(--accent);
    top: -3px; left: calc(50% - 3px);
  }
  .fp-orbit-2::after { background: var(--accent3); box-shadow: 0 0 8px var(--accent3); }
  .fp-orbit-3::before { width: 4px; height: 4px; top: -2px; left: calc(50% - 2px); }

  @keyframes spinCW  { to { transform: rotate(360deg); } }
  @keyframes spinCCW { to { transform: rotate(-360deg); } }

  .fp-core {
    width: 80px; height: 80px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(0,255,136,0.1) 0%, var(--ink) 70%);
    border: 2px solid var(--accent);
    display: flex; align-items: center; justify-content: center;
    font-size: 38px;
    z-index: 1;
    animation: corePulse 2.5s ease-in-out infinite;
    position: relative;
  }
  .fp-core::after {
    content: '';
    position: absolute;
    inset: -8px;
    border-radius: 50%;
    border: 1px solid rgba(0,255,136,0.2);
    animation: coreRing 2.5s ease-in-out infinite;
  }
  @keyframes corePulse {
    0%, 100% { box-shadow: 0 0 20px rgba(0,255,136,0.3), inset 0 0 12px rgba(0,255,136,0.08); }
    50%       { box-shadow: 0 0 50px rgba(0,255,136,0.6), inset 0 0 28px rgba(0,255,136,0.15); }
  }
  @keyframes coreRing {
    0%, 100% { transform: scale(1); opacity: 0.4; }
    50%       { transform: scale(1.3); opacity: 0; }
  }

  .hero-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(30px, 5.5vw, 56px);
    font-weight: 800;
    letter-spacing: -1px;
    line-height: 1.1;
    margin-bottom: 16px;
    overflow: hidden;
  }
  .hero-title .line1 {
    display: block;
    color: var(--paper);
    animation: slideUp 0.8s 0.3s ease both;
  }
  .hero-title .line2 {
    display: block;
    color: var(--accent);
    text-shadow: 0 0 40px rgba(0,255,136,0.5);
    animation: slideUp 0.8s 0.5s ease both;
  }
  @keyframes slideUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .hero-subtitle {
    color: rgba(245,240,232,0.45);
    font-size: 12px;
    letter-spacing: 4px;
    text-transform: uppercase;
    margin-bottom: 28px;
    animation: fadeIn 1s 0.8s ease both;
  }

  .badge-row {
    display: flex;
    gap: 8px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 20px;
    animation: fadeIn 1s 1s ease both;
  }

  .badge {
    padding: 5px 14px;
    border-radius: 2px;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: default;
  }
  .badge:hover { transform: translateY(-2px); }
  .badge-green { background: var(--accent); color: var(--ink); }
  .badge-green:hover { box-shadow: 0 4px 16px rgba(0,255,136,0.5); }
  .badge-blue  { background: var(--accent3); color: var(--ink); }
  .badge-blue:hover  { box-shadow: 0 4px 16px rgba(0,170,255,0.5); }
  .badge-red   { background: var(--accent2); color: white; }
  .badge-red:hover   { box-shadow: 0 4px 16px rgba(255,51,102,0.5); }
  .badge-outline {
    border: 1px solid rgba(245,240,232,0.25);
    color: rgba(245,240,232,0.55);
  }

  .hero-desc {
    font-size: 12px;
    color: rgba(245,240,232,0.35);
    letter-spacing: 0.5px;
    line-height: 1.8;
    animation: fadeIn 1s 1.2s ease both;
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to   { opacity: 1; }
  }

  /* ════════════════════════════
     SECTIONS
  ════════════════════════════ */
  section {
    margin: 64px 0;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  section.visible {
    opacity: 1;
    transform: translateY(0);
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
    border: 1px solid rgba(0,255,136,0.4);
    padding: 4px 10px;
    border-radius: 2px;
    flex-shrink: 0;
    animation: tagBlink 3s ease-in-out infinite;
  }
  @keyframes tagBlink {
    0%, 80%, 100% { border-color: rgba(0,255,136,0.4); }
    90% { border-color: rgba(0,255,136,0.9); box-shadow: 0 0 8px rgba(0,255,136,0.3); }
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
    background: linear-gradient(90deg, rgba(0,255,136,0.4), transparent);
    position: relative;
    overflow: hidden;
  }
  .divider::after {
    content: '';
    position: absolute;
    top: 0; left: -100%;
    width: 60%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(0,255,136,0.8), transparent);
    animation: dividerSweep 3s ease-in-out infinite;
  }
  @keyframes dividerSweep {
    0%   { left: -60%; }
    100% { left: 110%; }
  }

  /* ════════════════════════════
     PROGRESS BARS
  ════════════════════════════ */
  .progress-grid { display: grid; gap: 16px; }

  .progress-item {
    display: grid;
    grid-template-columns: 220px 1fr 44px;
    align-items: center;
    gap: 16px;
  }

  .progress-label {
    font-size: 12px;
    letter-spacing: 0.5px;
    color: rgba(245,240,232,0.7);
  }

  .progress-bar {
    height: 6px;
    background: rgba(245,240,232,0.06);
    border-radius: 0;
    overflow: hidden;
    position: relative;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
    width: 0%;
    transition: width 1.4s cubic-bezier(0.4, 0, 0.2, 1);
    position: relative;
  }
  .progress-fill::after {
    content: '';
    position: absolute;
    right: 0; top: -3px;
    width: 2px; height: 12px;
    background: white;
    box-shadow: 0 0 10px white;
  }
  /* Shimmer */
  .progress-fill::before {
    content: '';
    position: absolute;
    top: 0; left: -80px;
    width: 80px; height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
    animation: shimmer 2s ease-in-out infinite 1.5s;
  }
  @keyframes shimmer {
    0%   { left: -80px; }
    100% { left: 110%; }
  }

  .progress-pct {
    font-size: 11px;
    color: var(--accent);
    text-align: right;
    font-weight: 700;
  }

  /* ════════════════════════════
     FEATURES GRID
  ════════════════════════════ */
  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1px;
    background: rgba(0,255,136,0.08);
    border: 1px solid rgba(0,255,136,0.12);
  }

  .feature-card {
    background: rgba(10,10,15,0.97);
    padding: 26px 22px;
    position: relative;
    overflow: hidden;
    cursor: default;
    transition: background 0.3s;
  }
  .feature-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s ease;
  }
  .feature-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at 50% 120%, rgba(0,255,136,0.06) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .feature-card:hover::before  { transform: scaleX(1); }
  .feature-card:hover::after   { opacity: 1; }
  .feature-card:hover { background: rgba(0,255,136,0.02); }

  .feature-icon {
    font-size: 30px;
    margin-bottom: 12px;
    display: block;
    transition: transform 0.3s;
  }
  .feature-card:hover .feature-icon { transform: scale(1.15) translateY(-2px); }

  .feature-name {
    font-size: 11px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: rgba(245,240,232,0.75);
    font-weight: 700;
    position: relative;
    z-index: 1;
  }

  /* ════════════════════════════
     WORKFLOW
  ════════════════════════════ */
  .workflow-wrap { overflow-x: auto; padding-bottom: 8px; }

  .workflow-tree {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0;
    min-width: 520px;
  }

  .node-box {
    background: var(--ink);
    border: 1px solid rgba(0,255,136,0.25);
    padding: 12px 24px;
    font-size: 11px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    white-space: nowrap;
    position: relative;
    transition: border-color 0.3s, box-shadow 0.3s, transform 0.3s;
    cursor: default;
  }
  .node-box:hover {
    border-color: var(--accent);
    box-shadow: 0 0 20px rgba(0,255,136,0.2);
    transform: scale(1.03);
  }
  .node-box.primary {
    border-color: var(--accent);
    color: var(--accent);
    box-shadow: 0 0 16px rgba(0,255,136,0.15);
  }
  .node-box.primary::before {
    content: '';
    position: absolute;
    inset: -1px;
    border-radius: inherit;
    background: linear-gradient(135deg, rgba(0,255,136,0.1), transparent);
    z-index: -1;
  }

  .v-line {
    width: 1px;
    height: 24px;
    background: linear-gradient(to bottom, rgba(0,255,136,0.5), rgba(0,255,136,0.2));
    position: relative;
  }
  .v-line::after {
    content: '';
    position: absolute;
    bottom: 0; left: -3px;
    width: 7px; height: 7px;
    border-right: 1px solid rgba(0,255,136,0.5);
    border-bottom: 1px solid rgba(0,255,136,0.5);
    transform: rotate(45deg);
  }

  .branch-row {
    display: flex;
    gap: 0;
    align-items: flex-start;
    position: relative;
  }
  .branch-row::before {
    content: '';
    position: absolute;
    top: 0;
    left: 20%; right: 20%;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(0,255,136,0.25), transparent);
  }
  .branch-col {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .branch-spacer { width: 80px; }

  /* ════════════════════════════
     TECH TABLE
  ════════════════════════════ */
  .tech-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
  }
  .tech-table th {
    text-align: left;
    padding: 10px 18px;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent);
    border-bottom: 1px solid rgba(0,255,136,0.2);
    background: rgba(0,255,136,0.03);
  }
  .tech-table td {
    padding: 13px 18px;
    border-bottom: 1px solid rgba(245,240,232,0.04);
    color: rgba(245,240,232,0.65);
    transition: background 0.2s, color 0.2s;
  }
  .tech-table tr:hover td { background: rgba(0,255,136,0.03); color: var(--paper); }
  .tech-table td:first-child {
    color: var(--accent3);
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
    font-size: 11px;
  }

  /* ════════════════════════════
     FILE TREE
  ════════════════════════════ */
  .file-tree {
    background: rgba(245,240,232,0.02);
    border: 1px solid rgba(0,255,136,0.08);
    padding: 28px;
    font-size: 13px;
    line-height: 2.1;
    position: relative;
    overflow: hidden;
  }
  .file-tree::before {
    content: 'STRUCTURE';
    position: absolute;
    top: 12px; right: 16px;
    font-size: 9px;
    letter-spacing: 3px;
    color: rgba(0,255,136,0.2);
  }

  .tree-line { display: flex; align-items: center; gap: 8px; }
  .tree-indent  { padding-left: 22px; }
  .tree-indent2 { padding-left: 44px; }
  .t-dir  { color: var(--accent3); }
  .t-py   { color: #ffcc00; }
  .t-html { color: #ff7043; }
  .t-css  { color: var(--accent3); }
  .t-js   { color: #ffcc00; }
  .t-txt  { color: rgba(245,240,232,0.35); }
  .t-md   { color: var(--accent); }

  /* ════════════════════════════
     INSTALL STEPS
  ════════════════════════════ */
  .install-steps { display: grid; gap: 14px; }

  .install-step {
    display: grid;
    grid-template-columns: 44px 1fr;
    gap: 18px;
    align-items: start;
  }

  .step-num {
    width: 38px; height: 38px;
    border: 1px solid rgba(0,255,136,0.5);
    color: var(--accent);
    display: flex; align-items: center; justify-content: center;
    font-size: 12px; font-weight: 700;
    flex-shrink: 0;
    position: relative;
    transition: all 0.3s;
    cursor: default;
  }
  .step-num:hover {
    background: rgba(0,255,136,0.1);
    box-shadow: 0 0 16px rgba(0,255,136,0.2);
  }
  .step-num::before {
    content: '';
    position: absolute;
    inset: -4px;
    border: 1px solid rgba(0,255,136,0.1);
  }

  .step-content { padding-top: 8px; }
  .step-title {
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--paper);
    margin-bottom: 8px;
    font-weight: 700;
  }
  .code-block {
    background: rgba(0,0,0,0.6);
    border: 1px solid rgba(0,255,136,0.12);
    border-left: 3px solid var(--accent);
    padding: 12px 16px;
    font-size: 12px;
    color: var(--accent);
    font-family: 'Space Mono', monospace;
    line-height: 1.8;
    position: relative;
    overflow: hidden;
  }
  .code-block::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(0,255,136,0.03) 0%, transparent 60%);
    pointer-events: none;
  }

  /* ════════════════════════════
     CREDENTIALS BOX
  ════════════════════════════ */
  .creds-box {
    border: 1px solid rgba(255,51,102,0.35);
    background: rgba(255,51,102,0.04);
    padding: 24px;
    position: relative;
    margin-top: 24px;
    animation: warningPulse 3s ease-in-out infinite;
  }
  @keyframes warningPulse {
    0%, 100% { border-color: rgba(255,51,102,0.35); }
    50%       { border-color: rgba(255,51,102,0.6); box-shadow: 0 0 12px rgba(255,51,102,0.1); }
  }
  .creds-box::before {
    content: '⚠ SECURITY NOTICE';
    position: absolute;
    top: -10px; left: 20px;
    background: var(--ink);
    padding: 0 10px;
    font-size: 10px;
    letter-spacing: 2px;
    color: var(--accent2);
  }
  .cred-row { display: flex; gap: 24px; margin-bottom: 10px; align-items: center; }
  .cred-key {
    font-size: 10px; letter-spacing: 2px; color: rgba(245,240,232,0.35);
    width: 100px; text-transform: uppercase;
  }
  .cred-val { font-size: 13px; color: var(--accent); font-weight: 700; }

  /* ════════════════════════════
     SECURITY
  ════════════════════════════ */
  .security-grid { display: grid; gap: 12px; }
  .security-item { display: flex; align-items: center; gap: 14px; }
  .sec-label {
    font-size: 11px; letter-spacing: 1px;
    width: 240px; color: rgba(245,240,232,0.55);
    text-transform: uppercase; flex-shrink: 0;
  }
  .sec-dots { display: flex; gap: 5px; }
  .dot {
    width: 14px; height: 14px;
    background: var(--accent);
    opacity: 0.1;
    clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
    transition: opacity 0.3s, transform 0.3s;
  }
  .dot.active {
    opacity: 1;
    box-shadow: 0 0 10px rgba(0,255,136,0.5);
  }
  /* Staggered blink per dot */
  .dot.active:nth-child(1) { animation: dotBlink 2s 0.0s ease-in-out infinite; }
  .dot.active:nth-child(2) { animation: dotBlink 2s 0.2s ease-in-out infinite; }
  .dot.active:nth-child(3) { animation: dotBlink 2s 0.4s ease-in-out infinite; }
  .dot.active:nth-child(4) { animation: dotBlink 2s 0.6s ease-in-out infinite; }
  .dot.active:nth-child(5) { animation: dotBlink 2s 0.8s ease-in-out infinite; }
  @keyframes dotBlink {
    0%, 100% { opacity: 1; transform: scale(1); }
    50%       { opacity: 0.4; transform: scale(0.8); }
  }

  .sec-tags { display: flex; gap: 16px; margin-top: 20px; flex-wrap: wrap; }
  .sec-tag {
    font-size: 11px;
    color: rgba(0,255,136,0.7);
    display: flex; align-items: center; gap: 6px;
  }
  .sec-tag::before { content: '✔'; color: var(--accent); }

  /* ════════════════════════════
     ROADMAP
  ════════════════════════════ */
  .roadmap-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 8px;
  }
  .roadmap-item {
    display: flex; align-items: center; gap: 12px;
    padding: 13px 16px;
    border: 1px solid rgba(245,240,232,0.05);
    font-size: 12px;
    letter-spacing: 0.3px;
    color: rgba(245,240,232,0.55);
    transition: all 0.25s;
    cursor: default;
    position: relative;
    overflow: hidden;
  }
  .roadmap-item::before {
    content: '';
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 2px;
    background: var(--accent);
    transform: scaleY(0);
    transition: transform 0.3s;
  }
  .roadmap-item:hover::before { transform: scaleY(1); }
  .roadmap-item:hover {
    border-color: rgba(0,255,136,0.2);
    color: var(--paper);
    background: rgba(0,255,136,0.03);
    padding-left: 20px;
  }
  .roadmap-check {
    width: 17px; height: 17px;
    border: 1px solid rgba(0,255,136,0.35);
    display: flex; align-items: center; justify-content: center;
    font-size: 9px; color: var(--accent);
    flex-shrink: 0;
    transition: all 0.3s;
  }
  .roadmap-item:hover .roadmap-check {
    background: rgba(0,255,136,0.1);
    border-color: var(--accent);
  }

  /* ════════════════════════════
     CONTRIBUTING
  ════════════════════════════ */
  .contrib-grid { display: flex; gap: 8px; flex-wrap: wrap; }
  .contrib-step {
    background: rgba(245,240,232,0.02);
    border: 1px solid rgba(245,240,232,0.07);
    padding: 18px 20px;
    font-size: 12px;
    color: rgba(245,240,232,0.5);
    flex: 1; min-width: 150px;
    transition: all 0.25s;
    cursor: default;
    position: relative;
    overflow: hidden;
  }
  .contrib-step::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
    transform: scaleX(0);
    transition: transform 0.3s;
    transform-origin: left;
  }
  .contrib-step:hover::after { transform: scaleX(1); }
  .contrib-step:hover { border-color: rgba(0,255,136,0.2); color: var(--paper); }
  .contrib-label {
    color: var(--accent); font-weight: 700;
    margin-bottom: 6px; letter-spacing: 1px;
    font-size: 10px; text-transform: uppercase;
  }

  /* ════════════════════════════
     AUTHOR
  ════════════════════════════ */
  .author-card {
    display: flex; align-items: center; gap: 28px;
    background: rgba(245,240,232,0.015);
    border: 1px solid rgba(0,255,136,0.12);
    padding: 28px 32px;
    transition: border-color 0.3s, box-shadow 0.3s;
  }
  .author-card:hover {
    border-color: rgba(0,255,136,0.25);
    box-shadow: 0 0 30px rgba(0,255,136,0.05);
  }
  .author-avatar {
    width: 76px; height: 76px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent3));
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-size: 28px; font-weight: 800;
    color: var(--ink); flex-shrink: 0;
    position: relative;
    animation: avatarGlow 3s ease-in-out infinite;
  }
  .author-avatar::after {
    content: '';
    position: absolute;
    inset: -3px;
    border-radius: 50%;
    border: 1px solid rgba(0,255,136,0.3);
    animation: avatarRing 3s ease-in-out infinite;
  }
  @keyframes avatarGlow {
    0%,100% { box-shadow: 0 0 16px rgba(0,255,136,0.2); }
    50%      { box-shadow: 0 0 32px rgba(0,255,136,0.4); }
  }
  @keyframes avatarRing {
    0%,100% { transform: scale(1); opacity:0.5; }
    50%      { transform: scale(1.08); opacity:0.8; }
  }
  .author-name {
    font-family: 'Syne', sans-serif;
    font-size: 22px; font-weight: 700; margin-bottom: 4px;
  }
  .author-role {
    font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase;
    color: rgba(245,240,232,0.35); margin-bottom: 14px;
  }
  .skill-pills { display: flex; flex-wrap: wrap; gap: 6px; }
  .skill-pill {
    font-size: 10px; padding: 3px 11px;
    border: 1px solid rgba(0,170,255,0.35);
    color: var(--accent3); letter-spacing: 1px; text-transform: uppercase;
    transition: all 0.2s;
    cursor: default;
  }
  .skill-pill:hover {
    background: rgba(0,170,255,0.08);
    border-color: var(--accent3);
  }

  /* ════════════════════════════
     LICENSE
  ════════════════════════════ */
  .license-bar {
    text-align: center;
    padding: 16px;
    border: 1px solid rgba(245,240,232,0.05);
    font-size: 10px;
    color: rgba(245,240,232,0.25);
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 40px;
  }

  /* ════════════════════════════
     FOOTER
  ════════════════════════════ */
  .footer {
    text-align: center;
    padding: 44px 0 20px;
    border-top: 1px solid rgba(0,255,136,0.08);
    margin-top: 40px;
    position: relative;
  }
  .footer::before {
    content: '';
    position: absolute;
    top: 0; left: 50%;
    transform: translateX(-50%);
    width: 100px; height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
    box-shadow: 0 0 8px var(--accent);
  }

  .star-cta {
    font-family: 'Syne', sans-serif;
    font-size: 17px; font-weight: 700;
    color: var(--accent);
    letter-spacing: 2px;
    text-shadow: 0 0 24px rgba(0,255,136,0.4);
    margin-bottom: 16px;
    animation: starPulse 2s ease-in-out infinite;
  }
  @keyframes starPulse {
    0%,100% { text-shadow: 0 0 20px rgba(0,255,136,0.3); }
    50%      { text-shadow: 0 0 40px rgba(0,255,136,0.6); }
  }

  .footer-sub {
    font-size: 11px; letter-spacing: 3px;
    color: rgba(245,240,232,0.25); text-transform: uppercase;
  }

  /* ════════════════════════════
     PARTICLE DOTS
  ════════════════════════════ */
  .particles {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
  }
  .particle {
    position: absolute;
    width: 2px; height: 2px;
    background: var(--accent);
    border-radius: 50%;
    opacity: 0;
    animation: floatParticle linear infinite;
  }

  @keyframes floatParticle {
    0%   { opacity: 0; transform: translateY(0) translateX(0); }
    10%  { opacity: 0.6; }
    90%  { opacity: 0.2; }
    100% { opacity: 0; transform: translateY(-120vh) translateX(var(--dx, 20px)); }
  }

  /* ════════════════════════════
     RESPONSIVE
  ════════════════════════════ */
  @media (max-width: 620px) {
    .progress-item { grid-template-columns: 1fr; gap: 6px; }
    .progress-pct  { text-align: left; }
    .install-step  { grid-template-columns: 1fr; }
    .author-card   { flex-direction: column; }
    .branch-row    { flex-direction: column; align-items: center; }
    .branch-spacer { width: 0; height: 20px; }
    .branch-row::before { display: none; }
  }
</style>
</head>
<body>

<!-- Floating particles -->
<div class="particles" id="particles"></div>

<div class="container">

  <!-- ══ HERO ══ -->
  <div class="hero">
    <div class="fp-ring-wrap">
      <div class="fp-orbit fp-orbit-1"></div>
      <div class="fp-orbit fp-orbit-2"></div>
      <div class="fp-orbit fp-orbit-3"></div>
      <div class="fp-core">🖐</div>
    </div>

    <h1 class="hero-title">
      <span class="line1">FINGERPRINT</span>
      <span class="line2">ATTENDANCE SYSTEM</span>
    </h1>
    <p class="hero-subtitle">Biometric · Flask · SQLite · Python</p>
    <div class="badge-row">
      <span class="badge badge-green">Python 3</span>
      <span class="badge badge-blue">Flask</span>
      <span class="badge badge-outline">SQLite</span>
      <span class="badge badge-outline">MIT License</span>
      <span class="badge badge-red">v1.0</span>
    </div>
    <p class="hero-desc">
      A modern web app to automate attendance — reducing manual work,<br>
      improving accuracy, and enabling real-time biometric tracking.
    </p>
  </div>

  <!-- ══ 01 CAPABILITIES ══ -->
  <section class="reveal">
    <div class="section-header">
      <span class="section-tag">01</span>
      <span class="section-title">System Capabilities</span>
      <div class="divider"></div>
    </div>
    <div class="progress-grid">
      <div class="progress-item">
        <span class="progress-label">Login System</span>
        <div class="progress-bar"><div class="progress-fill" data-width="100"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Student Management</span>
        <div class="progress-bar"><div class="progress-fill" data-width="100"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Attendance Tracking</span>
        <div class="progress-bar"><div class="progress-fill" data-width="95"></div></div>
        <span class="progress-pct">95%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Report Generation</span>
        <div class="progress-bar"><div class="progress-fill" data-width="90"></div></div>
        <span class="progress-pct">90%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">Security Implementation</span>
        <div class="progress-bar"><div class="progress-fill" data-width="100"></div></div>
        <span class="progress-pct">100%</span>
      </div>
      <div class="progress-item">
        <span class="progress-label">UI Responsiveness</span>
        <div class="progress-bar"><div class="progress-fill" data-width="95"></div></div>
        <span class="progress-pct">95%</span>
      </div>
    </div>
  </section>

  <!-- ══ 02 FEATURES ══ -->
  <section class="reveal">
    <div class="section-header">
      <span class="section-tag">02</span>
      <span class="section-title">Core Features</span>
      <div class="divider"></div>
    </div>
    <div class="features-grid">
      <div class="feature-card"><span class="feature-icon">🔐</span><div class="feature-name">Secure Admin Login</div></div>
      <div class="feature-card"><span class="feature-icon">👨‍🎓</span><div class="feature-name">Student Registration</div></div>
      <div class="feature-card"><span class="feature-icon">🖐</span><div class="feature-name">Fingerprint Simulation</div></div>
      <div class="feature-card"><span class="feature-icon">📊</span><div class="feature-name">Real-Time Dashboard</div></div>
      <div class="feature-card"><span class="feature-icon">📁</span><div class="feature-name">CSV Report Export</div></div>
      <div class="feature-card"><span class="feature-icon">🛡</span><div class="feature-name">Password Hashing</div></div>
      <div class="feature-card"><span class="feature-icon">📱</span><div class="feature-name">Responsive UI</div></div>
      <div class="feature-card"><span class="feature-icon">⚡</span><div class="feature-name">Fast SQLite DB</div></div>
    </div>
  </section>

  <!-- ══ 03 WORKFLOW ══ -->
  <section class="reveal">
    <div class="section-header">
      <span class="section-tag">03</span>
      <span class="section-title">System Workflow</span>
      <div class="divider"></div>
    </div>
    <div class="workflow-wrap">
      <div class="workflow-tree">
        <div class="node-box primary">LOGIN</div>
        <div class="v-line"></div>
        <div class="node-box primary">DASHBOARD</div>
        <div class="v-line"></div>
        <div class="branch-row">
          <div class="branch-col">
            <div class="v-line"></div>
            <div class="node-box">STUDENT MODULE</div>
          </div>
          <div class="branch-spacer"></div>
          <div class="branch-col">
            <div class="v-line"></div>
            <div class="node-box">ATTENDANCE MODULE</div>
            <div class="v-line"></div>
            <div class="node-box">FINGERPRINT SIMULATION</div>
            <div class="v-line"></div>
            <div class="node-box primary">MARK PRESENT ✓</div>
          </div>
          <div class="branch-spacer"></div>
          <div class="branch-col">
            <div class="v-line"></div>
            <div class="node-box">REPORTS MODULE</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ 04 TECH STACK ══ -->
  <section class="reveal">
    <div class="section-header">
      <span class="section-tag">04</span>
      <span class="section-title">Technology Stack</span>
      <div class="divider"></div>
    </div>
    <table class="tech-table">
      <thead><tr><th>Layer</th><th>Technology</th></tr></thead>
      <tbody>
        <tr><td>Backend</td><td>Python 3 + Flask Framework</td></tr>
        <tr><td>Frontend</td><td>HTML5 + CSS3 + Vanilla JavaScript</td></tr>
        <tr><td>Database</td><td>SQLite3 (Lightweight, File-based)</td></tr>
        <tr><td>Security</td><td>Hashlib + Flask Session Management</td></tr>
        <tr><td>Server</td><td>Flask Development Server</td></tr>
      </tbody>
    </table>
  </section>

  <!-- ══ 05 STRUCTURE ══ -->
  <section class="reveal">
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

  <!-- ══ 06 INSTALLATION ══ -->
  <section class="reveal">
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
    <div class="creds-box">
      <div class="cred-row"><span class="cred-key">Username</span><span class="cred-val">admin</span></div>
      <div class="cred-row"><span class="cred-key">Password</span><span class="cred-val">admin123</span></div>
      <p style="font-size:11px; color:rgba(255,51,102,0.65); letter-spacing:1px; margin-top:4px;">⚠ CHANGE CREDENTIALS BEFORE DEPLOYMENT</p>
    </div>
  </section>

  <!-- ══ 07 SECURITY ══ -->
  <section class="reveal">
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
    <div class="sec-tags">
      <span class="sec-tag">Encrypted Password Storage</span>
      <span class="sec-tag">Safe Database Queries</span>
      <span class="sec-tag">Protected Admin Routes</span>
    </div>
  </section>

  <!-- ══ 08 ROADMAP ══ -->
  <section class="reveal">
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

  <!-- ══ 09 CONTRIBUTING ══ -->
  <section class="reveal">
    <div class="section-header">
      <span class="section-tag">09</span>
      <span class="section-title">Contributing</span>
      <div class="divider"></div>
    </div>
    <div class="contrib-grid">
      <div class="contrib-step"><div class="contrib-label">Step 1</div>Fork the Repository</div>
      <div class="contrib-step"><div class="contrib-label">Step 2</div>Create Feature Branch</div>
      <div class="contrib-step"><div class="contrib-label">Step 3</div>Commit Changes</div>
      <div class="contrib-step"><div class="contrib-label">Step 4</div>Push & Pull Request</div>
    </div>
  </section>

  <!-- ══ 10 AUTHOR ══ -->
  <section class="reveal">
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
  <div class="license-bar">Released under the MIT License</div>

  <!-- FOOTER -->
  <div class="footer">
    <div class="star-cta">⭐ IF YOU LIKE THIS PROJECT, PLEASE GIVE IT A STAR ⭐</div>
    <div class="footer-sub">✨ THANK YOU FOR VISITING ✨</div>
  </div>

</div><!-- /container -->

<script>
// ── PARTICLES ──────────────────────────────
(function() {
  const wrap = document.getElementById('particles');
  const colors = ['rgba(0,255,136,0.5)', 'rgba(0,170,255,0.4)', 'rgba(0,255,136,0.3)'];
  for (let i = 0; i < 28; i++) {
    const p = document.createElement('div');
    p.className = 'particle';
    const x = Math.random() * 100;
    const dur = 10 + Math.random() * 20;
    const delay = Math.random() * 20;
    const dx = (Math.random() - 0.5) * 80;
    p.style.cssText = `
      left: ${x}%;
      bottom: -10px;
      width: ${Math.random() < 0.3 ? 3 : 2}px;
      height: ${Math.random() < 0.3 ? 3 : 2}px;
      background: ${colors[Math.floor(Math.random() * colors.length)]};
      animation-duration: ${dur}s;
      animation-delay: ${delay}s;
      --dx: ${dx}px;
    `;
    wrap.appendChild(p);
  }
})();

// ── SCROLL REVEAL ──────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry, idx) => {
    if (entry.isIntersecting) {
      setTimeout(() => {
        entry.target.classList.add('visible');
        // Animate progress bars in this section
        entry.target.querySelectorAll('.progress-fill[data-width]').forEach((bar, i) => {
          setTimeout(() => {
            bar.style.width = bar.dataset.width + '%';
          }, i * 120);
        });
      }, 80);
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('section.reveal').forEach(s => observer.observe(s));

// ── TYPED CURSOR on hero subtitle ──────────
(function() {
  const el = document.querySelector('.hero-subtitle');
  const text = el.textContent;
  el.textContent = '';
  el.style.opacity = '1';
  let i = 0;
  function type() {
    if (i <= text.length) {
      el.textContent = text.slice(0, i);
      i++;
      setTimeout(type, 45);
    }
  }
  setTimeout(type, 900);
})();

// ── GLITCH on title hover ──────────────────
document.querySelector('.hero-title').addEventListener('mouseenter', function() {
  this.style.filter = 'blur(0.5px)';
  setTimeout(() => { this.style.filter = ''; }, 80);
  setTimeout(() => { this.style.filter = 'blur(0.5px)'; }, 160);
  setTimeout(() => { this.style.filter = ''; }, 200);
});

// ── RIPPLE on node boxes ───────────────────
document.querySelectorAll('.node-box').forEach(node => {
  node.addEventListener('click', function(e) {
    const r = document.createElement('span');
    r.style.cssText = `
      position:absolute; border-radius:50%;
      width:60px; height:60px;
      background: rgba(0,255,136,0.2);
      transform: scale(0); top:50%; left:50%;
      margin:-30px 0 0 -30px;
      animation: rippleOut 0.5s ease both;
      pointer-events:none;
    `;
    this.style.position = 'relative';
    this.style.overflow = 'hidden';
    this.appendChild(r);
    setTimeout(() => r.remove(), 500);
  });
});

// Ripple keyframe via stylesheet
const style = document.createElement('style');
style.textContent = `@keyframes rippleOut { to { transform: scale(4); opacity: 0; } }`;
document.head.appendChild(style);

// ── COUNTER animation on stat pct values ──
document.querySelectorAll('.progress-pct').forEach(el => {
  const val = parseInt(el.textContent);
  el.dataset.val = val;
});
</script>
</body>
</html>
