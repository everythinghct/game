<!DOCTYPE html>
<html lang="kk"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Block Blast Quiz · Қазақша</title>
<style>
:root{color-scheme:dark;--bg:#0a0d1f;--panel:#121838;--line:#27306a;--txt:#e8ecff;--mut:#8c96cc;--amb:#ffc83d;--grn:#35e0a1;--red:#ff4d6d;--s:min(66vh,92vw)}
*{box-sizing:border-box;-webkit-user-select:none;user-select:none}
html,body{height:100%;margin:0;background:radial-gradient(circle at 50% 0,#1b2358,#070914 70%);color:var(--txt);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;overflow:hidden;touch-action:none}
#app{height:100%;display:flex;flex-direction:column;align-items:center;gap:10px;padding:10px 12px;padding-top:max(10px,env(safe-area-inset-top));padding-bottom:max(10px,env(safe-area-inset-bottom))}
.hud{width:var(--s);display:flex;justify-content:space-between;gap:8px}
.chip{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:8px 16px;font-size:18px;font-weight:700;flex:1;text-align:center}
.chip small{display:block;color:var(--mut);font-size:12px;font-weight:500}
#board{width:var(--s);height:var(--s);display:grid;grid-template-columns:repeat(8,1fr);grid-template-rows:repeat(8,1fr);gap:3px;padding:6px;background:#0c1130;border:2px solid var(--line);border-radius:16px;box-shadow:0 0 50px #4f5dff33}
.c{border-radius:22%;background:#151c47}
.c.f{box-shadow:inset 0 -4px 0 #0004,inset 0 3px 0 #fff4}
.c.pv{background:#ffffff40}
.c.pb{outline:2px solid #fff;outline-offset:-2px}
.c.x{animation:x .4s forwards}
@keyframes x{50%{transform:scale(1.15);filter:brightness(2.2)}100%{transform:scale(0);opacity:0}}
#tray{width:var(--s);flex:1;min-height:0;display:flex;justify-content:space-around;align-items:center;background:#0c1130;border:1px solid var(--line);border-radius:16px}
.p{display:grid;gap:2px;padding:10px;cursor:grab;touch-action:none}
.p.used{visibility:hidden}
.pc{border-radius:20%;box-shadow:inset 0 -3px 0 #0004,inset 0 2px 0 #fff4}
#drag{position:fixed;display:none;z-index:30;pointer-events:none;gap:3px}
.ov{position:fixed;inset:0;z-index:20;background:#04061add;display:none;align-items:center;justify-content:center;padding:16px;overflow:auto}
.ov.on{display:flex}
.card{max-width:660px;width:100%;background:linear-gradient(170deg,#1a2255,#0d1230);border:1px solid #3a45a0;border-radius:22px;padding:28px;text-align:center;box-shadow:0 0 90px #4f5dff44}
.card h1{margin:6px 0 10px;font-size:clamp(26px,4vw,42px)}
.card h2{font-size:clamp(19px,2.6vw,26px);line-height:1.35;margin:6px 0 14px;text-align:left}
.card p{color:var(--mut);line-height:1.6}
.tg{color:var(--amb);font-size:14px;text-align:left}
button{font:inherit;color:inherit;cursor:pointer}
.btn{background:linear-gradient(135deg,#6c5cff,#3b2fd0);border:0;border-radius:14px;padding:14px 30px;font-size:19px;font-weight:700;box-shadow:0 6px 26px #5b4dff66;margin:6px}
.opt{display:block;width:100%;text-align:left;margin:9px 0;background:#18205a;border:1px solid #3a45a0;border-radius:12px;padding:14px 16px;font-size:18px}
.opt:hover:not(:disabled){border-color:var(--amb)}
.opt.ok{background:#0b4a39;border-color:var(--grn)}
.opt.no{background:#531327;border-color:var(--red)}
#msg{min-height:24px;text-align:left;font-weight:600;margin-top:6px}
#toast{position:fixed;top:40%;left:50%;transform:translate(-50%,-50%);font-size:clamp(28px,6vw,60px);font-weight:900;color:var(--amb);text-shadow:0 0 30px #ffc83d;opacity:0;pointer-events:none;z-index:15;transition:opacity .3s;text-align:center}
#start{max-width:340px;padding:22px;background:#ffd400;border:0;box-shadow:0 0 70px #ffd40088}
#start input{width:100%;padding:14px;border-radius:12px;border:2px solid #1a1500;background:#fff;color:#1a1500;font-size:20px;text-align:center;-webkit-user-select:text;user-select:text;outline:none}
#start .btn{width:100%;margin:12px 0 0;background:#1a1500;color:#ffd400;box-shadow:none}
#oq{background:#46178f}
#oq .card{background:none;border:0;box-shadow:none;max-width:900px;padding:8px}
#oq h2{text-align:center;font-size:clamp(22px,3.4vw,36px);color:#fff;background:#fff2;border-radius:16px;padding:20px;margin:10px 0 16px}
#oq .tg{text-align:center;color:#ffd400;font-weight:700;font-size:16px}
.tm{position:relative;height:30px;background:#0005;border-radius:15px;margin-bottom:10px;overflow:hidden}
#tb{height:100%;width:100%;background:#ffd400;transition:width 1s linear}
#tn{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:18px;color:#1a1500}
#qo{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.opt.a{display:flex;align-items:center;gap:12px;min-height:90px;margin:0;border:0;border-radius:12px;color:#fff;font-weight:700;font-size:clamp(16px,2.2vw,24px);box-shadow:inset 0 -6px 0 #0004;transition:transform .15s}
.opt.a i{font-style:normal;font-size:30px;flex:0 0 36px;text-align:center}
.opt.a0{background:#e21b3c}.opt.a1{background:#1368ce}.opt.a2{background:#d89e00}.opt.a3{background:#26890c}
.opt.a:hover:not(:disabled){transform:scale(1.03);border:0}
.opt.a:disabled{opacity:.3}
.opt.a.ok{opacity:1;outline:5px solid #fff;background-image:none}
.opt.a.no{opacity:.5;outline:5px solid #000}
#msg{text-align:center!important;font-size:22px;color:#fff;margin:14px 0 0}
@media(max-width:600px){#qo{grid-template-columns:1fr}}
</style></head><body>
<div id="app">
 <div class="hud">
  <div class="chip"><small>Ұпай</small><span id="sc">0</span></div>
  <div class="chip"><small>Сұрақ</small><span id="qn">0/14</span></div>
  <div class="chip"><small>Дұрыс</small><span id="ok">0</span></div>
  <div class="chip"><small>Серия</small><span id="st">0</span></div>
  <button class="chip" id="fs" style="flex:0 0 56px;padding:8px" title="Толық экран">⛶</button>
 </div>
 <div id="board"></div>
 <div id="tray"></div>
</div>
<div id="drag"></div><div id="toast"></div>

<div class="ov on" id="o0"><div class="card" id="start">
 <input id="nm" placeholder="Атыңды жаз" maxlength="20">
 <button class="btn" id="go">Ойнау</button>
</div></div>

<div class="ov" id="oq"><div class="card">
 <div class="tm"><div id="tb"></div><b id="tn">20</b></div><div class="tg" id="qt"></div><h2 id="qq"></h2><div id="qo"></div><div id="msg"></div>
 <div style="text-align:right"><button class="btn" id="nx" style="display:none">Жалғастыру</button></div>
</div></div>

<div class="ov" id="oe"><div class="card">
 <div style="font-size:64px">🏆</div><h1 id="eh"></h1><p id="et"></p>
 <button class="btn" id="again">Келесі ойыншы</button>
</div></div>

<script>
const Q=[
["Бір жолдық мәтін енгізу өрісін қай команда жасайды?",["st.text_input()","st.text_area()","st.number_input()","st.slider()"]],
["Сан енгізу үшін қай виджет қолданылады?",["st.number_input()","st.text_input()","st.checkbox()","st.radio()"]],
["Көп жолды мәтін енгізу үшін қай виджет керек?",["st.text_area()","st.text_input()","st.selectbox()","st.checkbox()"]],
["Ашылмалы тізімнен мән таңдау үшін қай команда қолданылады?",["st.selectbox()","st.radio()","st.slider()","st.text_area()"]],
["Нұсқаларды радио-түймелер түрінде көрсететін виджет қайсы?",["st.radio()","st.checkbox()","st.selectbox()","st.number_input()"]],
["st.checkbox() қандай мәндер қайтарады?",["True / False","Тек сандар","Тек мәтін","Файлдар тізімі"]],
["Жүгірткі арқылы диапазоннан мән таңдайтын виджет қайсы?",["st.slider()","st.checkbox()","st.text_input()","st.radio()"]],
["Streamlit виджеті енгізілген мәнмен не істейді?",["Оны айнымалыға қайтарады","Оны өшіріп тастайды","Тек браузерге жібереді","Excel-ге сақтайды"]],
["Қолданушы әрекет жасағанда Streamlit скрипті қалай орындалады?",["Жоғарыдан төмен қарай қайтадан орындалады","Тек бір жол орындалады","Мәңгі тоқтап қалады","Django-да іске қосылады"]],
["app.py қосымшасын қай команда іске қосады?",["streamlit run app.py","python manage.py runserver","pip run app.py","streamlit open"]],
["Streamlit-ті қалай орнатамыз?",["pip install streamlit","python install streamlit","streamlit install pip","npm get streamlit"]],
["Windows PowerShell-де venv-ті қалай белсендіреміз?",["venv\\Scripts\\activate","source venv/bin/activate","python3 -m activate","pip activate venv"]],
["Django мен Streamlit-тің айырмашылығы неде?",["Streamlit — деректермен жұмыс істейтін қарапайым қосымшаны тез жасауға, Django — үлкен күрделі веб-сайттарға арналған","Streamlit — үлкен күрделі веб-сайттарға, Django — тек бір түйме жасауға арналған","Екеуі де тек ойын жасауға арналған","Streamlit — деректер базасы, Django — графикалық редактор"]],
["Django қай командамен іске қосылады және қай мекенжайда ашылады?",["python manage.py runserver → 127.0.0.1:8000","streamlit run → 8501","pip install django → 80","python3 -m venv → 5000"]]
];
const rect=(h,w)=>{const a=[];for(let r=0;r<h;r++)for(let c=0;c<w;c++)a.push([r,c]);return a};
const SH=[rect(1,1),rect(1,2),rect(2,1),rect(1,3),rect(3,1),rect(2,2),rect(3,3),rect(1,4),rect(4,1),rect(2,3),rect(3,2),rect(1,5),
[[0,0],[1,0],[1,1]],[[0,0],[0,1],[1,0]],[[0,1],[1,0],[1,1]],[[0,0],[0,1],[1,1]],
[[0,0],[1,0],[2,0],[2,1],[2,2]],[[0,0],[0,1],[0,2],[1,0],[2,0]],[[0,0],[0,1],[0,2],[1,1]],[[0,0],[1,0],[2,0],[1,1]],[[0,0],[1,0],[1,1],[2,1]]];
const COL=["#ff4d6d","#ffa62b","#ffe14d","#35e0a1","#3fb8ff","#a56bff"];
const $=i=>document.getElementById(i);
const sh=a=>{a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
let tl,qt_,streak=0,AC;
function beep(f,d=.15,t="sine"){try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain();o.type=t;o.frequency.value=f;g.gain.value=.08;o.connect(g);g.connect(AC.destination);o.start();g.gain.exponentialRampToValueAtTime(.001,AC.currentTime+d);o.stop(AC.currentTime+d)}catch(e){}}
let G,score,qs,qi,right,moves,pcs,drag,name,busy;

function build(){const b=$("board");b.innerHTML="";for(let i=0;i<64;i++){const d=document.createElement("div");d.className="c";b.appendChild(d)}}
function paint(){[...$("board").children].forEach((d,i)=>{const v=G[i/8|0][i%8];d.className="c"+(v?" f":"");d.style.background=v||""})}
function hud(){$("st").textContent=streak;$("sc").textContent=score;$("qn").textContent=qi+"/"+Q.length;$("ok").textContent=right}
function newPieces(){pcs=[0,1,2].map(()=>({s:SH[Math.random()*SH.length|0],c:COL[Math.random()*COL.length|0],u:false}));drawTray();
 if(!pcs.some(p=>canAnywhere(p.s))){toast("Жүріс қалмады! Өріс тазаланды");G=Array.from({length:8},()=>Array(8).fill(null));paint()}}
function dims(s){return[Math.max(...s.map(x=>x[0]))+1,Math.max(...s.map(x=>x[1]))+1]}
function cs(){return $("board").clientWidth/8.5}
function drawTray(){const t=$("tray");t.innerHTML="";const z=cs()*.6;
 pcs.forEach((p,i)=>{const[h,w]=dims(p.s);const d=document.createElement("div");d.className="p"+(p.u?" used":"");
  d.style.gridTemplateRows=`repeat(${h},${z}px)`;d.style.gridTemplateColumns=`repeat(${w},${z}px)`;
  p.s.forEach(([r,c])=>{const e=document.createElement("div");e.className="pc";e.style.cssText=`grid-row:${r+1};grid-column:${c+1};background:${p.c}`;d.appendChild(e)});
  d.onpointerdown=e=>startDrag(e,i);t.appendChild(d)})}
function fits(s,r,c){return s.every(([a,b])=>{const y=r+a,x=c+b;return y>=0&&y<8&&x>=0&&x<8&&!G[y][x]})}
function canAnywhere(s){for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(fits(s,r,c))return true;return false}

function startDrag(e,i){if(busy||pcs[i].u)return;e.preventDefault();const p=pcs[i],[h,w]=dims(p.s),z=cs(),d=$("drag");
 d.innerHTML="";d.style.display="grid";d.style.gridTemplateRows=`repeat(${h},${z}px)`;d.style.gridTemplateColumns=`repeat(${w},${z}px)`;
 p.s.forEach(([r,c])=>{const x=document.createElement("div");x.className="pc";x.style.cssText=`grid-row:${r+1};grid-column:${c+1};background:${p.c}`;d.appendChild(x)});
 drag={i,h,w,z,r:0,c:0,ok:false};move(e)}
function move(e){if(!drag)return;const d=$("drag"),{h,w,z}=drag;const L=e.clientX-w*z/2,T=e.clientY-h*z-40;d.style.left=L+"px";d.style.top=T+"px";
 const br=$("board").getBoundingClientRect(),pad=8,cz=(br.width-2*pad)/8;
 drag.c=Math.round((L-br.left-pad)/cz);drag.r=Math.round((T-br.top-pad)/cz);drag.ok=fits(pcs[drag.i].s,drag.r,drag.c);
 [...$("board").children].forEach(x=>x.classList.remove("pv"));
 if(drag.ok)pcs[drag.i].s.forEach(([a,b])=>$("board").children[(drag.r+a)*8+drag.c+b].classList.add("pv"))}
window.addEventListener("pointermove",move);
window.addEventListener("pointerup",()=>{if(!drag)return;$("drag").style.display="none";[...$("board").children].forEach(x=>x.classList.remove("pv"));
 const k=drag;drag=null;if(k.ok)place(k.i,k.r,k.c)});

function place(i,r,c){const p=pcs[i];p.s.forEach(([a,b])=>G[r+a][c+b]=p.c);p.u=true;let pts=p.s.length;
 const rows=[],cols=[];for(let k=0;k<8;k++){if(G[k].every(Boolean))rows.push(k);if(G.every(row=>row[k]))cols.push(k)}
 const n=rows.length+cols.length;paint();
 if(n){busy=true;const cells=new Set();rows.forEach(y=>{for(let x=0;x<8;x++)cells.add(y*8+x)});cols.forEach(x=>{for(let y=0;y<8;y++)cells.add(y*8+x)});
  cells.forEach(k=>$("board").children[k].classList.add("x"));pts+=n*20*n;
  setTimeout(()=>{cells.forEach(k=>G[k/8|0][k%8]=null);paint();busy=false;after(pts)},420)}
 else after(pts)}
function after(pts){score+=pts;moves++;hud();toast("+"+pts+" ұпай");drawTray();
 if(pcs.every(p=>p.u))newPieces();
 else if(!pcs.filter(p=>!p.u).some(p=>canAnywhere(p.s))){toast("Жүріс қалмады! Өріс тазаланды");G=Array.from({length:8},()=>Array(8).fill(null));paint()}
 if(moves%2===0)setTimeout(askQ,300)}

function askQ(){if(qi>=Q.length)return;const q=qs[qi];busy=true;$("qt").textContent="Сұрақ "+(qi+1)+" / "+Q.length;$("qq").textContent=q[0];$("msg").textContent="";$("nx").style.display="none";
 const box=$("qo");box.innerHTML="";const SY=["▲","◆","●","■"];
 sh([0,1,2,3]).forEach((k,j)=>{const b=document.createElement("button");b.className="opt a a"+j;b.innerHTML=`<i>${SY[j]}</i><span>${q[1][k]}</span>`;b.dataset.ok=k===0?1:0;b.onclick=()=>ans(k===0,b);box.appendChild(b)});
 tl=20;$("tn").textContent=tl;$("tb").style.transition="none";$("tb").style.width="100%";setTimeout(()=>{$("tb").style.transition="width 1s linear"},30);
 $("oq").classList.add("on");clearInterval(qt_);qt_=setInterval(()=>{tl--;$("tn").textContent=tl;$("tb").style.width=tl/20*100+"%";if(tl<=5&&tl>0)beep(600,.06);if(tl<=0){clearInterval(qt_);ans(false,null)}},1000)}
function ans(ok,b){clearInterval(qt_);document.querySelectorAll(".opt").forEach(x=>{x.disabled=true;if(x.dataset.ok==="1")x.classList.add("ok")});
 const m=$("msg");
 if(ok){streak++;right++;const pts=100+Math.round(tl/20*100)+(streak>1?(streak-1)*20:0);score+=pts;beep(660,.12);setTimeout(()=>beep(880,.2),120);m.textContent="Дұрыс! +"+pts+" ұпай"+(streak>1?"  🔥 серия ×"+streak:"")}
 else{streak=0;if(b)b.classList.add("no");score=Math.max(0,score-50);beep(150,.4,"sawtooth");m.textContent=b?"Қате. −50 ұпай":"Уақыт бітті! −50 ұпай"}
 qi++;hud();$("nx").style.display="inline-block"}
$("nx").onclick=()=>{$("oq").classList.remove("on");busy=false;if(qi>=Q.length)finish()};
function finish(){busy=true;$("eh").textContent=name+", ойын аяқталды!";
 $("et").textContent=`Дұрыс жауап: ${right} / ${Q.length}. Ұпай: ${score}. `+(right>=12?"Керемет, данышпан!":right>=8?"Жақсы нәтиже!":"Тақырыпты қайталап, қайта ойна!");$("oe").classList.add("on")}
function toast(t){const e=$("toast");e.textContent=t;e.style.opacity=1;setTimeout(()=>e.style.opacity=0,900)}
function start(){name=$("nm").value.trim()||"Ойыншы";G=Array.from({length:8},()=>Array(8).fill(null));score=0;streak=0;qi=0;right=0;moves=0;busy=false;qs=sh(Q);
 build();paint();hud();newPieces();["o0","oe","oq"].forEach(i=>$(i).classList.remove("on"))}
$("go").onclick=start;$("again").onclick=()=>{$("oe").classList.remove("on");$("nm").value="";$("o0").classList.add("on")};
$("fs").onclick=()=>{const e=document.documentElement;document.fullscreenElement?document.exitFullscreen():(e.requestFullscreen||e.webkitRequestFullscreen).call(e)};
addEventListener("resize",()=>pcs&&drawTray());
</script>
</body></html>