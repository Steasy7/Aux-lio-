
Index.html

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Painel Sielzada PRO</title>

<style>
body{
  margin:0;
  background:#050505;
  font-family:Arial;
  color:white;
  overflow:hidden;
}

/* FUNDO TECH */
canvas{
  position:fixed;
  top:0;
  left:0;
  z-index:-1;
}

/* CARD */
.container{
  max-width:360px;
  margin:80px auto;
  padding:20px;
  border-radius:20px;
  border:1px solid rgba(255,140,0,0.4);
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(10px);
  text-align:center;
}

/* AVATAR */
.avatar{
  width:90px;
  height:90px;
  border-radius:50%;
  border:3px solid #ff8c00;
  margin:auto;
  margin-bottom:10px;
  background:url('https://i.imgur.com/1X6GZ6P.png') center/cover;
}

/* INPUT */
input{
  width:90%;
  padding:12px;
  border-radius:12px;
  border:none;
  background:#111;
  color:white;
}

/* BOTÃO */
button{
  width:95%;
  padding:15px;
  margin-top:15px;
  border:none;
  border-radius:15px;
  background:#ff8c00;
  color:white;
  font-weight:bold;
}

/* CARDS */
.card{
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:#0f0f0f;
  padding:15px;
  border-radius:15px;
  margin-top:10px;
}

/* SWITCH PRO */
.switch{
  width:45px;
  height:22px;
  background:#333;
  border-radius:20px;
  position:relative;
  transition:0.3s;
}

.switch::after{
  content:'';
  width:18px;
  height:18px;
  background:white;
  position:absolute;
  top:2px;
  left:2px;
  border-radius:50%;
  transition:0.3s;
}

.active{
  background:#ff8c00;
}

.active::after{
  left:24px;
}

/* ESCONDER */
.hidden{
  display:none;
}
</style>
</head>

<body>

<canvas id="bg"></canvas>

<!-- LOGIN -->
<div id="login" class="container">
  <div class="avatar"></div>
  <h3>Insira sua Key</h3>
  <input id="key" placeholder="Digite a key...">
  <button onclick="login()">LOGAR</button>
</div>

<!-- PAINEL -->
<div id="panel" class="container hidden">
  <h2>PAINEL V3 PRO</h2>

  <div class="card">
    <span>Aimbot legit</span>
    <div class="switch" onclick="toggle(this,'aimbot')"></div>
  </div>

  <div class="card">
    <span>Reduzir Lags</span>
    <div class="switch" onclick="toggle(this,'lag')"></div>
  </div>

  <div class="card">
    <span>Melhorar 2x</span>
    <div class="switch" onclick="toggle(this,'2x')"></div>
  </div>

  <div class="card">
    <span>Aumentar FPS</span>
    <div class="switch" onclick="toggle(this,'fps')"></div>
  </div>

  <button onclick="abrir()">ABRIR</button>
</div>

<script>
/* =========================
   SISTEMA DE KEY (LOCAL + PRONTO PRA API)
========================= */

const KEYS_VALIDAS = ["PRO123", "SIELZADA", "VIP999"];

function login(){
  let key = document.getElementById("key").value;

  if(KEYS_VALIDAS.includes(key)){
    localStorage.setItem("logado", "true");
    document.getElementById("login").classList.add("hidden");
    document.getElementById("panel").classList.remove("hidden");
    carregarEstado();
  } else {
    alert("Key inválida!");
  }
}

/* AUTO LOGIN */
if(localStorage.getItem("logado") === "true"){
  document.getElementById("login").classList.add("hidden");
  document.getElementById("panel").classList.remove("hidden");
}

/* =========================
   SWITCH + SAVE
========================= */

function toggle(el, nome){
  el.classList.toggle("active");
  localStorage.setItem(nome, el.classList.contains("active"));
}

function carregarEstado(){
  document.querySelectorAll(".switch").forEach((el,i)=>{
    let nomes = ["aimbot","lag","2x","fps"];
    if(localStorage.getItem(nomes[i]) === "true"){
      el.classList.add("active");
    }
  });
}

/* =========================
   BOTÃO
========================= */

function abrir(){
  alert("Função ativada 🔥");
}

/* =========================
   FUNDO ANIMADO (PARTÍCULAS)
========================= */

const canvas = document.getElementById("bg");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let particles = [];

for(let i=0;i<60;i++){
  particles.push({
    x:Math.random()*canvas.width,
    y:Math.random()*canvas.height,
    vx:(Math.random()-0.5),
    vy:(Math.random()-0.5)
  });
}

function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  particles.forEach(p=>{
    p.x+=p.vx;
    p.y+=p.vy;

    ctx.fillStyle="#ff8c00";
    ctx.fillRect(p.x,p.y,2,2);
  });

  requestAnimationFrame(draw);
}

draw();
</script>

</body>
</html>
