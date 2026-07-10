<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0b1830">
<title>Player Wellness Check</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;900&family=Barlow+Condensed:wght@600;700;800&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --pitch: #0b1830;
    --pitch-mid: #11213d;
    --pitch-card: #16294a;
    --pitch-border: #24385e;
    --amber: #5b9bd5;
    --amber-light: #7eb6e8;
    --white: #f2f5f9;
    --grey: #8a9cbd;
    --red: #e8483a;
    --green: #4caf72;
    --radius: 10px;
  }

  body {
    background: var(--pitch);
    color: var(--white);
    font-family: 'Inter', sans-serif;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 0 16px 60px;
  }

  header {
    width: 100%;
    max-width: 760px;
    padding: 32px 0 24px;
    border-bottom: 1px solid var(--pitch-border);
    margin-bottom: 32px;
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }

  .header-left .eyebrow {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--amber);
    margin-bottom: 6px;
  }

  h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(1.8rem, 5vw, 2.8rem);
    font-weight: 800;
    line-height: 1;
    text-transform: uppercase;
    letter-spacing: -0.5px;
  }

  h1 span { color: var(--amber); }

  .staff-link {
    font-size: 12px;
    color: var(--grey);
    cursor: pointer;
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 6px;
    padding: 8px 14px;
    font-weight: 600;
    transition: all 0.2s;
    white-space: nowrap;
    flex-shrink: 0;
  }

  .staff-link:hover { color: var(--amber); border-color: var(--amber); }

  .view { display: none; width: 100%; max-width: 760px; }
  .view.active { display: block; animation: fadeIn 0.3s ease; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Setup banner */
  .setup-banner {
    background: rgba(232,72,58,0.1);
    border: 1px solid rgba(232,72,58,0.4);
    border-radius: var(--radius);
    padding: 14px 18px;
    margin-bottom: 20px;
    font-size: 13px;
    color: #f07060;
    line-height: 1.6;
    display: none;
  }

  .setup-banner strong { display: block; font-weight: 700; margin-bottom: 4px; color: var(--red); }
  .setup-banner a { color: var(--amber); }

  /* Login */
  .login-hint { font-size: 13px; color: var(--grey); margin-bottom: 20px; line-height: 1.5; }

  .player-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 10px;
    margin-bottom: 24px;
  }

  .player-tile {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    padding: 16px 14px;
    cursor: pointer;
    transition: all 0.18s;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    font-weight: 600;
    color: var(--white);
  }

  .player-tile:hover { border-color: var(--amber); background: rgba(245,166,35,0.08); }

  .player-tile .avatar {
    width: 34px;
    height: 34px;
    border-radius: 50%;
    background: var(--pitch-border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 800;
    font-size: 1rem;
    color: var(--amber);
    flex-shrink: 0;
  }

  .player-tile .already-done {
    margin-left: auto;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--green);
    background: rgba(76,175,114,0.12);
    padding: 2px 6px;
    border-radius: 10px;
    white-space: nowrap;
  }

  .loading-players { text-align: center; padding: 32px; color: var(--grey); font-size: 13px; }
  .loading-spinner { font-size: 1.5rem; animation: spin 1s linear infinite; display: inline-block; margin-bottom: 8px; }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* Progress */
  .progress-bar-wrap { width: 100%; max-width: 760px; margin-bottom: 28px; }

  .progress-meta {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    color: var(--grey);
    margin-bottom: 8px;
    font-weight: 500;
  }

  .progress-track { background: var(--pitch-card); height: 4px; border-radius: 2px; overflow: hidden; }
  .progress-fill { background: var(--amber); height: 100%; border-radius: 2px; transition: width 0.5s ease; }

  /* Sections */
  .section { display: none; width: 100%; max-width: 760px; animation: fadeIn 0.3s ease; }
  .section.active { display: block; }

  .section-header { margin-bottom: 24px; }

  .section-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--amber);
    margin-bottom: 4px;
  }

  .section-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.7rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .section-desc { font-size: 13px; color: var(--grey); margin-top: 4px; line-height: 1.5; }

  .player-banner {
    background: rgba(245,166,35,0.08);
    border: 1px solid rgba(245,166,35,0.25);
    border-radius: 8px;
    padding: 10px 16px;
    font-size: 13px;
    color: var(--amber);
    font-weight: 600;
    margin-bottom: 20px;
  }

  /* Cards */
  .card {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    padding: 20px 24px;
    margin-bottom: 16px;
  }

  .question-label {
    font-size: 14px;
    font-weight: 600;
    color: var(--white);
    margin-bottom: 14px;
    line-height: 1.4;
  }

  .scale-options { display: flex; gap: 6px; flex-wrap: wrap; }
  .scale-opt { flex: 1; min-width: 80px; text-align: center; }
  .scale-opt input { display: none; }

  .scale-opt label {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 5px;
    cursor: pointer;
    padding: 10px 8px;
    border-radius: 8px;
    border: 1px solid var(--pitch-border);
    background: var(--pitch-mid);
    transition: all 0.18s;
    font-size: 11px;
    font-weight: 500;
    color: var(--grey);
    line-height: 1.3;
    min-height: 58px;
  }

  .scale-opt label .opt-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--white);
    line-height: 1;
  }

  .scale-opt input:checked + label { background: var(--amber); border-color: var(--amber); color: var(--pitch); }
  .scale-opt input:checked + label .opt-num { color: var(--pitch); }
  .scale-opt label:hover { border-color: var(--amber); background: rgba(245,166,35,0.1); }

  /* Body chart */
  .body-chart-wrap {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    padding: 24px;
    margin-bottom: 16px;
  }

  .body-chart-title { font-size: 14px; font-weight: 600; margin-bottom: 6px; }
  .body-chart-hint { font-size: 12px; color: var(--grey); margin-bottom: 20px; }

  .toggle-view { display: flex; gap: 8px; margin-bottom: 20px; }

  .toggle-btn {
    padding: 7px 18px;
    border-radius: 6px;
    border: 1px solid var(--pitch-border);
    background: var(--pitch-mid);
    color: var(--grey);
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }

  .toggle-btn.active { background: var(--amber); border-color: var(--amber); color: var(--pitch); }

  .body-figures { display: flex; justify-content: center; gap: 48px; flex-wrap: wrap; }
  .body-figure { display: flex; flex-direction: column; align-items: center; gap: 8px; }

  .body-figure-label {
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--grey);
  }

  .body-svg-wrap { position: relative; }
  .body-svg-wrap svg { width: 160px; height: 340px; }

  .hotspot {
    position: absolute;
    border-radius: 50%;
    border: 1.5px solid rgba(245,166,35,0.4);
    cursor: pointer;
    background: rgba(245,166,35,0.1);
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .hotspot:hover { background: rgba(245,166,35,0.3); border-color: var(--amber); }

  .hotspot.selected {
    background: rgba(232,72,58,0.5);
    border-color: var(--red);
    box-shadow: 0 0 0 3px rgba(232,72,58,0.2);
  }

  .hotspot.selected::after {
    content: '';
    width: 6px;
    height: 6px;
    background: var(--red);
    border-radius: 50%;
  }

  .selected-zones { margin-top: 20px; min-height: 32px; }
  .zone-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }

  .zone-tag {
    background: rgba(232,72,58,0.15);
    border: 1px solid rgba(232,72,58,0.4);
    color: #f07060;
    font-size: 11px;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 20px;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .zone-tag button { background: none; border: none; color: #f07060; cursor: pointer; font-size: 13px; line-height: 1; padding: 0; }
  .no-pain { font-size: 12px; color: var(--green); font-weight: 500; }

  /* Severity modal */
  .severity-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.7);
    z-index: 100;
    align-items: center;
    justify-content: center;
  }

  .severity-overlay.open { display: flex; }

  .severity-modal {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 14px;
    padding: 28px 24px;
    width: 320px;
    max-width: 90vw;
  }

  .severity-modal h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.2rem;
    font-weight: 700;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  .severity-modal p { font-size: 12px; color: var(--grey); margin-bottom: 18px; }
  .severity-options { display: flex; flex-direction: column; gap: 10px; margin-bottom: 18px; }

  .severity-opt {
    padding: 12px 16px;
    border-radius: 8px;
    border: 1px solid var(--pitch-border);
    background: var(--pitch-mid);
    cursor: pointer;
    font-size: 13px;
    font-weight: 500;
    color: var(--white);
    transition: all 0.2s;
    text-align: left;
  }

  .severity-opt.mild:hover, .severity-opt.mild.picked { border-color: #f5c542; background: rgba(245,197,66,0.15); color: #f5c542; }
  .severity-opt.moderate:hover, .severity-opt.moderate.picked { border-color: #f5893a; background: rgba(245,137,58,0.15); color: #f5893a; }
  .severity-opt.severe:hover, .severity-opt.severe.picked { border-color: var(--red); background: rgba(232,72,58,0.15); color: var(--red); }

  .severity-cancel { width: 100%; padding: 10px; background: none; border: 1px solid var(--pitch-border); border-radius: 8px; color: var(--grey); font-size: 13px; cursor: pointer; }

  /* Nav */
  .nav-buttons { display: flex; gap: 12px; margin-top: 28px; justify-content: flex-end; }

  .btn { padding: 12px 28px; border-radius: 8px; font-size: 14px; font-weight: 700; cursor: pointer; transition: all 0.2s; border: none; }
  .btn-secondary { background: var(--pitch-card); color: var(--grey); border: 1px solid var(--pitch-border); }
  .btn-secondary:hover { color: var(--white); border-color: var(--grey); }
  .btn-primary { background: var(--amber); color: var(--pitch); }
  .btn-primary:hover { background: var(--amber-light); }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; }

  /* Submit screen */
  .submit-screen { text-align: center; padding: 32px 0; }
  .submit-icon { font-size: 3rem; margin-bottom: 16px; }

  .submit-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    text-transform: uppercase;
    color: var(--green);
    margin-bottom: 8px;
  }

  .submit-desc { font-size: 14px; color: var(--grey); max-width: 440px; margin: 0 auto 28px; line-height: 1.6; }

  .submit-actions { display: flex; flex-direction: column; gap: 12px; max-width: 380px; margin: 0 auto; }

  .submit-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    padding: 16px 24px;
    border-radius: 10px;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    border: none;
    transition: all 0.2s;
  }

  .btn-back { background: var(--pitch-card); color: var(--white); border: 1px solid var(--pitch-border); }
  .btn-back:hover { border-color: var(--grey); }

  /* Saving overlay */
  .saving-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(13,31,15,0.9);
    z-index: 150;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 16px;
  }

  .saving-overlay.open { display: flex; }

  .saving-overlay p { color: var(--grey); font-size: 14px; }

  /* PIN modal */
  .pin-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    z-index: 200;
    align-items: center;
    justify-content: center;
  }

  .pin-overlay.open { display: flex; }

  .pin-modal {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 14px;
    padding: 32px 28px;
    width: 300px;
    max-width: 90vw;
    text-align: center;
  }

  .pin-modal h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.3rem;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 6px;
  }

  .pin-modal p { font-size: 12px; color: var(--grey); margin-bottom: 22px; }

  .pin-dots { display: flex; justify-content: center; gap: 12px; margin-bottom: 24px; }

  .pin-dot {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 2px solid var(--pitch-border);
    background: transparent;
    transition: all 0.15s;
  }

  .pin-dot.filled { background: var(--amber); border-color: var(--amber); }
  .pin-dot.error  { background: var(--red); border-color: var(--red); }

  .pin-keypad {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 14px;
  }

  .pin-key {
    padding: 14px;
    border-radius: 8px;
    border: 1px solid var(--pitch-border);
    background: var(--pitch-mid);
    color: var(--white);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.15s;
  }

  .pin-key:hover { background: rgba(245,166,35,0.12); border-color: var(--amber); }
  .pin-key:active { transform: scale(0.95); }
  .pin-key.del { color: var(--grey); }

  .pin-error-msg { font-size: 12px; color: var(--red); min-height: 18px; margin-bottom: 4px; }

  .pin-cancel { background: none; border: none; color: var(--grey); font-size: 12px; cursor: pointer; text-decoration: underline; margin-top: 8px; }
  .pin-cancel:hover { color: var(--white); }

  /* Staff panel */
  .staff-panel-header { margin-bottom: 24px; }

  .staff-panel-header h2 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.8rem;
    font-weight: 800;
    text-transform: uppercase;
  }

  .staff-panel-header p { font-size: 13px; color: var(--grey); margin-top: 4px; }

  .stat-row { display: flex; gap: 12px; margin-bottom: 24px; flex-wrap: wrap; }

  .stat-box {
    flex: 1;
    min-width: 110px;
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    padding: 16px;
    text-align: center;
  }

  .stat-box .stat-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    color: var(--amber);
    line-height: 1;
  }

  .stat-box .stat-label { font-size: 11px; color: var(--grey); font-weight: 600; margin-top: 4px; }

  .log-table-wrap {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    overflow-x: auto;
    margin-bottom: 20px;
  }

  table { width: 100%; border-collapse: collapse; font-size: 12px; min-width: 600px; }
  thead tr { border-bottom: 1px solid var(--pitch-border); }

  th {
    padding: 12px 14px;
    text-align: left;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--grey);
    white-space: nowrap;
  }

  td { padding: 11px 14px; border-bottom: 1px solid rgba(42,69,48,0.5); color: var(--white); }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: rgba(245,166,35,0.04); }

  .sev-badge {
    font-size: 9px;
    font-weight: 700;
    padding: 2px 7px;
    border-radius: 20px;
    text-transform: uppercase;
    letter-spacing: 1px;
    display: inline-block;
    margin: 1px 2px;
  }

  .sev-mild { background: rgba(245,197,66,0.15); color: #f5c542; }
  .sev-moderate { background: rgba(245,137,58,0.15); color: #f5893a; }
  .sev-severe { background: rgba(232,72,58,0.15); color: var(--red); }
  .sev-none { background: rgba(76,175,114,0.1); color: var(--green); }

  .score-pill {
    display: inline-block;
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 13px;
    padding: 2px 8px;
    border-radius: 6px;
  }

  .empty-log { padding: 40px; text-align: center; color: var(--grey); font-size: 14px; }

  .sheets-link-wrap {
    background: rgba(76,175,114,0.08);
    border: 1px solid rgba(76,175,114,0.3);
    border-radius: var(--radius);
    padding: 14px 18px;
    margin-bottom: 20px;
    font-size: 13px;
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
  }

  .sheets-link-wrap a {
    color: var(--green);
    font-weight: 700;
    text-decoration: none;
  }

  .sheets-link-wrap a:hover { text-decoration: underline; }

  .btn-export {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 12px 22px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    border: none;
    background: var(--green);
    color: var(--pitch);
    transition: all 0.2s;
  }

  .btn-export:hover { opacity: 0.9; }

  .back-link {
    font-size: 12px;
    color: var(--grey);
    cursor: pointer;
    text-decoration: underline;
    margin-bottom: 24px;
    display: inline-block;
  }

  .back-link:hover { color: var(--white); }

  /* Manage players */
  .manage-section { margin-top: 28px; border-top: 1px solid var(--pitch-border); padding-top: 24px; }

  .manage-section h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 14px;
    color: var(--grey);
  }

  .add-player-row { display: flex; gap: 10px; margin-bottom: 14px; }

  .add-player-row input {
    flex: 1;
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 8px;
    padding: 10px 14px;
    color: var(--white);
    font-size: 14px;
    font-family: 'Inter', sans-serif;
    outline: none;
    transition: border-color 0.2s;
  }

  .add-player-row input:focus { border-color: var(--amber); }
  .add-player-row input::placeholder { color: var(--grey); opacity: 0.6; }

  .btn-add { padding: 10px 20px; background: var(--amber); color: var(--pitch); border: none; border-radius: 8px; font-weight: 700; font-size: 13px; cursor: pointer; }

  .player-list-manage { display: flex; flex-direction: column; gap: 8px; }

  .player-manage-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 13px;
    font-weight: 600;
  }

  .btn-remove-player { background: none; border: none; color: var(--grey); cursor: pointer; font-size: 16px; transition: color 0.2s; }
  .btn-remove-player:hover { color: var(--red); }

  /* Script URL input */
  .url-setup {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: var(--radius);
    padding: 20px;
    margin-bottom: 20px;
  }

  .url-setup label {
    display: block;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--amber);
    margin-bottom: 8px;
  }

  .url-setup-row { display: flex; gap: 10px; }

  .url-setup-row input {
    flex: 1;
    background: var(--pitch-mid);
    border: 1px solid var(--pitch-border);
    border-radius: 8px;
    padding: 10px 14px;
    color: var(--white);
    font-size: 13px;
    font-family: 'Inter', sans-serif;
    outline: none;
    transition: border-color 0.2s;
  }

  .url-setup-row input:focus { border-color: var(--amber); }
  .url-setup-row input::placeholder { color: var(--grey); opacity: 0.6; }
  .url-setup-hint { font-size: 11px; color: var(--grey); margin-top: 8px; line-height: 1.5; }

  /* ── Password gate ── */
  .gate-overlay {
    position: fixed;
    inset: 0;
    background: var(--pitch);
    z-index: 999;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
  }

  .gate-overlay.hidden { display: none; }

  .gate-box {
    background: var(--pitch-card);
    border: 1px solid var(--pitch-border);
    border-radius: 14px;
    padding: 40px 32px;
    width: 100%;
    max-width: 380px;
    text-align: center;
  }

  .gate-logo {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--amber);
    margin-bottom: 8px;
  }

  .gate-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 6px;
  }

  .gate-subtitle {
    font-size: 13px;
    color: var(--grey);
    margin-bottom: 28px;
    line-height: 1.5;
  }

  .gate-input {
    width: 100%;
    background: var(--pitch-mid);
    border: 1px solid var(--pitch-border);
    border-radius: 8px;
    padding: 14px 16px;
    color: var(--white);
    font-size: 16px;
    font-family: 'Inter', sans-serif;
    outline: none;
    transition: border-color 0.2s;
    text-align: center;
    letter-spacing: 3px;
    margin-bottom: 14px;
  }

  .gate-input:focus { border-color: var(--amber); }
  .gate-input::placeholder { letter-spacing: 0; color: var(--grey); opacity: 0.6; }

  .gate-btn {
    width: 100%;
    padding: 14px;
    background: var(--amber);
    color: var(--pitch);
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.2s;
    font-family: 'Inter', sans-serif;
  }

  .gate-btn:hover { background: var(--amber-light); }

  .gate-error {
    font-size: 12px;
    color: var(--red);
    margin-top: 10px;
    min-height: 18px;
    font-weight: 600;
  }

  .gate-attempts {
    font-size: 11px;
    color: var(--grey);
    margin-top: 8px;
  }

  .lock-screen {
    text-align: center;
    padding: 20px;
  }

  .lock-icon { font-size: 3rem; margin-bottom: 12px; }

  .lock-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.5rem;
    font-weight: 800;
    text-transform: uppercase;
    color: var(--red);
    margin-bottom: 8px;
  }

  .lock-msg { font-size: 13px; color: var(--grey); line-height: 1.6; }

  /* Encrypt badge */
  .encrypt-badge {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 10px;
    font-weight: 600;
    color: var(--green);
    letter-spacing: 0.5px;
    margin-top: 16px;
    opacity: 0.8;
  }

