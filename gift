<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sakura Story v3 (Warm)</title>
  <style>
    html,body{margin:0;height:100%;overflow:hidden;background:#02030a;}
    canvas{display:block;}

    /* ✅ 文字放在愛心正中間 */
    .txt{
      position:fixed;
      left:50%;
      top:56%;
      transform:translate(-50%,-50%);
      text-align:center;
      font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Noto Sans TC","Microsoft JhengHei",sans-serif;
      letter-spacing:.06em;
      line-height:1.25;
      user-select:none;
      pointer-events:none;

      font-size:26px;
      font-weight:900;

      /* 溫柔一點：粉白字 + 柔光 */
      color: rgba(255, 215, 230, .96);
      text-shadow:0 10px 34px rgba(255,140,190,.30);

      opacity:0;
      transition:opacity 1600ms ease;
    }
    .txt.show{opacity:1;}

    /* ✅ 第二行：左右櫻花 + 文字（晚一點出現） */
    .sub{
      display:flex;
      align-items:center;
      justify-content:center;
      gap:12px;
      margin-top:10px;

      font-size:22px;
      font-weight:900;

      opacity:0;
      transform:translateY(10px);
      transition:all 1600ms ease;
    }
    .txt.show .sub{
      opacity:1;
      transform:translateY(0);
    }

    /* ✅ 兩邊櫻花會旋轉 */
    .sakura{
      display:inline-block;
      filter: drop-shadow(0 8px 18px rgba(255,140,190,.35));
      animation:spin 4s linear infinite;
    }
    .sakura.right{ animation-direction:reverse; }
    @keyframes spin{
      from{ transform:rotate(0deg); }
      to{ transform:rotate(360deg); }
    }

    .hint{
      position:fixed;left:50%;bottom:14px;transform:translateX(-50%);
      color:rgba(255,255,255,.55);font-size:12px;
      font-family:ui-sans-serif,system-ui;
      user-select:none; pointer-events:none;
    }
  </style>
</head>
<body>
  <canvas id="c"></canvas>

  <!-- ✅ 溫馨雙行文字（左右旋轉櫻花） -->
  <div id="txt" class="txt">
    今天也辛苦了
    <span class="sub">
      <span class="sakura left">🌸</span>
      下班快樂
      <span class="sakura right">🌸</span>
    </span>
  </div>

  <div class="hint">Tap to restart</div>

<script>
(() => {
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  const txt = document.getElementById('txt');

  let W=0,H=0,DPR=1;
  function resize(){
    DPR = Math.max(1, Math.min(2, window.devicePixelRatio || 1));
    W = canvas.width  = Math.floor(innerWidth * DPR);
    H = canvas.height = Math.floor(innerHeight * DPR);
    canvas.style.width  = innerWidth + 'px';
    canvas.style.height = innerHeight + 'px';
  }
  addEventListener('resize', resize, {passive:true});
  resize();

  const rand = (a,b)=>a+Math.random()*(b-a);

  // 星空
  const stars = Array.from({length: 175}, () => ({
    x: Math.random(), y: Math.random(),
    r: Math.random()*1.2 + 0.2,
    a: Math.random()*0.6 + 0.2,
    tw: Math.random()*0.8 + 0.2
  }));

  // 愛心曲線
  function heartPoint(t){
    const x = 16*Math.pow(Math.sin(t),3);
    const y = 13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t);
    return {x, y};
  }

  // 朵狀櫻花
  function drawSakuraFlower(x,y,r,rot,alpha){
    ctx.save();
    ctx.translate(x,y);
    ctx.rotate(rot);
    ctx.globalAlpha = alpha;

    ctx.shadowColor = 'rgba(255,140,200,0.55)';
    ctx.shadowBlur = 34 * DPR;

    for(let i=0;i<5;i++){
      ctx.save();
      ctx.rotate(i*(Math.PI*2/5));

      const grad = ctx.createRadialGradient(-r*0.18, -r*0.18, r*0.18, 0, 0, r*1.3);
      grad.addColorStop(0,   'rgba(255,230,240,0.98)');
      grad.addColorStop(0.55,'rgba(255,175,210,0.90)');
      grad.addColorStop(1,   'rgba(255,120,185,0.60)');
      ctx.fillStyle = grad;

      ctx.beginPath();
      ctx.moveTo(0, -r*1.02);
      ctx.bezierCurveTo( r*0.7, -r*0.86,  r*1.05,  r*0.05, 0,  r*0.98);
      ctx.bezierCurveTo(-r*1.05,  r*0.05, -r*0.7, -r*0.86, 0, -r*1.02);
      ctx.closePath();
      ctx.fill();

      ctx.shadowBlur = 0;
      ctx.strokeStyle = 'rgba(255,255,255,0.25)';
      ctx.lineWidth = 1.2 * DPR;
      ctx.stroke();
      ctx.restore();
    }

    ctx.shadowBlur = 0;
    ctx.fillStyle = 'rgba(255,240,170,0.95)';
    ctx.beginPath();
    ctx.arc(0,0,r*0.16,0,Math.PI*2);
    ctx.fill();

    ctx.fillStyle = 'rgba(255,240,170,0.75)';
    for(let i=0;i<8;i++){
      const a = i*(Math.PI*2/8);
      ctx.beginPath();
      ctx.arc(Math.cos(a)*r*0.26, Math.sin(a)*r*0.26, r*0.05, 0, Math.PI*2);
      ctx.fill();
    }

    ctx.restore();
    ctx.globalAlpha = 1;
  }

  // 花瓣（沿用上一版）
  function drawPetal(p, alpha=1){
    const s = p.size;
    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(p.rot);

    const grad = ctx.createRadialGradient(-s*0.2, -s*0.2, s*0.2, 0, 0, s*1.2);
    grad.addColorStop(0,   'rgba(255,210,225,0.95)');
    grad.addColorStop(0.5, 'rgba(255,170,205,0.85)');
    grad.addColorStop(1,   'rgba(255,130,185,0.65)');
    ctx.fillStyle = grad;

    ctx.globalAlpha = alpha;

    ctx.beginPath();
    ctx.moveTo(0, -s*0.9);
    ctx.bezierCurveTo( s*0.7, -s*0.7,  s*0.9,  s*0.1, 0,  s*0.9);
    ctx.bezierCurveTo(-s*0.9,  s*0.1, -s*0.7, -s*0.7, 0, -s*0.9);
    ctx.closePath();
    ctx.fill();

    ctx.strokeStyle = 'rgba(255,255,255,0.22)';
    ctx.lineWidth = 1.2 * DPR;
    ctx.stroke();

    ctx.restore();
    ctx.globalAlpha = 1;
  }

  // 粉光點
  function drawGlowDot(x,y,r,alpha){
    ctx.save();
    ctx.globalAlpha = alpha;
    const g = ctx.createRadialGradient(x,y,0, x,y,r);
    g.addColorStop(0,'rgba(255,190,220,0.95)');
    g.addColorStop(0.4,'rgba(255,120,190,0.55)');
    g.addColorStop(1,'rgba(255,120,190,0)');
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(x,y,r,0,Math.PI*2);
    ctx.fill();
    ctx.restore();
    ctx.globalAlpha = 1;
  }

  // 波紋
  function drawRipple(x,y,progress){
    const maxR = Math.min(W,H) * 0.42;
    const r = maxR * progress;
    const a = (1 - progress);

    ctx.save();
    ctx.globalAlpha = 0.65 * a;
    ctx.lineWidth = (2.2 + 6.0*(1-progress)) * DPR;
    ctx.strokeStyle = 'rgba(255,160,205,1)';
    ctx.shadowColor = 'rgba(255,140,200,0.45)';
    ctx.shadowBlur = 28 * DPR;
    ctx.beginPath();
    ctx.arc(x,y,r,0,Math.PI*2);
    ctx.stroke();
    ctx.restore();

    ctx.save();
    ctx.globalAlpha = 0.28 * a;
    ctx.lineWidth = 2.0 * DPR;
    ctx.strokeStyle = 'rgba(255,210,230,1)';
    ctx.beginPath();
    ctx.arc(x,y,r*0.86,0,Math.PI*2);
    ctx.stroke();
    ctx.restore();
    ctx.globalAlpha = 1;
  }

  // 花瓣粒子
  const PETAL_N = 135;
  const petals = [];
  function spawnPetal(){
    const z = rand(0.15, 1.0);
    const size = rand(10, 22) * (0.5 + z);
    return {
      x: rand(-0.2, 1.2) * W,
      y: rand(-0.2, 1.2) * H,
      z,
      vx: rand(-0.25, 0.25) * DPR,
      vy: rand(0.35, 1.15) * DPR,
      rot: rand(0, Math.PI*2),
      vr: rand(-0.03, 0.03),
      wob: rand(0.8, 1.8),
      wph: rand(0, Math.PI*2),
      size,
      t: rand(0, Math.PI*2)
    };
  }
  function resetPetals(){
    petals.length = 0;
    for(let i=0;i<PETAL_N;i++){
      const p = spawnPetal();
      p.y = -rand(20, 480) * DPR;
      petals.push(p);
    }
  }
  resetPetals();

  // === 時間軸 ===
  const A  = 6500;
  const S1 = 8200;
  const S2 = 9100;
  const C  = 11000;
  const D  = 14500;
  const RIPPLE_START = D + 120;
  const RIPPLE_END   = RIPPLE_START + 1800;

  let start = performance.now();
  let last  = start;

  function restart(){
    start = performance.now();
    last = start;
    txt.classList.remove('show');
    resetPetals();
  }
  addEventListener('pointerdown', restart, {passive:true});

  function clamp01(x){ return Math.max(0, Math.min(1, x)); }

  function step(now){
    const dt = Math.min(32, now-last); last = now;
    const elapsed = now - start;

    // 背景
    ctx.clearRect(0,0,W,H);
    ctx.fillStyle = '#02030a';
    ctx.fillRect(0,0,W,H);

    // 星空
    for(const s of stars){
      const tw = 0.6 + 0.4*Math.sin((now*0.001)*s.tw + s.x*10);
      ctx.globalAlpha = s.a * tw;
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.arc(s.x*W, s.y*H, s.r*DPR, 0, Math.PI*2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    const cx = W*0.5, cy = H*0.56;

    // 文字（最後出現）
    if(elapsed > D + 700) txt.classList.add('show');

    const pullIn = clamp01((elapsed - A) / (S1 - A));
    const popOut = clamp01((elapsed - S1) / (S2 - S1));
    const toHeart = clamp01((elapsed - C) / (D - C));

    // 花瓣
    for(const p of petals){
      const depth = (0.35 + p.z);
      const wind = Math.sin((now*0.001)*p.wob + p.wph) * 0.35 * DPR;

      if(elapsed < A){
        p.x += (p.vx + wind) * depth * (dt/16);
        p.y += (p.vy) * depth * (dt/16);
        p.rot += p.vr * (dt/16);

        if(p.y > H + p.size*2 || p.x < -p.size*3 || p.x > W + p.size*3){
          const np = spawnPetal();
          p.x = rand(-0.1, 1.1) * W;
          p.y = -rand(20, 220) * DPR;
          p.z = np.z; p.size = np.size;
          p.vx = np.vx; p.vy = np.vy;
          p.rot = np.rot; p.vr = np.vr;
          p.wob = np.wob; p.wph = np.wph;
          p.t = np.t;
        }
        drawPetal(p, 0.55 + 0.45*p.z);

      } else if(elapsed < S1){
        // 吸到中心
        const tx = cx + (Math.random()-0.5)*12*DPR;
        const ty = cy + (Math.random()-0.5)*12*DPR;

        const pull = 0.02 + 0.08*pullIn;
        p.x += (tx - p.x) * pull * (dt/16);
        p.y += (ty - p.y) * pull * (dt/16);
        p.rot += p.vr * 0.7;

        const fade = 1 - 0.85*pullIn;
        drawPetal(p, (0.55 + 0.45*p.z) * fade);

      } else if(elapsed < C){
        // 交給櫻花主體
        const fade = 0.35 * (1 - clamp01((elapsed - S1) / 900));
        drawPetal(p, (0.55 + 0.45*p.z) * fade);

      } else {
        // 愛心
        const hp = heartPoint(p.t);
        const scale = Math.min(W,H) * 0.018;
        const jitter = (Math.random()-0.5) * scale * 1.8;
        const tx = cx + (hp.x * scale) + jitter;
        const ty = cy - (hp.y * scale) + jitter*0.25;

        const pull = 0.015 + 0.03*toHeart;
        p.x += (tx - p.x) * pull * (dt/16);
