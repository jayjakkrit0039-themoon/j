<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ระบบจัดซื้อสาขา Pro</title>
<link href="https://fonts.googleapis.com/css2?family=Sarabun:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&family=Chakra+Petch:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #08090d;
  --bg2: #0f1117;
  --surface: #13161f;
  --surface2: #1a1e2e;
  --surface3: #222640;
  --border: #252a3d;
  --border2: #303660;
  --accent: #f5a623;
  --accent2: #ff6b35;
  --blue: #4f8ef7;
  --green: #22c55e;
  --red: #ef4444;
  --purple: #a78bfa;
  --cyan: #22d3ee;
  --text: #e8eaf0;
  --text2: #8892a4;
  --text3: #525d72;
  --font: 'Sarabun', sans-serif;
  --head: 'Chakra Petch', sans-serif;
  --radius: 12px;
  --shadow: 0 4px 24px rgba(0,0,0,0.5);
}
* { margin:0; padding:0; box-sizing:border-box; }
body { font-family:var(--font); background:var(--bg); color:var(--text); min-height:100vh; }

/* ─── TOPBAR ─── */
.topbar {
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  height: 60px;
  display: flex;
  align-items: center;
  padding: 0 28px;
  gap: 20px;
  position: sticky; top:0; z-index:200;
}
.logo { font-family:var(--head); font-size:17px; font-weight:700; display:flex; align-items:center; gap:10px; }
.logo-dot { width:10px; height:10px; border-radius:50%; background:var(--accent); box-shadow:0 0 10px var(--accent); animation:pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.6;transform:scale(1.4)} }
.topbar-center { flex:1; display:flex; justify-content:center; }
.mode-tabs { display:flex; background:var(--bg2); border:1px solid var(--border); border-radius:10px; padding:4px; gap:4px; }
.mode-tab { padding:7px 22px; border-radius:8px; cursor:pointer; font-size:13px; font-weight:600; color:var(--text2); transition:.2s; font-family:var(--head); letter-spacing:.5px; }
.mode-tab.active { background:var(--accent); color:#000; }
.topbar-right { display:flex; align-items:center; gap:14px; }
.clock-box { font-family:var(--head); font-size:13px; color:var(--cyan); background:var(--bg2); border:1px solid var(--border); border-radius:8px; padding:6px 14px; }
.live-badge { font-size:11px; font-family:var(--head); color:var(--green); background:rgba(34,197,94,.1); border:1px solid rgba(34,197,94,.25); border-radius:20px; padding:4px 12px; display:flex; align-items:center; gap:6px; }
.live-dot { width:6px; height:6px; border-radius:50%; background:var(--green); animation:pulse 1.5s infinite; }

/* ─── LAYOUT ─── */
.layout { display:grid; grid-template-columns:240px 1fr; min-height:calc(100vh - 60px); }

/* ─── SIDEBAR ─── */
.sidebar { background:var(--surface); border-right:1px solid var(--border); padding:20px 0; position:sticky; top:60px; height:calc(100vh - 60px); overflow-y:auto; }
.sidebar-group { padding:10px 18px 6px; font-size:10px; font-family:var(--head); color:var(--text3); letter-spacing:1.5px; text-transform:uppercase; }
.nav-item { display:flex; align-items:center; gap:10px; padding:10px 20px; cursor:pointer; font-size:14px; color:var(--text2); border-left:3px solid transparent; transition:.15s; position:relative; }
.nav-item:hover { background:var(--surface2); color:var(--text); }
.nav-item.active { color:var(--accent); border-left-color:var(--accent); background:rgba(245,166,35,.06); }
.nav-item .nav-icon { font-size:17px; width:22px; text-align:center; }
.nav-badge { margin-left:auto; background:var(--accent2); color:#fff; font-size:10px; padding:2px 8px; border-radius:10px; font-family:var(--head); }

/* ─── MAIN ─── */
.main { padding:28px; overflow-y:auto; background:var(--bg2); }
.page { display:none; animation:fadeUp .25s ease; }
.page.active { display:block; }
@keyframes fadeUp { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:none} }

/* ─── PAGE HEADER ─── */
.page-head { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:28px; }
.page-title { font-family:var(--head); font-size:24px; font-weight:700; }
.page-sub { font-size:13px; color:var(--text2); margin-top:4px; }

/* ─── STATS ─── */
.stats { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-bottom:28px; }
.stat { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); padding:20px; transition:border-color .2s; cursor:default; }
.stat:hover { border-color:var(--border2); }
.stat-label { font-size:11px; color:var(--text2); font-family:var(--head); letter-spacing:.8px; text-transform:uppercase; margin-bottom:10px; }
.stat-val { font-size:30px; font-family:var(--head); font-weight:700; }
.stat-sub { font-size:12px; color:var(--text3); margin-top:4px; }
.c-accent { color:var(--accent); }
.c-green  { color:var(--green); }
.c-blue   { color:var(--blue); }
.c-red    { color:var(--red); }
.c-purple { color:var(--purple); }
.c-cyan   { color:var(--cyan); }