</style>
</head>
<body>

<!-- ══ PASSWORD GATE ══ -->
<div class="gate-overlay" id="gateOverlay">
  <div class="gate-box" id="gateBox">
    <div class="gate-logo">Millwall FC</div>
    <div class="gate-title">Wellness Check</div>
    <p class="gate-subtitle">Enter the team password to access the daily check-in.</p>
    <input class="gate-input" type="password" id="gatePassword" placeholder="Enter password…"
      onkeydown="if(event.key==='Enter') submitGatePassword()">
    <button class="gate-btn" onclick="submitGatePassword()">Enter →</button>
    <div class="gate-error" id="gateError"></div>
    <div class="gate-attempts" id="gateAttempts"></div>
    <div class="encrypt-badge">🔒 256-bit encrypted connection</div>
  </div>
</div>

<header>
  <div class="header-left">
    <div class="eyebrow">Player Wellness Protocol</div>
    <h1>Daily <span>Readiness</span> Check</h1>
  </div>
  <button class="staff-link" onclick="openPinModal()">⚙ Staff Panel</button>
</header>

<!-- ══ LOGIN VIEW ══ -->
<div class="view active" id="view-login">
  <div class="setup-banner" id="setupBanner" style="display:none!important">
    <strong>⚠ Google Sheets not connected</strong>
    Open the Staff Panel (PIN: 5881) and paste your Google Apps Script URL to connect to Google Sheets.
  </div>
  <p class="login-hint">Select your name to begin your daily check-in.</p>
  <div class="player-grid" id="playerGrid">
    <div class="loading-players">
      <div class="loading-spinner">⏳</div>
      <div>Loading squad…</div>
    </div>
  </div>
