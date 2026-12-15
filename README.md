<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>ODEN: The Royal Archive of Data Privacy</title>
<meta name="claude:search" content="A nine-page scrolling website for the ODEN data privacy brand, styled as a book taken from a royal law library. Flat geometric heritage illustrations: falling bricks, jaalis, wax seal, courtyard, key, apothecary cabinet and shadow. The first page has a playable falling-brick word game. The last page has contact details.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=Press+Start+2P&display=swap">
<style>
:root{--bg:#140C0A;--red:#C8102E;--gold:#E0A83A;--cream:#F2E6CF;--terra:#C65D3A;--teal:#1E8A6E;--must:#D9A441;--chest:#7A3B1E;--mid:#0D1633;color-scheme:dark;
 box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--cream);font-family:"Playfair Display",Georgia,serif}
main{display:flex;flex-direction:column;gap:14px;padding:14px;max-width:1000px;margin:0 auto}
.pg{position:relative;min-height:100vh;padding:44px 26px 54px;display:flex;flex-direction:column;align-items:center;gap:18px}
.pg::before,.pg::after{content:"";position:absolute;border:2px solid var(--red);pointer-events:none}
.pg::before{inset:0}.pg::after{inset:7px}
h2{align-self:flex-start;margin:0;color:var(--gold);font-size:clamp(22px,5vw,38px);letter-spacing:.06em;text-transform:uppercase}
.n{position:absolute;top:18px;right:24px;font-size:12px;color:var(--must);letter-spacing:.15em}
.art{width:100%;max-width:560px;height:auto;display:block}
.tx{max-width:620px}
.tx p{margin:0 0 12px;font-size:17px;line-height:1.65}
.for{font-size:13px!important;letter-spacing:.08em;text-transform:uppercase;color:var(--must)}
.cap{margin:auto 0 0;font-style:italic;text-align:center;font-size:18px}
.mk{position:absolute;right:20px;bottom:18px;width:22px;height:22px;background:var(--gold);color:var(--bg);font-weight:700;display:flex;align-items:center;justify-content:center}
.px{font-family:"Press Start 2P","Courier New",monospace}
.g{width:100%;max-width:520px;background:#2A1710;padding:12px}
.row{display:flex;gap:12px;justify-content:center;align-items:flex-start}
.well{position:relative;background:var(--chest);padding:5px}
canvas{display:block;background:var(--mid)}
#b{height:min(48vh,440px);aspect-ratio:1/2;width:auto}
.side{width:92px;display:flex;flex-direction:column;gap:10px}
#n{width:92px;height:92px;border:3px solid var(--chest)}
.lab{font-size:7px;color:var(--teal);display:block;margin-bottom:5px}.val{font-size:11px;color:var(--gold)}
.bar{height:10px;background:var(--mid);border:2px solid var(--chest)}.bar i{display:block;height:100%;background:var(--teal);width:100%}
.ov{position:absolute;inset:5px;background:rgba(13,22,51,.92);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;padding:12px}
.ov[hidden]{display:none}.ov p{margin:0;font-style:italic;font-size:15px}
button{font-family:"Press Start 2P","Courier New",monospace;font-size:9px;cursor:pointer;border:0;background:var(--gold);color:#2A1710;padding:10px;touch-action:manipulation}
button:disabled{opacity:.4}button:focus-visible,a:focus-visible{outline:2px solid var(--cream);outline-offset:2px}
.tray{display:flex;gap:4px;justify-content:center;flex-wrap:wrap;margin:12px 0}
.tray span{width:22px;height:26px;display:flex;align-items:center;justify-content:center;font:10px "Press Start 2P",monospace;background:var(--mid);color:#33427A;border:2px solid var(--chest)}
.tray span.on{background:var(--gold);color:#2A1710;border-color:var(--gold)}
.cx{background:var(--mid);border:2px solid var(--chest);padding:10px}
.cx h3{margin:0 0 4px;font-size:10px;font-weight:400;color:var(--gold)}.cx i{display:block;font-size:12px;color:var(--terra);margin-bottom:6px}
.cx p{margin:0 0 6px;font-size:14px;line-height:1.45}.cx b{font:7px "Press Start 2P",monospace;color:var(--teal);display:block;margin:6px 0 4px}
.chips{display:flex;flex-wrap:wrap;gap:5px;margin-top:6px}.chips button{font-size:7px;padding:6px;background:var(--teal);color:var(--cream)}
.ctl,.pad{display:grid;gap:6px;margin-top:10px}.ctl{grid-template-columns:repeat(3,1fr)}.ctl button{background:var(--terra);color:var(--cream)}
.pad{grid-template-columns:repeat(5,1fr)}.pad button{font-size:15px;background:#3A2218;color:var(--gold)}
.big{font-size:clamp(26px,6vw,44px);color:var(--cream);margin:0;text-align:center}
.ct{display:flex;flex-wrap:wrap;gap:12px 36px;justify-content:center}
.ct div{min-width:220px}.ct h3{margin:0 0 6px;font-size:13px;letter-spacing:.12em;color:var(--must);text-transform:uppercase}
.ct a{display:block;color:var(--cream);font-size:17px;margin-bottom:4px;word-break:break-all}
.btn{display:inline-block;background:var(--gold);color:var(--bg)!important;padding:12px 24px;font-weight:700;text-decoration:none}
</style>
</head>
<body>
<main>
<section class="pg" id="p1"><span class="n">I / IX</span><h2>ODEN: Own Den</h2>
<svg class="art" id="sh1" role="img" aria-label="A shelf of law books with one pulled out"></svg>
<div class="g">
 <div class="row">
  <div class="well"><canvas id="b" width="300" height="600" aria-label="Game board"></canvas>
   <div class="ov" id="ov"><p id="msg">Every brick is a letter. Spell the word to unlock what it means.</p><button id="go">START</button></div></div>
  <div class="side">
   <div><span class="lab px">SCORE</span><span class="val px" id="sc">0</span></div>
   <div><span class="lab px">LEVEL</span><span class="val px" id="lv">1</span></div>
   <div><span class="lab px">DEN SHIELD</span><span class="val px" id="sp">100%</span><div class="bar"><i id="bi"></i></div></div>
   <div><span class="lab px">NEXT</span><canvas id="n" width="120" height="120"></canvas></div>
  </div>
 </div>
 <div class="tray" id="tray"></div>
 <div class="cx" aria-live="polite"><h3 class="px" id="cn">DEN CODEX</h3><i id="ci"></i><b>MEANING</b><p id="cd">Finish a word to unlock its meaning.</p><b>IN REAL LIFE</b><p id="cu">Each word shows how to use it.</p><div class="chips" id="ch"></div></div>
 <div class="ctl"><button id="un">UNDO</button><button id="rs">RESTART</button><button id="ps">PAUSE</button></div>
 <div class="pad"><button data-a="l" aria-label="Left">◀</button><button data-a="r" aria-label="Right">▶</button><button data-a="rot" aria-label="Rotate">⟳</button><button data-a="d" aria-label="Soft drop">▼</button><button data-a="h" aria-label="Hard drop">⤓</button></div>
</div>
<p class="cap">Own your den. Protect what matters.</p><div class="mk">P</div></section>

<section class="pg" id="p2"><span class="n">II / IX</span><h2>The Falling Bricks</h2>
<svg class="art" id="s2" role="img" aria-label="Falling bricks above a prepared wall"></svg>
<div class="tx"><p>Unexpected pieces fall. A breach notice, a new permission request, a changed rule: none of it arrives on your schedule. In a falling-brick game you cannot choose what drops, only how well you place it.</p>
<p>ODEN does not promise to stop the fall. It helps you build a prepared wall, row by row, that absorbs what comes. We say building bricks, not blocks, because a den is built on purpose.</p></div>
<p class="cap">Unexpected pieces fall. A prepared wall absorbs them.</p></section>

<section class="pg" id="p3"><span class="n">III / IX</span><h2>Jharokhas and Jaalis</h2>
<svg class="art" id="s3" role="img" aria-label="Three arched jaali screens"></svg>
<div class="tx"><p>A jharokha is an overhanging balcony window. A jaali is a pierced stone screen that lets light and air in while keeping prying eyes out. It is the most beautiful metaphor for consent: visible, filtered, controlled.</p>
<p>Consent works the same way. You see what is asked, you let through only what you choose, and no one looks in uninvited.</p>
<p class="for">For backgrounds of consent, notice and access-rights posts</p></div>
<p class="cap">Light enters. Eyes do not. The visual language of consent.</p></section>

<section class="pg" id="p4"><span class="n">IV / IX</span><h2>Wax Seals, Signets and Inscriptions</h2>
<svg class="art" id="s4" role="img" aria-label="A crimson wax seal stamped ODEN"></svg>
<div class="tx"><p>A seal is proof: this is mine, this was agreed, this has not been altered. A signet shows who sealed it, and an inscription records what was promised.</p>
<p>Privacy needs the same proof. Consent receipts, logs and certificates show that a choice was made and has not been tampered with.</p>
<p class="for">For evidence, consent receipts, case analysis and certificates</p></div>
<p class="cap">Proof that it is yours, agreed, and unaltered.</p></section>

<section class="pg" id="p5"><span class="n">V / IX</span><h2>The Royal Courtyard</h2>
<svg class="art" id="s5" role="img" aria-label="A courtyard with arches, tiled floor and fountain"></svg>
<div class="tx"><p>The courtyard is the safe public space: open to the sky, enclosed by arches, where people meet by invitation and not by intrusion.</p>
<p>Good privacy is not hiding. It is a shared space with clear boundaries: notice at the gate, a stated purpose, and entry only when invited.</p>
<p class="for">For posts on safe public spaces, platforms and rules of entry</p></div>
<p class="cap">Open to the sky, enclosed by arches, entered by invitation.</p></section>

<section class="pg" id="p6"><span class="n">VI / IX</span><h2>The Key</h2>
<svg class="art" id="s6" role="img" aria-label="A golden key stamped ODEN"></svg>
<div class="tx"><p>Who holds the key is the question of privacy. The key stands for control, access and trust.</p>
<p>Every privacy question comes down to who can open what, who decided that, and whether you can take the key back.</p>
<p class="for">For access, security, passwords and rights posts</p></div>
<p class="cap">Who holds the key is the question of privacy.</p></section>

<section class="pg" id="p7"><span class="n">VII / IX</span><h2>The Apothecary Cabinet</h2>
<svg class="art" id="s7" role="img" aria-label="A cabinet of small labelled drawers"></svg>
<div class="tx"><p>Hundreds of small labelled drawers: each right, duty and document has its place. The apothecary is the metaphor for order.</p>
<p>Compliance becomes manageable when every item is named, filed and easy to find, from consent to erasure to breach.</p>
<p class="for">For posts on rights, duties and documents</p></div>
<p class="cap">A place for every right, duty and document.</p></section>

<section class="pg" id="p8"><span class="n">VIII / IX</span><h2>The Shadow</h2>
<svg class="art" id="s8" role="img" aria-label="A brick casting a long shadow with hidden marks inside it"></svg>
<div class="tx"><p>A shadow shows what light reveals. It stands for hidden data, tracking and the risk you cannot see.</p>
<p>You cannot defend against what you cannot see. ODEN turns on the light, so trackers, dark patterns and breaches show up, and the wall can answer them.</p>
<p class="for">For tracking, surveillance, dark patterns and breach posts</p></div>
<p class="cap">Light reveals what hides: tracking, risk and the wall that answers it.</p></section>

<section class="pg" id="p9"><span class="n">IX / IX</span><h2>Let’s Work Together</h2>
<svg class="art" id="sh9" role="img" aria-label="A shelf of law books, the book returned"></svg>
<p class="big">Ready to collaborate?</p>
<a class="btn" href="mailto:founderoden@gmail.com">Say hello</a>
<div class="ct">
 <div><h3>Direct contact</h3><a href="mailto:founderoden@gmail.com">founderoden@gmail.com</a><a href="mailto:oden.teams@gmail.com">oden.teams@gmail.com</a></div>
 <div><h3>Follow along</h3><a href="https://www.instagram.com/data.privacy.oden?evlk=Zm9yenZodnAwNzJi" target="_blank" rel="noopener">Instagram: data.privacy.oden</a><a href="https://www.linkedin.com/in/pushpita-mitra-a2864325a/" target="_blank" rel="noopener">LinkedIn: Pushpita Mitra</a></div>
</div>
<p class="cap">© 2026 ODEN. All rights reserved.</p><div class="mk">P</div></section>
</main>
<script>
(function(){
var K={saf:'#F29A3A',terra:'#C65D3A',red:'#C8102E',teal:'#1E8A6E',must:'#D9A441',sage:'#8FB3A8',rose:'#D9487A',ol:'#7A7A3A',chest:'#7A3B1E',gold:'#E0A83A',cream:'#F2E6CF',dk:'#2A1710'};
var CS=[K.must,K.terra,K.teal,K.saf,K.sage,K.rose,K.ol];
function R(x,y,w,h,c,rx){return '<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" fill="'+c+'"'+(rx?' rx="'+rx+'"':'')+'/>'}
function H(x,y,w,h,c){return R(x,y,w,h,c)+R(x+3,y+3,Math.max(6,w*.35),Math.min(5,h*.2),'rgba(255,240,200,.38)')}
function O(x,y,r,c){return '<circle cx="'+x+'" cy="'+y+'" r="'+r+'" fill="'+c+'"/>'}
function Pm(x,y){return R(x,y,20,20,K.gold)+'<text x="'+(x+10)+'" y="'+(y+15)+'" font-size="14" font-weight="700" text-anchor="middle" fill="#2A1710" font-family="Playfair Display,Georgia,serif">P</text>'}
function S(id,vb,b){var e=document.getElementById(id);e.setAttribute('viewBox',vb);e.innerHTML=b}
function shelf(id,pull){var b='',i,h;for(i=0;i<22;i++){h=44+(i*7)%22;b+=H(6+i*18,(i==pull?58:70)-h,15,h,CS[i%7])}S(id,'0 0 410 84',b+R(0,70,410,10,K.chest))}
shelf('sh1',9);shelf('sh9',-1);
var b='',r,c;
for(r=0;r<3;r++)for(c=0;c<10;c++){if(r==0&&c==6)continue;b+=H(c*36+1,193+r*36,34,34,CS[(c+r*3)%7])}
[[108,24],[144,24],[180,24],[144,60]].forEach(function(p){b+=H(p[0]+1,p[1]+1,34,34,K.rose)});
[[252,48],[252,84],[252,120],[288,120]].forEach(function(p){b+=H(p[0]+1,p[1]+1,34,34,K.saf)});
for(r=0;r<4;r++)b+=O(234,150+r*10,3,K.gold);
S('s2','0 0 360 300',b+Pm(8,200));
var ar=function(a){return 'M'+a+',272V90A42 42 0 0 1 '+(a+84)+',90V272Z'};
b='<defs><pattern id="d" width="14" height="14" patternUnits="userSpaceOnUse"><circle cx="7" cy="7" r="3.2" fill="#3a1c10"/></pattern></defs>';
[10,130,250].forEach(function(x){b+=R(x,20,100,260,K.chest)+'<path d="'+ar(x+8)+'" fill="'+K.must+'"/><path d="'+ar(x+8)+'" fill="url(#d)"/>'});
S('s3','0 0 360 300',b+Pm(170,254));
b=R(30,30,300,240,K.cream)+R(30,148,300,2,'#d6c49b');
var pts=[];for(r=0;r<24;r++){var q=88+((r*7)%5)*4,a=r*Math.PI/12;pts.push((180+q*Math.cos(a)).toFixed(1)+','+(150+q*Math.sin(a)).toFixed(1))}
b+='<polygon points="'+pts.join(' ')+'" fill="'+K.red+'"/>'+O(180,150,66,K.gold)+O(180,150,64,K.red)+O(180,150,46,K.gold)+O(180,150,44,K.red)
 +'<text x="180" y="159" font-size="25" font-weight="700" text-anchor="middle" fill="'+K.gold+'" font-family="Playfair Display,Georgia,serif">ODEN</text>'
 +O(150,254,12,K.red)+O(210,260,8,K.red)+O(238,242,7,K.red);
S('s4','0 0 360 300',b+Pm(294,238));
b='<defs><pattern id="ck" width="40" height="40" patternUnits="userSpaceOnUse"><rect width="40" height="40" fill="'+K.must+'"/><rect width="20" height="20" fill="'+K.chest+'"/><rect x="20" y="20" width="20" height="20" fill="'+K.chest+'"/></pattern></defs>';
for(c=0;c<8;c++){var u=c*37+4,f=c%2?K.must:K.saf;b+=R(u,4,28,28,f,10)+R(u,268,28,28,f,10)+R(4,u,28,28,f,10)+R(268,u,28,28,f,10)}
b+=R(40,40,220,220,'url(#ck)')+O(150,150,62,K.sage)+O(150,150,44,K.teal);
[[80,138],[196,138],[138,198]].forEach(function(p){b+=H(p[0],p[1],24,24,K.must)});
S('s5','0 0 300 300',b+H(138,82,24,24,K.red)+Pm(140,140));
b=O(130,140,120,'rgba(224,168,58,.08)')+O(130,140,96,'rgba(224,168,58,.12)')+'<g transform="rotate(24 130 140)">'+O(130,140,56,K.must)+O(130,140,38,K.dk)
 +'<text x="130" y="146" font-size="16" font-weight="700" text-anchor="middle" fill="'+K.gold+'" font-family="Playfair Display,Georgia,serif">ODEN</text>'
 +H(176,130,170,20,K.must)+R(300,150,14,36,K.must)+R(322,150,14,26,K.must)+R(340,150,10,44,K.must)+Pm(212,130)+'</g>';
S('s6','0 0 360 300',b);
var L='CONSENT NOTICE ERASURE ACCESS BREACH RETAIN VENDOR CHILD AUDIT BOARD DPO LOGS CORRECT NOMINEE GRIEVE TRANSFER SECURITY PURPOSE PENALTY MEDIATE APPEAL RULES SDF PRINCIPAL PROCESSOR CERT-IN WITHDRAW EVIDENCE SEAL ODEN'.split(' ');
b='';L.forEach(function(t,i){var x=6+(i%6)*68,y=8+Math.floor(i/6)*56;b+=R(x,y,64,50,K.chest)+R(x+6,y+6,52,14,K.cream)
 +'<text x="'+(x+32)+'" y="'+(y+16)+'" font-size="7" font-weight="700" text-anchor="middle" fill="'+K.dk+'" font-family="Playfair Display,Georgia,serif">'+t+'</text>'+O(x+32,y+35,6,K.must)});
S('s7','0 0 420 290',b+Pm(348,34+222));
b=R(10,10,400,160,K.chest)+R(10,170,400,100,'rgba(198,93,58,.55)')+O(90,90,80,'rgba(242,154,58,.10)')+O(90,90,60,'rgba(242,154,58,.15)')+O(90,90,40,'rgba(242,154,58,.25)')+O(90,90,20,K.cream)
 +'<polygon points="190,170 392,166 392,240 192,178" fill="'+K.dk+'"/>'+O(260,200,5,'rgba(200,16,46,.5)')+O(310,190,5,'rgba(200,16,46,.5)')+O(350,214,5,'rgba(200,16,46,.5)')+H(158,138,34,34,K.must)+Pm(165,145);
S('s8','0 0 420 280',b);
/* GAME */
var C=10,Rw=20,Z=30,T=[
["CONSENT","General","Free, specific, informed and unambiguous agreement, given by a clear act, to use your personal data for a stated purpose.","Tap Allow on an app permission only if you accept why it asks. You can withdraw consent later."],
["PRINCIPAL","DPDP Act","The Data Principal is the individual the personal data is about. A parent or guardian acts for a child.","You are the Data Principal whenever a bank, school or app holds your details."],
["FIDUCIARY","DPDP Act","The Data Fiduciary decides why and how personal data is processed and is responsible for protecting it.","Send complaints and requests first to the company that collected your data."],
["PURPOSE","Principle","Personal data should be used only for the purpose stated when it was collected.","A pharmacy that took your number for delivery should not market to you without asking."],
["MINIMISE","Principle","Collect only the data actually needed for the stated purpose.","A gym form needs contact details, not your religion. Question odd fields."],
["ERASURE","DPDP Act","The right to ask for your data to be erased when it is no longer needed, unless a law requires it to be kept.","After closing a delivery account, ask the platform to delete your profile."],
["GRIEVANCE","DPDP Act","The right to have complaints answered by the fiduciary before going to the Data Protection Board.","Write to the grievance officer and keep the reference number."],
["BREACH","DPDP Act","Unauthorised access to, or loss or disclosure of, personal data. Affected people and the Board must be told.","If a company emails you about a leak, change your password and watch for fraud."],
["ENCRYPT","Security","Turning data into unreadable form with a key, so only authorised holders can read it.","Keep device encryption on so a lost phone does not expose your files."],
["ANONYMISE","Security","Irreversibly removing identifiers so data cannot be traced to a person.","Remove names and IDs before sharing statistics, then test for re-identification."],
["SAFEGUARD","DPDP Act","The duty to protect personal data with reasonable security such as encryption, access controls and backups.","Turn on two-factor login wherever it is offered."],
["PHISHING","Banking","A scam in which fraudsters impersonate trusted entities to steal OTPs, passwords or card details.","Banks never ask for your OTP or PIN. If cheated, call 1930."]];
var $=function(i){return document.getElementById(i)},cx=$('b').getContext('2d'),nx=$('n').getContext('2d');
var CL=[K.must,'#E8C170',K.terra,K.teal,'#B22A2A','#A87B2E','#D9803A'];
var SH=[[[2,1,1,1]],[[2,1],[1,1]],[[0,2,0],[1,1,1]],[[0,1,2],[1,1,0]],[[2,1,0],[0,1,1]],[[2,0,0],[1,1,1]],[[0,0,2],[1,1,1]]];
var grid,cur,nxt,nT,score,lines,level,run,paused,timer,bag=[],ti,li,un,undos,st,ov=$('ov'),go=$('go'),ps=$('ps');
var W=function(){return T[ti][0]};
function lt(n){var t=ti,l=li+n;while(l>=T[t][0].length){l-=T[t][0].length;t=(t+1)%T.length}return T[t][0][l]}
function rnd(){if(!bag.length){bag=[0,1,2,3,4,5,6];for(var i=6;i>0;i--){var j=Math.floor(Math.random()*(i+1)),t=bag[i];bag[i]=bag[j];bag[j]=t}}return bag.pop()}
function mk(t,l){return{t:t,l:l,m:SH[t].map(function(r){return r.slice()}),x:Math.floor((C-SH[t][0].length)/2),y:0}}
function ok(m,x,y){for(var r=0;r<m.length;r++)for(var c=0;c<m[r].length;c++){if(!m[r][c])continue;var X=x+c,Y=y+r;if(X<0||X>=C||Y>=Rw||(Y>=0&&grid[Y][X]))return false}return true}
function rot(m){var o=[];for(var c=0;c<m[0].length;c++){o[c]=[];for(var r=m.length-1;r>=0;r--)o[c].push(m[r][c])}return o}
function cell(g,x,y,s,col,a,ch){g.globalAlpha=a||1;g.fillStyle=col;g.fillRect(x,y,s,s);g.fillStyle='rgba(255,240,200,.38)';g.fillRect(x,y,s,3);g.fillRect(x,y,3,s);g.fillStyle='rgba(30,10,5,.35)';g.fillRect(x,y+s-3,s,3);g.fillRect(x+s-3,y,3,s);
 if(ch){g.fillStyle=K.dk;g.font='16px "Press Start 2P",monospace';g.textAlign='center';g.textBaseline='middle';g.fillText(ch,x+s/2+1,y+s/2+2)}g.globalAlpha=1}
function chh(x,y){cx.fillRect(x-14,y-18,5,18);cx.fillRect(x+9,y-18,5,18);cx.fillRect(x-18,y-23,36,5);cx.beginPath();cx.arc(x,y-23,15,Math.PI,0);cx.fill();cx.fillRect(x-1,y-46,2,10)}
function draw(){
 cx.fillStyle='#0D1633';cx.fillRect(0,0,300,600);cx.fillStyle='#17224A';
 for(var i=1;i<C;i++)cx.fillRect(i*Z,0,1,600);for(i=1;i<Rw;i++)cx.fillRect(0,i*Z,300,1);
 cx.fillStyle='#16224C';cx.fillRect(0,505,300,95);for(i=0;i<10;i++)cx.fillRect(i*30+5,493,16,12);
 [14,226].forEach(function(p){cx.fillRect(p,450,60,150);chh(p+30,438)});cx.fillRect(118,440,64,70);chh(150,440);
 var r,c,v;for(r=0;r<Rw;r++)for(c=0;c<C;c++){v=grid[r][c];if(v)cell(cx,c*Z+1,r*Z+1,Z-2,v.c,1,v.l)}
 if(cur){var gy=cur.y;while(ok(cur.m,cur.x,gy+1))gy++;
  for(r=0;r<cur.m.length;r++)for(c=0;c<cur.m[r].length;c++)if(cur.m[r][c])cell(cx,(cur.x+c)*Z+1,(gy+r)*Z+1,Z-2,CL[cur.t],.2);
  cx.shadowColor=K.gold;cx.shadowBlur=12;
  for(r=0;r<cur.m.length;r++)for(c=0;c<cur.m[r].length;c++)if(cur.m[r][c]&&cur.y+r>=0)cell(cx,(cur.x+c)*Z+1,(cur.y+r)*Z+1,Z-2,CL[cur.t],1,cur.m[r][c]===2?cur.l:'');cx.shadowBlur=0}
 nx.fillStyle='#0D1633';nx.fillRect(0,0,120,120);
 if(nxt){var m=nxt.m,s=24,ox=(120-m[0].length*s)/2,oy=(120-m.length*s)/2;for(r=0;r<m.length;r++)for(c=0;c<m[r].length;c++)if(m[r][c])cell(nx,ox+c*s+1,oy+r*s+1,s-2,CL[nxt.t])}}
function shield(){var t=Rw;for(var r=0;r<Rw;r++)if(grid[r].some(function(v){return v})){t=r;break}return Math.max(0,100-Math.round((Rw-t)*100/Rw))}
function hud(){var s=shield();$('sc').textContent=score;$('lv').textContent=level;$('sp').textContent=s+'%';$('bi').style.width=s+'%';
 var h='';for(var k=0;k<W().length;k++)h+='<span class="'+(k<li?'on':'')+'">'+W()[k]+'</span>';$('tray').innerHTML=h;
 $('un').textContent='UNDO ('+undos+')';$('un').disabled=undos<1||st.length<2;
 var ch='';un.forEach(function(i){ch+='<button data-i="'+i+'">'+T[i][0]+'</button>'});$('ch').innerHTML=ch}
function codex(i){$('cn').textContent=T[i][0];$('ci').textContent=T[i][1];$('cd').textContent=T[i][2];$('cu').textContent=T[i][3]}
function snap(){st.push({g:grid.map(function(r){return r.slice()}),sc:score,ln:lines,lv:level,ti:ti,li:li,ct:cur.t,nt:nT,un:un.slice()});if(st.length>30)st.shift()}
function spawn(){var ct=nT===null?rnd():nT;nT=rnd();cur=mk(ct,lt(0));nxt=mk(nT,lt(1));snap();if(!ok(cur.m,cur.x,cur.y))end()}
function lock(){
 for(var r=0;r<cur.m.length;r++)for(var c=0;c<cur.m[r].length;c++)if(cur.m[r][c]&&cur.y+r>=0)grid[cur.y+r][cur.x+c]={c:CL[cur.t],l:cur.m[r][c]===2?cur.l:''};
 li++;if(li>=W().length){if(un.indexOf(ti)<0)un.push(ti);codex(ti);score+=300*level;li=0;ti=(ti+1)%T.length}
 var n=0;for(r=Rw-1;r>=0;r--)if(grid[r].every(function(v){return v})){grid.splice(r,1);grid.unshift(new Array(C).fill(0));n++;r++}
 if(n){score+=[0,100,300,500,800][n]*level;lines+=n;level=1+Math.floor(lines/10);tick()}
 spawn();hud();draw()}
function step(){if(!run||paused)return;if(ok(cur.m,cur.x,cur.y+1))cur.y++;else lock();draw()}
function tick(){clearInterval(timer);timer=setInterval(step,Math.max(100,800-(level-1)*70))}
function act(a){if(!run||paused)return;
 if(a==='l'&&ok(cur.m,cur.x-1,cur.y))cur.x--;else if(a==='r'&&ok(cur.m,cur.x+1,cur.y))cur.x++;
 else if(a==='d'){if(ok(cur.m,cur.x,cur.y+1)){cur.y++;score++;hud()}else lock()}
 else if(a==='rot'){var m=rot(cur.m),k=[0,-1,1,-2,2];for(var i=0;i<5;i++)if(ok(m,cur.x+k[i],cur.y)){cur.m=m;cur.x+=k[i];break}}
 else if(a==='h'){var n=0;while(ok(cur.m,cur.x,cur.y+1)){cur.y++;n++}score+=n*2;lock();return}
 draw()}
function start(){grid=[];for(var r=0;r<Rw;r++)grid.push(new Array(C).fill(0));
 score=0;lines=0;level=1;ti=0;li=0;un=[];undos=3;st=[];nT=null;bag=[];run=true;paused=false;ps.textContent='PAUSE';
 $('cn').textContent='DEN CODEX';$('ci').textContent='';$('cd').textContent='Finish a word to unlock its meaning.';$('cu').textContent='Each word shows how to use it.';
 spawn();ov.hidden=true;tick();hud();draw()}
function end(){run=false;clearInterval(timer);$('msg').textContent='The wall reached the top. You unlocked '+un.length+(un.length==1?' word.':' words.');go.textContent='PLAY AGAIN';ov.hidden=false;hud()}
function undo(){if(undos<1||st.length<2)return;st.pop();var s=st[st.length-1];
 grid=s.g.map(function(r){return r.slice()});score=s.sc;lines=s.ln;level=s.lv;ti=s.ti;li=s.li;un=s.un.slice();nT=s.nt;
 cur=mk(s.ct,lt(0));nxt=mk(nT,lt(1));undos--;run=true;paused=false;ps.textContent='PAUSE';ov.hidden=true;tick();hud();draw()}
function pause(){if(!run)return;paused=!paused;ps.textContent=paused?'RESUME':'PAUSE';if(paused){$('msg').textContent='Paused.';go.textContent='RESUME';ov.hidden=false}else ov.hidden=true}
go.onclick=function(){if(run&&paused)pause();else start()};ps.onclick=pause;$('rs').onclick=start;$('un').onclick=undo;
$('ch').onclick=function(e){var i=e.target.getAttribute('data-i');if(i!==null)codex(+i)};
document.querySelectorAll('.pad button').forEach(function(x){x.addEventListener('pointerdown',function(e){e.preventDefault();act(x.getAttribute('data-a'))})});
document.addEventListener('keydown',function(e){if(!run||paused)return;var m={ArrowLeft:'l',ArrowRight:'r',ArrowDown:'d',ArrowUp:'rot',' ':'h'};
 if(m[e.key]){e.preventDefault();act(m[e.key])}else if(e.key==='p')pause();else if(e.key==='z')undo()});
if(window.IntersectionObserver)new IntersectionObserver(function(e){if(!e[0].isIntersecting&&run&&!paused)pause()}).observe($('b'));
grid=[];for(r=0;r<Rw;r++)grid.push(new Array(C).fill(0));
score=0;lines=0;level=1;ti=0;li=0;un=[];undos=3;st=[];nT=null;hud();draw();
if(document.fonts&&document.fonts.ready)document.fonts.ready.then(draw)
})();
</script>
</body>
</html>