/* ─── CARD ─── */
.card { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; margin-bottom:24px; }
.card-head { padding:16px 22px; border-bottom:1px solid var(--border); display:flex; align-items:center; justify-content:space-between; }
.card-title { font-size:14px; font-weight:700; display:flex; align-items:center; gap:8px; }
.card-body { padding:22px; }

/* ─── FORM ─── */
.form-grid { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
.form-grid-3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:16px; }
.fg { display:flex; flex-direction:column; gap:6px; }
.fg.full { grid-column:1/-1; }
label { font-size:11px; color:var(--text2); font-family:var(--head); letter-spacing:.7px; text-transform:uppercase; }
input, select, textarea {
  background:var(--surface2); border:1px solid var(--border); border-radius:9px;
  padding:10px 14px; color:var(--text); font-family:var(--font); font-size:14px;
  width:100%; transition:border-color .15s, box-shadow .15s;
}
input:focus, select:focus, textarea:focus { outline:none; border-color:var(--accent); box-shadow:0 0 0 3px rgba(245,166,35,.12); }
select option { background:var(--surface2); }
textarea { resize:vertical; min-height:60px; }

/* ─── CATEGORY TABS ─── */
.cat-tabs { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:20px; }
.cat-tab { padding:8px 18px; border-radius:30px; border:1px solid var(--border); font-size:13px; font-weight:600; cursor:pointer; color:var(--text2); transition:.2s; display:flex; align-items:center; gap:6px; }
.cat-tab:hover { border-color:var(--border2); color:var(--text); }
.cat-tab.active { color:#000; border-color:transparent; }
.cat-tab[data-cat="meat"]     { --tc: #ef4444; }
.cat-tab[data-cat="dry"]      { --tc: #f59e0b; }
.cat-tab[data-cat="sauce"]    { --tc: #a78bfa; }
.cat-tab[data-cat="produce"]  { --tc: #22c55e; }
.cat-tab[data-cat="other"]    { --tc: #22d3ee; }
.cat-tab.active { background:var(--tc); }

/* ─── PRODUCT GRID ─── */
.product-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(180px,1fr)); gap:14px; }
.prod-card {
  background:var(--surface2); border:2px solid var(--border); border-radius:12px;
  padding:16px; text-align:center; transition:.2s; cursor:default;
}
.prod-card.selected { border-color:var(--accent); background:rgba(245,166,35,.06); box-shadow:0 0 14px rgba(245,166,35,.15); }
.prod-emoji { font-size:32px; margin-bottom:8px; }
.prod-name { font-size:14px; font-weight:700; margin-bottom:3px; }
.prod-unit { font-size:11px; color:var(--text2); margin-bottom:6px; }
.prod-price { font-family:var(--head); font-size:13px; color:var(--accent); font-weight:700; margin-bottom:12px; }
.qty-ctrl { display:flex; align-items:center; justify-content:center; gap:8px; margin-bottom:8px; }
.qty-btn {
  width:30px; height:30px; border-radius:8px; border:1px solid var(--border);
  background:var(--surface); color:var(--text); font-size:17px; cursor:pointer;
  display:flex; align-items:center; justify-content:center; transition:.15s;
}
.qty-btn:hover { background:var(--surface3); border-color:var(--border2); }
.qty-num { font-family:var(--head); font-size:16px; font-weight:700; min-width:30px; text-align:center; }
.prod-note-input {
  background:var(--surface); border:1px solid var(--border); border-radius:7px;
  padding:5px 9px; color:var(--text2); font-family:var(--font); font-size:12px;
  width:100%; margin-top:6px; resize:none; min-height:44px;
}
.prod-note-input::placeholder { color:var(--text3); }
.prod-note-input:focus { border-color:var(--accent); color:var(--text); outline:none; }

/* ─── SUMMARY TABLE ─── */
.sum-wrap { background:var(--surface2); border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; margin-top:20px; }
table { width:100%; border-collapse:collapse; }
th { padding:10px 16px; font-size:10px; font-family:var(--head); color:var(--text3); text-transform:uppercase; letter-spacing:.8px; background:rgba(255,255,255,.02); border-bottom:1px solid var(--border); text-align:left; }
td { padding:11px 16px; font-size:13px; border-bottom:1px solid rgba(37,42,61,.6); vertical-align:top; }
tr:last-child td { border-bottom:none; }
tr:hover td { background:rgba(255,255,255,.01); }

/* ─── STATUS BADGE ─── */
.badge { display:inline-flex; align-items:center; gap:5px; padding:3px 11px; border-radius:20px; font-size:12px; font-family:var(--head); font-weight:500; }
.badge-pending  { background:rgba(245,166,35,.15); color:var(--accent); border:1px solid rgba(245,166,35,.3); }
.badge-approved { background:rgba(34,197,94,.15);  color:var(--green);  border:1px solid rgba(34,197,94,.3); }
.badge-rejected { background:rgba(239,68,68,.15);  color:var(--red);    border:1px solid rgba(239,68,68,.3); }

/* ─── BUTTONS ─── */
.btn { display:inline-flex; align-items:center; gap:7px; padding:9px 20px; border-radius:9px; border:none; cursor:pointer; font-family:var(--font); font-size:13px; font-weight:700; transition:.15s; }
.btn-primary { background:var(--accent); color:#000;