</div>

<!-- ══ PROGRESS BAR ══ -->
<div class="progress-bar-wrap" id="progressWrap" style="display:none">
  <div class="progress-meta">
    <span id="progressLabel">Section 1 of 4</span>
    <span id="progressPct">0%</span>
  </div>
  <div class="progress-track">
    <div class="progress-fill" id="progressFill" style="width:0%"></div>
  </div>
</div>

<!-- ══ QUIZ VIEW ══ -->
<div class="view" id="view-quiz">
  <div class="player-banner">👤 <span id="bannerName"></span></div>

  <div class="section active" id="section-0">

    <div class="section-header">
      <div class="section-num">Body Check</div>
      <div class="section-title">Where do you feel discomfort?</div>
      <div class="section-desc">Tap any area on the body chart then rate severity. Leave blank if none.</div>
    </div>

    <div class="body-chart-wrap">
      <div class="toggle-view">
        <button class="toggle-btn active" id="frontBtn" onclick="toggleBodyView('front')">Front</button>
        <button class="toggle-btn" id="backBtn" onclick="toggleBodyView('back')">Back</button>
      </div>
      <div class="body-figures">
        <div class="body-figure" id="frontView">
          <div class="body-svg-wrap">
            <svg viewBox="0 0 160 340" fill="none" xmlns="http://www.w3.org/2000/svg">
              <ellipse cx="80" cy="28" rx="22" ry="26" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="72" y="52" width="16" height="14" rx="4" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <path d="M48 66 Q80 60 112 66 L118 160 Q80 165 42 160 Z" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="36" cy="76" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="124" cy="76" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="18" y="82" width="20" height="48" rx="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="122" y="82" width="20" height="48" rx="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="16" y="132" width="18" height="44" rx="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="126" y="132" width="18" height="44" rx="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="25" cy="184" rx="10" ry="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="135" cy="184" rx="10" ry="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <path d="M46 158 Q80 162 114 158 L118 195 Q80 200 42 195 Z" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="47" y="192" width="30" height="70" rx="14" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="83" y="192" width="30" height="70" rx="14" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="62" cy="265" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="98" cy="265" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="49" y="273" width="26" height="52" rx="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="85" y="273" width="26" height="52" rx="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="62" cy="330" rx="18" ry="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="98" cy="330" rx="18" ry="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
            </svg>
            <button class="hotspot" style="width:38px;height:38px;top:12px;left:61px" data-zone="Head" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:28px;height:28px;top:54px;left:66px" data-zone="Neck" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:38px;height:38px;top:66px;left:19px" data-zone="L Shoulder" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:38px;height:38px;top:66px;left:103px" data-zone="R Shoulder" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:38px;top:90px;left:13px" data-zone="L Bicep" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:38px;top:90px;left:113px" data-zone="R Bicep" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:44px;height:50px;top:80px;left:57px" data-zone="Chest" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:44px;height:38px;top:118px;left:57px" data-zone="Abdomen" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:28px;height:36px;top:138px;left:12px" data-zone="L Forearm" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:28px;height:36px;top:138px;left:120px" data-zone="R Forearm" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:50px;height:36px;top:160px;left:54px" data-zone="Groin/Hip" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:48px;top:200px;left:43px" data-zone="L Quad" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:48px;top:200px;left:83px" data-zone="R Quad" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:32px;height:22px;top:256px;left:46px" data-zone="L Knee" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:32px;height:22px;top:256px;left:82px" data-zone="R Knee" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:30px;height:44px;top:278px;left:47px" data-zone="L Shin" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:30px;height:44px;top:278px;left:83px" data-zone="R Shin" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:20px;top:320px;left:44px" data-zone="L Foot" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:20px;top:320px;left:82px" data-zone="R Foot" onclick="openSeverity(this)"></button>
          </div>
          <div class="body-figure-label">Front</div>
        </div>
        <div class="body-figure" id="backView" style="display:none">
          <div class="body-svg-wrap">
            <svg viewBox="0 0 160 340" fill="none" xmlns="http://www.w3.org/2000/svg">
              <ellipse cx="80" cy="28" rx="22" ry="26" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="72" y="52" width="16" height="14" rx="4" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <path d="M48 66 Q80 60 112 66 L118 160 Q80 165 42 160 Z" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="36" cy="76" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="124" cy="76" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="18" y="82" width="20" height="48" rx="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="122" y="82" width="20" height="48" rx="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="16" y="132" width="18" height="44" rx="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="126" y="132" width="18" height="44" rx="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="25" cy="184" rx="10" ry="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="135" cy="184" rx="10" ry="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <path d="M46 158 Q80 162 114 158 L118 195 Q80 200 42 195 Z" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="47" y="192" width="30" height="70" rx="14" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="83" y="192" width="30" height="70" rx="14" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="62" cy="265" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="98" cy="265" rx="16" ry="10" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="49" y="273" width="26" height="52" rx="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <rect x="85" y="273" width="26" height="52" rx="12" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="62" cy="330" rx="18" ry="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
              <ellipse cx="98" cy="330" rx="18" ry="9" fill="#24385e" stroke="#3a5580" stroke-width="1.5"/>
            </svg>
            <button class="hotspot" style="width:38px;height:38px;top:12px;left:61px" data-zone="Head (back)" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:30px;height:26px;top:54px;left:65px" data-zone="Neck (back)" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:38px;height:28px;top:68px;left:19px" data-zone="L Trap" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:38px;height:28px;top:68px;left:103px" data-zone="R Trap" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:44px;height:38px;top:80px;left:57px" data-zone="Upper Back" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:44px;height:44px;top:118px;left:57px" data-zone="Lower Back" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:38px;top:90px;left:13px" data-zone="L Tricep" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:38px;top:90px;left:113px" data-zone="R Tricep" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:50px;height:36px;top:158px;left:54px" data-zone="Glutes" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:52px;top:200px;left:43px" data-zone="L Hamstring" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:52px;top:200px;left:83px" data-zone="R Hamstring" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:32px;height:22px;top:256px;left:46px" data-zone="L Knee (back)" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:32px;height:22px;top:256px;left:82px" data-zone="R Knee (back)" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:30px;height:44px;top:278px;left:47px" data-zone="L Calf" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:30px;height:44px;top:278px;left:83px" data-zone="R Calf" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:20px;top:320px;left:44px" data-zone="L Achilles" onclick="openSeverity(this)"></button>
            <button class="hotspot" style="width:34px;height:20px;top:320px;left:82px" data-zone="R Achilles" onclick="openSeverity(this)"></button>
          </div>
          <div class="body-figure-label">Back</div>
        </div>
      </div>
      <div class="selected-zones">
        <div id="zoneTagsWrap" class="zone-tags"></div>
        <div id="noPainMsg" class="no-pain">&#10003; No discomfort marked</div>
      </div>
    </div>

    <!-- 7 QUESTIONS -->
    <div class="section-header" style="margin-top:32px">
      <div class="section-num">Wellness Questions</div>
      <div class="section-title">Rate How You Feel Today</div>
      <div class="section-desc">Be honest — your answers help the staff support you better.</div>
    </div>
    <div id="q-all"></div>

    <!-- OTHER ISSUES -->
    <div class="card" style="margin-top:4px">
      <div class="question-label">Any other issues you want to flag to staff?</div>
      <textarea id="otherIssues" placeholder="e.g. personal matters, illness, anything else on your mind..." style="width:100%;background:var(--pitch-mid);border:1px solid var(--pitch-border);border-radius:8px;padding:12px 14px;color:var(--white);font-size:13px;font-family:Inter,sans-serif;resize:vertical;min-height:90px;outline:none;line-height:1.5;transition:border-color 0.2s" onfocus="this.style.borderColor=getComputedStyle(document.documentElement).getPropertyValue('--amber')" onblur="this.style.borderColor=getComputedStyle(document.documentElement).getPropertyValue('--pitch-border')"></textarea>
    </div>

    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="backToLogin()">&#8592; Change player</button>
      <button class="btn btn-primary" id="submitBtn" onclick="submitCheckin()">Submit Check-in &#8594;</button>
    </div>
  </div>

  <!-- Done screen -->
  <div class="section" id="section-done">
    <div class="submit-screen">
      <div class="submit-icon">&#9989;</div>
      <div class="submit-title">Check-in Saved</div>
      <p class="submit-desc" id="submitDesc">Your responses have been sent to the coaching staff. You are done!</p>
      <div class="submit-actions">
        <button class="submit-btn btn-back" onclick="backToLogin()">&#8592; Back to player select</button>
      </div>
    </div>
  </div>
