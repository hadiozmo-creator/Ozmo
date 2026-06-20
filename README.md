<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
<title>محاسب — ماشین حساب صوتی فارسی</title>
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="محاسب">
<meta name="theme-color" content="#0e0f12">
<link rel="apple-touch-icon" id="appleTouchIcon">
<script>
(function(){
  // Generate icon canvas
  var c=document.createElement('canvas');
  c.width=192;c.height=192;
  var ctx=c.getContext('2d');
  // Background
  var bg=ctx.createLinearGradient(0,0,192,192);
  bg.addColorStop(0,'#1b1e25');bg.addColorStop(1,'#0c0d10');
  ctx.fillStyle=bg;
  ctx.roundRect(0,0,192,192,36);ctx.fill();
  // Orange circle
  var cg=ctx.createLinearGradient(60,60,132,132);
  cg.addColorStop(0,'#e8654a');cg.addColorStop(1,'#c47a1f');
  ctx.fillStyle=cg;
  ctx.beginPath();ctx.arc(96,96,52,0,Math.PI*2);ctx.fill();
  // Mic icon white
  ctx.fillStyle='#fff';
  // mic body
  ctx.beginPath();
  ctx.roundRect(83,62,26,36,13);ctx.fill();
  // mic stand
  ctx.strokeStyle='#fff';ctx.lineWidth=5;ctx.lineCap='round';
  ctx.beginPath();ctx.arc(96,98,20,Math.PI,0,false);ctx.stroke();
  ctx.beginPath();ctx.moveTo(96,118);ctx.lineTo(96,128);ctx.stroke();
  ctx.beginPath();ctx.moveTo(82,128);ctx.lineTo(110,128);ctx.stroke();

  var iconData=c.toDataURL('image/png');
  document.getElementById('appleTouchIcon').href=iconData;

  // PWA manifest
  var manifest={
    name:'محاسب',short_name:'محاسب',
    start_url:'.',display:'standalone',
    background_color:'#0e0f12',theme_color:'#0e0f12',
    icons:[
      {src:iconData,sizes:'192x192',type:'image/png'},
      {src:iconData,sizes:'512x512',type:'image/png'}
    ]
  };
  var blob=new Blob([JSON.stringify(manifest)],{type:'application/json'});
  var url=URL.createObjectURL(blob);
  var link=document.createElement('link');
  link.rel='manifest';link.href=url;
  document.head.appendChild(link);
})();
</script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&family=Sahel:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-deep:#0c0d10;
    --panel:#15171c;
    --panel-2:#1b1e25;
    --line:#262a33;
    --line-soft:#1e2128;
    --amber:#f0a23c;
    --amber-deep:#c47a1f;
    --teal:#33c2a0;
    --teal-deep:#1e8a70;
    --coral:#e8654a;
    --ink:#f3f1ec;
    --ink-dim:#9a9ca5;
    --ink-faint:#5d6068;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;}
  body{
    min-height:100vh;
    background:
      radial-gradient(circle at 18% -10%, rgba(240,162,60,0.10), transparent 45%),
      radial-gradient(circle at 90% 110%, rgba(51,194,160,0.08), transparent 45%),
      var(--bg-deep);
    color:var(--ink);
    font-family:'Vazirmatn','Sahel',Tahoma,sans-serif;
    display:flex;
    flex-direction:column;
    align-items:center;
    padding:22px 16px 36px;
  }
  .shell{
    width:100%;
    max-width:400px;
    display:flex;
    flex-direction:column;
    gap:16px;
  }
  .brandrow{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    padding:0 4px;
  }
  .brand{
    font-size:14px;
    font-weight:700;
    color:var(--ink-dim);
    letter-spacing:.5px;
  }
  .brand b{color:var(--amber);font-weight:800;}
  .mode-tag{
    font-size:11px;
    color:var(--ink-faint);
    border:1px solid var(--line);
    border-radius:20px;
    padding:3px 10px;
  }

  .screen{
    position:relative;
    background:linear-gradient(165deg, var(--panel-2), var(--panel));
    border:1px solid var(--line);
    border-radius:22px;
    padding:22px 22px 20px;
    overflow:hidden;
    box-shadow: inset 0 1px 0 rgba(255,255,255,0.03);
  }
  .screen::before{
    content:'';
    position:absolute;
    inset:0;
    background:
      repeating-linear-gradient(
        180deg,
        rgba(255,255,255,0.012) 0px,
        rgba(255,255,255,0.012) 1px,
        transparent 1px,
        transparent 3px
      );
    pointer-events:none;
  }
  .heard{
    position:relative;
    font-size:12.5px;
    color:var(--teal);
    min-height:16px;
    margin-bottom:8px;
    direction:rtl;
    word-break:break-word;
    opacity:.9;
  }
  .heard.idle{ color:var(--ink-faint); }
  .expr{
    position:relative;
    font-size:16px;
    color:var(--ink-dim);
    min-height:22px;
    direction:ltr;
    text-align:right;
    word-break:break-all;
    font-weight:500;
  }
  .result-row{
    position:relative;
    display:flex;
    align-items:flex-end;
    justify-content:flex-end;
    gap:4px;
    margin-top:4px;
  }
  .result{
    font-size:42px;
    font-weight:700;
    color:var(--ink);
    direction:ltr;
    text-align:right;
    word-break:break-all;
    line-height:1.1;
    font-feature-settings:"tnum";
  }
  .result-unit{
    font-size:16px;
    color:var(--ink-faint);
    padding-bottom:6px;
  }

  .mic-dock{
    display:flex;
    align-items:center;
    gap:12px;
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:18px;
    padding:10px 14px;
  }
  .mic-btn{
    flex:0 0 auto;
    width:54px;
    height:54px;
    border-radius:50%;
    border:none;
    background:linear-gradient(160deg, var(--coral), var(--amber-deep));
    color:#1a1208;
    font-size:22px;
    display:flex;
    align-items:center;
    justify-content:center;
    cursor:pointer;
    transition:transform .15s ease, box-shadow .2s ease;
    box-shadow:0 4px 14px rgba(232,101,74,0.25);
  }
  .mic-btn i{ color:#211405; }
  .mic-btn.listening{
    background:linear-gradient(160deg, var(--teal), var(--teal-deep));
    transform:scale(1.05);
    box-shadow:0 0 0 9px rgba(51,194,160,0.14), 0 4px 14px rgba(30,138,112,0.3);
  }
  .mic-btn.listening i{ color:#06231c; }
  .mic-text{
    display:flex;
    flex-direction:column;
    gap:2px;
    flex:1;
    min-width:0;
  }
  .mic-title{ font-size:14px; font-weight:600; color:var(--ink); }
  .mic-sub{ font-size:12px; color:var(--ink-faint); }

  .pad{
    display:grid;
    grid-template-columns:repeat(4, 1fr);
    gap:9px;
  }
  .pad button{
    border:1px solid var(--line-soft);
    background:var(--panel);
    color:var(--ink);
    border-radius:16px;
    height:58px;
    font-size:19px;
    font-weight:600;
    cursor:pointer;
    transition:transform .08s ease, background .15s ease;
    font-feature-settings:"tnum";
  }
  .pad button:active{ transform:scale(0.94); }
  .pad button.fn{ color:var(--coral); background:var(--panel-2); }
  .pad button.op{ color:var(--amber); background:var(--panel-2); font-size:21px; }
  .pad button.eq{
    background:linear-gradient(160deg, var(--teal), var(--teal-deep));
    color:#07241c;
    grid-row: span 1;
  }
  .pad button.zero{ grid-column: span 2; }

  .examples{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:16px;
    padding:14px 16px;
  }
  .examples-head{
    display:flex;
    align-items:center;
    gap:8px;
    font-size:13px;
    font-weight:600;
    color:var(--ink-dim);
    margin-bottom:8px;
  }
  .examples-head i{ color:var(--teal); font-size:15px; }
  .example-line{
    font-size:12.5px;
    color:var(--ink-faint);
    line-height:1.9;
    padding:2px 0;
  }
  .example-line b{ color:var(--ink-dim); font-weight:500; }

  .unsupported{
    text-align:center;
    font-size:12.5px;
    color:var(--coral);
    padding:8px 10px;
    border:1px dashed rgba(232,101,74,0.4);
    border-radius:12px;
    display:none;
  }
</style>
</head>
<body>
<div class="shell">

  <div class="brandrow">
    <div class="brand"><b>محاسب</b> · ماشین حساب صوتی</div>
    <div class="mode-tag">فارسی</div>
  </div>

  <div class="screen">
    <div class="heard idle" id="heard">برای گفتن، میکروفون را لمس کنید</div>
    <div class="expr" id="expr">&nbsp;</div>
    <div class="result-row">
      <div class="result" id="result">۰</div>
    </div>
  </div>

  <div class="unsupported" id="unsupportedHint">
    تشخیص گفتار در این مرورگر در دسترس نیست؛ از Chrome روی اندروید استفاده کنید. کیبورد همچنان فعال است.
  </div>

  <div class="mic-dock">
    <button class="mic-btn" id="micBtn" aria-label="شروع گفتن">
      <svg id="micIcon" xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#211405" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
        <rect x="9" y="2" width="6" height="11" rx="3"/>
        <path d="M5 10a7 7 0 0 0 14 0"/>
        <line x1="12" y1="19" x2="12" y2="22"/>
        <line x1="8" y1="22" x2="16" y2="22"/>
        <!-- sound waves -->
        <path id="wave1" d="M2 10 Q3.5 7 5 10" stroke-width="1.8" opacity="0.7"/>
        <path id="wave2" d="M19 10 Q20.5 7 22 10" stroke-width="1.8" opacity="0.7"/>
      </svg>
    </button>
    <div class="mic-text">
      <span class="mic-title" id="micTitle">بگو چه حسابی بکنم</span>
      <span class="mic-sub" id="micSub">مثلاً «۲۰ درصد ۳۰۰۰۰۰۰۰۰ چقدر می‌شود»</span>
    </div>
  </div>

  <div class="pad">
    <button class="fn" onclick="manual('C')">پاک</button>
    <button class="fn" onclick="manual('back')"><i class="ti ti-backspace" aria-hidden="true"></i></button>
    <button class="fn" onclick="manual('%')">٪</button>
    <button class="op" onclick="manual('/')">÷</button>

    <button onclick="manual('7')">۷</button>
    <button onclick="manual('8')">۸</button>
    <button onclick="manual('9')">۹</button>
    <button class="op" onclick="manual('*')">×</button>

    <button onclick="manual('4')">۴</button>
    <button onclick="manual('5')">۵</button>
    <button onclick="manual('6')">۶</button>
    <button class="op" onclick="manual('-')">−</button>

    <button onclick="manual('1')">۱</button>
    <button onclick="manual('2')">۲</button>
    <button onclick="manual('3')">۳</button>
    <button class="op" onclick="manual('+')">+</button>

    <button class="zero" onclick="manual('0')">۰</button>
    <button onclick="manual('.')">٫</button>
    <button class="eq" onclick="manual('=')">=</button>
  </div>

  <div class="examples">
    <div class="examples-head"><i class="ti ti-message-circle" aria-hidden="true"></i> نمونه جمله‌های صوتی</div>
    <div class="example-line"><b>«۲ ضرب در ۲ چند می‌شود»</b> → ضرب</div>
    <div class="example-line"><b>«۲۰ درصد ۳۰۰۰۰۰۰۰۰ چقدر می‌شود»</b> → درصد</div>
    <div class="example-line"><b>«۱۵۰ تقسیم بر ۳»</b> → تقسیم</div>
    <div class="example-line"><b>«۴۵ به اضافه ۶۰»</b> → جمع</div>
    <div class="example-line"><b>«۱۰۰ منها ۴۵»</b> → تفریق</div>
  </div>

</div>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/tabler-icons/2.44.0/iconfont/tabler-icons.min.css">
<script>
/* ---------- helpers ---------- */
function toEnglishDigits(str){
  const fa='۰۱۲۳۴۵۶۷۸۹', ar='٠١٢٣٤٥٦٧٨٩';
  return str.replace(/[۰-۹]/g,d=>fa.indexOf(d)).replace(/[٠-٩]/g,d=>ar.indexOf(d));
}
function toPersianDigits(str){
  const fa='۰۱۲۳۴۵۶۷۸۹';
  return String(str).replace(/[0-9]/g,d=>fa[d]);
}
function formatNum(n){
  if (n===null || n===undefined || isNaN(n)) return 'خطا';
  let rounded = Math.round(n*1000)/1000;
  let parts = String(rounded).split('.');
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',');
  let out = parts.join('.');
  return toPersianDigits(out);
}

const wordNumbers = {
  'صفر':0,'یک':1,'دو':2,'سه':3,'چهار':4,'پنج':5,'شش':6,'شیش':6,'هفت':7,'هشت':8,'نه':9,'ده':10,
  'یازده':11,'دوازده':12,'سیزده':13,'چهارده':14,'پانزده':15,'پونزده':15,'شانزده':16,'شونزده':16,
  'هفده':17,'هجده':18,'نوزده':19,'بیست':20,'سی':30,'چهل':40,'پنجاه':50,'شصت':60,'هفتاد':70,'هشتاد':80,'نود':90,
  'صد':100,'دویست':200,'سیصد':300,'چهارصد':400,'پانصد':500,'پونصد':500,'ششصد':600,'هفتصد':700,'هشتصد':800,'نهصد':900,
  'هزار':1000,'میلیون':1000000,'میلیارد':1000000000
};
function wordsToNumber(text){
  const tokens = text.split(/\s+|و/).map(t=>t.trim()).filter(Boolean);
  let total=0,current=0,found=false;
  for(const tok of tokens){
    if(wordNumbers.hasOwnProperty(tok)){
      found=true;
      const val=wordNumbers[tok];
      if(val===1000||val===1000000||val===1000000000){
        current=(current===0?1:current)*val;
        total+=current; current=0;
      } else { current+=val; }
    }
  }
  total+=current;
  return found?total:null;
}
function normalize(text){
  let t=toEnglishDigits(text);
  t=t.replace(/[٬,]/g,'');
  t=t.replace(/\u200c/g,' ');
  return t.trim();
}
function extractNumber(segment){
  segment=segment.trim();
  const digitMatch=segment.match(/-?\d+(\.\d+)?/);
  if(digitMatch && digitMatch[0].replace(/\s+/g,'').length===segment.replace(/\s+/g,'').length){
    return parseFloat(digitMatch[0]);
  }
  if(digitMatch){
    const num=wordsToNumber(segment);
    if(num!==null) return num;
    return parseFloat(digitMatch[0]);
  }
  return wordsToNumber(segment);
}

function parseSpeech(rawText){
  let text=normalize(rawText);
  text=text.replace(/چقدر میشه|چقدر می‌شود|چند میشه|چند می‌شود|میشه|می‌شود|است؟|است|\?/g,'').trim();
  let m;

  m=text.match(/^(.+?)\s*درصد\s*(.+)$/);
  if(m){
    const a=extractNumber(m[1]), b=extractNumber(m[2]);
    if(a!==null && b!==null) return { expr: toPersianDigits(a)+'٪ از '+toPersianDigits(b), result:(a/100)*b };
  }
  m=text.match(/^(.+?)\s*(تقسیم بر|تقسیم به|تقسیم|بخش بر)\s*(.+)$/);
  if(m){
    const a=extractNumber(m[1]), b=extractNumber(m[3]);
    if(a!==null && b!==null && b!==0) return { expr: toPersianDigits(a)+' ÷ '+toPersianDigits(b), result:a/b };
  }
  m=text.match(/^(.+?)\s*(ضرب در|ضربدر|ضرب|در)\s*(.+)$/);
  if(m){
    const a=extractNumber(m[1]), b=extractNumber(m[3]);
    if(a!==null && b!==null) return { expr: toPersianDigits(a)+' × '+toPersianDigits(b), result:a*b };
  }
  m=text.match(/^(.+?)\s*(به اضافه|اضافه|جمع با|جمع|بعلاوه|\+)\s*(.+)$/);
  if(m){
    const a=extractNumber(m[1]), b=extractNumber(m[3]);
    if(a!==null && b!==null) return { expr: toPersianDigits(a)+' + '+toPersianDigits(b), result:a+b };
  }
  m=text.match(/^(.+?)\s*(منها|کم|تفریق)\s*(.+)$/);
  if(m){
    const a=extractNumber(m[1]), b=extractNumber(m[3]);
    if(a!==null && b!==null) return { expr: toPersianDigits(a)+' − '+toPersianDigits(b), result:a-b };
  }
  return null;
}

/* ---------- DOM refs ---------- */
const heardEl=document.getElementById('heard');
const exprEl=document.getElementById('expr');
const resultEl=document.getElementById('result');
const micBtn=document.getElementById('micBtn');
const micTitle=document.getElementById('micTitle');
const micSub=document.getElementById('micSub');
const unsupportedHint=document.getElementById('unsupportedHint');

/* ---------- full calculator engine (chained ops) ---------- */
let current = '0';
let previous = null;
let pendingOp = null;
let justEvaluated = false;

const opSymbolMap = { '+':'+', '-':'−', '*':'×', '/':'÷' };

function renderEngine(exprText){
  resultEl.textContent = toPersianDigits(current.replace('.','٫'));
  if(exprText !== undefined) exprEl.textContent = exprText;
}

function compute(a,op,b){
  if(op==='+') return a+b;
  if(op==='-') return a-b;
  if(op==='*') return a*b;
  if(op==='/') return b!==0 ? a/b : NaN;
  return b;
}

function manual(key){
  if(key==='C'){
    current='0'; previous=null; pendingOp=null; justEvaluated=false;
    exprEl.textContent='\u00a0';
    renderEngine();
    return;
  }
  if(key==='back'){
    if(justEvaluated) return;
    current = current.length>1 ? current.slice(0,-1) : '0';
    renderEngine();
    return;
  }
  if(key==='.'){
    if(justEvaluated){ current='0.'; justEvaluated=false; }
    else if(!current.includes('.')) current += '.';
    renderEngine();
    return;
  }
  if(key==='%'){
    const val = parseFloat(current);
    if(previous!==null && pendingOp){
      current = String((previous*val)/100);
    } else {
      current = String(val/100);
    }
    renderEngine();
    return;
  }
  if(['+','-','*','/'].includes(key)){
    if(pendingOp && previous!==null && !justEvaluated){
      previous = compute(previous, pendingOp, parseFloat(current));
      current = String(previous);
    } else {
      previous = parseFloat(current);
    }
    pendingOp = key;
    justEvaluated = false;
    exprEl.textContent = toPersianDigits(formatPlain(previous)) + ' ' + opSymbolMap[key];
    current = '0';
    return;
  }
  if(key==='='){
    if(pendingOp && previous!==null){
      const b = parseFloat(current);
      exprEl.textContent = toPersianDigits(formatPlain(previous)) + ' ' + opSymbolMap[pendingOp] + ' ' + toPersianDigits(formatPlain(b)) + ' =';
      const res = compute(previous, pendingOp, b);
      current = String(res);
      previous = null;
      pendingOp = null;
      justEvaluated = true;
      renderEngine();
    }
    return;
  }
  // digit
  if(justEvaluated){ current = key==='0' ? '0' : key; justEvaluated=false; }
  else if(current==='0') current = key;
  else current += key;
  renderEngine();
}

function formatPlain(n){
  let rounded = Math.round(n*1000)/1000;
  return String(rounded);
}

renderEngine();
exprEl.textContent = '\u00a0';

/* ---------- speech ---------- */
let recognition=null;
let listening=false;

function showSpeechResult(parsed){
  exprEl.textContent = parsed.expr + ' =';
  resultEl.textContent = formatNum(parsed.result);
  current = String(parsed.result);
  previous = null; pendingOp = null; justEvaluated = true;
}

function resetIconColor(){
  var svg=document.getElementById('micIcon');
  if(svg) svg.querySelectorAll('rect,path,line').forEach(function(el){el.setAttribute('stroke','#211405');});
}

function startListening(){
  if(!recognition){
    recognition = initRecognition();
    if(!recognition) return;
  }
  try{ recognition.start(); }
  catch(e){ micTitle.textContent='خطا در شروع میکروفون'; }
}

function initRecognition(){
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if(!SR){ unsupportedHint.style.display='block'; return null; }
  const r = new SR();
  r.lang='fa-IR';
  r.continuous=false;
  r.interimResults=true;

  r.onstart=()=>{
    listening=true;
    micBtn.classList.add('listening');
    var svg=document.getElementById('micIcon');
    if(svg) svg.querySelectorAll('rect,path,line').forEach(function(el){el.setAttribute('stroke','#06231c');});
    micTitle.textContent='در حال شنیدن...';
    micSub.textContent='صحبت کنید، با مکث جمله ثبت می‌شود';
    heardEl.classList.remove('idle');
    heardEl.textContent='...';
  };

  r.onresult=(event)=>{
    let text='';
    for(let i=0;i<event.results.length;i++) text+=event.results[i][0].transcript;
    heardEl.textContent = text;
    const last = event.results[event.results.length-1];
    if(last.isFinal){
      const parsed = parseSpeech(text);
      if(parsed){
        showSpeechResult(parsed);
        micTitle.textContent='محاسبه شد ✓';
      } else {
        exprEl.textContent='';
        resultEl.textContent='متوجه نشدم';
        micTitle.textContent='دوباره بگویید';
      }
      micSub.textContent='مثلاً «۲۰ درصد ۳۰۰۰۰۰۰۰۰ چقدر می‌شود»';
    }
  };

  r.onerror=(e)=>{
    listening=false;
    micBtn.classList.remove('listening');
    resetIconColor();
    if(e.error==='not-allowed'||e.error==='permission-denied'){
      micTitle.textContent='دسترسی میکروفون بلاک است';
      micSub.textContent='Chrome ← ⋮ ← تنظیمات سایت ← میکروفون ← مجاز';
    } else if(e.error==='no-speech'){
      micTitle.textContent='صدایی شنیده نشد';
      micSub.textContent='دوباره دکمه را بزنید و صحبت کنید';
    } else {
      micTitle.textContent='خطا: '+(e.error||'نامشخص');
      micSub.textContent='دوباره امتحان کنید';
    }
  };

  r.onend=()=>{
    listening=false;
    micBtn.classList.remove('listening');
    resetIconColor();
    if(micTitle.textContent==='در حال شنیدن...'){
      micTitle.textContent='بگو چه حسابی 
