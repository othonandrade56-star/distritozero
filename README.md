# distritozero.github.io
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Distrito Zero — Mundo Aberto 3D</title>
<style>
:root{--gold:#f2c35b;--panel:rgba(9,15,22,.82);--line:rgba(255,255,255,.15)}
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#111820;color:#fff;font-family:system-ui,Arial}
#game{position:fixed;inset:0}canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none}
.panel{background:var(--panel);border:1px solid var(--line);backdrop-filter:blur(8px);border-radius:12px;padding:10px 13px}
#brand{position:absolute;top:14px;left:14px;min-width:190px}
#brand strong{font-size:18px;letter-spacing:2px;color:var(--gold)}#brand small{display:block;color:#bdc9d4;font-size:11px;letter-spacing:1px}
#stats{position:absolute;top:14px;right:14px;display:grid;gap:7px;min-width:150px}
.stat{display:flex;justify-content:space-between;gap:20px;font-size:13px}.stat b{color:var(--gold)}
#mission{position:absolute;left:14px;bottom:18px;max-width:300px}
#mission b{color:var(--gold)}#mission p{margin:4px 0 0;font-size:12px;color:#d3dbe2;line-height:1.35}
#help{position:absolute;right:14px;bottom:18px;max-width:280px;font-size:11px;color:#d0d9e1;text-align:right}
#toast{position:absolute;top:100px;left:50%;transform:translateX(-50%);padding:9px 15px;background:rgba(0,0,0,.75);border-radius:9px;font-size:13px;opacity:0;transition:opacity .2s}
#crosshair{position:absolute;left:50%;top:50%;width:7px;height:7px;border:1px solid #fff;border-radius:50%;transform:translate(-50%,-50%);opacity:.65}
#menu{position:absolute;inset:0;background:rgba(4,8,13,.88);display:flex;align-items:center;justify-content:center;pointer-events:auto}
#menu .card{width:min(520px,92vw);padding:26px;border:1px solid #495765;border-radius:18px;background:linear-gradient(145deg,#1d2a35,#0e151d);box-shadow:0 20px 70px #0008}
h1{margin:0;color:var(--gold);letter-spacing:3px;font-size:clamp(27px,6vw,44px)}#menu p{color:#c4ced8;line-height:1.5}
button{border:0;border-radius:10px;padding:12px 18px;background:var(--gold);color:#171b20;font-weight:800;font-size:15px;cursor:pointer}
#menu button{width:100%;margin-top:8px}
#touch{position:fixed;inset:auto 12px 90px 12px;display:none;justify-content:space-between;pointer-events:none}
.pad,.actions{display:grid;gap:7px;pointer-events:auto}.pad{grid-template-columns:repeat(3,48px);grid-template-rows:repeat(2,46px)}.actions{grid-template-columns:repeat(2,58px);align-content:end}
#touch button{background:#101820bb;color:#fff;border:1px solid #ffffff55;padding:0;min-height:44px;touch-action:none}
#touch button:active{background:#b68d3e}
@media(max-width:760px){#touch{display:flex}#help{display:none}#brand{top:8px;left:8px}#stats{top:8px;right:8px}.panel{padding:8px 10px}#mission{left:8px;bottom:8px;max-width:220px}}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div id="brand" class="panel"><strong>DISTRITO ZERO</strong><small>MUNDO ABERTO 3D • PROTÓTIPO 1.0</small></div>
 <div id="stats" class="panel">
  <div class="stat"><span>Dinheiro</span><b id="cash">$ 250</b></div>
  <div class="stat"><span>Vida</span><b id="hp">100%</b></div>
  <div class="stat"><span>Procurado</span><b id="stars">☆☆☆☆☆</b></div>
  <div class="stat"><span>Veículo</span><b id="vehicle">A pé</b></div>
 </div>
 <div id="mission" class="panel"><b id="missionTitle">MISSÃO • Primeiro corre</b><p id="missionText">Encontre o marcador dourado e pegue o pacote. Depois leve-o ao ponto azul.</p></div>
 <div id="help" class="panel">WASD / Setas: mover e dirigir<br>Mouse: olhar • E: entrar/sair do carro<br>Shift: correr • Espaço: freio de mão<br>R: reiniciar missão</div>
 <div id="toast"></div><div id="crosshair"></div>
</div>
<div id="touch">
 <div class="pad">
  <button data-k="w" style="grid-column:2">▲</button><button data-k="a">◀</button><button data-k="s">▼</button><button data-k="d">▶</button>
 </div>
 <div class="actions"><button data-k="e">ENTRAR</button><button data-k="shift">CORRER</button></div>
</div>
<div id="menu"><div class="card"><h1>DISTRITO ZERO</h1><p>Uma cidade 3D original para explorar. Dirija, descubra os bairros, cumpra entregas e despiste a patrulha. O mundo é seu.</p><p><b>Controles:</b> WASD para andar, mouse para câmera, E para entrar em veículos. No celular, use os controles na tela.</p><button id="start">INICIAR JOGO</button></div></div>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
(()=>{
const root=document.getElementById('game');let scene,camera,renderer,clock;
let player,car,activeCar=false,keys={},yaw=0,pitch=.22,mouseDown=false;
let cash=250,hp=100,wanted=0,missionStage=0,packageObj,goalObj,cops=[],traffic=[],toastTimer=0,gameStarted=false;
const WORLD=260,roadW=17,colliders=[],pickups=[];
const el=id=>document.getElementById(id);
function toast(s){el('toast').textContent=s;el('toast').style.opacity=1;toastTimer=2.5}
function mat(color,rough=.85){return new THREE.MeshStandardMaterial({color,roughness:rough})}
function box(w,h,d,m,x,y,z){const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);scene.add(o);return o}
function cylinder(r,h,m,x,y,z){const o=new THREE.Mesh(new THREE.CylinderGeometry(r,r,h,12),m);o.position.set(x,y,z);scene.add(o);return o}
function makeCar(color,x,z,police=false){
 const g=new THREE.Group();const body=new THREE.Mesh(new THREE.BoxGeometry(4.3,1.15,2.15),mat(color,.45));body.position.y=.85;g.add(body);
 const cabin=new THREE.Mesh(new THREE.BoxGeometry(2.25,.9,1.8),mat(police?0x9db8c9:0x243b4b,.3));cabin.position.set(-.15,1.78,0);g.add(cabin);
 for(const xw of [-1.35,1.35])for(const zw of [-1,1]){const w=new THREE.Mesh(new THREE.CylinderGeometry(.48,.48,.25,14),mat(0x15191d));w.rotation.x=Math.PI/2;w.position.set(xw,.5,zw);g.add(w)}
 if(police){const sir=cylinder(.22,.18,mat(0x347ee5),0,2.28,0);sir.rotation.z=Math.PI/2;g.add(sir);const red=box(.15,.15,.55,mat(0xf04444),0,2.27,.3);g.add(red)}
 g.position.set(x,0,z);scene.add(g);return g;
}
function makePerson(x,z,color=0x4d9bd8){
 const g=new THREE.Group();g.add(cylinder(.42,1.35,mat(color),0,.92,0));const head=new THREE.Mesh(new THREE.SphereGeometry(.32,12,10),mat(0xd7ad88));head.position.y=1.85;g.add(head);
 const legmat=mat(0x242a31);for(const s of [-.22,.22]){const leg=box(.22,.7,.25,legmat,s,.35,0);g.add(leg)}
 g.position.set(x,0,z);scene.add(g);return g;
}
function buildCity(){
 scene.background=new THREE.Color(0x91b8c9);scene.fog=new THREE.Fog(0x91b8c9,95,240);
 const hemi=new THREE.HemisphereLight(0xd7edff,0x4b594a,2.0);scene.add(hemi);
 const sun=new THREE.DirectionalLight(0xffedc9,2.1);sun.position.set(-60,100,40);scene.add(sun);
 const ground=box(WORLD,.2,WORLD,mat(0x536c52),0,-.16,0);
 // city blocks, cross streets and sidewalks
 for(let x=-120;x<=120;x+=40){box(roadW,.12,WORLD,mat(0x303941),x,.0,0);box(roadW+3,.15,WORLD,mat(0x9b9b8b),x,.02,0)}
 for(let z=-120;z<=120;z+=40){box(WORLD,.12,roadW,mat(0x303941),0,.0,z);box(WORLD,.15,roadW+3,mat(0x9b9b8b),0,.02,z)}
 const colors=[0xb9a58b,0x8b9c9e,0xb7b8a5,0x9c897e,0x7d929b,0xc1b18f];
 for(let x=-100;x<=100;x+=40)for(let z=-100;z<=100;z+=40){
  if(Math.abs(x)<20&&Math.abs(z)<20)continue;
  const w=17+Math.random()*9,d=17+Math.random()*9,h=9+Math.random()*31;
  const b=box(w,h,d,mat(colors[Math.floor(Math.random()*colors.length)]),x+(Math.random()-.5)*4,h/2,z+(Math.random()-.5)*4);
  colliders.push({x:b.position.x,z:b.position.z,w:w+1,d:d+1});
  for(let yy=4;yy<h-2;yy+=4)for(let xx=-w/2+3;xx<w/2-1;xx+=5){const win=box(1.6,1.4,.08,mat(0x344d5b,.3),b.position.x+xx,yy,b.position.z+d/2+.05)}
  // roof trim
  box(w+.5,.5,d+.5,mat(0x6b6c66),b.position.x,h+.2,b.position.z);
 }
 // trees, lamps and city details
 for(let i=0;i<45;i++){let x=(Math.random()-.5)*220,z=(Math.random()-.5)*220;if(Math.abs(x%40)<11||Math.abs(z%40)<11)continue;cylinder(.35,2.5,mat(0x70513a),x,1.2,z);const crown=new THREE.Mesh(new THREE.SphereGeometry(2.2,8,7),mat(0x3d7049));crown.position.set(x,3.4,z);scene.add(crown)}
}
function init(){
 scene=new THREE.Scene();camera=new THREE.PerspectiveCamera(68,innerWidth/innerHeight,.1,500);
 renderer=new THREE.WebGLRenderer({antialias:true});renderer.setSize(innerWidth,innerHeight);renderer.setPixelRatio(Math.min(devicePixelRatio,1.8));renderer.shadowMap.enabled=true;root.appendChild(renderer.domElement);
 clock=new THREE.Clock();buildCity();
 player=makePerson(4,7);car=makeCar(0xb84e3d,12,7);
 // ambient traffic
 for(let i=0;i<10;i++){const t=makeCar([0x4b8ca8,0xd4b45d,0x777d87,0x4d7659][i%4],-105+Math.random()*210,-100+Math.random()*200);traffic.push({obj:t,dir:i%2?1:-1,speed:5+Math.random()*4,axis:i%2?'x':'z'})}
 spawnMission();animate();
}
function spawnMission(){
 if(packageObj)scene.remove(packageObj);if(goalObj)scene.remove(goalObj);
 packageObj=new THREE.Group();const gem=new THREE.Mesh(new THREE.OctahedronGeometry(1.1),mat(0xffc943,.3));gem.position.y=1.6;packageObj.add(gem);const ring=new THREE.Mesh(new THREE.TorusGeometry(1.6,.13,8,24),mat(0xffd75c));ring.rotation.x=Math.PI/2;ring.position.y=.12;packageObj.add(ring);packageObj.position.set(-65,0,-65);scene.add(packageObj);
 goalObj=new THREE.Group();const ring2=new THREE.Mesh(new THREE.TorusGeometry(3,.25,8,28),mat(0x38c9ff));ring2.rotation.x=Math.PI/2;ring2.position.y=.2;goalObj.add(ring2);const beam=new THREE.Mesh(new THREE.CylinderGeometry(.15,.15,8,8),new THREE.MeshBasicMaterial({color:0x38c9ff,transparent:true,opacity:.3}));beam.position.y=4;goalObj.add(beam);goalObj.position.set(75,0,75);scene.add(goalObj);
 missionStage=0;el('missionTitle').textContent='MISSÃO • Entrega expressa';el('missionText').textContent='Pegue o pacote no marcador dourado e entregue no ponto azul.'}
function toggleCar(){if(!gameStarted)return;if(activeCar){player.position.copy(car.position);player.position.x+=4;activeCar=false;el('vehicle').textContent='A pé';toast('Você saiu do veículo.')}else if(player.position.distanceTo(car.position)<7){activeCar=true;el('vehicle').textContent='Esportivo';toast('Veículo liberado. Pé na estrada!')}else toast('Chegue perto do carro para entrar.')}
window.addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key.toLowerCase()==='e')toggleCar();if(e.key.toLowerCase()==='r')spawnMission()});
window.addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
document.querySelectorAll('[data-k]').forEach(b=>{const k=b.dataset.k;b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});['pointerup','pointerleave','pointercancel'].forEach(v=>b.addEventListener(v,()=>keys[k]=false))});
rendererMouse();
function rendererMouse(){let elc=()=>renderer.domElement;document.addEventListener('mousedown',()=>mouseDown=true);document.addEventListener('mouseup',()=>mouseDown=false);document.addEventListener('mousemove',e=>{if(mouseDown&&gameStarted){yaw-=e.movementX*.004;pitch=Math.max(-.1,Math.min(.75,pitch+e.movementY*.003))}});renderer.domElement.addEventListener('touchstart',e=>{if(e.touches[0].clientX>innerWidth*.35)window._tx=e.touches[0].clientX},{passive:true});renderer.domElement.addEventListener('touchmove',e=>{if(window._tx&&e.touches[0].clientX>innerWidth*.35){yaw-=(e.touches[0].clientX-window._tx)*.008;window._tx=e.touches[0].clientX}},{passive:true})}
el('start').onclick=()=>{el('menu').style.display='none';gameStarted=true;toast('Bem-vindo a Distrito Zero!')};
function update(dt){
 if(!gameStarted)return;
 const forward=new THREE.Vector3(Math.sin(yaw),0,Math.cos(yaw)),right=new THREE.Vector3(forward.z,0,-forward.x);
 const actor=activeCar?car:player;
 if(activeCar){
  let accel=(keys.w||keys.arrowup?1:0)-(keys.s||keys.arrowdown?1:0);car.userData.speed=(car.userData.speed||0)+accel*24*dt;car.userData.speed*=Math.pow(keys[' ']?.86:.985,dt*60);car.userData.speed=THREE.MathUtils.clamp(car.userData.speed,-11,24);
  if(keys.a||keys.arrowleft)car.rotation.y+=dt*(car.userData.speed>=0?1:-1)*1.8;if(keys.d||keys.arrowright)car.rotation.y-=dt*(car.userData.speed>=0?1:-1)*1.8;
  const dir=new THREE.Vector3(Math.sin(car.rotation.y),0,Math.cos(car.rotation.y));car.position.addScaledVector(dir,car.userData.speed*dt);
  car.position.x=THREE.MathUtils.clamp(car.position.x,-WORLD/2+5,WORLD/2-5);car.position.z=THREE.MathUtils.clamp(car.position.z,-WORLD/2+5,WORLD/2-5);
 }else{
  let move=new THREE.Vector3();if(keys.w||keys.arrowup)move.add(forward);if(keys.s||keys.arrowdown)move.sub(forward);if(keys.d||keys.arrowright)move.add(right);if(keys.a||keys.arrowleft)move.sub(right);
  if(move.lengthSq()>0){move.normalize().multiplyScalar((keys.shift?12:7)*dt);player.position.add(move);player.rotation.y=Math.atan2(move.x,move.z)}
  player.position.x=THREE.MathUtils.clamp(player.position.x,-WORLD/2+4,WORLD/2-4);player.position.z=THREE.MathUtils.clamp(player.position.z,-WORLD/2+4,WORLD/2-4);
 }
 // package / delivery
 if(missionStage===0&&actor.position.distanceTo(packageObj.position)<5){missionStage=1;scene.remove(packageObj);cash+=100;wanted=Math.min(5,wanted+1);toast('Pacote recolhido! +$100. Agora entregue!');el('missionText').textContent='Pacote coletado. Vá até o círculo azul no outro lado da cidade.'}
 if(missionStage===1&&actor.position.distanceTo(goalObj.position)<7){missionStage=2;cash+=500;wanted=Math.max(0,wanted-1);toast('Entrega concluída! +$500');el('missionTitle').textContent='MISSÃO CONCLUÍDA';el('missionText').textContent='Boa! Aperte R para iniciar outra entrega.'}
 // cops spawn and pursue after wanted level
 if(wanted>0&&cops.length<wanted&&Math.random()<dt*.12){const p=makeCar(0xe9edf0,actor.position.x+35+Math.random()*20,actor.position.z-35,true);cops.push(p)}
 cops.forEach(p=>{const dx=actor.position.x-p.position.x,dz=actor.position.z-p.position.z,len=Math.hypot(dx,dz)||1;p.position.x+=dx/len*(7+wanted)*dt;p.position.z+=dz/len*(7+wanted)*dt;p.rotation.y=Math.atan2(dx,dz);if(len<5&&Math.random()<dt*.3){hp=Math.max(0,hp-5);el('hp').textContent=hp+'%';if(hp===0){toast('Você foi levado para o hospital. Vida restaurada.');hp=100;cash=Math.max(0,cash-100);el('hp').textContent='100%';cashUI()}}});
 // moving civilian traffic
 traffic.forEach(t=>{const v=t.userData.v|| (t.userData.v=5+Math.random()*3);if(t.position.x<-125)t.position.x=125;if(t.position.x>125)t.position.x=-125;if(t.position.z<-125)t.position.z=125;if(t.position.z>125)t.position.z=-125;if(t.position.x!==undefined)t.position.x+=t.userData.axis==='x'?v*dt:0;t.position.z+=t.userData.axis==='z'?v*dt:0});
 // camera chase
 const target=actor.position.clone().add(new THREE.Vector3(0,2.2,0));const dist=activeCar?13:9;
 const offset=new THREE.Vector3(-Math.sin(yaw)*dist,dist*.55+pitch*7,-Math.cos(yaw)*dist);
 camera.position.lerp(target.clone().add(offset),1-Math.pow(.001,dt));camera.lookAt(target);
 if(packageObj)packageObj.rotation.y+=dt*1.1;if(goalObj)goalObj.rotation.y-=dt*.5;
 el('cash').textContent='$ '+cash;el('stars').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);
 if(toastTimer>0){toastTimer-=dt;if(toastTimer<=0)el('toast').style.opacity=0}
}
function cashUI(){el('cash').textContent='$ '+cash}
function animate(){requestAnimationFrame(animate);let dt=Math.min(clock.getDelta(),.04);update(dt);renderer.render(scene,camera)}
window.addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
init();
})();
</script>
</body></html>
