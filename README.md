<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
<title>La Misión de Milu 🍄</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Nunito:wght@600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --sky: #5C94FC;
    --sky-deep: #3A6FD8;
    --grass: #43B047;
    --grass-dark: #2E8B32;
    --brick: #C84C0C;
    --brick-dark: #9A3B09;
    --coin: #FFD84D;
    --coin-dark: #C99A00;
    --pipe: #00A650;
    --cream: #FFF7E6;
    --ink: #2B2118;
    --pink: #FF6FA0;
  }
  *{box-sizing:border-box; -webkit-tap-highlight-color: transparent;}
  html,body{margin:0;padding:0;height:100%;overflow-x:hidden;}
  body{
    font-family:'Nunito',sans-serif;
    background:linear-gradient(180deg, var(--sky) 0%, var(--sky) 60%, var(--sky-deep) 100%);
    min-height:100vh;
    position:relative;
    color:var(--ink);
  }
  .pixel{font-family:'Press Start 2P', monospace;}

  /* clouds */
  .cloud{
    position:absolute; background:#fff; border-radius:50%;
    box-shadow: 0 0 0 6px #fff;
    opacity:.95; z-index:0;
  }
  .cloud::before, .cloud::after{
    content:''; position:absolute; background:#fff; border-radius:50%;
  }
  .c1{width:60px;height:34px; top:6%; left:8%;}
  .c1::before{width:34px;height:34px; top:-16px; left:8px;}
  .c1::after{width:26px;height:26px; top:-10px; left:34px;}
  .c2{width:80px;height:40px; top:14%; right:10%;}
  .c2::before{width:40px;height:40px; top:-18px; left:14px;}
  .c2::after{width:30px;height:30px; top:-10px; left:46px;}
  .c3{width:50px;height:28px; top:30%; left:70%;}
  .c3::before{width:26px;height:26px; top:-12px; left:8px;}

  .sun{
    position:absolute; top:5%; left:50%; transform:translateX(-50%);
    width:70px; height:70px; border-radius:50%;
    background:var(--coin);
    box-shadow: 0 0 0 8px rgba(255,216,77,0.35);
    z-index:0;
  }

  #app{ position:relative; z-index:1; min-height:100vh; }
  .screen{ display:none; min-height:100vh; flex-direction:column; align-items:center; justify-content:center; padding:24px 16px; position:relative;}
  .screen.active{ display:flex; }

  /* ---------- START SCREEN ---------- */
  #start .title-card{
    background:var(--cream);
    border:6px solid var(--ink);
    border-radius:14px;
    padding:28px 22px;
    text-align:center;
    box-shadow: 10px 10px 0 rgba(0,0,0,0.25);
    max-width:440px;
  }
  #start h1{
    font-size:15px; line-height:1.9; margin:0 0 14px;
    color:var(--brick-dark);
    text-shadow: 2px 2px 0 #fff;
  }
  #start p.sub{
    font-size:16px; font-weight:700; margin:0 0 20px; color:var(--ink);
  }
  .mushroom{
    width:70px; height:56px; margin:0 auto 16px; position:relative;
  }
  .mushroom .cap{
    width:70px; height:38px; background:var(--brick); border-radius:35px 35px 0 0;
    border:4px solid var(--ink); position:relative; overflow:hidden;
  }
  .mushroom .cap span{ position:absolute; width:14px; height:14px; background:#fff; border-radius:50%; border:3px solid var(--ink);}
  .mushroom .cap span:nth-child(1){ top:6px; left:8px;}
  .mushroom .cap span:nth-child(2){ top:2px; left:28px;}
  .mushroom .cap span:nth-child(3){ top:8px; left:48px;}
  .mushroom .stem{
    width:34px; height:22px; background:#FFF3D6; border:4px solid var(--ink); border-top:none;
    margin:0 auto; border-radius:0 0 8px 8px;
  }

  .btn-start{
    font-family:'Press Start 2P', monospace;
    background:var(--coin);
    border:4px solid var(--ink);
    color:var(--ink);
    padding:16px 22px;
    font-size:13px;
    border-radius:8px;
    cursor:pointer;
    box-shadow: 5px 5px 0 var(--ink);
    animation:pulse 1.4s infinite;
  }
  .btn-start:active{ transform:translate(3px,3px); box-shadow:2px 2px 0 var(--ink); }
  @keyframes pulse{ 0%,100%{ transform:scale(1);} 50%{ transform:scale(1.05);} }

  /* ---------- MAP SCREEN ---------- */
  #map{ justify-content:flex-start; padding-top:18px; }
  .hud{
    width:100%; max-width:520px;
    display:flex; justify-content:space-between; align-items:center;
    background:var(--ink); color:var(--cream);
    border-radius:10px; padding:10px 16px; margin-bottom:18px;
    font-family:'Press Start 2P', monospace; font-size:10px;
  }
  .hud .coins{ display:flex; align-items:center; gap:6px;}
  .coin-ic{
    width:16px;height:16px;border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #FFF3B0, var(--coin) 60%, var(--coin-dark));
    border:2px solid var(--ink);
  }

  .path-wrap{
    position:relative; width:100%; max-width:520px; padding-bottom:40px;
  }
  svg#pathSvg{ width:100%; height:auto; display:block; }

  .station{
    position:absolute;
    width:58px; height:58px;
    transform:translate(-50%,-50%);
    cursor:pointer;
    z-index:3;
  }
  .qblock{
    width:100%; height:100%;
    background:var(--coin);
    border:4px solid var(--ink);
    border-radius:8px;
    display:flex; align-items:center; justify-content:center;
    font-family:'Press Start 2P', monospace;
    font-size:20px; color:var(--ink);
    box-shadow: 4px 4px 0 var(--ink);
    animation: bob 1.8s ease-in-out infinite;
  }
  .station.locked .qblock{ background:#9aa0a6; color:#555; box-shadow:4px 4px 0 #555; cursor:not-allowed; animation:none;}
  .station.done .qblock{ background:var(--pipe); color:#fff; box-shadow:4px 4px 0 var(--ink); animation:none;}
  .station .label{
    position:absolute; top:-26px; left:50%; transform:translateX(-50%);
    font-family:'Press Start 2P',monospace; font-size:8px; background:var(--ink); color:#fff;
    padding:3px 6px; border-radius:5px; white-space:nowrap;
  }
  @keyframes bob{ 0%,100%{ transform:translateY(0);} 50%{ transform:translateY(-8px);} }

  .castle{
    position:absolute; width:96px; height:96px; transform:translate(-50%,-70%);
    z-index:3;
  }
  .castle .body{
    width:100%; height:70%; background:var(--brick); border:4px solid var(--ink);
    position:absolute; bottom:0; border-radius:4px;
  }
  .castle .door{
    width:26px; height:34px; background:#3A2A1A; border:3px solid var(--ink); border-radius:6px 6px 0 0;
    position:absolute; bottom:0; left:50%; transform:translateX(-50%);
  }
  .castle .tower{
    width:20px; height:26px; background:var(--brick); border:3px solid var(--ink); position:absolute; top:6px;
  }
  .castle .tower.l{ left:2px; } .castle .tower.r{ right:2px; }
  .castle .flag{
    position:absolute; top:-18px; left:50%; width:3px; height:20px; background:var(--ink);
  }
  .castle .flag::after{
    content:''; position:absolute; top:0; left:3px; width:16px; height:12px; background:var(--pink);
    clip-path: polygon(0 0, 100% 50%, 0 100%);
  }

  /* runner avatar */
  #runner{
    position:absolute; width:34px; height:52px; z-index:4;
    transition: left 1s cubic-bezier(.4,0,.2,1), top 1s cubic-bezier(.4,0,.2,1);
  }
  #runner .hair{
    position:absolute; top:0; left:2px; width:30px; height:20px;
    background: linear-gradient(180deg,#D9B589,#C79A65);
    border-radius:14px 14px 4px 4px; border:2px solid var(--ink);
  }
  #runner .hair.tail{
    position:absolute; top:14px; left:-2px; width:8px; height:26px;
    background:#C79A65; border:2px solid var(--ink); border-radius:0 0 8px 8px;
    transform-origin: top center;
    animation: swish 0.4s infinite alternate;
  }
  #runner .head{
    position:absolute; top:8px; left:7px; width:20px; height:18px;
    background:#F3C6A0; border:2px solid var(--ink); border-radius:50%;
  }
  #runner .torso{
    position:absolute; top:24px; left:6px; width:22px; height:18px;
    background:var(--pipe); border:2px solid var(--ink); border-radius:6px;
  }
  #runner .leg{
    position:absolute; top:40px; width:8px; height:14px;
    background:#3A5AA0; border:2px solid var(--ink); border-radius:3px;
    transform-origin: top center;
  }
  #runner .leg.l{ left:6px; animation: legL 0.3s infinite alternate; }
  #runner .leg.r{ left:18px; animation: legR 0.3s infinite alternate; }
  @keyframes legL{ 0%{ transform:rotate(24deg);} 100%{ transform:rotate(-24deg);} }
  @keyframes legR{ 0%{ transform:rotate(-24deg);} 100%{ transform:rotate(24deg);} }
  @keyframes swish{ 0%{ transform:rotate(8deg);} 100%{ transform:rotate(-10deg);} }
  #runner.idle .leg, #runner.idle .hair.tail{ animation:none; }

  .ground-strip{
    width:100%; height:26px; background:repeating-linear-gradient(90deg, var(--grass-dark) 0 18px, var(--grass) 18px 36px);
    border-top:4px solid var(--ink);
  }

  /* ---------- MODAL ---------- */
  .overlay{
    position:fixed; inset:0; background:rgba(15,20,10,0.55);
    display:none; align-items:center; justify-content:center; z-index:20; padding:16px;
  }
  .overlay.active{ display:flex; }
  .modal{
    background:var(--cream); border:5px solid var(--ink); border-radius:14px;
    max-width:420px; width:100%; padding:22px; text-align:center;
    box-shadow: 8px 8px 0 rgba(0,0,0,0.3);
    animation: pop .25s ease;
  }
  @keyframes pop{ from{ transform:scale(.85); opacity:0;} to{ transform:scale(1); opacity:1;} }
  .modal .eyebrow{
    font-family:'Press Start 2P', monospace; font-size:10px; color:var(--brick-dark); margin-bottom:10px;
  }
  .modal h2{ font-size:19px; margin:0 0 18px; line-height:1.35; }
  .opt{
    display:block; width:100%; text-align:left;
    background:#fff; border:3px solid var(--ink); border-radius:10px;
    padding:12px 14px; margin-bottom:10px; font-weight:800; font-size:15px;
    cursor:pointer; color:var(--ink); box-shadow:3px 3px 0 var(--ink);
    transition: transform .1s;
  }
  .opt:active{ transform:translate(2px,2px); box-shadow:1px 1px 0 var(--ink); }
  .opt.correct{ background:#B9F0BF; border-color:var(--grass-dark); }
  .opt.wrong{ background:#FFC9C9; border-color:#B22222; }
  .feedback{ font-size:15px; font-weight:700; margin:14px 0 6px; min-height:24px; }
  .btn-next{
    font-family:'Press Start 2P', monospace; font-size:11px;
    background:var(--pipe); color:#fff; border:3px solid var(--ink);
    padding:12px 18px; border-radius:8px; cursor:pointer;
    box-shadow: 3px 3px 0 var(--ink); margin-top:8px; display:none;
  }
  .btn-next:active{ transform:translate(2px,2px); box-shadow:1px 1px 0 var(--ink); }

  /* ---------- FINAL SCREEN ---------- */
  #finale{ text-align:center; }
  #finale .card{
    background:var(--cream); border:6px solid var(--ink); border-radius:16px;
    padding:30px 22px; max-width:460px; box-shadow:10px 10px 0 rgba(0,0,0,0.3);
    position:relative; z-index:2;
  }
  #finale .baby{ font-size:54px; margin-bottom:6px; }
  #finale h1{ font-size:16px; color:var(--brick-dark); line-height:1.8; margin:0 0 6px; }
  #finale h2{ font-size:20px; margin:10px 0 6px; }
  #finale p{ font-size:15px; font-weight:700; line-height:1.5; margin:0 0 20px; }
  .score-pill{
    display:inline-block; font-family:'Press Start 2P',monospace; font-size:11px;
    background:var(--ink); color:var(--coin); padding:8px 14px; border-radius:20px; margin-bottom:18px;
  }
  .choice-row{ display:flex; gap:14px; justify-content:center; flex-wrap:wrap; position:relative; }
  .btn-yes{
    font-family:'Press Start 2P', monospace; font-size:14px;
    background:var(--pink); color:#fff; border:4px solid var(--ink);
    padding:18px 26px; border-radius:10px; cursor:pointer;
    box-shadow:5px 5px 0 var(--ink);
    animation: pulse 1.2s infinite;
  }
  .btn-yes:active{ transform:translate(3px,3px); box-shadow:2px 2px 0 var(--ink); }
  .btn-no{
    font-family:'Press Start 2P', monospace; font-size:14px;
    background:#eee; color:#777; border:4px solid var(--ink);
    padding:18px 26px; border-radius:10px; cursor:pointer;
    position:relative;
  }

  /* ---------- UNLOCK SCREEN ---------- */
  #unlock .card{
    background:var(--cream); border:6px solid var(--ink); border-radius:16px;
    padding:32px 24px; max-width:440px; box-shadow:10px 10px 0 rgba(0,0,0,0.3);
    text-align:center;
  }
  .lock-wrap{ margin-bottom:18px; }
  .lock{
    font-size:56px; display:inline-block;
    animation: shake 1.6s ease-in-out infinite;
  }
  .lock.opening{ animation: openLock .6s ease forwards; }
  @keyframes shake{
    0%,100%{ transform:rotate(0deg);} 10%{ transform:rotate(-8deg);} 20%{ transform:rotate(8deg);}
    30%{ transform:rotate(-6deg);} 40%{ transform:rotate(6deg);} 50%{ transform:rotate(0deg);}
  }
  @keyframes openLock{
    0%{ transform:scale(1) rotate(0deg);}
    50%{ transform:scale(1.3) rotate(-15deg);}
    100%{ transform:scale(1.5) rotate(0deg); opacity:0;}
  }
  #unlock h1{ font-size:15px; color:var(--brick-dark); line-height:1.8; margin:0 0 12px; font-family:'Press Start 2P',monospace;}
  #unlock p{ font-size:15px; font-weight:700; line-height:1.5; margin:0 0 22px; }
  .progress-dots{ display:flex; justify-content:center; gap:8px; margin-bottom:20px; }
  .progress-dots span{
    width:14px; height:14px; border-radius:50%; border:2px solid var(--ink); background:#eee;
  }
  .progress-dots span.filled{ background:var(--coin); }

  /* ---------- DIPLOMA / YES SCREEN ---------- */
  #yesScreen{ text-align:center; }
  .diploma{
    background:#FFFDF6; border:6px double var(--brick); border-radius:16px;
    padding:38px 26px 26px; max-width:460px; position:relative;
    box-shadow:10px 10px 0 rgba(0,0,0,0.3);
  }
  .diploma::before{
    content:''; position:absolute; inset:9px; border:2px solid var(--coin-dark);
    border-radius:10px; pointer-events:none;
  }
  .diploma-ribbon{
    position:absolute; top:-28px; left:50%; transform:translateX(-50%);
    font-size:42px; filter:drop-shadow(2px 2px 0 rgba(0,0,0,0.25));
  }
  .diploma-eyebrow{
    font-family:'Press Start 2P',monospace; font-size:10px; color:var(--brick-dark);
    letter-spacing:1px; margin:12px 0 8px;
  }
  .diploma-title{ font-size:25px; color:var(--brick-dark); margin:0 0 12px; font-weight:800; }
  .diploma-seal{ font-size:32px; margin-bottom:10px; }
  .diploma-body{ font-size:15px; font-weight:700; margin:5px 0; color:var(--ink); }
  .diploma-name{
    font-family:'Press Start 2P',monospace; font-size:15px; color:var(--ink);
    margin:12px 0; letter-spacing:1px;
  }
  .diploma-highlight{ font-size:16px; font-weight:800; color:var(--pipe); margin:18px 0 4px; }
  .diploma-love{ font-size:21px; font-weight:800; color:var(--pink); margin:12px 0 20px; }
  .diploma-signatures{
    display:flex; justify-content:space-between; font-size:11px; font-weight:700;
    color:#777; border-top:2px dashed var(--ink); padding-top:12px; margin-top:6px;
  }

  .confetti{ position:fixed; top:-20px; z-index:30; pointer-events:none; border-radius:2px; }

  @media (max-width:380px){
    #start h1{ font-size:13px; }
    .modal h2{ font-size:17px; }
  }
