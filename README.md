<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>J.A.R.V.I.S.</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#000;color:#00eaff;font-family:Arial,Helvetica,sans-serif}
body{position:fixed;inset:0}
button,input,select{font:inherit}
button{cursor:pointer}
#app{position:fixed;inset:0;overflow:hidden;background:radial-gradient(circle at 50% 40%,rgba(0,180,255,.12),transparent 45%),linear-gradient(rgba(0,234,255,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(0,234,255,.035) 1px,transparent 1px),#000;background-size:auto,28px 28px,28px 28px,auto}
#app.combat{color:#ff3030}#app.cool{color:#ff8a00}
.header{position:absolute;top:0;left:0;right:0;height:68px;padding:env(safe-area-inset-top) 14px 0;display:flex;align-items:center;justify-content:space-between;background:rgba(0,8,12,.96);border-bottom:1px solid rgba(0,234,255,.35);z-index:100}
.logo{font-size:22px;font-weight:bold;letter-spacing:4px;text-shadow:0 0 8px currentColor,0 0 20px currentColor}
.status{display:flex;align-items:center;gap:6px;font-size:9px;letter-spacing:1.5px;color:#00ff88;margin-right:178px}
.combat .status{color:#ff3030}.cool .status{color:#ff8a00}
.dot{width:7px;height:7px;border-radius:50%;background:currentColor;box-shadow:0 0 10px currentColor}
#commandsBtn,#youtubeBtn,#movieBtn,#atomBtn{position:absolute;top:14px;z-index:300;width:35px;height:35px;border:1px solid currentColor;border-radius:8px;background:rgba(0,234,255,.08);color:inherit;font-size:17px}
#commandsBtn{right:12px}#youtubeBtn{right:55px}#movieBtn{right:98px}#atomBtn{right:141px}
#commandsPanel{position:absolute;top:58px;right:10px;width:min(330px,calc(100vw - 20px));max-height:70vh;overflow-y:auto;padding:16px;background:rgba(0,8,12,.98);border:1px solid currentColor;border-radius:12px;z-index:600;display:none}
#commandsPanel.show{display:block}
#commandsPanel h2{margin:0 0 12px;font-size:15px;letter-spacing:2px}
.command{padding:9px 0;border-bottom:1px solid rgba(255,255,255,.08);color:#ddd;font-size:13px;line-height:1.4}
.voiceChanger{margin:14px 0;padding:12px;border:1px solid currentColor;border-radius:10px;background:rgba(0,234,255,.06)}
.voiceChanger label{display:block;margin-bottom:9px;font-size:12px;font-weight:bold;letter-spacing:1.5px}
#voiceSelect{width:100%;height:42px;padding:0 10px;border:1px solid currentColor;border-radius:7px;background:#03151b;color:#fff;font-size:14px}
.voiceNote{margin-top:8px;color:#aaa;font-size:10px;line-height:1.4}
.main{position:absolute;top:68px;left:0;right:0;bottom:0;display:flex;flex-direction:column;min-height:0}
.coreArea{flex:0 0 205px;display:flex;align-items:center;justify-content:center}
.core{position:relative;width:155px;height:155px}
.ring{position:absolute;inset:0;border:2px solid rgba(0,234,255,.4);border-radius:50%}
.r1{border-top-color:currentColor;animation:spin 8s linear infinite}
.r2{inset:20px;border-right-color:currentColor;animation:spinBack 5s linear infinite}
.r3{inset:42px;border-bottom-color:currentColor;animation:spin 3.5s linear infinite}
.orb{position:absolute;width:52px;height:52px;left:50%;top:50%;transform:translate(-50%,-50%);border-radius:50%;background:radial-gradient(circle,#fff 0%,#aaffff 15%,currentColor 48%,#007cff 70%,transparent 72%);box-shadow:0 0 15px currentColor,0 0 40px currentColor,0 0 75px currentColor;animation:pulse 2s ease-in-out infinite}
.arc{position:absolute;bottom:-25px;width:100%;text-align:center;font-size:9px;letter-spacing:3px;opacity:.6}
.chat{flex:1;min-height:0;overflow-y:auto;overflow-x:hidden;padding:5px 15px 120px;-webkit-overflow-scrolling:touch}
.message{max-width:900px;margin:0 auto 12px;padding:12px 15px;border-radius:10px;line-height:1.45;font-size:15px;overflow-wrap:anywhere}
.jarvis{background:rgba(0,160,220,.08);border-left:2px solid currentColor}
.user{background:rgba(255,255,255,.05);border-right:2px solid rgba(255,255,255,.4);color:#fff}
.label{display:block;margin-bottom:5px;font-size:9px;letter-spacing:2px;opacity:.55}
.controls{position:absolute;left:0;right:0;bottom:0;min-height:82px;padding:9px 10px max(12px,env(safe-area-inset-bottom));background:rgba(0,8,12,.98);border-top:1px solid currentColor;z-index:500}
.inputRow{display:flex;gap:7px;width:100%;max-width:900px;margin:auto}
#input{flex:1;min-width:0;height:48px;border:1px solid currentColor;border-radius:10px;outline:none;padding:0 13px;background:#03151b;color:#fff;font-size:16px}
#mic,#send{height:48px;border:1px solid currentColor;border-radius:10px;background:rgba(0,234,255,.08);color:inherit;font-weight:bold;touch-action:manipulation}
#mic{width:48px;flex:0 0 48px;font-size:18px}#send{width:65px;flex:0 0 65px}
.mediaScreen{display:none;position:absolute;inset:68px 0 0;z-index:200;padding:18px 14px;overflow-y:auto;background:radial-gradient(circle at 50% 40%,rgba(0,180,255,.12),transparent 45%),#000}
.mediaScreen.show{display:block}
.mediaTitle{text-align:center;font-size:19px;letter-spacing:4px;margin:12px 0 8px}
.mediaSubtitle{text-align:center;font-size:10px;letter-spacing:2px;opacity:.6;margin-bottom:20px}
.searchRow{display:flex;gap:7px;width:100%;max-width:750px;margin:0 auto 15px}
.searchRow input{flex:1;min-width:0;height:45px;border:1px solid currentColor;border-radius:9px;padding:0 12px;background:#03151b;color:#fff;font-size:14px}
.mediaButton{min-height:43px;border:1px solid currentColor;border-radius:9px;background:rgba(0,234,255,.08);color:inherit;padding:0 13px;font-weight:bold}
.playerBox{width:100%;max-width:850px;margin:0 auto;border:1px solid currentColor;border-radius:10px;overflow:hidden;background:#000}
.playerBox iframe{display:block;width:100%;aspect-ratio:16/9;border:0}
.mediaStatus{max-width:850px;margin:12px auto;font-size:10px;letter-spacing:1.5px;line-height:1.6;opacity:.7;text-align:center}
.mediaNote{max-width:680px;margin:18px auto;color:#888;font-size:11px;text-align:center;line-height:1.6}
.backRow{display:flex;justify-content:center;margin-top:20px}
.backRow button{min-width:180px}
#atomScreen{display:none;position:absolute;inset:68px 0 0;z-index:220;overflow-y:auto;padding:14px;background:radial-gradient(ellipse at center,rgba(0,100,180,.16),transparent 65%),#02070b}
#atomScreen.show{display:block}
.atomHeading{text-align:center;font-size:21px;font-weight:bold;letter-spacing:5px;text-shadow:0 0 12px #00eaff,0 0 25px #007bff;margin:10px 0 5px}
.atomSub{text-align:center;font-size:9px;letter-spacing:2px;opacity:.6;margin-bottom:15px}
.atomToolbar{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin:10px auto;max-width:900px}
.atomToolbar button,.atomUploadLabel{border:1px solid #00cfff;border-radius:7px;background:rgba(0,150,255,.1);color:#8cecff;padding:10px 13px;font-size:11px;font-weight:bold;letter-spacing:1px}
#atomFiles,#modelFiles{display:none}
#atomCanvasWrap{position:relative;width:100%;max-width:900px;height:min(53vh,480px);min-height:280px;margin:12px auto;border:1px solid rgba(0,200,255,.45);border-radius:13px;overflow:hidden;background:radial-gradient(ellipse at center,rgba(0,80,130,.22),rgba(0,0,0,.95) 70%);box-shadow:0 0 25px rgba(0,170,255,.13),inset 0 0 35px rgba(0,170,255,.08)}
#atomCanvas{display:block;width:100%;height:100%;touch-action:none}
.atomHud{position:absolute;pointer-events:none;font-size:9px;letter-spacing:1.5px;color:#69dcff;text-shadow:0 0 8px #00aeff}
.atomHud.topLeft{top:12px;left:12px}.atomHud.topRight{top:12px;right:12px;text-align:right}.atomHud.bottomLeft{bottom:12px;left:12px}
.atomInfo,.atomPhotoArea{width:100%;max-width:900px;margin:12px auto;padding:14px;border:1px solid rgba(0,200,255,.35);border-radius:10px;background:rgba(0,40,65,.22)}
.atomInfoTitle{font-size:12px;letter-spacing:2px;margin-bottom:7px;color:#8cecff}
#atomPartName{font-size:17px;font-weight:bold;margin-bottom:6px}
#atomPartDescription{font-size:12px;line-height:1.5;color:#b6dce8}
.atomPhotoArea h3{font-size:11px;letter-spacing:2px;margin:0 0 10px}
#atomGallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(105px,1fr));gap:9px;margin-top:12px}
.photoCard{min-width:0;border:1px solid rgba(0,200,255,.45);border-radius:8px;overflow:hidden;background:#00121b}
.photoCard img{display:block;width:100%;height:105px;object-fit:cover}
.photoCard button{width:100%;border:0;border-top:1px solid rgba(0,200,255,.3);background:#071e29;color:#a9efff;padding:8px 3px;font-size:10px}
.photoCard .photoNumber{position:absolute;top:5px;left:5px;background:rgba(0,0,0,.75);padding:3px 6px;border-radius:5px;font-size:10px}
.atomHint{font-size:10px;color:#9dbac5;line-height:1.5}
.atomDisclaimer{font-size:10px;line-height:1.5;color:#829ba6;text-align:center;max-width:700px;margin:12px auto}
@media(max-width:600px){.logo{font-size:18px}.status{font-size:7px;margin-right:178px}.coreArea{flex-basis:190px}.core{width:140px;height:140px}.message{font-size:14px}.searchRow{flex-wrap:wrap}.searchRow input{width:100%;flex-basis:100%}#atomCanvasWrap{height:45vh;min-height:260px}}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes spinBack{to{transform:rotate(-360deg)}}@keyframes pulse{0%,100%{transform:translate(-50%,-50%) scale(.9)}50%{transform:translate(-50%,-50%) scale(1.1)}}
</style>
</head>
<body>
<div id="app">
<header class="header">
 <div class="logo">J.A.R.V.I.S.</div>
 <div class="status"><span class="dot"></span><span id="statusText">SYSTEMS ONLINE</span></div>
 <button id="atomBtn" aria-label="Open Atom Vision">◇</button>
 <button id="movieBtn" aria-label="Open Movie Theater">🎬</button>
 <button id="youtubeBtn" aria-label="Open YouTube">▶</button>
 <button id="commandsBtn">☰</button>
</header>

<div id="commandsPanel">
 <h2>J.A.R.V.I.S. COMMANDS</h2>
 <div class="voiceChanger">
  <label for="voiceSelect">🎙️ VOICE CHANGER</label>
  <select id="voiceSelect">
   <option value="jarvis">🤖 J.A.R.V.I.S. - Original</option>
   <option value="sonic">💨 Sonic-style Voice</option>
   <option value="mario">🍄 Mario-style Voice</option>
   <option value="mickey">🐭 Mickey-style Voice</option>
   <option value="spongebob">🧽 SpongeBob-style Voice</option>
   <option value="normal">🗣️ Normal Voice</option>
  </select>
  <div class="voiceNote">Voice styles use the voices available in your browser.</div>
 </div>
 <div class="command"><b>J.A.R.V.I.S. say [text]</b><br>Makes J.A.R.V.I.S. say the text.</div>
 <div class="command"><b>combat mode / cool mode / normal mode</b><br>Changes the interface and response style.</div>
 <div class="command"><b>roast [name]</b><br>Generates a playful roast.</div>
 <div class="command"><b>simple</b><br>Add simple to the end of a question.</div>
 <div class="command"><b>my name is [name]</b><br>Saves your name for this session.</div>
 <div class="command"><b>status / joke / math / algebra</b><br>System status, jokes, calculations, and algebra.</div>
 <div class="command"><b>Science / History / Culinary / Peer Counseling / Bible</b><br>Ask questions or paste multiple-choice questions.</div>
 <div class="command"><b>open youtube / open movies / open atom vision</b><br>Opens the media and hologram systems.</div>
</div>

<main class="main">
 <section class="coreArea"><div class="core"><div class="ring r1"></div><div class="ring r2"></div><div class="ring r3"></div><div class="orb"></div><div class="arc">ARC REACTOR</div></div></section>
 <section id="chat" class="chat"></section>
</main>

<div class="controls"><div class="inputRow">
 <input id="input" autocomplete="off" autocorrect="on" autocapitalize="sentences" placeholder="Ask JARVIS anything...">
 <button id="mic">🎙️</button><button id="send">SEND</button>
</div></div>

<section id="youtubeScreen" class="mediaScreen">
 <div class="mediaTitle">YOUTUBE</div><div class="mediaSubtitle">J.A.R.V.I.S. MEDIA INTERFACE</div>
 <div class="searchRow"><input id="youtubeInput" placeholder="Search a song or paste a YouTube link..."><button id="youtubeSearchBtn" class="mediaButton">SEARCH</button></div>
 <div class="playerBox"><iframe id="youtubePlayer" title="YouTube Player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe></div>
 <div class="mediaStatus" id="youtubeStatus">SEARCH FOR A VIDEO OR PASTE A VIDEO LINK.</div>
 <div class="mediaNote">Search opens YouTube results in a new tab. Paste a video link here to play it inside J.A.R.V.I.S. Some videos block embedded playback.</div>
 <div class="backRow"><button id="youtubeBack" class="mediaButton">← BACK TO J.A.R.V.I.S.</button></div>
</section>

<section id="movieScreen" class="mediaScreen">
 <div class="mediaTitle">🎬 MOVIE THEATER</div><div class="mediaSubtitle">J.A.R.V.I.S. CINEMA INTERFACE</div>
 <div class="searchRow"><input id="movieInput" placeholder="Enter a movie title or Archive.org link..."><button id="movieSearchBtn" class="mediaButton">SEARCH</button></div>
 <div class="backRow" style="margin:0 0 15px"><button id="movieBrowseBtn" class="mediaButton">BROWSE FREE MOVIES</button></div>
 <div class="playerBox"><iframe id="moviePlayer" title="Movie Player" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe></div>
 <div class="mediaStatus" id="movieStatus">SEARCH FOR A MOVIE OR ARCHIVE.ORG LINK.</div>
 <div class="mediaNote">Check each title's rights and playback information. Some titles may have restrictions.</div>
 <div class="backRow"><button id="movieBack" class="mediaButton">← BACK TO J.A.R.V.I.S.</button></div>
</section>

<section id="atomScreen">
 <div class="atomHeading">ATOM VISION</div>
 <div class="atomSub">PHOTOGRAMMETRY // 3D HOLOGRAM SYSTEM</div>

 <div class="atomPhotoArea">
  <h3>STEP 1 — RECONSTRUCT YOUR OBJECT</h3>
  <div class="atomHint">Use WebSfM to turn your overlapping photos into a real 3D mesh. Your photos are processed in your browser by WebSfM.</div>
  <div class="atomToolbar">
   <button id="openSfm">OPEN WEB SFM RECONSTRUCTOR ↗</button>
  </div>
  <div class="atomHint">In WebSfM: create a project, add your object photos, run the reconstruction workflow, create/export a textured mesh, and choose glTF/GLB. Then return here.</div>
 </div>

 <div class="atomPhotoArea">
  <h3>STEP 2 — IMPORT YOUR REAL 3D MODEL</h3>
  <div class="atomToolbar">
   <label class="atomUploadLabel" for="modelFiles">⬆ IMPORT GLB / GLTF MODEL</label>
   <input id="modelFiles" type="file" accept=".glb,.gltf,model/gltf-binary,model/gltf+json">
   <button id="removeModel">REMOVE MODEL</button>
  </div>
  <div class="atomHint" id="modelMessage">NO RECONSTRUCTED MODEL IMPORTED. GLB IS RECOMMENDED. If importing a .gltf file, its texture and buffer files must also be available.</div>
 </div>

 <div class="atomToolbar">
  <label class="atomUploadLabel" for="atomFiles">📷 ADD REFERENCE PHOTOS</label>
  <input id="atomFiles" type="file" accept="image/*" capture="environment" multiple>
  <button id="atomCameraBtn">◎ OPEN CAMERA</button>
  <button id="atomCaptureBtn" disabled>◉ CAPTURE</button>
  <button id="atomReset">⟲ RESET VIEW</button>
  <button id="atomExplode">✣ SPREAD MODEL</button>
  <button id="atomAssemble">⊕ REASSEMBLE</button>
 </div>

 <div id="cameraArea" class="atomPhotoArea" style="display:none">
  <div class="atomHint">CAMERA PREVIEW — take a photo from another angle</div>
  <video id="cameraVideo" autoplay playsinline muted style="display:block;width:100%;max-height:240px;object-fit:contain;background:#000;margin-top:9px;border-radius:8px"></video>
  <div class="atomToolbar"><button id="cameraClose">CLOSE CAMERA</button></div>
 </div>

 <div id="atomCanvasWrap">
  <canvas id="atomCanvas"></canvas>
  <div class="atomHud topLeft">ATOM SYSTEM // ONLINE</div>
  <div class="atomHud topRight">3D MODEL VIEWER<br>TOUCH INTERACTIVE</div>
  <div class="atomHud bottomLeft" id="atomModelStatus">MODEL: DEMONSTRATION OBJECT</div>
 </div>

 <div class="atomInfo">
  <div class="atomInfoTitle">COMPONENT ANALYSIS</div>
  <div id="atomPartName">SELECT A COMPONENT</div>
  <div id="atomPartDescription">Import a reconstructed GLB model. Drag to rotate, pinch to zoom, and use spread/reassemble to separate its mesh components.</div>
 </div>

 <div class="atomPhotoArea">
  <h3>REFERENCE PHOTO GALLERY</h3>
  <div class="atomHint">These photos are stored only for this page session and shown as reference panels. They are not used to reconstruct the mesh here.</div>
  <div id="atomGallery"></div>
  <div class="atomToolbar"><button id="atomClearPhotos">CLEAR ALL PHOTOS</button></div>
  <div id="atomPhotoMessage" class="atomHint">NO PHOTOS LOADED.</div>
 </div>

 <div class="atomDisclaimer">TRUE RECONSTRUCTION IS PERFORMED BY WEB SFM. ATOM VISION IMPORTS THE RESULTING 3D MODEL. Reconstruction quality depends on photo overlap, lighting, object texture, and device performance.</div>
 <div class="backRow"><button id="atomBack" class="mediaButton">← BACK TO J.A.R.V.I.S.</button></div>
</section>
</div>

<script>
"use strict";
const $=id=>document.getElementById(id);
const app=$("app"),input=$("input"),chat=$("chat"),statusText=$("statusText");
let processing=false,combatMode=false,coolMode=false,selectedVoice="jarvis";
let memory={name:"",lastQuestion:"",lastAnswer:""};

function addMessage(text,who="jarvis",voice=false){
 const box=document.createElement("div"),label=document.createElement("span"),content=document.createElement("div");
 box.className="message "+(who==="user"?"user":"jarvis");
 label.className="label";label.textContent=who==="user"?"YOU":"J.A.R.V.I.S.";
 content.textContent=text;box.append(label,content);chat.append(box);
 requestAnimationFrame(()=>chat.scrollTop=chat.scrollHeight);
 if(voice&&who==="jarvis")speak(text);
}
const voicePresets={jarvis:{rate:.88,pitch:.72},sonic:{rate:1.25,pitch:1.45},mario:{rate:.95,pitch:1.65},mickey:{rate:1.05,pitch:1.85},spongebob:{rate:1.12,pitch:1.65},normal:{rate:1,pitch:1}};
function speak(text){
 if(!("speechSynthesis"in window))return;
 try{
  speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(String(text)),p=voicePresets[selectedVoice]||voicePresets.jarvis;
  u.rate=selectedVoice==="jarvis"?(coolMode?1.02:.88):p.rate;u.pitch=selectedVoice==="jarvis"?(coolMode?.9:.72):p.pitch;
  const voices=speechSynthesis.getVoices(),preferred=["Daniel","Alex","Arthur","George"];let v=null;
  for(const n of preferred){v=voices.find(x=>x.name.toLowerCase().includes(n.toLowerCase()));if(v)break;}
  if(!v)v=voices.find(x=>x.lang&&x.lang.toLowerCase().startsWith("en"));if(v)u.voice=v;speechSynthesis.speak(u);
 }catch(e){console.warn(e);}
}
$("voiceSelect").addEventListener("change",e=>{selectedVoice=e.target.value;addMessage("Voice style selected: "+e.target.options[e.target.selectedIndex].text,"jarvis",true);});
$("commandsBtn").onclick=()=>$("commandsPanel").classList.toggle("show");
function updateStatus(){statusText.textContent=combatMode?"COMBAT MODE":coolMode?"COOL MODE":"SYSTEMS ONLINE";}
function mode(which){
 combatMode=which==="combat";coolMode=which==="cool";
 app.classList.toggle("combat",combatMode);app.classList.toggle("cool",coolMode);updateStatus();
 addMessage(which==="combat"?"Combat Mode activated.":which==="cool"?"Cool Mode activated. Aight bro, we chillin' now. 😎":"Normal Mode restored.","jarvis",true);
}
function stopCamera(){if(window.stopAtomCamera)window.stopAtomCamera();}
function closeAllScreens(){
 ["youtubeScreen","movieScreen","atomScreen"].forEach(id=>$(id).classList.remove("show"));
 $("youtubePlayer").src="";$("moviePlayer").src="";$("commandsPanel").classList.remove("show");stopCamera();
}
function openScreen(id){closeAllScreens();$(id).classList.add("show");if(id==="atomScreen"&&window.initAtomVision)window.initAtomVision();}
function closeScreen(id){$(id).classList.remove("show");if(id==="youtubeScreen")$("youtubePlayer").src="";if(id==="movieScreen")$("moviePlayer").src="";if(id==="atomScreen")stopCamera();}
$("youtubeBtn").onclick=()=>openScreen("youtubeScreen");$("movieBtn").onclick=()=>openScreen("movieScreen");$("atomBtn").onclick=()=>openScreen("atomScreen");
$("youtubeBack").onclick=()=>closeScreen("youtubeScreen");$("movieBack").onclick=()=>closeScreen("movieScreen");$("atomBack").onclick=()=>closeScreen("atomScreen");

function getYouTubeID(value){
 value=value.trim();if(/^[\w-]{11}$/.test(value))return value;
 try{const u=new URL(value);let id=u.hostname==="youtu.be"?u.pathname.split("/").filter(Boolean)[0]||"":u.searchParams.get("v")||"";
  if(!id){const p=u.pathname.split("/").filter(Boolean),i=p.findIndex(x=>["embed","shorts","live"].includes(x));if(i>=0)id=p[i+1]||"";}
  return /^[\w-]{11}$/.test(id)?id:null;
 }catch{return null;}
}
function searchYouTube(){
 const q=$("youtubeInput").value.trim();if(!q){$("youtubeStatus").textContent="ENTER A VIDEO NAME OR LINK.";return;}
 const id=getYouTubeID(q);
 if(id){$("youtubePlayer").src="https://www.youtube-nocookie.com/embed/"+encodeURIComponent(id)+"?autoplay=1&rel=0";$("youtubeStatus").textContent="VIDEO LOADED.";}
 else{window.open("https://www.youtube.com/results?search_query="+encodeURIComponent(q),"_blank","noopener");$("youtubeStatus").textContent="SEARCH OPENED. PASTE A VIDEO LINK HERE TO PLAY IT.";}
}
$("youtubeSearchBtn").onclick=searchYouTube;$("youtubeInput").onkeydown=e=>{if(e.key==="Enter")searchYouTube();};

function archiveID(value){
 value=value.trim();if(/^[\w.-]+$/.test(value))return value;
 try{const u=new URL(value);if(!["archive.org","www.archive.org"].includes(u.hostname))return null;const p=u.pathname.split("/").filter(Boolean),i=p.findIndex(x=>["details","embed","download"].includes(x)),id=i>=0?p[i+1]:"";return /^[\w.-]+$/.test(id)?id:null;}catch{return null;}
}
function movieSearch(){
 const q=$("movieInput").value.trim();if(!q){$("movieStatus").textContent="ENTER A MOVIE TITLE OR ARCHIVE.ORG LINK.";return;}
 const id=archiveID(q);
 if(id){$("moviePlayer").src="https://archive.org/embed/"+encodeURIComponent(id);$("movieStatus").textContent="MOVIE PLAYER LOADED. PLAYBACK DEPENDS ON THE TITLE'S SETTINGS.";}
 else{window.open("https://archive.org/search?query="+encodeURIComponent("mediatype:movies AND "+q),"_blank","noopener");$("movieStatus").textContent="MOVIE SEARCH OPENED. CHECK THE TITLE'S RIGHTS AND PLAYBACK INFORMATION.";}
}
$("movieSearchBtn").onclick=movieSearch;$("movieInput").onkeydown=e=>{if(e.key==="Enter")movieSearch();};
$("movieBrowseBtn").onclick=()=>window.open("https://archive.org/search?query=mediatype%3Amovies%20AND%20publicdomain","_blank","noopener");

const jokes=["Why did the computer get cold? It left its Windows open.","Why was the math book sad? It had too many problems.","Why don't scientists trust atoms? Because they make up everything.","What is a computer's favorite snack? Microchips.","Why did the robot go on vacation? It needed to recharge.","Why was the computer tired? It had too many tabs open."];
const roasts=["Bro has the confidence of a final boss and the skill set of an NPC.","I've seen loading screens with more personality.","Bro walked into the room and somehow lowered the Wi-Fi signal.","You have the energy of someone who says 'trust me' right before everything goes wrong.","Your brain has 47 tabs open and somehow none of them are useful.","You're not cooked. You're the entire kitchen."];
const knowledge={
 "black hole":"A black hole is a region of space where gravity is so strong that nothing, including light, can escape beyond its event horizon.",
 "earth":"Earth is the third planet from the Sun and the only world currently known to support life.",
 "sun":"The Sun is the star at the center of our Solar System. It produces energy through nuclear fusion.",
 "moon":"The Moon is Earth's natural satellite. Its gravity contributes to ocean tides.",
 "gravity":"Gravity is the attraction associated with mass and energy. It keeps planets in orbit and objects on the ground.",
 "atom":"An atom is a basic unit of ordinary matter. It contains a nucleus of protons and neutrons surrounded by electrons.",
 "dna":"DNA stores genetic information. Its structure is a double helix containing the bases A, T, C, and G.",
 "photosynthesis":"Photosynthesis allows plants, algae, and some bacteria to convert light energy into chemical energy.",
 "mars":"Mars is the fourth planet from the Sun. It is a rocky planet with a thin atmosphere dominated by carbon dioxide.",
 "jupiter":"Jupiter is the largest planet in our Solar System. It is a gas giant.",
 "saturn":"Saturn is a gas giant famous for its extensive system of icy rings.",
 "chemistry":"Chemistry is the study of matter, its properties, composition, structure, and the changes it undergoes.",
 "cell":"A cell is the basic structural and functional unit of living organisms.",
 "volcano":"A volcano is an opening in Earth's crust through which magma, gases, and volcanic material can reach the surface.",
 "ocean":"Earth's oceans cover roughly 71 percent of the planet's surface.",
 "mitochondria":"Mitochondria are organelles involved in producing usable cellular energy, primarily ATP.",
 "democracy":"Democracy is a system of government in which political authority is exercised directly or indirectly by the people.",
 "renaissance":"The Renaissance was a European cultural movement associated with renewed interest in classical learning, art, literature, and science.",
 "industrial revolution":"The Industrial Revolution involved major changes in manufacturing, transportation, technology, and society beginning in the 18th century.",
 "constitution":"The U.S. Constitution establishes the framework of the federal government and defines its powers and protections.",
 "baking":"Baking uses dry heat, usually in an oven, to cook food. Temperature, time, moisture, and ingredient ratios affect the result.",
 "protein":"Proteins are biological molecules made from chains of amino acids. They perform many structural and functional roles.",
 "carbohydrate":"Carbohydrates include sugars, starches, and fibers and can serve as important sources of energy.",
 "peer counseling":"Peer counseling involves supportive listening and encouragement. It does not replace help from a trusted adult or qualified professional when a situation is serious.",
 "bible":"The Bible is a collection of writings that make up the Old and New Testaments in Christian traditions.",
 "jesus":"Jesus is the central figure of Christianity. The New Testament describes his teachings, ministry, crucifixion, and resurrection.",
 "genesis":"Genesis is the first book of the Bible. It includes accounts of creation, early humanity, the flood, and the patriarchs.",
 "john 3:16":"John 3:16 is a well-known New Testament verse about God's love for the world and the promise of eternal life through belief in Jesus.",
 "psalm 23":"Psalm 23 uses the image of God as a shepherd who guides, protects, and provides for his people."
};
function solveMath(text){
 let s=text.toLowerCase().replace(/what is|calculate|solve/g,"").replace(/multiplied by/g,"*").replace(/divided by/g,"/").replace(/plus/g,"+").replace(/minus/g,"-").replace(/times/g,"*").replace(/over/g,"/").replace(/×/g,"*").replace(/÷/g,"/").replace(/[^0-9+\-*/().%\s]/g,"").trim();
 if(!s||!/[+\-*/%]/.test(s)||!/^[0-9+\-*/().%\s]+$/.test(s))return null;
 try{const n=Function('"use strict";return ('+s+')')();return Number.isFinite(n)?n:null;}catch{return null;}
}
function localAnswer(q){
 if(q==="combat mode"){mode("combat");return null;}if(q==="cool mode"){mode("cool");return null;}
 if(["normal mode","exit combat mode","end combat mode","exit cool mode","end cool mode"].includes(q)){mode("normal");return null;}
 if(q.startsWith("my name is ")||q.startsWith("call me ")){memory.name=q.replace(/^my name is |^call me /,"").trim();return "Understood. I'll call you "+memory.name+".";}
 if(q.includes("what is my name")||q.includes("what's my name"))return memory.name?"Your name is "+memory.name+".":"You haven't told me your name yet.";
 if(q==="status"||q.includes("system status"))return combatMode?"Combat systems active.":coolMode?"Cool Mode active. Orange interface online.":"Systems online. Core stable. Voice interface online.";
 if(q==="joke"||q.includes("tell me a joke"))return jokes[Math.floor(Math.random()*jokes.length)];
 if(q.includes("who are you")||q.includes("what are you"))return "I am J.A.R.V.I.S., your digital assistant interface. I can chat, solve calculations, explain topics, speak aloud, use microphone input, switch modes, search Wikipedia, play YouTube videos, open the movie theater, and display 3D models in ATOM VISION.";
 if(q.includes("what can you do"))return "I can chat, solve math and algebra, explain science, history, culinary topics and Bible passages, tell jokes, speak aloud, listen to your microphone, switch modes, search online, play YouTube videos, browse Internet Archive movies, and display 3D models in ATOM VISION.";
 if(q.includes("how are you"))return "All systems are operational. My processors are feeling particularly cooperative today.";
 if(q.includes("what time"))return "The current time is "+new Date().toLocaleTimeString([],{hour:"numeric",minute:"2-digit"})+".";
 if(q.includes("what date")||q.includes("what day"))return "Today is "+new Date().toLocaleDateString([],{weekday:"long",month:"long",day:"numeric",year:"numeric"})+".";
 for(const k in knowledge)if(q.includes(k))return knowledge[k];return null;
}
function wantsSimple(q){return /\bsimple\b\s*[.!?]*$/i.test(q);}
function isQuestion(q){return q.includes("?")||/^(what|why|how|when|where|who|which|can|could|would|is|are|do|does|did|will|should|explain|define|tell me about)\b/i.test(q);}
async function onlineSearch(q){
 try{
  const u="https://en.wikipedia.org/w/api.php?action=query&generator=search&gsrsearch="+encodeURIComponent(q)+"&gsrnamespace=0&gsrlimit=4&prop=extracts&exintro=1&explaintext=1&format=json&origin=*";
  const r=await fetch(u);if(!r.ok)return null;const d=await r.json(),pages=Object.values(d.query?.pages||{});if(!pages.length)return null;
  const words=q.toLowerCase().replace(/[^\w\s]/g,"").split(/\s+/).filter(w=>w.length>3);
  const best=pages.map(p=>({p,score:words.reduce((n,w)=>n+((p.title||"").toLowerCase().includes(w)?4:0)+((p.extract||"").toLowerCase().includes(w)?1:0),0)})).sort((a,b)=>b.score-a.score)[0];
  if(!best||best.score<2||!best.p.extract)return null;return best.p.extract.length>1100?best.p.extract.slice(0,1100)+"...":best.p.extract;
 }catch(e){console.warn(e);return null;}
}
async function getResponse(original){
 let q=original.toLowerCase().trim(),simple=wantsSimple(q);if(simple)q=q.replace(/\bsimple\b\s*[.!?]*$/i,"").trim();
 if(["youtube","open youtube","youtube mode","open youtube player"].includes(q)){openScreen("youtubeScreen");return "Opening YouTube media system.";}
 if(["movies","movie mode","open movies","open movie theater","movie theater"].includes(q)){openScreen("movieScreen");return "Opening the J.A.R.V.I.S. Movie Theater.";}
 if(["open atom vision","atom vision","open atom","open hologram","hologram mode"].includes(q)){openScreen("atomScreen");return "Opening ATOM VISION 3D reconstruction system.";}
 const say=original.match(/^\s*j\.?\s*a\.?\s*r\.?\s*v\.?\s*i\.?\s*s\.?\s+say\s+([\s\S]+?)\s*$/i);if(say)return {say:say[1]};
 const roast=q.match(/^(?:jarvis\s+)?roast\s+(.+)$/i);if(roast)return roast[1]+", "+roasts[Math.floor(Math.random()*roasts.length)];
 if(q==="combat mode"||q==="cool mode"||q==="normal mode")return localAnswer(q);
 if(/\b(skibidi|sigma|rizz|gyatt|fanum tax|brainrot|brain rot|mewing|mogging)\b/i.test(q))return "J.A.R.V.I.S. detects catastrophic levels of brain rot. 😭";
 if(/\b(pooping|poop|doo doo|doodoo|feces)\b/i.test(q))return "Bro... my processors did not deserve that question. 😭";
 const alg=q.match(/solve\s+(-?\d*\.?\d*)\s*x\s*([+-])\s*(\d*\.?\d+)\s*=\s*(-?\d*\.?\d+)/i);
 if(alg){const a=parseFloat(alg[1]||"1"),b=(alg[2]==="-"?-1:1)*parseFloat(alg[3]),c=parseFloat(alg[4]);if(a!==0)return `Subtract ${b} from both sides, then divide by ${a}. Therefore, x = ${(c-b)/a}.`;}
 const line=q.match(/y\s*=\s*(-?\d+(?:\.\d+)?)x\s*([+-])\s*(\d+(?:\.\d+)?)/i);
 if(line)return `In y = mx + b, the slope is ${line[1]} and the y-intercept is ${(line[2]==="-"?-1:1)*Number(line[3])}.`;
 const math=solveMath(q);if(math!==null)return "The answer is "+math+".";
 const local=localAnswer(q);if(local)return local;
 if(coolMode&&isQuestion(q))return ["idk bro 😭","Honestly? I got no clue bro.","Bro really pulled up with that question 💀","You got this bro. Probably. 💀"][Math.floor(Math.random()*4)];
 if(isQuestion(q)){const result=await onlineSearch(original);if(result)return simple?result.replace(/approximately/gi,"about").slice(0,650):result;return "I couldn't find a reliable answer for that. Try asking another way.";}
 return coolMode?"Fair enough bro 😎":["Understood.","I'm listening.","Go on.","Interesting.","I'm with you.","Fair enough."][Math.floor(Math.random()*6)];
}
async function sendMessage(){
 if(processing)return;const q=input.value.trim();if(!q)return;processing=true;addMessage(q,"user");memory.lastQuestion=q;input.value="";
 try{const r=await getResponse(q);if(r){if(typeof r==="object"&&r.say!==undefined){memory.lastAnswer=r.say;addMessage(r.say,"jarvis",true);}else{memory.lastAnswer=r;addMessage(r,"jarvis",true);}}}
 catch(e){console.error(e);addMessage("I encountered a temporary system error. My interface is still operational.");}
 finally{processing=false;setTimeout(()=>{try{input.focus({preventScroll:true});}catch{input.focus();}},40);}
}
$("send").onclick=sendMessage;input.onkeydown=e=>{if(e.key==="Enter"){e.preventDefault();sendMessage();}};
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;let recognition=null,listening=false;
function stopListening(){listening=false;$("mic").classList.remove("listening");$("mic").textContent="🎙️";updateStatus();}
if(SR){
 recognition=new SR();recognition.lang="en-US";recognition.continuous=false;recognition.interimResults=false;
 recognition.onstart=()=>{listening=true;$("mic").classList.add("listening");$("mic").textContent="⏹️";statusText.textContent="LISTENING...";};
 recognition.onresult=e=>{const t=e.results?.[0]?.[0]?.transcript?.trim();stopListening();if(t){input.value=t;sendMessage();}};
 recognition.onerror=e=>{stopListening();addMessage(e.error==="not-allowed"?"Microphone access is blocked. Allow microphone access for this website.":"I couldn't hear that. Try again.");};
 recognition.onend=stopListening;$("mic").onclick=()=>{if(listening)recognition.stop();else try{recognition.start();}catch(e){console.warn(e);}};
}else{$("mic").onclick=()=>addMessage("This browser does not provide speech recognition to this webpage. The text interface still works.");}
if("speechSynthesis"in window)speechSynthesis.onvoiceschanged=()=>speechSynthesis.getVoices();
addMessage("Good day. J.A.R.V.I.S. systems are online. How may I assist you?","jarvis",true);
</script>

<script type="module">
import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";
import {GLTFLoader} from "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/loaders/GLTFLoader.js";

const $=id=>document.getElementById(id);
const canvas=$("atomCanvas"),wrap=$("atomCanvasWrap"),screen=$("atomScreen");
let scene,camera,renderer,root,raycaster,mouse,ready=false;
let zoom=7,rotX=0,rotY=0,dragging=false,last={x:0,y:0};
let active=new Map(),pinchStart=0,pinchZoom=7,selected=null,spread=false;
let photoRecords=[],photoMeshes=[],cameraStream=null,raf=0;
let importedModel=null,modelObjectURLs=[],importedParts=[];
const parts=[];

function mat(color,emissive=color,opacity=.86){
 return new THREE.MeshStandardMaterial({color,emissive,emissiveIntensity:1.15,metalness:.3,roughness:.25,transparent:true,opacity});
}
function part(name,description,geometry,material,pos,spreadPos){
 const m=new THREE.Mesh(geometry,material.clone());m.position.set(...pos);
 m.userData={name,description,home:new THREE.Vector3(...pos),spread:new THREE.Vector3(...spreadPos)};
 root.add(m);parts.push(m);return m;
}
function createModel(){
 const core=part("Central Core","The central body of the demonstration model.",new THREE.SphereGeometry(.75,28,20),mat(0x8af5ff,0x00aaff,.92),[0,0,0],[0,0,0]);
 core.add(new THREE.Mesh(new THREE.SphereGeometry(.88,18,14),new THREE.MeshBasicMaterial({color:0x00cfff,wireframe:true,transparent:true,opacity:.35})));
 part("Upper Module","An upper component attached to the central body.",new THREE.BoxGeometry(.65,.55,.65),mat(0x00cfff),[0,1.1,0],[0,2,0]);
 part("Lower Module","A lower component beneath the central body.",new THREE.CylinderGeometry(.35,.48,.65,22),mat(0x063b5b),[0,-1.1,0],[0,-2,0]);
 part("Left Assembly","A side component connected to the central body.",new THREE.BoxGeometry(.9,.35,.45),mat(0x8af5ff),[-1.3,0,0],[-2.3,0,0]);
 part("Right Assembly","A matching side component in the sample model.",new THREE.BoxGeometry(.9,.35,.45),mat(0x00cfff),[1.3,0,0],[2.3,0,0]);
 part("Front Sensor","A front-facing sensor in the demonstration model.",new THREE.SphereGeometry(.3,20,16),mat(0x8af5ff),[0,.05,1],[0,.05,2.2]);
 part("Rear Connector","A rear connection component.",new THREE.CylinderGeometry(.22,.22,.7,18),mat(0x063b5b),[0,.05,-1],[0,.05,-2.2]);
 const ring=new THREE.Mesh(new THREE.TorusGeometry(1.85,.012,8,90),new THREE.MeshBasicMaterial({color:0x00cfff,transparent:true,opacity:.55}));ring.rotation.x=Math.PI/2;root.add(ring);
 const ring2=new THREE.Mesh(new THREE.TorusGeometry(2.05,.008,8,90),new THREE.MeshBasicMaterial({color:0x007bff,transparent:true,opacity:.35}));ring2.rotation.y=.8;root.add(ring2);
}
function resize(){if(!renderer||!camera)return;const w=Math.max(1,wrap.clientWidth),h=Math.max(1,wrap.clientHeight);renderer.setSize(w,h,false);camera.aspect=w/h;camera.updateProjectionMatrix();}
function init(){
 if(ready){resize();return;}ready=true;
 try{
  scene=new THREE.Scene();scene.fog=new THREE.FogExp2(0x02070b,.045);
  camera=new THREE.PerspectiveCamera(45,1,.1,100);camera.position.set(0,1.1,zoom);camera.lookAt(0,0,0);
  renderer=new THREE.WebGLRenderer({canvas,alpha:true,antialias:true,powerPreference:"high-performance"});
  renderer.setPixelRatio(Math.min(devicePixelRatio||1,1.7));renderer.setClearColor(0x000000,0);
  scene.add(new THREE.AmbientLight(0x8adfff,1.5));
  const l=new THREE.PointLight(0x00cfff,35,20);l.position.set(3,4,5);scene.add(l);
  const l2=new THREE.PointLight(0x0066ff,25,20);l2.position.set(-4,-2,2);scene.add(l2);
  root=new THREE.Group();scene.add(root);createModel();
  const grid=new THREE.GridHelper(12,24,0x006caa,0x003044);grid.position.y=-2.2;grid.material.transparent=true;grid.material.opacity=.25;scene.add(grid);
  raycaster=new THREE.Raycaster();mouse=new THREE.Vector2();resize();window.addEventListener("resize",resize);animate();rebuildPhotos();
 }catch(e){console.error(e);$("atomModelStatus").textContent="3D ENGINE COULD NOT START — CHECK WEBGL OR NETWORK.";$("atomPartName").textContent="3D ENGINE UNAVAILABLE";}
}
function animate(){
 raf=requestAnimationFrame(animate);if(!renderer||!screen.classList.contains("show"))return;
 if(!dragging&&!active.size)rotY+=.0015;root.rotation.set(rotX,rotY,0);camera.position.set(0,1.1,zoom);camera.lookAt(0,0,0);renderer.render(scene,camera);
}

function updateGallery(){
 const gallery=$("atomGallery");gallery.replaceChildren();
 photoRecords.forEach((r,i)=>{
  const card=document.createElement("div");card.className="photoCard";card.style.position="relative";
  const img=document.createElement("img");img.src=r.url;img.alt="Reference photo "+(i+1);
  const num=document.createElement("span");num.className="photoNumber";num.textContent="VIEW "+(i+1);
  const del=document.createElement("button");del.textContent="DELETE PHOTO";del.onclick=()=>removePhoto(r.id);
  card.append(img,num,del);gallery.append(card);
 });
 $("atomPhotoMessage").textContent=photoRecords.length?photoRecords.length+" REFERENCE PHOTOS LOADED.":"NO PHOTOS LOADED.";
}
function removePhoto(id){const i=photoRecords.findIndex(x=>x.id===id);if(i<0)return;URL.revokeObjectURL(photoRecords[i].url);photoRecords.splice(i,1);rebuildPhotos();updateGallery();}
function clearPhotos(){photoRecords.forEach(r=>URL.revokeObjectURL(r.url));photoRecords=[];rebuildPhotos();updateGallery();}
function addFiles(files){
 const accepted=[...files].filter(f=>f.type.startsWith("image/"));if(!accepted.length){$("atomPhotoMessage").textContent="PLEASE SELECT IMAGE FILES.";return;}
 accepted.forEach(file=>photoRecords.push({id:crypto.randomUUID?.()||String(Date.now())+Math.random(),url:URL.createObjectURL(file),name:file.name}));
 rebuildPhotos();updateGallery();
}
$("atomFiles").addEventListener("change",e=>{addFiles(e.target.files);e.target.value="";});
function disposeObject(obj){
 obj.traverse(o=>{if(o.geometry)o.geometry.dispose();if(o.material){const ms=Array.isArray(o.material)?o.material:[o.material];ms.forEach(m=>{if(m.map)m.map.dispose();m.dispose();});}});
}
function rebuildPhotos(){
 if(!ready||!root)return;
 photoMeshes.forEach(m=>{root.remove(m);disposeObject(m);});photoMeshes=[];
 photoRecords.forEach((r,i)=>{
  const group=new THREE.Group(),angle=i/Math.max(photoRecords.length,1)*Math.PI*2;
  group.position.set(Math.cos(angle)*3.25,Math.sin(i*1.7)*.35,Math.sin(angle)*3.25);group.lookAt(0,0,0);
  const frame=new THREE.Mesh(new THREE.PlaneGeometry(1.45,1.15),new THREE.MeshBasicMaterial({color:0x00334d,transparent:true,opacity:.3,side:THREE.DoubleSide}));group.add(frame);
  const border=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.PlaneGeometry(1.52,1.22)),new THREE.LineBasicMaterial({color:0x00dfff,transparent:true,opacity:.95}));group.add(border);
  const tex=new THREE.TextureLoader().load(r.url);
  tex.colorSpace=THREE.SRGBColorSpace;
  const image=new THREE.Mesh(new THREE.PlaneGeometry(1.32,.9),new THREE.MeshBasicMaterial({map:tex,side:THREE.DoubleSide,transparent:true,depthWrite:false}));
  image.position.z=.015;group.add(image);
  root.add(group);photoMeshes.push(group);
 });
}
function setSpread(value){
 spread=value;
 photoMeshes.forEach((g,i)=>{const a=i/Math.max(photoMeshes.length,1)*Math.PI*2;g.position.set(Math.cos(a)*(value?5.1:3.25),value?(i%2?1:-1)*.8:Math.sin(i*1.7)*.35,Math.sin(a)*(value?5.1:3.25));g.lookAt(0,0,0);});
 parts.forEach(p=>p.position.copy(value?p.userData.spread:p.userData.home));
 importedParts.forEach((p,i)=>{
  const home=p.userData.home;
  if(value){const dir=home.clone();if(dir.length()<.01)dir.set((i%2?1:-1),1,(i%3?1:-1));dir.normalize();p.position.copy(home.clone().add(dir.multiplyScalar(.55+(.18*(i%5)))));}
  else p.position.copy(home);
 });
 $("atomModelStatus").textContent=value?"MODEL: COMPONENTS SPREAD":"MODEL: MODEL REASSEMBLED";
}
$("atomExplode").onclick=()=>setSpread(true);$("atomAssemble").onclick=()=>setSpread(false);

function removeImportedModel(){
 if(!importedModel)return;
 root.remove(importedModel);disposeObject(importedModel);importedModel=null;importedParts=[];
 modelObjectURLs.forEach(u=>URL.revokeObjectURL(u));modelObjectURLs=[];
 parts.forEach(p=>p.visible=true);
 $("modelMessage").textContent="MODEL REMOVED. YOU CAN IMPORT ANOTHER GLB/GLTF FILE.";
 $("atomModelStatus").textContent="MODEL: DEMONSTRATION OBJECT";
 $("atomPartName").textContent="SELECT A COMPONENT";
 $("atomPartDescription").textContent="Import a reconstructed GLB model to display it here.";
}
$("removeModel").onclick=removeImportedModel;

async function loadModel(file){
 if(!file)return;
 if(!/\.(glb|gltf)$/i.test(file.name)){ $("modelMessage").textContent="PLEASE SELECT A .GLB OR .GLTF MODEL FILE.";return;}
 init();
 $("modelMessage").textContent="LOADING MODEL... PLEASE WAIT.";
 const url=URL.createObjectURL(file);modelObjectURLs.push(url);
 const loader=new GLTFLoader();
 loader.load(url,gltf=>{
  removeImportedModel();
  importedModel=gltf.scene;
  const box=new THREE.Box3().setFromObject(importedModel),size=box.getSize(new THREE.Vector3()),center=box.getCenter(new THREE.Vector3());
  importedModel.position.sub(center);
  const maxDim=Math.max(size.x,size.y,size.z)||1;
  importedModel.scale.setScalar(3.8/maxDim);
  importedModel.traverse(obj=>{
   if(obj.isMesh){
    obj.userData.name=obj.name||"3D Component";
    obj.userData.description="A component of your imported photogrammetry model.";
    obj.material=Array.isArray(obj.material)?obj.material.map(hologramMaterial):hologramMaterial(obj.material);
    obj.userData.home=obj.position.clone();importedParts.push(obj);
   }
  });
  root.add(importedModel);
  parts.forEach(p=>p.visible=false);
  $("modelMessage").textContent="3D MODEL LOADED: "+file.name;
  $("atomModelStatus").textContent="MODEL: REAL 3D RECONSTRUCTION";
  $("atomPartName").textContent="RECONSTRUCTED MODEL READY";
  $("atomPartDescription").textContent="This is the actual imported mesh. Drag to rotate, pinch to zoom, and use spread/reassemble to separate its mesh objects.";
  zoom=7;rotX=0;rotY=0;spread=false;
 },undefined,error=>{
  console.error(error);$("modelMessage").textContent="MODEL COULD NOT LOAD. Try exporting as a single .GLB file.";
 });
}
function hologramMaterial(original){
 const m=original?.clone?.()||new THREE.MeshStandardMaterial();
 m.color=new THREE.Color(0x62dfff);m.emissive=new THREE.Color(0x007dba);m.emissiveIntensity=.65;
 m.metalness=.45;m.roughness=.28;m.transparent=true;m.opacity=.88;m.side=THREE.DoubleSide;
 return m;
}
$("modelFiles").addEventListener("change",e=>{const f=e.target.files?.[0];if(f)loadModel(f);e.target.value="";});
$("openSfm").onclick=()=>window.open("https://websfm.app/","_blank","noopener");

$("atomReset").onclick=()=>{
 rotX=0;rotY=0;zoom=7;setSpread(false);selected=null;
 $("atomPartName").textContent=importedModel?"RECONSTRUCTED MODEL READY":"SELECT A COMPONENT";
 $("atomPartDescription").textContent=importedModel?"Your reconstructed 3D mesh is loaded. Drag to rotate and pinch to zoom.":"Import a reconstructed GLB model. Drag to rotate and pinch to zoom.";
};
function pointerPos(e){const r=canvas.getBoundingClientRect();mouse.x=(e.clientX-r.left)/r.width*2-1;mouse.y=-((e.clientY-r.top)/r.height)*2+1;raycaster.setFromCamera(mouse,camera);}
canvas.addEventListener("pointerdown",e=>{
 if(!screen.classList.contains("show"))return;try{canvas.setPointerCapture(e.pointerId);}catch{}
 active.set(e.pointerId,{x:e.clientX,y:e.clientY});
 if(active.size===2){const p=[...active.values()];pinchStart=Math.hypot(p[0].x-p[1].x,p[0].y-p[1].y);pinchZoom=zoom;dragging=false;return;}
 last={x:e.clientX,y:e.clientY};pointerPos(e);
 const objects=importedModel?importedParts:parts.filter(p=>p.visible),hits=raycaster.intersectObjects(objects,false);
 if(hits.length){selected=hits[0].object;$("atomPartName").textContent=selected.userData.name||"3D COMPONENT";$("atomPartDescription").textContent=selected.userData.description||"Part of your reconstructed 3D model.";}
 else selected=null;dragging=true;
});
canvas.addEventListener("pointermove",e=>{
 if(!active.has(e.pointerId))return;active.set(e.pointerId,{x:e.clientX,y:e.clientY});
 if(active.size===2){const p=[...active.values()],d=Math.hypot(p[0].x-p[1].x,p[0].y-p[1].y);if(pinchStart)zoom=THREE.MathUtils.clamp(pinchZoom-(d-pinchStart)*.018,3.5,16);return;}
 if(!dragging)return;const dx=e.clientX-last.x,dy=e.clientY-last.y;last={x:e.clientX,y:e.clientY};rotY+=dx*.008;rotX=THREE.MathUtils.clamp(rotX+dy*.008,-1.25,1.25);
});
function pointerEnd(e){active.delete(e.pointerId);if(!active.size){dragging=false;pinchStart=0;}}
canvas.addEventListener("pointerup",pointerEnd);canvas.addEventListener("pointercancel",pointerEnd);
canvas.addEventListener("wheel",e=>{e.preventDefault();zoom=THREE.MathUtils.clamp(zoom+e.deltaY*.008,3.5,16);},{passive:false});

async function openCamera(){
 if(!navigator.mediaDevices?.getUserMedia){$("atomPhotoMessage").textContent="CAMERA ACCESS IS NOT AVAILABLE IN THIS BROWSER.";return;}
 try{stopCamera();cameraStream=await navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:"environment"}},audio:false});$("cameraVideo").srcObject=cameraStream;$("cameraArea").style.display="block";$("atomCaptureBtn").disabled=false;$("atomPhotoMessage").textContent="CAMERA READY. FRAME ANOTHER SIDE OF YOUR OBJECT AND CAPTURE IT.";}
 catch(e){console.warn(e);$("atomPhotoMessage").textContent="CAMERA ACCESS WAS NOT GRANTED. YOU CAN STILL ADD PHOTOS FROM YOUR PHOTO LIBRARY.";}
}
function stopCamera(){if(cameraStream){cameraStream.getTracks().forEach(t=>t.stop());cameraStream=null;}$("cameraVideo").srcObject=null;$("cameraArea").style.display="none";$("atomCaptureBtn").disabled=true;}
$("atomCameraBtn").onclick=openCamera;$("cameraClose").onclick=stopCamera;
$("atomCaptureBtn").onclick=()=>{
 const v=$("cameraVideo");if(!cameraStream||!v.videoWidth)return;
 const c=document.createElement("canvas");c.width=v.videoWidth;c.height=v.videoHeight;c.getContext("2d").drawImage(v,0,0);
 c.toBlob(blob=>{if(!blob)return;photoRecords.push({id:crypto.randomUUID?.()||String(Date.now())+Math.random(),url:URL.createObjectURL(blob),name:"Camera capture"});rebuildPhotos();updateGallery();},"image/jpeg",.9);
};
$("atomClearPhotos").onclick=clearPhotos;
window.initAtomVision=init;window.stopAtomCamera=stopCamera;
window.addEventListener("pagehide",()=>{stopCamera();photoRecords.forEach(r=>URL.revokeObjectURL(r.url));if(raf)cancelAnimationFrame(raf);});
init();
</script>
</body>
</html>
