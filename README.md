<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>USA Trip Prep Checklist</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Instrument+Serif:ital@0;1&family=Instrument+Sans:wght@400;500&display=swap" rel="stylesheet">
<!-- Firebase SDK v9 compat — loaded before <script> so firebase global is available -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<style>
/* ── THEMES ── */
[data-theme="dark"] {
  --bg:#0e0d0b;--panel:#161410;--panel2:#1c1a16;--border:#2a2520;--border2:#342e27;
  --gold:#c9a84c;--gold-dim:#7a6530;--text:#f0ead8;--text2:#b0a898;--muted:#6b6358;
  --red:#d9534f;--red-bg:rgba(217,83,79,.12);--red-border:rgba(217,83,79,.28);
  --green:#4a9e6b;--green-bg:rgba(74,158,107,.12);
  --blue:#5a9fcf;--blue-bg:rgba(90,159,207,.15);--blue-border:rgba(90,159,207,.3);
  --modal-bg:rgba(0,0,0,.72);--input-bg:#1c1a16;--shadow:0 8px 32px rgba(0,0,0,.5);
  --check-tick:#0e0d0b;--cal-today:#c9a84c;--cal-today-text:#0e0d0b;
}
[data-theme="light"] {
  --bg:#f5f1ea;--panel:#fff;--panel2:#f0ece4;--border:#ddd8cc;--border2:#ccc7bb;
  --gold:#a07828;--gold-dim:#c4a050;--text:#1a1714;--text2:#4a4540;--muted:#8a8278;
  --red:#c0392b;--red-bg:rgba(192,57,43,.08);--red-border:rgba(192,57,43,.22);
  --green:#2d7a4f;--green-bg:rgba(45,122,79,.08);
  --blue:#2a6fa8;--blue-bg:rgba(42,111,168,.1);--blue-border:rgba(42,111,168,.28);
  --modal-bg:rgba(0,0,0,.4);--input-bg:#f8f5ef;--shadow:0 8px 32px rgba(0,0,0,.12);
  --check-tick:#fff;--cal-today:#a07828;--cal-today-text:#fff;
}
*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(--bg);color:var(--text);font-family:'Instrument Sans',sans-serif;min-height:100vh;padding-bottom:80px;transition:background .25s,color .25s;}

/* ── COVER ── */
.cover{position:relative;width:100%;height:340px;overflow:hidden;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.cover-canvas{position:absolute;inset:0;width:100%;height:100%;}
.cover-content{position:relative;z-index:2;text-align:center;padding:0 24px;}
.cover-eyebrow{font-size:10px;letter-spacing:.5em;text-transform:uppercase;color:rgba(255,255,255,.6);margin-bottom:10px;}
.cover-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(56px,15vw,116px);line-height:.85;color:#fff;text-shadow:0 2px 24px rgba(0,0,0,.5);letter-spacing:.04em;}
.cover-title .red{color:#BF0A30;}
.cover-title .blue-txt{color:#AABFE0;}
.cover-subtitle{font-family:'Instrument Serif',serif;font-style:italic;font-size:clamp(13px,3vw,22px);color:rgba(255,255,255,.82);margin-top:10px;text-shadow:0 2px 12px rgba(0,0,0,.35);}
.cover-pills{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-top:16px;}
.cover-pill{font-size:9px;letter-spacing:.2em;text-transform:uppercase;padding:4px 12px;border-radius:20px;border:1px solid rgba(255,255,255,.35);color:rgba(255,255,255,.85);backdrop-filter:blur(6px);background:rgba(255,255,255,.1);}
.cover-bottom{position:absolute;bottom:0;left:0;right:0;height:70px;background:linear-gradient(to top,var(--bg),transparent);z-index:3;}

/* ── HEADER ── */
header{padding:32px 32px 22px;border-bottom:1px solid var(--border);position:relative;overflow:hidden;}
header::before{content:'USA';font-family:'Bebas Neue',sans-serif;font-size:180px;color:rgba(191,10,48,.04);position:absolute;top:-10px;right:-10px;line-height:1;pointer-events:none;user-select:none;}
.header-top{display:flex;align-items:flex-start;justify-content:space-between;gap:12px;}
.header-tag{font-size:10px;letter-spacing:.4em;text-transform:uppercase;color:var(--gold);margin-bottom:8px;}
h1{font-family:'Bebas Neue',sans-serif;font-size:clamp(40px,8vw,78px);line-height:.9;color:var(--text);letter-spacing:.02em;}
h1 em{font-family:'Instrument Serif',serif;font-style:italic;color:var(--gold);}
.header-controls{display:flex;gap:7px;align-items:center;flex-shrink:0;padding-top:4px;flex-wrap:wrap;justify-content:flex-end;}
.icon-btn{width:36px;height:36px;border:1px solid var(--border);border-radius:7px;background:var(--panel2);color:var(--muted);cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:15px;transition:border-color .15s,color .15s;}
.icon-btn:hover{border-color:var(--gold);color:var(--gold);}
.currency-toggle{display:flex;border:1px solid var(--border);border-radius:7px;overflow:hidden;}
.currency-toggle button{padding:0 11px;height:36px;border:none;background:transparent;color:var(--muted);cursor:pointer;font-family:'Instrument Sans',sans-serif;font-size:13px;font-weight:500;transition:background .15s,color .15s;}
.currency-toggle button.active{background:var(--gold);color:var(--bg);}
.fx-widget{display:flex;align-items:center;border:1px solid var(--border);border-radius:7px;overflow:hidden;height:36px;background:var(--panel2);}
.fx-label{padding:0 7px;font-size:9px;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);white-space:nowrap;border-right:1px solid var(--border);height:100%;display:flex;align-items:center;}
.fx-input-wrap{display:flex;align-items:center;padding:0 7px;gap:3px;}
.fx-sym{font-size:12px;color:var(--muted);}
.fx-input{width:44px;border:none;background:transparent;color:var(--text);font-family:'Instrument Sans',sans-serif;font-size:13px;font-weight:500;outline:none;text-align:right;}
.fx-input:focus{color:var(--gold);}
.fx-note{font-size:9px;color:var(--muted);padding-right:5px;}
.header-meta{margin-top:16px;display:flex;gap:24px;flex-wrap:wrap;}
.meta-item{display:flex;flex-direction:column;gap:2px;}
.meta-label{font-size:9px;letter-spacing:.3em;text-transform:uppercase;color:var(--muted);}
.meta-value{font-size:12px;color:var(--text2);}

/* ── COUNTDOWN ── */
.countdown{margin:0 32px;padding:16px 0;border-bottom:1px solid var(--border);display:flex;gap:20px;align-items:center;flex-wrap:wrap;}
.countdown-block{display:flex;flex-direction:column;}
.countdown-label{font-size:9px;letter-spacing:.35em;text-transform:uppercase;color:var(--muted);}
.countdown-days{font-family:'Bebas Neue',sans-serif;font-size:48px;color:var(--gold);line-height:1;}
.countdown-sub{font-size:11px;color:var(--muted);margin-top:2px;}
.route-pills{display:flex;gap:5px;flex-wrap:wrap;margin-left:auto;}
.route-pill{font-size:9px;letter-spacing:.1em;text-transform:uppercase;padding:3px 8px;border:1px solid var(--border);border-radius:2px;color:var(--muted);}
.route-pill.active{border-color:var(--gold-dim);color:var(--gold);}

/* ── PEOPLE BAR ── */
.people-bar{padding:10px 32px;border-bottom:1px solid var(--border);background:var(--panel2);display:flex;align-items:center;gap:8px;flex-wrap:wrap;}
.people-bar-label{font-size:10px;letter-spacing:.25em;text-transform:uppercase;color:var(--muted);white-space:nowrap;}
.person-chip{display:inline-flex;align-items:center;gap:5px;padding:4px 10px 4px 7px;border-radius:20px;font-size:11px;font-weight:500;cursor:pointer;border:1.5px solid transparent;transition:all .15s;}
.person-chip .chip-avatar{width:18px;height:18px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:700;flex-shrink:0;}
.add-person-btn{display:inline-flex;align-items:center;gap:5px;padding:4px 11px;border-radius:20px;border:1.5px dashed var(--border2);background:transparent;color:var(--muted);cursor:pointer;font-size:11px;transition:all .15s;font-family:'Instrument Sans',sans-serif;}
.add-person-btn:hover{border-color:var(--gold);color:var(--gold);}

/* ── VIEW TABS ── */
.view-tabs{padding:0 32px;border-bottom:1px solid var(--border);background:var(--panel2);display:flex;gap:0;align-items:flex-end;}
.view-tab{padding:12px 16px 10px;font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);cursor:pointer;border-bottom:2px solid transparent;transition:all .15s;user-select:none;background:transparent;border-top:none;border-left:none;border-right:none;font-family:'Instrument Sans',sans-serif;}
.view-tab:hover{color:var(--text2);}
.view-tab.active{color:var(--gold);border-bottom-color:var(--gold);}

/* ── TOOLBAR ── */
.toolbar{padding:10px 32px;border-bottom:1px solid var(--border);display:flex;gap:7px;align-items:center;flex-wrap:wrap;background:var(--panel2);}
.toolbar-left{display:flex;gap:7px;flex:1;flex-wrap:wrap;}
.btn{display:inline-flex;align-items:center;gap:5px;padding:6px 13px;border-radius:6px;font-family:'Instrument Sans',sans-serif;font-size:11px;letter-spacing:.1em;text-transform:uppercase;cursor:pointer;border:1px solid var(--border);background:var(--panel);color:var(--text2);transition:all .15s;}
.btn:hover{border-color:var(--gold);color:var(--gold);}
.btn-gold{background:var(--gold);border-color:var(--gold);color:var(--bg) !important;font-weight:500;}
.btn-gold:hover{opacity:.88;}
.btn-danger:hover{border-color:var(--red);color:var(--red);}
.btn-cal{background:var(--blue-bg);border-color:var(--blue-border);color:var(--blue) !important;}
.btn-cal:hover{background:var(--blue);color:var(--bg) !important;border-color:var(--blue);}
.total-cost{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:5px;margin-left:auto;}
.total-cost strong{color:var(--green);font-size:13px;}

/* ── PROGRESS ── */
.progress-bar-wrap{padding:12px 32px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:12px;}
.progress-bar{flex:1;height:3px;background:var(--border);border-radius:2px;overflow:hidden;}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--gold-dim),var(--gold));border-radius:2px;transition:width .4s ease;width:0%;}
.progress-text{font-size:11px;color:var(--muted);white-space:nowrap;}
.progress-pct{font-family:'Bebas Neue',sans-serif;font-size:20px;color:var(--gold);min-width:46px;text-align:right;}

/* ── CHECKLIST SECTION VIEW ── */
#view-checklist{display:block;}
#view-person{display:none;}
#view-calendar{display:none;}

.section{border-bottom:1px solid var(--border);}
.section-header{padding:18px 32px 16px;display:flex;align-items:center;gap:12px;cursor:pointer;user-select:none;transition:background .15s;}
.section-header:hover{background:rgba(201,168,76,.03);}
.section-num{font-family:'Bebas Neue',sans-serif;font-size:12px;color:var(--gold-dim);letter-spacing:.1em;min-width:24px;}
.section-title-wrap{flex:1;}
.section-title{font-family:'Bebas Neue',sans-serif;font-size:19px;letter-spacing:.05em;color:var(--text);}
.section-actions{display:flex;gap:5px;align-items:center;}
.section-cost-badge{font-size:10px;color:var(--green);background:var(--green-bg);border:1px solid rgba(74,158,107,.2);border-radius:4px;padding:2px 7px;}
.section-count{font-size:11px;color:var(--muted);}
.section-add-btn,.section-rename-btn,.section-del-btn{width:24px;height:24px;border-radius:5px;background:transparent;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:12px;transition:all .15s;}
.section-add-btn{border:1px solid var(--border);color:var(--muted);font-size:14px;}
.section-add-btn:hover{border-color:var(--gold);color:var(--gold);background:rgba(201,168,76,.06);}
.section-rename-btn,.section-del-btn{border:1px solid transparent;color:var(--muted);opacity:0;}
.section-header:hover .section-rename-btn,.section-header:hover .section-del-btn{opacity:1;}
.section-rename-btn:hover{border-color:var(--border2);color:var(--text2);}
.section-del-btn:hover{border-color:var(--red-border);color:var(--red);}
.section-chevron{font-size:10px;color:var(--muted);transition:transform .2s;margin-left:2px;}
.section.open .section-chevron{transform:rotate(180deg);}
.section-body{display:none;padding:0 32px 18px;}
.section.open .section-body{display:block;}