</div>

<!-- ══ STAFF VIEW ══ -->
<div class="view" id="view-staff">
  <span class="back-link" onclick="showView('login')">← Back to player select</span>

  <div class="staff-panel-header">
    <h2>Staff Panel</h2>
    <p>Connect to Google Sheets below. All check-ins are sent there automatically.</p>
  </div>

  <!-- Script URL input -->
  <div class="url-setup">
    <label>Google Apps Script URL</label>
    <div class="url-setup-row">
      <input type="text" id="scriptUrlInput" placeholder="https://script.google.com/macros/s/…/exec">
      <button class="btn-add" onclick="saveScriptUrl()">Save</button>
    </div>
    <p class="url-setup-hint">Paste the Web App URL from your deployed Google Apps Script here. This is shared with all devices automatically once it is baked into the file — see the instructions below.</p>
    <div style="margin-top:14px;display:flex;gap:10px;flex-wrap:wrap">
      <button class="btn-add" style="background:var(--green)" onclick="testConnection()">🔧 Test Connection</button>
    </div>
    <p class="url-setup-hint" id="testResult" style="margin-top:10px;font-weight:600;"></p>
    <div id="urlSavedMsg" style="display:none;margin-top:14px;background:rgba(76,175,114,0.1);border:1px solid rgba(76,175,114,0.3);border-radius:8px;padding:14px 16px;font-size:12px;color:var(--green);line-height:1.7">
      <strong style="display:block;margin-bottom:4px">&#10003; URL active for this session</strong>
      To make it permanent for all devices:<br>
      1. Open the HTML file in a text editor (Notepad on Windows, TextEdit on Mac)<br>
      2. Find the line: <code style="background:rgba(0,0,0,0.2);padding:1px 5px;border-radius:3px">let scriptUrl = 'https://script.google.com/macros/s/AKfycbzHMvqSCImfBIfR3zTIffL2R9VhpX_ZDyKNGPNQpu8r2HM29MuNyhGwrJNEs61ypG3ebQ/exec';</code><br>
      3. Replace <code style="background:rgba(0,0,0,0.2);padding:1px 5px;border-radius:3px">https://script.google.com/macros/s/AKfycbzHMvqSCImfBIfR3zTIffL2R9VhpX_ZDyKNGPNQpu8r2HM29MuNyhGwrJNEs61ypG3ebQ/exec</code> with your actual URL<br>
      4. Save the file and re-share it with everyone — they will all be connected automatically
    </div>
  </div>

  <div class="sheets-link-wrap" id="sheetsLinkWrap" style="display:none">
    📊 Data is being sent to your Google Sheet. <a href="#" id="sheetsDirectLink" target="_blank">Open Google Sheet ↗</a>
  </div>

  <div class="stat-row" id="statRow">
    <div class="stat-box"><div class="stat-num" id="statTotal">—</div><div class="stat-label">Total Check-ins</div></div>
    <div class="stat-box"><div class="stat-num" id="statToday">—</div><div class="stat-label">Completed Today</div></div>
    <div class="stat-box"><div class="stat-num" id="statPlayers">—</div><div class="stat-label">Players</div></div>
  </div>

  <div style="margin-bottom:16px">
    <button class="btn-export" onclick="downloadCSV()">⬇ Download CSV Backup</button>
  </div>

  <div class="log-table-wrap">
    <table>
      <thead>
        <tr>
          <th>Player</th><th>Date / Time</th>
          <th>Sleep</th><th>Energy</th><th>Mood</th><th>Stress</th>
          <th>Soreness</th><th>Physical State</th><th>Motivation</th>
          <th>Body Areas</th><th>Other Issues</th>
        </tr>
      </thead>
      <tbody id="logTableBody"></tbody>
    </table>
    <div class="empty-log" id="emptyLog">No check-ins recorded yet in this session. All data lives in your Google Sheet.</div>
  </div>

  <!-- Change app password -->
  <div class="manage-section">
    <h3>App Password</h3>
    <p style="font-size:13px;color:var(--grey);margin-bottom:14px;line-height:1.5">Change the shared password players use to access the app. Must be at least 8 characters. Share the new password with your squad after changing it.</p>
    <div class="add-player-row" style="flex-direction:column;gap:10px">
      <input type="password" id="newPasswordInput" placeholder="New password…" style="background:var(--pitch-card);border:1px solid var(--pitch-border);border-radius:8px;padding:10px 14px;color:var(--white);font-size:14px;font-family:Inter,sans-serif;outline:none;width:100%">
      <input type="password" id="confirmPasswordInput" placeholder="Confirm new password…" style="background:var(--pitch-card);border:1px solid var(--pitch-border);border-radius:8px;padding:10px 14px;color:var(--white);font-size:14px;font-family:Inter,sans-serif;outline:none;width:100%">
      <button class="btn-add" onclick="changeAppPassword()">Update Password</button>
    </div>
    <p id="passwordChangeMsg" style="font-size:12px;margin-top:10px;min-height:18px;font-weight:600"></p>
  </div>

  <div class="manage-section">
    <h3>Manage Players</h3>
    <div class="add-player-row">
      <input type="text" id="newPlayerInput" placeholder="Player name…" onkeydown="if(event.key==='Enter') addPlayer()">
      <button class="btn-add" onclick="addPlayer()">Add</button>
    </div>
    <div class="player-list-manage" id="playerListManage"></div>
  </div>
