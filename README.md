<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Link de Cobro</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&display=swap" rel="stylesheet">
<style>
:root {
  --ink:#0f0e0d; --paper:#f5f2ed; --cream:#ede9e2;
  --gold:#b8933a; --gold-light:#d4aa55;
  --muted:#7a7570; --border:#d8d3cc;
  --success:#2d6a4f; --success-bg:#d8f3dc;
  --warn:#92400e; --warn-bg:#fef3c7;
}
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:'DM Sans',sans-serif;background:var(--paper);color:var(--ink);min-height:100vh;}

/* VIEWS */
.view{display:none;min-height:100vh;flex-direction:column;align-items:center;padding-bottom:3rem;}
.view.active{display:flex;}

/* ── EDITOR ── */
#view-editor{background:#111;color:#f0ede8;align-items:stretch;padding-bottom:0;}
.ed-top{
  background:#0a0a0a;border-bottom:1px solid #222;
  padding:14px 20px;display:flex;align-items:center;justify-content:space-between;
  position:sticky;top:0;z-index:10;
}
.ed-logo{font-family:'DM Serif Display',serif;font-size:16px;color:#f0ede8;}
.ed-logo span{color:#c9993a;}
.ed-actions{display:flex;gap:8px;}
.btn-gen{
  background:#c9993a;color:#000;border:none;border-radius:6px;
  padding:9px 18px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;
  cursor:pointer;transition:opacity .15s;
}
.btn-gen:hover{opacity:.85;}
.btn-ghost{
  background:none;color:#888;border:1px solid #2a2a2a;border-radius:6px;
  padding:9px 14px;font-size:13px;font-family:'DM Sans',sans-serif;cursor:pointer;transition:all .15s;
}
.btn-ghost:hover{color:#f0ede8;border-color:#555;}

.ed-body{flex:1;padding:24px 20px;max-width:560px;width:100%;margin:0 auto;}
.sec-title{
  font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:#c9993a;
  margin-bottom:14px;display:flex;align-items:center;gap:8px;
}
.sec-title::after{content:'';flex:1;height:1px;background:#222;}
.f-sec{margin-bottom:28px;}
.f-group{margin-bottom:12px;}
.f-label{font-size:11px;color:#888;letter-spacing:.08em;text-transform:uppercase;display:block;margin-bottom:5px;}
.f-input,.f-select{
  width:100%;background:#1e1e1e;border:1px solid #2a2a2a;border-radius:6px;
  padding:10px 13px;font-family:'DM Sans',sans-serif;font-size:14px;color:#f0ede8;outline:none;
  transition:border-color .15s;
}
.f-input:focus,.f-select:focus{border-color:#c9993a;}
.f-input::placeholder{color:#444;}
.f-row2{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.f-hint{font-size:11px;color:#444;margin-top:4px;}

/* GENERATED LINK BOX */
.link-box{
  background:#1a1a1a;border:1px solid #c9993a;border-radius:8px;
  padding:16px;margin-top:16px;display:none;
}
.link-box.show{display:block;}
.link-label{font-size:10px;letter-spacing:.15em;text-transform:uppercase;color:#c9993a;margin-bottom:8px;}
.link-url{
  font-family:monospace;font-size:11px;color:#aaa;
  word-break:break-all;line-height:1.6;
  background:#111;padding:10px;border-radius:4px;
  margin-bottom:10px;
}
.link-actions{display:flex;gap:8px;flex-wrap:wrap;}
.btn-copy-link{
  background:#c9993a;color:#000;border:none;border-radius:5px;
  padding:8px 16px;font-size:12px;font-family:'DM Sans',sans-serif;font-weight:500;cursor:pointer;
}
.btn-wa-link{
  background:#25d366;color:#fff;border:none;border-radius:5px;
  padding:8px 16px;font-size:12px;font-family:'DM Sans',sans-serif;font-weight:500;cursor:pointer;
}
.link-note{font-size:11px;color:#555;margin-top:8px;line-height:1.5;}

/* ── COBRO PAGE ── */
#view-cobro{padding:0 1rem 3rem;}
.stripe{
  width:100%;background:var(--ink);color:var(--paper);
  text-align:center;padding:10px 0;
  font-size:11px;letter-spacing:.15em;text-transform:uppercase;font-weight:500;margin-bottom:2.5rem;
}
.brand{text-align:center;margin-bottom:2.5rem;}
.brand-mark{
  width:52px;height:52px;border:1.5px solid var(--ink);border-radius:50%;
  display:inline-flex;align-items:center;justify-content:center;margin-bottom:10px;
}
.brand-mark svg{width:24px;height:24px;}
.brand-name{font-family:'DM Serif Display',serif;font-size:22px;display:block;}
.brand-tag{font-size:11px;color:var(--muted);letter-spacing:.1em;text-transform:uppercase;display:block;margin-top:4px;}

.card{width:100%;max-width:460px;background:#fff;border:1px solid var(--border);border-radius:4px;overflow:hidden;}

.amt-hd{background:var(--ink);color:var(--paper);padding:2rem 2rem 1.6rem;position:relative;overflow:hidden;}
.amt-hd::before{content:'';position:absolute;top:-40px;right:-40px;width:160px;height:160px;border-radius:50%;border:1px solid rgba(255,255,255,.07);}
.amt-label{font-size:10px;letter-spacing:.18em;text-transform:uppercase;color:rgba(245,242,237,.5);margin-bottom:6px;}
.amt-val{font-family:'DM Serif Display',serif;font-size:42px;line-height:1;letter-spacing:-.02em;}
.amt-cur{font-family:'DM Sans',sans-serif;font-size:18px;font-weight:300;opacity:.7;margin-right:4px;}
.cpill{display:inline-block;margin-top:14px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.15);border-radius:20px;padding:4px 14px;font-size:12px;color:rgba(245,242,237,.85);}

.meta-row{display:flex;border-bottom:1px solid var(--border);}
.mi{flex:1;padding:12px 16px;border-right:1px solid var(--border);}
.mi:last-child{border-right:none;}
.mi-label{font-size:9px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-bottom:3px;}
.mi-val{font-size:12px;font-weight:500;}
.mi-val.warn{color:var(--warn);}

.section{padding:1.5rem 1.75rem;border-bottom:1px solid var(--border);}
.section:last-child{border-bottom:none;}
.sec-hd{font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-bottom:1rem;display:flex;align-items:center;gap:8px;}
.sec-hd::after{content:'';flex:1;height:1px;background:var(--border);}

.brow{display:flex;justify-content:space-between;align-items:baseline;padding:7px 0;border-bottom:1px dashed var(--border);}
.brow:last-child{border-bottom:none;}
.bk{font-size:11px;color:var(--muted);}
.bv{font-size:13px;font-weight:500;text-align:right;display:flex;align-items:center;gap:6px;}

.acct-hl{background:var(--cream);border:1px solid var(--border);border-radius:4px;padding:14px 16px;margin-top:12px;display:flex;align-items:center;justify-content:space-between;}
.acct-num{font-family:'DM Serif Display',serif;font-size:20px;letter-spacing:.05em;}
.cbtn-lg{background:var(--ink);color:var(--paper);border:none;border-radius:3px;padding:7px 14px;font-size:11px;font-family:'DM Sans',sans-serif;cursor:pointer;letter-spacing:.05em;transition:opacity .15s;}
.cbtn-lg:hover{opacity:.8;}
.cbtn-lg.copied{background:var(--success);}

.cbtn{background:none;border:1px solid var(--border);border-radius:3px;cursor:pointer;padding:2px 6px;font-size:10px;color:var(--muted);font-family:'DM Sans',sans-serif;transition:all .15s;}
.cbtn:hover{background:var(--cream);color:var(--ink);}
.cbtn.copied{color:var(--success);border-color:var(--success);}

.notice{background:var(--warn-bg);border-left:3px solid var(--gold);padding:10px 14px;border-radius:0 3px 3px 0;font-size:12px;color:var(--warn);line-height:1.5;margin-top:14px;}

.steps{display:flex;flex-direction:column;gap:12px;}
.step{display:flex;gap:12px;align-items:flex-start;}
.sn{width:24px;height:24px;border-radius:50%;border:1.5px solid var(--gold);color:var(--gold);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:500;flex-shrink:0;margin-top:1px;}
.st{font-size:13px;color:var(--muted);line-height:1.5;}
.st strong{color:var(--ink);font-weight:500;}

.cta-sec{padding:1.5rem 1.75rem;}
.cta-btn{display:block;width:100%;background:var(--gold);color:#fff;border:none;border-radius:4px;padding:14px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;letter-spacing:.05em;cursor:pointer;text-align:center;transition:background .2s;}
.cta-btn:hover{background:var(--gold-light);}
.cta-note{text-align:center;font-size:11px;color:var(--muted);margin-top:10px;line-height:1.5;}

/* back to editor fab */
.back-fab{
  position:fixed;bottom:24px;right:20px;z-index:50;
  background:var(--ink);color:var(--paper);border:none;border-radius:30px;
  padding:11px 18px;font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;
  cursor:pointer;box-shadow:0 4px 20px rgba(0,0,0,.2);
  display:flex;align-items:center;gap:7px;transition:transform .15s;
}
.back-fab:hover{transform:scale(1.03);}

/* TOAST */
.toast{
  position:fixed;bottom:20px;left:50%;transform:translateX(-50%) translateY(60px);
  background:#1e1e1e;border:1px solid #2d6a4f;color:#22c55e;
  border-radius:8px;padding:10px 20px;font-size:13px;
  transition:transform .3s cubic-bezier(.175,.885,.32,1.275);
  z-index:200;white-space:nowrap;
}
.toast.show{transform:translateX(-50%) translateY(0);}

@media(max-width:480px){
  .amt-val{font-size:34px;}
  .section,.cta-sec{padding:1.25rem;}
  .f-row2{grid-template-columns:1fr;}
  .link-actions{flex-direction:column;}
  .btn-copy-link,.btn-wa-link{width:100%;text-align:center;padding:10px;}
}
</style>
</head>
<body>

<div class="toast" id="toast"></div>

<!-- ══ EDITOR ══ -->
<div class="view active" id="view-editor">
  <div class="ed-top">
    <div class="ed-logo">Link de<span>Cobro</span> · Editor</div>
    <div class="ed-actions">
      <button class="btn-ghost" onclick="previewFromEditor()">Vista previa</button>
      <button class="btn-gen" onclick="generarLink()">Generar link →</button>
    </div>
  </div>

  <div class="ed-body">

    <div class="f-sec">
      <div class="sec-title">Tu negocio</div>
      <div class="f-row2">
        <div class="f-group">
          <label class="f-label">Nombre del negocio *</label>
          <input class="f-input" id="e-neg" placeholder="Ej: Santiago Fintech">
        </div>
        <div class="f-group">
          <label class="f-label">Ciudad</label>
          <input class="f-input" id="e-ciu" placeholder="Santiago, RD" value="Santiago, RD">
        </div>
      </div>
      <div class="f-group">
        <label class="f-label">WhatsApp (con código país) *</label>
        <input class="f-input" id="e-wa" placeholder="18091234567" inputmode="tel">
        <div class="f-hint">El cliente enviará el comprobante a este número</div>
      </div>
    </div>

    <div class="f-sec">
      <div class="sec-title">Datos bancarios</div>
      <div class="f-row2">
        <div class="f-group">
          <label class="f-label">Banco *</label>
          <select class="f-select" id="e-banco">
            <option value="">— Selecciona —</option>
            <option>Banco Popular Dominicano</option>
            <option>Banreservas</option>
            <option>BHD</option>
            <option>Banco Santa Cruz</option>
            <option>Asociación Popular</option>
            <option>Scotiabank RD</option>
            <option>Banco López de Haro</option>
            <option>Banco Vimenca</option>
            <option>Otro</option>
          </select>
        </div>
        <div class="f-group">
          <label class="f-label">Tipo de cuenta</label>
          <select class="f-select" id="e-tipo">
            <option>Corriente</option>
            <option>Ahorros</option>
          </select>
        </div>
      </div>
      <div class="f-group">
        <label class="f-label">Número de cuenta *</label>
        <input class="f-input" id="e-cta" placeholder="000-0000000-0" inputmode="numeric">
      </div>
      <div class="f-row2">
        <div class="f-group">
          <label class="f-label">Titular de la cuenta *</label>
          <input class="f-input" id="e-tit" placeholder="Tu nombre completo">
        </div>
        <div class="f-group">
          <label class="f-label">Cédula / RNC</label>
          <input class="f-input" id="e-ced" placeholder="001-0000000-0">
        </div>
      </div>
    </div>

    <div class="f-sec">
      <div class="sec-title">Detalle del cobro</div>
      <div class="f-row2">
        <div class="f-group">
          <label class="f-label">Monto (RD$) *</label>
          <input class="f-input" id="e-monto" type="number" placeholder="5000" inputmode="decimal">
        </div>
        <div class="f-group">
          <label class="f-label">Referencia</label>
          <input class="f-input" id="e-ref" placeholder="2026-001">
        </div>
      </div>
      <div class="f-group">
        <label class="f-label">Concepto / servicio</label>
        <input class="f-input" id="e-con" placeholder="Ej: Asesoría financiera personal">
      </div>
      <div class="f-group">
        <label class="f-label">Fecha límite de pago</label>
        <input class="f-input" id="e-fec" type="date">
      </div>
    </div>

    <!-- GENERATED LINK -->
    <div class="link-box" id="link-box">
      <div class="link-label">🔗 Tu link de cobro listo para enviar</div>
      <div class="link-url" id="link-url-text">—</div>
      <div class="link-actions">
        <button class="btn-copy-link" onclick="copiarLink()">📋 Copiar link</button>
        <button class="btn-wa-link" onclick="enviarWA()">WhatsApp</button>
      </div>
      <div class="link-note">
        Envía este link por WhatsApp, Instagram o correo. El cliente verá la página de pago con todos tus datos. 
        Cada cobro puede tener su propio link con monto y referencia diferente.
      </div>
    </div>

    <div style="padding-bottom:2rem;margin-top:16px;">
      <button class="btn-gen" style="width:100%;padding:14px;font-size:14px" onclick="generarLink()">
        Generar link de cobro →
      </button>
    </div>

  </div>
</div>

<!-- ══ COBRO ══ -->
<div class="view" id="view-cobro">
  <div class="stripe">Solicitud de Pago — Transferencia Directa</div>

  <div class="brand">
    <div class="brand-mark">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/>
        <polyline points="9 22 9 12 15 12 15 22"/>
      </svg>
    </div>
    <span class="brand-name" id="d-neg">Mi negocio</span>
    <span class="brand-tag" id="d-ciu">Santiago, RD</span>
  </div>

  <div class="card">
    <div class="amt-hd">
      <div class="amt-label">Total a transferir</div>
      <div class="amt-val"><span class="amt-cur">RD$</span><span id="d-monto">0.00</span></div>
      <div class="cpill" id="d-con">Servicio</div>
    </div>

    <div class="meta-row">
      <div class="mi"><div class="mi-label">Referencia</div><div class="mi-val" id="d-ref">—</div></div>
      <div class="mi"><div class="mi-label">Vence</div><div class="mi-val warn" id="d-fec">—</div></div>
      <div class="mi"><div class="mi-label">Método</div><div class="mi-val">LBTR / ACH</div></div>
    </div>

    <div class="section">
      <div class="sec-hd">Datos bancarios</div>
      <div>
        <div class="brow"><span class="bk">Banco</span><span class="bv" id="d-banco">—</span></div>
        <div class="brow"><span class="bk">Tipo de cuenta</span><span class="bv" id="d-tipo">—</span></div>
        <div class="brow"><span class="bk">Titular</span><span class="bv" id="d-tit">—</span></div>
        <div class="brow">
          <span class="bk">Cédula / RNC</span>
          <span class="bv">
            <span id="d-ced">—</span>
            <button class="cbtn" onclick="copiar('d-ced',this)">copiar</button>
          </span>
        </div>
      </div>
      <div class="acct-hl">
        <div>
          <div style="font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-bottom:4px">Número de cuenta</div>
          <div class="acct-num" id="d-cta">—</div>
        </div>
        <button class="cbtn-lg" id="btn-cta" onclick="copiarCta()">Copiar</button>
      </div>
      <div class="notice">Incluye la referencia <strong id="d-ref2">—</strong> en el concepto de tu transferencia.</div>
    </div>

    <div class="section">
      <div class="sec-hd">Cómo pagar</div>
      <div class="steps">
        <div class="step"><div class="sn">1</div><div class="st">Abre la <strong>app de tu banco</strong> o banca en línea y ve a transferencias.</div></div>
        <div class="step"><div class="sn">2</div><div class="st">Copia el número de cuenta y completa los datos bancarios de arriba.</div></div>
        <div class="step"><div class="sn">3</div><div class="st">En el concepto escribe la referencia <strong id="d-ref3">—</strong>.</div></div>
        <div class="step"><div class="sn">4</div><div class="st">Envía el <strong>comprobante de transferencia</strong> por WhatsApp.</div></div>
      </div>
    </div>

    <div class="cta-sec">
      <button class="cta-btn" onclick="abrirWA()">Enviar comprobante por WhatsApp</button>
      <div class="cta-note">Transferencia directa · sin intermediarios · 0% comisión</div>
    </div>
  </div>

  <button class="back-fab" onclick="goEditor()">✏ Editar / Nuevo cobro</button>
</div>

<script>
// ── HELPERS ──
const $ = id => document.getElementById(id);
const fmt = n => new Intl.NumberFormat('es-DO',{minimumFractionDigits:2,maximumFractionDigits:2}).format(parseFloat(n)||0);
const fmtFecha = s => {
  if(!s) return '—';
  const [y,m,d] = s.split('-');
  const M = ['ene','feb','mar','abr','may','jun','jul','ago','sep','oct','nov','dic'];
  return `${parseInt(d)} ${M[parseInt(m)-1]} ${y}`;
};

let toastT;
function toast(msg,ok=true){
  const el=$('toast'); el.textContent=msg;
  el.style.borderColor=ok?'#2d6a4f':'#991b1b';
  el.style.color=ok?'#22c55e':'#ef4444';
  el.classList.add('show');
  clearTimeout(toastT); toastT=setTimeout(()=>el.classList.remove('show'),2600);
}

// ── ENCODE / DECODE DATA IN URL ──
function dataToParams(d){
  const p = new URLSearchParams();
  Object.entries(d).forEach(([k,v])=>{ if(v) p.set(k,v); });
  return p.toString();
}

function paramsToData(){
  const p = new URLSearchParams(location.search);
  return {
    neg:   p.get('neg')  ||'',
    ciu:   p.get('ciu')  ||'Santiago, RD',
    wa:    p.get('wa')   ||'',
    banco: p.get('banco')||'',
    tipo:  p.get('tipo') ||'Corriente',
    cta:   p.get('cta')  ||'',
    tit:   p.get('tit')  ||'',
    ced:   p.get('ced')  ||'',
    monto: p.get('monto')||'',
    ref:   p.get('ref')  ||'',
    con:   p.get('con')  ||'',
    fec:   p.get('fec')  ||'',
  };
}

function getEditorData(){
  return {
    neg:   $('e-neg').value.trim(),
    ciu:   $('e-ciu').value.trim()||'Santiago, RD',
    wa:    $('e-wa').value.trim(),
    banco: $('e-banco').value,
    tipo:  $('e-tipo').value,
    cta:   $('e-cta').value.trim(),
    tit:   $('e-tit').value.trim(),
    ced:   $('e-ced').value.trim(),
    monto: $('e-monto').value,
    ref:   $('e-ref').value.trim(),
    con:   $('e-con').value.trim(),
    fec:   $('e-fec').value,
  };
}

function fillEditor(d){
  $('e-neg').value  = d.neg;
  $('e-ciu').value  = d.ciu;
  $('e-wa').value   = d.wa;
  $('e-banco').value= d.banco;
  $('e-tipo').value = d.tipo;
  $('e-cta').value  = d.cta;
  $('e-tit').value  = d.tit;
  $('e-ced').value  = d.ced;
  $('e-monto').value= d.monto;
  $('e-ref').value  = d.ref;
  $('e-con').value  = d.con;
  $('e-fec').value  = d.fec;
}

function renderCobro(d){
  $('d-neg').textContent  = d.neg  ||'Tu negocio';
  $('d-ciu').textContent  = d.ciu  ||'Santiago, RD';
  $('d-monto').textContent= fmt(d.monto);
  $('d-con').textContent  = d.con  ||'Servicio';
  $('d-ref').textContent  = d.ref  ||'—';
  $('d-ref2').textContent = d.ref  ||'—';
  $('d-ref3').textContent = d.ref  ||'—';
  $('d-fec').textContent  = fmtFecha(d.fec);
  $('d-banco').textContent= d.banco||'—';
  $('d-tipo').textContent = d.tipo ||'—';
  $('d-tit').textContent  = d.tit  ||'—';
  $('d-ced').textContent  = d.ced  ||'—';
  $('d-cta').textContent  = d.cta  ||'—';
  document.title = (d.neg||'Cobro') + ' · RD$ ' + fmt(d.monto);
}

// ── NAVIGATION ──
function show(id){
  document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
  $(id).classList.add('active');
  window.scrollTo(0,0);
}

function goEditor(){
  // fill editor with current URL params
  const d = paramsToData();
  fillEditor(d);
  show('view-editor');
}

function previewFromEditor(){
  const d = getEditorData();
  renderCobro(d);
  show('view-cobro');
}

// ── GENERATE LINK ──
function generarLink(){
  const d = getEditorData();
  if(!d.neg)  { toast('Escribe el nombre de tu negocio',false); $('e-neg').focus(); return; }
  if(!d.cta)  { toast('Ingresa el número de cuenta',false); $('e-cta').focus(); return; }
  if(!d.monto){ toast('Ingresa el monto a cobrar',false); $('e-monto').focus(); return; }
  if(!d.wa)   { toast('Ingresa tu número de WhatsApp',false); $('e-wa').focus(); return; }

  const params = dataToParams(d);
  const url = location.origin + location.pathname + '?' + params;

  $('link-url-text').textContent = url;
  $('link-box').classList.add('show');
  $('link-box').scrollIntoView({behavior:'smooth',block:'center'});

  // Save to localStorage as last used
  try{ localStorage.setItem('lc_last', JSON.stringify(d)); }catch(e){}
}

function copiarLink(){
  const url = $('link-url-text').textContent;
  navigator.clipboard.writeText(url)
    .then(()=>toast('✓ Link copiado — pégalo en WhatsApp'))
    .catch(()=>{ /* fallback */ selectText('link-url-text'); toast('Selecciona y copia el texto'); });
}

function enviarWA(){
  const url = $('link-url-text').textContent;
  const d = getEditorData();
  const msg = `Hola! Te envío el link para realizar tu pago:\n\n💰 Monto: RD$ ${fmt(d.monto)}\n📋 ${d.con||'Servicio'}\n🔖 Ref: ${d.ref||'—'}\n\n🔗 ${url}\n\nAbre el link, realiza la transferencia y envíame el comprobante. ¡Gracias!`;
  window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
}

// ── COBRO PAGE ACTIONS ──
function abrirWA(){
  const d = paramsToData();
  const wa = d.wa||'18091234567';
  const msg = `Hola ${d.neg}! Te envío el comprobante de mi transferencia:\n📋 ${d.con}\n💰 RD$ ${fmt(d.monto)}\n🔖 Ref: ${d.ref}\n\n[Comprobante adjunto]`;
  window.open(`https://wa.me/${wa}?text=${encodeURIComponent(msg)}`,'_blank');
}

function copiarCta(){
  const txt = $('d-cta').textContent.trim();
  navigator.clipboard.writeText(txt).catch(()=>{});
  const btn = $('btn-cta');
  btn.textContent='✓ Copiado'; btn.classList.add('copied');
  setTimeout(()=>{ btn.textContent='Copiar'; btn.classList.remove('copied'); },2000);
}

function copiar(id,btn){
  const txt = $(id).textContent.trim();
  if(!txt||txt==='—') return;
  navigator.clipboard.writeText(txt).catch(()=>{});
  const o=btn.textContent; btn.textContent='✓'; btn.classList.add('copied');
  setTimeout(()=>{ btn.textContent=o; btn.classList.remove('copied'); },2000);
}

// ── INIT ──
(function init(){
  const d = paramsToData();
  const hasData = d.neg && d.cta && d.monto;

  if(hasData){
    // Opened via link — show cobro page directly
    renderCobro(d);
    show('view-cobro');
  } else {
    // No URL params — show editor, pre-fill if localStorage has saved data
    try{
      const last = JSON.parse(localStorage.getItem('lc_last')||'{}');
      if(last && last.neg) fillEditor(last);
    }catch(e){}
    show('view-editor');
  }
})();
</script>
</body>
</html>