/* ── ITEMS ── */
.item{display:flex;align-items:flex-start;gap:11px;padding:9px 0;border-bottom:1px solid var(--border);position:relative;}
.item:last-child{border-bottom:none;}
.item-check-area{cursor:pointer;display:flex;align-items:flex-start;gap:11px;flex:1;min-width:0;}
.item-box{width:16px;height:16px;border:1.5px solid var(--border2);border-radius:3px;flex-shrink:0;margin-top:2px;display:flex;align-items:center;justify-content:center;transition:border-color .15s,background .15s;}
.item-check-area:hover .item-box{border-color:var(--gold);}
.item.checked .item-box{background:var(--gold);border-color:var(--gold);}
.item.checked .item-box::after{content:'';width:7px;height:4px;border-left:1.5px solid var(--check-tick);border-bottom:1.5px solid var(--check-tick);transform:rotate(-45deg) translateY(-1px);}
.item-main{flex:1;min-width:0;}
.item-text{font-size:13px;line-height:1.45;color:var(--text);transition:color .2s;word-break:break-word;}
.item.checked .item-text{color:var(--muted);text-decoration:line-through;text-decoration-color:var(--gold-dim);}
.item-meta{display:flex;gap:5px;margin-top:4px;flex-wrap:wrap;align-items:center;}
.item-badge{font-size:9px;letter-spacing:.15em;text-transform:uppercase;padding:2px 5px;border-radius:3px;}
.badge-urgent{background:var(--red-bg);color:var(--red);border:1px solid var(--red-border);}
.badge-visa{background:rgba(201,168,76,.1);color:var(--gold);border:1px solid rgba(201,168,76,.22);}
.badge-optional{background:transparent;color:var(--muted);border:1px solid var(--border);}
.item-deadline{font-size:10px;color:var(--muted);}
.item-deadline.overdue{color:var(--red);}
.item-deadline.soon{color:#e8a040;}
.item-cost{font-size:10px;color:var(--green);background:var(--green-bg);border-radius:3px;padding:1px 6px;}
.item-persons{display:flex;gap:4px;flex-wrap:wrap;margin-top:4px;}
.person-tag{display:inline-flex;align-items:center;gap:3px;padding:2px 7px 2px 4px;border-radius:12px;font-size:10px;font-weight:600;}
.person-tag .pt-dot{width:7px;height:7px;border-radius:50%;flex-shrink:0;}
.cal-link{display:inline-flex;align-items:center;gap:3px;font-size:10px;color:var(--blue);padding:1px 5px;border-radius:3px;background:var(--blue-bg);border:1px solid var(--blue-border);transition:background .15s;cursor:pointer;}
.cal-link:hover{background:var(--blue);color:#fff;border-color:var(--blue);}
.item-actions{display:flex;gap:3px;flex-shrink:0;opacity:0;transition:opacity .15s;align-items:flex-start;padding-top:1px;}
.item:hover .item-actions{opacity:1;}
.item-btn{width:22px;height:22px;border:none;border-radius:4px;background:transparent;color:var(--muted);cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:12px;transition:all .15s;}
.item-btn:hover{background:var(--panel2);color:var(--text2);}
.item-btn.del:hover{color:var(--red);}
.empty-state{padding:18px 0 6px;text-align:center;color:var(--muted);font-size:12px;font-style:italic;}

/* ── PERSON VIEW ── */
.pv-container{padding:20px 32px;}
.pv-empty{text-align:center;padding:48px 20px;color:var(--muted);font-size:14px;}
.pv-empty .pv-empty-icon{font-size:40px;display:block;margin-bottom:12px;}
.pv-person-block{margin-bottom:32px;}
.pv-person-header{display:flex;align-items:center;gap:12px;margin-bottom:16px;padding-bottom:12px;border-bottom:2px solid;}
.pv-avatar{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:700;flex-shrink:0;}
.pv-name{font-family:'Bebas Neue',sans-serif;font-size:24px;letter-spacing:.05em;}
.pv-stats{font-size:11px;color:var(--muted);margin-left:auto;}
.pv-item{display:flex;align-items:flex-start;gap:10px;padding:8px 0;border-bottom:1px solid var(--border);}
.pv-item:last-child{border:none;}
.pv-item-check{cursor:pointer;display:flex;align-items:flex-start;gap:10px;flex:1;min-width:0;}
.pv-section-label{font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);padding:1px 5px;background:var(--panel2);border-radius:3px;}
.pv-unassigned{margin-top:28px;}
.pv-unassigned-header{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:.05em;color:var(--muted);margin-bottom:12px;padding-bottom:8px;border-bottom:1px solid var(--border);}

/* ── CALENDAR VIEW ── */
.cal-view-container{padding:20px 32px;}
.cal-nav{display:flex;align-items:center;gap:12px;margin-bottom:16px;}
.cal-nav-btn{width:32px;height:32px;border:1px solid var(--border);border-radius:6px;background:transparent;color:var(--text2);cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:14px;transition:all .15s;}
.cal-nav-btn:hover{border-color:var(--gold);color:var(--gold);}
.cal-month-label{font-family:'Bebas Neue',sans-serif;font-size:26px;color:var(--text);letter-spacing:.04em;flex:1;}
.cal-legend{display:flex;gap:10px;flex-wrap:wrap;font-size:10px;color:var(--muted);}
.cal-legend-dot{width:8px;height:8px;border-radius:50%;display:inline-block;margin-right:3px;}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:1px;background:var(--border);}
.cal-dow{background:var(--panel2);padding:8px 4px;text-align:center;font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);}
.cal-cell{background:var(--panel);min-height:90px;padding:6px;position:relative;vertical-align:top;}
.cal-cell.other-month{background:var(--panel2);}
.cal-cell.today{outline:2px solid var(--gold);outline-offset:-2px;}
.cal-date{font-size:11px;font-weight:500;color:var(--text2);margin-bottom:4px;display:flex;align-items:center;gap:4px;}
.cal-date.is-today{background:var(--cal-today);color:var(--cal-today-text);width:20px;height:20px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;}
.cal-task-chip{font-size:10px;padding:2px 5px;border-radius:3px;margin-bottom:2px;cursor:pointer;line-height:1.3;word-break:break-word;transition:opacity .15s;}
.cal-task-chip:hover{opacity:.75;}
.cal-task-chip.done{opacity:.45;text-decoration:line-through;}
.cal-overflow{font-size:9px;color:var(--muted);margin-top:2px;cursor:pointer;}
.cal-overflow:hover{color:var(--gold);}
/* day detail popup */
.day-popup{position:fixed;z-index:200;background:var(--panel);border:1px solid var(--border2);border-radius:10px;padding:16px;width:280px;box-shadow:var(--shadow);animation:modalIn .15s ease;}
.day-popup-title{font-family:'Bebas Neue',sans-serif;font-size:18px;color:var(--text);margin-bottom:10px;}
.day-popup-close{float:right;background:none;border:none;color:var(--muted);cursor:pointer;font-size:16px;line-height:1;}
.day-popup-item{display:flex;align-items:flex-start;gap:8px;padding:6px 0;border-bottom:1px solid var(--border);font-size:12px;}
.day-popup-item:last-child{border:none;}

/* ── MODALS ── */
.modal-overlay{position:fixed;inset:0;background:var(--modal-bg);z-index:1000;display:flex;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(4px);}
.modal-overlay.hidden{display:none;}
.modal{background:var(--panel);border:1px solid var(--border2);border-radius:12px;padding:26px;width:100%;max-width:480px;box-shadow:var(--shadow);animation:modalIn .18s ease;max-height:92vh;overflow-y:auto;}
@keyframes modalIn{from{transform:scale(.95) translateY(8px);opacity:0}to{transform:scale(1) translateY(0);opacity:1}}
.modal-title{font-family:'Bebas Neue',sans-serif;font-size:23px;letter-spacing:.05em;color:var(--text);margin-bottom:18px;}
.form-row{margin-bottom:13px;}
.form-row label{display:block;font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);margin-bottom:5px;}
.form-row input,.form-row select,.form-row textarea{width:100%;padding:8px 11px;border-radius:6px;border:1px solid var(--border2);background:var(--input-bg);color:var(--text);font-family:'Instrument Sans',sans-serif;font-size:13px;outline:none;transition:border-color .15s;}
.form-row input:focus,.form-row select:focus,.form-row textarea:focus{border-color:var(--gold);}
.form-row select option{background:var(--panel);}
.form-two-col{display:grid;grid-template-columns:1fr 1fr;gap:11px;}
.modal-actions{display:flex;gap:9px;margin-top:18px;justify-content:flex-end;}
.persons-picker{display:flex;gap:6px;flex-wrap:wrap;padding:8px;background:var(--input-bg);border:1px solid var(--border2);border-radius:6px;min-height:38px;}
.pp-chip{display:inline-flex;align-items:center;gap:4px;padding:4px 9px;border-radius:14px;font-size:12px;cursor:pointer;border:1.5px solid transparent;transition:all .15s;user-select:none;}
.pp-chip .pp-dot{width:7px;height:7px;border-radius:50%;}
.pp-chip.selected{border-color:currentColor;}
.pp-chip.unselected{opacity:.4;filter:grayscale(.5);}
.person-form-row{display:flex;gap:8px;align-items:center;margin-bottom:8px;}
.person-form-row input{flex:1;padding:8px 10px;border-radius:6px;border:1px solid var(--border2);background:var(--input-bg);color:var(--text);font-family:'Instrument Sans',sans-serif;font-size:13px;outline:none;}
.person-form-row input:focus{border-color:var(--gold);}
.color-swatches{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:13px;}
.color-swatch{width:22px;height:22px;border-radius:50%;cursor:pointer;border:2px solid transparent;transition:border-color .15s;}
.color-swatch.selected{border-color:var(--text);}
.existing-people{margin-bottom:14px;}
.existing-person-row{display:flex;align-items:center;gap:8px;padding:6px 0;border-bottom:1px solid var(--border);}
.existing-person-row:last-child{border:none;}
.ep-avatar{width:26px;height:26px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;}
.ep-name{flex:1;font-size:13px;color:var(--text);}
.ep-del{background:transparent;border:none;color:var(--muted);cursor:pointer;font-size:13px;padding:2px 5px;border-radius:4px;}
.ep-del:hover{color:var(--red);}
.cal-task-list{max-height:250px;overflow-y:auto;margin-bottom:13px;}
.cal-task-row{display:flex;align-items:center;gap:8px;padding:6px 0;border-bottom:1px solid var(--border);}
.cal-task-row:last-child{border:none;}
.cal-task-row input[type=checkbox]{accent-color:var(--gold);width:14px;height:14px;cursor:pointer;}
.cal-task-label{flex:1;font-size:12px;color:var(--text);}
.cal-task-date{font-size:10px;color:var(--muted);}
.cal-info{font-size:11px;color:var(--muted);line-height:1.5;margin-bottom:13px;padding:9px 11px;background:var(--blue-bg);border:1px solid var(--blue-border);border-radius:6px;}
.cal-export-btns{display:flex;gap:7px;flex-wrap:wrap;}
.footer{padding:24px 32px 0;display:flex;gap:10px;flex-wrap:wrap;}