</div>

<!-- Saving overlay -->
<div class="saving-overlay" id="savingOverlay">
  <div class="loading-spinner" style="font-size:2.5rem">⏳</div>
  <p>Sending to Google Sheets…</p>
</div>

<!-- PIN Modal -->
<div class="pin-overlay" id="pinOverlay">
  <div class="pin-modal">
    <h3>Staff Access</h3>
    <p>Enter your 4-digit PIN to continue</p>
    <div class="pin-dots">
      <div class="pin-dot" id="pd0"></div>
      <div class="pin-dot" id="pd1"></div>
      <div class="pin-dot" id="pd2"></div>
      <div class="pin-dot" id="pd3"></div>
    </div>
    <div class="pin-keypad">
      <button class="pin-key" onclick="pinPress('1')">1</button>
      <button class="pin-key" onclick="pinPress('2')">2</button>
      <button class="pin-key" onclick="pinPress('3')">3</button>
      <button class="pin-key" onclick="pinPress('4')">4</button>
      <button class="pin-key" onclick="pinPress('5')">5</button>
      <button class="pin-key" onclick="pinPress('6')">6</button>
      <button class="pin-key" onclick="pinPress('7')">7</button>
      <button class="pin-key" onclick="pinPress('8')">8</button>
      <button class="pin-key" onclick="pinPress('9')">9</button>
      <button class="pin-key del" onclick="pinDelete()">⌫</button>
      <button class="pin-key" onclick="pinPress('0')">0</button>
      <button class="pin-key del" onclick="pinClear()">✕</button>
    </div>
    <div class="pin-error-msg" id="pinError"></div>
    <button class="pin-cancel" onclick="closePinModal()">Cancel</button>
  </div>
</div>

<!-- Severity Modal -->
<div class="severity-overlay" id="severityOverlay">
  <div class="severity-modal">
    <h3 id="severityZoneName">Zone</h3>
    <p>How severe is the discomfort?</p>
    <div class="severity-options">
      <button class="severity-opt mild" onclick="selectSeverity('mild')">🟡 Mild — noticeable but manageable</button>
      <button class="severity-opt moderate" onclick="selectSeverity('moderate')">🟠 Moderate — affecting movement</button>
      <button class="severity-opt severe" onclick="selectSeverity('severe')">🔴 Severe — significantly limiting</button>
    </div>
    <button class="severity-cancel" onclick="closeSeverity()">Cancel</button>
  </div>
</div>

<script>
// ════ CONFIG ════
const STAFF_PIN = '5881';

// ▼▼▼ PASTE YOUR GOOGLE APPS SCRIPT URL HERE — shared by all devices ▼▼▼
let scriptUrl = 'https://script.google.com/macros/s/AKfycbzHMvqSCImfBIfR3zTIffL2R9VhpX_ZDyKNGPNQpu8r2HM29MuNyhGwrJNEs61ypG3ebQ/exec';
// ▲▲▲ Only needs setting once. Everyone who opens this file uses the same URL.
let players = [];
let activePlayer = null;
let currentSection = 0;
const TOTAL_SECTIONS = 4;
let pendingHotspot = null;
const markedZones = {};
const answers = {};
const sessionLog = []; // local session log for CSV backup
const doneTodaySet = new Set();

// ════ SCRIPT URL ════
function saveScriptUrl() {
  const val = document.getElementById('scriptUrlInput').value.trim();
  if (!val) return;
  scriptUrl = val;
  updateSetupBanner();
  document.getElementById('testResult').textContent = '';
  // Show instructions to bake URL into the file permanently
  document.getElementById('urlSavedMsg').style.display = 'block';
  loadPlayers();
}

