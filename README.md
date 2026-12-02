# RedForge-Gym
<!doctype html>
<html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"></head><body>
<title>Jadwal PT RedForge</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600&family=Barlow+Condensed:wght@600;700;800&display=swap">
<style>
/* Layout: band merah penuh dengan bar akun di atas. Tiga tampilan dalam satu halaman: jadwal (trainer, portofolio, kalender, panel jam), masuk (Client / PT), dashboard PT. */
:root{
  --bg:#FBF2F1;
  --surface:#FFFFFF;
  --surface-2:#FDF7F6;
  --ink:#2B1011;
  --muted:#775A5C;
  --line:#EBD2D0;
  --red:#D01F2B;
  --red-deep:#A5101A;
  --red-soft:#FBDCDA;
  --red-text:#B3121C;
  --on-red:#FFFFFF;
  --hero-bg:#C8141F;
  --busy:#7F6866;
  --busy-bg:#F1E6E5;
  --focus:#2B1011;
  --font-display:'Barlow Condensed','Arial Narrow',Impact,sans-serif;
  --font-body:'Barlow',system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#190A0B;
    --surface:#261214;
    --surface-2:#2E1517;
    --ink:#FBE9E7;
    --muted:#C39B9B;
    --line:#47252A;
    --red:#E02D38;
    --red-deep:#C2222D;
    --red-soft:#4A171B;
    --red-text:#FF8087;
    --on-red:#FFFFFF;
    --hero-bg:#8E0F18;
    --busy:#B79B9C;
    --busy-bg:#321B1D;
    --focus:#FBE9E7;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#190A0B;
  --surface:#261214;
  --surface-2:#2E1517;
  --ink:#FBE9E7;
  --muted:#C39B9B;
  --line:#47252A;
  --red:#E02D38;
  --red-deep:#C2222D;
  --red-soft:#4A171B;
  --red-text:#FF8087;
  --on-red:#FFFFFF;
  --hero-bg:#8E0F18;
  --busy:#B79B9C;
  --busy-bg:#321B1D;
  --focus:#FBE9E7;
  color-scheme:dark;
}
[hidden]{display:none!important}
*,*::before,*::after{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:var(--font-body);font-size:16px;line-height:1.45}
button,input,textarea{font-family:inherit}
:focus-visible{outline:3px solid var(--focus);outline-offset:2px}

.wrap{
  max-width:1120px;margin:0 auto;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
}

