[INDEX.HTML.HTML](https://github.com/user-attachments/files/36810741/INDEX.HTML.HTML)
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<title>Ciclope vs Sentinelle - Apocalisse</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0;user-select:none}
  body{background:#020308;color:#e2e8f0;font-family:sans-serif;overflow:hidden;height:100vh}
  canvas{display:block;width:100%;height:100%}
  #ui{position:absolute;bottom:20px;left:50%;transform:translateX(-50%);background:rgba(10,15,28,.88);border:1px solid rgba(255,50,50,.45);border-radius:14px;padding:14px 22px;display:flex;flex-wrap:wrap;gap:18px;align-items:center;justify-content:center;z-index:10;max-width:95vw}
  .grp{display:flex;flex-direction:column;gap:5px;min-width:135px}
  label{font-size:.72rem;text-transform:uppercase;color:#94a3b8;display:flex;justify-content:space-between}
  label span{color:#fff;font-weight:bold}
  input[type=range]{accent-color:#ef4444;cursor:pointer}
  button{background:#b91c1c;color:#fff;border:1px solid #f87171;padding:10px 16px;border-radius:8px;font-weight:bold;text-transform:uppercase;cursor:pointer}
  button.off{background:#1d4ed8;border-color:#60a5fa}
  #hud{position:absolute;top:15px;left:18px;right:18px;display:flex;justify-content:space-between;pointer-events:none;z-index:10}
  .badge{font-size:.85rem;font-weight:bold;color:#f8fafc;background:rgba(15,23,42,.75);border:1px solid rgba(255,255,255,.15);padding:8px 14px;border-radius:8px}
  #alert{position:absolute;top:65px;left:50%;transform:translateX(-50%);color:#fca5a5;font-weight:900;letter-spacing:.1em;text-transform:uppercase;font-size:1rem;text-shadow:0 0 15px #ef4444;display:none;pointer-events:none}
</style>
</head>
<body>
<div id="hud">
  <div class="badge">Trascina per mirare • Distruggi le Sentinelle con il raggio</div>
  <div class="badge">SENTINELLE DISTRUTTE: <span id="sc">0</span></div>
</div>
<div id="alert">COLLASSO PLANETARIO IN CORSO - EVACUAZIONE</div>
<canvas id="c"></canvas>
<div id="ui">
  <div class="grp"><label>Potenza Raggio <span id="vp">0%</span></label><input type="range" id="pwr" min="0" max="100" value="0"></div>
  <div class="grp"><label>Rotazione Testa (X) <span id="vy">0°</span></label><input type="range" id="yaw" min="-45" max="45" value="0"></div>
  <div class="grp"><label>Inclinazione Testa (Y) <span id="vpi">10°</span></label><input type="range" id="pit" min="-35" max="35" value="10"></div>
  <button id="vis">Togli Visore</button>
</div>
<script>
const c=document.getElementById('c'),x=c.getContext('2d'),pwr=document.getElementById('pwr'),yaw=document.getElementById('yaw'),pit=document.getElementById('pit'),vis=document.getElementById('vis'),vp=document.getElementById('vp'),vy=document.getElementById('vy'),vpi=document.getElementById('vpi'),scEl=document.getElementById('sc'),alEl=document.getElementById('alert');
const st={p:0,y:0,pi:10,v:true,sp:45,l:0,t:0,score:0,apoc:0,shipT:0};
let w=0,h=0;
function rsz(){w=c.width=innerWidth;h=c.height=innerHeight}
onresize=rsz;rsz();

const stars=Array.from({length:160},()=>({x:Math.random(),y:Math.random()*.7,sz:Math.random()*2+.5}));
const rain=Array.from({length:360},()=>({x:Math.random()*2000,y:Math.random()*1200,l:14+Math.random()*20,s:15+Math.random()*12}));
const spk=[],debris=[];
const slots=[{xr:.14,sc:.82,ln:.08},{xr:.33,sc:.96,ln:.04},{xr:.67,sc:.96,ln:-.04},{xr:.86,sc:.82,ln:-.08}];
let bots=slots.map((s,i)=>({...s,id:i,hp:100,dead:false,respawn:0,hit:0}));

function boom(bx,by,big){
  const n=big?90:20;
  for(let i=0;i<n;i++){
    const a=Math.random()*6.28,sp=(big?4:2)+Math.random()*(big?16:8);
    spk.push({x:bx,y:by,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp-(big?4:1),lf:1,dc:.015+Math.random()*.025,sz:(big?3:1.5)+Math.random()*4,cl:Math.random()>.35?'#ff4500':'#fde047'});
  }
  if(big){
    for(let i=0;i<26;i++){
      const a=Math.random()*6.28,sp=3+Math.random()*11;
      debris.push({x:bx,y:by,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp-5,rot:Math.random()*6,vr:(Math.random()-.5)*.2,sz:6+Math.random()*14,lf:1,lava:false});
    }
  }
}

pwr.oninput=e=>{st.p=+e.target.value;vp.textContent=st.p+'%'};
yaw.oninput=e=>{st.y=+e.target.value;vy.textContent=st.y+'°'};
pit.oninput=e=>{st.pi=+e.target.value;vpi.textContent=st.pi+'°'};
vis.onclick=()=>{
  st.v=!st.v;
  if(!st.v){
    st.sp=st.p>0?st.p:45;st.p=100;pwr.value=100;vp.textContent='100% (APOCALISSE)';
    vis.textContent='Metti Visore';vis.classList.add('off');alEl.style.display='block';
    if(st.apoc<.1)boom(w*.5,h*.75,true);
  }else{
    st.p=st.sp;pwr.value=st.p;vp.textContent=st.p+'%';
    vis.textContent='Togli Visore';vis.classList.remove('off');alEl.style.display='none';
  }
};

let drg=false;
c.onpointerdown=e=>{drg=true;aim(e)};
onpointermove=e=>{if(drg)aim(e)};
onpointerup=()=>drg=false;
function aim(e){
  st.y=Math.max(-45,Math.min(45,Math.round(((e.clientX/w)*2-1)*45)));
  st.pi=Math.max(-35,Math.min(35,Math.round(-((e.clientY/h)*2-1)*35)));
  yaw.value=st.y;pit.value=st.pi;vy.textContent=st.y+'°';vpi.textContent=st.pi+'°';
}function bg(){
  if(!st.v){st.apoc=Math.min(1,st.apoc+.008);st.shipT+=.004}
  else{st.apoc=Math.max(0,st.apoc-.015);if(st.apoc===0)st.shipT=0}

  const g=x.createLinearGradient(0,0,0,h);
  g.addColorStop(0,'#020308');
  g.addColorStop(.55,st.apoc>.2?'rgba('+(11+st.apoc*80)+',10,20,1)':'#0b1120');
  g.addColorStop(1,st.apoc>.2?'rgba('+(20+st.apoc*160)+','+(20+st.apoc*30)+',15,1)':'#111827');
  x.fillStyle=g;x.fillRect(0,0,w,h);

  if(st.apoc>.1){
    x.fillStyle='rgba(255,255,255,'+(st.apoc*.85)+')';
    stars.forEach(s=>{x.fillRect(s.x*w,s.y*h,s.sz,s.sz)});
  }

  if(st.apoc>.02){
    const px=w*.5,py=h*.44,pr=Math.min(w,h)*(.24+st.apoc*.05);
    x.save();
    const pg=x.createRadialGradient(px,py,pr*.4,px,py,pr*1.55);
    pg.addColorStop(0,'rgba(255,220,100,'+(st.apoc*.9)+')');
    pg.addColorStop(.5,'rgba(255,60,10,'+(st.apoc*.75)+')');
    pg.addColorStop(1,'rgba(180,0,0,0)');
    x.fillStyle=pg;x.beginPath();x.arc(px,py,pr*1.55,0,6.28);x.fill();

    x.beginPath();x.arc(px,py,pr,0,6.28);x.clip();
    x.fillStyle='#0c2d57';x.fillRect(px-pr,py-pr,pr*2,pr*2);
    x.fillStyle='#14532d';
    x.beginPath();x.arc(px-pr*.3,py-pr*.1,pr*.45,0,6.28);x.arc(px+pr*.35,py+pr*.2,pr*.35,0,6.28);x.fill();

    x.strokeStyle='#fde047';x.lineWidth=3+st.apoc*8;
    x.shadowColor='#ff4500';x.shadowBlur=20;
    for(let i=0;i<7;i++){
      const a=i*.9+st.apoc*.3;
      x.beginPath();x.moveTo(px,py);
      x.lineTo(px+Math.cos(a)*pr*.5,py+Math.sin(a)*pr*.5+Math.sin(i)*15);
      x.lineTo(px+Math.cos(a+.2)*pr*1.1,py+Math.sin(a+.2)*pr*1.1);
      x.stroke();
    }
    x.restore();

    if(Math.random()<st.apoc*.6){
      const a=Math.random()*6.28;
      debris.push({x:px+Math.cos(a)*pr*.8,y:py+Math.sin(a)*pr*.8,vx:Math.cos(a)*(2+Math.random()*6),vy:Math.sin(a)*(2+Math.random()*6),rot:0,vr:.1,sz:5+Math.random()*10,lf:1,lava:true});
    }

    if(st.apoc>.25){
      const t=Math.min(1.2,st.shipT);
      const sx=px+pr*.3+t*w*.45,sy=py-pr*.2-t*h*.38,sc=Math.max(.35,1.1-t*.65);
      x.save();x.translate(sx,sy);x.rotate(-.58);x.scale(sc,sc);
      const fl=x.createLinearGradient(-70,0,-12,0);
      fl.addColorStop(0,'rgba(56,189,248,0)');fl.addColorStop(.6,'rgba(56,189,248,.85)');fl.addColorStop(1,'#ffffff');
      x.fillStyle=fl;x.beginPath();x.moveTo(-12,-7);x.lineTo(-75-Math.random()*25,0);x.lineTo(-12,7);x.closePath();x.fill();
      x.fillStyle='#e2e8f0';x.strokeStyle='#0f172a';x.lineWidth=2;
      x.beginPath();x.moveTo(28,0);x.lineTo(-14,-13);x.lineTo(-8,0);x.lineTo(-14,13);x.closePath();x.fill();x.stroke();
      x.fillStyle='#38bdf8';x.beginPath();x.ellipse(6,0,8,4,0,0,6.28);x.fill();
      x.restore();
    }
  }

  if(Math.random()<.008)st.l=.5+Math.random()*.4;
  if(st.l>0){x.fillStyle='rgba(180,210,255,'+(st.l*.35)+')';x.fillRect(0,0,w,h);st.l*=.85;if(st.l<.01)st.l=0}

  const gy=h*.68;x.fillStyle='#070a12';x.fillRect(0,gy,w,h-gy);
  if(st.apoc>.1){
    x.strokeStyle='rgba(255,90,20,'+st.apoc+')';x.lineWidth=3+st.apoc*5;
    x.beginPath();
    x.moveTo(w*.1,h);x.lineTo(w*.28,gy+30);x.lineTo(w*.45,gy+10);
    x.moveTo(w*.9,h);x.lineTo(w*.72,gy+35);x.lineTo(w*.55,gy+12);
    x.stroke();
  }
  if(st.p>0){
    const p=st.p/100,rg=x.createRadialGradient(w*.5,h*.78,10,w*.5,h*.78,w*.6);
    rg.addColorStop(0,'rgba(255,25,45,'+(.45*p)+')');rg.addColorStop(1,'rgba(255,0,0,0)');
    x.fillStyle=rg;x.fillRect(0,gy,w,h-gy);
  }
}

function sentinels(ox,oy,tx,ty){
  const gy=h*.69,red=st.p/100;
  bots.forEach(b=>{
    if(b.dead){b.respawn--;if(b.respawn<=0){b.dead=false;b.hp=100;b.hit=0}return}
    const sx=w*b.xr,sy=gy-(1-b.sc)*45,s=(Math.min(w,h)/760)*b.sc;
    const bx=sx,by=sy-200*s;

    b.hit=Math.max(0,b.hit-.08);
    if(st.p>10){
      const dx=tx-ox,dy=ty-oy,len=Math.hypot(dx,dy)||1;
      const proj=((bx-ox)*dx+(by-oy)*dy)/len;
      const perp=Math.abs((bx-ox)*dy-(by-oy)*dx)/len;
      const hitRadius=(st.v?55:130)*(st.p/100)+45*s;
      if(proj>0&&perp<hitRadius){
        b.hp-=(st.v?1.4:4.5)*(st.p/100);b.hit=1;
        if(Math.random()<.4)boom(bx+(Math.random()-.5)*40,by+(Math.random()-.5)*60,false);
        if(b.hp<=0){b.dead=true;b.respawn=220;st.score++;scEl.textContent=st.score;boom(bx,by,true);return}
      }
    }

    x.save();x.translate(sx+(b.hit?(Math.random()-.5)*10:0),sy);x.scale(s,s);x.rotate(b.ln);
    x.fillStyle=b.hit>.2?'#450a0a':'#0d111e';
    x.strokeStyle=b.hit>.2?'#fca5a5':(red>.1?'rgba(239,68,68,'+(.25+red*.5)+')':'rgba(100,116,139,.25)');
    x.lineWidth=2;
    x.fillRect(-52,-130,32,130);x.strokeRect(-52,-130,32,130);
    x.fillRect(20,-130,32,130);x.strokeRect(20,-130,32,130);
    x.beginPath();x.moveTo(-48,-130);x.lineTo(-78,-255);x.lineTo(-35,-280);x.lineTo(35,-280);x.lineTo(78,-255);x.lineTo(48,-130);x.closePath();x.fill();x.stroke();
    const d=b.xr<.5?1:-1;
    x.save();x.translate(d*75,-235);x.rotate(d*-.25);x.fillRect(-18,0,36,115);x.strokeRect(-18,0,36,115);
    const pg=x.createRadialGradient(0,115,2,0,115,26);pg.addColorStop(0,'#ffedd5');pg.addColorStop(.4,'#f97316');pg.addColorStop(1,'rgba(234,88,12,0)');
    x.fillStyle=pg;x.beginPath();x.arc(0,115,26,0,6.28);x.fill();x.restore();
    x.save();x.translate(-d*78,-235);x.rotate(-d*.12);x.fillRect(-16,0,32,125);x.strokeRect(-16,0,32,125);x.restore();
    x.fillStyle='#111625';x.beginPath();x.moveTo(-24,-280);x.lineTo(-28,-328);x.lineTo(0,-340);x.lineTo(28,-328);x.lineTo(24,-280);x.closePath();x.fill();x.stroke();
    const sh=(.5-b.xr)*14;x.shadowColor='#fbbf24';x.shadowBlur=15;x.fillStyle='#fef08a';
    x.beginPath();x.ellipse(-10+sh,-312,6,3,.15,0,6.28);x.ellipse(10+sh,-312,6,3,-.15,0,6.28);x.fill();
    x.shadowColor='#ef4444';x.shadowBlur=18;x.fillStyle='#fca5a5';x.beginPath();x.arc(0,-215,11,0,6.28);x.fill();x.shadowBlur=0;
    if(b.hp<100){
      x.fillStyle='rgba(0,0,0,.7)';x.fillRect(-40,-365,80,8);
      x.fillStyle=b.hp>40?'#facc15':'#ef4444';x.fillRect(-39,-364,78*(b.hp/100),6);
    }
    x.restore();
  });
}function cyclops(){
  const cx=w*.5,cy=h*.84,sc=Math.min(w,h)/680;
  x.save();x.translate(cx,cy);x.scale(sc,sc);
  x.fillStyle='rgba(0,0,0,.75)';x.beginPath();x.ellipse(0,22,135,28,0,0,6.28);x.fill();
  const bl='#1d4ed8',dbl='#1e3a8a',yl='#facc15',sk='#d99b78';
  x.fillStyle='#eab308';x.strokeStyle='#0f172a';x.lineWidth=2.5;
  x.beginPath();x.ellipse(-82,14,26,15,-.2,0,6.28);x.fill();x.stroke();
  x.beginPath();x.ellipse(82,14,26,15,.2,0,6.28);x.fill();x.stroke();
  x.fillStyle=bl;
  x.beginPath();x.moveTo(-48,-75);x.lineTo(-78,8);x.quadraticCurveTo(-55,24,-32,10);x.lineTo(-15,-65);x.closePath();x.fill();x.stroke();
  x.beginPath();x.moveTo(48,-75);x.lineTo(78,8);x.quadraticCurveTo(55,24,32,10);x.lineTo(15,-65);x.closePath();x.fill();x.stroke();
  x.fillStyle=sk;x.beginPath();x.ellipse(-56,4,11,7,.3,0,6.28);x.ellipse(54,6,12,8,-.2,0,6.28);x.fill();
  [-1,1].forEach(sd=>{
    x.save();x.translate(sd*68,-175);x.rotate(-sd*.24);x.fillStyle=bl;x.strokeStyle='#0f172a';x.lineWidth=2.5;
    x.fillRect(-17,0,34,115);x.strokeRect(-17,0,34,115);x.fillStyle=sk;x.beginPath();x.ellipse(sd*8,60,7,13,.2,0,6.28);x.fill();
    x.fillStyle=yl;x.fillRect(-16,105,32,42);x.strokeRect(-16,105,32,42);x.beginPath();x.ellipse(0,152,14,18,0,0,6.28);x.fill();x.stroke();x.restore();
  });
  x.fillStyle=bl;x.strokeStyle='#0f172a';x.lineWidth=3;
  x.beginPath();x.moveTo(-48,-72);x.lineTo(-74,-182);x.quadraticCurveTo(0,-198,74,-182);x.lineTo(48,-72);x.closePath();x.fill();x.stroke();
  x.fillStyle=dbl;x.beginPath();x.moveTo(-45,-75);x.lineTo(-15,-135);x.lineTo(15,-135);x.lineTo(45,-75);x.closePath();x.fill();
  x.fillStyle=sk;x.beginPath();x.moveTo(-42,-148);x.lineTo(-18,-140);x.lineTo(-34,-124);x.closePath();x.fill();
  x.beginPath();x.moveTo(22,-108);x.lineTo(46,-118);x.lineTo(38,-94);x.closePath();x.fill();
  x.strokeStyle=yl;x.lineWidth=13;x.beginPath();x.moveTo(-54,-184);x.lineTo(44,-76);x.stroke();x.beginPath();x.moveTo(54,-184);x.lineTo(-10,-115);x.stroke();
  x.fillStyle=yl;x.strokeStyle='#0f172a';x.lineWidth=2;x.fillRect(-50,-82,100,18);x.strokeRect(-50,-82,100,18);
  x.fillStyle='#dc2626';x.beginPath();x.arc(0,-73,13,0,6.28);x.fill();x.stroke();
  x.strokeStyle=yl;x.lineWidth=3;x.beginPath();x.moveTo(-6,-79);x.lineTo(6,-67);x.moveTo(6,-79);x.lineTo(-6,-67);x.stroke();
  x.fillStyle=sk;x.fillRect(-18,-206,36,26);
  const yo=(st.y/45)*20,po=-(st.pi/35)*18;
  x.save();x.translate(yo*.4,-225+po*.5);x.rotate((st.y/45)*.14);
  x.fillStyle=bl;x.strokeStyle='#0f172a';x.lineWidth=2.5;x.beginPath();x.ellipse(0,-4,34,42,0,0,6.28);x.fill();x.stroke();
  x.fillStyle='#e0a988';x.beginPath();x.moveTo(-25,2+po*.3);x.lineTo(-20,32+po*.5);x.quadraticCurveTo(0,44+po*.6,20,32+po*.5);x.lineTo(25,2+po*.3);x.closePath();x.fill();x.stroke();
  x.fillStyle='#451a03';x.beginPath();x.moveTo(-26,-34+po*.4);x.quadraticCurveTo(-15,-56+po*.4,0,-46+po*.4);x.quadraticCurveTo(14,-58+po*.4,26,-34+po*.4);x.closePath();x.fill();
  const mx=yo*.65,my=22+po*.65;x.fillStyle='#3b0712';x.beginPath();x.ellipse(mx,my,12,13,0,0,6.28);x.fill();
  x.fillStyle='#f8fafc';x.fillRect(mx-8,my-11,16,4);x.fillRect(mx-7,my+8,14,3);
  const ex=yo*.75,ey=-10+po*.75;
  if(st.v){
    x.fillStyle=yl;x.strokeStyle='#0f172a';x.lineWidth=2.5;x.fillRect(ex-34,ey-12,68,24);x.strokeRect(ex-34,ey-12,68,24);
    x.fillStyle=st.p>0?'#ffffff':'#ef4444';x.fillRect(ex-28,ey-5,56,10);
  }else{
    x.shadowColor='#ff0022';x.shadowBlur=25;x.fillStyle='#ffffff';
    x.beginPath();x.ellipse(ex-13,ey,8,5,0,0,6.28);x.ellipse(ex+13,ey,8,5,0,0,6.28);x.fill();x.shadowBlur=0;
  }
  const ox=cx+(yo*.4+ex)*sc,oy=cy+(-225+po*.5+ey)*sc;
  x.restore();x.restore();
  const tx=ox+Math.sin((st.y/45)*1.3)*w*.85,ty=oy-Math.sin((st.pi/35)*1.2)*h*.85+h*.15;
  return{ox,oy,tx,ty};
}

function blast(ox,oy,tx,ty){
  if(st.p<=0)return;
  const p=st.p/100,ang=Math.atan2(ty-oy,tx-ox),dst=Math.hypot(tx-ox,ty-oy)+300;
  for(let i=0;i<p*14;i++){
    const t=Math.random(),a=Math.random()*6.28,s=2+Math.random()*10*p;
    spk.push({x:ox+(tx-ox)*t+(Math.random()-.5)*70*p,y:oy+(ty-oy)*t+(Math.random()-.5)*70*p,vx:Math.cos(a)*s,vy:Math.sin(a)*s-2,lf:1,dc:.03+Math.random()*.03,sz:1.5+Math.random()*3,cl:Math.random()>.3?'#ff3b3b':'#ffd166'});
  }
  x.save();x.globalCompositeOperation='screen';
  const gl=x.createRadialGradient(ox,oy,10,ox,oy,Math.max(w,h)*(.5+p*.6));
  gl.addColorStop(0,'rgba(255,40,60,'+(.55*p)+')');gl.addColorStop(.5,'rgba(220,10,30,'+(.25*p)+')');gl.addColorStop(1,'rgba(180,0,0,0)');
  x.fillStyle=gl;x.fillRect(0,0,w,h);
  x.translate(ox,oy);x.rotate(ang);
  const r1=(st.v?10:22)*(.5+p*.8),r2=(st.v?190:340)*(.35+p*.95),pls=Math.sin(st.t*45)*8*p;
  x.fillStyle='rgba(255,25,45,'+(.65*p)+')';x.beginPath();x.moveTo(0,-r1*1.8);x.lineTo(dst,-r2*1.5-pls);x.lineTo(dst,r2*1.5+pls);x.lineTo(0,r1*1.8);x.closePath();x.fill();
  x.fillStyle='rgba(255,80,80,'+(.85*p)+')';x.beginPath();x.moveTo(0,-r1*1.1);x.lineTo(dst,-r2*.9+pls*.5);x.lineTo(dst,r2*.9-pls*.5);x.lineTo(0,r1*1.1);x.closePath();x.fill();
  x.fillStyle='rgba(255,245,245,'+(.95*p)+')';x.beginPath();x.moveTo(0,-r1*.45);x.lineTo(dst,-r2*.35);x.lineTo(dst,r2*.35);x.lineTo(0,r1*.45);x.closePath();x.fill();
  for(let i=0;i<6;i++){
    const pr=(st.t*2.8+i/6)%1,rx=pr*dst*.85,ry=r1+(r2-r1)*pr;
    x.strokeStyle='rgba(255,180,180,'+((1-pr)*.65*p)+')';x.lineWidth=3+p*4;
    x.beginPath();x.ellipse(rx,0,ry*.18,ry*1.05,0,0,6.28);x.stroke();
  }
  x.strokeStyle='rgba(255,240,240,'+(.85*p)+')';x.lineWidth=2+p*2.5;
  for(let s=0;s<3;s++){
    x.beginPath();
    for(let k=0;k<=24;k++){
      const t=k/24,bx=t*dst*.9,wv=Math.sin(t*14-st.t*25+s*2.1)*(r1+(r2-r1)*t)*.85+(Math.random()-.5)*14*p;
      if(k===0)x.moveTo(bx,wv);else x.lineTo(bx,wv);
    }
    x.stroke();
  }
  x.restore();
}

function fx(){
  for(let i=debris.length-1;i>=0;i--){
    const d=debris[i];d.x+=d.vx;d.y+=d.vy;if(!d.lava)d.vy+=.35;d.rot+=d.vr;d.lf-=.012;
    if(d.lf<=0){debris.splice(i,1);continue}
    x.save();x.translate(d.x,d.y);x.rotate(d.rot);x.globalAlpha=d.lf;
    x.fillStyle=d.lava?'#f97316':'#1e293b';x.strokeStyle=d.lava?'#fef08a':'#ef4444';x.lineWidth=1.5;
    x.fillRect(-d.sz/2,-d.sz/2,d.sz,d.sz*.7);x.strokeRect(-d.sz/2,-d.sz/2,d.sz,d.sz*.7);
    x.restore();
  }
  x.save();x.globalCompositeOperation='lighter';
  for(let i=spk.length-1;i>=0;i--){
    const s=spk[i];s.x+=s.vx;s.y+=s.vy;s.vy+=.25;s.lf-=s.dc;
    if(s.lf<=0){spk.splice(i,1);continue}
    x.fillStyle=s.cl;x.globalAlpha=s.lf;x.beginPath();x.arc(s.x,s.y,s.sz,0,6.28);x.fill();
  }
  x.restore();x.save();
  x.strokeStyle=st.p>20?'rgba(255,190,195,.45)':'rgba(175,205,240,.35)';x.lineWidth=1.2;x.beginPath();
  for(const r of rain){
    r.x-=3.5;r.y+=r.s;if(r.y>h){r.y=-20;r.x=Math.random()*(w+200)}if(r.x<-50)r.x=w+50;
    x.moveTo(r.x,r.y);x.lineTo(r.x-2.8,r.y+r.l);
  }
  x.stroke();x.restore();
}

function loop(){
  st.t+=.016;x.save();
  if(st.p>0){const sh=Math.pow(st.p/100,1.6)*(st.v?18:32);x.translate((Math.random()-.5)*2*sh,(Math.random()-.5)*2*sh)}
  const{ox,oy,tx,ty}=cyclops();
  bg();sentinels(ox,oy,tx,ty);cyclops();blast(ox,oy,tx,ty);fx();
  x.restore();requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