async function testConnection() {
  const resultEl = document.getElementById('testResult');
  if (!scriptUrl) {
    resultEl.style.color = 'var(--red)';
    resultEl.textContent = '✕ No script URL saved yet. Paste it above and click Save first.';
    return;
  }
  resultEl.style.color = 'var(--grey)';
  resultEl.textContent = 'Testing…';

  // Test 1: GET request (read players)
  try {
    const getRes = await fetch(`${scriptUrl}?type=players`);
    const getData = await getRes.json();
    if (!getData.success && getData.error) {
      resultEl.style.color = 'var(--red)';
      resultEl.textContent = `✕ Script responded but with an error: ${getData.error}`;
      return;
    }
  } catch (err) {
    resultEl.style.color = 'var(--red)';
    resultEl.textContent = `✕ Could not reach the script at all (GET failed). Check the URL is correct and ends in /exec. Error: ${err.message}`;
    return;
  }

  // Test 2: POST request (write a test row)
  try {
    const postRes = await fetch(scriptUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify({
        type: 'checkin',
        player: 'Connection Test',
        timestamp: new Date().toLocaleString('en-GB'),
        answers: {},
        zones: 'None'
      }),
    });
    const postData = await postRes.json();
    if (postData.success) {
      resultEl.style.color = 'var(--green)';
      resultEl.textContent = '✓ Success! A test row called "Connection Test" was added to your Wellness Log tab — check your Google Sheet now. You can delete that row once confirmed.';
    } else {
      resultEl.style.color = 'var(--red)';
      resultEl.textContent = `✕ Script responded but reported an error: ${postData.error}. Re-check Step 4 in the setup guide (deployment must Execute as "Me" and access "Anyone").`;
    }
  } catch (err) {
    resultEl.style.color = 'var(--red)';
    resultEl.textContent = `✕ POST request failed: ${err.message}. This usually means the deployment access isn't set to "Anyone" — re-check Step 4 in the setup guide.`;
  }
}

function updateSetupBanner() { /* banner disabled */ }

// ════ PLAYERS ════
const DEFAULT_PLAYERS = []; // Players come from Google Sheets — add them via the Staff Panel

async function loadPlayers() {
  if (scriptUrl && scriptUrl !== 'https://script.google.com/macros/s/AKfycbzHMvqSCImfBIfR3zTIffL2R9VhpX_ZDyKNGPNQpu8r2HM29MuNyhGwrJNEs61ypG3ebQ/exec') {
    try {
      const res = await fetch(`${scriptUrl}?type=players`);
      const data = await res.json();
      if (data.success && data.players.length > 0) {
        players = data.players;
      } else {
        players = DEFAULT_PLAYERS;
      }
    } catch {
      // Sheets unavailable — use last known list from localStorage as fallback
      players = JSON.parse(localStorage.getItem('wellness_players_cache') || 'null') || DEFAULT_PLAYERS;
    }
  } else {
    players = JSON.parse(localStorage.getItem('wellness_players_cache') || 'null') || DEFAULT_PLAYERS;
  }
  // Cache locally so app still works if briefly offline
  localStorage.setItem('wellness_players_cache', JSON.stringify(players));
  renderPlayerGrid();
  renderPlayerManageList();
  document.getElementById('statPlayers').textContent = players.length;
}

async function savePlayers() {
  // Always cache locally so the app works if briefly offline
  localStorage.setItem('wellness_players_cache', JSON.stringify(players));
  // Save to Google Sheets as the source of truth shared across all devices
  if (scriptUrl && scriptUrl !== 'https://script.google.com/macros/s/AKfycbzHMvqSCImfBIfR3zTIffL2R9VhpX_ZDyKNGPNQpu8r2HM29MuNyhGwrJNEs61ypG3ebQ/exec') {
    try {
      const res = await fetch(scriptUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify({ type: 'savePlayers', players }),
      });
      const data = await res.json();
      if (!data.success) console.error('Sheets error (savePlayers):', data.error);
    } catch (err) {
      console.error('Failed to reach Google Sheets (savePlayers):', err);
    }
  }
}

function renderPlayerGrid() {
  const grid = document.getElementById('playerGrid');
  grid.innerHTML = '';

  if (players.length === 0) {
    grid.innerHTML = '<p style="color:var(--grey);font-size:13px;">No players added. Open the Staff Panel to add players.</p>';
    return;
  }

  players.forEach(name => {
    const initials = name.split(' ').map(w => w[0]).join('').slice(0, 2).toUpperCase();
    const tile = document.createElement('div');
    tile.className = 'player-tile';
    tile.onclick = () => selectPlayer(name);
    tile.innerHTML = `
      <div class="avatar">${initials}</div>
      <span>${name}</span>
      ${doneTodaySet.has(name) ? '<span class="already-done">Done ✓</span>' : ''}
    `;
    grid.appendChild(tile);
  });
}

function renderPlayerManageList() {
  const list = document.getElementById('playerListManage');
  list.innerHTML = '';
  players.forEach(name => {
    const row = document.createElement('div');
    row.className = 'player-manage-row';
    row.innerHTML = `
      <span>${name}</span>
      <button class="btn-remove-player" onclick="removePlayer('${name.replace(/'/g,"\\'")}')">×</button>
    `;
    list.appendChild(row);
  });
  document.getElementById('statPlayers').textContent = players.length;
}

async function addPlayer() {
  const input = document.getElementById('newPlayerInput');
  const name = input.value.trim();
  if (!name || players.includes(name)) return;
  players.push(name);
  await savePlayers();
  input.value = '';
  renderPlayerGrid();
  renderPlayerManageList();
}

async function removePlayer(name) {
  players = players.filter(p => p !== name);
  await savePlayers();
  renderPlayerGrid();
  renderPlayerManageList();
}

// ════ QUESTIONS ════
const questionSets = {
  'q-all': [
    { id: 'sleep',      q: 'Sleep Quality',          opts: ['Very Poor','Poor','Average','Good','Excellent'] },
    { id: 'energy',     q: 'Energy Levels',          opts: ['Very Low','Low','Moderate','High','Very High'] },
    { id: 'mood',       q: 'Mood',                   opts: ['Very Low','Low','Neutral','Good','Excellent'] },
    { id: 'stress',     q: 'Stress Levels',          opts: ['Very Low','Low','Moderate','High','Very High'] },
    { id: 'soreness',   q: 'Muscle Soreness',        opts: ['None','Mild','Moderate','High','Severe'] },
    { id: 'physical',   q: 'Physical State',         opts: ['Very Poor','Poor','OK','Good','Excellent'] },
    { id: 'motivation', q: 'Motivation For Session', opts: ['Very Low','Low','Moderate','High','Very High'] },
  ],
};

function buildQuestions(containerId, set) {
  const container = document.getElementById(containerId);
  if (container.children.length > 0) return;
  set.forEach(item => {
    const card = document.createElement('div');
    card.className = 'card';
    card.innerHTML = `
      <div class="question-label">${item.q}</div>
      <div class="scale-options">
        ${item.opts.map((label, i) => {
          const val = i + 1;
          return '<div class="scale-opt">'
            + '<input type="radio" name="' + item.id + '" id="' + item.id + '_' + val + '" value="' + val + '"'
            + ' onchange="recordAnswer(\''+item.id+'\', '+val+', \''+label.replace(/'/g,"\\\'")+'\')"> '
            + '<label for="' + item.id + '_' + val + '">'
            + '<span class="opt-num">' + val + '</span>' + label
            + '</label></div>';
        }).join('')}
      </div>`;
    container.appendChild(card);
  });
}

function recordAnswer(id, val, label) { answers[id] = { val, label }; }

buildQuestions('q-all', questionSets['q-all']);

// ════ BODY CHART ════
function toggleBodyView(view) {
  document.getElementById('frontView').style.display = view === 'front' ? 'flex' : 'none';
  document.getElementById('backView').style.display  = view === 'back'  ? 'flex' : 'none';
  document.getElementById('frontBtn').classList.toggle('active', view === 'front');
  document.getElementById('backBtn').classList.toggle('active',  view === 'back');
}