/* Hero (merah di kedua tema, tombol putih bertulisan merah tua) */
.hero{
  background-color:var(--hero-bg);
  background-image:repeating-linear-gradient(115deg,transparent 0 26px,rgba(255,255,255,.05) 26px 52px);
  color:#fff;
  margin-top:calc(-1 * env(safe-area-inset-top,0px));
  padding-top:calc(env(safe-area-inset-top,0px) + 1.5rem);
  padding-bottom:2.25rem;
}
.hero :focus-visible{outline-color:#fff}
.topbar{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px 16px;margin:0 0 1.5rem}
.brand{display:flex;align-items:center;gap:10px;margin:0;font-family:var(--font-display);font-weight:700;font-size:1.05rem;letter-spacing:.2em;text-transform:uppercase}
.brand svg{width:34px;height:20px;flex:none}
.auth{display:flex;flex-wrap:wrap;align-items:center;gap:8px}
.hello{font-size:.9rem;font-weight:600;overflow-wrap:anywhere}
.abtn{appearance:none;border:1.5px solid rgba(255,255,255,.75);background:transparent;color:#fff;border-radius:8px;padding:8px 14px;font-size:.9rem;font-weight:600;cursor:pointer}
.abtn:hover{background:rgba(255,255,255,.16)}
.abtn.solid{background:#fff;color:#9E1219;border-color:#fff}
.abtn.solid:hover{background:#FBDCDA}
.hero h1{margin:0;font-family:var(--font-display);font-weight:800;text-transform:uppercase;font-size:clamp(2.7rem,9vw,4.8rem);line-height:.95;letter-spacing:.01em;text-wrap:balance}
.lead{margin:1rem 0 0;max-width:36rem;font-size:1.05rem;color:rgba(255,255,255,.92)}
.today{display:inline-block;margin:1.25rem 0 0;padding:6px 12px;border:1.5px solid rgba(255,255,255,.55);border-radius:6px;font-size:.88rem;font-weight:600;letter-spacing:.02em}

/* Main */
main.wrap{padding-block:28px 40px}
.view{display:grid;gap:28px}
h2{margin:0 0 12px;font-family:var(--font-display);font-weight:700;font-size:1.55rem;letter-spacing:.03em;text-transform:uppercase}
h3{margin:0}
.card{min-width:0;padding:16px;border:1px solid var(--line);border-radius:12px;background:var(--surface)}
.stack{display:grid;gap:14px}
.row{display:flex;flex-wrap:wrap;align-items:center;gap:8px}
.hintx{font-size:.82rem;color:var(--muted)}
.notice{margin:0;padding:10px 14px;border-radius:8px;background:var(--red-soft);overflow-wrap:anywhere}
.warn{margin:0 0 12px;padding:10px 14px;border-radius:8px;background:var(--busy-bg);color:var(--muted);font-size:.9rem}

/* Buttons and fields */
.btn{appearance:none;border:1.5px solid var(--red);border-radius:8px;background:var(--red);color:var(--on-red);padding:10px 16px;font-size:.95rem;font-weight:600;cursor:pointer;transition:background-color .15s}
.btn:hover{background:var(--red-deep);border-color:var(--red-deep)}
.btn.ghost{background:transparent;color:var(--red-text)}
.btn.ghost:hover{background:var(--red-soft);border-color:var(--red)}
.btn.small{padding:7px 12px;font-size:.85rem}
.fld{display:grid;gap:4px;min-width:0}
.fld label,.lab{font-size:.84rem;font-weight:600}
.in{width:100%;min-width:0;padding:10px 12px;border:1.5px solid var(--line);border-radius:8px;background:var(--surface);color:var(--ink);font-size:1rem}
textarea.in{resize:vertical;min-height:110px;line-height:1.45}
.in:focus-visible{border-color:var(--red)}

/* Trainer */
.trainers{display:grid;gap:10px;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr))}
.tcard{appearance:none;display:flex;gap:12px;align-items:flex-start;text-align:left;min-width:0;padding:12px;border:1.5px solid var(--line);border-radius:10px;background:var(--surface);color:var(--ink);cursor:pointer;transition:border-color .15s,background-color .15s}
.tcard:hover{border-color:var(--red)}
.av{flex:none;display:grid;place-items:center;width:44px;height:44px;border-radius:50%;background:var(--red-soft);color:var(--red-text);font-family:var(--font-display);font-weight:800;font-size:1.2rem;letter-spacing:.03em}
.tcard .tx{display:flex;flex-direction:column;gap:1px;min-width:0}
.tcard b{font-size:1.02rem;font-weight:600}
.tcard .fc{font-size:.9rem;color:var(--muted);overflow-wrap:anywhere}
.tcard small{margin-top:4px;font-size:.78rem;color:var(--muted)}
.tcard[aria-pressed="true"]{background:var(--red);border-color:var(--red);color:var(--on-red)}
.tcard[aria-pressed="true"] .fc,.tcard[aria-pressed="true"] small{color:rgba(255,255,255,.9)}
.tcard[aria-pressed="true"] .av{background:rgba(255,255,255,.22);color:#fff}

/* Portofolio */
.pf{display:grid;gap:14px}
.pfhead{display:flex;flex-wrap:wrap;align-items:center;gap:12px 16px}
.pfhead .av{width:60px;height:60px;font-size:1.6rem}
.pfhead h3{font-family:var(--font-display);font-weight:800;font-size:1.9rem;letter-spacing:.02em;text-transform:uppercase;line-height:1}
.pfhead .fc{margin:3px 0 0;color:var(--muted);overflow-wrap:anywhere}
.exp{margin-left:auto;display:flex;align-items:baseline;gap:6px;color:var(--muted);font-size:.9rem}
.exp b{font-family:var(--font-display);font-weight:800;font-size:2rem;line-height:1;color:var(--red-text)}
.bio{margin:0;max-width:70ch;overflow-wrap:anywhere}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{padding:3px 10px;border-radius:999px;background:var(--red-soft);color:var(--red-text);font-size:.8rem;font-weight:600}
.pfcols{display:grid;gap:18px}
@media (min-width:760px){.pfcols{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}}
.pfcols h4{margin:0 0 8px;font-family:var(--font-display);font-weight:700;font-size:1.05rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.lic,.ach{margin:0;padding:0;list-style:none;display:grid;gap:8px}
.lic li{display:grid;gap:1px;min-width:0;padding:8px 10px;border-left:3px solid var(--red);border-radius:0 6px 6px 0;background:var(--surface-2)}
.lic .ln{font-weight:600;overflow-wrap:anywhere}
.lic .lm{font-size:.85rem;color:var(--muted);overflow-wrap:anywhere}
.tag{justify-self:start;margin-top:3px;padding:1px 7px;border-radius:4px;background:var(--busy-bg);color:var(--busy);font-size:.7rem;font-weight:600;letter-spacing:.06em;text-transform:uppercase}
.ach li{position:relative;padding-left:16px;overflow-wrap:anywhere}
.ach li::before{content:"";position:absolute;left:0;top:.55em;width:7px;height:7px;border-radius:2px;background:var(--red)}
.empty{margin:0;font-size:.9rem;color:var(--muted)}
.sample-note{margin:0;font-size:.8rem;color:var(--muted)}

/* Terdekat */
.next{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px 16px;margin:0 0 12px;padding:12px 14px;border-radius:10px;background:var(--red-soft)}
.next p{margin:0;min-width:0}

/* Board */
.board{display:grid;gap:16px}
@media (min-width:900px){.board{grid-template-columns:minmax(0,1.2fr) minmax(0,1fr);align-items:start}}
.calhead{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:12px}
.calhead h3{font-family:var(--font-display);font-weight:800;font-size:clamp(1.6rem,5vw,2.1rem);letter-spacing:.02em;text-transform:uppercase;line-height:1}
.navs{display:flex;gap:6px}
.nav{appearance:none;display:grid;place-items:center;width:40px;height:40px;border:1px solid var(--line);border-radius:8px;background:var(--surface);color:var(--ink);cursor:pointer}
.nav:hover:not(:disabled){border-color:var(--red);color:var(--red-text)}
.nav:disabled{opacity:.35;cursor:default}
.nav svg{width:18px;height:18px}

.grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px}
.wd{padding:4px 0 6px;text-align:center;font-size:.74rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--muted)}
.wd:last-child{color:var(--red-text)}
.day{appearance:none;display:flex;flex-direction:column;justify-content:space-between;gap:4px;min-width:0;min-height:58px;padding:6px;border:1px solid var(--line);border-radius:8px;background:var(--surface-2);color:var(--ink);text-align:left;cursor:pointer}
.day .n{font-family:var(--font-display);font-weight:700;font-size:1.25rem;line-height:1}
.day .c{font-size:.72rem;font-weight:600;line-height:1.1;color:var(--red-text);min-height:.8rem}
.day .u{display:none}
.bar{height:3px;border-radius:2px;background:var(--red-soft);overflow:hidden}
.bar i{display:block;height:100%;background:var(--red)}
.day:hover:not(:disabled){border-color:var(--red)}
.day:disabled{cursor:default}
.day[data-kind="past"]{opacity:.4}
.day[data-kind="off"]{background:var(--busy-bg)}
.day[data-kind="off"] .c,.day[data-kind="full"] .c{color:var(--muted)}
.day[data-kind="off"] .bar,.day[data-kind="full"] .bar,.day[data-kind="past"] .bar{visibility:hidden}
.day[data-today="true"] .n::after{content:"";display:inline-block;width:6px;height:6px;margin-left:5px;border-radius:50%;background:var(--red);vertical-align:middle}
.day[aria-pressed="true"]{background:var(--red);border-color:var(--red);color:var(--on-red)}
.day[aria-pressed="true"] .c{color:var(--on-red)}
.day[aria-pressed="true"] .n::after{background:#fff}
.day[aria-pressed="true"] .bar{background:rgba(255,255,255,.3)}
.day[aria-pressed="true"] .bar i{background:#fff}
@media (min-width:600px){
  .day{min-height:78px;padding:8px}
  .day .u{display:inline}
  .day .c{font-size:.8rem}
}

/* Panel jam */
.phead{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:8px 16px;padding-bottom:12px;margin-bottom:12px;border-bottom:1px solid var(--line)}
.pd{display:flex;align-items:baseline;gap:10px;flex-wrap:wrap}
.dow{font-family:var(--font-display);font-weight:700;font-size:1.3rem;letter-spacing:.06em;text-transform:uppercase;color:var(--red-text)}
.dnum{font-family:var(--font-display);font-weight:800;font-size:4.2rem;line-height:.85;color:var(--red-text)}
.mon{font-weight:600;color:var(--muted)}
.stat{display:flex;align-items:baseline;gap:6px;color:var(--muted);font-size:.9rem}
.stat b{font-family:var(--font-display);font-weight:800;font-size:2rem;line-height:1;color:var(--ink)}
.who{margin:0 0 10px;font-size:.92rem;color:var(--muted)}
.who b{color:var(--ink);font-weight:600}
.legend{display:flex;flex-wrap:wrap;gap:6px 16px;margin:0 0 14px;padding:0;list-style:none;font-size:.8rem;color:var(--muted)}
.legend li{display:flex;align-items:center;gap:6px}
.sw{display:inline-block;width:14px;height:14px;border-radius:4px;border:1.5px solid var(--red);background:var(--surface)}
.sw.b{border-color:transparent;background:var(--busy-bg);outline:1px solid var(--line)}
.sw.p{background:var(--red)}
.sw.m{border-style:dashed;background:var(--red-soft)}
.grp{margin:14px 0 8px;font-family:var(--font-display);font-weight:700;font-size:1rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.slots{display:grid;gap:8px;grid-template-columns:repeat(auto-fill,minmax(130px,1fr))}
.slot{appearance:none;display:flex;flex-direction:column;gap:2px;min-width:0;padding:10px 12px;border:1.5px solid var(--red);border-radius:8px;background:var(--surface);color:var(--red-text);text-align:left;cursor:pointer;transition:background-color .15s}
.slot .t{font-family:var(--font-display);font-weight:700;font-size:1.2rem;line-height:1.1;font-variant-numeric:tabular-nums}
.slot .s{font-size:.74rem;font-weight:600;letter-spacing:.05em;text-transform:uppercase}
.slot:hover:not(:disabled){background:var(--red-soft)}
.slot[aria-pressed="true"]{background:var(--red);border-color:var(--red);color:var(--on-red)}
.slot:disabled{border-color:transparent;background:var(--busy-bg);color:var(--busy);cursor:default}
.slot:disabled .t{text-decoration:line-through}
.slot.mine:disabled{border:1.5px dashed var(--red);background:var(--red-soft);color:var(--red-text)}
.slot.mine:disabled .t{text-decoration:none}
.note{margin:0;padding:14px;border-radius:8px;background:var(--busy-bg);color:var(--muted)}
.sum{margin-top:18px;padding:14px;border:1.5px solid var(--red);border-radius:10px;background:var(--surface-2);display:grid;gap:10px}
.sumt{margin:0;font-family:var(--font-display);font-weight:700;font-size:1.05rem;letter-spacing:.12em;text-transform:uppercase;color:var(--red-text)}
.sumw{margin:0;overflow-wrap:anywhere}

/* Daftar (booking saya, booking masuk) */
.inc{margin:0;padding:0;list-style:none;display:grid;gap:8px}
.inc li{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:6px 12px;padding:10px 12px;border:1px solid var(--line);border-radius:8px;background:var(--surface-2)}
.inc .w{font-weight:600}
.inc .c2{color:var(--muted);overflow-wrap:anywhere}

/* Masuk */
.lgrid{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr))}
.lcard{display:grid;gap:12px;align-content:start}
.rtag{margin:0;font-family:var(--font-display);font-weight:700;font-size:1rem;letter-spacing:.16em;text-transform:uppercase;color:var(--red-text)}
.lcard h3{font-family:var(--font-display);font-weight:800;font-size:1.8rem;letter-spacing:.02em;text-transform:uppercase;line-height:1}
.lcard p{margin:0}
.alist{display:grid;gap:12px}
.admrow{display:grid;gap:8px;padding:12px;border:1px solid var(--line);border-radius:8px;background:var(--surface-2)}
.admtop{display:flex;flex-wrap:wrap;justify-content:space-between;gap:4px 12px}
.hits{display:flex;flex-wrap:wrap;gap:6px}

/* Dashboard PT */
.dgrid{display:grid;gap:16px}
@media (min-width:900px){.dgrid{grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);align-items:start}}
.lrow{display:grid;gap:8px;padding:10px;border:1px solid var(--line);border-radius:8px;background:var(--surface-2);min-width:0}
@media (min-width:560px){.lrow{grid-template-columns:minmax(0,2fr) minmax(0,2fr) 84px auto;align-items:center}}
.arow{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:8px;align-items:center}
.sub{margin:0;font-family:var(--font-display);font-weight:700;font-size:1.1rem;letter-spacing:.12em;text-transform:uppercase;color:var(--muted)}

/* Halaman login */
.loginwrap{max-width:460px;width:100%;margin:0 auto}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:4px;padding:4px;border-radius:10px;background:var(--busy-bg)}
.seg button{appearance:none;border:0;border-radius:7px;background:transparent;color:var(--muted);padding:10px 8px;font-size:.95rem;font-weight:600;cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--red);color:var(--on-red)}
.seg button:hover:not([aria-pressed="true"]){color:var(--ink)}
.pw{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:8px;align-items:center}

