<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DEEP — Abyss Protocol</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Creepster&display=swap');
  *{margin:0;padding:0;box-sizing:border-box;}
  body{background:#000;overflow:hidden;font-family:'Share Tech Mono',monospace;cursor:crosshair;}
  canvas{display:block;}
  #rocks-hud{position:fixed;top:20px;left:20px;display:flex;gap:8px;z-index:10;}
  .rock-slot{width:22px;height:22px;border-radius:50%;border:2px solid #333;background:#111;transition:all 0.3s;}
  #harpoon-hud{position:fixed;top:20px;right:20px;color:#f80;font-size:13px;text-shadow:0 0 8px #f80;text-align:right;z-index:10;line-height:1.8;}
  #hud{position:fixed;bottom:20px;left:20px;color:#0ff;font-size:13px;text-shadow:0 0 8px #0ff;z-index:10;line-height:1.8;}
  #stamina-bar-wrap{position:fixed;bottom:20px;right:20px;width:160px;z-index:10;}
  #stamina-label{color:#0f8;font-size:12px;text-shadow:0 0 6px #0f8;margin-bottom:4px;}
  #stamina-bar{height:10px;background:#0f8;border-radius:5px;box-shadow:0 0 8px #0f8;transition:width 0.05s;}
  #stamina-bg{height:10px;background:#051505;border-radius:5px;width:160px;}
  #menu{position:fixed;top:0;left:0;width:100%;height:100%;background:#000;display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:100;}
  #menu::before{content:'';position:absolute;top:0;left:0;width:100%;height:100%;background:radial-gradient(ellipse at center,#001520 0%,#000 70%);}
  #menu h1{position:relative;font-family:'Creepster',cursive;font-size:90px;color:#0ff;text-shadow:0 0 40px #0ff,0 0 80px #07f,0 0 120px #004;letter-spacing:12px;margin-bottom:6px;}
  #menu .sub-title{position:relative;color:#0a8;font-size:15px;letter-spacing:8px;margin-bottom:50px;}
  .menu-section{position:relative;margin-bottom:28px;text-align:center;}
  .menu-section h3{color:#0ff;font-size:13px;letter-spacing:5px;margin-bottom:12px;opacity:0.6;}
  .btn-group{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;}
  .menu-btn{background:transparent;border:1px solid #0ff4;color:#0ff;font-family:'Share Tech Mono',monospace;font-size:12px;padding:10px 22px;cursor:pointer;letter-spacing:2px;transition:all 0.2s;text-transform:uppercase;}
  .menu-btn:hover,.menu-btn.active{background:#0ff;color:#000;box-shadow:0 0 20px #0ff;border-color:#0ff;}
  .start-btn{position:relative;margin-top:20px;background:transparent;border:2px solid #0ff;color:#0ff;font-family:'Creepster',cursive;font-size:38px;padding:14px 70px;cursor:pointer;letter-spacing:5px;transition:all 0.3s;}
  .start-btn:hover{background:#0ff1;box-shadow:0 0 50px #0ff;transform:scale(1.05);}
  .controls-info{position:relative;color:#0a8;font-size:11px;line-height:2.2;margin-top:28px;text-align:center;letter-spacing:1px;}
  #jumpscare{position:fixed;top:0;left:0;width:100%;height:100%;display:none;z-index:999;background:#000;align-items:center;justify-content:center;flex-direction:column;}
  #jumpscare canvas{position:absolute;top:0;left:0;}
  #jumpscare .scare-text{position:relative;z-index:2;font-family:'Creepster',cursive;font-size:100px;color:#f00;text-shadow:0 0 60px #f00;animation:flicker 0.08s infinite;}
  @keyframes flicker{0%,100%{opacity:1;transform:scale(1)}50%{opacity:0.5;transform:scale(1.03)}}
  #win-screen{position:fixed;top:0;left:0;width:100%;height:100%;background:#000;display:none;flex-direction:column;align-items:center;justify-content:center;z-index:200;}
  #win-screen h2{font-family:'Creepster',cursive;font-size:72px;color:#ff0;text-shadow:0 0 50px #ff0;letter-spacing:6px;}
  #win-screen p{color:#0ff;font-size:16px;margin-top:20px;letter-spacing:2px;}
  #win-screen button{margin-top:35px;background:transparent;border:2px solid #ff0;color:#ff0;font-family:'Creepster',cursive;font-size:32px;padding:12px 55px;cursor:pointer;transition:all 0.3s;}
  #win-screen button:hover{background:#ff02;box-shadow:0 0 40px #ff0;}
  #minimap{position:fixed;bottom:55px;left:20px;z-index:10;opacity:0.7;}
  #minimap canvas{border:1px solid #0ff3;border-radius:2px;}
  #minimap-label{color:#0ff;font-size:10px;margin-bottom:3px;text-shadow:0 0 6px #0ff;}
</style>
</head>
<body>
<canvas id="gameCanvas"></canvas>
<div id="rocks-hud"></div>
<div id="harpoon-hud">⚡ HARPOON<br><span id="harpoon-status">READY</span></div>
<div id="hud">ROCKS: <span id="rock-count">0</span>/8 &nbsp;|&nbsp; <span id="map-name">-</span></div>
<div id="stamina-bar-wrap">
  <div id="stamina-label">▶ STAMINA</div>
  <div id="stamina-bg"><div id="stamina-bar" style="width:160px"></div></div>
</div>
<div id="minimap"><div id="minimap-label">SONAR</div><canvas id="minimapCanvas" width="120" height="90"></canvas></div>

<div id="menu">
  <h1>DEEP</h1>
  <div class="sub-title">A B Y S S &nbsp; P R O T O C O L</div>
  <div class="menu-section">
    <h3>— SELECT MAP —</h3>
    <div class="btn-group">
      <button class="menu-btn active" data-map="0">TRENCH ZERO</button>
      <button class="menu-btn" data-map="1">CORAL GRAVEYARD</button>
      <button class="menu-btn" data-map="2">THE VOID</button>
    </div>
  </div>
  <div class="menu-section">
    <h3>— DIFFICULTY —</h3>
    <div class="btn-group">
      <button class="menu-btn" data-diff="easy">EASY</button>
      <button class="menu-btn active" data-diff="medium">MEDIUM</button>
      <button class="menu-btn" data-diff="hard">HARD</button>
    </div>
  </div>
  <button class="start-btn" id="start-btn">DESCEND</button>
  <div class="controls-info">
    WASD · ARROWS — MOVE &nbsp;|&nbsp; SHIFT — SPRINT &nbsp;|&nbsp; CLICK — HARPOON (15s cooldown)<br>
    COLLECT 8 GLOWING ROCKS · HIDE IN SEAWEED &amp; CAVES · GREEN ARROW GUIDES EVERY 10s
  </div>
</div>
<div id="jumpscare">
  <canvas id="scareCanvas"></canvas>
  <div class="scare-text">CONSUMED</div>
</div>
<div id="win-screen">
  <h2>🔮 ALL ROCKS RECOVERED 🔮</h2>
  <p>You survived the abyss... this time.</p>
  <button onclick="showMenu()">SURFACE</button>
</div>

<script>
const canvas=document.getElementById('gameCanvas');
const ctx=canvas.getContext('2d');
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
const mmCanvas=document.getElementById('minimapCanvas');
const mmCtx=mmCanvas.getContext('2d');

// Much bigger world
const WORLD_W=18000, WORLD_H=14000;
const FLASHLIGHT_R=210;
const ROCK_COLORS=['#ff3030','#ff8800','#ffff00','#00ff88','#00ffff','#0088ff','#cc44ff','#ff44cc'];
const MAPS=[
  {name:'TRENCH ZERO',bg:'#010608',water:'#010406',accent:'#0a1a30'},
  {name:'CORAL GRAVEYARD',bg:'#080305',water:'#060204',accent:'#200810'},
  {name:'THE VOID',bg:'#000000',water:'#000003',accent:'#050510'},
];
const DIFFS={
  easy:  {fishCount:4, fishSpeed:0.65,fishSize:1.0,detect:190},
  medium:{fishCount:6, fishSpeed:1.05,fishSize:1.2,detect:260},
  hard:  {fishCount:10,fishSpeed:1.6, fishSize:1.5,detect:350},
};

let selectedMap=0,selectedDiff='medium',gameActive=false;
let player,camera,rocks,fish,harpoons,particles,hideZones,boulders,worldProps;
let harpoonCooldown=0,stamina=100;
let keys={},mouseX=0,mouseY=0,animFrame,mapData;
// Guide arrow state
let arrowTimer=0,arrowVisible=false,arrowAngle=0,arrowFade=0,targetRockIdx=0;
let lastTime=0;

document.querySelectorAll('[data-map]').forEach(b=>b.addEventListener('click',()=>{
  document.querySelectorAll('[data-map]').forEach(x=>x.classList.remove('active'));
  b.classList.add('active');selectedMap=+b.dataset.map;
}));
document.querySelectorAll('[data-diff]').forEach(b=>b.addEventListener('click',()=>{
  document.querySelectorAll('[data-diff]').forEach(x=>x.classList.remove('active'));
  b.classList.add('active');selectedDiff=b.dataset.diff;
}));
document.getElementById('start-btn').addEventListener('click',startGame);
canvas.addEventListener('click',shootHarpoon);
document.addEventListener('keydown',e=>{keys[e.code]=true;if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight',' '].includes(e.key))e.preventDefault();});
document.addEventListener('keyup',e=>keys[e.code]=false);
document.addEventListener('mousemove',e=>{mouseX=e.clientX;mouseY=e.clientY;});
window.addEventListener('resize',()=>{canvas.width=window.innerWidth;canvas.height=window.innerHeight;});

function showMenu(){
  document.getElementById('menu').style.display='flex';
  document.getElementById('win-screen').style.display='none';
  gameActive=false;cancelAnimationFrame(animFrame);
}

function startGame(){
  document.getElementById('menu').style.display='none';
  document.getElementById('jumpscare').style.display='none';
  document.getElementById('win-screen').style.display='none';
  gameActive=true;
  mapData=MAPS[selectedMap];
  document.getElementById('map-name').textContent=mapData.name;
  initGame();
  lastTime=performance.now();
  gameLoop();
}

// Pre-generate stable random terrain from seed
function seededRand(seed){let s=seed;return()=>{s=(s*16807+0)%2147483647;return(s-1)/2147483646;};}

function initGame(){
  const diff=DIFFS[selectedDiff];
  stamina=100;harpoonCooldown=0;
  arrowTimer=0;arrowVisible=false;arrowFade=0;
  player={x:WORLD_W/2,y:WORLD_H/2,vx:0,vy:0,w:44,h:24,speed:2.8,rocksCollected:0,hidden:false,angle:0};
  camera={x:WORLD_W/2-canvas.width/2,y:WORLD_H/2-canvas.height/2};

  // Rocks - spread very far apart across the huge map
  rocks=[];
  // Divide map into 8 zones and place one rock in each zone
  const zoneW=WORLD_W/4, zoneH=WORLD_H/2;
  for(let i=0;i<8;i++){
    const col=i%4, row=Math.floor(i/4);
    let rx,ry,attempts=0;
    do{
      rx=col*zoneW+400+Math.random()*(zoneW-800);
      ry=row*zoneH+400+Math.random()*(zoneH-800);
      attempts++;
    } while(attempts<50&&dist(rx,ry,WORLD_W/2,WORLD_H/2)<1200);
    rocks.push({x:rx,y:ry,color:ROCK_COLORS[i],collected:false,pulse:Math.random()*Math.PI*2,r:15,idx:i});
  }

  // Hide zones - many more, spread across the world, bigger
  hideZones=[];
  const rnd=seededRand(selectedMap*999+17);
  for(let i=0;i<160;i++){
    const type=rnd()<0.55?'seaweed':'cave';
    hideZones.push({
      x:200+rnd()*(WORLD_W-400),y:200+rnd()*(WORLD_H-400),
      type, w:(type==='seaweed'?120:100)+rnd()*140, h:(type==='seaweed'?100:80)+rnd()*80,
      phase:rnd()*Math.PI*2, density:0.6+rnd()*0.6
    });
  }

  // Boulders for terrain
  boulders=[];
  const rnd2=seededRand(selectedMap*777+31);
  for(let i=0;i<500;i++){
    boulders.push({x:rnd2()*WORLD_W,y:rnd2()*WORLD_H,rx:30+rnd2()*140,ry:18+rnd2()*80,rot:rnd2()*Math.PI,shade:rnd2()});
  }

  // World props – hydrothermal vents, shipwrecks, coral pillars, bone fields, etc.
  worldProps=[];
  const rnd3=seededRand(selectedMap*1337+99);
  const propTypes=['vent','vent','vent','shipwreck','pillar','pillar','bones','bones','tube','tube','arch','debris','chasm','mushroom','mushroom'];
  for(let i=0;i<220;i++){
    const type=propTypes[Math.floor(rnd3()*propTypes.length)];
    worldProps.push({
      x:rnd3()*WORLD_W, y:rnd3()*WORLD_H,
      type, scale:0.6+rnd3()*1.4, rot:rnd3()*Math.PI*2,
      phase:rnd3()*Math.PI*2, shade:rnd3(),
      w:80+rnd3()*200, h:60+rnd3()*160,
    });
  }

  fish=[];
  spawnFish(diff.fishCount,diff.fishSpeed,diff.fishSize);
  harpoons=[];particles=[];

  const rocksHud=document.getElementById('rocks-hud');
  rocksHud.innerHTML='';
  ROCK_COLORS.forEach((c,i)=>{
    const sl=document.createElement('div');sl.className='rock-slot';sl.id='slot-'+i;
    rocksHud.appendChild(sl);
  });
}

// 12 distinct fish types
const FISH_TYPE_NAMES=['angler','jellyfish','eel','crab','leviathan','eyeball','spider','lantern','puffer','ghost','serpent','maw'];

function makeFish(speed,size,rx,ry){
  const type=FISH_TYPE_NAMES[Math.floor(Math.random()*FISH_TYPE_NAMES.length)];
  return{
    x:rx,y:ry,speed,size,type,
    angle:Math.random()*Math.PI*2,
    wobble:Math.random()*Math.PI*2,
    eyePhase:Math.random()*Math.PI*2,
    lurePulse:Math.random()*Math.PI*2,
    alert:false,alertTimer:0,dead:false,deathTimer:0,
    tentacles:Array.from({length:4+Math.floor(Math.random()*5)},()=>({len:14+Math.random()*28,phase:Math.random()*Math.PI*2,spd:0.04+Math.random()*0.1})),
    distorted:Math.random(),wanderAngle:Math.random()*Math.PI*2,wanderTimer:0,
  };
}

function spawnFish(count,speed,sizeMul){
  for(let i=0;i<count;i++){
    let fx,fy,tries=0;
    do{fx=Math.random()*WORLD_W;fy=Math.random()*WORLD_H;tries++;}
    while(tries<50&&dist(fx,fy,player.x,player.y)<600);
    fish.push(makeFish(speed*(0.75+Math.random()*0.5),sizeMul*(0.8+Math.random()*0.55),fx,fy));
  }
}

function dist(x1,y1,x2,y2){return Math.sqrt((x2-x1)**2+(y2-y1)**2);}

function shootHarpoon(){
  if(!gameActive||harpoonCooldown>0)return;
  harpoonCooldown=15;
  const wx=mouseX+camera.x,wy=mouseY+camera.y;
  const a=Math.atan2(wy-player.y,wx-player.x);
  harpoons.push({x:player.x,y:player.y,vx:Math.cos(a)*14,vy:Math.sin(a)*14,alive:true});
}

function gameLoop(ts=0){
  if(!gameActive)return;
  const dt=Math.min((ts-lastTime)/16.67,3);lastTime=ts;
  update(dt);render();
  animFrame=requestAnimationFrame(gameLoop);
}

function update(dt){
  const diff=DIFFS[selectedDiff];
  const t=performance.now()*0.001;
  const sprinting=(keys['ShiftLeft']||keys['ShiftRight'])&&stamina>0;
  const spd=player.speed*(sprinting?1.85:1)*dt;
  if(sprinting)stamina=Math.max(0,stamina-0.5*dt);
  else stamina=Math.min(100,stamina+0.22*dt);
  document.getElementById('stamina-bar').style.width=(160*stamina/100)+'px';

  let dx=0,dy=0;
  if(keys['KeyW']||keys['ArrowUp'])dy=-1;
  if(keys['KeyS']||keys['ArrowDown'])dy=1;
  if(keys['KeyA']||keys['ArrowLeft'])dx=-1;
  if(keys['KeyD']||keys['ArrowRight'])dx=1;
  if(dx&&dy){dx*=0.707;dy*=0.707;}
  if(dx||dy)player.angle=Math.atan2(dy,dx);
  player.x=Math.max(30,Math.min(WORLD_W-30,player.x+dx*spd));
  player.y=Math.max(30,Math.min(WORLD_H-30,player.y+dy*spd));
  camera.x=Math.max(0,Math.min(WORLD_W-canvas.width,player.x-canvas.width/2));
  camera.y=Math.max(0,Math.min(WORLD_H-canvas.height,player.y-canvas.height/2));

  if(harpoonCooldown>0){harpoonCooldown-=dt/60;if(harpoonCooldown<0)harpoonCooldown=0;}
  const hs=document.getElementById('harpoon-status');
  hs.textContent=harpoonCooldown>0?harpoonCooldown.toFixed(1)+'s':'READY';

  // Guide arrow timer (10 seconds)
  arrowTimer+=dt/60;
  if(arrowTimer>=10){
    arrowTimer=0;arrowVisible=true;arrowFade=1;
    // Find nearest uncollected rock
    let nearest=null,nd=Infinity;
    rocks.forEach(r=>{if(!r.collected){const d2=dist(player.x,player.y,r.x,r.y);if(d2<nd){nd=d2;nearest=r;}}});
    if(nearest){arrowAngle=Math.atan2(nearest.y-player.y,nearest.x-player.x);}
    else arrowVisible=false;
  }
  if(arrowVisible){
    arrowFade-=0.008*dt;
    if(arrowFade<=0){arrowFade=0;arrowVisible=false;}
  }

  // Harpoons
  harpoons=harpoons.filter(h=>h.alive);
  harpoons.forEach(h=>{
    h.x+=h.vx*dt;h.y+=h.vy*dt;
    if(h.x<0||h.x>WORLD_W||h.y<0||h.y>WORLD_H)h.alive=false;
    fish.forEach(f=>{if(!f.dead&&dist(h.x,h.y,f.x,f.y)<28*f.size){f.dead=true;f.deathTimer=60;h.alive=false;spawnParticles(f.x,f.y,'#f00',20);}});
  });
  fish=fish.filter(f=>!f.dead||f.deathTimer>0);
  fish.forEach(f=>{if(f.dead)f.deathTimer-=dt;});

  // Hiding
  player.hidden=false;
  hideZones.forEach(hz=>{if(Math.abs(player.x-hz.x)<hz.w/2&&Math.abs(player.y-hz.y)<hz.h/2)player.hidden=true;});

  // Fish AI
  fish.forEach(f=>{
    if(f.dead)return;
    f.wobble+=0.055*dt;f.eyePhase+=0.035*dt;f.lurePulse+=0.07*dt;
    f.tentacles.forEach(tn=>tn.phase+=tn.spd*dt);
    const d=dist(f.x,f.y,player.x,player.y);
    const detR=player.hidden?diff.detect*0.28:diff.detect;
    if(d<detR){f.alert=true;f.alertTimer=140;}
    if(f.alertTimer>0)f.alertTimer-=dt;
    if(f.alertTimer<=0)f.alert=false;
    if(f.alert){
      const a=Math.atan2(player.y-f.y,player.x-f.x);
      f.x+=Math.cos(a)*f.speed*1.6*dt;f.y+=Math.sin(a)*f.speed*1.6*dt;f.angle=a;
    } else {
      f.wanderTimer-=dt;
      if(f.wanderTimer<=0){f.wanderAngle+=(Math.random()-0.5)*1.2;f.wanderTimer=60+Math.random()*120;}
      f.x+=Math.cos(f.wanderAngle)*f.speed*0.45*dt;
      f.y+=Math.sin(f.wanderAngle)*f.speed*0.45*dt;
      f.angle=f.wanderAngle;
      f.x=Math.max(80,Math.min(WORLD_W-80,f.x));f.y=Math.max(80,Math.min(WORLD_H-80,f.y));
    }
    if(!player.hidden&&d<22*f.size)triggerJumpscare();
  });

  // Rocks
  rocks.forEach((r,i)=>{
    if(!r.collected){
      r.pulse+=0.05*dt;
      if(dist(player.x,player.y,r.x,r.y)<r.r+20){
        r.collected=true;player.rocksCollected++;
        document.getElementById('rock-count').textContent=player.rocksCollected;
        const sl=document.getElementById('slot-'+i);
        sl.style.background=r.color;sl.style.boxShadow='0 0 10px 3px '+r.color;sl.classList.add('collected');
        spawnParticles(r.x,r.y,r.color,35);
        const d2=DIFFS[selectedDiff];
        spawnFish(1+Math.floor(player.rocksCollected/3),d2.fishSpeed*(1+player.rocksCollected*0.1),d2.fishSize*(1+player.rocksCollected*0.07));
        if(player.rocksCollected===8)setTimeout(()=>{gameActive=false;document.getElementById('win-screen').style.display='flex';},500);
      }
    }
  });

  particles.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.life-=dt;p.vx*=0.94;p.vy*=0.94;});
  particles=particles.filter(p=>p.life>0);
}

function spawnParticles(x,y,color,n){
  for(let i=0;i<n;i++){const a=Math.random()*Math.PI*2,s=1+Math.random()*3;particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,color,life:30+Math.random()*30,size:2+Math.random()*4});}
}

// ============ RENDER ============
function render(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.fillStyle=mapData.bg;ctx.fillRect(0,0,canvas.width,canvas.height);
  ctx.save();ctx.translate(-camera.x,-camera.y);
  drawWorld();drawWorldProps();drawHideZones();drawRocks();drawAllFish();drawHarpoons();drawParticles();drawPlayer();
  ctx.restore();
  drawFlashlight();
  if(arrowVisible)drawArrow();
  drawVignette();
  drawMinimap();
}

function drawWorld(){
  ctx.fillStyle=mapData.water;ctx.fillRect(0,0,WORLD_W,WORLD_H);
  const t=performance.now()*0.001;
  const vx=camera.x-400,vy=camera.y-400,vw=canvas.width+800,vh=canvas.height+800;

  // Floor texture stripes — subtle depth bands
  ctx.save();ctx.globalAlpha=0.04;
  for(let i=0;i<18;i++){
    const yy=i*(WORLD_H/18);
    ctx.fillStyle=i%2===0?'#0af':'#005';
    ctx.fillRect(0,yy,WORLD_W,WORLD_H/18);
  }
  ctx.restore();

  // Ground cracks / fault lines
  ctx.save();ctx.globalAlpha=0.09;ctx.strokeStyle='#0a1828';ctx.lineWidth=3;
  for(let i=0;i<60;i++){
    const fx=(i*317.7)%WORLD_W,fy=(i*213.3)%WORLD_H;
    if(fx<vx||fx>vx+vw||fy<vy||fy>vy+vh)continue;
    ctx.beginPath();ctx.moveTo(fx,fy);
    let cx2=fx,cy2=fy;
    for(let s=0;s<6;s++){cx2+=(Math.sin(i*s*1.3)*60-30);cy2+=(Math.cos(i*s*0.9)*50-25);ctx.lineTo(cx2,cy2);}
    ctx.stroke();
  }
  ctx.restore();

  // Boulders with rough edges
  boulders.forEach(b=>{
    if(b.x<vx||b.x>vx+vw||b.y<vy||b.y>vy+vh)return;
    const g=ctx.createRadialGradient(b.x,b.y,0,b.x,b.y,b.rx);
    g.addColorStop(0,mapData.accent);g.addColorStop(0.55,mapData.accent+'99');g.addColorStop(1,'transparent');
    ctx.fillStyle=g;ctx.save();ctx.translate(b.x,b.y);ctx.rotate(b.rot);
    // Jagged boulder outline
    ctx.beginPath();
    const pts=7+Math.floor(b.shade*4);
    for(let p=0;p<pts;p++){
      const a=(p/pts)*Math.PI*2;
      const r2=b.rx*(0.7+0.35*Math.sin(p*2.7+b.shade*10));
      const ry2=b.ry*(0.7+0.3*Math.cos(p*1.9+b.shade*7));
      if(p===0)ctx.moveTo(Math.cos(a)*r2,Math.sin(a)*ry2);
      else ctx.lineTo(Math.cos(a)*r2,Math.sin(a)*ry2);
    }
    ctx.closePath();ctx.fill();ctx.restore();
  });

  // Ambient floating particles (plankton)
  ctx.save();ctx.globalAlpha=0.13;ctx.fillStyle='#0ff';
  for(let i=0;i<200;i++){
    const px=(i*173.7+t*5*(i%4+0.4))%WORLD_W;
    const py=(i*91.1+t*(i%3+1.5)*2)%WORLD_H;
    if(px<vx||px>vx+vw||py<vy||py>vy+vh)continue;
    ctx.beginPath();ctx.arc(px,py,1.2,0,Math.PI*2);ctx.fill();
  }
  ctx.restore();

  // Drifting silt clouds
  ctx.save();
  for(let i=0;i<30;i++){
    const sx=(i*437.1+t*2.5*(i%3+0.3))%WORLD_W;
    const sy=(i*319.9+t*(i%2+0.5))%WORLD_H;
    if(sx<vx||sx>vx+vw||sy<vy||sy>vy+vh)continue;
    ctx.globalAlpha=0.04+0.03*Math.sin(t+i);
    const sg=ctx.createRadialGradient(sx,sy,0,sx,sy,60+i%3*40);
    sg.addColorStop(0,'#334');sg.addColorStop(1,'transparent');
    ctx.fillStyle=sg;ctx.beginPath();ctx.ellipse(sx,sy,100+i%4*30,50+i%3*20,i*0.4,0,Math.PI*2);ctx.fill();
  }
  ctx.restore();
}

function drawWorldProps(){
  const t=performance.now()*0.001;
  const vx=camera.x-350,vy=camera.y-350,vw=canvas.width+700,vh=canvas.height+700;
  worldProps.forEach(p=>{
    if(p.x<vx||p.x>vx+vw||p.y<vy||p.y>vy+vh)return;
    const sc=p.scale;
    switch(p.type){
      case 'vent':      drawVent(p,t,sc);break;
      case 'shipwreck': drawShipwreck(p,t,sc);break;
      case 'pillar':    drawPillar(p,t,sc);break;
      case 'bones':     drawBones(p,t,sc);break;
      case 'tube':      drawTube(p,t,sc);break;
      case 'arch':      drawArch(p,t,sc);break;
      case 'debris':    drawDebris(p,t,sc);break;
      case 'chasm':     drawChasm(p,t,sc);break;
      case 'mushroom':  drawMushroom(p,t,sc);break;
    }
  });
}

function drawVent(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);
  // Vent base — dark rocky cone
  ctx.fillStyle='#0a0f18';ctx.beginPath();ctx.moveTo(-18*sc,0);ctx.lineTo(0,-45*sc);ctx.lineTo(18*sc,0);ctx.closePath();ctx.fill();
  ctx.fillStyle='#050810';ctx.beginPath();ctx.ellipse(0,0,20*sc,8*sc,0,0,Math.PI*2);ctx.fill();
  // Hot smoke puffs rising
  for(let s=0;s<5;s++){
    const sy=-55*sc-s*30*sc;const sx=Math.sin(t*0.8+p.phase+s*1.1)*10*sc;
    const r=(8+s*6)*sc;const fade=1-s*0.18;
    ctx.save();ctx.globalAlpha=0.18*fade;
    const vg=ctx.createRadialGradient(sx,sy,0,sx,sy,r);
    vg.addColorStop(0,'#ff6600');vg.addColorStop(0.4,'#884400');vg.addColorStop(1,'transparent');
    ctx.fillStyle=vg;ctx.beginPath();ctx.arc(sx,sy,r,0,Math.PI*2);ctx.fill();ctx.restore();
  }
  // Glow at opening
  ctx.save();ctx.globalAlpha=0.35+0.15*Math.sin(t*3+p.phase);
  ctx.fillStyle='#ff4400';ctx.shadowColor='#ff6600';ctx.shadowBlur=20;
  ctx.beginPath();ctx.ellipse(0,-42*sc,5*sc,5*sc,0,0,Math.PI*2);ctx.fill();ctx.restore();
  ctx.restore();
}

function drawShipwreck(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot*0.15);
  // Hull
  ctx.fillStyle='#0d1520';ctx.strokeStyle='#1a2a3a';ctx.lineWidth=3;
  ctx.beginPath();ctx.moveTo(-80*sc,0);ctx.lineTo(-70*sc,-30*sc);ctx.lineTo(60*sc,-30*sc);ctx.lineTo(80*sc,0);ctx.lineTo(80*sc,25*sc);ctx.lineTo(-80*sc,25*sc);ctx.closePath();ctx.fill();ctx.stroke();
  // Broken mast
  ctx.strokeStyle='#0f1e2d';ctx.lineWidth=5*sc;
  ctx.beginPath();ctx.moveTo(-20*sc,-30*sc);ctx.lineTo(-25*sc,-80*sc);ctx.lineTo(10*sc,-65*sc);ctx.stroke();
  ctx.beginPath();ctx.moveTo(-23*sc,-55*sc);ctx.lineTo(15*sc,-50*sc);ctx.stroke();
  // Portholes (dark circles)
  for(let i=0;i<3;i++){
    ctx.fillStyle='#050a10';ctx.strokeStyle='#2a4060';ctx.lineWidth=2;
    ctx.beginPath();ctx.arc(-40*sc+i*40*sc,-10*sc,7*sc,0,Math.PI*2);ctx.fill();ctx.stroke();
  }
  // Rust streaks
  ctx.save();ctx.globalAlpha=0.12;ctx.fillStyle='#804020';
  for(let i=0;i<5;i++){ctx.fillRect((-60+i*30)*sc,-30*sc,4*sc,35*sc);}ctx.restore();
  // Faint eerie glow inside
  ctx.save();ctx.globalAlpha=0.06+0.03*Math.sin(t*1.5+p.phase);
  const sg=ctx.createRadialGradient(0,-5*sc,0,0,-5*sc,50*sc);
  sg.addColorStop(0,'#00aaff');sg.addColorStop(1,'transparent');
  ctx.fillStyle=sg;ctx.beginPath();ctx.ellipse(0,-5*sc,60*sc,25*sc,0,0,Math.PI*2);ctx.fill();ctx.restore();
  ctx.restore();
}

function drawPillar(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);
  const h=p.h*sc*0.8,w=14*sc;
  // Stone pillar shaft
  const pg=ctx.createLinearGradient(-w,0,w,0);
  pg.addColorStop(0,'#0a1220');pg.addColorStop(0.5,'#152230');pg.addColorStop(1,'#0a1220');
  ctx.fillStyle=pg;
  ctx.beginPath();ctx.moveTo(-w,0);ctx.lineTo(-w*1.3,-h);ctx.lineTo(w*1.3,-h);ctx.lineTo(w,0);ctx.closePath();ctx.fill();
  // Barnacle lumps
  for(let b=0;b<6;b++){const bx=(-w+(b%2)*w*2)*0.8,by=-(b*h/6+h/8);
    ctx.fillStyle='#0c1828';ctx.beginPath();ctx.ellipse(bx,by,5*sc,4*sc,0,0,Math.PI*2);ctx.fill();}
  // Cap stone
  ctx.fillStyle='#0f1e30';ctx.beginPath();ctx.ellipse(0,-h,w*1.8,w*0.7,0,0,Math.PI*2);ctx.fill();
  // Faint bioluminescent stripe
  ctx.save();ctx.globalAlpha=0.08+0.05*Math.sin(t*1.2+p.phase);
  ctx.strokeStyle='#00ffcc';ctx.lineWidth=2;ctx.shadowColor='#00ffcc';ctx.shadowBlur=8;
  for(let s=0;s<3;s++){ctx.beginPath();ctx.moveTo(-w*0.5,-(s+1)*h/4);ctx.lineTo(w*0.5,-(s+1)*h/4);ctx.stroke();}
  ctx.restore();ctx.restore();
}

function drawBones(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot);
  ctx.fillStyle='#12181a';ctx.strokeStyle='#1e2c2e';ctx.lineWidth=2*sc;
  // Rib cage arc bones
  for(let r=0;r<6;r++){
    const rx=(-50+r*20)*sc,ry=10*sc;
    ctx.save();ctx.translate(rx,ry);ctx.rotate(0.1*(r-2.5));
    ctx.beginPath();ctx.arc(0,-20*sc,18*sc,Math.PI,0);ctx.stroke();
    ctx.restore();
  }
  // Spine
  ctx.beginPath();ctx.moveTo(-60*sc,10*sc);ctx.lineTo(60*sc,10*sc);ctx.stroke();
  // Skull-ish shape
  ctx.fillStyle='#111820';ctx.strokeStyle='#1e2e32';ctx.lineWidth=2;
  ctx.beginPath();ctx.arc(65*sc,-5*sc,14*sc,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.fillStyle='#060d0e';ctx.beginPath();ctx.ellipse(62*sc,-8*sc,5*sc,6*sc,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(70*sc,-8*sc,5*sc,6*sc,0,0,Math.PI*2);ctx.fill();
  // Occasional glow eye socket
  ctx.save();ctx.globalAlpha=0.2+0.15*Math.sin(t*2+p.phase);
  ctx.fillStyle='#ff2200';ctx.shadowColor='#f00';ctx.shadowBlur=12;
  ctx.beginPath();ctx.arc(62*sc,-8*sc,3*sc,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(70*sc,-8*sc,3*sc,0,Math.PI*2);ctx.fill();
  ctx.restore();ctx.restore();
}

function drawTube(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);
  const count=3+Math.floor(p.shade*4);
  for(let i=0;i<count;i++){
    const tx=(-count*12*sc/2+i*16*sc),th=40*sc+i%3*25*sc;
    const clr=p.shade>0.5?`hsl(${160+i*20},60%,12%)`:`hsl(${200+i*15},50%,10%)`;
    const glowClr=p.shade>0.5?`hsl(${160+i*20},80%,50%)`:`hsl(${200+i*15},90%,55%)`;
    // Tube body
    ctx.fillStyle=clr;ctx.strokeStyle=glowClr+'55';ctx.lineWidth=2;
    ctx.beginPath();ctx.moveTo(tx-5*sc,0);ctx.lineTo(tx-4*sc,-th);ctx.lineTo(tx+4*sc,-th);ctx.lineTo(tx+5*sc,0);ctx.closePath();ctx.fill();ctx.stroke();
    // Opening glow
    const pulse=0.4+0.3*Math.sin(t*1.5+p.phase+i);
    ctx.save();ctx.globalAlpha=pulse;ctx.fillStyle=glowClr;ctx.shadowColor=glowClr;ctx.shadowBlur=15;
    ctx.beginPath();ctx.ellipse(tx,-th,5*sc,3*sc,0,0,Math.PI*2);ctx.fill();ctx.restore();
    // Feathery top frills
    for(let f=0;f<5;f++){
      const fa=((f/5)-0.5)*Math.PI*0.8+Math.sin(t*0.8+p.phase+i+f)*0.2;
      ctx.save();ctx.globalAlpha=0.4+0.2*Math.sin(t+f*0.7);
      ctx.strokeStyle=glowClr;ctx.lineWidth=1.5;ctx.shadowColor=glowClr;ctx.shadowBlur=6;
      ctx.beginPath();ctx.moveTo(tx,-th);ctx.lineTo(tx+Math.cos(fa)*12*sc,-th+Math.sin(fa)*10*sc);ctx.stroke();
      ctx.restore();
    }
  }
  ctx.restore();
}

function drawArch(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);
  const w2=p.w*sc*0.5,h2=p.h*sc*0.5;
  ctx.fillStyle='#0a1220';ctx.strokeStyle='#182840';ctx.lineWidth=4;
  // Left pillar
  ctx.beginPath();ctx.rect(-w2,-h2,w2*0.25,h2);ctx.fill();ctx.stroke();
  // Right pillar
  ctx.beginPath();ctx.rect(w2*0.75,-h2,w2*0.25,h2);ctx.fill();ctx.stroke();
  // Arch top
  ctx.beginPath();ctx.arc(0,-h2,w2*0.88,Math.PI,0);ctx.closePath();ctx.fill();ctx.stroke();
  // Inner void
  ctx.fillStyle=mapData.water;ctx.beginPath();ctx.arc(0,-h2,w2*0.62,Math.PI,0);ctx.closePath();ctx.fill();
  // Encrusted glow ring
  ctx.save();ctx.globalAlpha=0.08+0.05*Math.sin(t+p.phase);
  ctx.strokeStyle='#00ddff';ctx.lineWidth=4*sc;ctx.shadowColor='#00ddff';ctx.shadowBlur=14;
  ctx.beginPath();ctx.arc(0,-h2,w2*0.75,Math.PI,0);ctx.stroke();ctx.restore();
  ctx.restore();
}

function drawDebris(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot);
  // Scattered metal scraps
  const pieces=[[-30,0,40,8],[-10,-20,25,6],[15,10,35,7],[30,-10,20,5],[-20,20,30,6]];
  pieces.forEach(([px2,py2,pw,ph],i)=>{
    ctx.save();ctx.rotate(p.shade*i*0.6);
    ctx.fillStyle='#0d1828';ctx.strokeStyle='#1e3045';ctx.lineWidth=1.5;
    ctx.beginPath();ctx.rect(px2*sc,py2*sc,pw*sc,ph*sc);ctx.fill();ctx.stroke();
    // Rust
    ctx.globalAlpha=0.12;ctx.fillStyle='#804020';
    ctx.fillRect(px2*sc,py2*sc,pw*sc*0.4,ph*sc);ctx.restore();
  });
  // Broken glass/porthole
  ctx.fillStyle='#050c14';ctx.strokeStyle='#204050';ctx.lineWidth=2;
  ctx.beginPath();ctx.arc(0,0,12*sc,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.strokeStyle='#1a3045';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(-12*sc,0);ctx.lineTo(12*sc,0);ctx.stroke();
  ctx.beginPath();ctx.moveTo(0,-12*sc);ctx.lineTo(0,12*sc);ctx.stroke();
  ctx.restore();
}

function drawChasm(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot*0.1);
  const cw=p.w*sc*0.5,ch2=p.h*sc*0.4;
  // Dark void crack
  const cg=ctx.createLinearGradient(0,-ch2,0,ch2);
  cg.addColorStop(0,mapData.water);cg.addColorStop(0.3,'#000005');cg.addColorStop(0.7,'#000000');cg.addColorStop(1,'#000005');
  ctx.fillStyle=cg;
  ctx.beginPath();
  ctx.moveTo(-cw*0.3,-ch2);ctx.bezierCurveTo(-cw,-ch2*0.5,-cw,ch2*0.5,-cw*0.4,ch2);
  ctx.lineTo(cw*0.4,ch2);ctx.bezierCurveTo(cw,ch2*0.5,cw,-ch2*0.5,cw*0.3,-ch2);
  ctx.closePath();ctx.fill();
  // Edge highlight
  ctx.strokeStyle='#0a1828';ctx.lineWidth=5*sc;
  ctx.beginPath();
  ctx.moveTo(-cw*0.3,-ch2);ctx.bezierCurveTo(-cw,-ch2*0.5,-cw,ch2*0.5,-cw*0.4,ch2);ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(cw*0.3,-ch2);ctx.bezierCurveTo(cw,-ch2*0.5,cw,ch2*0.5,cw*0.4,ch2);ctx.stroke();
  // Mysterious glow from depths
  ctx.save();ctx.globalAlpha=0.08+0.05*Math.sin(t*0.8+p.phase);
  const dg=ctx.createRadialGradient(0,ch2*0.3,0,0,ch2*0.3,cw*0.6);
  dg.addColorStop(0,'#0055ff');dg.addColorStop(1,'transparent');
  ctx.fillStyle=dg;ctx.beginPath();ctx.ellipse(0,ch2*0.3,cw*0.5,ch2*0.3,0,0,Math.PI*2);ctx.fill();ctx.restore();
  ctx.restore();
}

function drawMushroom(p,t,sc){
  ctx.save();ctx.translate(p.x,p.y);
  const mh=p.h*sc*0.5;
  // Stem
  const sg2=ctx.createLinearGradient(-8*sc,0,8*sc,0);
  sg2.addColorStop(0,'#0c1420');sg2.addColorStop(0.5,'#162030');sg2.addColorStop(1,'#0c1420');
  ctx.fillStyle=sg2;ctx.beginPath();ctx.moveTo(-6*sc,0);ctx.lineTo(-8*sc,-mh);ctx.lineTo(8*sc,-mh);ctx.lineTo(6*sc,0);ctx.closePath();ctx.fill();
  // Cap
  const pulse=0.6+0.4*Math.sin(t*0.9+p.phase);
  const capClr=p.shade>0.6?`hsl(${270+p.shade*30},60%,15%)`:`hsl(${170+p.shade*40},55%,13%)`;
  const glowClr=p.shade>0.6?`hsl(${270+p.shade*30},90%,55%)`:`hsl(${170+p.shade*40},100%,50%)`;
  ctx.fillStyle=capClr;ctx.strokeStyle=glowClr+'44';ctx.lineWidth=2;
  ctx.beginPath();ctx.ellipse(0,-mh,32*sc,14*sc,0,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.beginPath();ctx.ellipse(0,-mh-5*sc,28*sc,22*sc,0,Math.PI,0);ctx.fill();
  // Bioluminescent spots
  ctx.save();ctx.globalAlpha=pulse*0.6;ctx.fillStyle=glowClr;ctx.shadowColor=glowClr;ctx.shadowBlur=10;
  for(let s=0;s<5;s++){const sx=(-15+s*8)*sc;ctx.beginPath();ctx.arc(sx,-mh-6*sc,3*sc,0,Math.PI*2);ctx.fill();}
  ctx.restore();ctx.restore();
}

function drawHideZones(){
  const t=performance.now()*0.001;
  const cx=camera.x-300,cy=camera.y-300,cw=canvas.width+600,ch=canvas.height+600;
  hideZones.forEach(hz=>{
    if(hz.x<cx||hz.x>cx+cw||hz.y<cy||hz.y>cy+ch)return;
    if(hz.type==='seaweed'){
      // Background glow pool
      ctx.save();ctx.globalAlpha=0.08;
      const sg=ctx.createRadialGradient(hz.x,hz.y,0,hz.x,hz.y,hz.w*1.1);
      sg.addColorStop(0,'#0f5');sg.addColorStop(1,'transparent');ctx.fillStyle=sg;
      ctx.beginPath();ctx.ellipse(hz.x,hz.y,hz.w*1.1,hz.h*0.8,0,0,Math.PI*2);ctx.fill();ctx.restore();
      // Floor patch
      ctx.save();ctx.globalAlpha=0.15;ctx.fillStyle='#051a0a';
      ctx.beginPath();ctx.ellipse(hz.x,hz.y+hz.h*0.3,hz.w*0.9,hz.h*0.25,0,0,Math.PI*2);ctx.fill();ctx.restore();
      // Stalks — dense
      const stalks=Math.floor(hz.w/10)+5;
      for(let s=0;s<stalks;s++){
        const sx=hz.x-hz.w/2+(s/stalks)*hz.w+(Math.sin(s*3.1)*hz.w*0.05);
        const base=hz.y+hz.h*0.3;
        const sh=hz.h*(0.55+hz.density*0.5*Math.abs(Math.sin(s*1.7+hz.phase)));
        const sway=Math.sin(t*0.85+hz.phase+s*0.65)*16;
        const hue=115+s%4*12;
        ctx.strokeStyle=`hsl(${hue},52%,${11+s%3*2}%)`;ctx.lineWidth=3+s%2*2;
        ctx.beginPath();ctx.moveTo(sx,base);
        ctx.bezierCurveTo(sx+sway*0.4,base-sh*0.3,sx-sway*0.6,base-sh*0.65,sx+sway*0.5,base-sh);ctx.stroke();
        // Leaves along each stalk
        for(let l=0;l<4;l++){
          const lf=l/3;const lx=sx+Math.sin(t*0.85+hz.phase+s+l)*9;
          const ly=base-sh*lf;const ld=l%2===0?1:-1;
          ctx.fillStyle=`hsl(${hue+l*8},45%,${13+l*2}%)`;
          ctx.beginPath();ctx.ellipse(lx+ld*11,ly,13,5.5,ld*0.4,0,Math.PI*2);ctx.fill();
        }
        // Occasional bioluminescent tip
        if(s%4===0){
          ctx.save();ctx.globalAlpha=0.3+0.2*Math.sin(t*2+s);
          ctx.fillStyle=`hsl(${150+s*10},90%,55%)`;ctx.shadowColor=ctx.fillStyle;ctx.shadowBlur=10;
          ctx.beginPath();ctx.arc(sx+sway*0.5,base-sh,3.5,0,Math.PI*2);ctx.fill();ctx.restore();
        }
      }
    } else {
      // Cave
      ctx.save();
      // Outer shadow/depth
      const cg2=ctx.createRadialGradient(hz.x,hz.y,hz.w*0.15,hz.x,hz.y,hz.w*0.7);
      cg2.addColorStop(0,'#010408');cg2.addColorStop(0.6,'#050810');cg2.addColorStop(1,mapData.water);
      ctx.fillStyle=cg2;ctx.beginPath();ctx.ellipse(hz.x,hz.y,hz.w*0.65,hz.h*0.55,0,0,Math.PI*2);ctx.fill();
      // Hard cave void
      ctx.fillStyle='#010305';ctx.beginPath();ctx.ellipse(hz.x,hz.y,hz.w*0.45,hz.h*0.38,0,0,Math.PI*2);ctx.fill();
      // Rim
      ctx.strokeStyle='#182840';ctx.lineWidth=5;ctx.beginPath();ctx.ellipse(hz.x,hz.y,hz.w*0.45,hz.h*0.38,0,0,Math.PI*2);ctx.stroke();
      // Stalactites from top
      const stals=6+Math.floor(hz.w/30);
      for(let s=0;s<stals;s++){
        const sx2=hz.x-hz.w*0.38+(s/stals)*hz.w*0.76;
        const sl2=8+s%4*9;
        ctx.fillStyle='#0a1625';
        ctx.beginPath();ctx.moveTo(sx2-4,hz.y-hz.h*0.35);ctx.lineTo(sx2+4,hz.y-hz.h*0.35);ctx.lineTo(sx2,hz.y-hz.h*0.35+sl2);ctx.fill();
      }
      // Stalagmites from bottom
      for(let s=0;s<stals-2;s++){
        const sx2=hz.x-hz.w*0.32+((s+0.5)/stals)*hz.w*0.64;
        const sl2=6+s%3*7;
        ctx.fillStyle='#081220';
        ctx.beginPath();ctx.moveTo(sx2-3,hz.y+hz.h*0.35);ctx.lineTo(sx2+3,hz.y+hz.h*0.35);ctx.lineTo(sx2,hz.y+hz.h*0.35-sl2);ctx.fill();
      }
      // Interior glow
      ctx.save();ctx.globalAlpha=0.05+0.03*Math.sin(t*0.7+hz.phase);
      ctx.fillStyle='#0044ff';ctx.shadowColor='#0066ff';ctx.shadowBlur=20;
      ctx.beginPath();ctx.ellipse(hz.x,hz.y+hz.h*0.05,hz.w*0.25,hz.h*0.18,0,0,Math.PI*2);ctx.fill();ctx.restore();
      ctx.restore();
    }
  });
}

function drawRocks(){
  const cx2=camera.x-100,cy2=camera.y-100,cw=canvas.width+200,ch=canvas.height+200;
  rocks.forEach(r=>{
    if(r.collected)return;
    if(r.x<cx2||r.x>cx2+cw||r.y<cy2||r.y>cy2+ch)return;
    const p=0.5+0.5*Math.sin(r.pulse);
    const g=ctx.createRadialGradient(r.x,r.y,0,r.x,r.y,r.r*3.5);
    g.addColorStop(0,r.color+'cc');g.addColorStop(1,'transparent');
    ctx.save();ctx.globalAlpha=p*0.4;ctx.fillStyle=g;ctx.beginPath();ctx.arc(r.x,r.y,r.r*3.5,0,Math.PI*2);ctx.fill();ctx.restore();
    ctx.save();ctx.shadowColor=r.color;ctx.shadowBlur=25*p;
    ctx.save();ctx.translate(r.x,r.y);ctx.rotate(performance.now()*0.0002);
    ctx.fillStyle=r.color;ctx.beginPath();
    for(let i=0;i<8;i++){const a=(i/8)*Math.PI*2,rd=r.r*(0.75+0.35*Math.sin(i*2.1+r.pulse));if(i===0)ctx.moveTo(Math.cos(a)*rd,Math.sin(a)*rd);else ctx.lineTo(Math.cos(a)*rd,Math.sin(a)*rd);}
    ctx.closePath();ctx.fill();ctx.restore();ctx.restore();
  });
}

// ============ DIVERSE FISH ============
function drawAllFish(){
  const cx2=camera.x-300,cy2=camera.y-300,cw=canvas.width+600,ch=canvas.height+600;
  fish.forEach(f=>{
    if(f.x<cx2||f.x>cx2+cw||f.y<cy2||f.y>cy2+ch)return;
    if(f.dead){
      ctx.save();ctx.globalAlpha=f.deathTimer/60;ctx.fillStyle='#f00';ctx.shadowColor='#f00';ctx.shadowBlur=20;
      ctx.beginPath();ctx.arc(f.x,f.y,14*f.size,0,Math.PI*2);ctx.fill();ctx.restore();return;
    }
    switch(f.type){
      case 'angler':    drawAnglerFish(f);break;
      case 'jellyfish': drawJellyfishFish(f);break;
      case 'eel':       drawEelFish(f);break;
      case 'crab':      drawCrabFish(f);break;
      case 'leviathan': drawLeviathanFish(f);break;
      case 'eyeball':   drawEyeballFish(f);break;
      case 'spider':    drawSpiderFish(f);break;
      case 'lantern':   drawLanternFish(f);break;
      case 'puffer':    drawPufferFish(f);break;
      case 'ghost':     drawGhostFish(f);break;
      case 'serpent':   drawSerpentFish(f);break;
      case 'maw':       drawMawFish(f);break;
    }
  });
}

function fEyes(ctx2,x,y,s,wb,alert){
  const eg=alert?'#ff0000':'#d8d8d8';
  ctx2.fillStyle=eg;ctx2.shadowColor=alert?'#f00':'#888';ctx2.shadowBlur=alert?18:4;
  ctx2.beginPath();ctx2.ellipse(x-5*s,y+wb,5*s,7*s,0,0,Math.PI*2);ctx2.fill();
  ctx2.beginPath();ctx2.ellipse(x+5*s,y+wb,5*s,7*s,0,0,Math.PI*2);ctx2.fill();
  ctx2.fillStyle='#000';ctx2.shadowBlur=0;
  ctx2.beginPath();ctx2.ellipse(x-5*s,y+wb+Math.sin(performance.now()*0.003)*3,2.5*s,5*s,0,0,Math.PI*2);ctx2.fill();
  ctx2.beginPath();ctx2.ellipse(x+5*s,y+wb+Math.sin(performance.now()*0.003)*3,2.5*s,5*s,0,0,Math.PI*2);ctx2.fill();
}

function alertBang(f,s,oy){
  ctx.fillStyle='#f00';ctx.globalAlpha=0.8+Math.sin(performance.now()*0.015)*0.2;
  ctx.font=`bold ${13*s}px Share Tech Mono`;ctx.textAlign='center';ctx.shadowColor='#f00';ctx.shadowBlur=10;
  ctx.fillText('!!!',0,oy);ctx.globalAlpha=1;
}

function drawAnglerFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*4,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  const bg=ctx.createRadialGradient(0,wb,0,0,wb,38*s);
  bg.addColorStop(0,f.alert?'#3a0005':'#0e0818');bg.addColorStop(1,'transparent');
  ctx.fillStyle=bg;ctx.beginPath();ctx.ellipse(0,wb,38*s,17*s,0,0,Math.PI*2);ctx.fill();
  // Dorsal fin
  ctx.fillStyle=f.alert?'#250005':'#0a0515';ctx.beginPath();ctx.moveTo(-15*s,-17*s+wb);ctx.lineTo(0*s,-30*s+wb);ctx.lineTo(15*s,-17*s+wb);ctx.closePath();ctx.fill();
  // Lure
  const lx=38*s+Math.sin(t*2)*5*s,ly=-25*s+Math.cos(t*2.5)*5*s+wb;const lp=0.4+0.6*Math.sin(f.lurePulse);
  ctx.strokeStyle=f.alert?'#550000':'#1a1040';ctx.lineWidth=1.5*s;ctx.beginPath();ctx.moveTo(18*s,-17*s+wb);ctx.quadraticCurveTo(28*s,-22*s+wb,lx,ly);ctx.stroke();
  ctx.save();ctx.globalAlpha=lp;ctx.fillStyle=f.alert?'#ff2200':'#00aaff';ctx.shadowColor=f.alert?'#f22':'#0af';ctx.shadowBlur=18;
  ctx.beginPath();ctx.arc(lx,ly,5*s,0,Math.PI*2);ctx.fill();ctx.restore();
  // Tail
  ctx.fillStyle=f.alert?'#300005':'#08040f';ctx.beginPath();ctx.moveTo(-38*s,wb);ctx.lineTo(-58*s,-18*s+wb);ctx.lineTo(-58*s,18*s+wb);ctx.closePath();ctx.fill();
  // Teeth
  ctx.strokeStyle=f.alert?'#ff3300':'#2a2a2a';ctx.lineWidth=1.5*s;
  for(let t2=0;t2<6;t2++){const tx=20*s+t2*4*s,ty=f.alert?14*s:7*s;ctx.beginPath();ctx.moveTo(tx-2*s,wb);ctx.lineTo(tx,wb+ty*(t2%2===0?1:-0.6));ctx.stroke();}
  fEyes(ctx,22*s,-4*s,s,wb,f.alert);
  if(f.alert)alertBang(f,s,-40*s+wb);
  ctx.restore();
}

function drawJellyfishFish(f){
  const s=f.size,wb=Math.sin(f.wobble*0.7)*6,t=performance.now()*0.001;
  const pulse=0.82+0.18*Math.sin(f.lurePulse);
  ctx.save();ctx.translate(f.x,f.y);
  // Body bell
  ctx.save();ctx.scale(1,pulse);
  const jg=ctx.createRadialGradient(0,-5*s,0,0,-5*s,30*s);
  jg.addColorStop(0,f.alert?'rgba(180,0,40,0.6)':'rgba(0,180,120,0.35)');
  jg.addColorStop(1,f.alert?'rgba(80,0,10,0)':'rgba(0,60,40,0)');
  ctx.fillStyle=jg;ctx.beginPath();ctx.arc(0,-5*s,30*s,Math.PI,0);ctx.closePath();ctx.fill();
  ctx.strokeStyle=f.alert?'rgba(255,50,80,0.6)':'rgba(0,255,180,0.3)';ctx.lineWidth=2*s;ctx.stroke();
  ctx.restore();
  // Tentacles
  for(let tn=0;tn<8;tn++){
    const tx2=(tn/8-0.5)*50*s,bph=t*1.2+tn*0.7;
    ctx.strokeStyle=f.alert?`rgba(255,${30+tn*15},50,0.5)`:`rgba(0,255,${150+tn*10},0.35)`;
    ctx.lineWidth=2*s;ctx.beginPath();ctx.moveTo(tx2,20*s);
    let cx2=tx2+Math.sin(bph)*18,cy2=40*s;
    ctx.bezierCurveTo(cx2,cy2,tx2-Math.sin(bph)*12,60*s+wb,tx2+Math.cos(bph)*8,80*s+wb);ctx.stroke();
  }
  // Eye spots
  ctx.fillStyle=f.alert?'#ff2244':'#00ffcc';ctx.shadowColor=f.alert?'#f00':'#0fc';ctx.shadowBlur=12;
  ctx.beginPath();ctx.arc(-10*s,-8*s,5*s,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(10*s,-8*s,5*s,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#000';ctx.shadowBlur=0;
  ctx.beginPath();ctx.arc(-10*s,-8*s,2.5*s,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(10*s,-8*s,2.5*s,0,Math.PI*2);ctx.fill();
  if(f.alert){ctx.fillStyle='#f00';ctx.globalAlpha=0.9;ctx.font=`bold ${13*s}px Share Tech Mono`;ctx.textAlign='center';ctx.shadowColor='#f00';ctx.shadowBlur=10;ctx.fillText('!!!',0,-40*s);ctx.globalAlpha=1;}
  ctx.restore();
}

function drawEelFish(f){
  const s=f.size,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  const segs=10;const segL=14*s;
  ctx.strokeStyle=f.alert?'#3a0005':'#0e1520';ctx.lineWidth=10*s;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(segs*segL,0);
  for(let i=segs;i>=0;i--){const sx=-i*segL,sy=Math.sin(t*3+i*0.55)*12*s*(i/segs);if(i===segs)ctx.moveTo(sx,sy);else ctx.lineTo(sx,sy);}ctx.stroke();
  ctx.strokeStyle=f.alert?'#550008':'#151f30';ctx.lineWidth=7*s;ctx.stroke();
  // Fins
  ctx.fillStyle=f.alert?'#220005':'#0a1018';
  for(let fi=0;fi<4;fi++){const fx=-40*s-fi*20*s,fy=Math.sin(t*3+(10-fi*2)*0.55)*12*s;
    ctx.beginPath();ctx.ellipse(fx,fy,6*s,15*s,Math.PI/4,0,Math.PI*2);ctx.fill();}
  // Head
  const hx=0,hy=0;
  ctx.fillStyle=f.alert?'#2a0005':'#0a1020';ctx.beginPath();ctx.ellipse(hx+12*s,hy,16*s,11*s,0,0,Math.PI*2);ctx.fill();
  fEyes(ctx,18*s,0,s*0.9,0,f.alert);
  // Fangs
  ctx.strokeStyle=f.alert?'#ff2200':'#444';ctx.lineWidth=2*s;
  ctx.beginPath();ctx.moveTo(24*s,-4*s);ctx.lineTo(28*s,-8*s);ctx.stroke();
  ctx.beginPath();ctx.moveTo(24*s,4*s);ctx.lineTo(28*s,8*s);ctx.stroke();
  if(f.alert)alertBang(f,s,-28*s);
  ctx.restore();
}

function drawCrabFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*3,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // Legs
  const lc=f.alert?'#440005':'#151015';
  for(let l=0;l<4;l++){
    const lx=-15*s+l*10*s,ly=8*s+wb;const wiggle=Math.sin(t*3+l*0.8)*8;
    ctx.strokeStyle=lc;ctx.lineWidth=3*s;
    ctx.beginPath();ctx.moveTo(lx,ly);ctx.lineTo(lx+wiggle,-5*s+wb);ctx.lineTo(lx+wiggle+Math.sign(wiggle)*8,-18*s+wb);ctx.stroke();
    ctx.beginPath();ctx.moveTo(lx,ly);ctx.lineTo(lx-wiggle,18*s+wb);ctx.lineTo(lx-wiggle*0.8+3,32*s+wb);ctx.stroke();
    ctx.fillStyle=f.alert?'#330005':'#0d0810';ctx.beginPath();ctx.arc(lx+wiggle+Math.sign(wiggle)*8,-18*s+wb,3*s,0,Math.PI*2);ctx.fill();
    ctx.beginPath();ctx.arc(lx-wiggle*0.8+3,32*s+wb,3*s,0,Math.PI*2);ctx.fill();
  }
  // Body
  const bg=ctx.createRadialGradient(0,wb,0,0,wb,30*s);
  bg.addColorStop(0,f.alert?'#330008':'#100510');bg.addColorStop(1,'transparent');
  ctx.fillStyle=bg;ctx.strokeStyle=f.alert?'#440010':'#1a0820';ctx.lineWidth=2*s;
  ctx.beginPath();ctx.ellipse(0,wb,28*s,18*s,0,0,Math.PI*2);ctx.fill();ctx.stroke();
  // Claws
  const cl=f.alert?'#550008':'#150a18';
  [[-32*s,-6*s+wb],[32*s,-6*s+wb]].forEach(([cx3,cy3],i)=>{
    const cw2=i===0?-1:1;ctx.fillStyle=cl;
    ctx.beginPath();ctx.ellipse(cx3,cy3,14*s,9*s,cw2*0.3,0,Math.PI*2);ctx.fill();
    ctx.strokeStyle=f.alert?'#771018':'#251030';ctx.lineWidth=1.5*s;ctx.stroke();
    ctx.beginPath();ctx.moveTo(cx3,cy3-9*s);ctx.lineTo(cx3+cw2*8*s,cy3-15*s);ctx.stroke();
    ctx.beginPath();ctx.moveTo(cx3,cy3-9*s);ctx.lineTo(cx3-cw2*4*s,cy3-16*s);ctx.stroke();
  });
  fEyes(ctx,0,-12*s,s*0.85,wb,f.alert);
  if(f.alert)alertBang(f,s,-38*s+wb);
  ctx.restore();
}

function drawLeviathanFish(f){
  const s=f.size*1.4,wb=Math.sin(f.wobble)*5,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // Massive body
  const lg=ctx.createRadialGradient(0,wb,0,0,wb,55*s);
  lg.addColorStop(0,f.alert?'#350008':'#080d18');lg.addColorStop(0.6,f.alert?'#180003':'#050810');lg.addColorStop(1,'transparent');
  ctx.fillStyle=lg;ctx.beginPath();ctx.ellipse(0,wb,55*s,22*s,0,0,Math.PI*2);ctx.fill();
  // Spines
  ctx.strokeStyle=f.alert?'#550008':'#0a1228';ctx.lineWidth=2*s;
  for(let sp=0;sp<8;sp++){const sx=-35*s+sp*10*s,sh=12+sp%3*6;ctx.beginPath();ctx.moveTo(sx,-22*s+wb);ctx.lineTo(sx+2,-22*s-sh*s+wb);ctx.stroke();}
  // Tail
  ctx.fillStyle=f.alert?'#280005':'#060912';ctx.beginPath();ctx.moveTo(-55*s,wb);ctx.lineTo(-82*s,-25*s+wb);ctx.lineTo(-72*s,wb);ctx.lineTo(-82*s,25*s+wb);ctx.closePath();ctx.fill();
  // Gills
  ctx.strokeStyle=f.alert?'#440008':'#0d1a28';ctx.lineWidth=3*s;
  for(let g=0;g<4;g++){ctx.beginPath();ctx.arc(10*s-g*8*s,wb,15*s,0.3,1.2);ctx.stroke();}
  // Giant mouth
  const mo=f.alert?18*s:6*s;
  ctx.fillStyle=f.alert?'#200005':'#03060c';ctx.beginPath();ctx.ellipse(52*s,wb,15*s,mo,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle=f.alert?'#ff1100':'#444';ctx.lineWidth=2*s;
  for(let t2=0;t2<5;t2++){ctx.beginPath();ctx.moveTo(48*s+t2*4*s,wb-mo);ctx.lineTo(48*s+t2*4*s+2,wb-mo-(12+t2*3)*s*(t2%2===0?1:-0.5));ctx.stroke();}
  // Eyes
  ctx.fillStyle=f.alert?'#ff0000':'#c0c0c0';ctx.shadowColor=f.alert?'#f00':'#888';ctx.shadowBlur=f.alert?25:5;
  ctx.beginPath();ctx.ellipse(32*s,-8*s+wb,12*s,16*s,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#000';ctx.shadowBlur=0;ctx.beginPath();ctx.ellipse(32*s,-8*s+wb,5*s,12*s,0,0,Math.PI*2);ctx.fill();
  if(f.alert)alertBang(f,s,-45*s+wb);
  ctx.restore();
}

function drawEyeballFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*5,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // Tentacles all around
  f.tentacles.forEach((tn,i)=>{
    const a=(i/f.tentacles.length)*Math.PI*2;const ox=Math.cos(a)*18*s,oy=Math.sin(a)*18*s+wb;
    ctx.strokeStyle=f.alert?'#440005':'#150318';ctx.lineWidth=3*s;ctx.beginPath();ctx.moveTo(ox,oy);
    const curl=Math.sin(tn.phase)*25;
    ctx.bezierCurveTo(ox+Math.cos(a+0.7)*tn.len*0.5+curl,oy+Math.sin(a+0.7)*tn.len*0.5,ox+Math.cos(a)*tn.len*0.8,oy+Math.sin(a)*tn.len*0.8,ox+Math.cos(a)*tn.len+curl*0.4,oy+Math.sin(a)*tn.len);ctx.stroke();
  });
  // Main eye body
  const eg=ctx.createRadialGradient(0,wb,0,0,wb,28*s);
  eg.addColorStop(0,'#fff');eg.addColorStop(0.3,f.alert?'#ffcccc':'#ddddff');eg.addColorStop(0.85,f.alert?'#ff8888':'#aaaacc');eg.addColorStop(1,'#222');
  ctx.fillStyle=eg;ctx.shadowColor=f.alert?'#ff0000':'#aaaaff';ctx.shadowBlur=20;
  ctx.beginPath();ctx.arc(0,wb,28*s,0,Math.PI*2);ctx.fill();
  // Iris
  ctx.fillStyle=f.alert?'#ff0000':'#0044ff';ctx.shadowBlur=10;ctx.beginPath();ctx.arc(0,wb,16*s,0,Math.PI*2);ctx.fill();
  // Pupil tracks player
  const pa=Math.atan2(player.y-f.y,player.x-f.x)-f.angle;
  const pd=8*s,px2=Math.cos(pa)*pd,py2=Math.sin(pa)*pd;
  ctx.fillStyle='#000';ctx.shadowBlur=0;ctx.beginPath();ctx.arc(px2,py2+wb,9*s,0,Math.PI*2);ctx.fill();
  // Blood vessels
  ctx.strokeStyle=f.alert?'rgba(255,0,0,0.5)':'rgba(200,80,80,0.2)';ctx.lineWidth=1;
  for(let v=0;v<6;v++){const va=v*1.04;ctx.beginPath();ctx.moveTo(Math.cos(va)*16*s,wb+Math.sin(va)*16*s);ctx.lineTo(Math.cos(va)*27*s,wb+Math.sin(va)*27*s);ctx.stroke();}
  if(f.alert)alertBang(f,s,-40*s+wb);
  ctx.restore();
}

function drawSpiderFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*3,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // 8 legs
  for(let l=0;l<8;l++){
    const la=(l/8)*Math.PI*2,lph=Math.sin(t*4+l*0.8)*0.5;
    const lx=Math.cos(la)*15*s,ly=Math.sin(la)*12*s+wb;
    ctx.strokeStyle=f.alert?'#330005':'#0f0510';ctx.lineWidth=2.5*s;
    ctx.beginPath();ctx.moveTo(lx,ly);
    const midx=lx+Math.cos(la+lph)*20*s,midy=ly+Math.sin(la+lph)*20*s;
    ctx.lineTo(midx,midy);ctx.lineTo(lx+Math.cos(la)*38*s,ly+Math.sin(la)*35*s);ctx.stroke();
    ctx.fillStyle=f.alert?'#220005':'#080308';ctx.beginPath();ctx.arc(lx+Math.cos(la)*38*s,ly+Math.sin(la)*35*s,3*s,0,Math.PI*2);ctx.fill();
  }
  // Web strands
  ctx.strokeStyle=f.alert?'rgba(100,0,10,0.25)':'rgba(180,180,200,0.12)';ctx.lineWidth=1;
  for(let w=0;w<4;w++){ctx.beginPath();ctx.arc(0,wb,(12+w*8)*s,0,Math.PI*2);ctx.stroke();}
  // Body
  const sg=ctx.createRadialGradient(0,wb,0,0,wb,22*s);
  sg.addColorStop(0,f.alert?'#280005':'#0c0210');sg.addColorStop(1,'transparent');
  ctx.fillStyle=sg;ctx.beginPath();ctx.arc(0,wb,22*s,0,Math.PI*2);ctx.fill();
  // 8 eyes
  const eyePositions=[[-8,-12],[-8,-6],[-8,0],[-8,6],[4,-12],[4,-6],[4,0],[4,6]];
  eyePositions.forEach(([ex,ey])=>{
    ctx.fillStyle=f.alert?'#ff0000':'#ff4400';ctx.shadowColor=ctx.fillStyle;ctx.shadowBlur=8;
    ctx.beginPath();ctx.arc(ex*s,ey*s+wb,2.5*s,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;
  });
  // Fang
  ctx.strokeStyle=f.alert?'#ff2200':'#443';ctx.lineWidth=2.5*s;
  ctx.beginPath();ctx.moveTo(18*s,-5*s+wb);ctx.lineTo(25*s,-10*s+wb);ctx.stroke();
  ctx.beginPath();ctx.moveTo(18*s,5*s+wb);ctx.lineTo(25*s,10*s+wb);ctx.stroke();
  ctx.fillStyle=f.alert?'#880010':'#111';
  ctx.beginPath();ctx.arc(24*s,-10*s+wb,3*s,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(24*s,10*s+wb,3*s,0,Math.PI*2);ctx.fill();
  if(f.alert)alertBang(f,s,-35*s+wb);
  ctx.restore();
}

function drawLanternFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*3,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  const lp=0.5+0.5*Math.sin(f.lurePulse);
  // Bioluminescent spots along body
  for(let sp=0;sp<7;sp++){
    const spx=-18*s+sp*8*s,spy=6*s+wb;
    ctx.save();ctx.globalAlpha=lp*(0.4+sp*0.08);
    ctx.fillStyle=f.alert?'#ff0000':'#00ffcc';ctx.shadowColor=f.alert?'#f00':'#0fc';ctx.shadowBlur=12;
    ctx.beginPath();ctx.arc(spx,spy,3*s,0,Math.PI*2);ctx.fill();ctx.restore();
  }
  const bg=ctx.createRadialGradient(0,wb,0,0,wb,32*s);
  bg.addColorStop(0,f.alert?'#2a0005':'#091028');bg.addColorStop(1,'transparent');
  ctx.fillStyle=bg;ctx.beginPath();ctx.ellipse(0,wb,32*s,14*s,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle=f.alert?'#180005':'#050a18';ctx.beginPath();ctx.moveTo(-12*s,-14*s+wb);ctx.lineTo(5*s,-26*s+wb);ctx.lineTo(22*s,-14*s+wb);ctx.closePath();ctx.fill();
  ctx.fillStyle=f.alert?'#1a0005':'#060f18';ctx.beginPath();ctx.moveTo(-30*s,wb);ctx.lineTo(-50*s,-17*s+wb);ctx.lineTo(-50*s,17*s+wb);ctx.closePath();ctx.fill();
  // Giant eye
  ctx.fillStyle='#000';ctx.beginPath();ctx.arc(22*s,wb,13*s,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle=f.alert?'#440000':'#1a2030';ctx.lineWidth=1.5*s;
  for(let ti=0;ti<8;ti++){const a=(ti/8)*Math.PI;ctx.beginPath();ctx.moveTo(22*s+Math.cos(a)*11*s,wb+Math.sin(a)*11*s);ctx.lineTo(22*s+Math.cos(a)*18*s,wb+Math.sin(a)*18*s);ctx.stroke();}
  fEyes(ctx,22*s,-3*s,s*0.9,wb,f.alert);
  if(f.alert)alertBang(f,s,-32*s+wb);
  ctx.restore();
}

function drawPufferFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*3;
  const inf=f.alert?1.4:1.0;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // Spines
  const spines=16;
  for(let sp=0;sp<spines;sp++){
    const a=(sp/spines)*Math.PI*2,sr=22*s*inf,sl=f.alert?18*s:10*s;
    ctx.strokeStyle=f.alert?'#660008':'#1a1030';ctx.lineWidth=2*s;
    ctx.beginPath();ctx.moveTo(Math.cos(a)*sr,Math.sin(a)*sr+wb);
    ctx.lineTo(Math.cos(a)*(sr+sl),Math.sin(a)*(sr+sl)+wb);ctx.stroke();
    ctx.fillStyle=f.alert?'#440008':'#110a20';ctx.beginPath();ctx.arc(Math.cos(a)*(sr+sl),Math.sin(a)*(sr+sl)+wb,2*s,0,Math.PI*2);ctx.fill();
  }
  // Round body
  const pg=ctx.createRadialGradient(0,wb,0,0,wb,22*s*inf);
  pg.addColorStop(0,f.alert?'#3a0008':'#100820');pg.addColorStop(0.7,f.alert?'#1a0005':'#08051a');pg.addColorStop(1,'transparent');
  ctx.fillStyle=pg;ctx.shadowColor=f.alert?'#f00':'#5500aa';ctx.shadowBlur=f.alert?20:8;
  ctx.beginPath();ctx.arc(0,wb,22*s*inf,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;
  // Polka dots
  for(let d=0;d<8;d++){const da=(d/8)*Math.PI*2,dr=12*s*inf;ctx.fillStyle=f.alert?'rgba(255,50,50,0.3)':'rgba(150,80,255,0.2)';ctx.beginPath();ctx.arc(Math.cos(da)*dr,Math.sin(da)*dr+wb,3*s,0,Math.PI*2);ctx.fill();}
  fEyes(ctx,15*s,-5*s,s,wb,f.alert);
  // Tiny fin
  ctx.fillStyle=f.alert?'#300008':'#0a0620';ctx.beginPath();ctx.moveTo(-22*s*inf,wb);ctx.lineTo(-34*s*inf,-12*s+wb);ctx.lineTo(-34*s*inf,12*s+wb);ctx.closePath();ctx.fill();
  if(f.alert)alertBang(f,s,-40*s*inf+wb);
  ctx.restore();
}

function drawGhostFish(f){
  const s=f.size,wb=Math.sin(f.wobble)*7,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  ctx.globalAlpha=f.alert?0.75:0.45;
  // Trailing wisps
  for(let w=0;w<5;w++){
    const wx=-20*s-w*18*s,wa=Math.sin(t*2+w)*10*s;
    const wg=ctx.createRadialGradient(wx,wb,0,wx,wb,15*s*(1-w*0.15));
    wg.addColorStop(0,f.alert?'rgba(180,20,40,0.5)':'rgba(200,220,255,0.3)');wg.addColorStop(1,'transparent');
    ctx.fillStyle=wg;ctx.beginPath();ctx.arc(wx,wb+wa,15*s*(1-w*0.15),0,Math.PI*2);ctx.fill();
  }
  const gg=ctx.createRadialGradient(0,wb,0,0,wb,30*s);
  gg.addColorStop(0,f.alert?'rgba(220,40,60,0.8)':'rgba(230,240,255,0.7)');gg.addColorStop(0.6,f.alert?'rgba(120,10,20,0.4)':'rgba(180,200,255,0.3)');gg.addColorStop(1,'transparent');
  ctx.fillStyle=gg;ctx.beginPath();ctx.arc(0,wb,30*s,0,Math.PI*2);ctx.fill();
  // Ghost eye holes
  ctx.globalAlpha*=2;
  ctx.fillStyle=f.alert?'rgba(255,0,0,0.9)':'rgba(0,0,0,0.8)';
  ctx.beginPath();ctx.ellipse(-9*s,-4*s+wb,6*s,8*s,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(9*s,-4*s+wb,6*s,8*s,0,0,Math.PI*2);ctx.fill();
  // Mouth O
  ctx.beginPath();ctx.ellipse(0,8*s+wb,7*s,9*s,0,0,Math.PI*2);ctx.fill();
  ctx.restore();
  if(f.alert){ctx.save();ctx.globalAlpha=0.9;alertBang(f,s,-45*s+wb);ctx.restore();}
}

function drawSerpentFish(f){
  const s=f.size,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  const segs=14,sl=12*s;
  // Body segments
  for(let i=segs;i>=0;i--){
    const sx=-i*sl,sy=Math.sin(t*2.5+i*0.45)*18*s*(i/segs);
    const sr=(i===0?14:8-(i*0.3))*s;
    const sg=ctx.createRadialGradient(sx,sy,0,sx,sy,sr);
    sg.addColorStop(0,f.alert?'#2a0008':'#080518');sg.addColorStop(1,'transparent');
    ctx.fillStyle=sg;ctx.beginPath();ctx.arc(sx,sy,sr,0,Math.PI*2);ctx.fill();
    // Dorsal fin on each segment
    if(i%2===0&&i>1){ctx.fillStyle=f.alert?'#180005':'#050310';ctx.beginPath();ctx.moveTo(sx-3,sy-sr);ctx.lineTo(sx,sy-sr-8*s);ctx.lineTo(sx+3,sy-sr);ctx.closePath();ctx.fill();}
  }
  // Head
  ctx.fillStyle=f.alert?'#1f0005':'#080318';ctx.shadowColor=f.alert?'#f00':'#4400aa';ctx.shadowBlur=10;
  ctx.beginPath();ctx.ellipse(14*s,0,16*s,11*s,0,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;
  // Forked tongue
  ctx.strokeStyle=f.alert?'#ff3300':'#ff2266';ctx.lineWidth=1.5*s;
  ctx.beginPath();ctx.moveTo(28*s,0);ctx.lineTo(34*s,-5*s);ctx.stroke();
  ctx.beginPath();ctx.moveTo(28*s,0);ctx.lineTo(34*s,5*s);ctx.stroke();
  fEyes(ctx,18*s,-4*s,s*0.8,0,f.alert);
  if(f.alert)alertBang(f,s,-28*s);
  ctx.restore();
}

function drawMawFish(f){
  const s=f.size*1.2,wb=Math.sin(f.wobble)*5,t=performance.now()*0.001;
  ctx.save();ctx.translate(f.x,f.y);ctx.rotate(f.angle);
  // This fish is basically all mouth
  const mo=f.alert?28*s:16*s;
  // Dark body
  const mg=ctx.createRadialGradient(0,wb,0,0,wb,40*s);
  mg.addColorStop(0,f.alert?'#250005':'#080410');mg.addColorStop(1,'transparent');
  ctx.fillStyle=mg;ctx.beginPath();ctx.ellipse(0,wb,40*s,20*s,0,0,Math.PI*2);ctx.fill();
  // MASSIVE jaw
  ctx.fillStyle=f.alert?'#180003':'#040210';ctx.beginPath();ctx.ellipse(25*s,wb,25*s,mo*1.1,0,0,Math.PI*2);ctx.fill();
  // Upper jaw
  ctx.fillStyle=f.alert?'#1a0004':'#050212';ctx.beginPath();ctx.moveTo(5*s,wb-20*s);ctx.lineTo(55*s,wb-20*s);ctx.lineTo(55*s,wb);ctx.quadraticCurveTo(35*s,wb-5*s,5*s,wb);ctx.closePath();ctx.fill();
  // Lower jaw hangs open
  ctx.beginPath();ctx.moveTo(5*s,wb+20*s);ctx.lineTo(55*s,wb+20*s);ctx.lineTo(55*s,wb);ctx.quadraticCurveTo(35*s,wb+5*s,5*s,wb);ctx.closePath();ctx.fill();
  // Rows of teeth
  ctx.fillStyle=f.alert?'#ffdddd':'#eee';ctx.shadowColor=f.alert?'#f00':'#fff';ctx.shadowBlur=4;
  for(let t2=0;t2<8;t2++){const tx=8*s+t2*6*s;
    ctx.beginPath();ctx.moveTo(tx,wb-20*s);ctx.lineTo(tx-3,wb-8*s);ctx.lineTo(tx+3,wb-8*s);ctx.closePath();ctx.fill();
    ctx.beginPath();ctx.moveTo(tx,wb+20*s);ctx.lineTo(tx-3,wb+8*s);ctx.lineTo(tx+3,wb+8*s);ctx.closePath();ctx.fill();}
  // Glowing gullet
  ctx.save();ctx.globalAlpha=0.5;ctx.fillStyle=f.alert?'#ff0000':'#6600aa';ctx.shadowColor=f.alert?'#f00':'#a00';ctx.shadowBlur=25;
  ctx.beginPath();ctx.ellipse(30*s,wb,16*s,mo*0.7,0,0,Math.PI*2);ctx.fill();ctx.restore();
  ctx.shadowBlur=0;
  // Tiny vestigial eyes way back
  ctx.fillStyle=f.alert?'#ff2200':'#ffaa00';ctx.shadowColor=ctx.fillStyle;ctx.shadowBlur=8;
  ctx.beginPath();ctx.arc(-20*s,-8*s+wb,4*s,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(-20*s,8*s+wb,4*s,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;
  // Fin
  ctx.fillStyle=f.alert?'#150003':'#030210';ctx.beginPath();ctx.moveTo(-40*s,wb);ctx.lineTo(-62*s,-22*s+wb);ctx.lineTo(-62*s,22*s+wb);ctx.closePath();ctx.fill();
  if(f.alert)alertBang(f,s,-48*s+wb);
  ctx.restore();
}

function drawHarpoons(){
  harpoons.forEach(h=>{
    ctx.save();ctx.strokeStyle='#ffaa00';ctx.lineWidth=3;ctx.shadowColor='#f80';ctx.shadowBlur=12;
    const a=Math.atan2(h.vy,h.vx);ctx.translate(h.x,h.y);ctx.rotate(a);
    ctx.beginPath();ctx.moveTo(-18,0);ctx.lineTo(18,0);ctx.stroke();
    ctx.fillStyle='#ffe000';ctx.shadowBlur=0;ctx.beginPath();ctx.moveTo(18,0);ctx.lineTo(10,-5);ctx.lineTo(10,5);ctx.closePath();ctx.fill();
    ctx.restore();
  });
}

function drawPlayer(){
  const t=performance.now()*0.001;
  ctx.save();ctx.translate(player.x,player.y);ctx.rotate(player.angle);
  const pg=ctx.createLinearGradient(-player.w,-player.h/2,player.w,player.h/2);
  pg.addColorStop(0,'#1a3a5c');pg.addColorStop(0.5,'#2d6a9f');pg.addColorStop(1,'#0a2a4c');
  ctx.fillStyle=pg;ctx.strokeStyle='#5aaadd';ctx.lineWidth=2;
  ctx.beginPath();ctx.ellipse(0,0,player.w,player.h/2,0,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.fillStyle='#1a4575';ctx.strokeStyle='#4090cc';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.roundRect(-5,-player.h/2-14,13,14,2);ctx.fill();ctx.stroke();
  ctx.strokeStyle='#3080aa';ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(8,-player.h/2-14);ctx.lineTo(8,-player.h/2-22);ctx.lineTo(14,-player.h/2-22);ctx.stroke();
  ctx.save();ctx.translate(-player.w,0);ctx.rotate(t*6);
  for(let b=0;b<3;b++){ctx.rotate(Math.PI*2/3);ctx.fillStyle='#3070aa';ctx.beginPath();ctx.ellipse(0,7,3,9,0,0,Math.PI*2);ctx.fill();}
  ctx.restore();
  ctx.fillStyle='#001825';ctx.strokeStyle='#50aadd';ctx.lineWidth=2;
  ctx.beginPath();ctx.arc(10,0,5,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.fillStyle='rgba(80,160,200,0.3)';ctx.beginPath();ctx.arc(10,0,5,0,Math.PI*2);ctx.fill();
  if(player.hidden){ctx.save();ctx.globalAlpha=0.5;ctx.strokeStyle='#00ff88';ctx.lineWidth=2;ctx.setLineDash([5,4]);ctx.beginPath();ctx.ellipse(0,0,player.w+10,player.h/2+10,0,0,Math.PI*2);ctx.stroke();ctx.setLineDash([]);ctx.restore();}
  ctx.restore();
}

function drawParticles(){
  particles.forEach(p=>{
    ctx.save();ctx.globalAlpha=p.life/60;ctx.fillStyle=p.color;ctx.shadowColor=p.color;ctx.shadowBlur=8;
    ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,Math.PI*2);ctx.fill();ctx.restore();
  });
}

function drawFlashlight(){
  const wx=player.x-camera.x,wy=player.y-camera.y;
  const ov=ctx.createRadialGradient(wx,wy,FLASHLIGHT_R*0.35,wx,wy,FLASHLIGHT_R*1.9);
  ov.addColorStop(0,'rgba(0,0,0,0)');ov.addColorStop(0.22,'rgba(0,0,0,0.05)');
  ov.addColorStop(0.58,'rgba(0,0,0,0.88)');ov.addColorStop(1,'rgba(0,0,0,0.98)');
  ctx.fillStyle=ov;ctx.fillRect(0,0,canvas.width,canvas.height);
  ctx.save();ctx.globalAlpha=0.04;ctx.fillStyle='#4488ff';ctx.beginPath();ctx.arc(wx,wy,FLASHLIGHT_R,0,Math.PI*2);ctx.fill();ctx.restore();
}

function drawArrow(){
  const fade=Math.min(1,arrowFade);
  const pulse=0.72+0.28*Math.sin(performance.now()*0.006);
  // Arrow sits on edge of flashlight radius, pointing outward
  const cx2=canvas.width/2,cy2=canvas.height/2;
  const edgeDist=FLASHLIGHT_R*0.88;
  const ax=cx2+Math.cos(arrowAngle)*edgeDist;
  const ay=cy2+Math.sin(arrowAngle)*edgeDist;
  ctx.save();ctx.globalAlpha=fade*pulse;ctx.translate(ax,ay);ctx.rotate(arrowAngle);
  // Outer glow ring
  ctx.strokeStyle='#00ff88';ctx.lineWidth=2;ctx.shadowColor='#00ff88';ctx.shadowBlur=25;
  ctx.beginPath();ctx.arc(0,0,26,0,Math.PI*2);ctx.globalAlpha=fade*pulse*0.25;ctx.stroke();
  ctx.globalAlpha=fade*pulse;
  // Arrow body
  ctx.fillStyle='#00ff88';ctx.shadowColor='#00ff88';ctx.shadowBlur=20;
  ctx.beginPath();ctx.moveTo(28,0);ctx.lineTo(10,-11);ctx.lineTo(10,-4);ctx.lineTo(-20,-4);ctx.lineTo(-20,4);ctx.lineTo(10,4);ctx.lineTo(10,11);ctx.closePath();ctx.fill();
  // Arrow outline
  ctx.strokeStyle='#88ffcc';ctx.lineWidth=1.5;ctx.shadowBlur=5;
  ctx.beginPath();ctx.moveTo(28,0);ctx.lineTo(10,-11);ctx.lineTo(10,-4);ctx.lineTo(-20,-4);ctx.lineTo(-20,4);ctx.lineTo(10,4);ctx.lineTo(10,11);ctx.closePath();ctx.stroke();
  ctx.restore();
  // Label
  const lx=cx2+Math.cos(arrowAngle)*(edgeDist+50);
  const ly=cy2+Math.sin(arrowAngle)*(edgeDist+50);
  ctx.save();ctx.globalAlpha=fade*pulse;ctx.fillStyle='#00ff88';ctx.font='11px Share Tech Mono';
  ctx.textAlign='center';ctx.shadowColor='#00ff88';ctx.shadowBlur=12;ctx.fillText('◆ ROCK NEARBY',lx,ly);ctx.restore();
}

function drawVignette(){
  const v=ctx.createRadialGradient(canvas.width/2,canvas.height/2,canvas.height*0.28,canvas.width/2,canvas.height/2,canvas.height);
  v.addColorStop(0,'transparent');v.addColorStop(1,'rgba(0,0,0,0.65)');
  ctx.fillStyle=v;ctx.fillRect(0,0,canvas.width,canvas.height);
}

function drawMinimap(){
  const mw=120,mh=90,sx=mw/WORLD_W,sy=mh/WORLD_H;
  mmCtx.clearRect(0,0,mw,mh);
  mmCtx.fillStyle='rgba(0,8,16,0.85)';mmCtx.fillRect(0,0,mw,mh);
  // Rocks
  rocks.forEach(r=>{if(!r.collected){mmCtx.fillStyle=r.color;mmCtx.shadowColor=r.color;mmCtx.shadowBlur=4;mmCtx.beginPath();mmCtx.arc(r.x*sx,r.y*sy,2.5,0,Math.PI*2);mmCtx.fill();}});
  mmCtx.shadowBlur=0;
  // Fish as dim red dots
  mmCtx.fillStyle='rgba(255,30,30,0.4)';
  fish.forEach(f=>{if(!f.dead){mmCtx.beginPath();mmCtx.arc(f.x*sx,f.y*sy,1.5,0,Math.PI*2);mmCtx.fill();}});
  // Player
  mmCtx.fillStyle='#0ff';mmCtx.shadowColor='#0ff';mmCtx.shadowBlur=8;
  mmCtx.beginPath();mmCtx.arc(player.x*sx,player.y*sy,3,0,Math.PI*2);mmCtx.fill();mmCtx.shadowBlur=0;
  // Viewport rect
  mmCtx.strokeStyle='rgba(0,255,255,0.3)';mmCtx.lineWidth=1;
  mmCtx.strokeRect(camera.x*sx,camera.y*sy,canvas.width*sx,canvas.height*sy);
}

let scareAnimFrame;
function triggerJumpscare(){
  if(!gameActive)return;gameActive=false;cancelAnimationFrame(animFrame);
  const js=document.getElementById('jumpscare');js.style.display='flex';
  const sc=document.getElementById('scareCanvas');sc.width=window.innerWidth;sc.height=window.innerHeight;
  const sctx=sc.getContext('2d');let frame=0;
  const loop=()=>{
    frame++;sctx.fillStyle=frame%4<2?'#000':'#080000';sctx.fillRect(0,0,sc.width,sc.height);
    const cx=sc.width/2+(Math.random()-0.5)*30,cy=sc.height/2+(Math.random()-0.5)*28;
    const scl=1+Math.sin(frame*0.25)*0.13;
    sctx.save();sctx.translate(cx,cy);sctx.scale(scl,scl);
    const fg=sctx.createRadialGradient(0,0,0,0,0,220);fg.addColorStop(0,'#1f0000');fg.addColorStop(0.7,'#0d0000');fg.addColorStop(1,'transparent');
    sctx.fillStyle=fg;sctx.beginPath();sctx.ellipse(0,0,220,180,0,0,Math.PI*2);sctx.fill();
    const eyes=[[-78,-38],[78,-38],[-30,-52],[30,-52],[0,-18],[-50,-22],[50,-22],[-12,-64],[12,-64]];
    eyes.slice(0,4+Math.floor(frame/18)).forEach(([ex,ey])=>{
      sctx.fillStyle=frame%3===0?'#ff0000':'#cc0000';sctx.shadowColor='#f00';sctx.shadowBlur=30;
      sctx.beginPath();sctx.ellipse(ex,ey,34,46,0,0,Math.PI*2);sctx.fill();
      sctx.fillStyle='#000';sctx.beginPath();sctx.ellipse(ex,ey+Math.sin(frame*0.4)*9,13,34,0,0,Math.PI*2);sctx.fill();
    });sctx.shadowBlur=0;
    sctx.strokeStyle='rgba(255,0,0,0.95)';sctx.lineWidth=5;sctx.beginPath();
    for(let mi=0;mi<12;mi++){const mx=-88+mi*16,my=72+(mi%2===0?-28:28)+Math.sin(mi+frame*0.08)*15;mi===0?sctx.moveTo(mx,my):sctx.lineTo(mx,my);}sctx.stroke();
    for(let sl=0;sl<8;sl++){const sy2=Math.random()*sc.height*2-sc.height*0.5;sctx.fillStyle=`rgba(255,0,0,${Math.random()*0.1})`;sctx.fillRect(-220,sy2,440,1+Math.random()*5);}
    sctx.restore();
    sctx.fillStyle=`rgba(180,0,0,${Math.min(1,frame/40)*0.4})`;
    for(let d=0;d<12;d++){const dx=(d/12)*sc.width,dl=20+d%5*30+frame*1.6;sctx.beginPath();sctx.moveTo(dx,0);sctx.lineTo(dx-5,dl);sctx.lineTo(dx+5,dl);sctx.closePath();sctx.fill();}
    if(frame<155)scareAnimFrame=requestAnimationFrame(loop);else{js.style.display='none';startGame();}
  };
  scareAnimFrame=requestAnimationFrame(loop);
}
</script>
</body>
</html>