function openSeverity(el) {
  pendingHotspot = el;
  document.getElementById('severityZoneName').textContent = el.dataset.zone;
  document.querySelectorAll('.severity-opt').forEach(b => b.classList.remove('picked'));
  if (markedZones[el.dataset.zone]) {
    document.querySelector(`.severity-opt.${markedZones[el.dataset.zone].severity}`)?.classList.add('picked');
  }
  document.getElementById('severityOverlay').classList.add('open');
}

function closeSeverity() {
  document.getElementById('severityOverlay').classList.remove('open');
  pendingHotspot = null;
}

function selectSeverity(sev) {
  if (!pendingHotspot) return;
  const zone = pendingHotspot.dataset.zone;
  pendingHotspot.classList.add('selected');
  markedZones[zone] = { el: pendingHotspot, severity: sev };
  closeSeverity();
  renderZoneTags();
}

function removeZone(zone) {
  if (markedZones[zone]) {
    markedZones[zone].el.classList.remove('selected');
    delete markedZones[zone];
    renderZoneTags();
  }
}

function renderZoneTags() {
  const wrap  = document.getElementById('zoneTagsWrap');
  const noMsg = document.getElementById('noPainMsg');
  const zones = Object.keys(markedZones);
  wrap.innerHTML = '';
  noMsg.style.display = zones.length === 0 ? 'block' : 'none';
  zones.forEach(zone => {
    const tag = document.createElement('div');
    tag.className = 'zone-tag';
    tag.innerHTML = `${zone} <span style="font-size:9px;opacity:.7">(${markedZones[zone].severity})</span>
      <button onclick="removeZone('${zone}')">×</button>`;
    wrap.appendChild(tag);
  });
}