</style>
</head>
<body>

<div class="sun"></div>
<div class="cloud c1"></div>
<div class="cloud c2"></div>
<div class="cloud c3"></div>

<div id="app">

  <!-- START -->
  <div class="screen active" id="start">
    <div class="title-card">
      <div class="mushroom"><div class="cap"><span></span><span></span><span></span></div><div class="stem"></div></div>
      <h1>LA MISIÓN<br>DE MILU</h1>
      <p class="sub">Bati te dejó un desafío antes de conocerte oficialmente... ¿te animás?</p>
      <button class="btn-start" onclick="goTo('map'); placeRunner(0); ">▶ START</button>
    </div>
  </div>

  <!-- MAP -->
  <div class="screen" id="map">
    <div class="hud">
      <span>MILU</span>
      <span class="coins"><span class="coin-ic"></span> <span id="coinCount">0</span>/4</span>
    </div>
    <div class="path-wrap" id="pathWrap">
      <svg id="pathSvg" viewBox="0 0 500 620" preserveAspectRatio="none">
        <path d="M 60 580 Q 40 470 140 430 Q 260 380 120 300 Q 20 240 130 170 Q 250 110 200 60"
              fill="none" stroke="#FFE9A8" stroke-width="26" stroke-linecap="round"/>
        <path d="M 60 580 Q 40 470 140 430 Q 260 380 120 300 Q 20 240 130 170 Q 250 110 200 60"
              fill="none" stroke="#C99A00" stroke-width="26" stroke-linecap="round" stroke-dasharray="2 22" opacity="0.5"/>
      </svg>
      <div class="station" id="st0" style="left:9%; top:93.5%;" onclick="openStation(0)">
        <div class="label">1</div>
        <div class="qblock">?</div>
      </div>
      <div class="station locked" id="st1" style="left:52%; top:69.5%;" onclick="openStation(1)">
        <div class="label">2</div>
        <div class="qblock">?</div>
      </div>
      <div class="station locked" id="st2" style="left:24%; top:48.5%;" onclick="openStation(2)">
        <div class="label">3</div>
        <div class="qblock">?</div>
      </div>
      <div class="station locked" id="st3" style="left:46%; top:27.5%;" onclick="openStation(3)">
        <div class="label">4</div>
        <div class="qblock">?</div>
      </div>
      <div class="castle" style="left:40%; top:8%;">
        <div class="tower l"></div><div class="tower r"></div>
        <div class="body"><div class="door"></div></div>
        <div class="flag"></div>
      </div>
      <div id="runner" class="idle">
        <div class="hair"></div>
        <div class="hair tail"></div>
        <div class="head"></div>
        <div class="torso"></div>
        <div class="leg l"></div>
        <div class="leg r"></div>
      </div>
    </div>
  </div>

  <!-- UNLOCK (transición antes de la pregunta final) -->
  <div class="screen" id="unlock">
    <div class="card">
      <div class="progress-dots" id="progressDots"></div>
      <div class="lock-wrap"><div class="lock" id="lockIcon">🔒</div></div>
      <h1 id="unlockPre">A PESAR DE NO HABER ACERTADO TODO...</h1>
      <p id="unlockMsg">Bati igual te tiene guardada una pregunta muy importante.</p>
      <button class="btn-start" id="unlockBtn" onclick="revealQuestion()">🔓 ACCEDER A LA PREGUNTA</button>
    </div>
  </div>

  <!-- FINALE -->
  <div class="screen" id="finale">
    <div class="card">
      <div class="baby">👶</div>
      <h1>¡LLEGASTE AL CASTILLO!</h1>
      <h2>Bati tiene una última pregunta para vos, Milu...</h2>
      <p>¿Querés ser su madrina?</p>
      <div class="choice-row">
        <button class="btn-yes" onclick="sayYes()">SÍ, QUIERO 💗</button>
        <button class="btn-no" id="noBtn" onmouseover="dodgeNo()" ontouchstart="dodgeNo(event)" onclick="dodgeNo()">no</button>
      </div>
    </div>
  </div>

  <!-- YES → DIPLOMA -->
  <div class="screen" id="yesScreen">
    <div class="diploma">
      <div class="diploma-ribbon">🎖️</div>
      <p class="diploma-eyebrow">DIPLOMA OFICIAL</p>
      <h1 class="diploma-title">Madrina de Bati</h1>
      <div class="diploma-seal">👑</div>
      <p class="diploma-body">Por la presente se certifica que</p>
      <p class="diploma-name">MILU</p>
      <p class="diploma-body">acaba de convertirse, oficial y definitivamente, en la madrina de Bati.</p>
      <p class="diploma-highlight">Bati ya sabe que va a tener la mejor madrina del mundo.</p>
      <p class="diploma-love">Te amamos, Milu 💗</p>
      <div class="diploma-signatures">
        <span>🐾 Firma: Bati</span>
        <span>📅 <span id="todayDate"></span></span>
      </div>
    </div>
  </div>

