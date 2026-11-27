<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ตะลุยอวกาศเรขาคณิต ป.1 - ทบทวนก่อนสอบ บทที่ 9</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Mali:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --space-bg: radial-gradient(ellipse at top, #1E1B4B 0%, #0F172A 55%, #050814 100%);
      --card-bg: rgba(255, 255, 255, 0.96);
      --primary: #FF7A59;
      --primary-dark: #E05A3A;
      --secondary: #38BDF8;
      --secondary-dark: #0284C7;
      --success: #22C55E;
      --warning: #FBBF24;
      --danger: #EF4444;
      --text: #1E293B;
      --text-muted: #64748B;
      --holo-shadow: 0 0 32px rgba(56, 189, 248, 0.28), 0 12px 28px rgba(0, 0, 0, 0.45);
      --radius: 24px;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Mali', 'Sarabun', 'Tahoma', sans-serif;
      background: var(--space-bg);
      min-height: 100vh;
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      overflow-x: hidden;
      position: relative;
    }

    /* === SPACE BACKGROUND LAYERS === */
    .space-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    /* Glowing Nebulas */
    .nebula {
      position: absolute;
      border-radius: 50%;
      filter: blur(70px);
      opacity: 0.42;
      animation: nebulaDrift 16s ease-in-out infinite alternate;
    }
    .nebula-1 {
      width: 420px; height: 420px;
      background: radial-gradient(circle, #7C3AED, transparent 70%);
      top: -100px; left: -120px;
    }
    .nebula-2 {
      width: 460px; height: 460px;
      background: radial-gradient(circle, #0284C7, transparent 70%);
      bottom: -120px; right: -100px;
      animation-delay: -6s;
    }
    .nebula-3 {
      width: 300px; height: 300px;
      background: radial-gradient(circle, #DB2777, transparent 70%);
      top: 40%; right: 15%;
      opacity: 0.25;
      animation-delay: -10s;
    }
    @keyframes nebulaDrift {
      from { transform: translate(0, 0) scale(1); }
      to { transform: translate(30px, 25px) scale(1.12); }
    }

    /* Twinkling Stars */
    .star-dot {
      position: absolute;
      background: #FFFFFF;
      border-radius: 50%;
      box-shadow: 0 0 6px #FFFFFF;
      animation: twinkle linear infinite;
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0.2; transform: scale(0.8); }
      50% { opacity: 1; transform: scale(1.3); }
    }

    /* Shooting Stars */
    .shooting-star {
      position: absolute;
      width: 110px;
      height: 2px;
      background: linear-gradient(90deg, rgba(255,255,255,0), #7DD3FC, #FFFFFF);
      border-radius: 99px;
      opacity: 0;
      transform: rotate(-28deg);
      animation: shoot 7s ease-in-out infinite;
    }
    .shooting-star.s2 {
      animation-delay: 3.5s;
    }
    @keyframes shoot {
      0% { transform: translate(0, 0) rotate(-28deg); opacity: 0; }
      5% { opacity: 1; }
      20% { transform: translate(-420px, 230px) rotate(-28deg); opacity: 0; }
      100% { opacity: 0; }
    }

    /* Floating Space Objects (Planets, Rockets, UFOs) */
    .bg-decor {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .space-obj {
      position: absolute;
      font-size: 2.6rem;
      filter: drop-shadow(0 0 12px rgba(125, 211, 252, 0.55));
      animation: floatSpace 9s infinite ease-in-out;
      opacity: 0.85;
    }
    @keyframes floatSpace {
      0%, 100% { transform: translateY(0px) rotate(-4deg); }
      50% { transform: translateY(-22px) rotate(8deg); }
    }

    /* === MAIN CONTAINER === */
    .app-container {
      width: 100%;
      max-width: 820px;
      min-height: 100vh;
      padding: 16px;
      position: relative;
      z-index: 1;
      display: flex;
      flex-direction: column;
    }

    /* Space HUD Header Bar */
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(12px);
      border: 2px solid rgba(56, 189, 248, 0.45);
      padding: 10px 16px;
      border-radius: 50px;
      box-shadow: 0 0 20px rgba(56, 189, 248, 0.2);
      margin-bottom: 16px;
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 700;
      font-size: 1.05rem;
      color: #E0F2FE;
      text-shadow: 0 0 8px rgba(56, 189, 248, 0.6);
    }

    .top-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .icon-btn {
      border: 1px solid rgba(148, 163, 184, 0.35);
      background: rgba(30, 41, 59, 0.9);
      color: #E2E8F0;
      border-radius: 50px;
      padding: 8px 14px;
      font-family: inherit;
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 5px;
      transition: transform 0.15s, background 0.15s, border-color 0.15s;
    }
    .icon-btn:active { transform: scale(0.94); }
    .icon-btn.active {
      background: linear-gradient(135deg, #0284C7, #2563EB);
      border-color: #7DD3FC;
      color: #FFFFFF;
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.4);
    }

    /* Screens & Holo Cards */
    .screen {
      display: none;
      flex: 1;
      flex-direction: column;
      animation: fadeIn 0.35s ease;
    }
    .screen.active { display: flex; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: var(--card-bg);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--holo-shadow);
      border: 3px solid #7DD3FC;
      position: relative;
    }

    /* Home Screen */
    .hero {
      text-align: center;
      margin-bottom: 18px;
    }
    .hero-badge {
      display: inline-block;
      background: linear-gradient(135deg, #1E1B4B, #4338CA);
      color: #FDE047;
      padding: 5px 16px;
      border-radius: 50px;
      font-size: 0.88rem;
      font-weight: 700;
      margin-bottom: 8px;
      box-shadow: 0 4px 10px rgba(30, 27, 75, 0.25);
    }
    .hero h1 {
      margin: 0 0 6px;
      font-size: clamp(1.45rem, 4.5vw, 2.15rem);
      color: #1E1B4B;
      text-shadow: 2px 2px 0 #BAE6FD;
    }
    .hero p {
      margin: 0;
      color: #475569;
      font-size: 1rem;
      font-weight: 600;
    }

    .student-box {
      background: linear-gradient(135deg, #EFF6FF, #F5F3FF);
      border: 3px dashed #818CF8;
      border-radius: 20px;
      padding: 14px 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin-bottom: 18px;
    }
    .student-box label {
      font-weight: 700;
      color: #3730A3;
    }
    .student-box input {
      font-family: inherit;
      font-size: 1.05rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 14px;
      border: 2px solid #6366F1;
      outline: none;
      width: 225px;
      text-align: center;
      color: var(--text);
      background: white;
    }
    .student-box input:focus { border-color: #0284C7; box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.25); }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 14px;
    }

    .level-btn {
      border: 2px solid rgba(255,255,255,0.4);
      border-radius: 22px;
      padding: 18px;
      text-align: left;
      cursor: pointer;
      font-family: inherit;
      color: white;
      position: relative;
      overflow: hidden;
      transition: transform 0.15s, box-shadow 0.15s;
      display: flex;
      align-items: center;
      gap: 14px;
      box-shadow: 0 6px 0 rgba(15, 23, 42, 0.35), 0 10px 20px rgba(0,0,0,0.12);
    }
    .level-btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 rgba(15, 23, 42, 0.35);
    }
    .level-btn .lvl-icon {
      font-size: 2.5rem;
      background: rgba(255,255,255,0.22);
      width: 64px;
      height: 64px;
      border-radius: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      backdrop-filter: blur(4px);
    }
    .level-btn .lvl-info h3 {
      margin: 0 0 4px;
      font-size: 1.15rem;
    }
    .level-btn .lvl-info p {
      margin: 0;
      font-size: 0.85rem;
      opacity: 0.95;
      line-height: 1.3;
    }
    .level-btn .lvl-stars {
      position: absolute;
      top: 10px;
      right: 14px;
      font-size: 0.95rem;
      background: rgba(15, 23, 42, 0.35);
      padding: 2px 8px;
      border-radius: 20px;
    }

    /* Cosmic Gradients for Planets/Missions */
    .btn-study { background: linear-gradient(135deg, #4F46E5, #7C3AED); grid-column: 1 / -1; }
    .btn-lvl1 { background: linear-gradient(135deg, #0EA5E9, #2563EB); }
    .btn-lvl2 { background: linear-gradient(135deg, #10B981, #047857); }
    .btn-lvl3 { background: linear-gradient(135deg, #EC4899, #9333EA); }
    .btn-exam { background: linear-gradient(135deg, #F59E0B, #EA580C); }

    /* Creator Credit Banner */
    .creator-credit {
      margin-top: 20px;
      padding: 12px 16px;
      background: linear-gradient(135deg, #0F172A, #1E1B4B);
      border: 2px solid #38BDF8;
      border-radius: 18px;
      text-align: center;
      color: #7DD3FC;
      font-size: 0.95rem;
      font-weight: 700;
      line-height: 1.5;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.25);
    }
    .creator-credit span {
      display: inline-block;
      color: #FDE047;
    }

    /* Study Screen */
    .study-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
      flex-wrap: wrap;
      justify-content: center;
    }
    .tab-btn {
      border: 2px solid #CBD5E1;
      background: white;
      padding: 10px 18px;
      border-radius: 50px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.98rem;
      cursor: pointer;
      color: var(--text-muted);
    }
    .tab-btn.active {
      background: linear-gradient(135deg, #0EA5E9, #2563EB);
      border-color: #0369A1;
      color: white;
    }

    .study-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 14px;
    }
    .study-item {
      background: #F8FAFC;
      border: 3px solid #E2E8F0;
      border-radius: 20px;
      padding: 14px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.15s, border-color 0.15s;
    }
    .study-item:hover { border-color: var(--secondary); transform: translateY(-3px); }
    .study-item h4 { margin: 8px 0 4px; font-size: 1.05rem; color: #0F172A; }
    .study-item p { margin: 0; font-size: 0.85rem; color: var(--text-muted); }
    .study-item .speak-hint {
      display: inline-block;
      margin-top: 6px;
      font-size: 0.78rem;
      background: #E0F2FE;
      color: #0369A1;
      padding: 3px 10px;
      border-radius: 20px;
      font-weight: 600;
    }

    /* Quiz Screen */
    .quiz-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }
    .progress-wrap {
      flex: 1;
      background: rgba(15, 23, 42, 0.75);
      height: 20px;
      border-radius: 20px;
      overflow: hidden;
      border: 2px solid rgba(125, 211, 252, 0.5);
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #38BDF8, #4ADE80);
      border-radius: 20px;
      transition: width 0.35s ease;
    }
    .q-counter {
      font-weight: 700;
      font-size: 1rem;
      color: #FFFFFF;
      background: rgba(15, 23, 42, 0.82);
      border: 2px solid rgba(125, 211, 252, 0.5);
      padding: 6px 14px;
      border-radius: 20px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.25);
    }

    .question-card {
      background: var(--card-bg);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--holo-shadow);
      border: 3px solid #7DD3FC;
      text-align: center;
      margin-bottom: 16px;
    }

    .question-top {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 14px;
    }
    .question-text {
      font-size: clamp(1.18rem, 3.6vw, 1.48rem);
      font-weight: 700;
      color: #1E293B;
      margin: 0;
      line-height: 1.4;
    }
    .speak-btn {
      border: none;
      background: #FEF3C7;
      color: #D97706;
      border: 2px solid #FCD34D;
      border-radius: 50px;
      padding: 8px 14px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.92rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: transform 0.15s;
    }
    .speak-btn:active { transform: scale(0.92); }

    .visual-stage {
      background: #F8FAFC;
      border: 3px solid #CBD5E1;
      border-radius: 20px;
      padding: 16px;
      min-height: 145px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .pattern-slot {
      width: 66px;
      height: 66px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 16px;
      background: white;
      border: 2px solid #E2E8F0;
    }
    .pattern-slot.missing {
      border: 3px dashed #F97316;
      background: #FFF7ED;
      font-size: 2rem;
      font-weight: 700;
      color: #EA580C;
      animation: pulse 1.3s infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }

    /* Options Grid */
    .options-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }
    @media (max-width: 480px) {
      .options-grid.text-only { grid-template-columns: 1fr; }
    }

    .option-btn {
      border: 3px solid #93C5FD;
      background: rgba(255, 255, 255, 0.96);
      border-radius: 20px;
      padding: 14px 12px;
      font-family: inherit;
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 92px;
      box-shadow: 0 5px 0 #38BDF8, 0 8px 18px rgba(0,0,0,0.22);
      transition: transform 0.12s, border-color 0.12s, background 0.12s;
    }
    .option-btn:hover:not(:disabled) {
      border-color: #0284C7;
      background: #EFF6FF;
    }
    .option-btn:active:not(:disabled) {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #38BDF8;
    }
    .option-btn:disabled { cursor: default; }

    .option-btn.correct {
      background: #DCFCE7 !important;
      border-color: #22C55E !important;
      box-shadow: 0 5px 0 #16A34A !important;
      color: #14532D;
    }
    .option-btn.wrong {
      background: #FEE2E2 !important;
      border-color: #EF4444 !important;
      box-shadow: 0 5px 0 #DC2626 !important;
      color: #7F1D1D;
      animation: shake 0.35s;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      75% { transform: translateX(6px); }
    }

    /* Feedback Banner */
    .feedback-box {
      margin-top: 16px;
      padding: 16px;
      border-radius: 20px;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      animation: fadeIn 0.25s ease;
      box-shadow: 0 8px 24px rgba(0,0,0,0.3);
    }
    .feedback-box.show { display: flex; }
    .feedback-box.is-correct { background: #DCFCE7; border: 3px solid #22C55E; color: #14532D; }
    .feedback-box.is-wrong { background: #FEF3C7; border: 3px solid #F59E0B; color: #78350F; }
    .feedback-msg h4 { margin: 0 0 4px; font-size: 1.12rem; }
    .feedback-msg p { margin: 0; font-size: 0.95rem; font-weight: 600; }

    .next-btn {
      border: none;
      background: linear-gradient(135deg, #F97316, #EA580C);
      color: white;
      font-family: inherit;
      font-size: 1.08rem;
      font-weight: 700;
      padding: 12px 24px;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 4px 0 #9A3412;
      margin-left: auto;
    }
    .next-btn:active { transform: translateY(3px); box-shadow: 0 1px 0 #9A3412; }

    /* Result / Certificate Screen */
    .cert-card {
      background: linear-gradient(180deg, #FFFFFF 0%, #EFF6FF 100%);
      border: 6px solid #FBBF24;
      border-radius: 28px;
      padding: 26px 20px;
      text-align: center;
      box-shadow: 0 0 40px rgba(251, 191, 36, 0.35), 0 15px 35px rgba(0,0,0,0.4);
      position: relative;
    }
    .cert-badge {
      font-size: 3.6rem;
      margin-bottom: 6px;
    }
    .cert-title {
      margin: 0;
      font-size: 1.55rem;
      color: #1E1B4B;
    }
    .cert-name {
      font-size: 1.5rem;
      font-weight: 700;
      color: #0369A1;
      margin: 8px 0;
      padding: 6px 18px;
      background: #E0F2FE;
      border: 2px solid #7DD3FC;
      display: inline-block;
      border-radius: 50px;
    }
    .cert-score {
      font-size: 2.3rem;
      font-weight: 700;
      color: #16A34A;
      margin: 8px 0;
    }
    .stars-big {
      font-size: 2.6rem;
      letter-spacing: 6px;
      margin: 6px 0 14px;
    }
    .topic-breakdown {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      margin: 16px 0;
      text-align: center;
    }
    .topic-pill {
      background: white;
      border: 2px solid #CBD5E1;
      border-radius: 16px;
      padding: 10px;
      font-size: 0.9rem;
      font-weight: 700;
    }
    .cert-creator {
      margin-top: 14px;
      padding: 10px 14px;
      background: #1E1B4B;
      color: #FDE047;
      border-radius: 14px;
      font-size: 0.9rem;
      font-weight: 700;
    }
    .cert-actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 18px;
    }
    .action-btn {
      border: none;
      padding: 12px 22px;
      border-radius: 50px;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      color: white;
      box-shadow: 0 4px 0 rgba(0,0,0,0.25);
    }
    .action-btn:active { transform: translateY(3px); box-shadow: 0 1px 0 rgba(0,0,0,0.25); }

    .confetti-piece {
      position: fixed;
      width: 10px;
      height: 10px;
      top: -10px;
      z-index: 999;
      pointer-events: none;
      animation: fall linear forwards;
    }
    @keyframes fall {
      to { transform: translateY(105vh) rotate(720deg); opacity: 0; }
    }
  </style>
</head>
<body>
  <!-- Deep Space Sky, Nebulas, Stars & Shooting Stars -->
  <div class="space-layer" id="spaceLayer">
    <div class="nebula nebula-1"></div>
    <div class="nebula nebula-2"></div>
    <div class="nebula nebula-3"></div>
    <div class="shooting-star" style="top:12%; left:85%;"></div>
    <div class="shooting-star s2" style="top:35%; left:95%;"></div>
  </div>

  <!-- Floating Space Objects -->
  <div class="bg-decor">
    <span class="space-obj" style="top:7%; left:4%; animation-delay:0s;">🪐</span>
    <span class="space-obj" style="top:14%; right:5%; animation-delay:1.5s;">🚀</span>
    <span class="space-obj" style="bottom:14%; left:5%; animation-delay:3s;">🛸</span>
    <span class="space-obj" style="bottom:9%; right:6%; animation-delay:2s;">🌙</span>
    <span class="space-obj" style="top:52%; left:2%; font-size:2rem; animation-delay:4s;">☄️</span>
  </div>

  <div class="app-container">
    <!-- Top Space HUD Navigation Bar -->
    <div class="top-bar">
      <div class="brand">
        <span>🚀</span>
        <span>ภารกิจอวกาศ: เรขาคณิต ป.1</span>
      </div>
      <div class="top-controls">
        <button id="homeNavBtn" class="icon-btn" onclick="goHome()" style="display:none;">🏠 ยานแม่</button>
        <button id="autoVoiceBtn" class="icon-btn active" onclick="toggleAutoVoice()" title="อ่านโจทย์อัตโนมัติ">🗣️ อ่านโจทย์: เปิด</button>
        <button id="sfxBtn" class="icon-btn active" onclick="toggleSfx()" title="เสียงเอฟเฟกต์">🔊 เสียง</button>
      </div>
    </div>

    <!-- SCREEN 1: HOME -->
    <section id="homeScreen" class="screen active">
      <div class="card">
        <div class="hero">
          <div class="hero-badge">🌌 SPACE MATH MISSION • บทที่ 9</div>
          <h1>🚀 ตะลุยอวกาศ อาณาจักรเรขาคณิต</h1>
          <p>ทบทวนก่อนสอบเก็บคะแนน คณิตศาสตร์ ชั้นประถมศึกษาปีที่ 1</p>
        </div>

        <div class="student-box">
          <label for="studentName">👩‍🚀 ชื่อนักบินอวกาศ:</label>
          <input type="text" id="studentName" placeholder="พิมพ์ชื่อเล่น หรือ ชื่อ-สกุล" maxlength="30" />
        </div>

        <div class="menu-grid">
          <button class="level-btn btn-study" onclick="openStudy()">
            <div class="lvl-icon">🛰️</div>
            <div class="lvl-info">
              <h3>สถานีคลังความรู้ 1 นาที (กดฟังเสียงได้!)</h3>
              <p>ดูภาพและรู้จัก ทรง 3 มิติ • รูป 2 มิติ • แบบรูปซ้ำ ก่อนออกเดินทาง</p>
            </div>
          </button>

          <button class="level-btn btn-lvl1" onclick="startQuiz('3d')">
            <span class="lvl-stars" id="star-3d">☆☆☆</span>
            <div class="lvl-icon">🪐</div>
            <div class="lvl-info">
              <h3>ดาวเคราะห์ 1: นักสืบ 3 มิติ</h3>
              <p>ทรงสี่เหลี่ยมมุมฉาก ทรงกลม ทรงกระบอก กรวย และสิ่งของรอบตัว</p>
            </div>
          </button>

          <button class="level-btn btn-lvl2" onclick="startQuiz('2d')">
            <span class="lvl-stars" id="star-2d">☆☆☆</span>
            <div class="lvl-icon">🛸</div>
            <div class="lvl-info">
              <h3>ดาวเคราะห์ 2: ปรมาจารย์ 2 มิติ</h3>
              <p>สามเหลี่ยม สี่เหลี่ยม วงกลม วงรี นับจำนวนด้านและมุม</p>
            </div>
          </button>

          <button class="level-btn btn-lvl3" onclick="startQuiz('pattern')">
            <span class="lvl-stars" id="star-pattern">☆☆☆</span>
            <div class="lvl-icon">🌠</div>
            <div class="lvl-info">
              <h3>ดาวเคราะห์ 3: ถอดรหัสแบบรูปซ้ำ</h3>
              <p>หารูปที่หายไป ตามรูปร่าง สี และขนาด</p>
            </div>
          </button>

          <button class="level-btn btn-exam" onclick="startQuiz('exam')">
            <span class="lvl-stars" id="star-exam">🏆</span>
            <div class="lvl-icon">☄️</div>
            <div class="lvl-info">
              <h3>ภารกิจสุดท้าย: สอบจำลองเก็บคะแนน</h3>
              <p>รวมข้อสอบ 12 ข้อ + รับเกียรติบัตรนักบินอวกาศส่งคุณครู</p>
            </div>
          </button>
        </div>

        <div class="creator-credit">
          👩‍🏫 ผู้จัดทำ: <span>นางวิรัลพัชษ์ สว่างเดือน</span><br>
          ครูผู้สอนคณิตศาสตร์ สาย MEP
        </div>
      </div>
    </section>

    <!-- SCREEN 2: STUDY ROOM -->
    <section id="studyScreen" class="screen">
      <div class="card">
        <div class="hero" style="margin-bottom:12px;">
          <h1 style="font-size:1.5rem; color:#4338CA; text-shadow:none;">🛰️ สถานีคลังความรู้ ป.1 บทที่ 9</h1>
          <p>กดที่ภาพแต่ละอันเพื่อฟังเสียงอธิบายได้เลย!</p>
        </div>

        <div class="study-tabs">
          <button class="tab-btn active" onclick="renderStudyTab('3d', this)">🧊 รูปเรขาคณิต 3 มิติ</button>
          <button class="tab-btn" onclick="renderStudyTab('2d', this)">🔺 รูปเรขาคณิต 2 มิติ</button>
          <button class="tab-btn" onclick="renderStudyTab('pattern', this)">🎨 แบบรูปซ้ำ</button>
        </div>

        <div id="studyContent" class="study-grid"></div>
      </div>
    </section>

    <!-- SCREEN 3: QUIZ GAME -->
    <section id="quizScreen" class="screen">
      <div class="quiz-header">
        <div class="q-counter" id="qCounter">ข้อ 1 / 8</div>
        <div class="progress-wrap">
          <div class="progress-bar" id="progressBar"></div>
        </div>
        <div class="q-counter" id="scoreCounter">⭐ 0</div>
      </div>

      <div class="question-card">
        <div class="question-top">
          <h2 class="question-text" id="questionText">กำลังโหลดคำถาม...</h2>
          <button class="speak-btn" onclick="speakCurrentQuestion()">🔊 ฟังโจทย์</button>
        </div>
        <div class="visual-stage" id="visualStage"></div>
      </div>

      <div class="options-grid" id="optionsGrid"></div>

      <div class="feedback-box" id="feedbackBox">
        <div class="feedback-msg">
          <h4 id="feedbackTitle">เก่งมาก!</h4>
          <p id="feedbackDesc"></p>
        </div>
        <button class="next-btn" id="nextBtn" onclick="nextQuestion()">ข้อต่อไป ➜</button>
      </div>
    </section>

    <!-- SCREEN 4: RESULT / CERTIFICATE -->
    <section id="resultScreen" class="screen">
      <div class="cert-card">
        <div class="cert-badge" id="certBadge">👩‍🚀🏆</div>
        <h2 class="cert-title" id="certTitle">เกียรติบัตรนักบินอวกาศคนเก่ง</h2>
        <div class="cert-name" id="certStudentName">น้องคนเก่ง</div>
        <div id="certModeLabel" style="color:#475569; font-weight:700;">ผ่านภารกิจสอบจำลองเก็บคะแนน</div>
        <div class="cert-score" id="certScore">12 / 12 คะแนน</div>
        <div class="stars-big" id="certStars">⭐⭐⭐</div>
        <p id="certComment" style="font-weight:700; color:#334155; margin:6px 0;"></p>

        <div class="topic-breakdown" id="topicBreakdown"></div>

        <p style="font-size:0.85rem; color:#475569; margin-top:12px;">
          📸 ถ่ายภาพหน้าจอ (แคปหน้าจอ) นี้ส่งให้คุณครูตรวจได้เลยนะจ๊ะ!
        </p>

        <div class="cert-creator">
          ผู้จัดทำ: นางวิรัลพัชษ์ สว่างเดือน • ครูผู้สอนคณิตศาสตร์ สาย MEP
        </div>

        <div class="cert-actions">
          <button class="action-btn" style="background:var(--primary);" onclick="replayCurrent()">🔄 บินอีกครั้ง</button>
          <button class="action-btn" style="background:var(--secondary-dark);" onclick="goHome()">🚀 กลับยานแม่</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    // ==========================================
    // 0. GENERATE STARFIELD IN SPACE BACKGROUND
    // ==========================================
    (function createStarfield() {
      const layer = document.getElementById('spaceLayer');
      for (let i = 0; i < 65; i++) {
        const star = document.createElement('div');
        star.className = 'star-dot';
        const size = (Math.random() * 2.8 + 1.2).toFixed(1);
        star.style.width = size + 'px';
        star.style.height = size + 'px';
        star.style.top = (Math.random() * 100) + '%';
        star.style.left = (Math.random() * 100) + '%';
        star.style.animationDuration = (Math.random() * 3 + 2).toFixed(1) + 's';
        star.style.animationDelay = (Math.random() * 4).toFixed(1) + 's';
        layer.appendChild(star);
      }
    })();

    // ==========================================
    // 1. AUDIO & SPEECH SYSTEM (Zero External Files)
    // ==========================================
    let sfxEnabled = true;
    let autoVoice = true;
    let audioCtx = null;

    function getAudioCtx() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (AudioContext) audioCtx = new AudioContext();
      }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    function playTone(freq, duration, type = 'sine', delay = 0, vol = 0.15) {
      if (!sfxEnabled) return;
      const ctx = getAudioCtx();
      if (!ctx) return;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
      gain.gain.setValueAtTime(vol, ctx.currentTime + delay);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + delay);
      osc.stop(ctx.currentTime + delay + duration);
    }

    function playSfx(kind) {
      if (kind === 'click') {
        playTone(620, 0.08, 'sine', 0, 0.1);
      } else if (kind === 'correct') {
        playTone(523.25, 0.12, 'triangle', 0, 0.18);
        playTone(659.25, 0.12, 'triangle', 0.09, 0.18);
        playTone(783.99, 0.22, 'triangle', 0.18, 0.2);
      } else if (kind === 'wrong') {
        playTone(300, 0.16, 'sine', 0, 0.14);
        playTone(230, 0.25, 'sine', 0.14, 0.14);
      } else if (kind === 'win') {
        [523, 659, 784, 1046].forEach((f, i) => playTone(f, 0.22, 'triangle', i * 0.11, 0.2));
      }
    }

    function speakText(text) {
      if (!('speechSynthesis' in window)) return;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = 'th-TH';
      utter.rate = 0.92;
      utter.pitch = 1.08;
      window.speechSynthesis.speak(utter);
    }

    function toggleSfx() {
      sfxEnabled = !sfxEnabled;
      const btn = document.getElementById('sfxBtn');
      btn.textContent = sfxEnabled ? '🔊 เสียง' : '🔇 ปิดเสียง';
      btn.classList.toggle('active', sfxEnabled);
    }

    function toggleAutoVoice() {
      autoVoice = !autoVoice;
      const btn = document.getElementById('autoVoiceBtn');
      btn.textContent = autoVoice ? '🗣️ อ่านโจทย์: เปิด' : '🗣️ อ่านโจทย์: ปิด';
      btn.classList.toggle('active', autoVoice);
      if (!autoVoice && 'speechSynthesis' in window) window.speechSynthesis.cancel();
    }

    // ==========================================
    // 2. CRISP CUSTOM SVG SHAPE & OBJECT LIBRARY
    // ==========================================
    const SVG = {
      cuboid: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <polygon points="18,45 78,45 78,102 18,102" fill="#38BDF8" stroke="#0369A1" stroke-width="3" stroke-linejoin="round"/>
          <polygon points="18,45 45,22 105,22 78,45" fill="#7DD3FC" stroke="#0369A1" stroke-width="3" stroke-linejoin="round"/>
          <polygon points="78,45 105,22 105,78 78,102" fill="#0284C7" stroke="#0369A1" stroke-width="3" stroke-linejoin="round"/>
        </svg>`,

      sphere: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <defs>
            <radialGradient id="sphGrad" cx="35%" cy="30%" r="65%">
              <stop offset="0%" stop-color="#FDE047"/>
              <stop offset="55%" stop-color="#F97316"/>
              <stop offset="100%" stop-color="#C2410C"/>
            </radialGradient>
          </defs>
          <circle cx="60" cy="60" r="44" fill="url(#sphGrad)" stroke="#9A3412" stroke-width="3"/>
          <ellipse cx="60" cy="60" rx="44" ry="14" fill="none" stroke="rgba(255,255,255,0.65)" stroke-width="2.5" stroke-dasharray="6,5"/>
          <ellipse cx="44" cy="40" rx="10" ry="6" transform="rotate(-30 44 40)" fill="rgba(255,255,255,0.65)"/>
        </svg>`,

      cylinder: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <defs>
            <linearGradient id="cylGrad" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#6EE7B7"/>
              <stop offset="40%" stop-color="#34D399"/>
              <stop offset="100%" stop-color="#059669"/>
            </linearGradient>
          </defs>
          <path d="M26,30 L26,90 A34,14 0 0,0 94,90 L94,30 Z" fill="url(#cylGrad)" stroke="#065F46" stroke-width="3" stroke-linejoin="round"/>
          <ellipse cx="60" cy="30" rx="34" ry="14" fill="#A7F3D0" stroke="#065F46" stroke-width="3"/>
        </svg>`,

      cone: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <defs>
            <linearGradient id="coneGrad" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#F9A8D4"/>
              <stop offset="45%" stop-color="#EC4899"/>
              <stop offset="100%" stop-color="#BE185D"/>
            </linearGradient>
          </defs>
          <path d="M60,14 L22,92 A38,14 0 0,0 98,92 Z" fill="url(#coneGrad)" stroke="#831843" stroke-width="3" stroke-linejoin="round"/>
          <ellipse cx="60" cy="92" rx="38" ry="13" fill="#BE185D" fill-opacity="0.25" stroke="#831843" stroke-width="2" stroke-dasharray="4,4"/>
        </svg>`,

      obj_gift: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <polygon points="20,48 76,48 76,102 20,102" fill="#F87171" stroke="#991B1B" stroke-width="3"/>
          <polygon points="20,48 44,26 100,26 76,48" fill="#FCA5A5" stroke="#991B1B" stroke-width="3"/>
          <polygon points="76,48 100,26 100,80 76,102" fill="#DC2626" stroke="#991B1B" stroke-width="3"/>
          <polygon points="43,48 53,48 53,102 43,102" fill="#FDE047"/>
          <polygon points="43,48 67,26 77,26 53,48" fill="#FEF08A"/>
          <path d="M58,29 C45,12 36,24 55,32 C74,24 65,12 58,29 Z" fill="#FACC15" stroke="#CA8A04" stroke-width="2"/>
        </svg>`,

      obj_milk: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <polygon points="30,36 74,36 74,104 30,104" fill="#FFFFFF" stroke="#1D4ED8" stroke-width="3"/>
          <polygon points="30,36 48,22 92,22 74,36" fill="#DBEAFE" stroke="#1D4ED8" stroke-width="3"/>
          <polygon points="74,36 92,22 92,88 74,104" fill="#93C5FD" stroke="#1D4ED8" stroke-width="3"/>
          <rect x="36" y="54" width="32" height="26" rx="4" fill="#60A5FA"/>
          <text x="52" y="72" text-anchor="middle" font-size="13" font-weight="bold" fill="white">นม</text>
        </svg>`,

      obj_ball: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <circle cx="60" cy="60" r="44" fill="#FFFFFF" stroke="#1E293B" stroke-width="3"/>
          <polygon points="60,40 76,52 70,71 50,71 44,52" fill="#1E293B"/>
          <path d="M60,40 L60,16 M76,52 L100,44 M70,71 L86,93 M50,71 L34,93 M44,52 L20,44" stroke="#1E293B" stroke-width="3"/>
          <polygon points="60,16 48,21 72,21" fill="#1E293B"/>
        </svg>`,

      obj_orange: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <defs>
            <radialGradient id="oraG" cx="35%" cy="30%" r="70%">
              <stop offset="0%" stop-color="#FDBA74"/>
              <stop offset="65%" stop-color="#F97316"/>
              <stop offset="100%" stop-color="#C2410C"/>
            </radialGradient>
          </defs>
          <circle cx="60" cy="65" r="40" fill="url(#oraG)" stroke="#9A3412" stroke-width="3"/>
          <path d="M60,25 C65,12 84,12 78,24 C73,30 64,28 60,25 Z" fill="#22C55E" stroke="#15803D" stroke-width="2.5"/>
          <circle cx="45" cy="48" r="3" fill="#FFF7ED" opacity="0.7"/>
        </svg>`,

      obj_can: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <path d="M32,28 L32,94 A28,11 0 0,0 88,94 L88,28 Z" fill="#EF4444" stroke="#7F1D1D" stroke-width="3"/>
          <ellipse cx="60" cy="28" rx="28" ry="11" fill="#E2E8F0" stroke="#475569" stroke-width="3"/>
          <ellipse cx="60" cy="28" rx="20" ry="6" fill="#94A3B8"/>
          <rect x="34" y="48" width="52" height="24" fill="#FDE047"/>
          <text x="60" y="65" text-anchor="middle" font-size="13" font-weight="bold" fill="#991B1B">น้ำผลไม้</text>
        </svg>`,

      obj_battery: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <path d="M36,30 L36,96 A24,10 0 0,0 84,96 L84,30 Z" fill="#F59E0B" stroke="#78350F" stroke-width="3"/>
          <path d="M36,30 L36,52 A24,10 0 0,0 84,52 L84,30 Z" fill="#1E293B" stroke="#0F172A" stroke-width="3"/>
          <ellipse cx="60" cy="30" rx="24" ry="10" fill="#94A3B8" stroke="#0F172A" stroke-width="3"/>
          <rect x="52" y="18" width="16" height="10" rx="3" fill="#CBD5E1" stroke="#334155" stroke-width="2.5"/>
        </svg>`,

      obj_icecream: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <polygon points="60,108 32,48 88,48" fill="#F59E0B" stroke="#92400E" stroke-width="3" stroke-linejoin="round"/>
          <line x1="42" y1="68" x2="78" y2="68" stroke="#B45309" stroke-width="2"/>
          <line x1="50" y1="86" x2="70" y2="86" stroke="#B45309" stroke-width="2"/>
          <circle cx="60" cy="38" r="24" fill="#F472B6" stroke="#9D174D" stroke-width="3"/>
          <circle cx="52" cy="30" r="5" fill="#FCE7F3" opacity="0.8"/>
        </svg>`,

      obj_partyhat: (size = 115) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <path d="M60,20 L22,96 A38,12 0 0,0 98,96 Z" fill="#A855F7" stroke="#581C87" stroke-width="3" stroke-linejoin="round"/>
          <circle cx="60" cy="18" r="9" fill="#FACC15" stroke="#A16207" stroke-width="2.5"/>
          <circle cx="52" cy="58" r="5" fill="#FDE047"/>
          <circle cx="68" cy="74" r="6" fill="#4ADE80"/>
          <circle cx="45" cy="82" r="5" fill="#38BDF8"/>
        </svg>`,

      triangle: (color = '#EF4444', size = 100, rotate = 0) => `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100" style="transform:rotate(${rotate}deg)">
          <polygon points="50,14 88,84 12,84" fill="${color}" stroke="#1E293B" stroke-width="3.5" stroke-linejoin="round"/>
        </svg>`,

      square: (color = '#3B82F6', size = 100, rotate = 0) => `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100" style="transform:rotate(${rotate}deg)">
          <rect x="16" y="16" width="68" height="68" fill="${color}" stroke="#1E293B" stroke-width="3.5" stroke-linejoin="round"/>
        </svg>`,

      rectangle: (color = '#10B981', size = 100, rotate = 0) => `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100" style="transform:rotate(${rotate}deg)">
          <rect x="10" y="26" width="80" height="48" fill="${color}" stroke="#1E293B" stroke-width="3.5" stroke-linejoin="round"/>
        </svg>`,

      circle: (color = '#F59E0B', size = 100) => `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100">
          <circle cx="50" cy="50" r="38" fill="${color}" stroke="#1E293B" stroke-width="3.5"/>
        </svg>`,

      oval: (color = '#EC4899', size = 100, vertical = false) => `
        <svg width="${size}" height="${size}" viewBox="0 0 100 100">
          <ellipse cx="50" cy="50" rx="${vertical ? 23 : 42}" ry="${vertical ? 42 : 23}" fill="${color}" stroke="#1E293B" stroke-width="3.5"/>
        </svg>`,

      obj_pizza: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <polygon points="60,16 102,98 18,98" fill="#FDE047" stroke="#B45309" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M18,98 L102,98 L98,86 L22,86 Z" fill="#F59E0B" stroke="#B45309" stroke-width="2.5"/>
          <circle cx="60" cy="55" r="7" fill="#EF4444"/>
          <circle cx="48" cy="74" r="6" fill="#EF4444"/>
          <circle cx="72" cy="74" r="6" fill="#EF4444"/>
        </svg>`,

      obj_envelope: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <rect x="14" y="30" width="92" height="60" rx="4" fill="#FEF3C7" stroke="#D97706" stroke-width="3.5"/>
          <polyline points="14,30 60,64 106,30" fill="none" stroke="#D97706" stroke-width="3.5"/>
        </svg>`,

      obj_clock: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <circle cx="60" cy="60" r="44" fill="#FFFFFF" stroke="#0284C7" stroke-width="6"/>
          <line x1="60" y1="60" x2="60" y2="30" stroke="#1E293B" stroke-width="4" stroke-linecap="round"/>
          <line x1="60" y1="60" x2="82" y2="60" stroke="#EF4444" stroke-width="4" stroke-linecap="round"/>
          <circle cx="60" cy="60" r="4" fill="#1E293B"/>
        </svg>`,

      obj_mirror_oval: (size = 110) => `
        <svg width="${size}" height="${size}" viewBox="0 0 120 120">
          <ellipse cx="60" cy="60" rx="28" ry="46" fill="#BAE6FD" stroke="#9333EA" stroke-width="6"/>
          <line x1="48" y1="35" x2="62" y2="24" stroke="white" stroke-width="4" stroke-linecap="round"/>
          <line x1="44" y1="48" x2="72" y2="28" stroke="white" stroke-width="3" stroke-linecap="round"/>
        </svg>`
    };

    function renderPatternToken(token, boxSize = 54) {
      const s = token.size === 'sm' ? Math.round(boxSize * 0.56) : boxSize;
      if (token.shape === 'triangle') return SVG.triangle(token.color, s);
      if (token.shape === 'square') return SVG.square(token.color, s);
      if (token.shape === 'circle') return SVG.circle(token.color, s);
      if (token.shape === 'oval') return SVG.oval(token.color, s);
      return '';
    }

    // ==========================================
    // 3. STUDY DATA
    // ==========================================
    const STUDY_DATA = {
      '3d': [
        { title: 'ทรงสี่เหลี่ยมมุมฉาก', desc: 'มี 6 หน้าเป็นสี่เหลี่ยม เช่น กล่องนม กล่องของขวัญ', svg: SVG.cuboid(95), speak: 'ทรงสี่เหลี่ยมมุมฉาก มีลักษณะเหมือนกล่อง เช่น กล่องนม กล่องของขวัญ' },
        { title: 'ทรงกลม', desc: 'ผิวโค้งกลมรอบด้าน เช่น ลูกบอล ส้ม ลูกแก้ว', svg: SVG.sphere(95), speak: 'ทรงกลม ผิวโค้งกลมรอบด้าน เช่น ลูกฟุตบอล ผลส้ม' },
        { title: 'ทรงกระบอก', desc: 'หัวท้ายเป็นวงกลมเท่ากัน เช่น กระป๋อง ถ่านไฟฉาย', svg: SVG.cylinder(95), speak: 'ทรงกระบอก หัวท้ายเป็นวงกลมเท่ากัน เช่น กระป๋องน้ำ ถ่านไฟฉาย' },
        { title: 'กรวย', desc: 'ฐานกลม ยอดแหลม เช่น หมวกปาร์ตี้ กรวยไอศกรีม', svg: SVG.cone(95), speak: 'กรวย มีฐานกลมและยอดแหลม เช่น หมวกปาร์ตี้ กรวยไอศกรีม' }
      ],
      '2d': [
        { title: 'รูปสามเหลี่ยม', desc: 'มี 3 ด้าน 3 มุม แบนราบ', svg: SVG.triangle('#EF4444', 90), speak: 'รูปสามเหลี่ยม มี 3 ด้าน และ 3 มุม' },
        { title: 'รูปสี่เหลี่ยม', desc: 'มี 4 ด้าน 4 มุม แบนราบ', svg: SVG.rectangle('#3B82F6', 90), speak: 'รูปสี่เหลี่ยม มี 4 ด้าน และ 4 มุม' },
        { title: 'วงกลม', desc: 'ขอบโค้ง ไม่มีด้าน ไม่มีมุม', svg: SVG.circle('#F59E0B', 90), speak: 'วงกลม ไม่มีด้าน และไม่มีมุม' },
        { title: 'วงรี', desc: 'โค้งยาวคล้ายไข่ ไม่มีด้าน ไม่มีมุม', svg: SVG.oval('#EC4899', 90), speak: 'วงรี มีลักษณะโค้งรีคล้ายไข่ ไม่มีด้าน และไม่มีมุม' }
      ],
      'pattern': [
        {
          title: 'แบบรูปซ้ำเรื่องรูปร่าง',
          desc: 'ชุดที่ซ้ำคือ สามเหลี่ยม สี่เหลี่ยม',
          svg: `<div style="display:flex;gap:4px;justify-content:center;">${SVG.triangle('#EF4444',34)}${SVG.square('#3B82F6',34)}${SVG.triangle('#EF4444',34)}${SVG.square('#3B82F6',34)}</div>`,
          speak: 'แบบรูปซ้ำเรื่องรูปร่าง จะเรียงสลับรูปเดิมซ้ำๆ เช่น สามเหลี่ยม สี่เหลี่ยม สามเหลี่ยม สี่เหลี่ยม'
        },
        {
          title: 'แบบรูปซ้ำเรื่องสี',
          desc: 'รูปร่างเหมือนกัน แต่สลับสีซ้ำกัน',
          svg: `<div style="display:flex;gap:4px;justify-content:center;">${SVG.circle('#EF4444',34)}${SVG.circle('#22C55E',34)}${SVG.circle('#EF4444',34)}${SVG.circle('#22C55E',34)}</div>`,
          speak: 'แบบรูปซ้ำเรื่องสี รูปร่างเหมือนกัน แต่เรียงสีซ้ำกัน เช่น แดง เขียว แดง เขียว'
        },
        {
          title: 'แบบรูปซ้ำเรื่องขนาด',
          desc: 'สลับ ใหญ่ เล็ก ใหญ่ เล็ก ซ้ำไปเรื่อยๆ',
          svg: `<div style="display:flex;gap:4px;align-items:center;justify-content:center;">${SVG.square('#A855F7',42)}${SVG.square('#A855F7',24)}${SVG.square('#A855F7',42)}${SVG.square('#A855F7',24)}</div>`,
          speak: 'แบบรูปซ้ำเรื่องขนาด เรียงสลับขนาดซ้ำกัน เช่น ใหญ่ เล็ก ใหญ่ เล็ก'
        }
      ]
    };

    // ==========================================
    // 4. QUESTION BANKS (สสวท. ป.1 บทที่ 9)
    // ==========================================
    const BANK_3D = [
      {
        topic: '3d',
        q: 'รูปนี้เรียกว่าทรงเรขาคณิตชนิดใด?',
        visual: SVG.cuboid(120),
        options: [
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'ทรงกลม' },
          { text: 'ทรงกระบอก' },
          { text: 'กรวย' }
        ],
        answer: 0,
        explain: 'รูปนี้เป็นกล่องมีมุมฉาก เรียกว่า "ทรงสี่เหลี่ยมมุมฉาก"'
      },
      {
        topic: '3d',
        q: 'รูปนี้เรียกว่าทรงเรขาคณิตชนิดใด?',
        visual: SVG.sphere(120),
        options: [
          { text: 'วงกลม' },
          { text: 'ทรงกลม' },
          { text: 'ทรงกระบอก' },
          { text: 'กรวย' }
        ],
        answer: 1,
        explain: 'มีลักษณะกลมมีมิติรอบด้าน เรียกว่า "ทรงกลม" (ส่วนวงกลมจะเป็นแผ่นแบน 2 มิติ)'
      },
      {
        topic: '3d',
        q: 'รูปนี้เรียกว่าทรงเรขาคณิตชนิดใด?',
        visual: SVG.cylinder(120),
        options: [
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'กรวย' },
          { text: 'ทรงกระบอก' },
          { text: 'ทรงกลม' }
        ],
        answer: 2,
        explain: 'รูปทรงยาวหัวท้ายเป็นวงกลมเท่ากัน เรียกว่า "ทรงกระบอก"'
      },
      {
        topic: '3d',
        q: 'รูปนี้เรียกว่าทรงเรขาคณิตชนิดใด?',
        visual: SVG.cone(120),
        options: [
          { text: 'ทรงกระบอก' },
          { text: 'รูปสามเหลี่ยม' },
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'กรวย' }
        ],
        answer: 3,
        explain: 'มีฐานวงกลมและมียอดแหลม เรียกว่า "กรวย"'
      },
      {
        topic: '3d',
        q: 'กล่องของขวัญมีลักษณะคล้ายรูปเรขาคณิตใด?',
        visual: SVG.obj_gift(120),
        options: [
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'ทรงกระบอก' },
          { text: 'ทรงกลม' },
          { text: 'กรวย' }
        ],
        answer: 0,
        explain: 'กล่องของขวัญมีหน้าเป็นสี่เหลี่ยมมุมฉาก คล้าย "ทรงสี่เหลี่ยมมุมฉาก"'
      },
      {
        topic: '3d',
        q: 'ลูกฟุตบอลมีลักษณะคล้ายรูปเรขาคณิตใด?',
        visual: SVG.obj_ball(120),
        options: [
          { text: 'กรวย' },
          { text: 'ทรงกลม' },
          { text: 'ทรงกระบอก' },
          { text: 'วงกลม' }
        ],
        answer: 1,
        explain: 'ลูกฟุตบอลกลมกลิ้งได้รอบด้าน คล้าย "ทรงกลม"'
      },
      {
        topic: '3d',
        q: 'กระป๋องน้ำผลไม้มีลักษณะคล้ายรูปเรขาคณิตใด?',
        visual: SVG.obj_can(120),
        options: [
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'กรวย' },
          { text: 'ทรงกระบอก' },
          { text: 'ทรงกลม' }
        ],
        answer: 2,
        explain: 'กระป๋องน้ำผลไม้มีลักษณะคล้าย "ทรงกระบอก"'
      },
      {
        topic: '3d',
        q: 'หมวกปาร์ตี้มีลักษณะคล้ายรูปเรขาคณิตใด?',
        visual: SVG.obj_partyhat(120),
        options: [
          { text: 'ทรงกลม' },
          { text: 'ทรงกระบอก' },
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' },
          { text: 'กรวย' }
        ],
        answer: 3,
        explain: 'หมวกปาร์ตี้ฐานกลมมียอดแหลม คล้าย "กรวย"'
      },
      {
        topic: '3d',
        q: 'สิ่งของในข้อใดมีลักษณะคล้าย "ทรงสี่เหลี่ยมมุมฉาก"?',
        visual: `<div style="font-size:1.1rem;font-weight:700;color:#0284C7;">สังเกตภาพสิ่งของรอบตัวด้านล่างเลย!</div>`,
        options: [
          { text: 'กล่องนม', svg: SVG.obj_milk(70) },
          { text: 'ผลส้ม', svg: SVG.obj_orange(70) },
          { text: 'ถ่านไฟฉาย', svg: SVG.obj_battery(70) },
          { text: 'โคนไอศกรีม', svg: SVG.obj_icecream(70) }
        ],
        answer: 0,
        explain: 'กล่องนมมีลักษณะเป็นกล่องคล้าย "ทรงสี่เหลี่ยมมุมฉาก"'
      },
      {
        topic: '3d',
        q: 'สิ่งของในข้อใดมีลักษณะคล้าย "กรวย"?',
        visual: `<div style="font-size:1.1rem;font-weight:700;color:#DB2777;">อันไหนมียอดแหลมเหมือนกรวยนะ?</div>`,
        options: [
          { text: 'กล่องของขวัญ', svg: SVG.obj_gift(70) },
          { text: 'โคนไอศกรีม', svg: SVG.obj_icecream(70) },
          { text: 'ลูกฟุตบอล', svg: SVG.obj_ball(70) },
          { text: 'กระป๋อง', svg: SVG.obj_can(70) }
        ],
        answer: 1,
        explain: 'ส่วนโคนของไอศกรีมมียอดแหลมและฐานกลม คล้าย "กรวย"'
      },
      {
        topic: '3d',
        q: 'ถ่านไฟฉายก้อนนี้มีลักษณะคล้ายข้อใด?',
        visual: SVG.obj_battery(120),
        options: [
          { text: 'กรวย' },
          { text: 'ทรงกลม' },
          { text: 'ทรงกระบอก' },
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' }
        ],
        answer: 2,
        explain: 'ถ่านไฟฉายทรงกลมยาว หัวท้ายเรียบ คล้าย "ทรงกระบอก"'
      },
      {
        topic: '3d',
        q: 'ข้อใดคือ "ทรงกลม"?',
        visual: `<div style="font-size:1.1rem;font-weight:700;color:#EA580C;">เลือกภาพสิ่งของที่มีลักษณะคล้ายทรงกลม</div>`,
        options: [
          { text: 'กระป๋องน้ำ', svg: SVG.obj_can(70) },
          { text: 'หมวกปาร์ตี้', svg: SVG.obj_partyhat(70) },
          { text: 'กล่องนม', svg: SVG.obj_milk(70) },
          { text: 'ผลส้ม', svg: SVG.obj_orange(70) }
        ],
        answer: 3,
        explain: 'ผลส้มมีความกลมรอบด้าน คล้าย "ทรงกลม"'
      }
    ];

    const BANK_2D = [
      {
        topic: '2d',
        q: 'รูปเรขาคณิตนี้คือรูปใด?',
        visual: SVG.triangle('#EF4444', 110, 15),
        options: [
          { text: 'รูปสามเหลี่ยม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงกลม' },
          { text: 'วงรี' }
        ],
        answer: 0,
        explain: 'มี 3 ด้าน และ 3 มุม คือ "รูปสามเหลี่ยม" (แม้หมุนเอียงก็ยังเป็นสามเหลี่ยมนะ!)'
      },
      {
        topic: '2d',
        q: 'รูปเรขาคณิตนี้คือรูปใด?',
        visual: SVG.rectangle('#3B82F6', 110),
        options: [
          { text: 'รูปสามเหลี่ยม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงรี' },
          { text: 'ทรงสี่เหลี่ยมมุมฉาก' }
        ],
        answer: 1,
        explain: 'เป็นรูปแบน 2 มิติ มี 4 ด้าน 4 มุม เรียกว่า "รูปสี่เหลี่ยม"'
      },
      {
        topic: '2d',
        q: 'รูปเรขาคณิตนี้คือรูปใด?',
        visual: SVG.oval('#EC4899', 110, false),
        options: [
          { text: 'วงกลม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงรี' },
          { text: 'ทรงกลม' }
        ],
        answer: 2,
        explain: 'ลักษณะโค้งยาวคล้ายไข่ ไม่มีด้านไม่มีมุม เรียกว่า "วงรี"'
      },
      {
        topic: '2d',
        q: 'รูปเรขาคณิตนี้คือรูปใด?',
        visual: SVG.circle('#F59E0B', 110),
        options: [
          { text: 'วงรี' },
          { text: 'รูปสามเหลี่ยม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงกลม' }
        ],
        answer: 3,
        explain: 'กลมแบน ขอบโค้งสม่ำเสมอ ไม่มีด้านไม่มีมุม คือ "วงกลม"'
      },
      {
        topic: '2d',
        q: 'รูปสามเหลี่ยม มีกี่ด้าน และกี่มุม?',
        visual: SVG.triangle('#22C55E', 105),
        options: [
          { text: '3 ด้าน 3 มุม' },
          { text: '4 ด้าน 4 มุม' },
          { text: '2 ด้าน 2 มุม' },
          { text: 'ไม่มีด้าน ไม่มีมุม' }
        ],
        answer: 0,
        explain: 'รูปสามเหลี่ยม มี 3 ด้าน และ 3 มุม จ้า!'
      },
      {
        topic: '2d',
        q: 'รูปสี่เหลี่ยม มีกี่ด้าน และกี่มุม?',
        visual: SVG.square('#8B5CF6', 105),
        options: [
          { text: '3 ด้าน 3 มุม' },
          { text: '4 ด้าน 4 มุม' },
          { text: '5 ด้าน 5 มุม' },
          { text: 'ไม่มีด้าน ไม่มีมุม' }
        ],
        answer: 1,
        explain: 'รูปสี่เหลี่ยม มี 4 ด้าน และ 4 มุม'
      },
      {
        topic: '2d',
        q: 'วงกลมและวงรี มีกี่ด้าน กี่มุม?',
        visual: `<div style="display:flex;gap:14px;">${SVG.circle('#F59E0B',85)}${SVG.oval('#EC4899',85)}</div>`,
        options: [
          { text: '1 ด้าน 1 มุม' },
          { text: '2 ด้าน 2 มุม' },
          { text: 'ไม่มีด้าน ไม่มีมุม' },
          { text: '4 ด้าน 4 มุม' }
        ],
        answer: 2,
        explain: 'ทั้งวงกลมและวงรี มีเส้นขอบโค้ง จึง "ไม่มีด้าน และไม่มีมุม"'
      },
      {
        topic: '2d',
        q: 'หน้าพิซซ่าชิ้นนี้ มีรูปร่างเป็นรูปใด?',
        visual: SVG.obj_pizza(115),
        options: [
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงกลม' },
          { text: 'วงรี' },
          { text: 'รูปสามเหลี่ยม' }
        ],
        answer: 3,
        explain: 'ชิ้นพิซซ่ามี 3 ด้าน 3 มุม เป็น "รูปสามเหลี่ยม"'
      },
      {
        topic: '2d',
        q: 'ซองจดหมายนี้ มีรูปร่างเป็นรูปใด?',
        visual: SVG.obj_envelope(115),
        options: [
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'รูปสามเหลี่ยม' },
          { text: 'วงรี' },
          { text: 'วงกลม' }
        ],
        answer: 0,
        explain: 'ขอบของซองจดหมายมี 4 ด้าน 4 มุม เป็น "รูปสี่เหลี่ยม"'
      },
      {
        topic: '2d',
        q: 'หน้าปัดนาฬิกาเรือนนี้ เป็นรูปเรขาคณิตใด?',
        visual: SVG.obj_clock(115),
        options: [
          { text: 'วงรี' },
          { text: 'วงกลม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'รูปสามเหลี่ยม' }
        ],
        answer: 1,
        explain: 'หน้าปัดนาฬิกามีขอบโค้งกลมเท่ากันทุกด้าน เป็น "วงกลม"'
      },
      {
        topic: '2d',
        q: 'กระจกบานนี้ มีรูปร่างเป็นรูปใด?',
        visual: SVG.obj_mirror_oval(115),
        options: [
          { text: 'วงกลม' },
          { text: 'รูปสี่เหลี่ยม' },
          { text: 'วงรี' },
          { text: 'รูปสามเหลี่ยม' }
        ],
        answer: 2,
        explain: 'กระจกมีลักษณะโค้งเรียวยาว เป็น "วงรี"'
      },
      {
        topic: '2d',
        q: 'ข้อใดคือ "รูปสามเหลี่ยม"?',
        visual: `<div style="font-size:1.1rem;font-weight:700;color:#059669;">เลือกรูปที่มี 3 ด้าน 3 มุม</div>`,
        options: [
          { text: 'วงกลม', svg: SVG.circle('#F59E0B', 65) },
          { text: 'สี่เหลี่ยม', svg: SVG.square('#3B82F6', 65) },
          { text: 'วงรี', svg: SVG.oval('#EC4899', 65) },
          { text: 'สามเหลี่ยม', svg: SVG.triangle('#EF4444', 65, 180) }
        ],
        answer: 3,
        explain: 'รูปสีแดงที่มี 3 ด้าน 3 มุม แม้หัวทิ่มลงก็เป็น "รูปสามเหลี่ยม"'
      }
    ];

    function makePatternQuestion(qText, seq, missingIdx, opts, ansIdx, explainText) {
      const visualHtml = seq.map((tok, idx) => {
        if (idx === missingIdx) return `<div class="pattern-slot missing">?</div>`;
        return `<div class="pattern-slot">${renderPatternToken(tok, 48)}</div>`;
      }).join('');
      const optionObjs = opts.map(tok => ({
        text: '',
        svg: renderPatternToken(tok, 54)
      }));
      return {
        topic: 'pattern',
        q: qText,
        visual: visualHtml,
        options: optionObjs,
        answer: ansIdx,
        explain: explainText
      };
    }

    const BANK_PATTERN = [
      makePatternQuestion(
        'รูปที่หายไปตรงเครื่องหมาย ? คือรูปใด',
        [
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' }
        ],
        5,
        [
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'square', color: '#22C55E' },
          { shape: 'oval', color: '#EC4899' }
        ],
        1,
        'ชุดที่ซ้ำคือ สามเหลี่ยมแดง - วงกลมน้ำเงิน ดังนั้นต่อจากสามเหลี่ยมแดงต้องเป็น วงกลมน้ำเงิน!'
      ),
      makePatternQuestion(
        'รูปที่หายไปตรงเครื่องหมาย ? คือรูปใด',
        [
          { shape: 'square', color: '#22C55E' },
          { shape: 'square', color: '#F59E0B' },
          { shape: 'square', color: '#22C55E' },
          { shape: 'square', color: '#F59E0B' },
          { shape: 'square', color: '#22C55E' },
          { shape: 'square', color: '#F59E0B' }
        ],
        3,
        [
          { shape: 'square', color: '#F59E0B' },
          { shape: 'square', color: '#22C55E' },
          { shape: 'circle', color: '#F59E0B' },
          { shape: 'triangle', color: '#22C55E' }
        ],
        0,
        'เป็นแบบรูปซ้ำเกี่ยวกับสี: เขียว - เหลือง - เขียว - เหลือง รูปที่หายไปคือ สี่เหลี่ยมสีเหลือง!'
      ),
      makePatternQuestion(
        'รูปที่หายไปตรงเครื่องหมาย ? คือรูปใด (สังเกตขนาดนะ)',
        [
          { shape: 'circle', color: '#A855F7', size: 'lg' },
          { shape: 'circle', color: '#A855F7', size: 'sm' },
          { shape: 'circle', color: '#A855F7', size: 'lg' },
          { shape: 'circle', color: '#A855F7', size: 'sm' },
          { shape: 'circle', color: '#A855F7', size: 'lg' },
          { shape: 'circle', color: '#A855F7', size: 'sm' }
        ],
        4,
        [
          { shape: 'circle', color: '#A855F7', size: 'sm' },
          { shape: 'square', color: '#A855F7', size: 'lg' },
          { shape: 'circle', color: '#A855F7', size: 'lg' },
          { shape: 'triangle', color: '#A855F7', size: 'sm' }
        ],
        2,
        'เป็นแบบรูปซ้ำเรื่องขนาด: วงกลมใหญ่ - วงกลมเล็ก สลับกัน รูปที่หายไปคือ วงกลมใหญ่!'
      ),
      makePatternQuestion(
        'รูปถัดไปในแบบรูปซ้ำนี้คือรูปใด?',
        [
          { shape: 'circle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'circle', color: '#FACC15' },
          { shape: 'circle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'circle', color: '#FACC15' }
        ],
        5,
        [
          { shape: 'circle', color: '#EF4444' },
          { shape: 'circle', color: '#3B82F6' },
          { shape: 'circle', color: '#22C55E' },
          { shape: 'circle', color: '#FACC15' }
        ],
        3,
        'ชุดที่ซ้ำมี 3 สีคือ แดง - น้ำเงิน - เหลือง ต่อจากสีน้ำเงินต้องเป็น สีเหลือง!'
      ),
      makePatternQuestion(
        'รูปที่หายไปตรงเครื่องหมาย ? คือรูปใด',
        [
          { shape: 'triangle', color: '#10B981' },
          { shape: 'oval', color: '#EC4899' },
          { shape: 'square', color: '#3B82F6' },
          { shape: 'triangle', color: '#10B981' },
          { shape: 'oval', color: '#EC4899' },
          { shape: 'square', color: '#3B82F6' }
        ],
        4,
        [
          { shape: 'oval', color: '#EC4899' },
          { shape: 'triangle', color: '#10B981' },
          { shape: 'square', color: '#3B82F6' },
          { shape: 'circle', color: '#EC4899' }
        ],
        0,
        'ชุดที่ซ้ำคือ สามเหลี่ยม - วงรี - สี่เหลี่ยม ดังนั้นรูปตรงกลางระหว่างสามเหลี่ยมกับสี่เหลี่ยมคือ วงรีสีชมพู!'
      ),
      makePatternQuestion(
        'รูปที่หายไปตรงเครื่องหมาย ? คือรูปใด (สังเกตขนาดนะ)',
        [
          { shape: 'square', color: '#EF4444', size: 'sm' },
          { shape: 'square', color: '#EF4444', size: 'lg' },
          { shape: 'square', color: '#EF4444', size: 'sm' },
          { shape: 'square', color: '#EF4444', size: 'lg' },
          { shape: 'square', color: '#EF4444', size: 'sm' },
          { shape: 'square', color: '#EF4444', size: 'lg' }
        ],
        5,
        [
          { shape: 'square', color: '#EF4444', size: 'sm' },
          { shape: 'square', color: '#EF4444', size: 'lg' },
          { shape: 'circle', color: '#EF4444', size: 'lg' },
          { shape: 'triangle', color: '#EF4444', size: 'sm' }
        ],
        1,
        'สลับขนาด เล็ก - ใหญ่ - เล็ก - ใหญ่ รูปสุดท้ายต้องเป็น สี่เหลี่ยมใหญ่!'
      ),
      makePatternQuestion(
        'รูปแรกที่หายไปตรงเครื่องหมาย ? คือรูปใด',
        [
          { shape: 'oval', color: '#3B82F6' },
          { shape: 'triangle', color: '#F59E0B' },
          { shape: 'oval', color: '#3B82F6' },
          { shape: 'triangle', color: '#F59E0B' },
          { shape: 'oval', color: '#3B82F6' },
          { shape: 'triangle', color: '#F59E0B' }
        ],
        0,
        [
          { shape: 'triangle', color: '#F59E0B' },
          { shape: 'square', color: '#3B82F6' },
          { shape: 'oval', color: '#3B82F6' },
          { shape: 'circle', color: '#F59E0B' }
        ],
        2,
        'ชุดที่ซ้ำคือ วงรีสีน้ำเงิน - สามเหลี่ยมสีส้ม ดังนั้นรูปแรกต้องเป็น วงรีสีน้ำเงิน!'
      ),
      {
        topic: 'pattern',
        q: 'แบบรูปนี้ เกี่ยวข้องกับเรื่องใดเป็นหลัก?',
        visual: [
          { shape: 'triangle', color: '#3B82F6' },
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'triangle', color: '#3B82F6' },
          { shape: 'triangle', color: '#EF4444' },
          { shape: 'triangle', color: '#3B82F6' }
        ].map(t => `<div class="pattern-slot">${renderPatternToken(t, 48)}</div>`).join(''),
        options: [
          { text: 'ขนาด (ใหญ่ - เล็ก)' },
          { text: 'สี (น้ำเงิน - แดง)' },
          { text: 'รูปร่าง (วงกลม - สี่เหลี่ยม)' },
          { text: 'จำนวนมุม' }
        ],
        answer: 1,
        explain: 'ทุกรูปเป็นสามเหลี่ยมขนาดเท่ากัน ต่างกันที่สีน้ำเงินกับสีแดง จึงเป็นแบบรูปซ้ำเกี่ยวกับ "สี"'
      },
      {
        topic: 'pattern',
        q: 'แบบรูปนี้ เกี่ยวข้องกับเรื่องใดเป็นหลัก?',
        visual: [
          { shape: 'square', color: '#10B981', size: 'lg' },
          { shape: 'square', color: '#10B981', size: 'sm' },
          { shape: 'square', color: '#10B981', size: 'lg' },
          { shape: 'square', color: '#10B981', size: 'sm' },
          { shape: 'square', color: '#10B981', size: 'lg' }
        ].map(t => `<div class="pattern-slot">${renderPatternToken(t, 48)}</div>`).join(''),
        options: [
          { text: 'ขนาด (ใหญ่ - เล็ก)' },
          { text: 'สี' },
          { text: 'รูปร่าง' },
          { text: 'ชื่อรูปทรง 3 มิติ' }
        ],
        answer: 0,
        explain: 'ทุกรูปเป็นสี่เหลี่ยมสีเขียวเหมือนกัน ต่างกันที่ขนาดใหญ่และเล็ก จึงเป็นแบบรูปซ้ำเกี่ยวกับ "ขนาด"'
      }
    ];

    // ==========================================
    // 5. GAME ENGINE & NAVIGATION
    // ==========================================
    let currentMode = '3d';
    let currentQuestions = [];
    let qIndex = 0;
    let score = 0;
    let answered = false;
    let topicStats = { '3d': { c: 0, t: 0 }, '2d': { c: 0, t: 0 }, 'pattern': { c: 0, t: 0 } };

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function showScreen(id) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      document.getElementById('homeNavBtn').style.display = id === 'homeScreen' ? 'none' : 'inline-flex';
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
    }

    function goHome() {
      playSfx('click');
      loadSavedStars();
      showScreen('homeScreen');
    }

    function openStudy() {
      playSfx('click');
      showScreen('studyScreen');
      const firstTab = document.querySelector('.tab-btn');
      renderStudyTab('3d', firstTab);
    }

    function renderStudyTab(tabKey, btnEl) {
      playSfx('click');
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      if (btnEl) btnEl.classList.add('active');
      const container = document.getElementById('studyContent');
      container.innerHTML = STUDY_DATA[tabKey].map((item, idx) => `
        <div class="study-item" onclick="speakStudy('${tabKey}', ${idx})">
          <div>${item.svg}</div>
          <h4>${item.title}</h4>
          <p>${item.desc}</p>
          <span class="speak-hint">🔊 กดฟังเสียง</span>
        </div>
      `).join('');
    }

    function speakStudy(tabKey, idx) {
      playSfx('click');
      speakText(STUDY_DATA[tabKey][idx].speak);
    }

    function startQuiz(mode) {
      playSfx('click');
      currentMode = mode;
      qIndex = 0;
      score = 0;
      topicStats = { '3d': { c: 0, t: 0 }, '2d': { c: 0, t: 0 }, 'pattern': { c: 0, t: 0 } };

      if (mode === '3d') {
        currentQuestions = shuffle(BANK_3D).slice(0, 8);
      } else if (mode === '2d') {
        currentQuestions = shuffle(BANK_2D).slice(0, 8);
      } else if (mode === 'pattern') {
        currentQuestions = shuffle(BANK_PATTERN).slice(0, 8);
      } else {
        currentQuestions = shuffle([
          ...shuffle(BANK_3D).slice(0, 4),
          ...shuffle(BANK_2D).slice(0, 4),
          ...shuffle(BANK_PATTERN).slice(0, 4)
        ]);
      }

      showScreen('quizScreen');
      renderQuestion();
    }

    function renderQuestion() {
      answered = false;
      const total = currentQuestions.length;
      const item = currentQuestions[qIndex];

      document.getElementById('qCounter').textContent = `ข้อ ${qIndex + 1} / ${total}`;
      document.getElementById('scoreCounter').textContent = `⭐ ${score}`;
      document.getElementById('progressBar').style.width = `${(qIndex / total) * 100}%`;
      document.getElementById('questionText').textContent = item.q;
      document.getElementById('visualStage').innerHTML = item.visual;
      document.getElementById('feedbackBox').className = 'feedback-box';

      const grid = document.getElementById('optionsGrid');
      const hasSvgOpt = item.options.some(o => o.svg);
      grid.className = hasSvgOpt ? 'options-grid' : 'options-grid text-only';

      grid.innerHTML = item.options.map((opt, idx) => `
        <button class="option-btn" onclick="selectAnswer(${idx}, this)">
          ${opt.svg ? `<div>${opt.svg}</div>` : ''}
          ${opt.text ? `<span>${opt.text}</span>` : ''}
        </button>
      `).join('');

      document.getElementById('nextBtn').textContent = (qIndex === total - 1) ? 'ดูผลคะแนน 🎉' : 'ข้อต่อไป ➜';

      if (autoVoice) {
        setTimeout(() => speakCurrentQuestion(), 200);
      }
    }

    function speakCurrentQuestion() {
      const item = currentQuestions[qIndex];
      if (!item) return;
      let textToRead = item.q.replace('?', ' อะไรเอ่ย');
      speakText(textToRead);
    }

    function selectAnswer(chosenIdx, btnEl) {
      if (answered) return;
      answered = true;

      const item = currentQuestions[qIndex];
      const isCorrect = (chosenIdx === item.answer);
      const allBtns = document.querySelectorAll('.option-btn');
      allBtns.forEach(b => b.disabled = true);

      topicStats[item.topic].t += 1;
      if (isCorrect) {
        score += 1;
        topicStats[item.topic].c += 1;
        btnEl.classList.add('correct');
        playSfx('correct');
        document.getElementById('scoreCounter').textContent = `⭐ ${score}`;
        showFeedback(true, item.explain);
      } else {
        btnEl.classList.add('wrong');
        allBtns[item.answer].classList.add('correct');
        playSfx('wrong');
        showFeedback(false, item.explain);
      }
    }

    const PRAISE = ['เก่งมากเลย!', 'สุดยอดไปเลย!', 'ถูกต้องนะจ๊ะ!', 'เป๊ะมาก คนเก่ง!'];
    function showFeedback(isCorrect, explain) {
      const box = document.getElementById('feedbackBox');
      const title = document.getElementById('feedbackTitle');
      const desc = document.getElementById('feedbackDesc');

      if (isCorrect) {
        box.className = 'feedback-box show is-correct';
        title.textContent = '🎉 ' + PRAISE[Math.floor(Math.random() * PRAISE.length)];
      } else {
        box.className = 'feedback-box show is-wrong';
        title.textContent = '💡 เกือบถูกแล้ว ดูเฉลยกันนะ!';
      }
      desc.textContent = explain;

      if (autoVoice) {
        speakText((isCorrect ? 'เก่งมากเลย ' : 'ดูเฉลยกันนะ ') + explain);
      }
    }

    function nextQuestion() {
      playSfx('click');
      qIndex += 1;
      if (qIndex < currentQuestions.length) {
        renderQuestion();
      } else {
        showResults();
      }
    }

    function showResults() {
      showScreen('resultScreen');
      playSfx('win');
      launchConfetti();

      const total = currentQuestions.length;
      const ratio = score / total;
      const starsCount = ratio >= 0.85 ? 3 : ratio >= 0.6 ? 2 : 1;
      const starStr = '⭐'.repeat(starsCount) + '☆'.repeat(3 - starsCount);

      const inputName = document.getElementById('studentName').value.trim();
      const studentName = inputName || 'นักบินอวกาศคนเก่ง ป.1';

      const modeNames = {
        '3d': 'ดาวเคราะห์ 1: นักสืบ 3 มิติ',
        '2d': 'ดาวเคราะห์ 2: ปรมาจารย์ 2 มิติ',
        'pattern': 'ดาวเคราะห์ 3: ถอดรหัสแบบรูปซ้ำ',
        'exam': 'ภารกิจสุดท้าย: สอบจำลองเก็บคะแนน (บทที่ 9)'
      };

      document.getElementById('certStudentName').textContent = studentName;
      document.getElementById('certModeLabel').textContent = modeNames[currentMode];
      document.getElementById('certScore').textContent = `${score} / ${total} คะแนน`;
      document.getElementById('certStars').textContent = starStr;

      let comment = '';
      if (ratio === 1) comment = 'คะแนนเต็มเลย! พร้อมสอบเก็บคะแนน 100% แน่นอน! 🏆';
      else if (ratio >= 0.8) comment = 'เก่งมากจ้า เข้าใจเรื่องเรขาคณิตดีเยี่ยมเลย!';
      else if (ratio >= 0.5) comment = 'ทำได้ดีแล้ว! ลองทบทวนเพิ่มอีกนิดได้เต็มแน่ๆ';
      else comment = 'สู้ๆ นะคนเก่ง กดกลับไปทบทวนในสถานีคลังความรู้แล้วลองใหม่อีกรอบ!';
      document.getElementById('certComment').textContent = comment;

      const labels = { '3d': '🧊 รูป 3 มิติ', '2d': '🔺 รูป 2 มิติ', 'pattern': '🎨 แบบรูปซ้ำ' };
      const breakdownHtml = Object.keys(topicStats)
        .filter(k => topicStats[k].t > 0)
        .map(k => {
          const s = topicStats[k];
          const ok = s.c === s.t ? '#16A34A' : '#D97706';
          return `<div class="topic-pill">${labels[k]}<br><span style="color:${ok};font-size:1.1rem;">${s.c}/${s.t}</span></div>`;
        }).join('');
      document.getElementById('topicBreakdown').innerHTML = breakdownHtml;

      saveStars(currentMode, starsCount);
      if (autoVoice) {
        speakText(`ยินดีด้วยจ้า ${studentName} ได้ ${score} เต็ม ${total} คะแนน`);
      }
    }

    function replayCurrent() {
      startQuiz(currentMode);
    }

    function saveStars(mode, stars) {
      try {
        const key = 'p1_geo_stars_' + mode;
        const prev = Number(localStorage.getItem(key) || 0);
        if (stars > prev) localStorage.setItem(key, stars);
        const name = document.getElementById('studentName').value.trim();
        if (name) localStorage.setItem('p1_geo_name', name);
      } catch (e) {}
    }

    function loadSavedStars() {
      try {
        const savedName = localStorage.getItem('p1_geo_name');
        if (savedName && !document.getElementById('studentName').value) {
          document.getElementById('studentName').value = savedName;
        }
        ['3d', '2d', 'pattern'].forEach(m => {
          const s = Number(localStorage.getItem('p1_geo_stars_' + m) || 0);
          document.getElementById('star-' + m).textContent = '⭐'.repeat(s) + '☆'.repeat(3 - s);
        });
        const examS = Number(localStorage.getItem('p1_geo_stars_exam') || 0);
        if (examS > 0) {
          document.getElementById('star-exam').textContent = '⭐'.repeat(examS);
        }
      } catch (e) {}
    }

    function launchConfetti() {
      const colors = ['#EF4444', '#F59E0B', '#22C55E', '#38BDF8', '#A855F7', '#EC4899'];
      for (let i = 0; i < 36; i++) {
        const el = document.createElement('div');
        el.className = 'confetti-piece';
        el.style.left = Math.random() * 100 + 'vw';
        el.style.background = colors[Math.floor(Math.random() * colors.length)];
        el.style.animationDuration = (1.6 + Math.random() * 1.6) + 's';
        el.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 3500);
      }
    }

    loadSavedStars();
  </script>
</body>
</html>
