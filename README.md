<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <title>Mechanism for transforming rotation into translational motion - Grupo 7</title>
  <style>
    :root { --bg:#0b0f14; --panel:#121926; --text:#e6eef8; --muted:#9bb0c6; --accent:#6aa9ff; }

    html, body { height: 100%; }
    body {
      margin:0;
      font-family:system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background:var(--bg);
      color:var(--text);
      overflow:hidden;
    }

    .wrap { display:grid; grid-template-columns: 360px 1fr; height:100vh; min-height:100vh; }
    .panel { background:var(--panel); padding:16px; border-right:1px solid rgba(255,255,255,0.08); overflow:auto; }
    h1 { font-size:16px; margin:0 0 12px; }
    .hint { color:var(--muted); font-size:12px; line-height:1.35; margin-bottom:12px; }
    .row { display:grid; grid-template-columns: 1fr 88px; gap:10px; align-items:center; margin:10px 0; }
    label { font-size:12px; color:var(--muted); }
    input[type="range"] { width:100%; }
    input[type="number"] { width:100%; padding:6px 8px; border-radius:8px; border:1px solid rgba(255,255,255,0.12); background:#0b0f14; color:var(--text); }
    .btnrow { display:flex; gap:10px; margin-top:12px; flex-wrap:wrap; }
    button {
      background:rgba(106,169,255,0.18); color:var(--text);
      border:1px solid rgba(106,169,255,0.35);
      padding:8px 10px; border-radius:10px; cursor:pointer;
    }
    button:hover { background:rgba(106,169,255,0.25); }
    .tog { display:flex; align-items:center; gap:8px; margin:10px 0 6px; color:var(--muted); font-size:12px; }
    .out { margin-top:12px; padding:10px; border-radius:12px; background:rgba(255,255,255,0.04); border:1px solid rgba(255,255,255,0.08); }
    .out div { font-size:12px; color:var(--muted); margin:4px 0; }
    .warn { color:#ffb3b3 !important; }

    .stage { position:relative; height:100vh; }
    .stage canvas {
      position:absolute;
      inset:0;
      width:100%;
      height:100%;
      display:block;
    }

    #cvTrail { z-index: 0; background: transparent; }
    #cv      { z-index: 1; background: transparent; }
    .overlay { z-index: 2; }

    .overlay {
      position:absolute; left:14px; top:14px;
      background:rgba(0,0,0,0.35); border:1px solid rgba(255,255,255,0.12);
      padding:8px 10px; border-radius:12px; font-size:12px; color:var(--muted);
      backdrop-filter: blur(6px);
      max-width: 520px;
    }
    .overlay b { color:var(--text); font-weight:600; }

    .grid2 { display:grid; grid-template-columns: 1fr 1fr; gap:8px; }
    .chip { display:flex; align-items:center; gap:8px; font-size:12px; color:var(--muted); }
  </style>
</head>

<body>
<div class="wrap">
  <aside class="panel">
    <h1>Mechanism for transforming rotation into translational motion - Grupo 7</h1>
    <div class="hint">
      Mechanism for transforming rotation into translational motion - Grupo 7
    </div>

    <div class="row">
      <div>
        <label for="theta">θ (deg)</label>
        <input id="theta" type="range" min="0" max="360" value="0" step="0.1">
      </div>
      <input id="thetaNum" type="number" min="0" max="360" value="0" step="0.1">
    </div>

    <div class="tog"><input id="animate" type="checkbox"> <label for="animate">Animar</label></div>

    <div class="row">
      <div>
        <label for="speed">Velocidad (deg/s)</label>
        <input id="speed" type="range" min="1" max="720" value="90" step="1">
      </div>
      <input id="speedNum" type="number" min="1" max="720" value="90" step="1">
    </div>

    <hr style="border:none;border-top:1px solid rgba(255,255,255,0.08); margin:12px 0;">

    <div class="tog"><input id="tracerOn" type="checkbox" checked> <label for="tracerOn">Tracer ON</label></div>

    <div class="row">
      <div>
        <label for="fade">Fade (alto = se borra rápido)</label>
        <input id="fade" type="range" min="0.01" max="0.30" value="0.15" step="0.01">
      </div>
      <input id="fadeNum" type="number" min="0.01" max="0.30" value="0.15" step="0.01">
    </div>

    <div class="grid2">
      <div class="chip"><input id="traceA" type="checkbox" checked> <label for="traceA">Traza A</label></div>
      <div class="chip"><input id="traceB" type="checkbox" checked> <label for="traceB">Traza B</label></div>
      <div class="chip"><input id="traceM" type="checkbox" checked> <label for="traceM">Traza M</label></div>
      <div class="chip"><input id="traceD" type="checkbox" checked> <label for="traceD">Traza D</label></div>
    </div>

    <div class="btnrow">
      <button id="clearTrail">Borrar estela</button>
      <button id="reset">Reset + extremo izquierdo</button>
    </div>

    <hr style="border:none;border-top:1px solid rgba(255,255,255,0.08); margin:12px 0;">

    <div class="row">
      <div><label for="AB">AB (mm)</label><input id="AB" type="range" min="40" max="180" value="100" step="1"></div>
      <input id="ABNum" type="number" min="40" max="180" value="100" step="1">
    </div>
    <div class="row">
      <div><label for="BC">BC (mm)</label><input id="BC" type="range" min="40" max="180" value="100" step="1"></div>
      <input id="BCNum" type="number" min="40" max="180" value="100" step="1">
    </div>
    <div class="row">
      <div><label for="BM">BM (mm)</label><input id="BM" type="range" min="40" max="180" value="100" step="1"></div>
      <input id="BMNum" type="number" min="40" max="180" value="100" step="1">
    </div>
    <div class="row">
      <div><label for="r">r = AC′ (mm)</label><input id="r" type="range" min="20" max="120" value="55" step="1"></div>
      <input id="rNum" type="number" min="20" max="120" value="55" step="1">
    </div>
    <div class="row">
      <div><label for="d">d = CC′ (mm)</label><input id="d" type="range" min="60" max="240" value="138" step="1"></div>
      <input id="dNum" type="number" min="60" max="240" value="138" step="1">
    </div>
    <div class="row">
      <div><label for="MD">MD (mm)</label><input id="MD" type="range" min="60" max="260" value="150" step="1"></div>
      <input id="MDNum" type="number" min="60" max="260" value="150" step="1">
    </div>
    <div class="row">
      <div><label for="H">H (mm)</label><input id="H" type="range" min="60" max="280" value="179" step="1"></div>
      <input id="HNum" type="number" min="60" max="280" value="179" step="1">
    </div>
    <div class="row">
      <div><label for="gamma">γ (deg)</label><input id="gamma" type="range" min="-180" max="180" value="43.5" step="0.1"></div>
      <input id="gammaNum" type="number" min="-180" max="180" value="43.5" step="0.1">
    </div>
    <div class="row">
      <div><label for="psi">ψ (deg) – ∠MBA</label><input id="psi" type="range" min="0" max="360" value="267" step="0.1"></div>
      <input id="psiNum" type="number" min="0" max="360" value="267" step="0.1">
    </div>

    <div class="out">
      <div>Estado: <span id="status">OK</span></div>
      <div>ψ interno usado: <span id="psiEff">—</span> deg</div>
      <div>x<sub>D</sub>: <span id="xD">—</span> mm</div>
      <div>θ extremo izq: <span id="thetaLeft">—</span> deg</div>
    </div>
  </aside>

  <main class="stage">
    <canvas id="cvTrail"></canvas>
    <canvas id="cv"></canvas>
    <div class="overlay">
      <div><b>Mechanism for transforming rotation into translational motion - Grupo 7</b></div>
    </div>
  </main>
</div>

<script>
(() => {
  const DEG = Math.PI / 180;
  const BG = [11,15,20]; // #0b0f14

  // === TRACER: color fijo + grosor fino + fade temporal ===
  const TRAIL_COLOR = "#00e5ff"; // color fijo
  const TRAIL_WIDTH = 2.0;       // delgada
  const TRAIL_CAP   = "round";
  const MIN_MOVE_PX = 0.75;      // evita burn-in (segmentos ~0)
  const MAX_JUMP_PX = 180;       // evita líneas largas por discontinuidades
  const ALPHA_CUT   = 0.02;      // poda puntos muy desvanecidos

  function rot2(a){ const c=Math.cos(a), s=Math.sin(a); return [[c,-s],[s,c]]; }
  function matVec(M,v){ return [M[0][0]*v[0] + M[0][1]*v[1], M[1][0]*v[0] + M[1][1]*v[1]]; }
  function add(a,b){ return [a[0]+b[0], a[1]+b[1]]; }
  function sub(a,b){ return [a[0]-b[0], a[1]-b[1]]; }
  function mul(s,a){ return [s*a[0], s*a[1]]; }
  function norm(a){ return Math.hypot(a[0],a[1]); }
  function clamp(x,a,b){ return Math.min(Math.max(x,a),b); }

  function internalAngleDeg(deg){
    let a = ((deg % 360) + 360) % 360;
    if (a > 180) a = 360 - a;
    return a;
  }

  function circleCircleBoth(c0, r0, c1, r1){
    const dvec = sub(c1, c0);
    const d = norm(dvec);
    if (d < 1e-9) return null;
    if (d > r0 + r1 + 1e-9) return null;
    if (d < Math.abs(r0 - r1) - 1e-9) return null;

    const a = (r0*r0 - r1*r1 + d*d) / (2*d);
    const h2 = r0*r0 - a*a;
    if (h2 < -1e-9) return null;
    const h = Math.sqrt(Math.max(h2, 0));

    const p2 = add(c0, mul(a/d, dvec));
    const perp = [-dvec[1], dvec[0]];
    const off = mul(h/d, perp);
    return [ add(p2, off), sub(p2, off) ];
  }

  function bindPair(rangeId, numId, onChange){
    const r = document.getElementById(rangeId);
    const n = document.getElementById(numId);

    const syncFrom = (src) => {
      const v = parseFloat(src.value);
      if (!Number.isFinite(v)) return;
      r.value = v; n.value = v;
      onChange?.();
    };

    r.addEventListener('input', () => syncFrom(r));
    n.addEventListener('input', () => syncFrom(n));
  }

  const ui = {
    theta: document.getElementById('theta'),
    thetaNum: document.getElementById('thetaNum'),
    animate: document.getElementById('animate'),
    speed: document.getElementById('speed'),
    speedNum: document.getElementById('speedNum'),

    tracerOn: document.getElementById('tracerOn'),
    fade: document.getElementById('fade'),
    fadeNum: document.getElementById('fadeNum'),
    traceA: document.getElementById('traceA'),
    traceB: document.getElementById('traceB'),
    traceM: document.getElementById('traceM'),
    traceD: document.getElementById('traceD'),
    clearTrail: document.getElementById('clearTrail'),

    status: document.getElementById('status'),
    psiEff: document.getElementById('psiEff'),
    xD: document.getElementById('xD'),
    thetaLeft: document.getElementById('thetaLeft'),

    reset: document.getElementById('reset'),
  };

  const paramIds = ["AB","BC","BM","r","d","MD","H","gamma","psi"];
  const P = {};
  let view = { scale:1, ox:0, oy:0 };

  // tracer state
  let trailPrev = { A:null, B:null, M:null, D:null };
  let trailBuf  = { A:[],   B:[],   M:[],   D:[]   };

  // dt persistente
  let last = null;
  let lastDt = 1/60;

  const cv = document.getElementById('cv');
  const ctx = cv.getContext('2d');

  const cvTrail = document.getElementById('cvTrail');
  const ctxTrail = cvTrail.getContext('2d');

  function canvasSizeCSS(){
    return { w: cv.width / devicePixelRatio, h: cv.height / devicePixelRatio };
  }

  function paintTrailBackground(){
    const {w,h} = canvasSizeCSS();
    ctxTrail.globalCompositeOperation = "source-over";
    ctxTrail.globalAlpha = 1;
    ctxTrail.fillStyle = `rgb(${BG[0]},${BG[1]},${BG[2]})`;
    ctxTrail.fillRect(0,0,w,h);
  }

  function resetTrail(){
    trailPrev = { A:null, B:null, M:null, D:null };
    trailBuf  = { A:[],   B:[],   M:[],   D:[]   };
    paintTrailBackground();
  }

  function readParams(){
    for (const id of paramIds){
      P[id] = parseFloat(document.getElementById(id).value);
    }
    P.psiInternalDeg = internalAngleDeg(P.psi);
    ui.psiEff.textContent = P.psiInternalDeg.toFixed(1);
  }

  function setVal(id, v){
    document.getElementById(id).value = v;
    document.getElementById(id+"Num").value = v;
  }

  // -------- CINEMÁTICA (ecuaciones de posición) --------
  // Convención solicitada: SOLO +ψ.
  // Corrección aplicada: uBA se normaliza con ||A-B|| (no con AB) para robustez numérica.
  function tryBuildFromB(A, B, BM, psiRad, H, MD){
    const vBA = sub(A, B);
    const L = norm(vBA);
    if (L < 1e-9) return null;

    const uBA = mul(1/L, vBA);
    const uBM = matVec(rot2(+psiRad), uBA); // +ψ
    const M = add(B, mul(BM, uBM));

    const dy = H - M[1];
    const rad2 = MD*MD - dy*dy;
    if (rad2 < -1e-6) return null;

    const dx = Math.sqrt(Math.max(rad2, 0));
    const D = [M[0] - dx, H]; // D siempre a la izquierda
    return { B, M, D };
  }

  function kinematicsCore(thetaDeg){
    const theta = thetaDeg * DEG;
    const AB = P.AB, BC=P.BC, BM=P.BM, r=P.r, d=P.d, MD=P.MD, H=P.H;
    const gamma = P.gamma * DEG;
    const psi = P.psiInternalDeg * DEG;

    const C  = [0,0];
    const Cp = [d*Math.cos(gamma), d*Math.sin(gamma)];
    const A  = [Cp[0] + r*Math.cos(theta), Cp[1] + r*Math.sin(theta)];

    const Bs = circleCircleBoth(A, AB, C, BC);
    if (!Bs) return { ok:false, msg:"No hay intersección para B.", C, Cp, A };

    const cand = [];
    for (const B of Bs){
      const built = tryBuildFromB(A, B, BM, psi, H, MD);
      if (built) cand.push(built);
    }
    if (cand.length === 0){
      return { ok:false, msg:"No hay solución válida para M/D.", C, Cp, A };
    }

    // Si hay dos, elige el D más a la izquierda (x mínimo)
    let best = cand[0];
    if (cand.length === 2){
      best = (cand[1].D[0] < cand[0].D[0]) ? cand[1] : cand[0];
    }

    return { ok:true, C, Cp, A, B:best.B, M:best.M, D:best.D };
  }

  function findThetaLeftmostD(){
    readParams();
    const N = 1440;
    let bestTheta = 0;
    let bestXD = Infinity;
    for (let i=0;i<N;i++){
      const th = 360*i/N;
      const K = kinematicsCore(th);
      if (!K.ok) continue;
      if (K.D[0] < bestXD){
        bestXD = K.D[0];
        bestTheta = th;
      }
    }
    return { theta: bestTheta, xD: bestXD };
  }

  function setThetaToLeftmostD(){
    const res = findThetaLeftmostD();
    ui.theta.value = res.theta;
    ui.thetaNum.value = res.theta;
    ui.thetaLeft.textContent = res.theta.toFixed(2);
  }

  // -------- Vista/zoom --------
  function recomputeFit(){
    readParams();
    const samples = 240;
    const pts = [];
    for (let i=0;i<samples;i++){
      const th = 360*i/samples;
      const K = kinematicsCore(th);
      if (!K.ok) continue;
      pts.push(K.C, K.Cp, K.A, K.B, K.M, K.D);
    }
    if (pts.length === 0) return;

    let xmin=Infinity, xmax=-Infinity, ymin=Infinity, ymax=-Infinity;
    for (const p of pts){
      xmin=Math.min(xmin,p[0]); xmax=Math.max(xmax,p[0]);
      ymin=Math.min(ymin,p[1]); ymax=Math.max(ymax,p[1]);
    }
    const pad = 40;
    xmin -= pad; xmax += pad; ymin -= pad; ymax += pad;

    const {w,h} = canvasSizeCSS();
    const sx = w / (xmax - xmin);
    const sy = h / (ymax - ymin);
    view.scale = Math.min(sx, sy);

    const cx = 0.5*(xmin+xmax);
    const cy = 0.5*(ymin+ymax);
    view.ox = w/2 - view.scale*cx;
    view.oy = h/2 + view.scale*cy;
  }

  function toScreen(p){ return [view.ox + view.scale*p[0], view.oy - view.scale*p[1]]; }

  function drawLink(p,q, lw=3){
    const a=toScreen(p), b=toScreen(q);
    ctx.lineWidth = lw;
    ctx.beginPath();
    ctx.moveTo(a[0],a[1]);
    ctx.lineTo(b[0],b[1]);
    ctx.stroke();
  }

  function drawJoint(p, r=5){
    const [x,y]=toScreen(p);
    ctx.beginPath();
    ctx.arc(x,y,r,0,Math.PI*2);
    ctx.fill();
  }

  function drawGuide(H){
    ctx.strokeStyle = "rgba(255,255,255,0.22)";
    ctx.lineWidth = 2;
    const p1 = toScreen([-1e4, H]);
    const p2 = toScreen([ 1e4, H]);
    ctx.beginPath();
    ctx.moveTo(p1[0],p1[1]);
    ctx.lineTo(p2[0],p2[1]);
    ctx.stroke();
  }

  // -------- TRACER temporal --------
  function tauFromFade(){
    const fmin = 0.01, fmax = 0.30;
    const f = clamp(parseFloat(ui.fade.value), fmin, fmax);
    const u = (f - fmin) / (fmax - fmin);

    const tauMax = 6.0;
    const tauMin = 0.25;
    return tauMax * Math.pow(tauMin / tauMax, u);
  }

  function pruneTrail(key){
    const buf = trailBuf[key];
    const out = [];
    let lastWasBreak = true;

    for (const p of buf){
      if (p.brk){
        if (!lastWasBreak){
          out.push({ brk:true });
          lastWasBreak = true;
        }
        continue;
      }
      if (p.a >= ALPHA_CUT){
        out.push(p);
        lastWasBreak = false;
      }
    }

    while (out.length && out[out.length-1].brk) out.pop();
    trailBuf[key] = out;
  }

  function tracerDrawSegment(prevPt, curPt, alpha){
    ctxTrail.save();

    ctxTrail.globalCompositeOperation = "source-over";
    ctxTrail.globalAlpha = alpha;

    ctxTrail.strokeStyle = TRAIL_COLOR;
    ctxTrail.lineWidth   = TRAIL_WIDTH;
    ctxTrail.lineCap     = TRAIL_CAP;
    ctxTrail.lineJoin    = TRAIL_CAP;

    ctxTrail.beginPath();
    ctxTrail.moveTo(prevPt[0], prevPt[1]);
    ctxTrail.lineTo(curPt[0], curPt[1]);
    ctxTrail.stroke();

    ctxTrail.restore();
  }

  function redrawTrail(){
    paintTrailBackground();

    const flags = {
      A: ui.traceA.checked,
      B: ui.traceB.checked,
      M: ui.traceM.checked,
      D: ui.traceD.checked
    };

    for (const key of ["A","B","M","D"]){
      if (!flags[key]) continue;

      const buf = trailBuf[key];
      if (buf.length < 2) continue;

      let prev = null;
      for (const p of buf){
        if (p.brk){ prev = null; continue; }
        if (prev){
          const alpha = Math.min(prev.a, p.a);
          if (alpha >= ALPHA_CUT){
            tracerDrawSegment([prev.x, prev.y], [p.x, p.y], alpha);
          }
        }
        prev = p;
      }
    }
  }

  function updateTracer(K, dtFade){
    if (!ui.tracerOn.checked || !K.ok) return;

    const tau = tauFromFade();
    const k = Math.exp(-dtFade / tau);

    for (const key of ["A","B","M","D"]){
      for (const p of trailBuf[key]){
        if (!p.brk) p.a *= k;
      }
      pruneTrail(key);
    }

    const flags = { A: ui.traceA.checked, B: ui.traceB.checked, M: ui.traceM.checked, D: ui.traceD.checked };
    const pts = { A: toScreen(K.A), B: toScreen(K.B), M: toScreen(K.M), D: toScreen(K.D) };

    for (const key of ["A","B","M","D"]){
      const cur = pts[key];

      if (!flags[key]) { trailPrev[key] = cur; continue; }

      const prev = trailPrev[key];

      if (!prev){
        trailBuf[key].push({ x:cur[0], y:cur[1], a:1 });
      } else {
        const jump = Math.hypot(cur[0]-prev[0], cur[1]-prev[1]);

        if (jump >= MIN_MOVE_PX && jump <= MAX_JUMP_PX){
          trailBuf[key].push({ x:cur[0], y:cur[1], a:1 });
        } else if (jump > MAX_JUMP_PX){
          trailBuf[key].push({ brk:true });
          trailBuf[key].push({ x:cur[0], y:cur[1], a:1 });
        }
      }

      trailPrev[key] = cur;
    }

    redrawTrail();
  }

  function draw(dtStep, dtFade = dtStep){
    const {w,h} = canvasSizeCSS();
    const th = parseFloat(ui.theta.value);

    ctx.clearRect(0,0,w,h);

    readParams();
    const K = kinematicsCore(th);

    if (!K.ok){
      ui.status.textContent = K.msg;
      ui.status.className = "warn";
      ui.xD.textContent = "—";
      ctx.fillStyle = "rgba(230,238,248,0.95)";
      ctx.strokeStyle = "rgba(230,238,248,0.75)";
      if (K.C) drawJoint(K.C, 6);
      if (K.Cp) drawJoint(K.Cp, 6);
      if (K.A) drawJoint(K.A, 6);
      if (K.Cp && K.A) drawLink(K.Cp, K.A, 4);
      return;
    }

    ui.status.textContent = "OK";
    ui.status.className = "";
    ui.xD.textContent = K.D[0].toFixed(2);

    updateTracer(K, dtFade);

    drawGuide(P.H);

    ctx.strokeStyle = "rgba(230,238,248,0.75)";
    drawLink(K.Cp, K.A, 4);
    drawLink(K.A, K.B, 4);
    drawLink(K.C, K.B, 4);
    drawLink(K.B, K.M, 4);
    drawLink(K.M, K.D, 4);

    ctx.fillStyle = "rgba(230,238,248,0.95)";
    drawJoint(K.C, 6);
    drawJoint(K.Cp, 6);
    drawJoint(K.A, 6);
    drawJoint(K.B, 6);
    drawJoint(K.M, 6);
    drawJoint(K.D, 6);
  }

  function resize(){
    const r = cv.parentElement.getBoundingClientRect();
    const dpr = devicePixelRatio;

    const W = Math.max(1, Math.floor(r.width  * dpr));
    const Hh= Math.max(1, Math.floor(r.height * dpr));

    cv.width = W; cv.height = Hh;
    cvTrail.width = W; cvTrail.height = Hh;

    ctx.setTransform(dpr,0,0,dpr,0,0);
    ctxTrail.setTransform(dpr,0,0,dpr,0,0);

    recomputeFit();
    resetTrail();
    draw(lastDt);
  }
  window.addEventListener('resize', resize);

  // --- bindings ---
  bindPair("theta","thetaNum", () => { draw(lastDt); });
  bindPair("speed","speedNum", () => { /* no dibuja */ });

  // Fade solo cambia tau; no fuerza redibujado inmediato (tick lo aplica)
  bindPair("fade","fadeNum", () => { /* no-op */ });

  for (const id of paramIds){
    bindPair(id, id+"Num", () => {
      readParams();
      recomputeFit();
      resetTrail();
      draw(lastDt);
    });
  }

  ui.tracerOn.addEventListener('change', () => { resetTrail(); draw(lastDt); });
  ui.clearTrail.addEventListener('click', () => { resetTrail(); draw(lastDt); });
  ui.traceA.addEventListener('change', () => { resetTrail(); draw(lastDt); });
  ui.traceB.addEventListener('change', () => { resetTrail(); draw(lastDt); });
  ui.traceM.addEventListener('change', () => { resetTrail(); draw(lastDt); });
  ui.traceD.addEventListener('change', () => { resetTrail(); draw(lastDt); });

  ui.reset.addEventListener('click', () => {
    setVal("AB",100); setVal("BC",100); setVal("BM",100);
    setVal("r",55); setVal("d",138); setVal("MD",150); setVal("H",179);
    setVal("gamma",43.5); setVal("psi",267);

    readParams();
    setThetaToLeftmostD();
    recomputeFit();
    resetTrail();
    draw(lastDt);
  });

  function tick(ts){
    if (last === null) last = ts;
    const dtRaw = (ts - last)/1000;
    last = ts;

    const dtStep = Math.min(Math.max(dtRaw, 1/240), 1/15);
    lastDt = dtStep;

    const dtFade = Math.min(Math.max(dtRaw, 0), 0.5);

    if (ui.animate.checked){
      const v = parseFloat(ui.speed.value);
      let th = parseFloat(ui.theta.value);
      th = (th + v*dtStep) % 360;
      ui.theta.value = th;
      ui.thetaNum.value = th;
    }

    if (ui.animate.checked || ui.tracerOn.checked) draw(dtStep, dtFade);
    requestAnimationFrame(tick);
  }

  function init(){
    readParams();
    setThetaToLeftmostD();
    resize();
    requestAnimationFrame(tick);
  }
  init();
})();
</script>
</body>
</html>