</div>

<div class="ground-strip" style="position:fixed; bottom:0; left:0;"></div>

<!-- QUESTION MODAL -->
<div class="overlay" id="overlay">
  <div class="modal">
    <div class="eyebrow" id="modalEyebrow">ESTACIÓN 1</div>
    <h2 id="modalQ">Pregunta</h2>
    <div id="modalOpts"></div>
    <div class="feedback" id="modalFeedback"></div>
    <button class="btn-next" id="nextBtn" onclick="closeModal()">SIGUIENTE ▶</button>
  </div>
</div>

<script>
const stations = [
  {
    eyebrow: "ESTACIÓN 1 · EL PESO",
    q: "¿Cuánto pesó Bati al nacer?",
    opts: ["3,200 kg", "3,860 kg", "4,100 kg"],
    correct: 1,
    okMsg: "¡Exacto! Un campeón de 3,860 kg 💪",
    failMsg: "¡Casi! Pesó 3,860 kg 🍼"
  },
  {
    eyebrow: "ESTACIÓN 2 · LA ESTATURA",
    q: "¿Cuánto midió al nacer?",
    opts: ["54 cm", "48 cm", "51 cm"],
    correct: 2,
    okMsg: "¡Justo! 51 cm de puro amor 📏",
    failMsg: "¡Ups! Midió 51 cm 📏"
  },
  {
    eyebrow: "ESTACIÓN 3 · EL LUGAR",
    q: "¿En qué sanatorio nació Bati?",
    opts: ["Sanatorio Mater Dei", "Sanatorio Finochietto", "Sanatorio Otamendi"],
    correct: 2,
    okMsg: "¡Correcto! Otamendi, testigo del debut 🏥",
    failMsg: "Fue en el Sanatorio Otamendi 🏥"
  },
  {
    eyebrow: "ESTACIÓN 4 · SU IDENTIDAD",
    q: "¿Con qué número empieza su nuevo DNI?",
    opts: ["68 millones", "75 millones", "71 millones"],
    correct: 2,
    okMsg: "¡Sabés todo! DNI que arranca con 71 millones 🪪",
    failMsg: "Arranca con 71 millones 🪪"
  }
];