.foot{padding-block:0 32px;font-size:.8rem;color:var(--muted)}
.foot p{margin:0;padding-top:16px;border-top:1px solid var(--line)}

@media (prefers-reduced-motion: reduce){*{transition:none!important}}
</style>

<header class="hero">
  <div class="wrap">
    <div class="topbar">
      <p class="brand">
        <svg viewBox="0 0 34 20" aria-hidden="true"><rect x="0" y="5" width="4" height="10" rx="1" fill="currentColor"/><rect x="5" y="2" width="4" height="16" rx="1" fill="currentColor"/><rect x="9" y="9" width="16" height="2" fill="currentColor"/><rect x="25" y="2" width="4" height="16" rx="1" fill="currentColor"/><rect x="30" y="5" width="4" height="10" rx="1" fill="currentColor"/></svg>
        RedForge Gym
      </p>
      <div class="auth" id="auth"></div>
    </div>
    <h1 id="heroTitle">Masuk</h1>
    <p class="lead" id="heroLead"></p>
    <p class="today" id="today"></p>
  </div>
</header>

<main class="wrap">
  <div class="view" id="v-home">
    <section aria-labelledby="h-trainer">
      <h2 id="h-trainer">Pilih trainer</h2>
      <div class="trainers" id="trainers"></div>
    </section>
    <section aria-labelledby="h-pf">
      <h2 id="h-pf">Portofolio</h2>
      <div id="portfolio"></div>
    </section>
    <section aria-labelledby="h-jadwal">
      <h2 id="h-jadwal">Pilih tanggal dan jam</h2>
      <div class="next" id="next"></div>
      <p class="warn" id="liveNote" hidden></p>
      <div class="board">
        <div class="card" id="cal"></div>
        <div class="card" id="panel" aria-live="polite"></div>
      </div>
    </section>
    <section id="mineSec" aria-labelledby="h-mine">
      <h2 id="h-mine">Booking saya</h2>
      <div class="card" id="mine"></div>
    </section>
  </div>
  <div class="view" id="v-login" hidden></div>
  <div class="view" id="v-dash" hidden></div>
</main>

<footer class="wrap foot">
  <p>Nama trainer, portofolio, dan lisensi di halaman ini adalah data contoh. Trainer menggantinya lewat halaman profilnya setelah login.</p>
</footer>