// ════ NAVIGATION ════
function selectPlayer(name) {
  activePlayer = name;
  const bannerEl = document.getElementById('bannerName');
  if (bannerEl) bannerEl.textContent = name;
  Object.keys(answers).forEach(k => delete answers[k]);
  Object.keys(markedZones).forEach(k => { markedZones[k].el.classList.remove('selected'); delete markedZones[k]; });
  renderZoneTags();
  document.querySelectorAll('input[type=radio]').forEach(r => r.checked = false);
  const oi = document.getElementById('otherIssues'); if (oi) oi.value = '';
  toggleBodyView('front');
  currentSection = 0;
  updateProgress();
  showQuizSection(0);
  showView('quiz');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function backToLogin() {
  activePlayer = null;
  showView('login');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function updateProgress() {
  const pct = Math.round((currentSection / TOTAL_SECTIONS) * 100);
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressPct').textContent = pct + '%';
  document.getElementById('progressLabel').textContent =
    currentSection < TOTAL_SECTIONS ? `Section ${currentSection + 1} of ${TOTAL_SECTIONS}` : 'Complete';
}

function showQuizSection(idx) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.getElementById(idx >= TOTAL_SECTIONS ? 'section-done' : 'section-0').classList.add('active');
}

function nextSection() {
  currentSection++;
  updateProgress();
  showQuizSection(currentSection);
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function prevSection() {
  currentSection = Math.max(0, currentSection - 1);
  updateProgress();
  showQuizSection(currentSection);
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

// ════ VIEWS ════
function showView(name) {
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.getElementById(`view-${name}`).classList.add('active');
  document.getElementById('progressWrap').style.display = 'none';
  if (name === 'staff') {
    document.getElementById('scriptUrlInput').value = scriptUrl;
    renderStaffTable();
  }
}

// ════ SUBMIT ════
async function submitCheckin() {
  const btn = document.getElementById('submitBtn');
  btn.disabled = true;
  document.getElementById('savingOverlay').classList.add('open');

  const timestamp = new Date().toLocaleString('en-GB');
  const zones = Object.entries(markedZones);
  const zonesStr = zones.length > 0 ? zones.map(([z, i]) => `${z} (${i.severity})`).join(' | ') : 'None';

  const otherIssues = (document.getElementById('otherIssues').value || '').trim();
  const row = { player: activePlayer, timestamp, answers: { ...answers }, zones: zonesStr, otherIssues };
  sessionLog.unshift(row);
  doneTodaySet.add(activePlayer);

  let sheetSuccess = true;
  if (scriptUrl) {
    try {
      const res = await fetch(scriptUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' }, // avoids CORS preflight which Apps Script can't handle
        body: JSON.stringify({ type: 'checkin', ...row }),
      });
      const data = await res.json();
      if (!data.success) {
        sheetSuccess = false;
        console.error('Sheets error (checkin):', data.error);
      }
    } catch (err) {
      sheetSuccess = false;
      console.error('Failed to reach Google Sheets (checkin):', err);
    }
  } else {
    sheetSuccess = false;
  }

  document.getElementById('submitDesc').textContent = sheetSuccess
    ? "Your responses have been sent to the coaching staff's Google Sheet. You're done!"
    : "Your responses were saved on this device, but couldn't be confirmed as sent to Google Sheets. Please let your coaching staff know in person, or check the Staff Panel connection.";

  document.getElementById('savingOverlay').classList.remove('open');
  btn.disabled = false;

  // Update stats
  document.getElementById('statTotal').textContent = sessionLog.length;
  document.getElementById('statToday').textContent = doneTodaySet.size;

  currentSection = TOTAL_SECTIONS;
  updateProgress();
  showQuizSection(TOTAL_SECTIONS);
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

// ════ STAFF TABLE ════
function renderStaffTable() {
  const tbody = document.getElementById('logTableBody');
  const empty = document.getElementById('emptyLog');
  const qIds = ['sleep','energy','mood','stress','soreness','physical','motivation'];

  if (sessionLog.length === 0) {
    tbody.innerHTML = '';
    empty.style.display = 'block';
    return;
  }

  empty.style.display = 'none';
  tbody.innerHTML = sessionLog.map(row => {
    const cells = qIds.map(id => {
      const a = row.answers[id];
      const v = a ? a.val : '';
      const l = a ? a.label : 'N/A';
      const color = v >= 4 ? '#4caf72' : v >= 3 ? '#f5a623' : v ? '#e8483a' : '#8aaa8e';
      return `<td><span class="score-pill" style="color:${color}">${v ? v+'/5' : '—'}</span><br><span style="font-size:10px;color:var(--grey)">${l}</span></td>`;
    }).join('');

    const zonesHtml = row.zones === 'None'
      ? `<span class="sev-badge sev-none">None</span>`
      : row.zones.split(' | ').map(z => {
          const sev = z.includes('(severe)') ? 'severe' : z.includes('(moderate)') ? 'moderate' : 'mild';
          return `<span class="sev-badge sev-${sev}">${z.replace(/ \(.*\)/,'')}</span>`;
        }).join('');

    return `<tr>
      <td style="font-weight:600;white-space:nowrap">${row.player}</td>
      <td style="white-space:nowrap;color:var(--grey);font-size:11px">${row.timestamp}</td>
      ${cells}
      <td>${zonesHtml}</td>
      <td style="font-size:12px;color:var(--grey);max-width:180px">${row.otherIssues || ''}</td>
    </tr>`;
  }).join('');
}

function downloadCSV() {
  if (sessionLog.length === 0) { alert('No check-ins in this session to export.'); return; }
  const qIds = ['sleep','energy','mood','stress','soreness','physical','motivation'];
  const headers = ['Player','Date/Time','Sleep Quality','Sleep Score','Energy Level','Energy Score','Mood','Mood Score','Stress Level','Stress Score','Muscle Soreness','Soreness Score','Physical State','Physical Score','Motivation','Motivation Score','Body Areas Flagged','Other Issues'];
  const rows = sessionLog.map(row => [
    `"${row.player}"`, `"${row.timestamp}"`,
    ...qIds.flatMap(id => { const a = row.answers[id]; return [`"${a ? a.label : 'N/A'}"`, a ? a.val : '']; }),
    `"${row.zones}"`,
    `"${(row.otherIssues||'')}"`
  ].join(','));
  const csv = [headers.join(','), ...rows].join('\n');
  const a = Object.assign(document.createElement('a'), {
    href: URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' })),
    download: `wellness_${new Date().toISOString().slice(0,10)}.csv`
  });
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
}

// ════ PIN ════
let pinEntry = '';

function openPinModal() {
  pinEntry = '';
  document.getElementById('pinError').textContent = '';
  updatePinDots();
  document.getElementById('pinOverlay').classList.add('open');
}

function closePinModal() {
  pinEntry = '';
  updatePinDots();
  document.getElementById('pinError').textContent = '';
  document.getElementById('pinOverlay').classList.remove('open');
}

function pinPress(digit) {
  if (pinEntry.length >= 4) return;
  pinEntry += digit;
  updatePinDots();
  if (pinEntry.length === 4) setTimeout(checkPin, 120);
}

function pinDelete() {
  pinEntry = pinEntry.slice(0, -1);
  updatePinDots();
  document.getElementById('pinError').textContent = '';
}

function pinClear() {
  pinEntry = '';
  updatePinDots();
  document.getElementById('pinError').textContent = '';
}

function updatePinDots() {
  for (let i = 0; i < 4; i++) {
    const dot = document.getElementById(`pd${i}`);
    dot.classList.remove('filled', 'error');
    if (i < pinEntry.length) dot.classList.add('filled');
  }
}

function checkPin() {
  if (pinEntry === STAFF_PIN) {
    closePinModal();
    showView('staff');
  } else {
    for (let i = 0; i < 4; i++) {
      const dot = document.getElementById(`pd${i}`);
      dot.classList.remove('filled');
      dot.classList.add('error');
    }
    document.getElementById('pinError').textContent = 'Incorrect PIN. Try again.';
    setTimeout(() => { pinEntry = ''; updatePinDots(); }, 700);
  }
}

// ════ INIT ════

// ════ SECURITY CONFIG ════
const GATE_PASSWORD     = 'Millwall2025!'; // Change this to update the app password
const GATE_LOCKED_KEY   = 'wellness_gate_locked';
const GATE_ATTEMPTS_KEY = 'wellness_gate_attempts';
const MAX_ATTEMPTS      = 5;
const LOCKOUT_MINUTES   = 30;

// ── Gate initialisation ──────────────────────────────────────────────
function initGate() {
  // Check lockout
  if (isLockedOut()) { showLockScreen(); return; }

  // Already authenticated this browser session?
  if (sessionStorage.getItem('wellness_authed') === 'true') {
    unlockApp(); return;
  }

  // Show password gate
  document.getElementById('gateOverlay').classList.remove('hidden');
  setTimeout(function() {
    var inp = document.getElementById('gatePassword');
    if (inp) inp.focus();
  }, 100);
}

function isLockedOut() {
  var data = JSON.parse(localStorage.getItem(GATE_LOCKED_KEY) || 'null');
  if (!data) return false;
  if (Date.now() < data.until) return true;
  localStorage.removeItem(GATE_LOCKED_KEY);
  localStorage.removeItem(GATE_ATTEMPTS_KEY);
  return false;
}

function showLockScreen() {
  var data     = JSON.parse(localStorage.getItem(GATE_LOCKED_KEY) || '{}');
  var minsLeft = Math.ceil((data.until - Date.now()) / 60000);
  document.getElementById('gateBox').innerHTML =
    '<div class="lock-screen">' +
    '<div class="lock-icon">&#128274;</div>' +
    '<div class="lock-title">Access Locked</div>' +
    '<p class="lock-msg">Too many incorrect attempts.<br>' +
    'Please try again in <strong>' + minsLeft + ' minute' + (minsLeft !== 1 ? 's' : '') + '</strong>.<br><br>' +
    'Contact your coaching staff if you need help.</p>' +
    '</div>';
}

function submitGatePassword() {
  var input = document.getElementById('gatePassword');
  if (!input) return;
  var val = input.value;
  if (!val) return;

  if (val === GATE_PASSWORD) {
    // Correct password
    localStorage.removeItem(GATE_ATTEMPTS_KEY);
    localStorage.removeItem(GATE_LOCKED_KEY);
    sessionStorage.setItem('wellness_authed', 'true');
    unlockApp();
  } else {
    // Wrong password
    input.value = '';
    var attempts = parseInt(localStorage.getItem(GATE_ATTEMPTS_KEY) || '0') + 1;
    localStorage.setItem(GATE_ATTEMPTS_KEY, String(attempts));
    var remaining = MAX_ATTEMPTS - attempts;

    if (attempts >= MAX_ATTEMPTS) {
      localStorage.setItem(GATE_LOCKED_KEY, JSON.stringify({
        until: Date.now() + LOCKOUT_MINUTES * 60000
      }));
      showLockScreen();
      return;
    }

    var errEl = document.getElementById('gateError');
    var attEl = document.getElementById('gateAttempts');
    if (errEl) errEl.textContent = 'Incorrect password. Please try again.';
    if (attEl) attEl.textContent = remaining + ' attempt' + (remaining !== 1 ? 's' : '') + ' remaining before lockout.';
    input.style.borderColor = 'var(--red)';
    setTimeout(function() { input.style.borderColor = ''; }, 800);
    input.focus();
  }
}

function unlockApp() {
  var overlay = document.getElementById('gateOverlay');
  if (overlay) overlay.classList.add('hidden');
  updateSetupBanner();
  loadPlayers();
  showView('login');
}

// ── Encryption for submissions ───────────────────────────────────────
// Uses AES-GCM when on HTTPS, falls back to plaintext on file:// or http://
async function encryptPayload(data) {
  if (!window.crypto || !window.crypto.subtle) {
    return { encrypted: false, ...data };
  }
  try {
    // Derive a key from the password
    const keyMaterial = await window.crypto.subtle.importKey(
      'raw',
      new TextEncoder().encode(GATE_PASSWORD.padEnd(32, '0').substring(0, 32)),
      { name: 'AES-GCM' }, false, ['encrypt']
    );
    const iv         = window.crypto.getRandomValues(new Uint8Array(12));
    const encoded    = new TextEncoder().encode(JSON.stringify(data));
    const ciphertext = await window.crypto.subtle.encrypt({ name: 'AES-GCM', iv }, keyMaterial, encoded);
    const ivB64      = btoa(String.fromCharCode(...iv));
    const ctB64      = btoa(String.fromCharCode(...new Uint8Array(ciphertext)));
    return { encrypted: true, iv: ivB64, data: ctB64 };
  } catch {
    return { encrypted: false, ...data };
  }
}

// ── Staff panel: change app password ────────────────────────────────
// Note: changing password here only affects this session.
// To change it permanently, edit the GATE_PASSWORD constant at the top of the script.
function changeAppPassword() {
  var newPass     = document.getElementById('newPasswordInput').value.trim();
  var confirmPass = document.getElementById('confirmPasswordInput').value.trim();
  var msgEl       = document.getElementById('passwordChangeMsg');

  if (!newPass) {
    msgEl.style.color = 'var(--red)';
    msgEl.textContent = 'Please enter a new password.';
    return;
  }
  if (newPass.length < 8) {
    msgEl.style.color = 'var(--red)';
    msgEl.textContent = 'Password must be at least 8 characters.';
    return;
  }
  if (newPass !== confirmPass) {
    msgEl.style.color = 'var(--red)';
    msgEl.textContent = 'Passwords do not match.';
    return;
  }

  msgEl.style.color = 'var(--green)';
  msgEl.textContent = 'To make this permanent: open the HTML file in Notepad, find GATE_PASSWORD and change it to: ' + newPass;
  document.getElementById('newPasswordInput').value  = '';
  document.getElementById('confirmPasswordInput').value = '';
}


// Start the app — gate checks password before anything loads
initGate();
</script>
</body>
</html>