let score = 0;
let currentStation = 0;
let answered = [false,false,false,false];

const stationPositions = [
  {left:9, top:93.5},
  {left:52, top:69.5},
  {left:24, top:48.5},
  {left:46, top:27.5},
];
const castlePos = {left:47, top:16};

function goTo(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function placeRunner(stationIndex){
  const runner = document.getElementById('runner');
  const wrap = document.getElementById('pathWrap');
  const pos = stationIndex < stationPositions.length ? stationPositions[stationIndex] : castlePos;
  const rect = wrap.getBoundingClientRect();
  const x = rect.width * (pos.left/100) - 17;
  const y = rect.height * (pos.top/100) - 60;
  runner.style.left = x + 'px';
  runner.style.top = y + 'px';
}

window.addEventListener('resize', ()=> placeRunner(currentStationForRunner()));
function currentStationForRunner(){
  for(let i=0;i<4;i++){ if(!answered[i]) return i; }
  return 4;
}

function openStation(i){
  if(document.getElementById('st'+i).classList.contains('locked')) return;
  if(answered[i]) return;
  currentStation = i;
  const s = stations[i];
  document.getElementById('modalEyebrow').textContent = s.eyebrow;
  document.getElementById('modalQ').textContent = s.q;
  const optsWrap = document.getElementById('modalOpts');
  optsWrap.innerHTML = '';
  document.getElementById('modalFeedback').textContent = '';
  document.getElementById('nextBtn').style.display = 'none';
  s.opts.forEach((opt, idx)=>{
    const b = document.createElement('button');
    b.className = 'opt';
    b.textContent = opt;
    b.onclick = ()=> selectOpt(idx);
    optsWrap.appendChild(b);
  });
  document.getElementById('overlay').classList.add('active');
}

function selectOpt(idx){
  const s = stations[currentStation];
  const btns = document.querySelectorAll('#modalOpts .opt');
  btns.forEach(b=>b.onclick=null);
  btns[idx].classList.add(idx===s.correct ? 'correct':'wrong');
  if(idx!==s.correct){ btns[s.correct].classList.add('correct'); }
  const fb = document.getElementById('modalFeedback');
  if(idx===s.correct){
    score++;
    document.getElementById('coinCount').textContent = score;
    fb.textContent = s.okMsg;
    fb.style.color = '#2E8B32';
  } else {
    fb.textContent = s.failMsg;
    fb.style.color = '#B22222';
  }
  answered[currentStation] = true;
  document.getElementById('st'+currentStation).classList.remove('locked');
  document.getElementById('st'+currentStation).classList.add('done');
  document.getElementById('st'+currentStation).querySelector('.qblock').textContent = '✓';
  if(currentStation < 3){
    document.getElementById('st'+(currentStation+1)).classList.remove('locked');
  }
  document.getElementById('nextBtn').style.display = 'inline-block';
}

function closeModal(){
  document.getElementById('overlay').classList.remove('active');
  const nextIdx = currentStationForRunner();
  placeRunner(nextIdx);
  if(nextIdx === 4){
    setTimeout(()=> showUnlockScreen(), 500);
  }
}

function showUnlockScreen(){
  const dotsWrap = document.getElementById('progressDots');
  dotsWrap.innerHTML = '';
  for(let i=0;i<4;i++){
    const d = document.createElement('span');
    if(i<score) d.classList.add('filled');
    dotsWrap.appendChild(d);
  }
  const pre = document.getElementById('unlockPre');
  const msg = document.getElementById('unlockMsg');
  if(score === 4){
    pre.textContent = "¡PUNTAJE PERFECTO! 4/4 🏆";
    msg.textContent = "Sabés absolutamente todo de Bati. Y ahora, tiene algo muy importante para preguntarte.";
  } else {
    pre.textContent = "A PESAR DE NO HABER ACERTADO TODO...";
    msg.textContent = `Acertaste ${score} de 4, pero eso no importa nada: Bati igual te tiene guardada una pregunta muy importante.`;
  }
  document.getElementById('lockIcon').classList.remove('opening');
  document.getElementById('lockIcon').textContent = '🔒';
  document.getElementById('unlockBtn').style.display = 'inline-block';
  goTo('unlock');
}

function revealQuestion(){
  const lock = document.getElementById('lockIcon');
  document.getElementById('unlockBtn').style.display = 'none';
  lock.classList.add('opening');
  lock.textContent = '🔓';
  setTimeout(()=>{
    goTo('finale');
    launchConfettiBurst(18);
  }, 550);
}

function dodgeNo(e){
  const btn = document.getElementById('noBtn');
  const row = btn.parentElement.getBoundingClientRect();
  const maxX = row.width - 90;
  const maxY = 10;
  const randX = Math.random()*maxX - maxX/2;
  const randY = (Math.random()*20)-10;
  btn.style.position = 'relative';
  btn.style.left = randX + 'px';
  btn.style.top = randY + 'px';
}

function sayYes(){
  const opts = { day:'numeric', month:'long', year:'numeric' };
  document.getElementById('todayDate').textContent = new Date().toLocaleDateString('es-AR', opts);
  goTo('yesScreen');
  launchConfettiBurst(40);
}

function launchConfettiBurst(n){
  const colors = ['#FFD84D','#FF6FA0','#43B047','#5C94FC','#C84C0C'];
  for(let i=0;i<n;i++){
    setTimeout(()=>{
      const el = document.createElement('div');
      el.className = 'confetti';
      const size = 6 + Math.random()*6;
      el.style.width = size+'px';
      el.style.height = size+'px';
      el.style.left = Math.random()*100 + 'vw';
      el.style.background = colors[Math.floor(Math.random()*colors.length)];
      document.body.appendChild(el);
      const duration = 2500 + Math.random()*1500;
      const rotate = Math.random()*720 - 360;
      el.animate([
        { transform:`translateY(0) rotate(0deg)`, opacity:1 },
        { transform:`translateY(100vh) rotate(${rotate}deg)`, opacity:0.9 }
      ], { duration, easing:'ease-in' });
      setTimeout(()=> el.remove(), duration+100);
    }, i*40);
  }
}

// init
window.addEventListener('load', ()=> placeRunner(0));
</script>

</body>
</html>