<script>
(function(){
  'use strict';
  const DAYS=['Minggu','Senin','Selasa','Rabu','Kamis','Jumat','Sabtu'];
  const DAYS_SHORT=['Sen','Sel','Rab','Kam','Jum','Sab','Min'];
  const MONTHS=['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
  const REST_TEXT='12.00–13.00';

  /* Akun diberikan admin gym. Password tidak disimpan: hanya hash SHA-256 (salt|username|password). */
  const ACCOUNTS=[
  {
    "id": "m-darren",
    "u": "darren.alghifary",
    "role": "member",
    "name": "Darren Alghifary",
    "s": "e1816368639cdaa7",
    "h": "9ff7bbf0044d29c1387df7549421be6aa0dde936a63a326af186a8a0a78f8f7b"
  },
  {
    "id": "m-satria",
    "u": "satria.aldino",
    "role": "member",
    "name": "Satria Aldino",
    "s": "61de52d7ddaefc6d",
    "h": "da92919dcaf5ed30728ef2cafa359624904b7c8c743623a2073964a151071fd9"
  },
  {
    "id": "pt-ripal",
    "u": "pt.ripal",
    "role": "pt",
    "name": "Ripal Gunawan",
    "trainerId": "ripal",
    "s": "0642b4d3e1647077",
    "h": "20a0a2fa7d6e4d45822f39684ae45df6829f9a3d1ca8a05ebd3100572681d13e"
  },
  {
    "id": "pt-nizar",
    "u": "pt.nizar",
    "role": "pt",
    "name": "Nizar Fazary",
    "trainerId": "nizar",
    "s": "eed2c7647988f8fd",
    "h": "d28955b18ceb3f24cd1cb12c7a37ebea08eb86e01384f72d723f9e7c8bdf0171"
  },
  {
    "id": "pt-dzaira",
    "u": "pt.dzaira",
    "role": "pt",
    "name": "Dzaira Rani",
    "trainerId": "dzaira",
    "s": "d96889c47b800175",
    "h": "58f6900f65e77b7b747d3c7f17441fb0fafbc9d9e40a2ffe4218d1e42d015270"
  },
  {
    "id": "pt-wida",
    "u": "pt.wida",
    "role": "pt",
    "name": "Wida Raflesia",
    "trainerId": "wida",
    "s": "d057b4287bc30def",
    "h": "48d48f4ab173eb1a49b8be451191ef3d9d715061fb541fd28329b94b81d5951a"
  }
];

  /* Data contoh. start/end = jam kerja (sesi 1 jam), skip = jam istirahat 12.00, off = hari libur (0 = Minggu). */
  const BASE=[
    {id:'ripal',name:'Ripal Gunawan',focus:'Strength & Powerlifting',start:7,end:21,skip:[12],off:[0],sample:true,years:6,
     bio:'Fokus membangun kekuatan dasar dan teknik angkat yang aman. Cocok untuk pemula yang ingin mulai dengan benar maupun lifter yang mengejar rekor pribadi.',
     specialties:['Powerlifting','Teknik angkat','Program kekuatan'],
     licenses:[
       {n:'Sertifikasi Personal Trainer Level 1',i:'Lembaga Sertifikasi Kebugaran (contoh)',y:'2020'},
       {n:'Instruktur Dasar Powerlifting',i:'Pengurus Daerah Angkat Beban (contoh)',y:'2021'},
       {n:'Pertolongan Pertama dan CPR',i:'Lembaga Pelatihan Medis (contoh)',y:'2023'}],
     achievements:[
       'Juara 2 kelas 83 kg kejuaraan powerlifting regional (2022)',
       'Membimbing 40+ klien menaikkan total angkatan hingga 20% dalam 6 bulan',
       'Menyusun program pemula 12 minggu untuk member baru gym']},
    {id:'nizar',name:'Nizar Fazary',focus:'Hipertrofi & Bodybuilding',start:10,end:21,skip:[12],off:[1],sample:true,years:5,
     bio:'Membantu membentuk massa otot lewat latihan terstruktur, pengaturan volume, dan evaluasi progres tiap dua minggu.',
     specialties:['Hipertrofi','Split latihan','Evaluasi progres'],
     licenses:[
       {n:'Sertifikasi Personal Trainer Level 1',i:'Lembaga Sertifikasi Kebugaran (contoh)',y:'2021'},
       {n:'Pelatih Kebugaran Tingkat Lanjut',i:'Akademi Kebugaran Nasional (contoh)',y:'2022'}],
     achievements:[
       'Finalis kategori men’s physique kompetisi bodybuilding daerah (2023)',
       'Menjalankan kelas kelompok hipertrofi bulanan di gym',
       'Mendampingi 30+ klien dalam program penambahan massa otot 16 minggu']},
    {id:'dzaira',name:'Dzaira Rani',focus:'Penurunan Berat Badan & HIIT',start:6,end:21,skip:[12],off:[0],sample:true,years:4,
     bio:'Merancang latihan intensitas tinggi yang realistis dipadukan kebiasaan makan sehari-hari, supaya hasilnya bertahan lama.',
     specialties:['HIIT','Pembakaran lemak','Kebiasaan sehat'],
     licenses:[
       {n:'Sertifikasi Personal Trainer Level 1',i:'Lembaga Sertifikasi Kebugaran (contoh)',y:'2022'},
       {n:'Instruktur HIIT dan Kardio',i:'Akademi Kebugaran Nasional (contoh)',y:'2023'},
       {n:'Dasar Nutrisi untuk Pelatih',i:'Lembaga Pelatihan Gizi (contoh)',y:'2023'}],
     achievements:[
       'Mendampingi 25+ klien dalam program penurunan berat badan 12 minggu',
       'Merancang tantangan HIIT 30 hari untuk member gym',
       'Mengisi sesi edukasi kebiasaan makan sehat untuk member baru']},
    {id:'wida',name:'Wida Raflesia',focus:'Mobilitas & Pemulihan Cedera',start:8,end:21,skip:[12],off:[0,6],sample:true,years:7,
     bio:'Membantu kembali berlatih setelah cedera ringan lewat latihan mobilitas, stabilitas, dan penguatan bertahap.',
     specialties:['Mobilitas','Pemulihan cedera','Postur'],
     licenses:[
       {n:'Sertifikasi Personal Trainer Level 2',i:'Lembaga Sertifikasi Kebugaran (contoh)',y:'2019'},
       {n:'Spesialis Latihan Korektif',i:'Akademi Kebugaran Nasional (contoh)',y:'2021'},
       {n:'Instruktur Yoga Dasar',i:'Asosiasi Yoga (contoh)',y:'2020'}],
     achievements:[
       'Menangani 50+ klien program kembali berlatih pasca cedera ringan',
       'Menyusun modul peregangan dan mobilitas 15 menit untuk member gym',
       'Bekerja sama dengan fisioterapis rekanan gym untuk program lanjutan']}
  ];

  const NOW0=new Date();
  const TODAY=new Date(NOW0.getFullYear(),NOW0.getMonth(),NOW0.getDate());
  const MIN_YM=TODAY.getFullYear()*12+TODAY.getMonth();
  const MAX_YM=MIN_YM+5;
  const now=()=>new Date();

  const $=s=>document.querySelector(s);
  const pad=n=>String(n).padStart(2,'0');
  const key=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
  const key3=(t,d,h)=>t+'|'+d+'|'+h;
  const fmtHour=h=>pad(h)+'.00';
  const range=h=>fmtHour(h)+'–'+fmtHour(h+1);
  const sameDay=(a,b)=>key(a)===key(b);
  const initials=n=>n.split(' ').slice(0,2).map(w=>w.charAt(0)).join('');
  const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  const longDate=d=>DAYS[d.getDay()]+', '+d.getDate()+' '+MONTHS[d.getMonth()]+' '+d.getFullYear();
  const parseKey=k=>{const p=k.split('-').map(Number);return new Date(p[0],p[1]-1,p[2]);};
  const hoursText=t=>fmtHour(t.start)+'–'+fmtHour(t.end)+' · Istirahat '+REST_TEXT+' · Libur '+t.off.map(d=>DAYS[d]).join(', ');

  let db=null;
  const state={view:'login',tid:BASE[0].id,sel:TODAY,ym:MIN_YM,pick:null,acc:null,live:'off',notice:'',
    loginRole:'member',fails:0,lockUntil:0,draft:null,saveMsg:''};
  let bookingsDocs=new Map(),owners=new Map(),profilesMap=new Map();

  /* ---------- penyimpanan satu per satu ---------- */
  let wq=Promise.resolve();
  function queue(fn){const p=wq.then(fn);wq=p.catch(()=>{});return p;}
  function writeErrMsg(e){
    return e&&e.code==='invalid_argument'
      ?'Akun claude.ai yang membuka halaman ini hanya bisa melihat, jadi data belum bisa disimpan. Minta admin gym menaikkan akses ke Contributor.'
      :'Gagal menyimpan. Coba lagi sebentar lagi.';
  }

  /* ---------- login ---------- */
  async function sha256(s){
    const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s));
    return Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('');
  }
  function setErr(msg){
    const el=$('#lg-err');
    if(!el)return;
    el.textContent=msg||'';el.hidden=!msg;
  }
  async function doLogin(){
    const u=(($('#lg-u')||{}).value||'').trim().toLowerCase(),p=($('#lg-p')||{}).value||'';
    if(Date.now()<state.lockUntil){setErr('Terlalu banyak percobaan. Tunggu sekitar 30 detik, lalu coba lagi.');return;}
    if(!u||!p){setErr('Isi username dan password.');return;}
    if(!(window.crypto&&window.crypto.subtle)){setErr('Browser ini belum mendukung login. Gunakan browser versi terbaru.');return;}
    const acc=ACCOUNTS.filter(a=>a.u===u&&a.role===state.loginRole)[0];
    const hash=await sha256((acc?acc.s:'-')+'|'+u+'|'+p);
    if(acc&&hash===acc.h){
      state.fails=0;state.acc=acc;state.draft=null;state.saveMsg='';state.notice='';state.pick=null;
      try{sessionStorage.setItem('rf-acc',acc.id);}catch(e){}
      if(acc.role==='member')initMemberView();
      render();
      try{window.scrollTo(0,0);}catch(e){}
    }else{
      state.fails++;
      if(state.fails>=5){state.fails=0;state.lockUntil=Date.now()+30000;}
      setErr('Username atau password salah, atau akun ini bukan untuk peran yang dipilih.');
      const pw=$('#lg-p');if(pw){pw.value='';pw.focus();}
    }
  }
  function logout(){
    state.acc=null;state.draft=null;state.saveMsg='';state.notice='';state.pick=null;
    try{sessionStorage.removeItem('rf-acc');}catch(e){}
    render();
    try{window.scrollTo(0,0);}catch(e){}
  }

  /* ---------- pembersihan data dari db (data orang lain, bukan markup) ---------- */
  const str=(s,n)=>typeof s==='string'?s.slice(0,n):'';
  function cleanProfile(d){
    const o={};
    if(typeof d.focus==='string'&&d.focus.trim())o.focus=d.focus.slice(0,80);
    if(typeof d.bio==='string')o.bio=d.bio.slice(0,600);
    if(typeof d.years==='number'&&isFinite(d.years))o.years=Math.max(0,Math.min(60,Math.round(d.years)));
    if(Array.isArray(d.specialties))o.specialties=d.specialties.filter(s=>typeof s==='string'&&s.trim()).slice(0,8).map(s=>s.slice(0,40));
    if(Array.isArray(d.licenses))o.licenses=d.licenses.filter(l=>l&&typeof l==='object'&&typeof l.n==='string'&&l.n.trim()).slice(0,8).map(l=>({n:str(l.n,80),i:str(l.i,80),y:str(String(l.y==null?'':l.y),4)}));
    if(Array.isArray(d.achievements))o.achievements=d.achievements.filter(s=>typeof s==='string'&&s.trim()).slice(0,8).map(s=>s.slice(0,140));
    return o;
  }
  function cleanBooking(d){
    if(!d||typeof d.name!=='string')return null;
    const items=[];
    (Array.isArray(d.items)?d.items:[]).forEach(it=>{
      if(it&&typeof it.t==='string'&&BASE.some(b=>b.id===it.t)&&typeof it.d==='string'&&/^\d{4}-\d{2}-\d{2}$/.test(it.d)&&Number.isInteger(it.h)&&typeof it.at==='number')
        items.push({t:it.t,d:it.d,h:it.h,at:it.at});
    });
    return {name:d.name.slice(0,60),items:items};
  }

  /* ---------- data trainer dan jadwal ---------- */
  function baseOf(id){return BASE.filter(b=>b.id===id)[0];}
  function effective(t){
    const o=Object.assign({},t);
    const p=profilesMap.get(t.id);
    if(p){Object.assign(o,p);o.sample=false;}
    return o;
  }
  function trainer(){return effective(baseOf(state.tid));}
  const myId=()=>state.acc&&state.acc.role==='member'?state.acc.id:null;

  function computeOwners(){
    owners=new Map();
    bookingsDocs.forEach((doc,id)=>{
      doc.items.forEach(it=>{
        const k=key3(it.t,it.d,it.h),cur=owners.get(k);
        if(!cur||it.at<cur.at||(it.at===cur.at&&id<cur.uid))owners.set(k,{uid:id,at:it.at,name:doc.name});
      });
    });
  }
  function slotsFor(tr,date){
    if(tr.off.indexOf(date.getDay())>-1)return null;
    const dk=key(date),n=now(),out=[],me=myId();
    for(let h=tr.start;h<tr.end;h++){
      if(tr.skip.indexOf(h)>-1)continue;
      let st;
      if(new Date(date.getFullYear(),date.getMonth(),date.getDate(),h,0)<=n)st='past';
      else{
        const o=owners.get(key3(tr.id,dk,h));
        st=!o?'free':(me&&o.uid===me?'mine':'booked');
      }
      out.push({h:h,state:st});
    }
    return out;
  }
  function dayInfo(tr,date){
    const slots=slotsFor(tr,date);
    if(!slots)return {kind:'off',slots:null,free:0,total:0};
    const free=slots.filter(s=>s.state==='free').length;
    const allPast=slots.every(s=>s.state==='past');
    return {kind:allPast?'past':(free===0?'full':'open'),slots:slots,free:free,total:slots.length};
  }
  function nextAvailable(tr){
    for(let i=0;i<120;i++){
      const d=new Date(TODAY.getFullYear(),TODAY.getMonth(),TODAY.getDate()+i);
      const info=dayInfo(tr,d);
      if(info.kind==='open')return {date:d,h:info.slots.filter(x=>x.state==='free')[0].h};
    }
    return null;
  }
  function initMemberView(){
    const nx=nextAvailable(trainer());
    if(nx){state.sel=nx.date;state.ym=nx.date.getFullYear()*12+nx.date.getMonth();}
  }

  /* ---------- render: pemilihan PT dan jadwal (member) ---------- */
  function keepFocus(fn){
    const ae=document.activeElement,fk=ae&&ae.dataset?ae.dataset.k:null;
    fn();
    if(fk){const el=document.querySelector('[data-k="'+fk+'"]');if(el&&!el.disabled)el.focus();}
  }

  function portfolioHTML(t){
    let h='<article class="card pf"><div class="pfhead"><span class="av" aria-hidden="true">'+esc(initials(t.name))+'</span>'
      +'<div><h3>'+esc(t.name)+'</h3><p class="fc">'+esc(t.focus)+'</p></div>'
      +'<span class="exp"><b>'+esc(t.years||0)+'</b> tahun pengalaman</span></div>';
    if(t.bio)h+='<p class="bio">'+esc(t.bio)+'</p>';
    h+='<p class="hintx">Jam kerja '+hoursText(t)+'</p>';
    if(t.specialties&&t.specialties.length)h+='<div class="chips">'+t.specialties.map(s=>'<span class="chip">'+esc(s)+'</span>').join('')+'</div>';
    h+='<div class="pfcols"><section><h4>Lisensi dan sertifikasi</h4>';
    if(t.licenses&&t.licenses.length){
      h+='<ul class="lic">'+t.licenses.map(l=>'<li><span class="ln">'+esc(l.n)+'</span><span class="lm">'+esc(l.i)+(l.y?' · '+esc(l.y):'')+'</span>'+(t.sample?'<span class="tag">Contoh</span>':'')+'</li>').join('')+'</ul>';
    }else h+='<p class="empty">Belum ada lisensi yang dicantumkan.</p>';
    h+='</section><section><h4>Portofolio dan prestasi</h4>';
    if(t.achievements&&t.achievements.length)h+='<ul class="ach">'+t.achievements.map(a=>'<li>'+esc(a)+'</li>').join('')+'</ul>';
    else h+='<p class="empty">Belum ada portofolio yang dicantumkan.</p>';
    h+='</section></div>';
    if(t.sample)h+='<p class="sample-note">Data portofolio dan lisensi ini contoh. PT dapat menggantinya lewat halaman profilnya.</p>';
    return h+'</article>';
  }

  function renderTrainers(){
    $('#trainers').innerHTML=BASE.map(b=>{
      const t=effective(b);
      const nl=(t.licenses||[]).length;
      return '<button type="button" class="tcard" data-act="trainer" data-id="'+t.id+'" data-k="t-'+t.id+'" aria-pressed="'+(t.id===state.tid)+'">'
        +'<span class="av">'+esc(initials(t.name))+'</span>'
        +'<span class="tx"><b>'+esc(t.name)+'</b><span class="fc">'+esc(t.focus)+'</span>'
        +'<small>'+fmtHour(t.start)+'–'+fmtHour(t.end)+' · Istirahat '+REST_TEXT+' · '+nl+' lisensi</small></span></button>';
    }).join('');
  }
  function renderPortfolio(){$('#portfolio').innerHTML=portfolioHTML(trainer());}

  function renderNext(){
    const tr=trainer(),nx=nextAvailable(tr),first=tr.name.split(' ')[0];
    $('#next').innerHTML=nx
      ?'<p>Jam kosong terdekat untuk <b>'+esc(first)+'</b>: <b>'+DAYS[nx.date.getDay()]+', '+nx.date.getDate()+' '+MONTHS[nx.date.getMonth()]+'</b> pukul <b>'+fmtHour(nx.h)+'</b></p><button type="button" class="btn" data-act="jump" data-k="jump">Lihat jadwal</button>'
      :'<p>Belum ada jam kosong untuk <b>'+esc(first)+'</b> dalam waktu dekat. Coba trainer lain.</p>';
  }

  function renderLive(){
    const el=$('#liveNote');
    const msg=state.live==='off'?'Penyimpanan belum tersambung di tampilan ini, jadi jam yang sudah terisi dan booking belum bisa disimpan.'
      :state.live==='loading'?'Memuat jam yang sudah terisi…'
      :state.live==='slow'?'Data booking belum bisa dijangkau. Jam terisi mungkin belum terbaru.'
      :'';
    el.hidden=!msg;el.textContent=msg;
  }

  function renderCalendar(){
    const tr=trainer();
    const y=Math.floor(state.ym/12),m=state.ym%12;
    const lead=(new Date(y,m,1).getDay()+6)%7;
    const count=new Date(y,m+1,0).getDate();
    let h='<div class="calhead"><h3>'+MONTHS[m]+' '+y+'</h3><div class="navs">'
      +'<button type="button" class="nav" data-act="month" data-dir="-1" data-k="prev" aria-label="Bulan sebelumnya"'+(state.ym<=MIN_YM?' disabled':'')+'><svg viewBox="0 0 24 24" aria-hidden="true"><polyline points="15 5 8 12 15 19" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>'
      +'<button type="button" class="nav" data-act="month" data-dir="1" data-k="next" aria-label="Bulan berikutnya"'+(state.ym>=MAX_YM?' disabled':'')+'><svg viewBox="0 0 24 24" aria-hidden="true"><polyline points="9 5 16 12 9 19" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>'
      +'</div></div><div class="grid">';
    DAYS_SHORT.forEach(d=>{h+='<div class="wd">'+d+'</div>';});
    for(let i=0;i<lead;i++)h+='<div aria-hidden="true"></div>';
    for(let d=1;d<=count;d++){
      const date=new Date(y,m,d),info=dayInfo(tr,date);
      let label,txt='';
      if(info.kind==='open'){label=info.free+' jam kosong';txt=info.free+'<span class="u"> jam</span>';}
      else if(info.kind==='full'){label='penuh';txt='Penuh';}
      else if(info.kind==='off'){label='trainer libur';txt='Libur';}
      else label='sudah lewat';
      const pct=info.total?Math.round(info.free/info.total*100):0;
      h+='<button type="button" class="day" data-act="day" data-date="'+key(date)+'" data-k="d'+key(date)+'" data-kind="'+info.kind+'"'
        +(sameDay(date,TODAY)?' data-today="true"':'')
        +' aria-pressed="'+sameDay(date,state.sel)+'"'
        +(info.kind==='open'?'':' disabled')
        +' aria-label="'+DAYS[date.getDay()]+', '+d+' '+MONTHS[m]+' '+y+', '+label+'">'
        +'<span class="n">'+d+'</span><span class="c">'+txt+'</span>'
        +'<span class="bar"><i style="width:'+pct+'%"></i></span></button>';
    }
    $('#cal').innerHTML=h+'</div>';
  }

  function renderPanel(){
    const tr=trainer(),d=state.sel,info=dayInfo(tr,d);
    let h='';
    if(state.notice)h+='<p class="notice" role="status" style="margin-bottom:12px">'+esc(state.notice)+'</p>';
    h+='<div class="phead"><div class="pd"><span class="dow">'+DAYS[d.getDay()]+'</span><span class="dnum">'+d.getDate()+'</span><span class="mon">'+MONTHS[d.getMonth()]+' '+d.getFullYear()+'</span></div>';
    if(info.slots)h+='<div class="stat"><b>'+info.free+'</b><span>dari '+info.total+' jam kosong</span></div>';
    h+='</div><p class="who">Jadwal <b>'+esc(tr.name)+'</b> · istirahat '+REST_TEXT+'</p>';
    if(!info.slots){
      h+='<p class="note">'+esc(tr.name)+' libur setiap hari '+DAYS[d.getDay()]+'. Pilih tanggal lain atau trainer lain.</p>';
    }else{
      h+='<ul class="legend"><li><span class="sw"></span>Kosong</li><li><span class="sw b"></span>Terisi atau lewat</li><li><span class="sw m"></span>Booking Anda</li><li><span class="sw p"></span>Dipilih</li></ul>';
      const groups=[['Pagi',x=>x<11],['Siang',x=>x>=11&&x<15],['Sore',x=>x>=15&&x<18],['Malam',x=>x>=18]];
      groups.forEach(g=>{
        const list=info.slots.filter(s=>g[1](s.h));
        if(!list.length)return;
        h+='<h3 class="grp">'+g[0]+'</h3><div class="slots">';
        list.forEach(s=>{
          const picked=state.pick===s.h&&s.state==='free';
          const lab=s.state==='free'?(picked?'Dipilih':'Kosong'):(s.state==='booked'?'Terisi':(s.state==='mine'?'Booking Anda':'Lewat'));
          h+='<button type="button" class="slot'+(s.state==='mine'?' mine':'')+'" data-act="slot" data-h="'+s.h+'" data-k="s'+s.h+'" aria-pressed="'+picked+'"'+(s.state==='free'?'':' disabled')+'>'
            +'<span class="t">'+range(s.h)+'</span><span class="s">'+lab+'</span></button>';
        });
        h+='</div>';
      });
      if(state.pick!==null){
        const chosen=info.slots.filter(s=>s.h===state.pick&&s.state==='free')[0];
        if(chosen){
          h+='<div class="sum"><p class="sumt">Sesi yang Anda pilih</p><p class="sumw">'+longDate(d)+' · '+range(chosen.h)+' · '+esc(tr.name)+'</p>'
            +'<div class="row"><button type="button" class="btn" data-act="book" data-k="book">Booking sesi ini</button></div></div>';
        }else state.pick=null;
      }
    }
    $('#panel').innerHTML=h;
  }

  function renderMine(){
    const doc=bookingsDocs.get(myId());
    const n=now();
    const items=(doc?doc.items.slice():[]).filter(it=>{const d=parseKey(it.d);return new Date(d.getFullYear(),d.getMonth(),d.getDate(),it.h+1,0)>n;})
      .sort((a,b)=>(a.d+pad(a.h)).localeCompare(b.d+pad(b.h)));
    let h;
    if(!items.length)h='<p class="empty">Belum ada booking. Pilih jam kosong di kalender.</p>';
    else h='<ul class="inc">'+items.map(it=>{
      const tb=baseOf(it.t);
      return '<li><span><span class="w">'+longDate(parseKey(it.d))+'</span> <span class="c2">· '+range(it.h)+' · '+esc(tb?tb.name:'')+'</span></span>'
        +'<button type="button" class="btn ghost small" data-act="cancel" data-bk="'+esc(key3(it.t,it.d,it.h))+'">Batalkan</button></li>';
    }).join('')+'</ul>';
    $('#mine').innerHTML=h;
  }

  function renderHome(){
    keepFocus(()=>{
      renderTrainers();renderPortfolio();renderNext();renderLive();renderCalendar();renderPanel();renderMine();
    });
  }

  /* ---------- render: halaman login ---------- */
  function renderLogin(){
    const m=state.loginRole==='member';
    $('#v-login').innerHTML='<div class="loginwrap"><section class="card lcard" aria-labelledby="h-login">'
      +'<p class="rtag">Selamat datang</p><h2 id="h-login" style="margin:0">Masuk ke akun Anda</h2>'
      +'<div class="seg" role="group" aria-label="Masuk sebagai">'
      +'<button type="button" data-act="role" data-r="member" aria-pressed="'+m+'">Member</button>'
      +'<button type="button" data-act="role" data-r="pt" aria-pressed="'+!m+'">Personal Trainer</button></div>'
      +'<form id="lg-form" class="stack" novalidate>'
      +'<div class="fld"><label for="lg-u">Username</label><input class="in" id="lg-u" autocomplete="username" autocapitalize="none" spellcheck="false"></div>'
      +'<div class="fld"><label for="lg-p">Password</label><div class="pw"><input class="in" id="lg-p" type="password" autocomplete="current-password"><button type="button" class="btn ghost small" data-act="showpw" id="lg-show" aria-pressed="false">Tampilkan</button></div></div>'
      +'<p class="notice" id="lg-err" role="alert" hidden></p>'
      +'<button type="submit" class="btn">Masuk</button></form>'
      +'<p class="hintx">Username dan password diberikan oleh admin gym. Lupa password atau belum punya akun? Hubungi admin gym.</p>'
      +'</section></div>';
  }

  /* ---------- render: profil pribadi PT ---------- */
  function initDraft(){
    const e=effective(baseOf(state.acc.trainerId));
    state.draft={focus:e.focus,bio:e.bio||'',years:String(e.years||0),spec:(e.specialties||[]).join(', '),
      licenses:(e.licenses||[]).map(l=>({n:l.n,i:l.i,y:l.y})),achievements:(e.achievements||[]).slice()};
  }
  function incomingHTML(){
    const t0=key(TODAY),items=[],tid=state.acc.trainerId;
    bookingsDocs.forEach(doc=>{doc.items.forEach(it=>{if(it.t===tid&&it.d>=t0)items.push({it:it,name:doc.name});});});
    items.sort((a,b)=>(a.it.d+pad(a.it.h)).localeCompare(b.it.d+pad(b.it.h)));
    if(!items.length)return '<p class="empty">Belum ada booking masuk.</p>';
    return '<ul class="inc">'+items.map(x=>'<li><span class="w">'+longDate(parseKey(x.it.d))+' · '+range(x.it.h)+'</span><span class="c2">'+esc(x.name||'Member')+'</span></li>').join('')+'</ul>';
  }
  function refreshDash(){
    const inc=$('#incoming'),pv=$('#preview');
    if(inc)inc.innerHTML=incomingHTML();
    if(pv&&state.acc)pv.innerHTML=portfolioHTML(effective(baseOf(state.acc.trainerId)));
  }
  function renderDash(){
    if(!state.draft)initDraft();
    keepFocus(()=>{
      const dr=state.draft,t=baseOf(state.acc.trainerId);
      let h='<div class="dgrid"><section class="card stack" aria-labelledby="h-edit"><div><h2 id="h-edit" style="margin:0 0 4px">Edit profil · '+esc(t.name)+'</h2><p class="hintx" style="margin:0">Profil ini tampil ke member di halaman pemilihan PT.</p></div>'
        +'<div class="fld"><label for="f-focus">Spesialisasi utama</label><input class="in" id="f-focus" data-f="focus" maxlength="80" value="'+esc(dr.focus)+'"></div>'
        +'<div class="fld"><label for="f-years">Pengalaman (tahun)</label><input class="in" id="f-years" type="number" min="0" max="60" inputmode="numeric" data-f="years" value="'+esc(dr.years)+'"></div>'
        +'<div class="fld"><label for="f-bio">Tentang saya</label><textarea class="in" id="f-bio" data-f="bio" maxlength="600" rows="5">'+esc(dr.bio)+'</textarea></div>'
        +'<div class="fld"><label for="f-spec">Keahlian (pisahkan dengan koma)</label><input class="in" id="f-spec" data-f="spec" value="'+esc(dr.spec)+'"></div>'
        +'<div class="stack"><p class="sub">Lisensi dan sertifikasi</p>';
      dr.licenses.forEach((l,i)=>{
        h+='<div class="lrow"><input class="in" aria-label="Nama lisensi '+(i+1)+'" placeholder="Nama lisensi" maxlength="80" data-f="lic" data-i="'+i+'" data-p="n" value="'+esc(l.n)+'">'
          +'<input class="in" aria-label="Lembaga penerbit '+(i+1)+'" placeholder="Lembaga penerbit" maxlength="80" data-f="lic" data-i="'+i+'" data-p="i" value="'+esc(l.i)+'">'
          +'<input class="in" aria-label="Tahun '+(i+1)+'" placeholder="Tahun" maxlength="4" inputmode="numeric" data-f="lic" data-i="'+i+'" data-p="y" value="'+esc(l.y)+'">'
          +'<button type="button" class="btn ghost small" data-act="delLic" data-i="'+i+'">Hapus</button></div>';
      });
      h+='<div class="row"><button type="button" class="btn ghost small" data-act="addLic" data-k="addLic"'+(dr.licenses.length>=8?' disabled':'')+'>Tambah lisensi</button></div></div>'
        +'<div class="stack"><p class="sub">Portofolio dan prestasi</p>';
      dr.achievements.forEach((a,i)=>{
        h+='<div class="arow"><input class="in" aria-label="Prestasi '+(i+1)+'" placeholder="Tulis satu prestasi atau hasil kerja" maxlength="140" data-f="ach" data-i="'+i+'" value="'+esc(a)+'">'
          +'<button type="button" class="btn ghost small" data-act="delAch" data-i="'+i+'">Hapus</button></div>';
      });
      h+='<div class="row"><button type="button" class="btn ghost small" data-act="addAch" data-k="addAch"'+(dr.achievements.length>=8?' disabled':'')+'>Tambah prestasi</button></div></div>'
        +'<div class="row"><button type="button" class="btn" data-act="saveProfile" data-k="save">Simpan profil</button><span id="saveStatus" role="status" class="hintx">'+esc(state.saveMsg)+'</span></div>'
        +'</section>'
        +'<section class="card stack" aria-labelledby="h-inc"><h2 id="h-inc" style="margin:0">Booking masuk</h2><div id="incoming"></div></section></div>'
        +'<section aria-labelledby="h-prev"><h2 id="h-prev">Tampilan untuk member</h2><div id="preview"></div></section>';
      $('#v-dash').innerHTML=h;
      refreshDash();
    });
  }
  function setSaveMsg(){const el=$('#saveStatus');if(el)el.textContent=state.saveMsg;}

  /* ---------- bar akun dan judul ---------- */
  function renderAuth(){
    let h='';
    if(state.acc){
      h='<span class="hello">'+(state.acc.role==='pt'?'PT · ':'Halo, ')+esc(state.acc.name)+'</span><button type="button" class="abtn" data-act="logout">Keluar</button>';
    }
    $('#auth').innerHTML=h;
  }
  function setHero(){
    const T={login:['Masuk','Masukkan username dan password yang diberikan admin gym.'],
      home:['Jadwal Personal Trainer','Pilih trainer, lihat portofolionya, lalu pilih tanggal dan jam yang masih kosong.'],
      dash:['Profil Saya','Perbarui profil, lisensi, dan portofolio Anda. Perubahan langsung terlihat oleh member.']}[state.view];
    $('#heroTitle').textContent=T[0];
    $('#heroLead').textContent=T[1];
    const td=$('#today');
    td.hidden=state.view!=='home';
    td.textContent='Hari ini · '+longDate(NOW0);
  }
  function render(){
    state.view=!state.acc?'login':(state.acc.role==='member'?'home':'dash');
    setHero();
    $('#v-home').hidden=state.view!=='home';
    $('#v-login').hidden=state.view!=='login';
    $('#v-dash').hidden=state.view!=='dash';
    renderAuth();
    if(state.view==='login')renderLogin();
    else if(state.view==='home')renderHome();
    else renderDash();
  }
  function refresh(){
    if(!state.acc)return;
    if(state.view==='home')renderHome();
    else if(state.view==='dash')refreshDash();
  }

  /* ---------- aksi ---------- */
  async function book(){
    const tr=trainer(),d=state.sel,h=state.pick,me=myId();
    if(!me||h===null)return;
    if(!db){state.notice='Penyimpanan belum tersambung, booking belum bisa disimpan.';return;}
    const dk=key(d),k=key3(tr.id,dk,h);
    if(owners.has(k)||new Date(d.getFullYear(),d.getMonth(),d.getDate(),h,0)<=now()){
      state.notice='Maaf, jam itu sudah tidak tersedia. Pilih jam lain.';state.pick=null;return;
    }
    const mine=bookingsDocs.get(me)||{name:state.acc.name,items:[]};
    const items=mine.items.concat([{t:tr.id,d:dk,h:h,at:Date.now()}]);
    try{
      await queue(()=>db.doc('bookings/'+me).set({name:state.acc.name,items:items}));
      state.notice='Booking berhasil: '+longDate(d)+' · '+range(h)+' bersama '+tr.name+'.';
    }catch(e){state.notice=writeErrMsg(e);}
    state.pick=null;
  }
  async function cancelBooking(bk){
    const me=myId();
    if(!db||!me)return;
    try{
      await queue(()=>{
        const mine=bookingsDocs.get(me);
        if(!mine)return;
        return db.doc('bookings/'+me).set({name:state.acc.name,items:mine.items.filter(it=>key3(it.t,it.d,it.h)!==bk)});
      });
      state.notice='Booking dibatalkan.';
    }catch(e){state.notice=writeErrMsg(e);}
  }
  function resolveConflicts(){
    const me=myId();
    if(!db||!me)return;
    const mine=bookingsDocs.get(me);
    if(!mine)return;
    if(!mine.items.some(it=>{const o=owners.get(key3(it.t,it.d,it.h));return o&&o.uid!==me;}))return;
    state.notice='Satu atau lebih booking Anda bentrok dengan booking lain yang masuk lebih dulu, jadi dibatalkan.';
    queue(()=>{
      const cur=bookingsDocs.get(me);
      if(!cur)return;
      const keep=cur.items.filter(it=>{const o=owners.get(key3(it.t,it.d,it.h));return !o||o.uid===me;});
      if(keep.length===cur.items.length)return;
      return db.doc('bookings/'+me).set({name:cur.name,items:keep});
    }).catch(()=>{});
  }
  async function saveProfile(){
    const dr=state.draft;
    if(!state.acc||state.acc.role!=='pt'||!dr)return;
    if(!db){state.saveMsg='Penyimpanan belum tersambung, profil belum bisa disimpan.';setSaveMsg();return;}
    const focus=dr.focus.trim();
    if(!focus){state.saveMsg='Isi spesialisasi utama dulu.';setSaveMsg();return;}
    const years=Math.max(0,Math.min(60,Math.round(Number(dr.years)||0)));
    const spec=dr.spec.split(',').map(s=>s.trim()).filter(Boolean).slice(0,8).map(s=>s.slice(0,40));
    const lic=dr.licenses.filter(l=>l.n.trim()).slice(0,8).map(l=>({n:l.n.trim().slice(0,80),i:l.i.trim().slice(0,80),y:l.y.trim().slice(0,4)}));
    const ach=dr.achievements.map(s=>s.trim()).filter(Boolean).slice(0,8).map(s=>s.slice(0,140));
    const tid=state.acc.trainerId;
    state.saveMsg='Menyimpan…';setSaveMsg();
    try{
      await queue(()=>db.doc('ptprofiles/'+tid).set({trainerId:tid,focus:focus.slice(0,80),bio:dr.bio.trim().slice(0,600),years:years,specialties:spec,licenses:lic,achievements:ach,updatedAt:Date.now()}));
      state.saveMsg='Profil tersimpan. Member langsung melihat perubahan ini.';
    }catch(e){state.saveMsg=writeErrMsg(e);}
    setSaveMsg();
  }

  document.addEventListener('input',e=>{
    const t=e.target,f=t.dataset&&t.dataset.f;
    if(!f||!state.draft)return;
    const i=Number(t.dataset.i);
    if(f==='lic'&&state.draft.licenses[i])state.draft.licenses[i][t.dataset.p]=t.value;
    else if(f==='ach'&&i>=0)state.draft.achievements[i]=t.value;
    else if(f==='focus'||f==='bio'||f==='years'||f==='spec')state.draft[f]=t.value;
  });
  document.addEventListener('submit',e=>{
    if(e.target&&e.target.id==='lg-form'){e.preventDefault();doLogin();}
  });
  document.addEventListener('click',async e=>{
    const b=e.target.closest('[data-act]');
    if(!b||b.disabled)return;
    const a=b.dataset.act,ds=b.dataset;
    if(a==='role'){
      state.loginRole=ds.r;
      document.querySelectorAll('.seg button').forEach(x=>x.setAttribute('aria-pressed',String(x.dataset.r===ds.r)));
      setErr('');
      return;
    }
    if(a==='showpw'){
      const p=$('#lg-p'),show=p.type==='password';
      p.type=show?'text':'password';
      b.textContent=show?'Sembunyikan':'Tampilkan';
      b.setAttribute('aria-pressed',String(show));
      return;
    }
    if(a==='logout'){logout();return;}
    if(a==='saveProfile'){saveProfile();return;}
    state.notice='';
    if(a==='trainer'){state.tid=ds.id;state.pick=null;}
    else if(a==='month'){state.ym+=Number(ds.dir);}
    else if(a==='day'){state.sel=parseKey(ds.date);state.pick=null;}
    else if(a==='slot'){const hh=Number(ds.h);state.pick=state.pick===hh?null:hh;}
    else if(a==='jump'){
      const nx=nextAvailable(trainer());
      if(nx){state.sel=nx.date;state.ym=nx.date.getFullYear()*12+nx.date.getMonth();state.pick=null;}
    }
    else if(a==='book'){await book();}
    else if(a==='cancel'){await cancelBooking(ds.bk);}
    else if(a==='addLic'){state.draft.licenses.push({n:'',i:'',y:''});}
    else if(a==='delLic'){state.draft.licenses.splice(Number(ds.i),1);}
    else if(a==='addAch'){state.draft.achievements.push('');}
    else if(a==='delAch'){state.draft.achievements.splice(Number(ds.i),1);}
    else return;
    render();
  });

  /* ---------- sambung ke db ---------- */
  function subscribe(){
    db.collection('ptprofiles').onSnapshot(snap=>{
      profilesMap=new Map();
      snap.docs.forEach(d=>{
        const x=d.data();
        if(x&&baseOf(d.id)&&x.trainerId===d.id)profilesMap.set(d.id,cleanProfile(x));
      });
      refresh();
    },()=>{});
    const timer=setTimeout(()=>{if(state.live==='loading'){state.live='slow';refresh();}},10000);
    db.collection('bookings').onSnapshot(snap=>{
      bookingsDocs=new Map();
      snap.docs.forEach(d=>{const c=cleanBooking(d.data());if(c)bookingsDocs.set(d.id,c);});
      computeOwners();
      if(!snap.metadata.fromCache){state.live='ok';clearTimeout(timer);}
      resolveConflicts();
      refresh();
    },()=>{state.live='slow';refresh();});
  }

  (async function boot(){
    try{
      const id=sessionStorage.getItem('rf-acc');
      if(id)state.acc=ACCOUNTS.filter(a=>a.id===id)[0]||null;
    }catch(e){}
    if(state.acc&&state.acc.role==='member')initMemberView();
    render();
    if(!window.claude||!window.claude.use)return;
    try{db=await window.claude.use('db');}catch(e){db=null;}
    if(!db){state.live='off';refresh();return;}
    state.live='loading';
    subscribe();
    refresh();
  })();
})();

</script>

</body></html>