/* ── FIREBASE BANNER ── */
.fb-banner{padding:10px 20px;display:flex;align-items:center;justify-content:space-between;gap:12px;font-size:12px;background:rgba(247,125,0,.11);border-bottom:1px solid rgba(247,125,0,.28);color:#f77f00;}
.fb-banner.hidden{display:none;}
.fb-banner a{color:#f77f00;text-decoration:underline;cursor:pointer;}
.fb-banner-close{background:none;border:none;color:#f77f00;cursor:pointer;font-size:16px;padding:0 4px;line-height:1;}
.sync-dot{width:8px;height:8px;border-radius:50%;background:var(--muted);display:inline-block;margin-right:5px;transition:background .3s,transform .3s;}
.sync-dot.live{background:#4a9e6b;box-shadow:0 0 6px rgba(74,158,107,.6);}
.sync-dot.error{background:var(--red);}
.sync-dot.connecting{background:#f77f00;animation:fbpulse .9s infinite;}
@keyframes fbpulse{0%,100%{opacity:1}50%{opacity:.35}}
.sync-badge{display:inline-flex;align-items:center;padding:0 10px;border-radius:7px;border:1px solid var(--border);background:var(--panel2);font-size:10px;color:var(--muted);letter-spacing:.04em;white-space:nowrap;height:36px;cursor:pointer;}
.sync-badge:hover{border-color:var(--gold);color:var(--gold);}
/* ── BUDGET VIEW ── */
#view-budget{display:none;}
.budget-container{padding:20px 32px;}
.budget-cards{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:28px;}
.budget-card{background:var(--panel);border:1px solid var(--border2);border-radius:10px;padding:16px 18px;position:relative;overflow:hidden;}
.budget-card-accent{position:absolute;top:0;left:0;right:0;height:3px;}
.budget-card-icon{font-size:22px;margin-bottom:8px;}
.budget-card-label{font-size:9px;letter-spacing:.25em;text-transform:uppercase;color:var(--muted);margin-bottom:4px;}
.budget-card-value{font-family:'Bebas Neue',sans-serif;font-size:clamp(22px,3vw,32px);line-height:1.1;}
.budget-card-sub{font-size:11px;color:var(--muted);margin-top:5px;}
.budget-section-title{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:.05em;color:var(--text);margin:28px 0 14px;display:flex;align-items:center;gap:10px;}
.budget-section-title::after{content:'';flex:1;height:1px;background:var(--border);}
.budget-bar-row{display:flex;align-items:center;gap:10px;margin-bottom:9px;}
.budget-bar-label{font-size:12px;color:var(--text2);width:155px;flex-shrink:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.budget-bar-track{flex:1;height:22px;background:var(--panel2);border-radius:4px;overflow:hidden;position:relative;}
.budget-bar-fill{position:absolute;top:0;left:0;height:100%;border-radius:4px;transition:width .5s ease;}
.budget-bar-done{position:absolute;top:0;left:0;height:100%;border-radius:4px;transition:width .5s ease;opacity:.72;}
.budget-bar-amount{font-size:11px;color:var(--text2);min-width:80px;text-align:right;font-weight:500;}
.budget-bar-pct{font-size:10px;color:var(--muted);min-width:34px;text-align:right;}
.budget-person-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:12px;margin-bottom:8px;}
.budget-person-card{background:var(--panel);border:1px solid var(--border2);border-radius:10px;padding:16px;position:relative;overflow:hidden;}
.budget-person-accent{position:absolute;top:0;left:0;right:0;height:3px;}
.budget-person-top{display:flex;align-items:center;gap:10px;margin-bottom:12px;}
.budget-person-avatar{width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;flex-shrink:0;}
.budget-person-name{font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:.03em;}
.budget-person-stat{font-size:11px;color:var(--muted);}
.budget-person-total{font-family:'Bebas Neue',sans-serif;font-size:28px;line-height:1;}
.budget-person-bar{margin-top:10px;height:5px;background:var(--border);border-radius:3px;overflow:hidden;}
.budget-person-bar-fill{height:100%;border-radius:3px;transition:width .5s ease;}
.budget-badge-row{display:flex;gap:10px;flex-wrap:wrap;}
.budget-badge-card{flex:1;min-width:90px;background:var(--panel);border:1px solid var(--border2);border-radius:8px;padding:12px 14px;}
.budget-badge-label{font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-bottom:4px;}
.budget-badge-val{font-family:'Bebas Neue',sans-serif;font-size:22px;}
.budget-badge-count{font-size:11px;color:var(--muted);}
/* ── FIREBASE SETUP MODAL ── */
.modal-wide{max-width:620px;}
.fb-step{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--border);}
.fb-step:last-child{border:none;}
.fb-step-num{width:26px;height:26px;min-width:26px;border-radius:50%;background:var(--gold);color:var(--bg);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:12px;}
.fb-step-body{flex:1;font-size:13px;color:var(--text2);line-height:1.55;}
.fb-step-body strong{color:var(--text);}
.fb-code{display:block;margin:8px 0;padding:8px 10px;background:var(--panel2);border:1px solid var(--border);border-radius:5px;font-family:monospace;font-size:11px;color:var(--gold);white-space:pre-wrap;word-break:break-all;}
.fb-note{margin-top:12px;padding:10px 12px;background:var(--blue-bg);border:1px solid var(--blue-border);border-radius:6px;font-size:11px;color:var(--blue);}
@media(max-width:700px){.budget-cards{grid-template-columns:1fr 1fr;}}
@media(max-width:600px){
  header,.progress-bar-wrap,.section-body,.toolbar,.footer,.people-bar,.pv-container,.cal-view-container,.budget-container,.view-tabs{padding-left:16px;padding-right:16px;}
  .section-header{padding-left:16px;padding-right:16px;}
  .countdown{margin:0 16px;}
  .route-pills{margin-left:0;}
  .form-two-col{grid-template-columns:1fr;}
  .fx-note{display:none;}
  .cover{height:250px;}
  .cal-cell{min-height:64px;}
  .header-controls{gap:5px;}
  .budget-cards{grid-template-columns:1fr 1fr;}
  .budget-bar-label{width:90px;}
}
@media(max-width:400px){.budget-cards{grid-template-columns:1fr;}}
</style>
</head>
<body>

<!-- ══ FIREBASE BANNER ══ -->
<div class="fb-banner hidden" id="fb-banner">
  <span>⚡ <strong>Real-time sync not configured</strong> — data is saved locally only. <a onclick="openFirebaseModal()">See setup instructions →</a></span>
  <button class="fb-banner-close" onclick="document.getElementById('fb-banner').classList.add('hidden')">✕</button>
</div>

<!-- ══ COVER ══ -->
<div class="cover" id="cover">
  <canvas class="cover-canvas" id="cover-canvas"></canvas>
  <div class="cover-content">
    <div class="cover-eyebrow">Travel Prep · June – July 2026</div>
    <div class="cover-title"><span class="red">USA</span><br><span class="blue-txt">Road Trip</span></div>
    <div class="cover-subtitle">Surat · Mumbai · San Francisco · Dallas · New York · D.C. · Miami</div>
    <div class="cover-pills">
      <span class="cover-pill">25 Days</span>
      <span class="cover-pill">5 Cities</span>
      <span class="cover-pill">4:25 AM · BOM</span>
      <span class="cover-pill">Jun 25 → Jul 19</span>
    </div>
  </div>
  <div class="cover-bottom"></div>
</div>

<!-- ══ HEADER ══ -->
<header>
  <div class="header-top">
    <div>
      <div class="header-tag">Travel Prep · June 2026</div>
      <h1>Trip<br><em>Checklist</em></h1>
    </div>
    <div class="header-controls">
      <div class="sync-badge" id="sync-badge" onclick="openFirebaseModal()" title="Firebase sync status"><span class="sync-dot" id="sync-dot"></span><span id="sync-label">Local only</span></div>
      <div class="fx-widget" title="Edit live $/₹ rate">
        <span class="fx-label">$1 =</span>
        <div class="fx-input-wrap">
          <span class="fx-sym">₹</span>
          <input class="fx-input" id="fx-rate-input" type="number" min="50" max="200" step="0.1" value="84" onchange="onFxChange()" oninput="onFxChange()">
        </div>
        <span class="fx-note">live</span>
      </div>
      <div class="currency-toggle">
        <button id="cur-inr" onclick="setCurrency('INR')">₹</button>
        <button id="cur-usd" onclick="setCurrency('USD')">$</button>
      </div>
      <button class="icon-btn" onclick="toggleTheme()" id="theme-btn" title="Toggle theme">🌙</button>
    </div>
  </div>
  <div class="header-meta">
    <div class="meta-item"><span class="meta-label">Departs</span><span class="meta-value">Jun 25, Surat → BOM → SFO</span></div>
    <div class="meta-item"><span class="meta-label">BOM Flight</span><span class="meta-value">4:25 AM, Jun 25</span></div>
    <div class="meta-item"><span class="meta-label">Returns</span><span class="meta-value">Jul 19, MIA → Mumbai</span></div>
    <div class="meta-item"><span class="meta-label">Duration</span><span class="meta-value">25 Days · 5 Cities</span></div>
  </div>
</header>

<!-- ══ COUNTDOWN ══ -->
<div class="countdown">
  <div class="countdown-block">
    <div class="countdown-label">Days until departure</div>
    <div class="countdown-days" id="countdown-days">—</div>
    <div class="countdown-sub">Thursday, June 25, 2026 · 4:25 AM BOM</div>
  </div>
  <div class="route-pills">
    <div class="route-pill active">Surat</div>
    <div class="route-pill active">Mumbai BOM</div>
    <div class="route-pill active">San Francisco</div>
    <div class="route-pill active">Dallas</div>
    <div class="route-pill active">New York</div>
    <div class="route-pill active">D.C.</div>
    <div class="route-pill active">Miami</div>
  </div>
</div>

<!-- ══ PEOPLE BAR ══ -->
<div class="people-bar">
  <span class="people-bar-label">Travellers</span>
  <div id="people-chips"></div>
  <button class="add-person-btn" onclick="openPersonModal()">＋ Add Person</button>
</div>

<!-- ══ VIEW TABS ══ -->
<div class="view-tabs" style="overflow-x:auto;">
  <button class="view-tab active" onclick="switchView('checklist')" id="tab-checklist">☑ Checklist</button>
  <button class="view-tab" onclick="switchView('person')" id="tab-person">👤 By Person</button>
  <button class="view-tab" onclick="switchView('calendar')" id="tab-calendar">📅 Calendar</button>
  <button class="view-tab" onclick="switchView('budget')" id="tab-budget">💰 Budget</button>
</div>

<!-- ══ TOOLBAR ══ -->
<div class="toolbar">
  <div class="toolbar-left">
    <button class="btn btn-gold" onclick="openAddItem(null)">＋ Task</button>
    <button class="btn" onclick="openAddSection()">＋ Section</button>
    <button class="btn btn-cal" onclick="openCalModal()">📅 Export Cal</button>
    <button class="btn" onclick="openFirebaseModal()" style="color:var(--gold)!important;border-color:rgba(201,168,76,.3)">⚡ Sync Setup</button>
    <button class="btn btn-danger" onclick="resetAll()">↺ Reset</button>
  </div>
  <div class="total-cost" id="total-cost-display" style="display:none">
    Est. total: <strong id="total-cost-val">$0</strong>
  </div>
</div>

<!-- ══ PROGRESS ══ -->
<div class="progress-bar-wrap">
  <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
  <div class="progress-text" id="progress-text">0 of 0 done</div>
  <div class="progress-pct" id="progress-pct">0%</div>
</div>

<!-- ══ CHECKLIST VIEW ══ -->
<div id="view-checklist">
  <div id="sections"></div>
  <div class="footer"><button class="btn btn-danger" onclick="resetAll()">↺ Reset All Checks</button></div>
</div>

<!-- ══ PERSON VIEW ══ -->
<div id="view-person">
  <div class="pv-container" id="pv-container"></div>
</div>

<!-- ══ CALENDAR VIEW ══ -->
<div id="view-calendar">
  <div class="cal-view-container">
    <div class="cal-nav">
      <button class="cal-nav-btn" onclick="calViewPrev()">◀</button>
      <div class="cal-month-label" id="cal-view-month-label">—</div>
      <button class="cal-nav-btn" onclick="calViewNext()">▶</button>
      <div class="cal-legend" id="cal-legend"></div>
    </div>
    <div class="cal-grid" id="cal-view-grid"></div>
  </div>
</div>

<!-- day detail popup (appended to body dynamically) -->

<!-- ══ BUDGET VIEW ══ -->
<div id="view-budget">
  <div class="budget-container">
    <div class="budget-cards" id="budget-cards"></div>
    <div class="budget-section-title">By Section</div>
    <div id="budget-sections"></div>
    <div class="budget-section-title">By Traveller</div>
    <div id="budget-persons"></div>
    <div class="budget-section-title">By Priority</div>
    <div class="budget-badge-row" id="budget-badges"></div>
  </div>
</div>

<!-- ══ MODALS ══ -->

<!-- Add/Edit Item -->
<div class="modal-overlay hidden" id="item-modal">
  <div class="modal">
    <div class="modal-title" id="item-modal-title">Add Task</div>
    <div class="form-row"><label>Task Description *</label><textarea id="f-text" rows="2" placeholder="e.g. Book Alcatraz tickets"></textarea></div>
    <div class="form-row"><label>Section</label><select id="f-section"></select></div>
    <div class="form-two-col">
      <div class="form-row"><label>Deadline / Date</label><input type="date" id="f-deadline"></div>
      <div class="form-row"><label>Time (optional)</label><input type="time" id="f-time"></div>
    </div>
    <div class="form-two-col">
      <div class="form-row"><label>Priority</label><select id="f-badge"><option value="">None</option><option value="urgent">Urgent</option><option value="visa">Visa</option><option value="optional">Optional</option></select></div>
      <div class="form-row"><label>Est. Cost</label><input type="number" id="f-cost" placeholder="0" min="0" step="1"></div>
    </div>
    <div class="form-two-col">
      <div class="form-row"><label>Cost Label</label><input type="text" id="f-cost-label" placeholder="e.g. per person"></div>
      <div class="form-row"><label>Currency</label><select id="f-cost-currency"><option value="USD">$ USD</option><option value="INR">₹ INR</option></select></div>
    </div>
    <div class="form-row"><label>Assign to</label><div class="persons-picker" id="f-persons-picker"></div></div>
    <div class="modal-actions">
      <button class="btn" onclick="closeModal()">Cancel</button>
      <button class="btn btn-gold" onclick="saveItem()">Save Task</button>
    </div>
  </div>
</div>

<!-- Add Section -->
<div class="modal-overlay hidden" id="section-modal">
  <div class="modal">
    <div class="modal-title">New Section</div>
    <div class="form-row"><label>Section Name *</label><input type="text" id="f-section-name" placeholder="e.g. Visa & Documents"></div>
    <div class="modal-actions">
      <button class="btn" onclick="closeSectionModal()">Cancel</button>
      <button class="btn btn-gold" onclick="saveSection()">Add Section</button>
    </div>
  </div>
</div>

<!-- Rename Section -->
<div class="modal-overlay hidden" id="rename-modal">
  <div class="modal">
    <div class="modal-title">Rename Section</div>
    <div class="form-row"><label>Section Name *</label><input type="text" id="f-rename-name"></div>
    <div class="modal-actions">
      <button class="btn" onclick="closeRenameModal()">Cancel</button>
      <button class="btn btn-gold" onclick="doRename()">Rename</button>
    </div>
  </div>
</div>

<!-- Person Manager -->
<div class="modal-overlay hidden" id="person-modal">
  <div class="modal">
    <div class="modal-title">Manage Travellers</div>
    <div class="existing-people" id="existing-people"></div>
    <div class="form-row" style="margin-bottom:8px"><label>Add New Person</label></div>
    <div class="person-form-row">
      <input type="text" id="f-person-name" placeholder="Name" maxlength="20">
      <button class="btn btn-gold" onclick="addPerson()" style="white-space:nowrap">Add</button>
    </div>
    <div style="margin-bottom:5px;font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted)">Pick Colour</div>
    <div class="color-swatches" id="color-swatches"></div>
    <div class="modal-actions"><button class="btn btn-gold" onclick="closePersonModal()">Done</button></div>
  </div>
</div>

<!-- Calendar Export -->
<div class="modal-overlay hidden" id="cal-modal">
  <div class="modal">
    <div class="modal-title">📅 Export to Calendar</div>
    <div class="cal-info">Tasks with a deadline will open as Google Calendar events. Select which to export.</div>
    <div style="display:flex;justify-content:space-between;margin-bottom:7px;font-size:11px;color:var(--muted);">
      <span id="cal-sel-count">0 selected</span>
      <span style="display:flex;gap:10px">
        <a href="#" onclick="calSelectAll(true);return false" style="color:var(--gold);text-decoration:none">All</a>
        <a href="#" onclick="calSelectAll(false);return false" style="color:var(--gold);text-decoration:none">None</a>
      </span>
    </div>
    <div class="cal-task-list" id="cal-task-list"></div>
    <div class="cal-export-btns">
      <button class="btn btn-gold" onclick="exportSelectedToGcal()">Open in Google Calendar</button>
      <button class="btn" onclick="downloadICS()">⬇ Download .ics</button>
      <button class="btn" onclick="closeCalModal()">Cancel</button>
    </div>
  </div>
</div>

<!-- Firebase Setup Modal -->
<div class="modal-overlay hidden" id="firebase-modal">
  <div class="modal modal-wide">
    <div class="modal-title">⚡ Real-Time Sync — Firebase Setup</div>
    <p style="font-size:13px;color:var(--text2);margin-bottom:16px;line-height:1.6">Follow these 5 steps so every traveller sees changes instantly on any device — no refresh needed.</p>
    <div class="fb-step">
      <div class="fb-step-num">1</div>
      <div class="fb-step-body"><strong>Create a Firebase project</strong><br>Go to <a href="https://console.firebase.google.com" target="_blank" style="color:var(--blue)">console.firebase.google.com</a> → Add project → name it (e.g. <em>usa-trip-2026</em>) → disable Google Analytics if not needed → Create.</div>
    </div>
    <div class="fb-step">
      <div class="fb-step-num">2</div>
      <div class="fb-step-body"><strong>Add a Web App &amp; copy config</strong><br>In your project dashboard click the <code style="background:var(--panel2);padding:1px 5px;border-radius:3px">&lt;/&gt;</code> Web icon → register with any nickname → copy the <code style="background:var(--panel2);padding:1px 5px;border-radius:3px">firebaseConfig</code> object.</div>
    </div>
    <div class="fb-step">
      <div class="fb-step-num">3</div>
      <div class="fb-step-body"><strong>Enable Firestore Database</strong><br>Left sidebar → Build → Firestore Database → Create database → <strong>Start in test mode</strong> → pick region <em>asia-south1 (Mumbai)</em> → Enable.</div>
    </div>
    <div class="fb-step">
      <div class="fb-step-num">4</div>
      <div class="fb-step-body"><strong>Set Security Rules</strong><br>Firestore → Rules tab → replace with the below → click <strong>Publish</strong>:
        <span class="fb-code">rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /trip/shared {
      allow read, write: if true;
    }
  }
}</span></div>
    </div>
    <div class="fb-step">
      <div class="fb-step-num">5</div>
      <div class="fb-step-body"><strong>Paste config into this HTML file</strong><br>Open file in any text editor → find <code style="background:var(--panel2);padding:1px 5px;border-radius:3px">FIREBASE_CONFIG</code> near the top of &lt;script&gt; → replace placeholder values:
        <span class="fb-code">const FIREBASE_CONFIG = {
  apiKey: "AIzaSy...",
  authDomain: "usa-trip-2026.firebaseapp.com",
  projectId: "usa-trip-2026",
  storageBucket: "usa-trip-2026.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};</span>
Save &amp; reload — the sync badge turns <strong style="color:#4a9e6b">🟢 Live sync</strong>.</div>
    </div>
    <div class="fb-note">💡 Host this file on <strong>GitHub Pages</strong> or <strong>Netlify Drop</strong> and share the URL. Every check, new task, or budget change by Kashyap will appear for Riddhi instantly — and vice versa.</div>
    <div class="modal-actions"><button class="btn btn-gold" onclick="closeFirebaseModal()">Got it</button></div>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════
// FIREBASE CONFIG — Replace with your values
// Click "⚡ Sync Setup" in the toolbar for step-by-step instructions
// ══════════════════════════════════════════════════
const FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
const FIREBASE_READY = typeof firebase !== 'undefined' && !FIREBASE_CONFIG.apiKey.startsWith('YOUR_');
let db=null, saveTimer=null, lastWriteTs=0;

// ══════════════════════════════════════════════════
// STATE & STORAGE
// ══════════════════════════════════════════════════
const STORAGE_KEY = 'trip-checklist-v7';
const PERSON_COLORS = ['#3aade0','#e05cb0','#e05c5c','#e08c3a','#d4c43a','#5cb85c','#7b6fe0','#3adecb','#e07b5c','#a0c850'];
const DEFAULT_PEOPLE = [
  {id:'p-kashyap', name:'Kashyap', color:'#3aade0'},
  {id:'p-riddhi',  name:'Riddhi',  color:'#e05cb0'}
];

let state = { sections:[], checks:{}, theme:'dark', currency:'USD', fxRate:84, people:[], calViewYear:2026, calViewMonth:5, lastModified:0 };

function loadState(){try{const r=localStorage.getItem(STORAGE_KEY);if(r){const s=JSON.parse(r);if(s&&s.sections)state=s;}}catch(e){}}
function saveState(){
  localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
  if(!FIREBASE_READY||!db) return;
  if(saveTimer) clearTimeout(saveTimer);
  saveTimer=setTimeout(()=>{
    state.lastModified=Date.now(); lastWriteTs=state.lastModified;
    db.collection('trip').doc('shared').set(state).catch(e=>console.warn('Firestore write:',e));
  },500);
}

// ══════════════════════════════════════════════════
// DEFAULT DATA
// ══════════════════════════════════════════════════
const defaultData=[
  {title:"Surat → Mumbai Transfer",items:[
    {text:"Book Surat → Mumbai transport (train/bus/car) — depart ~11 PM Jun 24",badge:"urgent",deadline:"2026-06-10",time:"23:00",cost:800,costCurrency:"INR",costLabel:"per person",persons:[]},
    {text:"Confirm overnight travel plan arrives BOM by 1:30 AM at the latest",badge:"urgent",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Pre-book airport parking / drop-off at BOM T2",badge:"",deadline:"2026-06-20",time:"",cost:500,costCurrency:"INR",persons:[]},
    {text:"Arrive BOM Terminal 2 international by 1:30 AM (check-in opens 4 hrs before)",badge:"urgent",deadline:"2026-06-25",time:"01:30",cost:0,costCurrency:"INR",persons:[]},
    {text:"International check-in & bag drop at BOM (flight 4:25 AM)",badge:"urgent",deadline:"2026-06-25",time:"01:30",cost:0,costCurrency:"INR",persons:[]},
    {text:"Clear immigration & security at BOM",badge:"urgent",deadline:"2026-06-25",time:"02:30",cost:0,costCurrency:"INR",persons:[]},
    {text:"BOM → SFO flight departs 4:25 AM sharp",badge:"urgent",deadline:"2026-06-25",time:"04:25",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Visas & Documents",items:[
    {text:"Apply for US B1/B2 tourist visa (or check validity)",badge:"urgent",deadline:"2026-04-30",time:"",cost:185,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Ensure passports valid for 6+ months beyond July 19",badge:"urgent",deadline:"2026-05-01",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Check visa validity covers full trip (Jun 25 – Jul 19)",badge:"visa",deadline:"",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Print/save copies of both passports",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Print all flight booking confirmations",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Print hotel bookings for all 5 cities",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"International Driving Permit (if driving in US)",badge:"",deadline:"2026-06-10",time:"",cost:15,costCurrency:"USD",persons:[]},
    {text:"Travel insurance documents printed & saved digitally",badge:"urgent",deadline:"2026-06-01",time:"",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Flights & Transfers",items:[
    {text:"Book BOM → SFO (departs 4:25 AM Jun 25)",badge:"urgent",deadline:"2026-03-15",time:"",cost:900,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book SFO → Dallas (around Jul 2)",badge:"urgent",deadline:"2026-04-01",time:"",cost:200,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book Dallas → New York (around Jul 5)",badge:"urgent",deadline:"2026-04-01",time:"",cost:220,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book New York → Washington D.C. (around Jul 9–10)",badge:"urgent",deadline:"2026-04-01",time:"",cost:150,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book Washington D.C. → Miami (around Jul 15–16)",badge:"urgent",deadline:"2026-04-01",time:"",cost:160,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book Miami → BOM (departing Jul 19)",badge:"urgent",deadline:"2026-03-15",time:"",cost:950,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Confirm baggage allowance for all carriers",badge:"",deadline:"",time:"",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Accommodation",items:[
    {text:"Book hotel / Airbnb in San Francisco (Jun 25 – Jul 2)",badge:"urgent",deadline:"2026-04-15",time:"",cost:2100,costCurrency:"USD",costLabel:"7 nights",persons:[]},
    {text:"Book hotel / lake house in Dallas (Jul 2 – Jul 5)",badge:"urgent",deadline:"2026-04-15",time:"",cost:600,costCurrency:"USD",costLabel:"3 nights",persons:[]},
    {text:"Book hotel in New York / Manhattan (Jul 5 – Jul 9)",badge:"urgent",deadline:"2026-04-15",time:"",cost:1200,costCurrency:"USD",costLabel:"4 nights",persons:[]},
    {text:"Book hotel in Washington D.C. (Jul 9 – Jul 15)",badge:"urgent",deadline:"2026-04-15",time:"",cost:1100,costCurrency:"USD",costLabel:"6 nights",persons:[]},
    {text:"Book hotel near beach in Miami / Fort Lauderdale (Jul 16 – Jul 19)",badge:"urgent",deadline:"2026-04-15",time:"",cost:900,costCurrency:"USD",costLabel:"3 nights",persons:[]},
    {text:"Save all hotel addresses & check-in times offline",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Money & Banking",items:[
    {text:"Inform both banks of international travel dates",badge:"urgent",deadline:"2026-06-15",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Exchange / load sufficient USD on forex card",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Confirm credit/debit cards work internationally",badge:"",deadline:"2026-06-10",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Note US tipping norms: 18–20% restaurants, $1–5 cabs",badge:"",deadline:"",time:"",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Health & Insurance",items:[
    {text:"Purchase comprehensive travel + medical insurance",badge:"urgent",deadline:"2026-05-15",time:"",cost:20000,costCurrency:"INR",costLabel:"both",persons:[]},
    {text:"Carry 25-day supply of any prescription medications",badge:"urgent",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Pack OTC kit: paracetamol, antacids, antihistamine, Band-Aids",badge:"",deadline:"2026-06-22",time:"",cost:2500,costCurrency:"INR",persons:[]},
    {text:"Sunscreen SPF 50+ (US summer sun is intense)",badge:"",deadline:"2026-06-22",time:"",cost:800,costCurrency:"INR",persons:[]},
    {text:"Insect repellent (especially for Texas / outdoors)",badge:"",deadline:"2026-06-22",time:"",cost:400,costCurrency:"INR",persons:[]},
  ]},
  {title:"Bookings & Activities",items:[
    {text:"Book Hard Rock Stadium match tickets (Miami, ~Jul 16–19)",badge:"urgent",deadline:"2026-04-01",time:"",cost:180,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book Alcatraz tour tickets in advance (sells out)",badge:"urgent",deadline:"2026-04-15",time:"",cost:45,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Book Yosemite timed entry permit (required in peak season)",badge:"urgent",deadline:"2026-04-01",time:"",cost:35,costCurrency:"USD",costLabel:"per vehicle",persons:[]},
    {text:"Book TeamLab / popular NYC attractions in advance",badge:"",deadline:"2026-05-01",time:"",cost:70,costCurrency:"USD",costLabel:"per person",persons:[]},
    {text:"Look up Napa Valley winery reservations",badge:"optional",deadline:"",time:"",cost:50,costCurrency:"USD",costLabel:"per person",persons:[]},
  ]},
  {title:"Packing — Clothing",items:[
    {text:"Layers for San Francisco (foggy mornings, 15–18°C)",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Light breathable clothes for Dallas heat (35°C+)",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Swimwear + resort wear for Miami beach",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Hiking / trail clothes for Yosemite / Muir Woods",badge:"",deadline:"2026-06-20",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Cowboy boots / Western look for Dallas",badge:"optional",deadline:"",time:"",cost:7000,costCurrency:"INR",persons:[]},
  ]},
  {title:"Packing — Essentials",items:[
    {text:"Universal travel adapter (US uses Type A/B plugs)",badge:"urgent",deadline:"2026-06-15",time:"",cost:1500,costCurrency:"INR",persons:[]},
    {text:"Power bank (10,000 mAh+ for long travel days)",badge:"",deadline:"2026-06-15",time:"",cost:3000,costCurrency:"INR",persons:[]},
    {text:"Reusable water bottles (2×)",badge:"",deadline:"2026-06-20",time:"",cost:1200,costCurrency:"INR",persons:[]},
    {text:"Camera / GoPro + chargers + extra memory cards",badge:"",deadline:"2026-06-22",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Packing cubes (colour-coded per city)",badge:"",deadline:"2026-06-15",time:"",cost:2000,costCurrency:"INR",persons:[]},
  ]},
  {title:"Connectivity & Tech",items:[
    {text:"Buy US eSIM or international SIM before flying",badge:"urgent",deadline:"2026-06-20",time:"",cost:3500,costCurrency:"INR",costLabel:"25 days",persons:[]},
    {text:"Download Google Maps offline for all 5 cities",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Download Uber / Lyft apps (main US ride options)",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"USD",persons:[]},
    {text:"Backup important docs to Google Drive / iCloud",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"USD",persons:[]},
  ]},
  {title:"Before You Leave Home",items:[
    {text:"Leave emergency contact list with family in Surat",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Set up mail / deliveries to pause or be collected",badge:"",deadline:"2026-06-24",time:"",cost:0,costCurrency:"INR",persons:[]},
    {text:"Charge all devices the night before departure",badge:"",deadline:"2026-06-24",time:"21:00",cost:0,costCurrency:"INR",persons:[]},
    {text:"Confirm Surat → Mumbai overnight transport booking",badge:"urgent",deadline:"2026-06-23",time:"",cost:0,costCurrency:"INR",persons:[]},
  ]},
];

// ══════════════════════════════════════════════════
// MODAL STATE
// ══════════════════════════════════════════════════
let editMode=null,targetSection=null,renameTarget=null,selectedPersonColor=PERSON_COLORS[0],calTaskSelections={};
let currentView='checklist',calViewYear=2026,calViewMonth=5; // 0-indexed month (May=4, Jun=5)
let dayPopup=null;

// ══════════════════════════════════════════════════
// INIT
// ══════════════════════════════════════════════════
function init(){
  loadState();
  if(!state.sections||state.sections.length===0){
    state.sections=defaultData.map(s=>({title:s.title,items:s.items.map(it=>({...it}))}));
  }
  // Seed Kashyap & Riddhi if no people yet
  if(!state.people||state.people.length===0){
    state.people=DEFAULT_PEOPLE.map(p=>({...p}));
  }
  if(!state.currency)state.currency='USD';
  if(!state.fxRate)state.fxRate=84;
  // init calendar month to current or trip start
  calViewYear=state.calViewYear||2026;
  calViewMonth=state.calViewMonth!=null?state.calViewMonth:5;
  const fxEl=document.getElementById('fx-rate-input');
  if(fxEl)fxEl.value=state.fxRate;
  // Show Firebase banner if not configured
  if(!FIREBASE_READY) document.getElementById('fb-banner').classList.remove('hidden');
  applyTheme(); applyCurrency(); render(); renderPeopleBar(); updateCountdown(); initCover();
  initFirebase();
}

// ══════════════════════════════════════════════════
// COVER — USA FLAG VIBE
// ══════════════════════════════════════════════════
function initCover(){
  const canvas=document.getElementById('cover-canvas');
  if(!canvas)return;
  const ctx=canvas.getContext('2d');
  let W,H,raf;
  const stars=[];
  const STAR_COUNT=50;

  function resize(){W=canvas.width=canvas.offsetWidth;H=canvas.height=canvas.offsetHeight;buildStars();}

  function buildStars(){
    stars.length=0;
    for(let i=0;i<STAR_COUNT;i++){
      stars.push({x:Math.random()*W*0.38,y:Math.random()*H*0.5,r:0.8+Math.random()*1.6,alpha:0.5+Math.random()*0.5,twinkle:Math.random()*Math.PI*2,twinkleSpeed:0.02+Math.random()*0.03});
    }
  }

  let t=0;
  function frame(){
    t+=0.008;
    ctx.clearRect(0,0,W,H);

    // ── USA FLAG STRIPES (13) ──
    const stripeH=H/13;
    const stripeColors=['#BF0A30','#FFFFFF'];
    for(let i=0;i<13;i++){
      ctx.fillStyle=stripeColors[i%2];
      ctx.globalAlpha=0.92;
      ctx.fillRect(0,i*stripeH,W,stripeH+1);
    }
    ctx.globalAlpha=1;

    // ── DARK OVERLAY for readability ──
    const overlay=ctx.createLinearGradient(0,0,W,H);
    overlay.addColorStop(0,'rgba(0,0,0,0.55)');
    overlay.addColorStop(0.4,'rgba(0,10,40,0.72)');
    overlay.addColorStop(1,'rgba(0,0,0,0.62)');
    ctx.fillStyle=overlay;
    ctx.fillRect(0,0,W,H);

    // ── BLUE CANTON (top-left) ──
    const cantonW=W*0.38,cantonH=H*0.5;
    ctx.fillStyle='rgba(0,40,104,0.88)';
    ctx.fillRect(0,0,cantonW,cantonH);

    // ── STARS in canton ──
    stars.forEach(s=>{
      s.twinkle+=s.twinkleSpeed;
      const a=s.alpha*(0.7+0.3*Math.sin(s.twinkle));
      ctx.beginPath();
      drawStar(ctx,s.x,s.y,s.r);
      ctx.fillStyle=`rgba(255,255,255,${a})`;
      ctx.fill();
    });

    // ── ANIMATED WAVE / SHIMMER on stripes ──
    for(let i=0;i<13;i+=2){
      const y=i*stripeH;
      const shimmer=ctx.createLinearGradient(0,y,W,y+stripeH);
      const offset=(Math.sin(t+i*0.4)*0.5+0.5)*0.6;
      shimmer.addColorStop(Math.max(0,offset-0.25),'transparent');
      shimmer.addColorStop(offset,'rgba(255,255,255,0.06)');
      shimmer.addColorStop(Math.min(1,offset+0.25),'transparent');
      ctx.fillStyle=shimmer;
      ctx.fillRect(0,y,W,stripeH);
    }

    // ── RADIAL GLOW center ──
    const glow=ctx.createRadialGradient(W/2,H/2,0,W/2,H/2,W*0.5);
    glow.addColorStop(0,'rgba(255,220,100,0.07)');
    glow.addColorStop(1,'transparent');
    ctx.fillStyle=glow;
    ctx.fillRect(0,0,W,H);

    raf=requestAnimationFrame(frame);
  }

  function drawStar(ctx,cx,cy,r){
    const spikes=5,outer=r*2.5,inner=r;
    let rot=Math.PI/2*3,step=Math.PI/spikes;
    ctx.beginPath();
    ctx.moveTo(cx,cy-outer);
    for(let i=0;i<spikes;i++){
      ctx.lineTo(cx+Math.cos(rot)*outer,cy+Math.sin(rot)*outer);
      rot+=step;
      ctx.lineTo(cx+Math.cos(rot)*inner,cy+Math.sin(rot)*inner);
      rot+=step;
    }
    ctx.closePath();
  }

  resize();
  frame();
  window.addEventListener('resize',()=>{resize();});
}

// ══════════════════════════════════════════════════
// VIEW SWITCHING
// ══════════════════════════════════════════════════
function switchView(v){
  currentView=v;
  ['checklist','person','calendar','budget'].forEach(name=>{
    document.getElementById('view-'+name).style.display=name===v?'block':'none';
    document.getElementById('tab-'+name).classList.toggle('active',name===v);
  });
  if(v==='person')renderPersonView();
  if(v==='calendar')renderCalendarView();
  if(v==='budget')renderBudgetView();
}

// ══════════════════════════════════════════════════
// FIREBASE INIT & REAL-TIME LISTENER
// ══════════════════════════════════════════════════
function initFirebase(){
  if(!FIREBASE_READY){setSyncStatus('local');return;}
  try{
    firebase.initializeApp(FIREBASE_CONFIG);
    db=firebase.firestore();
    setSyncStatus('connecting');
    db.collection('trip').doc('shared').get().then(doc=>{
      if(doc.exists){
        const remote=doc.data();
        // Only use remote if it has content; merge carefully
        state=Object.assign({},state,remote);
        localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
      } else {
        // First ever load — seed Firestore with defaults
        state.lastModified=Date.now(); lastWriteTs=state.lastModified;
        db.collection('trip').doc('shared').set(state);
      }
      reRenderAll(); setupRealtimeListener();
    }).catch(e=>{console.warn('Firestore fetch:',e);setSyncStatus('error');});
  }catch(e){console.warn('Firebase init:',e);setSyncStatus('error');}
}
function setupRealtimeListener(){
  if(!db)return;
  db.collection('trip').doc('shared').onSnapshot(snap=>{
    if(!snap.exists)return;
    if(snap.metadata.hasPendingWrites)return;   // echoed back our own write
    const remote=snap.data();
    if(remote.lastModified&&remote.lastModified===lastWriteTs)return; // still ours
    state=remote;
    localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
    const fxEl=document.getElementById('fx-rate-input');
    if(fxEl)fxEl.value=state.fxRate||84;
    applyTheme();applyCurrency();reRenderAll();
    flashSyncPulse();
  },err=>{console.warn('Firestore listener:',err);setSyncStatus('error');});
  setSyncStatus('live');
}
function setSyncStatus(s){
  const dot=document.getElementById('sync-dot'),lbl=document.getElementById('sync-label');
  if(!dot||!lbl)return;
  dot.className='sync-dot';
  ({local:['','Local only'],connecting:['connecting','Connecting…'],live:['live','🟢 Live sync'],error:['error','🔴 Sync error']}[s]||['',s]).forEach((v,i)=>{if(i===0&&v)dot.classList.add(v);if(i===1)lbl.textContent=v;});
}
function flashSyncPulse(){const d=document.getElementById('sync-dot');if(d){d.style.transform='scale(1.7)';setTimeout(()=>d.style.transform='',300);}}
function openFirebaseModal(){document.getElementById('firebase-modal').classList.remove('hidden');}
function closeFirebaseModal(){document.getElementById('firebase-modal').classList.add('hidden');}
function reRenderAll(){
  render();renderPeopleBar();updateCountdown();
  const fxEl=document.getElementById('fx-rate-input');if(fxEl)fxEl.value=state.fxRate||84;
  applyCurrency();
  if(currentView==='person')renderPersonView();
  if(currentView==='calendar')renderCalendarView();
  if(currentView==='budget')renderBudgetView();
}

// ══════════════════════════════════════════════════
// BUDGET VIEW
// ══════════════════════════════════════════════════
const SCOL=['#c9a84c','#3aade0','#e05cb0','#4a9e6b','#e05c5c','#7b6fe0','#e08c3a','#3adecb','#a0c850','#d4c43a','#5cb85c'];
function renderBudgetView(){
  const sym=state.currency==='INR'?'₹':'$';
  const loc=state.currency==='INR'?'en-IN':undefined;
  let total=0,locked=0,pending=0,free=0,costed=0;
  state.sections.forEach((s,si)=>s.items.forEach((it,ii)=>{
    const c=costInDisplay(it.cost||0,it.costCurrency||'USD');
    if(c>0){costed++;total+=c;if(state.checks[`${si}-${ii}`])locked+=c;else pending+=c;}else free++;
  }));
  const pct=v=>total>0?Math.round(v/total*100):0;
  // Cards
  document.getElementById('budget-cards').innerHTML=`
    <div class="budget-card"><div class="budget-card-accent" style="background:var(--gold)"></div><div class="budget-card-icon">💰</div><div class="budget-card-label">Total Budget</div><div class="budget-card-value" style="color:var(--gold)">${sym}${total.toLocaleString(loc)}</div><div class="budget-card-sub">${costed} tasks with cost</div></div>
    <div class="budget-card"><div class="budget-card-accent" style="background:var(--green)"></div><div class="budget-card-icon">✅</div><div class="budget-card-label">Locked In</div><div class="budget-card-value" style="color:var(--green)">${sym}${locked.toLocaleString(loc)}</div><div class="budget-card-sub">${pct(locked)}% of budget</div></div>
    <div class="budget-card"><div class="budget-card-accent" style="background:var(--blue)"></div><div class="budget-card-icon">⏳</div><div class="budget-card-label">Still Pending</div><div class="budget-card-value" style="color:var(--blue)">${sym}${pending.toLocaleString(loc)}</div><div class="budget-card-sub">${pct(pending)}% of budget</div></div>
    <div class="budget-card"><div class="budget-card-accent" style="background:var(--muted)"></div><div class="budget-card-icon">📋</div><div class="budget-card-label">Uncosted Tasks</div><div class="budget-card-value" style="color:var(--muted)">${free}</div><div class="budget-card-sub">No estimate set</div></div>`;
  // Section bars
  const sdata=state.sections.map((s,si)=>{
    const cost=s.items.reduce((a,it)=>a+costInDisplay(it.cost||0,it.costCurrency||'USD'),0);
    const done=s.items.reduce((a,it,ii)=>a+(state.checks[`${si}-${ii}`]?costInDisplay(it.cost||0,it.costCurrency||'USD'):0),0);
    return{title:s.title,cost,done,idx:si};
  }).filter(s=>s.cost>0).sort((a,b)=>b.cost-a.cost);
  const maxC=sdata[0]?.cost||1;
  document.getElementById('budget-sections').innerHTML=sdata.length?sdata.map(s=>{
    const col=SCOL[s.idx%SCOL.length];
    const bW=Math.round(s.cost/maxC*100);
    const dW=s.cost>0?Math.round(s.done/s.cost*bW):0;
    return `<div class="budget-bar-row">
      <div class="budget-bar-label" title="${esc(s.title)}">${esc(s.title)}</div>
      <div class="budget-bar-track">
        <div class="budget-bar-fill" style="width:${bW}%;background:${col}28;border:1px solid ${col}55"></div>
        <div class="budget-bar-done" style="width:${dW}%;background:${col}"></div>
      </div>
      <div class="budget-bar-amount">${sym}${s.cost.toLocaleString(loc)}</div>
      <div class="budget-bar-pct">${total>0?Math.round(s.cost/total*100):0}%</div>
    </div>`;
  }).join(''):'<div class="empty-state">No sections with estimated costs yet</div>';
  // Person cards
  const pdata=state.people.map(p=>{
    let t=0,d=0,n=0;
    state.sections.forEach((s,si)=>s.items.forEach((it,ii)=>{
      if((it.persons||[]).includes(p.id)){const c=costInDisplay(it.cost||0,it.costCurrency||'USD');t+=c;n++;if(state.checks[`${si}-${ii}`])d+=c;}
    }));
    return{p,t,d,n};
  });
  document.getElementById('budget-persons').innerHTML=pdata.length
    ?`<div class="budget-person-grid">${pdata.map(({p,t,d,n})=>`
    <div class="budget-person-card">
      <div class="budget-person-accent" style="background:${p.color}"></div>
      <div class="budget-person-top">
        <div class="budget-person-avatar" style="background:${p.color};color:#fff">${personInitials(p.name)}</div>
        <div><div class="budget-person-name" style="color:${p.color}">${esc(p.name)}</div><div class="budget-person-stat">${n} assigned tasks</div></div>
      </div>
      <div class="budget-person-total" style="color:${p.color}">${sym}${t.toLocaleString(loc)}</div>
      <div class="budget-person-stat" style="margin-top:3px">Locked in: ${sym}${d.toLocaleString(loc)}</div>
      <div class="budget-person-bar"><div class="budget-person-bar-fill" style="width:${t>0?Math.round(d/t*100):0}%;background:${p.color}"></div></div>
    </div>`).join('')}</div>`
    :'<div class="empty-state">No travellers added yet</div>';
  // Badge breakdown
  const bdg={urgent:{label:'Urgent',t:0,n:0,col:'var(--red)'},visa:{label:'Visa',t:0,n:0,col:'var(--gold)'},optional:{label:'Optional',t:0,n:0,col:'var(--muted)'},'':{label:'Normal',t:0,n:0,col:'var(--blue)'}};
  state.sections.forEach(s=>s.items.forEach(it=>{const c=costInDisplay(it.cost||0,it.costCurrency||'USD');const k=it.badge||'';if(bdg[k]){bdg[k].t+=c;bdg[k].n++;}}));
  document.getElementById('budget-badges').innerHTML=Object.values(bdg).map(b=>`
    <div class="budget-badge-card"><div class="budget-badge-label">${b.label} Tasks</div><div class="budget-badge-val" style="color:${b.col}">${sym}${b.t.toLocaleString(loc)}</div><div class="budget-badge-count">${b.n} tasks</div></div>`).join('');
}

// ══════════════════════════════════════════════════
// PERSON VIEW
// ══════════════════════════════════════════════════
function renderPersonView(){
  const c=document.getElementById('pv-container');
  if(!state.people||state.people.length===0){
    c.innerHTML=`<div class="pv-empty"><span class="pv-empty-icon">👤</span>No travellers added yet.<br><br><button class="btn btn-gold" onclick="openPersonModal()">＋ Add Travellers</button></div>`;
    return;
  }
  let html='';
  // per-person blocks
  state.people.forEach(person=>{
    const tasks=[];
    state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{
      if((item.persons||[]).includes(person.id))tasks.push({item,si,ii,sectionTitle:s.title});
    }));
    const done=tasks.filter(({si,ii})=>state.checks[`${si}-${ii}`]).length;
    html+=`<div class="pv-person-block">
      <div class="pv-person-header" style="border-color:${person.color}40">
        <div class="pv-avatar" style="background:${person.color};color:#fff">${personInitials(person.name)}</div>
        <div class="pv-name" style="color:${person.color}">${esc(person.name)}</div>
        <div class="pv-stats">${done}/${tasks.length} done</div>
      </div>`;
    if(tasks.length===0){
      html+=`<div class="empty-state">No tasks assigned to ${esc(person.name)} yet</div>`;
    } else {
      tasks.forEach(({item,si,ii,sectionTitle})=>{
        html+=renderPvItem(item,si,ii,sectionTitle);
      });
    }
    html+='</div>';
  });

  // unassigned tasks
  const unassigned=[];
  state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{
    if(!item.persons||item.persons.length===0)unassigned.push({item,si,ii,sectionTitle:s.title});
  }));
  if(unassigned.length>0){
    const unDone=unassigned.filter(({si,ii})=>state.checks[`${si}-${ii}`]).length;
    html+=`<div class="pv-unassigned"><div class="pv-unassigned-header">Unassigned Tasks (${unDone}/${unassigned.length} done)</div>`;
    unassigned.forEach(({item,si,ii,sectionTitle})=>{html+=renderPvItem(item,si,ii,sectionTitle);});
    html+='</div>';
  }
  c.innerHTML=html;
}

function renderPvItem(item,si,ii,sectionTitle){
  const key=`${si}-${ii}`;
  const checked=state.checks[key]?'checked':'';
  const deadlineHtml=item.deadline?`<span class="item-deadline">${formatDate(item.deadline)}${item.time?' '+formatTime(item.time):''}</span>`:'';
  const costHtml=item.cost>0?`<span class="item-cost">${formatCost(item.cost,item.costCurrency||'USD')}${item.costLabel?' '+item.costLabel:''}</span>`:'';
  return `<div class="pv-item ${checked}" id="pv-item-${si}-${ii}">
    <div class="pv-item-check" onclick="toggleItemPv(${si},${ii})">
      <div class="item-box"></div>
      <div class="item-main">
        <div class="item-text">${esc(item.text)}</div>
        <div class="item-meta">
          <span class="pv-section-label">${esc(sectionTitle)}</span>
          ${deadlineHtml}${costHtml}
        </div>
      </div>
    </div>
  </div>`;
}

function toggleItemPv(si,ii){
  const key=`${si}-${ii}`;
  state.checks[key]=!state.checks[key];
  saveState();
  updateProgress();updateTotalCost();
  // re-render entire person view to update counts
  renderPersonView();
  // also update checklist if rendered
  const el=document.getElementById(`item-${si}-${ii}`);
  if(el)el.outerHTML=renderItemHTML(state.sections[si].items[ii],si,ii);
}

// ══════════════════════════════════════════════════
// CALENDAR VIEW (inline month grid)
// ══════════════════════════════════════════════════
const MONTHS=['January','February','March','April','May','June','July','August','September','October','November','December'];
const DOW=['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];

function calViewPrev(){calViewMonth--;if(calViewMonth<0){calViewMonth=11;calViewYear--;}state.calViewMonth=calViewMonth;state.calViewYear=calViewYear;saveState();renderCalendarView();}
function calViewNext(){calViewMonth++;if(calViewMonth>11){calViewMonth=0;calViewYear++;}state.calViewMonth=calViewMonth;state.calViewYear=calViewYear;saveState();renderCalendarView();}

function renderCalendarView(){
  calViewYear=state.calViewYear||2026;
  calViewMonth=state.calViewMonth!=null?state.calViewMonth:5;
  document.getElementById('cal-view-month-label').textContent=`${MONTHS[calViewMonth]} ${calViewYear}`;

  // build task map: date-string → [{item,si,ii,sectionTitle}]
  const taskMap={};
  state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{
    if(!item.deadline)return;
    if(!taskMap[item.deadline])taskMap[item.deadline]=[];
    taskMap[item.deadline].push({item,si,ii,sectionTitle:s.title});
  }));

  // legend
  const legendEl=document.getElementById('cal-legend');
  legendEl.innerHTML=state.people.map(p=>`<span><span class="cal-legend-dot" style="background:${p.color}"></span>${esc(p.name)}</span>`).join('');

  const today=new Date();
  const firstDay=new Date(calViewYear,calViewMonth,1).getDay();
  const daysInMonth=new Date(calViewYear,calViewMonth+1,0).getDate();
  const prevDays=new Date(calViewYear,calViewMonth,0).getDate();

  let html='';
  DOW.forEach(d=>{html+=`<div class="cal-dow">${d}</div>`;});

  // prev month padding
  for(let i=0;i<firstDay;i++){
    const d=prevDays-firstDay+1+i;
    const prevMonth=calViewMonth===0?11:calViewMonth-1;
    const prevYear=calViewMonth===0?calViewYear-1:calViewYear;
    const ds=`${prevYear}-${String(prevMonth+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    html+=renderCalCell(d,ds,taskMap,true,false);
  }
  // current month
  for(let d=1;d<=daysInMonth;d++){
    const ds=`${calViewYear}-${String(calViewMonth+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const isToday=today.getFullYear()===calViewYear&&today.getMonth()===calViewMonth&&today.getDate()===d;
    html+=renderCalCell(d,ds,taskMap,false,isToday);
  }
  // next month padding
  const totalCells=Math.ceil((firstDay+daysInMonth)/7)*7;
  const remaining=totalCells-firstDay-daysInMonth;
  for(let d=1;d<=remaining;d++){
    const nextMonth=calViewMonth===11?0:calViewMonth+1;
    const nextYear=calViewMonth===11?calViewYear+1:calViewYear;
    const ds=`${nextYear}-${String(nextMonth+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    html+=renderCalCell(d,ds,taskMap,true,false);
  }
  document.getElementById('cal-view-grid').innerHTML=html;
}

function renderCalCell(dayNum,dateStr,taskMap,otherMonth,isToday){
  const tasks=taskMap[dateStr]||[];
  const maxShow=2;
  const overflow=tasks.length-maxShow;
  let chipsHtml='';
  tasks.slice(0,maxShow).forEach(({item,si,ii})=>{
    const done=state.checks[`${si}-${ii}`];
    // pick colour: first person assigned, else badge colour, else default
    let bg='var(--blue-bg)',col='var(--blue)',border='var(--blue-border)';
    if(item.badge==='urgent'){bg='var(--red-bg)';col='var(--red)';border='var(--red-border)';}
    else if(item.badge==='visa'){bg='rgba(201,168,76,.1)';col='var(--gold)';border='rgba(201,168,76,.22)';}
    const pid=(item.persons||[])[0];
    const p=pid?personById(pid):null;
    if(p){bg=p.color+'22';col=p.color;border=p.color+'44';}
    chipsHtml+=`<div class="cal-task-chip${done?' done':''}" style="background:${bg};color:${col};border:1px solid ${border}" onclick="showDayPopup('${dateStr}',event)" title="${esc(item.text)}">${esc(item.text.length>28?item.text.slice(0,26)+'…':item.text)}</div>`;
  });
  if(overflow>0)chipsHtml+=`<div class="cal-overflow" onclick="showDayPopup('${dateStr}',event)">+${overflow} more</div>`;
  const dateDisplay=isToday?`<span class="cal-date is-today">${dayNum}</span>`:`<span class="cal-date">${dayNum}</span>`;
  return `<div class="cal-cell${otherMonth?' other-month':''}${isToday?' today':''}" data-date="${dateStr}">${dateDisplay}${chipsHtml}</div>`;
}

function showDayPopup(dateStr,evt){
  closeDayPopup();
  const taskMap={};
  state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{
    if(!item.deadline)return;
    if(!taskMap[item.deadline])taskMap[item.deadline]=[];
    taskMap[item.deadline].push({item,si,ii,sectionTitle:s.title});
  }));
  const tasks=taskMap[dateStr]||[];
  if(!tasks.length)return;
  const dt=new Date(dateStr+'T00:00:00');
  const label=dt.toLocaleDateString('en-GB',{weekday:'short',day:'numeric',month:'short',year:'numeric'});
  let itemsHtml=tasks.map(({item,si,ii,sectionTitle})=>{
    const done=state.checks[`${si}-${ii}`];
    return `<div class="day-popup-item">
      <div class="item-box${done?' checked':''}" style="${done?'background:var(--gold);border-color:var(--gold)':'border:1.5px solid var(--border2)'};width:15px;height:15px;border-radius:3px;flex-shrink:0;margin-top:1px;" onclick="toggleItemPopup(${si},${ii},'${dateStr}',event)"></div>
      <div><div style="font-size:12px;color:var(--text);${done?'text-decoration:line-through;color:var(--muted)':''}">${esc(item.text)}</div><div style="font-size:10px;color:var(--muted)">${esc(sectionTitle)}${item.time?' · '+formatTime(item.time):''}</div></div>
    </div>`;
  }).join('');
  const pop=document.createElement('div');
  pop.className='day-popup';
  pop.id='day-popup';
  pop.innerHTML=`<button class="day-popup-close" onclick="closeDayPopup()">✕</button><div class="day-popup-title">${label}</div>${itemsHtml}`;
  // position near click
  document.body.appendChild(pop);
  const x=Math.min(evt.clientX,window.innerWidth-300);
  const y=Math.min(evt.clientY+8,window.innerHeight-pop.offsetHeight-20);
  pop.style.left=x+'px'; pop.style.top=(y<10?10:y)+'px';
  dayPopup=pop;
  setTimeout(()=>document.addEventListener('click',outsidePopupClick),10);
}
function outsidePopupClick(e){if(dayPopup&&!dayPopup.contains(e.target)){closeDayPopup();}}
function closeDayPopup(){const p=document.getElementById('day-popup');if(p)p.remove();dayPopup=null;document.removeEventListener('click',outsidePopupClick);}
function toggleItemPopup(si,ii,dateStr,evt){
  evt.stopPropagation();
  const key=`${si}-${ii}`;
  state.checks[key]=!state.checks[key];
  saveState();updateProgress();updateTotalCost();
  renderCalendarView();
  showDayPopup(dateStr,{clientX:evt.clientX,clientY:evt.clientY});
}

// ══════════════════════════════════════════════════
// THEME & CURRENCY
// ══════════════════════════════════════════════════
function toggleTheme(){state.theme=state.theme==='dark'?'light':'dark';saveState();applyTheme();}
function applyTheme(){document.documentElement.setAttribute('data-theme',state.theme);document.getElementById('theme-btn').textContent=state.theme==='dark'?'☀️':'🌙';}
function setCurrency(c){state.currency=c;saveState();applyCurrency();render();if(currentView==='person')renderPersonView();if(currentView==='budget')renderBudgetView();}
function applyCurrency(){document.getElementById('cur-inr').classList.toggle('active',state.currency==='INR');document.getElementById('cur-usd').classList.toggle('active',state.currency==='USD');}
function getRate(){const v=parseFloat(document.getElementById('fx-rate-input')?.value);return(v&&v>0)?v:(state.fxRate||84);}
function onFxChange(){state.fxRate=parseFloat(document.getElementById('fx-rate-input').value)||84;saveState();render();updateTotalCost();if(currentView==='person')renderPersonView();if(currentView==='budget')renderBudgetView();}
function formatCost(cost,cc){if(!cost)return'';const rate=getRate();if(state.currency==='INR'){const inr=cc==='USD'?Math.round(cost*rate):cost;return'₹'+inr.toLocaleString('en-IN');}else{const usd=cc==='INR'?(cost/rate).toFixed(0):cost;return'$'+Number(usd).toLocaleString();}}
function costInDisplay(cost,cc){const rate=getRate();if(state.currency==='INR'){return cc==='USD'?Math.round(cost*rate):cost;}else{return cc==='INR'?Math.round(cost/rate):cost;}}

// ══════════════════════════════════════════════════
// PEOPLE
// ══════════════════════════════════════════════════
function personById(id){return state.people.find(p=>p.id===id);}
function personInitials(name){return name.split(' ').map(w=>w[0]).join('').toUpperCase().slice(0,2);}
function renderPeopleBar(){
  const c=document.getElementById('people-chips');
  c.innerHTML=state.people.map(p=>`<span class="person-chip" style="background:${p.color}22;color:${p.color}"><span class="chip-avatar" style="background:${p.color};color:#fff">${personInitials(p.name)}</span>${esc(p.name)}</span>`).join('');
}
function openPersonModal(){selectedPersonColor=PERSON_COLORS[state.people.length%PERSON_COLORS.length];renderExistingPeople();renderColorSwatches();document.getElementById('f-person-name').value='';document.getElementById('person-modal').classList.remove('hidden');document.getElementById('f-person-name').focus();}
function closePersonModal(){document.getElementById('person-modal').classList.add('hidden');renderPeopleBar();render();if(currentView==='person')renderPersonView();}
function renderExistingPeople(){const c=document.getElementById('existing-people');if(!state.people.length){c.innerHTML='<div style="font-size:12px;color:var(--muted);margin-bottom:10px">No travellers added yet</div>';return;}c.innerHTML=state.people.map(p=>`<div class="existing-person-row"><div class="ep-avatar" style="background:${p.color};color:#fff">${personInitials(p.name)}</div><span class="ep-name">${esc(p.name)}</span><button class="ep-del" onclick="deletePerson('${p.id}')">✕</button></div>`).join('');}
function renderColorSwatches(){document.getElementById('color-swatches').innerHTML=PERSON_COLORS.map(c=>`<div class="color-swatch${c===selectedPersonColor?' selected':''}" style="background:${c}" onclick="selectColor('${c}')"></div>`).join('');}
function selectColor(c){selectedPersonColor=c;renderColorSwatches();}
function addPerson(){const name=document.getElementById('f-person-name').value.trim();if(!name)return;state.people.push({id:'p'+Date.now(),name,color:selectedPersonColor});selectedPersonColor=PERSON_COLORS[state.people.length%PERSON_COLORS.length];saveState();renderExistingPeople();renderColorSwatches();document.getElementById('f-person-name').value='';document.getElementById('f-person-name').focus();}
function deletePerson(id){state.people=state.people.filter(p=>p.id!==id);state.sections.forEach(s=>s.items.forEach(it=>{it.persons=(it.persons||[]).filter(pid=>pid!==id);}));saveState();renderExistingPeople();}

// ══════════════════════════════════════════════════
// RENDER CHECKLIST
// ══════════════════════════════════════════════════
function render(){const container=document.getElementById('sections');container.innerHTML='';state.sections.forEach((s,si)=>renderSection(container,s,si));updateProgress();updateTotalCost();}

function renderSection(container,section,si){
  const div=document.createElement('div');div.className='section open';div.dataset.si=si;
  const done=section.items.filter((_,ii)=>state.checks[`${si}-${ii}`]).length;
  const sCost=sectionTotalCostDisplay(si);
  const cb=sCost>0?`<span class="section-cost-badge">~${state.currency==='INR'?'₹':'$'}${sCost.toLocaleString(state.currency==='INR'?'en-IN':undefined)}</span>`:'';
  div.innerHTML=`<div class="section-header" onclick="handleSectionHeaderClick(event,${si})">
    <span class="section-num">${String(si+1).padStart(2,'0')}</span>
    <div class="section-title-wrap"><span class="section-title">${esc(section.title)}</span></div>
    <div class="section-actions" onclick="event.stopPropagation()">${cb}<span class="section-count">${done}/${section.items.length}</span>
      <button class="section-rename-btn" onclick="openRename(${si})">✏️</button>
      <button class="section-add-btn" onclick="openAddItem(${si})">＋</button>
      <button class="section-del-btn" onclick="deleteSection(${si})">✕</button>
    </div><span class="section-chevron">▲</span></div>
    <div class="section-body" id="section-body-${si}">
      ${section.items.length===0?'<div class="empty-state">No tasks yet</div>':''}
      ${section.items.map((item,ii)=>renderItemHTML(item,si,ii)).join('')}
    </div>`;
  container.appendChild(div);
}

function renderItemHTML(item,si,ii){
  const key=`${si}-${ii}`;const checked=state.checks[key]?'checked':'';
  const badgeHtml=item.badge?`<span class="item-badge badge-${item.badge}">${item.badge}</span>`:'';
  let deadlineHtml='';
  if(item.deadline){
    const dl=new Date(item.deadline+'T00:00:00'),now=new Date();now.setHours(0,0,0,0);
    const diff=Math.ceil((dl-now)/86400000);
    let cls='',label='';
    if(diff<0){cls='overdue';label=`⚠ Overdue (${formatDate(item.deadline)})`;}
    else if(diff===0){cls='soon';label=`⚑ Due today${item.time?' at '+formatTime(item.time):''}`;}
    else if(diff<=7){cls='soon';label=`⚑ In ${diff}d — ${formatDate(item.deadline)}${item.time?' '+formatTime(item.time):''}`;}
    else{label=`📅 ${formatDate(item.deadline)}${item.time?' '+formatTime(item.time):''}`;}
    deadlineHtml=`<span class="item-deadline ${cls}">${label}</span>`;
  }
  const costHtml=item.cost>0?`<span class="item-cost">${formatCost(item.cost,item.costCurrency||'USD')}${item.costLabel?' '+item.costLabel:''}</span>`:'';
  const personsHtml=(item.persons||[]).length>0?`<div class="item-persons">${(item.persons||[]).map(pid=>{const p=personById(pid);if(!p)return'';return`<span class="person-tag" style="background:${p.color}22;color:${p.color}"><span class="pt-dot" style="background:${p.color}"></span>${esc(p.name)}</span>`;}).join('')}</div>`:'';
  const calHtml=item.deadline?`<span class="cal-link" onclick="quickCalLink(${si},${ii})">📅 Cal</span>`:'';
  return `<div class="item ${checked}" id="item-${si}-${ii}">
    <div class="item-check-area" onclick="toggleItem(${si},${ii})"><div class="item-box"></div>
      <div class="item-main"><div class="item-text">${esc(item.text)}</div>
        <div class="item-meta">${badgeHtml}${deadlineHtml}${costHtml}${calHtml}</div>${personsHtml}</div>
    </div>
    <div class="item-actions">
      <button class="item-btn" onclick="openEditItem(${si},${ii})">✏️</button>
      <button class="item-btn del" onclick="deleteItem(${si},${ii})">✕</button>
    </div></div>`;
}

function handleSectionHeaderClick(e,si){if(e.target.closest('.section-actions'))return;e.currentTarget.closest('.section').classList.toggle('open');}
function toggleItem(si,ii){const key=`${si}-${ii}`;state.checks[key]=!state.checks[key];saveState();const el=document.getElementById(`item-${si}-${ii}`);if(el)el.outerHTML=renderItemHTML(state.sections[si].items[ii],si,ii);updateProgress();updateTotalCost();updateSectionCount(si);if(currentView==='budget')renderBudgetView();}
function updateSectionCount(si){const s=state.sections[si];if(!s)return;const done=s.items.filter((_,ii)=>state.checks[`${si}-${ii}`]).length;const el=document.querySelector(`.section[data-si="${si}"] .section-count`);if(el)el.textContent=`${done}/${s.items.length}`;}
function updateProgress(){let total=0,done=0;state.sections.forEach((s,si)=>s.items.forEach((_,ii)=>{total++;if(state.checks[`${si}-${ii}`])done++;}));const pct=total?Math.round((done/total)*100):0;document.getElementById('progress-fill').style.width=pct+'%';document.getElementById('progress-text').textContent=`${done} of ${total} done`;document.getElementById('progress-pct').textContent=pct+'%';}
function sectionTotalCostDisplay(si){return(state.sections[si]?.items||[]).reduce((a,it)=>a+costInDisplay(it.cost||0,it.costCurrency||'USD'),0);}
function updateTotalCost(){let total=0;state.sections.forEach(s=>s.items.forEach(it=>total+=costInDisplay(it.cost||0,it.costCurrency||'USD')));const sym=state.currency==='INR'?'₹':'$';const d=document.getElementById('total-cost-display');const v=document.getElementById('total-cost-val');if(total>0){d.style.display='flex';v.textContent=sym+total.toLocaleString(state.currency==='INR'?'en-IN':undefined);}else d.style.display='none';}

// ══════════════════════════════════════════════════
// ADD / EDIT ITEM MODAL
// ══════════════════════════════════════════════════
function buildPersonsPicker(sel){const c=document.getElementById('f-persons-picker');if(!state.people.length){c.innerHTML='<span style="font-size:12px;color:var(--muted)">Add travellers first</span>';return;}c.innerHTML=state.people.map(p=>`<span class="pp-chip ${(sel||[]).includes(p.id)?'selected':'unselected'}" style="color:${p.color}" data-pid="${p.id}" onclick="togglePP(this)">${'<span class="pp-dot" style="background:'+p.color+'"></span>'}${esc(p.name)}</span>`).join('');}
function togglePP(el){el.classList.toggle('selected');el.classList.toggle('unselected');}
function getSelectedPersons(){return[...document.querySelectorAll('#f-persons-picker .pp-chip.selected')].map(el=>el.dataset.pid);}
function openAddItem(si){editMode=null;targetSection=si;document.getElementById('item-modal-title').textContent='Add Task';['f-text','f-deadline','f-time','f-badge','f-cost','f-cost-label'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});document.getElementById('f-cost-currency').value=state.currency;const sel=document.getElementById('f-section');sel.innerHTML=state.sections.map((s,i)=>`<option value="${i}" ${i===si?'selected':''}>${esc(s.title)}</option>`).join('');buildPersonsPicker([]);document.getElementById('item-modal').classList.remove('hidden');document.getElementById('f-text').focus();}
function openEditItem(si,ii){editMode={si,ii};const item=state.sections[si].items[ii];document.getElementById('item-modal-title').textContent='Edit Task';document.getElementById('f-text').value=item.text;document.getElementById('f-deadline').value=item.deadline||'';document.getElementById('f-time').value=item.time||'';document.getElementById('f-badge').value=item.badge||'';document.getElementById('f-cost').value=item.cost||'';document.getElementById('f-cost-label').value=item.costLabel||'';document.getElementById('f-cost-currency').value=item.costCurrency||'USD';const sel=document.getElementById('f-section');sel.innerHTML=state.sections.map((s,i)=>`<option value="${i}" ${i===si?'selected':''}>${esc(s.title)}</option>`).join('');buildPersonsPicker(item.persons||[]);document.getElementById('item-modal').classList.remove('hidden');document.getElementById('f-text').focus();}
function saveItem(){const text=document.getElementById('f-text').value.trim();if(!text){document.getElementById('f-text').focus();return;}const badge=document.getElementById('f-badge').value,deadline=document.getElementById('f-deadline').value,time=document.getElementById('f-time').value,cost=parseFloat(document.getElementById('f-cost').value)||0,costLabel=document.getElementById('f-cost-label').value.trim(),costCurrency=document.getElementById('f-cost-currency').value,sectionIdx=parseInt(document.getElementById('f-section').value),persons=getSelectedPersons();const obj={text,badge,deadline,time,cost,costLabel,costCurrency,persons};if(editMode){const{si,ii}=editMode;if(si===sectionIdx){state.sections[si].items[ii]=obj;}else{state.sections[si].items.splice(ii,1);const wasChecked=state.checks[`${si}-${ii}`];delete state.checks[`${si}-${ii}`];state.sections[sectionIdx].items.push(obj);if(wasChecked)state.checks[`${sectionIdx}-${state.sections[sectionIdx].items.length-1}`]=true;reindexChecks();}}else{state.sections[sectionIdx].items.push(obj);}saveState();closeModal();render();if(currentView==='person')renderPersonView();if(currentView==='calendar')renderCalendarView();}
function closeModal(){document.getElementById('item-modal').classList.add('hidden');editMode=null;}
function openAddSection(){document.getElementById('f-section-name').value='';document.getElementById('section-modal').classList.remove('hidden');document.getElementById('f-section-name').focus();}
function saveSection(){const n=document.getElementById('f-section-name').value.trim();if(!n)return;state.sections.push({title:n,items:[]});saveState();closeSectionModal();render();}
function closeSectionModal(){document.getElementById('section-modal').classList.add('hidden');}
function openRename(si){renameTarget=si;document.getElementById('f-rename-name').value=state.sections[si].title;document.getElementById('rename-modal').classList.remove('hidden');document.getElementById('f-rename-name').focus();}
function doRename(){const n=document.getElementById('f-rename-name').value.trim();if(!n)return;state.sections[renameTarget].title=n;saveState();closeRenameModal();render();}
function closeRenameModal(){document.getElementById('rename-modal').classList.add('hidden');renameTarget=null;}
function deleteItem(si,ii){if(!confirm(`Delete "${state.sections[si].items[ii].text}"?`))return;state.sections[si].items.splice(ii,1);reindexChecks();saveState();render();}
function deleteSection(si){if(!confirm(`Delete section "${state.sections[si].title}" and all its tasks?`))return;state.sections.splice(si,1);reindexChecks();saveState();render();}
function reindexChecks(){const r={};state.sections.forEach((s,si)=>s.items.forEach((_,ii)=>{const k=`${si}-${ii}`;if(state.checks[k])r[k]=true;}));state.checks=r;}
function resetAll(){if(!confirm('Reset all checks?'))return;state.checks={};saveState();render();if(currentView==='person')renderPersonView();if(currentView==='calendar')renderCalendarView();}

// ══════════════════════════════════════════════════
// GOOGLE CALENDAR
// ══════════════════════════════════════════════════
function gcalUrl(title,date,time,desc){let start,end;if(time){const d=date.replace(/-/g,''),t=time.replace(':','')+'00',dt=new Date(date+'T'+time+':00');dt.setHours(dt.getHours()+1);const et=dt.getHours().toString().padStart(2,'0')+dt.getMinutes().toString().padStart(2,'0')+'00';start=d+'T'+t;end=d+'T'+et;}else{const d=date.replace(/-/g,'');start=d;end=d;}return'https://calendar.google.com/calendar/render?'+new URLSearchParams({action:'TEMPLATE',text:'✈ '+title,dates:start+'/'+end,details:desc||'Trip prep task'}).toString();}
function quickCalLink(si,ii){const item=state.sections[si].items[ii];if(!item.deadline)return;window.open(gcalUrl(item.text,item.deadline,item.time,`Section: ${state.sections[si].title}`),'_blank');}
function openCalModal(){calTaskSelections={};const rows=[];state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{if(!item.deadline)return;const key=`${si}-${ii}`;calTaskSelections[key]=true;rows.push(`<div class="cal-task-row"><input type="checkbox" id="cal-${key}" checked onchange="calToggle('${key}',this.checked)"><label class="cal-task-label" for="cal-${key}">${esc(item.text)}</label><span class="cal-task-date">${formatDate(item.deadline)}${item.time?' '+formatTime(item.time):''}</span></div>`);}));document.getElementById('cal-task-list').innerHTML=rows.length?rows.join(''):'<div class="empty-state">No tasks have deadlines set</div>';updateCalSelCount();document.getElementById('cal-modal').classList.remove('hidden');}
function calToggle(key,val){calTaskSelections[key]=val;updateCalSelCount();}
function calSelectAll(v){Object.keys(calTaskSelections).forEach(k=>calTaskSelections[k]=v);document.querySelectorAll('#cal-task-list input[type=checkbox]').forEach(cb=>cb.checked=v);updateCalSelCount();}
function updateCalSelCount(){document.getElementById('cal-sel-count').textContent=Object.values(calTaskSelections).filter(Boolean).length+' selected';}
function closeCalModal(){document.getElementById('cal-modal').classList.add('hidden');}
function exportSelectedToGcal(){const sel=[];state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{if(item.deadline&&calTaskSelections[`${si}-${ii}`])sel.push({item,si});}));if(!sel.length){alert('No tasks selected');return;}if(sel.length===1){window.open(gcalUrl(sel[0].item.text,sel[0].item.deadline,sel[0].item.time,'Trip prep'),'_blank');return;}const toOpen=sel.slice(0,5);if(sel.length>5)alert(`Opening first 5 of ${sel.length}. Allow popups if needed.`);toOpen.forEach(({item,si},i)=>setTimeout(()=>window.open(gcalUrl(item.text,item.deadline,item.time,'Trip prep'),'_blank'),i*300));}
function downloadICS(){const sel=[];state.sections.forEach((s,si)=>s.items.forEach((item,ii)=>{if(item.deadline&&calTaskSelections[`${si}-${ii}`])sel.push({item,sectionTitle:s.title});}));if(!sel.length){alert('No tasks selected');return;}const lines=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//TripChecklist//EN','CALSCALE:GREGORIAN'];sel.forEach(({item,sectionTitle})=>{const d=item.deadline.replace(/-/g,'');let ds,de;if(item.time){const t=item.time.replace(':','')+'00',dt=new Date(item.deadline+'T'+item.time+':00');dt.setHours(dt.getHours()+1);const et=dt.getHours().toString().padStart(2,'0')+dt.getMinutes().toString().padStart(2,'0')+'00';ds='DTSTART:'+d+'T'+t;de='DTEND:'+d+'T'+et;}else{ds='DTSTART;VALUE=DATE:'+d;de='DTEND;VALUE=DATE:'+d;}lines.push('BEGIN:VEVENT','UID:trip-'+Date.now()+'-'+Math.random().toString(36).slice(2)+'@checklist',ds,de,'SUMMARY:✈ '+item.text,'DESCRIPTION:Section: '+sectionTitle,'END:VEVENT');});lines.push('END:VCALENDAR');const blob=new Blob([lines.join('\r\n')],{type:'text/calendar'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='trip-checklist.ics';a.click();}

// ══════════════════════════════════════════════════
// COUNTDOWN & UTILS
// ══════════════════════════════════════════════════
function updateCountdown(){const dep=new Date('2026-06-25T00:00:00'),now=new Date();now.setHours(0,0,0,0);const diff=Math.ceil((dep-now)/86400000);document.getElementById('countdown-days').textContent=diff>0?diff:diff===0?'Today!':'Departed';}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');}
function formatDate(d){if(!d)return'';return new Date(d+'T00:00:00').toLocaleDateString('en-GB',{day:'numeric',month:'short',year:'numeric'});}
function formatTime(t){if(!t)return'';const[h,m]=t.split(':');const hr=parseInt(h);return`${hr%12||12}:${m} ${hr>=12?'PM':'AM'}`;}

// ══════════════════════════════════════════════════
// KEYBOARD & ESCAPE
// ══════════════════════════════════════════════════
document.addEventListener('keydown',e=>{if(e.key==='Escape'){closeModal();closeSectionModal();closeRenameModal();closePersonModal();closeCalModal();closeFirebaseModal();closeDayPopup();}});
['item-modal','section-modal','rename-modal','person-modal','cal-modal','firebase-modal'].forEach(id=>{document.getElementById(id).addEventListener('click',e=>{if(e.target===e.currentTarget)e.target.classList.add('hidden');});});
document.getElementById('f-person-name').addEventListener('keydown',e=>{if(e.key==='Enter')addPerson();});

init();
</script>
</body>
</html>
