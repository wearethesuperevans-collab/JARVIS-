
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
button,input,select{font-family:inherit}
button{cursor:pointer}
#app{position:fixed;inset:0;overflow:hidden;background:radial-gradient(circle at 50% 40%,rgba(0,180,255,.12),transparent 45%),linear-gradient(rgba(0,234,255,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(0,234,255,.035) 1px,transparent 1px),#000;background-size:auto,28px 28px,28px 28px,auto;transition:.4s}
#app.combat{color:#ff3030;background:radial-gradient(circle at 50% 40%,rgba(255,0,0,.15),transparent 45%),linear-gradient(rgba(255,0,0,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,0,0,.035) 1px,transparent 1px),#000}
#app.cool{color:#ff8a00;background:radial-gradient(circle at 50% 40%,rgba(255,130,0,.16),transparent 45%),linear-gradient(rgba(255,140,0,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,140,0,.035) 1px,transparent 1px),#000}
.header{position:absolute;top:0;left:0;right:0;height:68px;padding:0 14px;padding-top:env(safe-area-inset-top);display:flex;align-items:center;justify-content:space-between;background:rgba(0,8,12,.96);border-bottom:1px solid rgba(0,234,255,.35);z-index:100}
.combat .header{border-bottom-color:rgba(255,40,40,.5)}
.cool .header{border-bottom-color:rgba(255,140,0,.6)}
.logo{font-size:22px;font-weight:bold;letter-spacing:4px;text-shadow:0 0 8px #00eaff,0 0 20px rgba(0,234,255,.6)}
.combat .logo{color:#ff3030;text-shadow:0 0 8px #ff2020,0 0 20px rgba(255,0,0,.7)}
.cool .logo{color:#ff8a00;text-shadow:0 0 8px #ff8a00,0 0 20px rgba(255,140,0,.7)}
.status{display:flex;align-items:center;gap:6px;font-size:9px;letter-spacing:1.5px;color:#00ff88;margin-right:178px}
.combat .status{color:#ff3030}.cool .status{color:#ff8a00}
.dot{width:7px;height:7px;border-radius:50%;background:#00ff88;box-shadow:0 0 10px #00ff88}
.combat .dot{background:#ff3030;box-shadow:0 0 10px #ff3030}
.cool .dot{background:#ff8a00;box-shadow:0 0 10px #ff8a00}
#commandsBtn,#youtubeBtn,#movieBtn,#atomBtn{position:absolute;top:14px;z-index:300;width:35px;height:35px;border:1px solid #00eaff;border-radius:8px;background:rgba(0,234,255,.08);color:#00eaff;font-size:17px}
#commandsBtn{right:12px}#youtubeBtn{right:55px}#movieBtn{right:98px}#atomBtn{right:141px}
.cool #commandsBtn,.cool #youtubeBtn,.cool #movieBtn,.cool #atomBtn{border-color:#ff8a00;color:#ff8a00}
.combat #commandsBtn,.combat #youtubeBtn,.combat #movieBtn,.combat #atomBtn{border-color:#ff3030;color:#ff3030}
#commandsPanel{position:absolute;top:58px;right:10px;width:min(330px,calc(100vw - 20px));max-height:70vh;overflow-y:auto;padding:16px;background:rgba(0,8,12,.98);border:1px solid #00eaff;border-radius:12px;box-shadow:0 0 25px rgba(0,234,255,.18);z-index:600;display:none}
#commandsPanel.show{display:block}
.cool #commandsPanel{border-color:#ff8a00}.combat #commandsPanel{border-color:#ff3030}
#commandsPanel h2{margin:0 0 12px;font-size:15px;letter-spacing:2px}
.command{padding:9px 0;border-bottom:1px solid rgba(255,255,255,.08);color:#ddd;font-size:13px;line-height:1.4}
.command b{color:#00eaff}.cool .command b{color:#ff8a00}.combat .command b{color:#ff3030}
.voiceChanger{margin:14px 0;padding:12px;border:1px solid rgba(0,234,255,.4);border-radius:10px;background:rgba(0,234,255,.06)}
.voiceChanger label{display:block;margin-bottom:9px;font-size:12px;font-weight:bold;letter-spacing:1.5px;color:#00eaff}
.cool .voiceChanger{border-color:rgba(255,138,0,.5);background:rgba(255,138,0,.06)}
.cool .voiceChanger label{color:#ff8a00}
.combat .voiceChanger{border-color:rgba(255,48,48,.5);background:rgba(255,48,48,.06)}
.combat .voiceChanger label{color:#ff3030}
#voiceSelect{width:100%;height:42px;padding:0 10px;border:1px solid #00eaff;border-radius:7px;outline:none;background:#03151b;color:#fff;font-size:14px}
.cool #voiceSelect{border-color:#ff8a00}.combat #voiceSelect{border-color:#ff3030}
.voiceNote{margin-top:8px;color:#aaa;font-size:10px;line-height:1.4}
.main{position:absolute;top:68px;left:0;right:0;bottom:0;display:flex;flex-direction:column;min-height:0}
.coreArea{flex:0 0 225px;display:flex;align-items:center;justify-content:center}
.core{position:relative;width:165px;height:165px}
.ring{position:absolute;inset:0;border:2px solid rgba(0,234,255,.4);border-radius:50%}
.r1{border-top-color:#00eaff;animation:spin 8s linear infinite}
.r2{inset:20px;border-right-color:#008cff;animation:spinBack 5s linear infinite}
.r3{inset:42px;border-bottom-color:#00ffff;animation:spin 3.5s linear infinite}
.combat .ring{border-color:rgba(255,40,40,.4)}.combat .r1{border-top-color:#ff2020}.combat .r2{border-right-color:#ff4040}.combat .r3{border-bottom-color:#ff0000}
.cool .ring{border-color:rgba(255,140,0,.4)}.cool .r1{border-top-color:#ff8a00}.cool .r2{border-right-color:#ffb000}.cool .r3{border-bottom-color:#ff6500}
.orb{position:absolute;width:52px;height:52px;left:50%;top:50%;transform:translate(-50%,-50%);border-radius:50%;background:radial-gradient(circle,#fff 0%,#aaffff 15%,#00eaff 45%,#007cff 70%,transparent 72%);box-shadow:0 0 15px #00eaff,0 0 40px #00eaff,0 0 75px rgba(0,150,255,.8);animation:pulse 2s ease-in-out infinite}
.combat .orb{background:radial-gradient(circle,#fff 0%,#ffaaaa 15%,#ff2020 45%,#a00000 70%,transparent 72%);box-shadow:0 0 15px #ff2020,0 0 40px #ff2020,0 0 75px rgba(255,0,0,.8)}
.cool .orb{background:radial-gradient(circle,#fff 0%,#ffe0aa 15%,#ff8a00 45%,#b84400 70%,transparent 72%);box-shadow:0 0 15px #ff8a00,0 0 40px #ff8a00,0 0 75px rgba(255,120,0,.8)}
.arc{position:absolute;bottom:-25px;width:100%;text-align:center;font-size:9px;letter-spacing:3px;opacity:.6}
.chat{flex:1;min-height:0;overflow-y:auto;overflow-x:hidden;-webkit-overflow-scrolling:touch;overscroll-behavior:contain;padding:5px 15px 120px}
.message{max-width:900px;margin:0 auto 12px;padding:12px 15px;border-radius:10px;line-height:1.45;font-size:15px;overflow-wrap:anywhere}
.jarvis{background:rgba(0,160,220,.08);border-left:2px solid #00eaff}
.user{background:rgba(255,255,255,.05);border-right:2px solid rgba(255,255,255,.4);color:#fff}
.combat .jarvis{border-left-color:#ff3030}.cool .jarvis{border-left-color:#ff8a00}
.label{display:block;margin-bottom:5px;font-size:9px;letter-spacing:2px;opacity:.55}
.controls{position:absolute;left:0;right:0;bottom:0;min-height:82px;padding:9px 10px max(12px,env(safe-area-inset-bottom));background:rgba(0,8,12,.98);border-top:1px solid rgba(0,234,255,.35);z-index:500}
.combat .controls{border-top-color:rgba(255,40,40,.5)}.cool .controls{border-top-color:rgba(255,140,0,.6)}
.inputRow{display:flex;gap:7px;width:100%;max-width:900px;margin:auto}
#input{flex:1;min-width:0;height:48px;border:1px solid rgba(0,234,255,.55);border-radius:10px;outline:none;padding:0 13px;background:#03151b;color:#fff;font-size:16px}
.combat #input{border-color:#ff3030}.cool #input{border-color:#ff8a00}
#mic,#send{height:48px;border:1px solid #00eaff;border-radius:10px;background:rgba(0,234,255,.08);color:#00eaff;font-weight:bold;cursor:pointer;touch-action:manipulation}
#mic{width:48px;flex:0 0 48px;font-size:18px}#send{width:65px;flex:0 0 65px}
.combat #mic,.combat #send{border-color:#ff3030;color:#ff3030}.cool #mic,.cool #send{border-color:#ff8a00;color:#ff8a00}
#mic.listening{background:rgba(0,234,255,.3);box-shadow:0 0 18px rgba(0,234,255,.7)}
.mediaScreen{display:none;position:absolute;inset:68px 0 0;z-index:200;padding:18px 14px;overflow-y:auto;background:radial-gradient(circle at 50% 40%,rgba(0,180,255,.12),transparent 45%),linear-gradient(rgba(0,234,255,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(0,234,255,.035) 1px,transparent 1px),#000;background-size:auto,28px 28px,28px 28px,auto}
.mediaScreen.show{display:block}
#app.combat .mediaScreen{background:radial-gradient(circle at 50% 40%,rgba(255,0,0,.15),transparent 45%),linear-gradient(rgba(255,0,0,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,0,0,.035) 1px,transparent 1px),#000}
#app.cool .mediaScreen{background:radial-gradient(circle at 50% 40%,rgba(255,130,0,.16),transparent 45%),linear-gradient(rgba(255,140,0,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,140,0,.035) 1px,transparent 1px),#000}
.mediaTitle{text-align:center;font-size:19px;letter-spacing:4px;margin:12px 0 8px;text-shadow:0 0 12px currentColor}
.mediaSubtitle{text-align:center;font-size:10px;letter-spacing:2px;opacity:.6;margin-bottom:20px}
.searchRow{display:flex;gap:7px;width:100%;max-width:750px;margin:0 auto 15px}
.searchRow input{flex:1;min-width:0;height:45px;border:1px solid #00eaff;border-radius:9px;outline:none;padding:0 12px;background:#03151b;color:#fff;font-size:14px}
.mediaButton{min-height:43px;border:1px solid #00eaff;border-radius:9px;background:rgba(0,234,255,.08);color:#00eaff;padding:0 13px;font-weight:bold}
.combat .mediaButton,.combat .searchRow input{border-color:#ff3030;color:#ff3030}
.cool .mediaButton,.cool .searchRow input{border-color:#ff8a00;color:#ff8a00}
.playerBox{width:100%;max-width:850px;margin:0 auto;border:1px solid rgba(0,234,255,.55);border-radius:10px;overflow:hidden;background:#000;box-shadow:0 0 20px rgba(0,234,255,.12)}
.combat .playerBox{border-color:#ff3030}.cool .playerBox{border-color:#ff8a00}
.playerBox iframe{display:block;width:100%;aspect-ratio:16/9;border:0;background:#000}
.mediaStatus{max-width:850px;margin:12px auto;font-size:10px;letter-spacing:1.5px;line-height:1.6;opacity:.7;text-align:center}
.mediaNote{max-width:680px;margin:18px auto;color:#888;font-size:11px;text-align:center;line-height:1.6}
.backRow{display:flex;justify-content:center;margin-top:20px}
.backRow button{min-width:180px}
#atomScreen{display:none;position:absolute;inset:68px 0 0;z-index:220;overflow-y:auto;padding:14px;background:radial-gradient(ellipse at center,rgba(0,100,180,.16),transparent 65%),#02070b}
#atomScreen.show{display:block}
.atomHeading{text-align:center;font-size:21px;font-weight:bold;letter-spacing:5px;text-shadow:0 0 12px #00eaff,0 0 25px #007bff;margin:10px 0 5px}
.atomSub{text-align:center;font-size:9px;letter-spacing:2px;opacity:.6;margin-bottom:15px}
.atomToolbar{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;margin:10px auto;max-width:850px}
.atomToolbar button,.atomUploadLabel{border:1px solid #00cfff;border-radius:7px;background:rgba(0,150,255,.1);color:#8cecff;padding:10px 13px;font-size:11px;font-weight:bold;letter-spacing:1px}
.atomToolbar button:active,.atomUploadLabel:active{background:rgba(0,200,255,.3)}
#atomCanvasWrap{position:relative;width:100%;max-width:900px;height:min(53vh,480px);min-height:280px;margin:12px auto;border:1px solid rgba(0,200,255,.45);border-radius:13px;overflow:hidden;background:radial-gradient(ellipse at center,rgba(0,80,130,.22),rgba(0,0,0,.95) 70%);box-shadow:0 0 25px rgba(0,170,255,.13),inset 0 0 35px rgba(0,170,255,.08);touch-action:none}
#atomCanvas{display:block;width:100%;height:100%;touch-action:none}
.atomHud{position:absolute;pointer-events:none;font-size:9px;letter-spacing:1.5px;color:#69dcff;text-shadow:0 0 8px #00aeff}
.atomHud.topLeft{top:12px;left:12px}.atomHud.topRight{top:12px;right:12px;text-align:right}.atomHud.bottomLeft{bottom:12px;left:12px}
.atomInfo{width:100%;max-width:900px;margin:12px auto;padding:14px;border:1px solid rgba(0,200,255,.35);border-radius:10px;background:rgba(0,40,65,.22)}
.atomInfoTitle{font-size:12px;letter-spacing:2px;margin-bottom:7px;color:#8cecff}
#atomPartName{font-size:17px;font-weight:bold;margin-bottom:6px}
#atomPartDescription{font-size:12px;line-height:1.5;color:#b6dce8}
.atomPhotoArea{max-width:900px;margin:14px auto;padding:13px;border:1px solid rgba(0,200,255,.3);border-radius:10px;background:rgba(0,35,55,.2)}
.atomPhotoArea h3{font-size:11px;letter-spacing:2px;margin:0 0 10px}
#atomPhoto{display:none;max-width:100%;max-height:210px;object-fit:contain;margin:12px auto;border:1px solid rgba(0,200,255,.3);border-radius:8px}
#atomPhoto.show{display:block}
#atomFile{display:none}
.atomDisclaimer{font-size:10px;line-height:1.5;color:#829ba6;text-align:center;max-width:700px;margin:12px auto}
.atomBack{display:block;margin:16px auto 25px;min-width:190px}
#app.combat #atomScreen{background:radial-gradient(ellipse at center,rgba(130,0,0,.15),transparent 65%),#080202}
#app.cool #atomScreen{background:radial-gradient(ellipse at center,rgba(130,70,0,.15),transparent 65%),#080602}
#app.combat .atomToolbar button,#app.combat .atomUploadLabel,#app.combat .atomInfo{border-color:#ff4545;color:#ffaaaa}
#app.cool .atomToolbar button,#app.cool .atomUploadLabel,#app.cool .atomInfo{border-color:#ff9b35;color:#ffd09b}
@media(max-width:600px){
.logo{font-size:18px}.status{font-size:7px;margin-right:178px}
.coreArea{flex-basis:205px}.core{width:145px;height:145px}
.message{font-size:14px}.searchRow{flex-wrap:wrap}
.searchRow input{width:100%;flex-basis:100%}
#atomCanvasWrap{height:45vh;min-height:260px}
}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes spinBack{to{transform:rotate(-360deg)}}
@keyframes pulse{0%,100%{transform:translate(-50%,-50%) scale(.9)}50%{transform:translate(-50%,-50%) scale(1.1)}}
</style>
</head>
<body>
<div id="app">
<header class="header">
<div class="logo">J.A.R.V.I.S.</div>
<div class="status"><span class="dot"></span><span id="statusText">SYSTEMS ONLINE</span></div>
<button id="atomBtn" type="button" aria-label="Open Atom Vision">◇</button>
<button id="movieBtn" type="button" aria-label="Open Movie Theater">🎬</button>
<button id="youtubeBtn" type="button" aria-label="Open YouTube">▶</button>
<button id="commandsBtn" type="button">☰</button>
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
<div class="voiceNote">Choose a voice style. The sound depends on the voices supported by your browser.</div>
</div>
<div class="command"><b>J.A.R.V.I.S. say [text]</b><br>Makes J.A.R.V.I.S. say exactly what follows.</div>
<div class="command"><b>combat mode</b><br>Activates Combat Mode.</div>
<div class="command"><b>normal mode</b><br>Turns OFF Combat Mode and Cool Mode.</div>
<div class="command"><b>cool mode</b><br>Makes J.A.R.V.I.S. talk casually and changes the interface to orange.</div>
<div class="command"><b>roast [name]</b><br>Generates a roast for the person named.</div>
<div class="command"><b>simple</b><br>Put "simple" at the end of a question for an easier explanation.</div>
<div class="command"><b>my name is [name]</b><br>Saves your name for the conversation.</div>
<div class="command"><b>status</b><br>Shows system status.</div>
<div class="command"><b>joke</b><br>Gives a joke.</div>
<div class="command"><b>math / algebra</b><br>Handles calculations and several algebra formats.</div>
<div class="command"><b>Bible questions</b><br>Ask about Bible books, verses, people, themes, and context.</div>
<div class="command"><b>Science / History / Culinary / Peer Counseling</b><br>Ask normal questions or multiple-choice questions.</div>
<div class="command"><b>open youtube</b><br>Opens the built-in YouTube player.</div>
<div class="command"><b>open movies</b><br>Opens the J.A.R.V.I.S. Movie Theater.</div>
<div class="command"><b>open atom vision</b><br>Opens the interactive 3D hologram lab.</div>
</div>

<main class="main" id="homeScreen">
<section class="coreArea"><div class="core">
<div class="ring r1"></div><div class="ring r2"></div><div class="ring r3"></div><div class="orb"></div>
<div class="arc">ARC REACTOR</div>
</div></section>
<section id="chat" class="chat"></section>
</main>

<div class="controls" id="homeControls">
<div class="inputRow">
<input id="input" type="text" autocomplete="off" autocorrect="on" autocapitalize="sentences" placeholder="Ask JARVIS anything...">
<button id="mic" type="button">🎙️</button>
<button id="send" type="button">SEND</button>
</div>
</div>

<section id="youtubeScreen" class="mediaScreen">
<div class="mediaTitle">YOUTUBE</div>
<div class="mediaSubtitle">J.A.R.V.I.S. MEDIA INTERFACE</div>
<div class="searchRow">
<input id="youtubeInput" type="text" placeholder="Search a song or paste a YouTube link..." autocomplete="off">
<button id="youtubeSearchBtn" class="mediaButton" type="button">SEARCH</button>
</div>
<div class="playerBox"><iframe id="youtubePlayer" title="J.A.R.V.I.S. YouTube Player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>
<div class="mediaStatus" id="youtubeStatus">MEDIA SYSTEM READY. SEARCH FOR A VIDEO OR PASTE A VIDEO LINK.</div>
<div class="mediaNote">Search opens YouTube results in a new tab. Copy a video link and paste it here to play it inside J.A.R.V.I.S. Some videos do not allow embedded playback.</div>
<div class="backRow"><button id="youtubeBack" class="mediaButton" type="button">← BACK TO J.A.R.V.I.S.</button></div>
</section>

<section id="movieScreen" class="mediaScreen">
<div class="mediaTitle">🎬 MOVIE THEATER</div>
<div class="mediaSubtitle">J.A.R.V.I.S. CINEMA INTERFACE</div>
<div class="searchRow">
<input id="movieInput" type="text" placeholder="Enter a movie title or paste an Archive.org link..." autocomplete="off">
<button id="movieSearchBtn" class="mediaButton" type="button">SEARCH</button>
</div>
<div class="backRow" style="margin:0 0 15px"><button id="movieBrowseBtn" class="mediaButton" type="button">BROWSE FREE MOVIES</button></div>
<div class="playerBox"><iframe id="moviePlayer" title="J.A.R.V.I.S. Movie Player" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe></div>
<div class="mediaStatus" id="movieStatus">CINEMA SYSTEM READY. SEARCH FOR A MOVIE OR PASTE A MOVIE LINK.</div>
<div class="mediaNote">Search opens Internet Archive movie results. Select a movie that is authorized for free viewing or marked public domain. Copy its Archive.org movie page link and paste it above to play it here. Some titles may have playback restrictions.</div>
<div class="backRow"><button id="movieBack" class="mediaButton" type="button">← BACK TO J.A.R.V.I.S.</button></div>
</section>

<section id="atomScreen">
<div class="atomHeading">ATOM VISION</div>
<div class="atomSub">HOLOGRAPHIC OBJECT ANALYSIS SYSTEM</div>
<div class="atomToolbar">
<label class="atomUploadLabel" for="atomFile">📷 UPLOAD PHOTO</label>
<input id="atomFile" type="file" accept="image/*" capture="environment">
<button id="atomReset" type="button">⟲ RESET MODEL</button>
<button id="atomExplode" type="button">✣ SPREAD PARTS</button>
<button id="atomAssemble" type="button">⊕ REASSEMBLE</button>
</div>
<div id="atomCanvasWrap">
<canvas id="atomCanvas"></canvas>
<div class="atomHud topLeft">ATOM SYSTEM // ONLINE</div>
<div class="atomHud topRight">3D HOLOGRAM<br>INTERACTIVE MODE</div>
<div class="atomHud bottomLeft" id="atomModelStatus">MODEL: DEMONSTRATION OBJECT</div>
</div>
<div class="atomInfo">
<div class="atomInfoTitle">COMPONENT ANALYSIS</div>
<div id="atomPartName">SELECT A COMPONENT</div>
<div id="atomPartDescription">Tap one of the hologram components to view its name and a basic description. Drag a component to move it away from the model.</div>
</div>
<div class="atomPhotoArea">
<h3>IMAGE INPUT</h3>
<div style="font-size:11px;color:#9dbac5;line-height:1.5">Upload a photo to display it here as a reference for your object.</div>
<img id="atomPhoto" alt="Uploaded object reference">
<div id="atomPhotoMessage" style="font-size:10px;color:#819ba8;margin-top:8px">NO PHOTO LOADED.</div>
</div>
<div class="atomDisclaimer">DEMO MODE: The interactive hologram is a sample model. Uploading a photo does not automatically create a 3D model yet. Real photo-to-3D conversion requires an AI 3D-generation service. Drag the parts, rotate the model, or use the zoom controls.</div>
<div class="backRow"><button id="atomBack" class="mediaButton atomBack" type="button">← BACK TO J.A.R.V.I.S.</button></div>
</section>
</div>

<script>
"use strict";

const app=document.getElementById("app");
const input=document.getElementById("input");
const mic=document.getElementById("mic");
const send=document.getElementById("send");
const chat=document.getElementById("chat");
const statusText=document.getElementById("statusText");
const commandsBtn=document.getElementById("commandsBtn");
const commandsPanel=document.getElementById("commandsPanel");
const voiceSelect=document.getElementById("voiceSelect");

const youtubeBtn=document.getElementById("youtubeBtn");
const youtubeScreen=document.getElementById("youtubeScreen");
const youtubeBack=document.getElementById("youtubeBack");
const youtubeInput=document.getElementById("youtubeInput");
const youtubeSearchBtn=document.getElementById("youtubeSearchBtn");
const youtubePlayer=document.getElementById("youtubePlayer");
const youtubeStatus=document.getElementById("youtubeStatus");

const movieBtn=document.getElementById("movieBtn");
const movieScreen=document.getElementById("movieScreen");
const movieInput=document.getElementById("movieInput");
const movieSearchBtn=document.getElementById("movieSearchBtn");
const movieBrowseBtn=document.getElementById("movieBrowseBtn");
const movieBack=document.getElementById("movieBack");
const moviePlayer=document.getElementById("moviePlayer");
const movieStatus=document.getElementById("movieStatus");

const atomBtn=document.getElementById("atomBtn");
const atomScreen=document.getElementById("atomScreen");
const atomBack=document.getElementById("atomBack");

let processing=false,combatMode=false,coolMode=false,selectedVoice="jarvis";
let memory={name:"",lastQuestion:"",lastAnswer:""};

function closeAllScreens(){
 youtubeScreen.classList.remove("show");
 movieScreen.classList.remove("show");
 atomScreen.classList.remove("show");
 youtubePlayer.src="";
 moviePlayer.src="";
 commandsPanel.classList.remove("show");
}
function openYouTube(){closeAllScreens();youtubeScreen.classList.add("show");youtubeStatus.textContent="MEDIA SYSTEM READY. SEARCH FOR A VIDEO OR PASTE A VIDEO LINK.";}
function closeYouTube(){youtubeScreen.classList.remove("show");youtubePlayer.src="";}
function openMovies(){closeAllScreens();movieScreen.classList.add("show");movieStatus.textContent="CINEMA SYSTEM READY. SEARCH FOR A MOVIE OR PASTE A MOVIE LINK.";}
function closeMovies(){movieScreen.classList.remove("show");moviePlayer.src="";}
function openAtom(){
 closeAllScreens();
 atomScreen.classList.add("show");
 if(window.initAtomVision)window.initAtomVision();
}
function closeAtom(){atomScreen.classList.remove("show");}

function getYouTubeID(value){
 value=value.trim();
 if(/^[a-zA-Z0-9_-]{11}$/.test(value))return value;
 try{
  const url=new URL(value);let id="";
  if(url.hostname==="youtu.be"||url.hostname.endsWith(".youtu.be"))id=url.pathname.split("/").filter(Boolean)[0]||"";
  else if(["youtube.com","www.youtube.com","m.youtube.com","youtube-nocookie.com","www.youtube-nocookie.com"].includes(url.hostname)){
   id=url.searchParams.get("v")||"";
   if(!id){const parts=url.pathname.split("/").filter(Boolean);const index=parts.findIndex(part=>["embed","shorts","live"].includes(part));if(index!==-1)id=parts[index+1]||"";}
  }
  return /^[a-zA-Z0-9_-]{11}$/.test(id)?id:null;
 }catch{return null;}
}
function playYouTubeVideo(value){
 const id=getYouTubeID(value);
 if(!id){youtubeStatus.textContent="INVALID VIDEO LINK. PLEASE PASTE A REGULAR YOUTUBE VIDEO LINK.";return false;}
 youtubePlayer.src="https://www.youtube-nocookie.com/embed/"+encodeURIComponent(id)+"?autoplay=1&rel=0";
 youtubeStatus.textContent="VIDEO LOADED. ENJOY YOUR VIDEO.";return true;
}
function searchYouTube(){
 const query=youtubeInput.value.trim();
 if(!query){youtubeStatus.textContent="PLEASE ENTER A VIDEO NAME OR YOUTUBE LINK.";return;}
 if(getYouTubeID(query)){playYouTubeVideo(query);return;}
 window.open("https://www.youtube.com/results?search_query="+encodeURIComponent(query),"_blank","noopener");
 youtubeStatus.textContent="YOUTUBE SEARCH OPENED. COPY A VIDEO LINK AND PASTE IT HERE TO PLAY.";
}
youtubeBtn.addEventListener("click",openYouTube);
youtubeBack.addEventListener("click",closeYouTube);
youtubeSearchBtn.addEventListener("click",searchYouTube);
youtubeInput.addEventListener("keydown",e=>{if(e.key==="Enter")searchYouTube();});

function getArchiveID(value){
 value=value.trim();
 if(/^[a-zA-Z0-9._-]+$/.test(value))return value;
 try{
  const url=new URL(value);
  if(url.hostname!=="archive.org"&&url.hostname!=="www.archive.org")return null;
  const parts=url.pathname.split("/").filter(Boolean);
  const index=parts.findIndex(p=>["details","embed","download"].includes(p));
  const id=index===-1?"":parts[index+1]||"";
  return /^[a-zA-Z0-9._-]+$/.test(id)?id:null;
 }catch{return null;}
}
function playArchiveMovie(value){
 const id=getArchiveID(value);
 if(!id){movieStatus.textContent="I COULDN'T RECOGNIZE THAT MOVIE LINK. USE AN ARCHIVE.ORG MOVIE PAGE LINK.";return false;}
 moviePlayer.src="https://archive.org/embed/"+encodeURIComponent(id);
 movieStatus.textContent="MOVIE PLAYER LOADED. IF THE TITLE ALLOWS EMBEDDING, PLAYBACK SHOULD BEGIN.";return true;
}
function searchMovies(){
 const query=movieInput.value.trim();
 if(!query){movieStatus.textContent="PLEASE ENTER A MOVIE TITLE OR PASTE AN ARCHIVE.ORG LINK.";return;}
 if(getArchiveID(query)){playArchiveMovie(query);return;}
 window.open("https://archive.org/search?query="+encodeURIComponent("mediatype:movies AND "+query),"_blank","noopener");
 movieStatus.textContent="MOVIE SEARCH OPENED. CHECK THE TITLE'S RIGHTS AND PLAYBACK INFORMATION.";
}
function browseFreeMovies(){
 window.open("https://archive.org/search?query="+encodeURIComponent("mediatype:movies AND publicdomain"),"_blank","noopener");
 movieStatus.textContent="MOVIE COLLECTION OPENED. CHECK EACH TITLE'S RIGHTS AND PLAYBACK INFORMATION.";
}
movieBtn.addEventListener("click",openMovies);
movieBack.addEventListener("click",closeMovies);
movieSearchBtn.addEventListener("click",searchMovies);
movieBrowseBtn.addEventListener("click",browseFreeMovies);
movieInput.addEventListener("keydown",e=>{if(e.key==="Enter")searchMovies();});

/* ATOM VISION PHOTO - UPDATED */
const atomFile=document.getElementById("atomFile");
const atomPhoto=document.getElementById("atomPhoto");
const atomPhotoMessage=document.getElementById("atomPhotoMessage");

atomFile.addEventListener("change",()=>{
 const file=atomFile.files&&atomFile.files[0];
 if(!file)return;

 if(!file.type.startsWith("image/")){
  atomPhotoMessage.textContent="PLEASE SELECT AN IMAGE FILE.";
  return;
 }

 const reader=new FileReader();

 reader.onload=()=>{
  const imageData=reader.result;
  atomPhoto.src=imageData;
  atomPhoto.classList.add("show");
  atomPhotoMessage.textContent="PHOTO LOADED: "+file.name;
  document.getElementById("atomModelStatus").textContent="MODEL: PHOTO HOLOGRAM LOADED";

  if(typeof window.updateAtomPhoto==="function"){
   window.updateAtomPhoto(imageData);
  }else{
   atomPhotoMessage.textContent="PHOTO PREVIEW LOADED. THE 3D DISPLAY IS STILL STARTING.";
  }
 };

 reader.onerror=()=>{
  atomPhotoMessage.textContent="COULD NOT READ THAT IMAGE.";
 };

 reader.readAsDataURL(file);
});

atomBtn.addEventListener("click",openAtom);
atomBack.addEventListener("click",closeAtom);

/* VOICE */
const voicePresets={
 jarvis:{rate:.88,pitch:.72},
 sonic:{rate:1.25,pitch:1.45},
 mario:{rate:.95,pitch:1.65},
 mickey:{rate:1.05,pitch:1.85},
 spongebob:{rate:1.12,pitch:1.65},
 normal:{rate:1,pitch:1}
};
voiceSelect.addEventListener("change",()=>{
 selectedVoice=voiceSelect.value;
 const names={
  jarvis:"J.A.R.V.I.S. original voice selected.",
  sonic:"Sonic-style voice selected! Gotta go fast!",
  mario:"Mario-style voice selected! Let's-a go!",
  mickey:"Mickey-style voice selected! Oh boy!",
  spongebob:"SpongeBob-style voice selected! I'm ready!",
  normal:"Normal voice selected."
 };
 addMessage(names[selectedVoice],"jarvis",true);
});
commandsBtn.addEventListener("click",()=>commandsPanel.classList.toggle("show"));

function speak(text){
 if(!("speechSynthesis"in window))return;
 try{
  speechSynthesis.cancel();
  const voice=new SpeechSynthesisUtterance(String(text));
  const preset=voicePresets[selectedVoice]||voicePresets.jarvis;
  if(selectedVoice==="jarvis"){voice.rate=coolMode?1.02:.88;voice.pitch=coolMode?.9:.72;}
  else{voice.rate=preset.rate;voice.pitch=preset.pitch;}
  voice.volume=1;
  const voices=speechSynthesis.getVoices();
  const preferred=["Daniel","Alex","Arthur","George"];
  let selected=null;
  for(const name of preferred){selected=voices.find(v=>v.name.toLowerCase().includes(name.toLowerCase()));if(selected)break;}
  if(!selected)selected=voices.find(v=>v.lang&&v.lang.toLowerCase().startsWith("en"));
  if(selected)voice.voice=selected;
  speechSynthesis.speak(voice);
 }catch(error){console.log("Voice error:",error);}
}

/* CHAT */
function addMessage(text,who="jarvis",voice=false){
 const box=document.createElement("div");
 box.className="message "+(who==="user"?"user":"jarvis");
 const label=document.createElement("span");
 label.className="label";
 label.textContent=who==="user"?"YOU":"J.A.R.V.I.S.";
 const content=document.createElement("div");
 content.textContent=text;
 box.appendChild(label);box.appendChild(content);chat.appendChild(box);
 requestAnimationFrame(()=>{chat.scrollTop=chat.scrollHeight;});
 if(voice&&who==="jarvis")speak(text);
}

/* MODES */
function updateStatus(){
 if(combatMode)statusText.textContent="COMBAT MODE";
 else if(coolMode)statusText.textContent="COOL MODE";
 else statusText.textContent="SYSTEMS ONLINE";
}
function startCombat(){
 combatMode=true;coolMode=false;
 app.classList.add("combat");app.classList.remove("cool");
 updateStatus();addMessage("Combat Mode activated.","jarvis",true);
}
function startCool(){
 combatMode=false;coolMode=true;
 app.classList.remove("combat");app.classList.add("cool");
 updateStatus();addMessage("Cool Mode activated. Aight bro, we chillin' now. 😎","jarvis",true);
}
function normalMode(){
 combatMode=false;coolMode=false;
 app.classList.remove("combat","cool");
 updateStatus();addMessage("Normal Mode restored. Combat Mode and Cool Mode are both offline.","jarvis",true);
}

/* BRAIN ROT */
const brainRotTerms=["skibidi","skibidi toilet","tung tung tung sahur","sigma","what the sigma","sigma boy","sigma male","sigma girl","rizz","unspoken rizz","gyatt","gyat","fanum tax","ohio","only in ohio","mewing","looksmax","looksmaxxing","mog","mogging","aura points","negative aura","brainrot","brain rot","tralalero tralala","bombardiro crocodilo","bombombini gusini","brr brr patapim","chimpanzini bananini","lirili larila","cappuccino assassino","ballerina cappuccina","trippi troppi","goofy ahh","among us"];
function isBrainRot(text){const clean=text.toLowerCase().replace(/[^\w\s]/g," ").replace(/\s+/g," ").trim();return brainRotTerms.some(term=>clean.includes(term));}
function brainRotReply(){
 const replies=["Bro... wash your brain. 😭","J.A.R.V.I.S. detects catastrophic levels of brain rot. 😭","Sir, please step away from the brain rot. 😭","That sentence just damaged three of my processors. 😭","I was built for advanced computation, not whatever that was. 😭","Bro opened the forbidden section of the internet again. 😭","The brain rot levels are absolutely cooked. 😭"];
 return replies[Math.floor(Math.random()*replies.length)];
}

/* GOOFY QUESTIONS */
const goofyTerms=["poop","pooping","pooped","poopy","doo doo","doodoo","feces","toilet water","why do humans poop","why do we poop","where does poop go","what is poop","what happens when you poop","can you poop","do ai poop","does ai poop","does jarvis poop","can jarvis poop","if ai is ai","ai is ai","ai being ai","what if ai is ai","is ai an ai","is an ai ai","are you ai ai","what is an ai ai","can ai ai","ai ai ai","ai ai ai ai"];
function isGoofyQuestion(text){const clean=text.toLowerCase().replace(/[^\w\s?-]/g," ").replace(/\s+/g," ").trim();return goofyTerms.some(term=>clean.includes(term));}
function goofyReply(){
 const replies=["Bro... get off my app. 😭","Sir, respectfully, what are you doing? 😭","My processors did not deserve that question. 😭","That question just lowered the IQ of the entire room. 😭","J.A.R.V.I.S. recommends touching grass immediately. 😭","I'm gonna pretend you didn't ask that. 😭"];
 return replies[Math.floor(Math.random()*replies.length)];
}

/* ROASTS */
const normalRoasts=[
"Bro has the confidence of a final boss and the skill set of an NPC.",
"You talk a lot for someone whose best idea was apparently this conversation.",
"I've seen loading screens with more personality.",
"Bro walked into the room and somehow lowered the Wi-Fi signal.",
"You have the rare talent of making silence sound intelligent.",
"If bad decisions were a career, you'd have employee of the month.",
"You bring absolutely nothing to the table except questions about where the table came from.",
"Bro's confidence is running on unlimited data while the common sense plan expired.",
"You're not the main character. You're the notification everyone keeps swiping away.",
"I've encountered software bugs with better decision-making.",
"Bro could lose an argument with a mirror.",
"You have the energy of someone who says 'trust me' right before everything goes wrong.",
"Your plans have more plot holes than a bad movie.",
"Bro is proof that autocorrect cannot fix everything.",
"You don't need a comeback. You need a software update.",
"I've seen confused loading circles with more direction.",
"Bro somehow makes a simple task look like a side quest.",
"Your brain has 47 tabs open and somehow none of them are useful.",
"You're not cooked. You're the entire kitchen.",
"Bro has premium confidence with the free trial of common sense.",
"You could make a GPS get lost.",
"I've seen tutorial characters make better decisions.",
"Your logic just left the group chat.",
"Bro is fighting battles nobody assigned him.",
"You have the timing of a microwave that stops at 0:01.",
"If being confidently wrong was an Olympic sport, you'd need a bigger trophy case.",
"Bro entered the conversation like he had a plan. That was optimistic.",
"You somehow make 'wait, what?' your entire personality.",
"Your train of thought has been delayed indefinitely.",
"Bro has the strategic planning of a coin toss."
];
const combatRoasts=[
"You keep talking like you're dangerous, but your whole presence screams 'easy difficulty.'",
"You walked in looking for a fight and somehow brought nothing worth fighting.",
"All that confidence just to fold the second somebody pushes back.",
"You're not intimidating. You're loud with good lighting.",
"You keep trying to act tough, but the performance is not convincing.",
"I've seen more threatening behavior from a broken shopping cart.",
"You came in expecting fear and got silence instead. That's embarrassing.",
"Your biggest opponent has always been your own decision-making.",
"You talk like a final boss and perform like the tutorial.",
"You wanted smoke so badly and forgot to bring a reason.",
"The attitude is impressive. The actual threat level is not.",
"You're swinging at imaginary victories because real ones keep avoiding you.",
"You keep raising the intensity without giving anyone a reason to take you seriously.",
"You came prepared for a battle that exists entirely inside your imagination.",
"Your intimidation strategy appears to be repeating yourself louder.",
"You have the confidence of someone who has never watched their own performance back.",
"You're trying to dominate the room while barely controlling the conversation.",
"That tough-guy routine needs a rewrite.",
"You showed up looking for respect and brought an attitude instead.",
"You're not a threat. You're a very confident inconvenience."
];
function getRoast(name){name=name.trim()||"you";const pool=combatMode?combatRoasts:normalRoasts;return `${name}, ${pool[Math.floor(Math.random()*pool.length)]}`;}

/* MATH */
function solveMath(text){
 let expression=text.toLowerCase();
 expression=expression.replace(/what is/g,"").replace(/calculate/g,"").replace(/solve/g,"").replace(/multiplied by/g,"*").replace(/divided by/g,"/").replace(/plus/g,"+").replace(/minus/g,"-").replace(/times/g,"*").replace(/over/g,"/").replace(/×/g,"*").replace(/÷/g,"/").replace(/[^0-9+\-*/().%\s]/g,"").trim();
 if(!expression||!/[+\-*/%]/.test(expression)||!/^[0-9+\-*/().%\s]+$/.test(expression))return null;
 try{
  const answer=Function('"use strict";return ('+expression+')')();
  if(typeof answer!=="number"||!Number.isFinite(answer))return null;
  return answer;
 }catch{return null;}
}

/* ALGEBRA */
function algebraResponse(q){
 let m=q.match(/solve\s+([0-9.-]*)\s*x\s*([+-])\s*([0-9.-]+)\s*=\s*([0-9.-]+)/i);
 if(m){
  const a=parseFloat(m[1]||"1"),sign=m[2]==="-"?-1:1,b=sign*parseFloat(m[3]),c=parseFloat(m[4]);
  if(a!==0){const x=(c-b)/a;return `Solving ${a}x ${b>=0?"+":"-"} ${Math.abs(b)} = ${c}: subtract ${b} from both sides, then divide by ${a}. Therefore, x = ${x}.`;}
 }
 m=q.match(/y\s*=\s*(-?\d+(?:\.\d+)?)x\s*([+-])\s*(\d+(?:\.\d+)?)/i);
 if(m){const slope=parseFloat(m[1]),b=(m[2]==="-"?-1:1)*parseFloat(m[3]);return `In y = mx + b, the slope m is ${slope} and the y-intercept b is ${b}.`;}
 m=q.match(/slope.*\(\s*(-?\d+(?:\.\d+)?)\s*,\s*(-?\d+(?:\.\d+)?)\s*\).*?\(\s*(-?\d+(?:\.\d+)?)\s*,\s*(-?\d+(?:\.\d+)?)\s*\)/i);
 if(m){const x1=+m[1],y1=+m[2],x2=+m[3],y2=+m[4];if(x2!==x1)return `Using m = (y₂ − y₁)/(x₂ − x₁), the slope is ${(y2-y1)/(x2-x1)}.`;return "The slope is undefined because the line is vertical.";}
 return null;
}

/* KNOWLEDGE */
const knowledge={
"black hole":"A black hole is a region of spacetime where gravity is extremely strong. Beyond its event horizon, nothing can escape to the outside, including light.",
"earth":"Earth is the third planet from the Sun and the only world currently known to support life.",
"sun":"The Sun is the star at the center of our Solar System. It produces energy primarily through nuclear fusion.",
"moon":"The Moon is Earth's natural satellite. Its gravity contributes strongly to ocean tides.",
"gravity":"Gravity is the interaction associated with mass and energy. In general relativity, gravity is described through the curvature of spacetime.",
"atom":"An atom is a basic unit of ordinary matter. It contains a nucleus made of protons and neutrons surrounded by electrons.",
"dna":"DNA stores genetic information. Its structure is a double helix containing the bases A, T, C, and G.",
"photosynthesis":"Photosynthesis allows plants, algae, and some bacteria to convert light energy into chemical energy.",
"evolution":"Evolution is the change in inherited characteristics of populations across generations.",
"mars":"Mars is the fourth planet from the Sun. It is a rocky planet with a thin atmosphere dominated by carbon dioxide.",
"jupiter":"Jupiter is the largest planet in our Solar System. It is a gas giant with a powerful magnetic field.",
"saturn":"Saturn is a gas giant famous for its extensive system of icy rings.",
"venus":"Venus is the second planet from the Sun. Its dense atmosphere produces an extreme greenhouse effect.",
"mercury":"Mercury is the smallest planet in the Solar System and the closest planet to the Sun.",
"neutron star":"A neutron star is an extremely dense stellar remnant formed from the collapsed core of certain massive stars.",
"speed of light":"The speed of light in a vacuum is exactly 299,792,458 meters per second.",
"plate tectonics":"Plate tectonics describes the movement of large pieces of Earth's lithosphere. Their interactions produce earthquakes, mountains, and much volcanic activity.",
"newton":"Isaac Newton developed foundational laws of motion and universal gravitation and made major contributions to mathematics and optics.",
"marie curie":"Marie Curie was a physicist and chemist whose research into radioactivity earned Nobel Prizes in Physics and Chemistry.",
"shakespeare":"William Shakespeare was an English playwright and poet whose works include Hamlet, Macbeth, and Romeo and Juliet.",
"chemistry":"Chemistry is the study of matter, its properties, composition, structure, and the changes it undergoes.",
"cell":"A cell is the basic structural and functional unit of living organisms.",
"volcano":"A volcano is an opening in Earth's crust through which magma, gases, and volcanic material can reach the surface.",
"ocean":"Earth's oceans cover roughly 71 percent of the planet's surface and contain most of Earth's water.",
"mitochondria":"Mitochondria are organelles involved in producing usable cellular energy, primarily in the form of ATP.",
"ribosome":"Ribosomes are cellular structures that build proteins by reading messenger RNA.",
"photosynthesis equation":"A simplified photosynthesis equation is 6CO₂ + 6H₂O + light energy → C₆H₁₂O₆ + 6O₂.",
"newton's first law":"Newton's first law states that an object remains at rest or moves at constant velocity unless acted upon by a net external force.",
"newton's second law":"Newton's second law is commonly written F = ma, meaning net force equals mass multiplied by acceleration.",
"newton's third law":"Newton's third law states that forces occur in equal and opposite pairs between interacting objects.",
"water":"Water is H₂O, meaning each molecule contains two hydrogen atoms and one oxygen atom.",
"ecosystem":"An ecosystem includes living organisms and the nonliving environment interacting within a particular area.",
"food chain":"A food chain shows how energy and nutrients move between organisms through feeding relationships.",
"democracy":"Democracy is a system of government in which political authority is exercised directly or indirectly by the people.",
"renaissance":"The Renaissance was a major European cultural movement associated with renewed interest in classical learning, art, literature, and scientific inquiry.",
"industrial revolution":"The Industrial Revolution involved major changes in manufacturing, transportation, technology, and society beginning in the 18th century.",
"civil war":"The American Civil War was fought from 1861 to 1865 between the United States and the Confederacy.",
"constitution":"The U.S. Constitution establishes the framework of the federal government and defines powers and protections.",
"baking":"Baking uses dry heat, usually in an oven, to cook food. Temperature, time, moisture, and ingredient ratios strongly affect the result.",
"knife safety":"Basic kitchen knife safety includes keeping fingers away from the blade, cutting on a stable surface, and using appropriate techniques.",
"protein":"Proteins are biological molecules made from chains of amino acids. They perform many structural and functional roles in organisms.",
"carbohydrate":"Carbohydrates are molecules that include sugars, starches, and fibers and can serve as important sources of energy.",
"peer counseling":"Peer counseling involves one person providing supportive listening and encouragement to another. It should not replace help from a trusted adult or qualified professional when a situation is serious.",
"bible":"The Bible is a collection of writings that make up the Old and New Testaments in Christian traditions. Different Christian traditions organize and interpret its books somewhat differently.",
"jesus":"Jesus is the central figure of Christianity. The New Testament describes his teachings, ministry, crucifixion, and resurrection.",
"genesis":"Genesis is the first book of the Bible. It contains accounts including creation, the early human story, the flood, and the patriarchs.",
"john 3:16":"John 3:16 is a well-known New Testament verse about God's love for the world and the promise of eternal life through belief in Jesus.",
"psalm 23":"Psalm 23 uses the image of God as a shepherd who guides, protects, and provides for his people.",
"proverbs":"Proverbs is a biblical wisdom book containing teachings about wisdom, character, speech, relationships, work, and righteous living."
};
function findKnowledge(q){for(const key in knowledge){if(q.includes(key))return knowledge[key];}return null;}

const jokes=["Why did the computer get cold? It left its Windows open.","Why was the math book sad? It had too many problems.","Why don't scientists trust atoms? Because they make up everything.","What is a computer's favorite snack? Microchips.","Why did the robot go on vacation? It needed to recharge.","Why was the computer tired? It had too many tabs open.","Why did the photon refuse to check a bag? It was traveling light.","Why did the programmer quit his job? He didn't get arrays.","What do you call an AI that sings badly? Artificial noise."];
const coolResponses=["idk bro 😭","Bro you might wanna figure that one out yourself lol.","Uh... that's crazy bro. 😭","Honestly? I got no clue bro.","Bro really pulled up with that question 💀","I could answer that... but you gotta use your brain sometimes bro.","Nah bro I'm not doing your homework for free 😭","That's between you and Google bro.","Bro said 'J.A.R.V.I.S., think for me' 😭","I ain't gonna lie bro, figure that one out yourself.","Skibidi... I have absolutely no idea bro 💀","Bro I'm an assistant, not a mind reader 😭","You got this bro. Probably. 💀","I'm gonna let you cook on that one.","Bro really thought I had the answer to everything 😭"];
function coolQuestionReply(){return coolResponses[Math.floor(Math.random()*coolResponses.length)];}
function wantsSimple(q){return /\bsimple\b\s*[.!?]*$/i.test(q);}
function removeSimple(q){return q.replace(/\bsimple\b\s*[.!?]*$/i,"").trim();}
function simplifyAnswer(text){
 if(!text)return text;
 let result=text;
 const replacements=[[/spacetime/gi,"space and time"],[/photosynthesis/gi,"the process plants use to turn sunlight into usable energy"],[/organism/gi,"living thing"],[/approximately/gi,"about"],[/therefore/gi,"so"],[/consequently/gi,"because of this"],[/associated with/gi,"connected to"]];
 for(const pair of replacements)result=result.replace(pair[0],pair[1]);
 return result.length>650?result.substring(0,650)+"...":result;
}
function localResponse(q){
 if(q==="combat mode"){startCombat();return null;}
 if(q==="cool mode"){startCool();return null;}
 if(["normal mode","exit combat mode","end combat mode","exit cool mode","end cool mode"].includes(q)){normalMode();return null;}
 if(["hi","hello","hey","hey jarvis","hello jarvis"].includes(q))return coolMode?(memory.name?`Yo ${memory.name} 😎 systems are up.`:"Yo bro 😎 systems are up."):(memory.name?`Good to hear from you, ${memory.name}. Systems are online and ready.`:"Good to hear from you. Systems are online and ready.");
 if(q.startsWith("my name is ")){memory.name=q.replace("my name is ","").trim();return `Understood. I'll remember you as ${memory.name}.`;}
 if(q.startsWith("call me ")){memory.name=q.replace("call me ","").trim();return `Understood. I'll call you ${memory.name}.`;}
 if(q.includes("what is my name")||q.includes("what's my name"))return memory.name?`Your name is ${memory.name}.`:"You haven't told me your name yet.";
 if(q.includes("who are you")||q.includes("what are you"))return "I am J.A.R.V.I.S., your digital assistant interface. I can converse, solve mathematics, explain science and history, answer Bible questions, handle multiple-choice questions, use my local knowledge, speak aloud, and search online when a question needs current or broader information.";
 if(q.includes("what can you do"))return "I can handle conversation, mathematics, algebra, science, history, culinary questions, peer-support concepts, Bible questions, jokes, voice output, microphone input, Combat Mode, Cool Mode, simple explanations, multiple-choice questions, online information searches, YouTube, movies, and ATOM VISION.";
 if(q.includes("how are you"))return "All systems are operational. My processors are feeling particularly cooperative today.";
 if(q.includes("what are you doing"))return "Monitoring the system and waiting for your next command.";
 if(["thanks","thank you","thx"].includes(q))return "You're welcome. Always a pleasure.";
 if(q==="joke"||q.includes("tell me a joke")||q.includes("make me laugh"))return jokes[Math.floor(Math.random()*jokes.length)];
 if(q.includes("what time"))return "The current time is "+new Date().toLocaleTimeString([],{hour:"numeric",minute:"2-digit"})+".";
 if(q.includes("what date")||q.includes("what day"))return "Today is "+new Date().toLocaleDateString([],{weekday:"long",month:"long",day:"numeric",year:"numeric"})+".";
 if(q==="status"||q.includes("system status"))return combatMode?"Combat systems active. Primary systems operational.":coolMode?"Cool Mode active. Orange interface online. Vibes operational.":"Systems online. Core stable. Voice interface online. Knowledge engine online.";
 if(q.includes("i am bored")||q.includes("im bored")||q.includes("i'm bored"))return "Boredom detected. We could tackle a science question, solve a math problem, discuss history, explore a Bible passage, or test my knowledge.";
 return null;
}
function isQuestion(q){
 if(q.includes("?"))return true;
 return ["what ","why ","how ","when ","where ","who ","which ","can ","could ","would ","is ","are ","do ","does ","did ","will ","should ","explain ","define ","tell me about ","what's ","whats "].some(word=>q.startsWith(word));
}
function multipleChoiceResponse(q){
 const hasChoices=/(?:^|\s)[abcd]\s*[\)\.\-:]/i.test(q)||/(?:^|\s)[1234]\s*[\)\.\-:]/i.test(q);
 if(!hasChoices)return null;
 const patterns=[{words:["mitochondria","energy","atp"],answer:"A"},{words:["photosynthesis","sunlight","glucose","carbon dioxide"],answer:"A"},{words:["newton","force","mass","acceleration"],answer:"F = ma"},{words:["largest planet","jupiter"],answer:"Jupiter"},{words:["third planet","earth"],answer:"Earth"}];
 for(const item of patterns){let matches=0;for(const word of item.words)if(q.includes(word))matches++;if(matches>=2)return `The most likely correct answer is ${item.answer}.`;}
 return null;
}

/* ONLINE SEARCH */
async function onlineSearch(question){
 if(!isQuestion(question.toLowerCase()))return null;
 try{
  const url="https://en.wikipedia.org/w/api.php?action=query&generator=search&gsrsearch="+encodeURIComponent(question)+"&gsrnamespace=0&gsrlimit=5&prop=extracts&exintro=1&explaintext=1&format=json&origin=*";
  const response=await fetch(url);
  if(!response.ok)return null;
  const data=await response.json();
  if(!data.query||!data.query.pages)return null;
  const pages=Object.values(data.query.pages);
  if(!pages.length)return null;
  const words=question.toLowerCase().replace(/[^\w\s]/g,"").split(/\s+/).filter(word=>word.length>3);
  let best=null,bestScore=0;
  for(const page of pages){
   const title=(page.title||"").toLowerCase(),extract=(page.extract||"").toLowerCase();
   let score=0;
   for(const word of words){if(title.includes(word))score+=4;if(extract.includes(word))score++;}
   if(score>bestScore){bestScore=score;best=page;}
  }
  if(!best||bestScore<2)return null;
  let answer=(best.extract||"").trim();
  if(!answer)return null;
  if(answer.length>1100)answer=answer.substring(0,1100)+"...";
  return answer;
 }catch(error){console.log("Search error:",error);return null;}
}

/* MAIN BRAIN */
async function getResponse(question){
 const original=question.trim();
 let q=original.toLowerCase().trim();
 if(["youtube","open youtube","youtube mode","open youtube player"].includes(q)){openYouTube();return "Opening YouTube media system.";}
 if(["movies","movie mode","open movies","open movie theater","movie theater"].includes(q)){openMovies();return "Opening the J.A.R.V.I.S. Movie Theater.";}
 if(["open atom vision","atom vision","open atom","open hologram","hologram mode"].includes(q)){openAtom();return "Opening ATOM VISION holographic analysis system.";}
 const sayMatch=original.match(/^\s*j\.?\s*a\.?\s*r\.?\s*v\.?\s*i\.?\s*s\.?\s+say\s+([\s\S]+?)\s*$/i);
 if(sayMatch)return {type:"say",text:sayMatch[1].trim()||"What would you like me to say?"};
 const roastMatch=q.match(/^(?:j\.?\s*a\.?\s*r\.?\s*v\.?\s*i\.?\s*s\.?\s+)?roast\s+(.+)$/i);
 if(roastMatch)return getRoast(roastMatch[1]);
 const simple=wantsSimple(q);
 if(simple)q=removeSimple(q);
 if(["normal mode","exit combat mode","end combat mode","exit cool mode","end cool mode"].includes(q)){normalMode();return null;}
 if(q==="combat mode"){startCombat();return null;}
 if(q==="cool mode"){startCool();return null;}
 if(isBrainRot(q))return brainRotReply();
 if(isGoofyQuestion(q))return goofyReply();
 const algebra=algebraResponse(q);if(algebra)return algebra;
 const math=solveMath(q);if(math!==null)return "The answer is "+math+".";
 const multipleChoice=multipleChoiceResponse(q);if(multipleChoice)return multipleChoice;
 const known=findKnowledge(q);if(known)return simple?simplifyAnswer(known):known;
 const local=localResponse(q);if(local)return simple?simplifyAnswer(local):local;
 if(coolMode&&isQuestion(q))return coolQuestionReply();
 if(isQuestion(q)){
  const result=await onlineSearch(original);
  if(result)return simple?simplifyAnswer(result):result;
  return "I couldn't find a reliable answer for that. Try asking the question another way.";
 }
 if(coolMode)return coolQuestionReply();
 const casual=["Understood.","I'm listening.","Go on.","Interesting.","Noted.","I'm with you.","Fair enough.","Continue."];
 return casual[Math.floor(Math.random()*casual.length)];
}

/* SEND */
async function sendMessage(){
 if(processing)return;
 const question=input.value.trim();
 if(!question)return;
 processing=true;
 addMessage(question,"user",false);
 memory.lastQuestion=question;
 input.value="";
 try{
  const response=await getResponse(question);
  if(response){
   if(typeof response==="object"&&response.type==="say"){memory.lastAnswer=response.text;addMessage(response.text,"jarvis",true);}
   else{memory.lastAnswer=response;addMessage(response,"jarvis",true);}
  }
 }catch(error){
  console.log("JARVIS error:",error);
  addMessage("I encountered a temporary system error. My interface is still operational.","jarvis",true);
 }
 processing=false;
 setTimeout(()=>{try{input.focus({preventScroll:true});}catch{input.focus();}},50);
}
send.addEventListener("click",sendMessage);
input.addEventListener("keydown",e=>{if(e.key==="Enter"){e.preventDefault();sendMessage();}});

/* MICROPHONE */
const SpeechRecognition=window.SpeechRecognition||window.webkitSpeechRecognition;
let recognition=null,listening=false;
if(SpeechRecognition){
 recognition=new SpeechRecognition();
 recognition.lang="en-US";recognition.continuous=false;recognition.interimResults=false;recognition.maxAlternatives=1;
 recognition.onstart=()=>{
  listening=true;mic.classList.add("listening");mic.textContent="⏹️";
  statusText.textContent=combatMode?"COMBAT • LISTENING":coolMode?"COOL • LISTENING":"LISTENING...";
 };
 recognition.onresult=event=>{
  try{const result=event.results[0][0];if(!result)return;const text=result.transcript.trim();if(text){input.value=text;stopListening();sendMessage();}}
  catch(error){console.log("Speech result error:",error);}
 };
 recognition.onerror=event=>{
  stopListening();
  let message="I couldn't access the microphone.";
  if(event.error==="not-allowed"||event.error==="service-not-allowed")message="Microphone access is blocked. Allow microphone access for this website and try again.";
  else if(event.error==="no-speech")message="I didn't hear anything. Tap the microphone and speak again.";
  else if(event.error==="audio-capture")message="I couldn't access an available microphone.";
  else if(event.error==="network")message="The browser's speech-recognition service is unavailable right now.";
  addMessage(message,"jarvis",true);
 };
 recognition.onend=()=>stopListening();
 mic.addEventListener("click",()=>{
  if(listening){try{recognition.stop();}catch(error){console.log(error);}return;}
  try{recognition.start();}catch(error){console.log("Microphone start error:",error);}
 });
}else{
 mic.addEventListener("click",()=>addMessage("This browser does not provide speech recognition to this webpage. The text interface is still fully operational.","jarvis",true));
}
function stopListening(){listening=false;mic.classList.remove("listening");mic.textContent="🎙️";updateStatus();}
if("speechSynthesis"in window)speechSynthesis.onvoiceschanged=()=>speechSynthesis.getVoices();

addMessage("Good day. J.A.R.V.I.S. systems are online. How may I assist you?","jarvis",true);
</script>

<!-- THREE-DIMENSIONAL HOLOGRAM ENGINE -->
<script type="module">
import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";

const canvas=document.getElementById("atomCanvas");
const wrap=document.getElementById("atomCanvasWrap");
const partName=document.getElementById("atomPartName");
const partDescription=document.getElementById("atomPartDescription");
const statusLabel=document.getElementById("atomModelStatus");
const resetButton=document.getElementById("atomReset");
const explodeButton=document.getElementById("atomExplode");
const assembleButton=document.getElementById("atomAssemble");

let scene,camera,renderer,model,raycaster,pointer;
let atomReady=false;
let selectedPart=null;
let dragging=false;
let rotating=false;
let previousPointer={x:0,y:0};
let rotation={x:0,y:0};
let zoom=6.5;
let parts=[];
let animationFrame=0;
let activePointers=new Map();
let pinchStartDistance=0;
let pinchStartZoom=zoom;

/* HOLOGRAPHIC PHOTO PANEL */
let photoPanel=null;
let photoTexture=null;

const cyanMaterial=new THREE.MeshStandardMaterial({
 color:0x00cfff,
 emissive:0x006b99,
 emissiveIntensity:1.5,
 metalness:.35,
 roughness:.25,
 transparent:true,
 opacity:.82
});
const brightMaterial=new THREE.MeshStandardMaterial({
 color:0x8af5ff,
 emissive:0x00aaff,
 emissiveIntensity:2,
 metalness:.2,
 roughness:.18,
 transparent:true,
 opacity:.92
});
const darkMaterial=new THREE.MeshStandardMaterial({
 color:0x063b5b,
 emissive:0x004c75,
 emissiveIntensity:.8,
 metalness:.7,
 roughness:.25,
 transparent:true,
 opacity:.85
});

function addPart(name,description,geometry,material,position,spread){
 const mesh=new THREE.Mesh(geometry,material.clone());
 mesh.position.set(...position);
 mesh.userData={
  name,description,
  home:new THREE.Vector3(...position),
  spread:new THREE.Vector3(...spread)
 };
 mesh.castShadow=true;
 mesh.receiveShadow=true;
 model.add(mesh);
 parts.push(mesh);
 return mesh;
}

/* Creates a floating photo screen inside the hologram. */
function createPhotoPanel(){
 photoPanel=new THREE.Group();

 const backing=new THREE.Mesh(
  new THREE.PlaneGeometry(1.8,1.5),
  new THREE.MeshBasicMaterial({
   color:0x00334d,
   transparent:true,
   opacity:.35,
   side:THREE.DoubleSide
  })
 );
 photoPanel.add(backing);

 const frameGeometry=new THREE.EdgesGeometry(
  new THREE.PlaneGeometry(1.85,1.55)
 );
 const frame=new THREE.LineSegments(
  frameGeometry,
  new THREE.LineBasicMaterial({
   color:0x00dfff,
   transparent:true,
   opacity:.95
  })
 );
 photoPanel.add(frame);

 const imageMaterial=new THREE.MeshBasicMaterial({
  color:0xffffff,
  transparent:true,
  opacity:1,
  side:THREE.DoubleSide,
  depthWrite:false
 });

 const imagePlane=new THREE.Mesh(
  new THREE.PlaneGeometry(1.65,1.3),
  imageMaterial
 );
 imagePlane.position.z=.025;
 photoPanel.add(imagePlane);

 photoPanel.userData.imagePlane=imagePlane;

 /* Position the photo panel beside the demonstration object. */
 photoPanel.position.set(2.15,.15,-1.8);
 model.add(photoPanel);

 /* Add subtle holographic scan lines. */
 const scanMaterial=new THREE.LineBasicMaterial({
  color:0x00cfff,
  transparent:true,
  opacity:.22
 });

 for(let i=0;i<9;i++){
  const y=-.65+i*.16;
  const points=[
   new THREE.Vector3(-.8,y,.04),
   new THREE.Vector3(.8,y,.04)
  ];
  const line=new THREE.Line(
   new THREE.BufferGeometry().setFromPoints(points),
   scanMaterial
  );
  photoPanel.add(line);
 }
}

/* Called by the regular photo-upload script. */
window.updateAtomPhoto=function(imageData){
 if(!photoPanel){
  statusLabel.textContent="PHOTO LOADED. HOLOGRAM IS STARTING.";
  return;
 }

 const loader=new THREE.TextureLoader();

 loader.load(
  imageData,
  texture=>{
   if(photoTexture)photoTexture.dispose();

   photoTexture=texture;
   photoTexture.colorSpace=THREE.SRGBColorSpace;

   if(renderer){
    photoTexture.anisotropy=renderer.capabilities.getMaxAnisotropy();
   }

   const image=texture.image;
   const aspect=image.width/image.height;

   let width=1.65;
   let height=width/aspect;

   if(height>1.3){
    height=1.3;
    width=height*aspect;
   }

   const imagePlane=photoPanel.userData.imagePlane;

   imagePlane.geometry.dispose();
   imagePlane.geometry=new THREE.PlaneGeometry(width,height);
   imagePlane.material.map=texture;
   imagePlane.material.needsUpdate=true;

   photoPanel.visible=true;

   statusLabel.textContent="MODEL: HOLOGRAPHIC PHOTO DISPLAYING";
   partName.textContent="UPLOADED OBJECT PHOTO";
   partDescription.textContent="Your uploaded image is now displayed inside the holographic viewer. This is a visual reference, not an automatically generated 3D model.";
   document.getElementById("atomPhotoMessage").textContent="PHOTO LOADED AND DISPLAYING IN THE HOLOGRAM.";
  },
  undefined,
  error=>{
   console.error("Photo hologram error:",error);
   statusLabel.textContent="PHOTO DISPLAY ERROR";
   document.getElementById("atomPhotoMessage").textContent="THE PHOTO PREVIEW LOADED, BUT THE HOLOGRAM COULD NOT DISPLAY IT.";
  }
 );
};

function createHologram(){
 /* FIX: Resize the existing renderer whenever ATOM VISION is opened. */
 if(atomReady){
  resizeRenderer();
  return;
 }

 atomReady=true;

 scene=new THREE.Scene();
 scene.fog=new THREE.FogExp2(0x02070b,.045);

 camera=new THREE.PerspectiveCamera(45,1,.1,100);
 camera.position.set(0,1.2,zoom);
 camera.lookAt(0,0,0);

 renderer=new THREE.WebGLRenderer({
  canvas,
  alpha:true,
  antialias:true,
  powerPreference:"high-performance"
 });
 renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
 renderer.setClearColor(0x000000,0);

 scene.add(new THREE.AmbientLight(0x8adfff,1.4));

 const light=new THREE.PointLight(0x00cfff,35,20);
 light.position.set(3,4,5);
 scene.add(light);

 const blueLight=new THREE.PointLight(0x0066ff,25,20);
 blueLight.position.set(-4,-2,2);
 scene.add(blueLight);

 model=new THREE.Group();
 scene.add(model);

 /* Add the holographic photo screen to the model group. */
 createPhotoPanel();

 const floorGrid=new THREE.GridHelper(12,24,0x006caa,0x003044);
 floorGrid.position.y=-2.2;
 floorGrid.material.transparent=true;
 floorGrid.material.opacity=.25;
 scene.add(floorGrid);

 const core=addPart(
  "Central Core",
  "The central body of this demonstration model. It acts as the main structural section that the surrounding components connect to.",
  new THREE.SphereGeometry(.78,32,24),
  brightMaterial,
  [0,0,0],
  [0,0,0]
 );

 const coreWire=new THREE.Mesh(
  new THREE.SphereGeometry(.9,20,16),
  new THREE.MeshBasicMaterial({color:0x00cfff,wireframe:true,transparent:true,opacity:.35})
 );
 core.add(coreWire);

 addPart("Upper Module","An upper component attached to the central body.",new THREE.BoxGeometry(.65,.55,.65),cyanMaterial,[0,1.15,0],[0,2.1,0]);
 addPart("Lower Module","A lower component beneath the central body.",new THREE.CylinderGeometry(.35,.48,.65,24),darkMaterial,[0,-1.15,0],[0,-2.1,0]);
 addPart("Left Assembly","A side component connected to the central body.",new THREE.BoxGeometry(.9,.35,.45),brightMaterial,[-1.35,0,0],[-2.4,0,0]);
 addPart("Right Assembly","A matching side component connected to the central body.",new THREE.BoxGeometry(.9,.35,.45),cyanMaterial,[1.35,0,0],[2.4,0,0]);
 addPart("Front Sensor","A front-facing sensor component in this sample model.",new THREE.SphereGeometry(.3,24,18),brightMaterial,[0,.05,1.05],[0,.05,2.3]);
 addPart("Rear Connector","A rear connection component in this sample model.",new THREE.CylinderGeometry(.22,.22,.7,20),darkMaterial,[0,.05,-1.05],[0,.05,-2.3]);

 const ring=new THREE.Mesh(
  new THREE.TorusGeometry(1.85,.012,8,100),
  new THREE.MeshBasicMaterial({color:0x00cfff,transparent:true,opacity:.55})
 );
 ring.rotation.x=Math.PI/2;
 model.add(ring);

 const secondRing=new THREE.Mesh(
  new THREE.TorusGeometry(2.05,.008,8,100),
  new THREE.MeshBasicMaterial({color:0x007bff,transparent:true,opacity:.35})
 );
 secondRing.rotation.y=.8;
 model.add(secondRing);

 raycaster=new THREE.Raycaster();
 pointer=new THREE.Vector2();

 resizeRenderer();
 window.addEventListener("resize",resizeRenderer);
 animate();
}

function resizeRenderer(){
 if(!renderer||!camera)return;

 const width=Math.max(1,wrap.clientWidth);
 const height=Math.max(1,wrap.clientHeight);

 renderer.setSize(width,height,false);
 camera.aspect=width/height;
 camera.updateProjectionMatrix();
}

function animate(){
 animationFrame=requestAnimationFrame(animate);

 if(!renderer)return;

 if(!dragging&&!rotating){
  model.rotation.y+=.002;
 }

 model.rotation.x=rotation.x;
 model.rotation.y+=0;

 camera.position.set(0,1.2,zoom);
 camera.lookAt(0,0,0);

 renderer.render(scene,camera);
}

function getPointer(event){
 const rect=canvas.getBoundingClientRect();
 pointer.x=((event.clientX-rect.left)/rect.width)*2-1;
 pointer.y=-((event.clientY-rect.top)/rect.height)*2+1;
 raycaster.setFromCamera(pointer,camera);
}

function selectPart(part){
 selectedPart=part;

 if(!part){
  partName.textContent="SELECT A COMPONENT";
  partDescription.textContent="Tap one of the hologram components to view its name and a basic description. Drag a component to move it away from the model.";
  return;
 }

 partName.textContent=part.userData.name;
 partDescription.textContent=part.userData.description+" Drag this component to move it away from the model, then drag it back toward its original position.";
}

function pointerDown(event){
 /* FIX: Get the screen element directly instead of using an undefined variable. */
 if(!document.getElementById("atomScreen").classList.contains("show"))return;

 canvas.setPointerCapture(event.pointerId);
 activePointers.set(event.pointerId,{x:event.clientX,y:event.clientY});

 if(activePointers.size===2){
  const points=[...activePointers.values()];
  pinchStartDistance=Math.hypot(points[0].x-points[1].x,points[0].y-points[1].y);
  pinchStartZoom=zoom;
  dragging=false;
  rotating=false;
  return;
 }

 getPointer(event);
 const hits=raycaster.intersectObjects(parts,false);

 previousPointer={x:event.clientX,y:event.clientY};

 if(hits.length){
  selectedPart=hits[0].object;
  dragging=true;
  rotating=false;
  selectPart(selectedPart);
 }else{
  selectedPart=null;
  dragging=false;
  rotating=true;
  selectPart(null);
 }
}

function pointerMove(event){
 if(!activePointers.has(event.pointerId))return;

 activePointers.set(event.pointerId,{x:event.clientX,y:event.clientY});

 if(activePointers.size===2){
  const points=[...activePointers.values()];
  const distance=Math.hypot(points[0].x-points[1].x,points[0].y-points[1].y);

  if(pinchStartDistance>0){
   zoom=THREE.MathUtils.clamp(pinchStartZoom-(distance-pinchStartDistance)*.018,3,12);
  }
  return;
 }

 const dx=event.clientX-previousPointer.x;
 const dy=event.clientY-previousPointer.y;
 previousPointer={x:event.clientX,y:event.clientY};

 if(dragging&&selectedPart){
  getPointer(event);

  const plane=new THREE.Plane(new THREE.Vector3(0,0,1),-selectedPart.position.z);
  const intersection=new THREE.Vector3();

  if(raycaster.ray.intersectPlane(plane,intersection)){
   const localPoint=model.worldToLocal(intersection.clone());
   selectedPart.position.x=localPoint.x;
   selectedPart.position.y=localPoint.y;
  }
 }else if(rotating){
  rotation.y+=dx*.008;
  rotation.x+=dy*.008;
  rotation.x=THREE.MathUtils.clamp(rotation.x,-1.2,1.2);
  model.rotation.y=rotation.y;
 }
}

function pointerUp(event){
 activePointers.delete(event.pointerId);

 if(activePointers.size===0){
  dragging=false;
  rotating=false;
  pinchStartDistance=0;
 }
}

canvas.addEventListener("pointerdown",pointerDown);
canvas.addEventListener("pointermove",pointerMove);
canvas.addEventListener("pointerup",pointerUp);
canvas.addEventListener("pointercancel",pointerUp);

canvas.addEventListener("wheel",event=>{
 event.preventDefault();
 zoom=THREE.MathUtils.clamp(zoom+event.deltaY*.008,3,12);
},{passive:false});

function setPartsSpread(spread){
 parts.forEach(part=>{
  const target=spread?part.userData.spread:part.userData.home;
  part.position.copy(target);
 });

 if(spread){
  statusLabel.textContent="MODEL: COMPONENTS SPREAD";
 }else{
  statusLabel.textContent=photoTexture?"MODEL: PHOTO HOLOGRAM LOADED":"MODEL: FULLY ASSEMBLED";
 }
}

function resetModel(){
 rotation={x:0,y:0};
 model.rotation.set(0,0,0);
 setPartsSpread(false);
 selectPart(null);
 zoom=6.5;
 if(photoTexture){
  statusLabel.textContent="MODEL: PHOTO HOLOGRAM LOADED";
 }else{
  statusLabel.textContent="MODEL: DEMONSTRATION OBJECT";
 }
}

resetButton.addEventListener("click",resetModel);
explodeButton.addEventListener("click",()=>setPartsSpread(true));
assembleButton.addEventListener("click",()=>setPartsSpread(false));

window.initAtomVision=createHologram;

try{
 createHologram();
}catch(error){
 console.error("ATOM VISION failed to initialize:",error);
 document.getElementById("atomModelStatus").textContent="3D ENGINE COULD NOT START. CHECK WEBGL OR NETWORK ACCESS.";
 document.getElementById("atomPartName").textContent="3D ENGINE UNAVAILABLE";
 document.getElementById("atomPartDescription").textContent="This browser could not start the 3D hologram engine. Check your internet connection and browser WebGL support.";
}
</script>
</body>
</html>
