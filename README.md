<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ORSO — Qidiruv, Akkaunt, Xarita va Ob-havo Platformasi</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style id="orso-base-style">
    :root {
      --green: #98FF66;
      --green-glow: rgba(152, 255, 102, 0.45);
      --bg-top: #000000;
      --bg-mid1: #262626;
      --bg-mid2: #cfcfcf;
      --bg-bottom: #ffffff;
      --logo-size: 2rem;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #0f172a;
      background: linear-gradient(180deg, var(--bg-top) 0%, var(--bg-mid1) 38%, var(--bg-mid2) 72%, var(--bg-bottom) 100%);
      overflow-x: hidden;
    }

    #sms-toast-banner {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%) translateY(-140%);
      width: min(440px, 92vw);
      background: #0f172a;
      color: #f8fafc;
      border: 1.5px solid var(--green);
      border-radius: 16px;
      padding: 12px 14px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.65);
      z-index: 10000;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    #sms-toast-banner.show { transform: translateX(-50%) translateY(0); }
    .sms-toast-title { font-size: 0.78rem; font-weight: 800; color: var(--green); }
    .sms-toast-body { font-size: 0.9rem; margin-top: 2px; }
    .sms-toast-code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-weight: 900;
      color: #0f172a;
      background: var(--green);
      padding: 2px 7px;
      border-radius: 6px;
      letter-spacing: 1.5px;
    }

    #splash-screen {
      position: fixed;
      inset: 0;
      background: #000000;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      padding: 24px;
      text-align: center;
      transition: opacity 0.65s ease, visibility 0.65s ease;
    }

    #splash-screen.hidden { opacity: 0; visibility: hidden; pointer-events: none; }

    .welcome-text {
      color: var(--green);
      font-size: clamp(1.6rem, 6vw, 3.4rem);
      font-weight: 900;
      letter-spacing: 2px;
      animation: pulseWelcome 1.8s ease-in-out infinite alternate;
    }

    .splash-sub { margin-top: 12px; color: rgba(255, 255, 255, 0.65); font-size: 0.9rem; }

    @keyframes pulseWelcome {
      from { transform: scale(0.97); }
      to { transform: scale(1.03); }
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 20px;
      position: relative;
      z-index: 20;
      gap: 10px;
      flex-wrap: wrap;
    }

    .brand-logo {
      font-size: var(--logo-size);
      font-weight: 900;
      color: var(--green);
      letter-spacing: 2px;
      user-select: none;
    }

    .top-controls { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
    select, button, input, textarea { font-family: inherit; }
    button { cursor: pointer; }

    .region-select {
      background: rgba(15, 23, 42, 0.85);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 10px;
      padding: 7px 10px;
      font-size: 0.85rem;
    }

    .replay-btn {
      background: rgba(152, 255, 102, 0.16);
      color: var(--green);
      border: 1px solid rgba(152, 255, 102, 0.45);
      border-radius: 10px;
      padding: 7px 11px;
      font-size: 0.82rem;
      font-weight: 700;
    }

    .menu-toggle-btn {
      display: none;
      align-items: center;
      gap: 6px;
      background: #0f172a;
      color: var(--green);
      border: 1.5px solid var(--green);
      border-radius: 11px;
      padding: 7px 12px;
      font-size: 0.84rem;
      font-weight: 800;
    }

    .menu-toggle-btn.visible { display: inline-flex; }

    .auth-entry-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #16a34a;
      color: #ffffff;
      border: 1px solid var(--green);
      border-radius: 11px;
      padding: 7px 13px;
      font-size: 0.84rem;
      font-weight: 800;
    }

    .mini-avatar {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      object-fit: cover;
      border: 1.5px solid #ffffff;
      display: none;
    }

    .mini-avatar.visible { display: inline-block; }

    #user-menu-drawer {
      display: none;
      width: min(520px, 92vw);
      margin: 0 auto 14px;
      background: rgba(15, 23, 42, 0.95);
      color: #f8fafc;
      border: 1.5px solid var(--green);
      border-radius: 16px;
      padding: 12px 14px;
    }

    #user-menu-drawer.open { display: block; }

    .paper-plane-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #16a34a;
      color: #ffffff;
      border: 1px solid var(--green);
      border-radius: 12px;
      padding: 9px 14px;
      font-size: 0.88rem;
      font-weight: 800;
    }

    #message-composer-box {
      display: none;
      width: min(680px, 94vw);
      margin: 0 auto 18px;
      background: rgba(15, 23, 42, 0.95);
      color: #f8fafc;
      border: 1.5px solid rgba(152, 255, 102, 0.45);
      border-radius: 18px;
      padding: 16px;
    }

    #message-composer-box.open { display: block; }

    .msg-textarea {
      width: 100%;
      min-height: 70px;
      border-radius: 12px;
      border: 1px solid #334155;
      background: #0f172a;
      color: #ffffff;
      padding: 10px 12px;
      font-size: 0.94rem;
      margin-bottom: 10px;
      outline: none;
      resize: vertical;
    }

    .media-pickers-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 8px;
      margin-bottom: 12px;
    }

    .media-pick-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 9px 10px;
      font-size: 0.8rem;
      color: #e2e8f0;
    }

    .media-pick-card label {
      display: block;
      font-weight: 700;
      color: var(--green);
      margin-bottom: 5px;
    }

    .sent-messages-list {
      margin-top: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .sent-msg-card {
      background: rgba(255, 255, 255, 0.96);
      color: #0f172a;
      border-radius: 14px;
      padding: 12px;
    }

    .globe-stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-top: 12px;
      position: relative;
      z-index: 15;
    }

    .globe-wrap {
      width: 122px;
      height: 122px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transform: translateY(-240px) scale(0.7);
      opacity: 0;
      transition: transform 1.1s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.8s ease;
    }

    .globe-wrap.drop-in { transform: translateY(0) scale(1); opacity: 1; }
    .globe-svg { width: 100%; height: 100%; animation: spinGlobe 16s linear infinite; }

    @keyframes spinGlobe {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .globe-orso-word {
      margin-top: 8px;
      font-size: clamp(1.8rem, 6.5vw, 2.7rem);
      font-weight: 900;
      letter-spacing: 4px;
      color: var(--green);
      user-select: none;
    }

    .globe-hint {
      margin-top: 6px;
      font-size: 0.84rem;
      font-weight: 600;
      color: #ffffff;
      background: rgba(0, 0, 0, 0.6);
      padding: 6px 14px;
      border-radius: 999px;
    }

    .search-panel {
      width: min(820px, 92vw);
      margin: 16px auto 48px;
      background: rgba(255, 255, 255, 0.98);
      border: 1px solid rgba(0, 0, 0, 0.12);
      border-radius: 18px;
      padding: 14px;
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.22);
      display: none;
      position: relative;
      z-index: 20;
    }

    .search-panel.active { display: block; }

    .search-row { display: flex; gap: 8px; }

    .search-input {
      flex: 1;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1.5px solid #cbd5e1;
      font-size: 1rem;
      outline: none;
      color: #0f172a;
      background: #ffffff;
    }

    .search-input:focus { border-color: #16a34a; }

    .search-btn {
      background: #16a34a;
      color: #ffffff;
      border: none;
      border-radius: 12px;
      padding: 0 18px;
      font-weight: 700;
      font-size: 0.95rem;
    }

    /* GOOGLE USLUBIDAGI BIRLASHGAN QIDIRUV NATIJASI: MA'LUMOT + VIDEO BIRGA */
    #google-style-result {
      display: none;
      margin-top: 14px;
      background: #0f172a;
      color: #f8fafc;
      border-radius: 16px;
      padding: 16px;
      border: 1px solid rgba(152, 255, 102, 0.45);
    }

    #google-style-result.open { display: block; }

    .gs-top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
    }

    .gs-info-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 12px;
    }

    .gs-video-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 12px;
    }

    .player-stage-box {
      margin-top: 8px;
      border-radius: 12px;
      overflow: hidden;
      background: #020617;
      border: 1px solid #334155;
    }

    #hub-live-canvas { width: 100%; height: 220px; display: block; }
    #hub-file-video { width: 100%; max-height: 260px; display: none; background: #000000; }

    .player-controls-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      padding: 10px;
      background: #0f172a;
      border-top: 1px solid #334155;
    }

    .hub-mini-btn {
      background: #0f172a;
      color: #f8fafc;
      border: 1px solid #475569;
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .hub-mini-btn.green {
      background: #16a34a;
      color: #ffffff;
      border-color: var(--green);
    }

    .related-video-item {
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 10px;
      padding: 10px;
      margin-top: 10px;
    }

    .comment-line {
      background: rgba(30, 41, 59, 0.85);
      border-radius: 8px;
      padding: 6px 9px;
      margin-top: 5px;
      font-size: 0.8rem;
    }

    .map-weather-section {
      width: min(840px, 94vw);
      margin: 14px auto 48px;
      background: rgba(15, 23, 42, 0.92);
      color: #f8fafc;
      border: 1px solid rgba(152, 255, 102, 0.38);
      border-radius: 18px;
      padding: 14px;
      position: relative;
      z-index: 20;
    }

    .map-weather-section.hidden-during-search { display: none !important; }

    .map-top-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 10px;
    }

    .map-title { font-size: 0.98rem; font-weight: 800; color: var(--green); }

    .weather-summary-chip {
      background: rgba(2, 6, 23, 0.85);
      border: 1px solid #334155;
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 0.82rem;
      color: #e2e8f0;
      font-weight: 700;
    }

    .weather-conditions-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 8px;
      margin-bottom: 10px;
    }

    .weather-cond-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 8px 10px;
      font-size: 0.8rem;
    }

    .weather-cond-label { color: #94a3b8; font-size: 0.72rem; font-weight: 700; }
    .weather-cond-val { color: var(--green); font-weight: 800; margin-top: 2px; font-size: 0.86rem; }

    .region-pills { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 10px; }

    .region-pill-btn {
      background: #1e293b;
      color: #e2e8f0;
      border: 1px solid #334155;
      border-radius: 999px;
      padding: 5px 10px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .region-pill-btn.active {
      background: #16a34a;
      color: #ffffff;
      border-color: var(--green);
    }

    #orso-real-map {
      width: 100%;
      height: 290px;
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid #334155;
      background: #0b1120;
    }

    .weather-pin {
      background: #0f172a;
      color: var(--green);
      border: 1.5px solid var(--green);
      border-radius: 10px;
      padding: 2px 7px;
      font-size: 11px;
      font-weight: 800;
      white-space: nowrap;
      display: inline-block;
      transform: translate(-50%, -50%);
    }

    #sea-overlay {
      position: fixed;
      inset: 0;
      z-index: 500;
      background: linear-gradient(180deg, rgba(2, 6, 23, 0.85) 0%, rgba(3, 105, 161, 0.9) 55%, rgba(8, 47, 73, 0.97) 100%);
      display: none;
      flex-direction: column;
      justify-content: flex-end;
      overflow: hidden;
    }

    #sea-overlay.active { display: flex; }

    .sea-header {
      position: absolute;
      top: 18px;
      left: 18px;
      right: 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: #ffffff;
      z-index: 10;
    }

    .close-sea-btn {
      background: rgba(255, 255, 255, 0.18);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      border-radius: 10px;
      padding: 7px 12px;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .drop-word {
      position: absolute;
      top: 18%;
      left: 50%;
      transform: translateX(-50%);
      color: var(--green);
      font-size: clamp(1.4rem, 5vw, 2.5rem);
      font-weight: 900;
      animation: fallToSea 0.75s cubic-bezier(0.45, 0.05, 0.55, 0.95) forwards;
      z-index: 8;
      white-space: nowrap;
    }

    @keyframes fallToSea {
      0% { top: 16%; transform: translateX(-50%) scale(1); opacity: 1; }
      85% { top: 66%; transform: translateX(-50%) scale(0.85, 1.25); opacity: 1; }
      100% { top: 72%; transform: translateX(-50%) scale(1.4, 0.3); opacity: 0; }
    }

    .ripple {
      position: absolute;
      bottom: 24%;
      left: 50%;
      width: 24px;
      height: 10px;
      border: 3px solid var(--green);
      border-radius: 50%;
      transform: translateX(-50%);
      animation: rippleWave 0.75s ease-out forwards;
      z-index: 7;
    }

    @keyframes rippleWave {
      0% { width: 20px; height: 8px; opacity: 1; }
      100% { width: 280px; height: 70px; opacity: 0; }
    }

    .sea-waves {
      position: relative;
      width: 100%;
      height: 30vh;
      background: linear-gradient(180deg, rgba(14, 165, 233, 0.78) 0%, rgba(3, 105, 161, 0.96) 100%);
      border-top: 3px solid rgba(186, 230, 253, 0.65);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .sea-status { color: #e0f2fe; font-weight: 700; font-size: 1rem; text-align: center; }

    #account-modal, #admin-auth-modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.82);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 950;
      padding: 16px;
    }

    #account-modal.active, #admin-auth-modal.active { display: flex; }

    .google-auth-card, .auth-box {
      width: min(440px, 95vw);
      background: #ffffff;
      color: #0f172a;
      border-radius: 22px;
      padding: 24px;
    }

    .auth-box { background: #0f172a; color: #ffffff; border: 1px solid rgba(152, 255, 102, 0.45); }

    .g-step { display: none; }
    .g-step.active { display: block; }
    .g-input, .auth-input {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      border: 1px solid #cbd5e1;
      font-size: 0.96rem;
      margin: 8px 0 12px;
      outline: none;
    }

    .g-btn-primary, .btn-green {
      background: #16a34a;
      color: #ffffff;
      border: none;
      border-radius: 10px;
      padding: 9px 15px;
      font-weight: 700;
    }

    .g-btn-secondary, .btn-dark {
      background: #334155;
      color: #ffffff;
      border: none;
      border-radius: 10px;
      padding: 9px 14px;
      font-weight: 600;
    }

    .g-error, .auth-err { color: #dc2626; font-size: 0.83rem; min-height: 18px; margin-bottom: 8px; }
    .auth-err { color: #f87171; }

    #admin-panel {
      display: none;
      width: min(980px, 94vw);
      margin: 24px auto 70px;
      background: rgba(15, 23, 42, 0.95);
      color: #f8fafc;
      border: 1.5px solid var(--green);
      border-radius: 20px;
      padding: 20px;
    }

    #admin-panel.active { display: block; }
    .admin-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 16px; }
    .admin-card { background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 14px; }
    .admin-field {
      width: 100%;
      padding: 9px 10px;
      border-radius: 9px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #f8fafc;
      font-size: 0.88rem;
      margin: 6px 0 10px;
    }
  </style>
  <style id="orso-custom-css"></style>
</head>
<body>

  <div id="sms-toast-banner">
    <div>
      <div id="sms-toast-title" class="sms-toast-title">SMS XABAR KELDI</div>
      <div id="sms-toast-body" class="sms-toast-body"></div>
    </div>
    <button id="close-sms-toast-btn" class="btn-dark" type="button">✕</button>
  </div>

  <div id="splash-screen">
    <div id="welcome-heading" class="welcome-text">ORSOGA XUSH KELIBSIZ</div>
    <div id="welcome-region-label" class="splash-sub">Mintaqa: O‘zbekiston (UZ)</div>
  </div>

  <header>
    <div id="main-logo" class="brand-logo">ORSO</div>
    <div class="top-controls">
      <button id="menu-toggle-btn" class="menu-toggle-btn" type="button">☰ Menyu</button>
      <select id="region-select" class="region-select">
        <option value="uz">O‘zbekiston (UZ)</option>
        <option value="ru">Россия (RU)</option>
        <option value="en">Global (EN)</option>
        <option value="tr">Türkiye (TR)</option>
        <option value="de">Deutschland (DE)</option>
      </select>
      <button id="replay-splash-btn" class="replay-btn" type="button">Kirishni ko‘rish</button>
      <button id="open-account-modal-btn" class="auth-entry-btn" type="button">
        <img id="header-avatar" class="mini-avatar" alt="Profil" />
        <span id="header-account-label">Kirish / Ro‘yxatdan o‘tish</span>
      </button>
    </div>
  </header>

  <div id="user-menu-drawer">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
      <strong id="menu-user-greeting" style="color:var(--green);">Akkaunt menyusi</strong>
      <button id="close-menu-drawer-btn" class="btn-dark" type="button">Yopish</button>
    </div>
    <button id="open-paper-plane-btn" class="paper-plane-btn" type="button">✈ Xabar yuborish</button>
  </div>

  <section id="message-composer-box">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
      <strong style="color:var(--green);">✈ Xabar yuborish</strong>
      <button id="close-msg-box-btn" class="btn-dark" type="button">Yopish</button>
    </div>
    <form id="media-message-form">
      <textarea id="msg-text-input" class="msg-textarea" placeholder="Xabar matnini yozing..."></textarea>
      <div class="media-pickers-grid">
        <div class="media-pick-card">
          <label for="msg-photo-file">🖼 Rasm</label>
          <input id="msg-photo-file" type="file" accept="image/*" />
        </div>
        <div class="media-pick-card">
          <label for="msg-video-file">🎬 Video</label>
          <input id="msg-video-file" type="file" accept="video/*" />
        </div>
        <div class="media-pick-card">
          <label for="msg-audio-file">🎵 Qo‘shiq</label>
          <input id="msg-audio-file" type="file" accept="audio/*" />
        </div>
      </div>
      <div id="msg-form-err" class="auth-err"></div>
      <button class="btn-green" type="submit">✈ Yuborish</button>
    </form>
    <div id="sent-messages-list" class="sent-messages-list"></div>
  </section>

  <section class="globe-stage">
    <div id="globe-btn" class="globe-wrap" title="Qidiruvni ochish">
      <svg class="globe-svg" viewBox="0 0 120 120" fill="none">
        <circle cx="60" cy="60" r="54" stroke="#98FF66" stroke-width="2.5" fill="rgba(15, 23, 42, 0.72)" />
        <ellipse cx="60" cy="60" rx="28" ry="54" stroke="#98FF66" stroke-width="1.6" />
        <ellipse cx="60" cy="60" rx="44" ry="54" stroke="#98FF66" stroke-width="1.2" stroke-dasharray="4 3" />
        <line x1="6" y1="60" x2="114" y2="60" stroke="#98FF66" stroke-width="1.6" />
        <ellipse cx="60" cy="36" rx="47" ry="11" stroke="#98FF66" stroke-width="1.3" />
        <ellipse cx="60" cy="84" rx="47" ry="11" stroke="#98FF66" stroke-width="1.3" />
      </svg>
    </div>
    <div id="globe-orso-word" class="globe-orso-word">ORSO</div>
    <div class="globe-hint">Globusni bosing — qidiruv ochiladi</div>
  </section>

  <div id="search-panel" class="search-panel">
    <form id="search-form" class="search-row">
      <input id="search-input" class="search-input" type="text" placeholder="Google kabi biron narsa izlang..." required />
      <button class="search-btn" type="submit">Qidiruv</button>
      <button id="close-search-panel-btn" class="btn-dark" type="button">✕</button>
    </form>

    <!-- BIRLASHGAN NATIJA: MA'LUMOT + VIDEO DARHOL BIRGA CHIQADI -->
    <div id="google-style-result">
      <div class="gs-top-bar">
        <strong id="gs-query-label" style="color:var(--green);">Qidiruv natijasi</strong>
        <button id="close-gs-result-btn" class="btn-dark" type="button" style="padding:4px 10px; font-size:0.78rem;">Yopish</button>
      </div>

      <div class="gs-info-card">
        <div id="gs-info-title" style="font-weight:800; font-size:1rem; color:#ffffff;"></div>
        <div id="gs-info-desc" style="font-size:0.88rem; color:#cbd5e1; margin-top:6px; line-height:1.5;"></div>
      </div>

      <div class="gs-video-card">
        <div id="gs-video-title" style="font-weight:800; font-size:0.94rem; color:var(--green);">Video</div>
        <div class="player-stage-box">
          <canvas id="hub-live-canvas" width="640" height="220"></canvas>
          <video id="hub-file-video" controls playsinline></video>
          <div class="player-controls-bar">
            <button type="button" id="hub-video-toggle-btn" class="hub-mini-btn green">❚❚ To‘xtatish / Davom ettirish</button>
            <label class="hub-mini-btn" style="cursor:pointer;">
              🎬 Qurilmadan video ochish
              <input id="hub-custom-video-file" type="file" accept="video/*" style="display:none;" />
            </label>
          </div>
        </div>
        <div id="gs-extra-videos"></div>
      </div>
    </div>
  </div>

  <section id="map-weather-section" class="map-weather-section">
    <div class="map-top-bar">
      <span class="map-title">ORSO Mintaqaviy Ob-Havo Xaritasi</span>
      <span id="weather-summary-chip" class="weather-summary-chip">Toshkent • +6°C</span>
    </div>
    <div class="weather-conditions-strip">
      <div class="weather-cond-card">
        <div class="weather-cond-label">Shamol</div>
        <div id="w-wind-val" class="weather-cond-val">11 km/s</div>
      </div>
      <div class="weather-cond-card">
        <div class="weather-cond-label">Qor</div>
        <div id="w-snow-val" class="weather-cond-val">Yo‘q</div>
      </div>
      <div class="weather-cond-card">
        <div class="weather-cond-label">Yomg‘ir</div>
        <div id="w-rain-val" class="weather-cond-val">Yo‘q</div>
      </div>
      <div class="weather-cond-card">
        <div class="weather-cond-label">Do‘l</div>
        <div id="w-hail-val" class="weather-cond-val">Yo‘q</div>
      </div>
    </div>
    <div id="region-pills" class="region-pills"></div>
    <div id="orso-real-map"></div>
  </section>

  <div id="sea-overlay">
    <div class="sea-header">
      <strong>ORSO Qidiruv</strong>
      <button id="close-sea-btn" class="close-sea-btn" type="button">Yopish</button>
    </div>
    <div class="sea-waves">
      <div id="sea-status" class="sea-status">Qidirilmoqda...</div>
    </div>
  </div>

  <div id="account-modal">
    <div class="google-auth-card">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
        <strong>ORSO Akkaunt</strong>
        <button id="close-account-modal-btn" class="btn-dark" type="button">✕</button>
      </div>
      <div id="g-step-phone" class="g-step active">
        <input id="g-phone-input" class="g-input" type="tel" placeholder="+998 90 123 45 67" />
        <div id="g-phone-err" class="g-error"></div>
        <button id="g-send-sms-btn" class="g-btn-primary" type="button">SMS kod yuborish</button>
      </div>
      <div id="g-step-otp" class="g-step">
        <div id="sms-sim-box" style="font-size:0.88rem; margin-bottom:8px;"></div>
        <input id="g-otp-input" class="g-input" type="text" maxlength="6" placeholder="000000" />
        <div id="g-otp-err" class="g-error"></div>
        <button id="g-verify-otp-btn" class="g-btn-primary" type="button">Tasdiqlash</button>
      </div>
      <div id="g-step-profile" class="g-step">
        <input id="g-avatar-file" type="file" accept="image/*" style="margin-bottom:8px;" />
        <input id="g-nickname-input" class="g-input" type="text" placeholder="Ism yoki nikname" />
        <div id="g-profile-err" class="g-error"></div>
        <button id="g-save-profile-btn" class="g-btn-primary" type="button">Saqlash</button>
      </div>
      <div id="g-step-done" class="g-step">
        <div id="g-done-name" style="font-weight:800; font-size:1.05rem;"></div>
        <div id="g-done-masked" style="font-size:0.85rem; color:#475569; margin:4px 0 12px;"></div>
        <button id="g-switch-account-btn" class="g-btn-secondary" type="button">Chiqish</button>
        <button id="g-done-close-btn" class="g-btn-primary" type="button">Tayyor</button>
      </div>
    </div>
  </div>

  <div id="admin-auth-modal">
    <div class="auth-box">
      <h3 style="color:var(--green); margin-bottom:8px;">Admin</h3>
      <input id="admin-pass-input" class="auth-input" type="password" placeholder="Kodli parol..." />
      <div id="admin-auth-err" class="auth-err"></div>
      <div style="display:flex; gap:8px; justify-content:flex-end;">
        <button id="cancel-auth-btn" class="btn-dark" type="button">Bekor</button>
        <button id="confirm-auth-btn" class="btn-green" type="button">Kirish</button>
      </div>
    </div>
  </div>

  <section id="admin-panel">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:14px;">
      <strong style="color:var(--green);">Admin Panel</strong>
      <button id="logout-admin-btn" class="btn-dark" type="button">Chiqish</button>
    </div>
    <div class="admin-grid">
      <div class="admin-card">
        <label>Logotip matni</label>
        <input id="cfg-logo-text" class="admin-field" type="text" value="ORSO" />
        <label>Logotip rangi</label>
        <input id="cfg-logo-color" class="admin-field" type="color" value="#98ff66" />
        <button id="apply-design-btn" class="btn-green" type="button">Qo‘llash</button>
      </div>
      <div class="admin-card">
        <label>CSS kod</label>
        <textarea id="custom-css-input" class="admin-field"></textarea>
        <button id="save-css-btn" class="btn-green" type="button">CSS saqlash</button>
      </div>
      <div class="admin-card">
        <label>JS kod</label>
        <textarea id="custom-js-input" class="admin-field"></textarea>
        <button id="run-js-btn" class="btn-green" type="button">JS ishga tushirish</button>
      </div>
    </div>
  </section>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const ADMIN_TRIGGER = "adii";
    const ADMIN_CODE = "931612414";

    const REGIONAL_WEATHER = [
      { id: "tashkent", name: "Toshkent", lat: 41.2995, lng: 69.2401, temp: "+6°C", desc: "Salqin, quyoshli", wind: "11 km/s", snow: "Yo‘q", rain: "Yo‘q", hail: "Yo‘q", zoom: 6 },
      { id: "samarkand", name: "Samarqand", lat: 39.6542, lng: 66.9597, temp: "+4°C", desc: "Yengil qor", wind: "14 km/s", snow: "Qor yog‘moqda", rain: "Yo‘q", hail: "Yo‘q", zoom: 6 },
      { id: "bukhara", name: "Buxoro", lat: 39.7681, lng: 64.4231, temp: "+7°C", desc: "Shamolli", wind: "19 km/s", snow: "Yo‘q", rain: "Yo‘q", hail: "Yo‘q", zoom: 6 },
      { id: "urgench", name: "Xorazm", lat: 41.5500, lng: 60.6333, temp: "+2°C", desc: "Qor va shamol", wind: "22 km/s", snow: "Qor yog‘moqda", rain: "Yo‘q", hail: "Yo‘q", zoom: 6 },
      { id: "fergana", name: "Farg‘ona", lat: 40.3842, lng: 71.7843, temp: "+5°C", desc: "Yomg‘irli", wind: "12 km/s", snow: "Yo‘q", rain: "Yomg‘ir yog‘moqda", hail: "Yo‘q", zoom: 6 },
      { id: "nukus", name: "Nukus", lat: 42.4531, lng: 59.6103, temp: "+1°C", desc: "Qor yog‘moqda", wind: "18 km/s", snow: "Qor yog‘moqda", rain: "Yo‘q", hail: "Yo‘q", zoom: 6 }
    ];

    const splashEl = document.getElementById("splash-screen");
    const globeBtn = document.getElementById("globe-btn");
    const mapWeatherSection = document.getElementById("map-weather-section");
    const searchPanel = document.getElementById("search-panel");
    const searchForm = document.getElementById("search-form");
    const searchInput = document.getElementById("search-input");
    const gsResultBox = document.getElementById("google-style-result");
    const gsQueryLabel = document.getElementById("gs-query-label");
    const gsInfoTitle = document.getElementById("gs-info-title");
    const gsInfoDesc = document.getElementById("gs-info-desc");
    const gsVideoTitle = document.getElementById("gs-video-title");
    const gsExtraVideos = document.getElementById("gs-extra-videos");
    const hubLiveCanvas = document.getElementById("hub-live-canvas");
    const hubFileVideo = document.getElementById("hub-file-video");
    const hubVideoToggleBtn = document.getElementById("hub-video-toggle-btn");
    const seaOverlay = document.getElementById("sea-overlay");
    const seaStatus = document.getElementById("sea-status");

    let isCanvasPlaying = true;
    let isFilePlaying = false;
    let activeVideoText = "ORSO";
    let activeVideoColor = "#98FF66";
    let tick = 0;

    function renderVideoCanvas() {
      const ctx = hubLiveCanvas.getContext("2d");
      if (ctx) {
        const w = hubLiveCanvas.width;
        const h = hubLiveCanvas.height;
        ctx.fillStyle = "#060b16";
        ctx.fillRect(0, 0, w, h);

        if (isCanvasPlaying) tick += 0.045;

        for (let i = 0; i < 3; i++) {
          const r = 26 + ((tick * 22 + i * 28) % 90);
          ctx.beginPath();
          ctx.arc(w / 2, h / 2, r, 0, Math.PI * 2);
          ctx.strokeStyle = activeVideoColor;
          ctx.globalAlpha = Math.max(0.1, 0.5 - r / 150);
          ctx.lineWidth = 2;
          ctx.stroke();
        }
        ctx.globalAlpha = 1;

        ctx.fillStyle = "#ffffff";
        ctx.font = "bold 20px system-ui, sans-serif";
        ctx.textAlign = "center";
        ctx.fillText(activeVideoText, w / 2, h / 2 + 6);
      }
      requestAnimationFrame(renderVideoCanvas);
    }
    renderVideoCanvas();

    hubVideoToggleBtn.addEventListener("click", () => {
      if (isFilePlaying) {
        if (hubFileVideo.paused) hubFileVideo.play().catch(() => {});
        else hubFileVideo.pause();
        return;
      }
      isCanvasPlaying = !isCanvasPlaying;
    });

    document.getElementById("hub-custom-video-file").addEventListener("change", (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      isFilePlaying = true;
      isCanvasPlaying = false;
      hubLiveCanvas.style.display = "none";
      hubFileVideo.style.display = "block";
      hubFileVideo.src = URL.createObjectURL(f);
      gsVideoTitle.textContent = `🎬 ${f.name}`;
      hubFileVideo.play().catch(() => {});
    });

    async function showGoogleStyleSearchResult(query) {
      mapWeatherSection.classList.add("hidden-during-search");
      gsQueryLabel.textContent = `"${query}" bo‘yicha natija`;
      gsInfoTitle.textContent = query;
      gsInfoDesc.textContent = `"${query}" haqida ma’lumot va video natijasi.`;

      try {
        const res = await fetch(`https://uz.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(query)}`);
        if (res.ok) {
          const data = await res.json();
          if (data.title) gsInfoTitle.textContent = data.title;
          if (data.extract) gsInfoDesc.textContent = data.extract;
        }
      } catch (_) {}

      isFilePlaying = false;
      hubFileVideo.style.display = "none";
      hubLiveCanvas.style.display = "block";
      activeVideoText = `VIDEO: ${query}`;
      activeVideoColor = "#98FF66";
      isCanvasPlaying = true;
      gsVideoTitle.textContent = `🎬 ${query} — Video`;

      const clips = [
        { label: `${query} — 1-video`, color: "#98FF66", note: `"${query}" bo‘yicha asosiy video lavha.` },
        { label: `${query} — 2-video`, color: "#38bdf8", note: `"${query}" bo‘yicha qo‘shimcha video lavha.` }
      ];

      gsExtraVideos.innerHTML = "";
      clips.forEach((c) => {
        const div = document.createElement("div");
        div.className = "related-video-item";
        div.innerHTML = `
          <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
            <div>
              <div style="font-weight:800; font-size:0.86rem;">${c.label}</div>
              <div style="font-size:0.78rem; color:#cbd5e1; margin-top:2px;">${c.note}</div>
            </div>
            <button type="button" class="hub-mini-btn green">▶ Ochish</button>
          </div>
          <div class="comment-line">Izoh: "${query}" mavzusidagi video lavha.</div>
        `;
        div.querySelector("button").onclick = () => {
          isFilePlaying = false;
          hubFileVideo.style.display = "none";
          hubLiveCanvas.style.display = "block";
          activeVideoText = c.label;
          activeVideoColor = c.color;
          isCanvasPlaying = true;
          gsVideoTitle.textContent = `🎬 ${c.label}`;
        };
        gsExtraVideos.appendChild(div);
      });

      gsResultBox.classList.add("open");
    }

    searchForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const q = searchInput.value.trim();
      if (!q) return;

      if (q.toLowerCase() === ADMIN_TRIGGER) {
        searchInput.value = "";
        document.getElementById("admin-auth-modal").classList.add("active");
        return;
      }

      mapWeatherSection.classList.add("hidden-during-search");
      showGoogleStyleSearchResult(q);

      seaOverlay.classList.add("active");
      seaStatus.textContent = `"${q}" qidirilmoqda...`;

      const drop = document.createElement("div");
      drop.className = "drop-word";
      drop.textContent = q;
      seaOverlay.appendChild(drop);

      drop.addEventListener("animationend", () => {
        drop.remove();
        const ripple = document.createElement("div");
        ripple.className = "ripple";
        seaOverlay.appendChild(ripple);
        ripple.addEventListener("animationend", () => ripple.remove());
        setTimeout(() => seaOverlay.classList.remove("active"), 300);
      });
    });

    document.getElementById("close-sea-btn").addEventListener("click", () => {
      seaOverlay.classList.remove("active");
    });

    document.getElementById("close-gs-result-btn").addEventListener("click", () => {
      gsResultBox.classList.remove("open");
    });

    globeBtn.addEventListener("click", () => {
      const willOpen = !searchPanel.classList.contains("active");
      searchPanel.classList.toggle("active", willOpen);
      mapWeatherSection.classList.toggle("hidden-during-search", willOpen);
      if (willOpen) searchInput.focus();
    });

    document.getElementById("close-search-panel-btn").addEventListener("click", () => {
      searchPanel.classList.remove("active");
      gsResultBox.classList.remove("open");
      mapWeatherSection.classList.remove("hidden-during-search");
    });

    // XARITA VA OB-HAVO
    let mapInstance = null;
    const regionMarkers = {};

    function focusRegionWeather(id) {
      const r = REGIONAL_WEATHER.find((x) => x.id === id) || REGIONAL_WEATHER[0];
      document.getElementById("weather-summary-chip").textContent = `${r.name} • ${r.temp} • ${r.desc}`;
      document.getElementById("w-wind-val").textContent = r.wind;
      document.getElementById("w-snow-val").textContent = r.snow;
      document.getElementById("w-rain-val").textContent = r.rain;
      document.getElementById("w-hail-val").textContent = r.hail;
      document.querySelectorAll(".region-pill-btn").forEach((b) => b.classList.toggle("active", b.dataset.regId === r.id));
      if (mapInstance) {
        mapInstance.setView([r.lat, r.lng], r.zoom, { animate: true });
        regionMarkers[r.id]?.openPopup();
      }
    }

    function initMap() {
      if (!window.L || mapInstance) return;
      mapInstance = L.map("orso-real-map", { center: [41.2995, 69.2401], zoom: 6 });
      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { attribution: "&copy; OpenStreetMap" }).addTo(mapInstance);
      const pills = document.getElementById("region-pills");
      REGIONAL_WEATHER.forEach((r) => {
        const icon = L.divIcon({ className: "", html: `<span class="weather-pin">${r.name} ${r.temp}</span>`, iconSize: [0, 0] });
        const marker = L.marker([r.lat, r.lng], { icon }).addTo(mapInstance);
        marker.bindPopup(`<strong>${r.name}</strong><br>${r.temp} • ${r.desc}<br>Shamol: ${r.wind}<br>Qor: ${r.snow}<br>Yomg‘ir: ${r.rain}<br>Do‘l: ${r.hail}`);
        marker.on("click", () => focusRegionWeather(r.id));
        regionMarkers[r.id] = marker;

        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "region-pill-btn";
        btn.dataset.regId = r.id;
        btn.textContent = `${r.name} (${r.temp})`;
        btn.onclick = () => focusRegionWeather(r.id);
        pills.appendChild(btn);
      });
      focusRegionWeather("tashkent");
    }

    // ADMIN
    document.getElementById("cancel-auth-btn").addEventListener("click", () => {
      document.getElementById("admin-auth-modal").classList.remove("active");
    });
    document.getElementById("confirm-auth-btn").addEventListener("click", () => {
      if (document.getElementById("admin-pass-input").value.trim() === ADMIN_CODE) {
        document.getElementById("admin-auth-modal").classList.remove("active");
        document.getElementById("admin-panel").classList.add("active");
      } else {
        document.getElementById("admin-auth-err").textContent = "Kod noto‘g‘ri!";
      }
    });
    document.getElementById("logout-admin-btn").addEventListener("click", () => {
      document.getElementById("admin-panel").classList.remove("active");
    });
    document.getElementById("apply-design-btn").addEventListener("click", () => {
      const txt = document.getElementById("cfg-logo-text").value.trim() || "ORSO";
      const col = document.getElementById("cfg-logo-color").value;
      document.getElementById("main-logo").textContent = txt;
      document.getElementById("main-logo").style.color = col;
      document.getElementById("globe-orso-word").textContent = txt;
      document.getElementById("globe-orso-word").style.color = col;
    });
    document.getElementById("save-css-btn").addEventListener("click", () => {
      document.getElementById("orso-custom-css").textContent = document.getElementById("custom-css-input").value;
    });
    document.getElementById("run-js-btn").addEventListener("click", () => {
      try { new Function(document.getElementById("custom-js-input").value)(); } catch (err) { alert(err.message); }
    });

    // AKKAUNT VA XABAR
    let pendingPhone = "";
    let pendingOtp = "";
    const accountModal = document.getElementById("account-modal");
    function showGStep(id) {
      document.querySelectorAll(".g-step").forEach((s) => s.classList.toggle("active", s.id === id));
    }
    document.getElementById("open-account-modal-btn").addEventListener("click", () => {
      accountModal.classList.add("active");
      showGStep("g-step-phone");
    });
    document.getElementById("close-account-modal-btn").addEventListener("click", () => accountModal.classList.remove("active"));
    document.getElementById("g-send-sms-btn").addEventListener("click", () => {
      pendingPhone = document.getElementById("g-phone-input").value.trim();
      if (pendingPhone.replace(/\D/g, "").length < 7) {
        document.getElementById("g-phone-err").textContent = "Raqamni kiriting";
        return;
      }
      pendingOtp = String(Math.floor(100000 + Math.random() * 900000));
      document.getElementById("sms-sim-box").innerHTML = `SMS kod: <span class="sms-toast-code">${pendingOtp}</span>`;
      document.getElementById("sms-toast-body").innerHTML = `Kod: <span class="sms-toast-code">${pendingOtp}</span>`;
      document.getElementById("sms-toast-banner").classList.add("show");
      showGStep("g-step-otp");
    });
    document.getElementById("g-verify-otp-btn").addEventListener("click", () => {
      if (document.getElementById("g-otp-input").value.trim() !== pendingOtp) {
        document.getElementById("g-otp-err").textContent = "Kod noto‘g‘ri";
        return;
      }
      showGStep("g-step-profile");
    });
    document.getElementById("g-save-profile-btn").addEventListener("click", () => {
      const nick = document.getElementById("g-nickname-input").value.trim() || "Foydalanuvchi";
      document.getElementById("header-account-label").textContent = nick;
      document.getElementById("g-done-name").textContent = nick;
      document.getElementById("g-done-masked").textContent = pendingPhone;
      document.getElementById("menu-toggle-btn").classList.add("visible");
      showGStep("g-step-done");
    });
    document.getElementById("g-switch-account-btn").addEventListener("click", () => {
      document.getElementById("header-account-label").textContent = "Kirish / Ro‘yxatdan o‘tish";
      document.getElementById("menu-toggle-btn").classList.remove("visible");
      showGStep("g-step-phone");
    });
    document.getElementById("g-done-close-btn").addEventListener("click", () => accountModal.classList.remove("active"));
    document.getElementById("menu-toggle-btn").addEventListener("click", () => document.getElementById("user-menu-drawer").classList.toggle("open"));
    document.getElementById("close-menu-drawer-btn").addEventListener("click", () => document.getElementById("user-menu-drawer").classList.remove("open"));
    document.getElementById("open-paper-plane-btn").addEventListener("click", () => document.getElementById("message-composer-box").classList.add("open"));
    document.getElementById("close-msg-box-btn").addEventListener("click", () => document.getElementById("message-composer-box").classList.remove("open"));
    document.getElementById("close-sms-toast-btn").addEventListener("click", () => document.getElementById("sms-toast-banner").classList.remove("show"));

    document.getElementById("media-message-form").addEventListener("submit", (e) => {
      e.preventDefault();
      const txt = document.getElementById("msg-text-input").value.trim();
      if (!txt) return;
      const card = document.createElement("div");
      card.className = "sent-msg-card";
      card.textContent = txt;
      document.getElementById("sent-messages-list").prepend(card);
      document.getElementById("msg-text-input").value = "";
    });

    function runSplash() {
      splashEl.classList.remove("hidden");
      setTimeout(() => {
        splashEl.classList.add("hidden");
        globeBtn.classList.add("drop-in");
      }, 1400);
    }

    document.getElementById("replay-splash-btn").addEventListener("click", runSplash);
    initMap();
    runSplash();
  </script>
</body>
</html>
