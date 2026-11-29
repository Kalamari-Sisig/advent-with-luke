<!DOCTYPE html>
<!-- © 2026 Anjelico Miguel I. Echavez. All rights reserved. -->
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Advent with Luke</title>
<meta name="author" content="Anjelico Miguel I. Echavez">
<meta name="copyright" content="© 2026 Anjelico Miguel I. Echavez. All rights reserved.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400;1,500&family=Cormorant+SC:wght@400;500&family=Newsreader:ital,opsz,wght@0,6..72,400;1,6..72,400&display=swap" rel="stylesheet">
<style>
/* Plan: a book of hours at dusk. One quiet centered column over a night sky that
   warms toward dawn week by week; the wreath leads, the prayer steps follow in order. */
:root{
  --night:#0b0e2e;
  --violet:#2a1f5c;
  --flame:#f0b95c;
  --cream:#f4ecd9;
  --lav:#d0c9e6;
  --dim:#8f89ad;
  --line:rgba(244,236,217,.16);
  --display:'Cormorant Garamond','Iowan Old Style','Palatino Linotype',Georgia,serif;
  --caps:'Cormorant SC','Cormorant Garamond',Georgia,serif;
  --body:'Newsreader',Georgia,'Times New Roman',serif;
  color-scheme:dark;
}
*{box-sizing:border-box}
html{background:var(--night);color-scheme:dark;-webkit-text-size-adjust:100%}
body{
  margin:0;position:relative;z-index:0;min-height:100vh;
  background:var(--night);color:var(--cream);
  font:400 1.125rem/1.65 var(--body);
  -webkit-font-smoothing:antialiased;
}
.sky{position:fixed;inset:0;z-index:-2;pointer-events:none}
.sky i{position:absolute;inset:0;opacity:0;transition:opacity 1.8s ease}
.s1{background:radial-gradient(120% 60% at 50% 105%,rgba(120,90,200,.18),transparent 70%),linear-gradient(#070a22 0%,#111240 62%,#1b1646 100%)}
.s2{background:radial-gradient(120% 60% at 50% 105%,rgba(150,110,220,.26),transparent 70%),linear-gradient(#0b0f33 0%,#1c1a58 62%,#2c2166 100%)}
.s3{background:radial-gradient(120% 60% at 50% 105%,rgba(236,150,190,.34),transparent 70%),linear-gradient(#140f3a 0%,#361f5c 60%,#74366a 100%)}
.s4{background:radial-gradient(120% 60% at 50% 105%,rgba(255,190,110,.42),transparent 70%),linear-gradient(#19163f 0%,#452a60 55%,#8a4f5a 100%)}
body[data-week="1"] .s1,body[data-week="2"] .s2,body[data-week="3"] .s3,body[data-week="4"] .s4{opacity:1}
#stars{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none;transition:opacity 1.8s ease}
body[data-week="1"] #stars{opacity:1}
body[data-week="2"] #stars{opacity:.8}
body[data-week="3"] #stars{opacity:.55}
body[data-week="4"] #stars{opacity:.3}

main{max-width:36rem;margin:0 auto;padding:1.25rem 1.25rem 4rem}
.caps{font-family:var(--caps);font-weight:500;letter-spacing:.22em;text-transform:lowercase;font-size:.9rem;color:var(--flame)}
.banner{margin:0 0 .5rem;padding:.55rem 1rem;text-align:center;font-size:.98rem;color:var(--lav);border:1px solid var(--line);border-radius:999px}
.kicker{margin:1rem 0 0;text-align:center}

/* wreath */
.wreath{margin:.5rem 0 0;text-align:center}
.wreath svg{display:block;width:100%;max-width:440px;height:auto;margin:0 auto;overflow:visible}
.weeklabels{display:flex;justify-content:space-between;max-width:330px;margin:.15rem auto 0}
.weeklabels span{font-family:var(--caps);font-size:.95rem;letter-spacing:.18em;text-transform:lowercase;color:var(--dim);transition:color .8s}
.weeklabels span.on{color:var(--flame)}
.count{margin:.6rem 0 0;font-size:.95rem;color:var(--lav)}
.flame{opacity:0;transition:opacity 1s ease}
.flame.on{opacity:1}
.flame .f{transform-box:fill-box;transform-origin:50% 100%;animation:flick 3.4s ease-in-out infinite alternate;animation-delay:var(--d,0s)}
.flame .g{animation:glow 4.2s ease-in-out infinite alternate;animation-delay:var(--d,0s)}
@keyframes flick{0%{transform:scale(1,1) rotate(-1.2deg)}35%{transform:scale(.95,1.06) rotate(1deg)}65%{transform:scale(1.03,.97) rotate(-.6deg)}100%{transform:scale(.97,1.04) rotate(.9deg)}}
@keyframes glow{from{opacity:.75}to{opacity:1}}
.dl .core{transition:fill .6s ease,opacity .6s ease}
.dl .halo{opacity:0;transition:opacity .9s ease}
.dl.lit .halo{opacity:1}
.dl .ring{opacity:0;transition:opacity .4s ease}
.dl.sel .ring{opacity:.9}
.dl{cursor:pointer}

/* day heading */
.head{margin-top:1.1rem;text-align:center}
.head h1{margin:.2rem 0 0;font:italic 300 clamp(3.6rem,16vw,5.4rem)/1 var(--display);letter-spacing:-.01em}
.dateline{margin:.35rem 0 0;color:var(--lav)}
.feast{margin:.1rem 0 0;font-family:var(--display);font-style:italic;font-size:1.2rem;color:var(--flame)}

.sunday p{margin:0 0 .8rem;color:var(--lav)}

/* day strip */
.days{display:grid;gap:.9rem;margin:1.8rem 0 0}
.grp{text-align:center}
.glabel{display:block;margin-bottom:.4rem;font-size:.82rem;color:var(--dim)}
.row{display:flex;flex-wrap:wrap;justify-content:center;gap:.4rem}
.dbtn{width:2.6rem;height:2.6rem;border-radius:50%;border:1px solid var(--line);background:transparent;color:var(--cream);font:400 1.15rem/1 var(--display);cursor:pointer;padding:0;transition:background .3s,border-color .3s,color .3s}
.dbtn:hover{border-color:rgba(240,185,92,.6)}
.dbtn.lit{background:rgba(240,185,92,.16);border-color:rgba(240,185,92,.55)}
.dbtn.today{box-shadow:0 0 0 3px rgba(240,185,92,.25)}
.dbtn.sel{background:var(--flame);border-color:var(--flame);color:#1a1236}
:focus-visible{outline:2px solid var(--flame);outline-offset:3px}

/* steps */
.step{margin-top:2.6rem}
.step::before{content:'';display:block;height:14px;margin:0 auto 1.6rem;background:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 240 14' width='240' height='14'><g fill='none' stroke='%23f0b95c' stroke-width='1'><path d='M120 1L127 7L120 13L113 7Z'/><path d='M111 7Q103 1 95 7Q103 13 111 7Z' opacity='.75'/><path d='M129 7Q137 1 145 7Q137 13 129 7Z' opacity='.75'/></g><path d='M120 4.6L122.6 7L120 9.4L117.4 7Z' fill='%23f0b95c'/><g stroke='%23f4ecd9' stroke-opacity='.28' stroke-width='1'><path d='M12 7H88'/><path d='M152 7H228'/></g></svg>") center/240px 14px no-repeat}
.pg{transition:opacity 1.6s ease}
.step>h2{margin:0 0 1.2rem;text-align:center;font-family:var(--caps);font-weight:500;font-size:.92rem;letter-spacing:.26em;text-transform:lowercase;color:var(--flame)}
.sign{margin:0 0 .9rem;text-align:center;font-style:italic;font-size:.98rem;color:var(--lav)}
.prayer{margin:0;text-align:center;font-family:var(--display);font-style:italic;font-weight:400;font-size:1.42rem;line-height:1.5}
.prayer span{display:block;text-wrap:balance}
.prayer .amen{margin-top:.5rem}
.antiphon{margin:0 0 1.5rem;text-align:center}
.antiphon .caps{display:block;margin-bottom:.2rem;font-size:.82rem}
.antiphon em{font-family:var(--display);font-size:1.35rem;line-height:1.4;color:var(--cream)}
.mass{margin:.15rem 0 0;font-size:1rem;color:var(--lav)}
.saint{margin:.9rem auto 0;max-width:30rem;text-align:center}
.saint summary{cursor:pointer;list-style:none;font:italic 400 1.2rem/1.35 var(--display);color:var(--flame)}
.saint summary::-webkit-details-marker{display:none}
.saint summary::after{content:' · read more';font:400 .85rem var(--body);font-style:normal;color:var(--dim)}
.saint[open] summary::after{content:' · close'}
.saint p{margin:.7rem 0 0;font-size:1.02rem;line-height:1.6;color:var(--lav);text-align:left;text-wrap:pretty}
.mag{margin:0 0 1.5rem;text-align:center;font-size:1.02rem;color:var(--lav)}
.mag .caps{display:block;margin-bottom:.2rem;font-size:.82rem}
.mag a{color:var(--cream);text-underline-offset:3px}
.chapter{margin:0;text-align:center;font:400 2.7rem/1.1 var(--display)}
.hint{margin:.5rem auto 1.1rem;max-width:28rem;text-align:center;color:var(--lav);font-size:1.02rem;text-wrap:balance}
.center{display:flex;flex-direction:column;align-items:center;gap:.7rem}
.btn{display:inline-block;padding:.65rem 1.5rem;border:1px solid rgba(240,185,92,.7);border-radius:999px;background:transparent;color:var(--cream);font:500 1.02rem/1.2 var(--body);text-decoration:none;cursor:pointer;transition:background .3s,color .3s}
.btn:hover{background:rgba(240,185,92,.14)}
.btn.primary{background:var(--flame);color:#1a1236;border-color:var(--flame)}
.btn.primary:hover{background:#f7cb7d}
.btn.quiet{border-color:transparent;color:var(--lav);padding:.3rem .8rem;font-size:.95rem;text-decoration:underline;text-underline-offset:3px}
.btn[disabled]{opacity:.5;cursor:default}
.src{margin:0;font-size:.9rem;color:var(--dim)}
.qs{margin:0;padding:0;list-style:none}
.qs li{margin:0 0 1.2rem;padding-left:1rem;border-left:2px solid rgba(240,185,92,.4)}
.qs .tag{display:block;margin-bottom:.1rem;font-size:.78rem}
.qs p{margin:0;text-wrap:pretty}
.respond{margin:0 auto;max-width:28rem;text-align:center;text-wrap:balance}

/* timer */
.timer{display:flex;flex-direction:column;align-items:center;gap:1rem}
.dial{position:relative;width:150px;height:150px}
.dial svg{width:150px;height:150px;transform:rotate(-90deg)}
.dial .track{fill:none;stroke:rgba(244,236,217,.14);stroke-width:3}
.dial .prog{fill:none;stroke:var(--flame);stroke-width:3;stroke-linecap:round;transition:stroke-dashoffset .3s linear}
.dial output{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font:300 2.3rem/1 var(--display);font-variant-numeric:tabular-nums}
.chips{display:flex;gap:.5rem}
.chip{padding:.3rem .95rem;border:1px solid var(--line);border-radius:999px;background:transparent;color:var(--lav);font:400 .95rem/1.2 var(--body);cursor:pointer}
.chip[aria-pressed="true"]{border-color:var(--flame);color:var(--cream);background:rgba(240,185,92,.14)}
.chip[disabled]{opacity:.45;cursor:default}
.tstatus{min-height:1.6em;margin:0;text-align:center;color:var(--lav);font-style:italic}

/* phrase */
.fld{display:block;margin:0 0 .9rem}
.fld span{display:block;margin-bottom:.3rem;font-size:.98rem;color:var(--lav)}
.fld input,.fld textarea,.sharebox{width:100%;padding:.7rem .9rem;border:1px solid var(--line);border-radius:10px;background:rgba(255,255,255,.05);color:var(--cream);font:400 1.05rem/1.5 var(--body)}
.fld textarea{min-height:4.6rem;resize:vertical}
.fld input::placeholder,.fld textarea::placeholder{color:rgba(208,201,230,.55)}
.sharebox{margin-top:.8rem;min-height:5.5rem}
.status{min-height:1.5em;margin:0;text-align:center;color:var(--lav);font-style:italic}

/* closing */
.lightbox{margin-top:2.1rem;text-align:center}
.pager{display:flex;justify-content:space-between;gap:1rem;margin-top:2.4rem}
.foot.copy{margin-top:.9rem;font-size:.85rem}
.foot{margin:2.6rem 0 0;text-align:center;font-size:.9rem;color:var(--dim);text-wrap:balance}

@media (max-width:420px){
  .prayer{font-size:1.32rem}
  .dbtn{width:2.5rem;height:2.5rem}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
}
</style>
</head>
<body data-week="1">
<div class="sky" aria-hidden="true"><i class="s1"></i><i class="s2"></i><i class="s3"></i><i class="s4"></i></div>
<canvas id="stars" aria-hidden="true"></canvas>

<main>
  <p id="banner" class="banner" hidden></p>
  <p class="kicker caps">Advent with Luke · 2026</p>

  <figure class="wreath">
    <svg id="wreath" viewBox="0 0 400 335" role="img" aria-label="Advent wreath of evergreen with four candles, a star lantern above it, and twenty-four small lights, one for each day"></svg>
    <div class="weeklabels" id="weeklabels" aria-hidden="true"><span>Hope</span><span>Peace</span><span>Joy</span><span>Love</span></div>
    <p class="count" id="count"></p>
  </figure>

  <section class="head" aria-live="polite">
    <p class="caps" id="weekline"></p>
    <h1 id="dayTitle">Day 1</h1>
    <p class="dateline" id="dateline"></p>
    <p class="feast" id="feast" hidden></p>
    <p class="mass" id="mass" hidden></p>
    <details class="saint" id="saint" hidden><summary id="saintSum"></summary><p id="saintBio"></p></details>
  </section>

  <nav class="days" id="days" aria-label="Days of Advent"></nav>

  <section class="step" id="opening">
    <h2>Opening</h2>
    <p class="sign">In the name of the Father, and of the Son, and of the Holy Spirit. Amen.</p>
    <p class="prayer" id="openingText"></p>
  </section>

  <section class="step" id="reading">
    <h2>Reading</h2>
    <p class="chapter" id="chapterName">Luke 1</p>
    <p class="hint">Read it slowly, aloud if you can. Let one word or phrase stand out. Do not analyze yet.</p>
    <div class="center">
      <a class="btn primary" id="chapterLink" href="#" target="_blank" rel="noopener noreferrer">Open Luke 1</a>
      <p class="src">Challoner Douay-Rheims on Scriptura. Your own Bible works just as well.</p>
    </div>
  </section>

  <section class="step" id="reflection">
    <h2>Reflection</h2>
    <ul class="qs" id="qs"></ul>
  </section>

  <section class="step" id="respond">
    <h2>Response</h2>
    <p class="respond">Answer God in your own words: thanks, a request, an apology, whatever the reading stirred up. One sentence is enough.</p>
  </section>

  <section class="step" id="silence">
    <h2>Silence</h2>
    <div class="timer">
      <p class="hint" style="margin:0">Stay quiet with the phrase you chose. No questions, no commentary.</p>
      <div class="dial">
        <svg viewBox="0 0 120 120" aria-hidden="true"><circle class="track" cx="60" cy="60" r="54"></circle><circle class="prog" id="prog" cx="60" cy="60" r="54"></circle></svg>
        <output id="clock" aria-label="Time remaining">3:00</output>
      </div>
      <div class="chips" role="group" aria-label="Length of silence">
        <button class="chip" type="button" data-min="2" aria-pressed="false">2 min</button>
        <button class="chip" type="button" data-min="3" aria-pressed="true">3 min</button>
        <button class="chip" type="button" data-min="5" aria-pressed="false">5 min</button>
      </div>
      <div class="center" style="flex-direction:row">
        <button class="btn" type="button" id="tgo">Begin</button>
        <button class="btn quiet" type="button" id="treset">Reset</button>
      </div>
      <p class="tstatus" id="tstatus" role="status" aria-live="polite"></p>
    </div>
  </section>

  <section class="step" id="phrase">
    <h2>Your phrase</h2>
    <label class="fld" for="phraseIn"><span>The word or phrase that stayed with you</span>
      <input id="phraseIn" type="text" autocomplete="off" maxlength="200" placeholder="A few words from today's chapter">
    </label>
    <label class="fld" for="whyIn"><span>Why, in a line (optional)</span>
      <textarea id="whyIn" maxlength="400" placeholder="What it touched in you today"></textarea>
    </label>
    <div class="center">
      <button class="btn" type="button" id="shareBtn">Copy to share</button>
      <p class="status" id="shareStatus" role="status" aria-live="polite"></p>
    </div>
    <textarea class="sharebox" id="shareBox" readonly hidden aria-label="Text to copy"></textarea>
  </section>

  <section class="step" id="closing">
    <h2>Closing</h2>
    <p class="antiphon" id="antiphon" hidden><span class="caps" id="antName"></span><em id="antText"></em></p>
    <p class="mag" id="mag" hidden><span class="caps">Sunday · optional</span>Pray Mary’s Magnificat together, or quietly, before the closing prayer. <a id="magLink" href="#" target="_blank" rel="noopener noreferrer">Open Luke 1:46-55</a></p>
    <p class="prayer" id="closingText"></p>
    <p class="sign" style="margin-top:1.1rem">In the name of the Father, and of the Son, and of the Holy Spirit. Amen.</p>
    <div class="lightbox">
      <button class="btn primary" type="button" id="lightBtn">Light today's candle</button>
      <p class="status" id="lightStatus" role="status" aria-live="polite"></p>
    </div>
  </section>

  <div class="pager">
    <button class="btn quiet" type="button" id="prev">Previous day</button>
    <button class="btn quiet" type="button" id="next">Next day</button>
  </div>
  <p class="foot">Lit days and your phrases stay on this device only. Use “Copy to share” to send a day's phrase to someone.</p>
  <p class="foot copy">© 2026 Anjelico Miguel I. Echavez. All rights reserved.</p>
</main>

<script>
(function(){
'use strict';

/* ---------- content ---------- */
var ANCHOR = 'What word or phrase caught my attention?';
var WEEKS = [
  { name:'Hope',  ordinal:'First',  from:1,  to:5,  candle:'purple',
    opening:['Lord Jesus, you are the one we have been waiting for.','Like Zechariah and Elizabeth, Simeon and Anna, teach us to wait with hope.','Where we are weary or unsure, steady us.','Open our hearts to your word today. Come, Lord Jesus.'],
    closing:['Lord, thank you for your word today.','Keep alive in us the hope that you are coming, and that you are already near.','Carry what we have heard into our day, and make us patient and faithful as we wait.','Come, Lord Jesus.'],
    q:['Who in this chapter is waiting or hoping, and for what?','What am I waiting for right now, and where is God in that waiting?'] },
  { name:'Peace', ordinal:'Second', from:6,  to:12, candle:'purple',
    opening:['Prince of Peace, you come to us as a child.','Quiet our restless minds and settle what troubles us.','Make us peacemakers in our homes and in the people we meet.','Speak your word, and let your peace rest on us.'],
    closing:['Prince of Peace, thank you for speaking to us.','Let your peace go with us into the day.','Settle what is troubled in us, and make us gentle with one another and with everyone we meet.'],
    q:['Where does Jesus bring calm, healing, or reconciliation here?','What in me feels restless today, and what small act of peace can I offer someone?'] },
  { name:'Joy',   ordinal:'Third',  from:13, to:19, candle:'rose',
    opening:['Lord, you are near, and your coming is good news.','Fill us with the joy of those who were lost and found,','and teach us to rejoice in your goodness and in each other.','Let your word today be a gift we receive with gladness.'],
    closing:['Lord, thank you for the joy of your word.','Let it stay with us and overflow into gratitude,','and help us share it freely with those around us.'],
    q:['Where do I see joy, gratitude, or celebration in this chapter, and what causes it?','What am I grateful for today, and who would I like to share it with?'] },
  { name:'Love',  ordinal:'Fourth', from:20, to:24, candle:'purple',
    opening:['Lord Jesus, you came because you loved us first.','As Christmas draws near, make room in us for a love that gives itself away.','Let your word shape how we love, and let it be done to us according to your word.','Come, Lord Jesus.'],
    closing:['Lord Jesus, you loved us to the end.','Teach us to love as you love, in small daily acts, patiently and without counting the cost.','As Christmas draws near, prepare our hearts to receive you.','Come, Lord Jesus.'],
    q:['How does Jesus show love here, especially at cost to himself?','Who is God asking me to love more concretely today, and how?'] }
];
var EVE_CLOSING = ['Lord, today we finish the story of your life among us, and tonight we begin to keep your birth.','Make us ready to welcome you with open hearts.','Come, Lord Jesus.'];
var ANTIPHONS = {
  17:['O Wisdom','O Wisdom, come and teach us the way of prudence.'],
  18:['O Lord of Israel','O Lord of Israel, come and redeem us with outstretched arm.'],
  19:['O Root of Jesse','O Root of Jesse, come and do not delay.'],
  20:['O Key of David','O Key of David, come and free those in darkness.'],
  21:['O Radiant Dawn','O Radiant Dawn, come and shine on those who sit in darkness.'],
  22:['O King of the Nations','O King of the nations, come and save us.'],
  23:['O Emmanuel','O Emmanuel, God with us, come and save us.']
};
var FEASTS = {6:'Second Sunday of Advent',13:'Third Sunday of Advent · Gaudete',20:'Fourth Sunday of Advent',24:'Christmas Eve'};
var MASS = {
  6:{gospel:'Mark 1:1-8'},
  13:{gospel:'John 1:6-8, 19-28'},
  20:{gospel:'Luke 1:26-38'}
};
var SAINTS = {
  3:{rank:'Memorial', name:'St. Francis Xavier', desc:'priest',
     bio:'A Spanish Jesuit and one of the first companions of St. Ignatius of Loyola (1506-1552), Francis Xavier sailed for Asia in 1541 and spent the rest of his short life carrying the gospel through India, Southeast Asia and Japan. He died on an island off the coast of China, still hoping to enter the mainland. He is a patron of missions.'},
  7:{rank:'Memorial', name:'St. Ambrose', desc:'bishop and Doctor of the Church',
     bio:'Ambrose (about 339-397) was a Roman governor who was chosen bishop of Milan in 374 while still preparing for baptism. A gifted preacher and writer of hymns, he baptized St. Augustine and left a commentary on the Gospel of Luke.'},
  8:{rank:'Solemnity', name:'The Immaculate Conception of the Blessed Virgin Mary', desc:'',
     bio:'Today the Church celebrates that Mary was preserved from original sin from the first moment of her conception, by God’s grace and in view of the merits of Christ. Pope Pius IX defined this teaching in 1854. Our Lady of the Immaculate Conception is the principal patroness of the Philippines, and today’s Mass gospel is the Annunciation, Luke 1:26-38, which you may like to read after today’s chapter.'},
  14:{rank:'Memorial', name:'St. John of the Cross', desc:'priest and Doctor of the Church',
     bio:'A Spanish Carmelite friar (1542-1591), John of the Cross helped St. Teresa of Avila reform the Carmelite order and was imprisoned for months by opponents of the reform. In writings such as the Dark Night he describes how God draws the soul toward himself through longing and darkness, which suits a season of waiting.'}
};
var BASE = 'https://scriptura.fsspx.org/en/challoner/lc/';
function weekIndex(d){ return d<=5?0:d<=12?1:d<=19?2:3; }
function $(id){ return document.getElementById(id); }

/* ---------- storage (this device only) ---------- */
var KEY = 'advent-luke-2026';
var data = { lit:{}, phrase:{}, why:{} };
try { var raw = localStorage.getItem(KEY); if(raw){ var o = JSON.parse(raw); data.lit=o.lit||{}; data.phrase=o.phrase||{}; data.why=o.why||{}; } } catch(e){}
function save(){ try { localStorage.setItem(KEY, JSON.stringify(data)); } catch(e){} }

/* ---------- today ---------- */
var now = new Date(), nm = now.getMonth(), nd = now.getDate();
var phase = 'before', todayNum = null, daysTo = null;
if(nm === 11){ if(nd <= 24){ phase='during'; todayNum=nd; } else { phase='after'; todayNum=24; } }
else { daysTo = Math.round((new Date(now.getFullYear(),11,1) - new Date(now.getFullYear(),nm,nd)) / 86400000); }
var sel = todayNum || 1;

var banner = $('banner');
if(phase === 'before'){
  banner.hidden = false;
  banner.textContent = (daysTo===1 ? 'Begins tomorrow, December 1.' : daysTo<=31 ? 'Begins December 1, in '+daysTo+' days.' : 'Begins December 1.') + ' Look through any day below.';
} else if(phase === 'after'){
  banner.hidden = false;
  banner.textContent = 'Christmas has come. The reading is complete, and every day stays open.';
}

/* ---------- stars ---------- */
function drawStars(){
  var c = $('stars'), dpr = window.devicePixelRatio || 1;
  var w = window.innerWidth, h = window.innerHeight;
  c.width = w*dpr; c.height = h*dpr;
  var g = c.getContext('2d'); g.scale(dpr,dpr); g.clearRect(0,0,w,h);
  var s = 7;
  function rnd(){ s |= 0; s = s + 0x6D2B79F5 | 0; var t = Math.imul(s ^ s>>>15, 1|s); t = t + Math.imul(t ^ t>>>7, 61|t) ^ t; return ((t ^ t>>>14)>>>0)/4294967296; }
  var n = Math.round(w*h/9000);
  for(var i=0;i<n;i++){
    var x = rnd()*w, y = Math.pow(rnd(),1.4)*h*.85, r = .4 + rnd()*1.0, a = .25 + rnd()*.6;
    g.fillStyle = 'rgba(244,236,217,'+a.toFixed(2)+')';
    g.beginPath(); g.arc(x,y,r,0,6.2832); g.fill();
  }
}
drawStars();
var rt; window.addEventListener('resize', function(){ clearTimeout(rt); rt = setTimeout(drawStars,200); });

/* ---------- wreath ---------- */
var NS = 'http://www.w3.org/2000/svg';
function E(name, attrs, parent){
  var e = document.createElementNS(NS, name);
  for(var k in attrs){ e.setAttribute(k, attrs[k]); }
  if(parent) parent.appendChild(e);
  return e;
}
var svg = $('wreath');
var CX=200, CY=240, RX=148, RY=50;
var candles = [], christ = null, lights = {}, parolGlow = null, parolBody = null;
function f1(v){ return v.toFixed(1); }

(function buildWreath(){
  var defs = E('defs',{},svg);
  function lg(id, stops, horiz){
    var g = E('linearGradient',{id:id,x1:'0',y1:'0',x2:horiz?'1':'0',y2:horiz?'0':'1'},defs);
    stops.forEach(function(s){ E('stop',{offset:s[0],'stop-color':s[1]},g); });
  }
  function rg(id, stops, attrs){
    var g = E('radialGradient',Object.assign({id:id},attrs||{}),defs);
    stops.forEach(function(s){ E('stop',{offset:s[0],'stop-color':s[1],'stop-opacity':s[2]===undefined?1:s[2]},g); });
  }
  lg('cPurple',[['0','#4a3787'],['.4','#7d62c8'],['1','#3d2c75']],true);
  lg('cRose',[['0','#b2597f'],['.4','#eb9bbf'],['1','#a14e72']],true);
  lg('cWhite',[['0','#cfc6b0'],['.4','#fbf6ea'],['1','#c4baa2']],true);
  rg('flameG',[['0','#fff6d2'],['.5','#ffd27a'],['1','#f29a35']],{cx:'.5',cy:'.7',r:'.65'});
  rg('glowG',[['0','#ffd488',.5],['1','#ffd488',0]]);
  rg('haloG',[['0','#ffe6a8',.95],['1','#ffe6a8',0]]);
  rg('parolG',[['0','#fff4cf'],['.6','#f3cf86'],['1','#c9923f']],{cx:'.5',cy:'.5',r:'.6'});
  rg('parolHalo',[['0','#ffdf9a',.7],['.5','#ffd488',.25],['1','#ffd488',0]]);

  var seed = 11;
  function rnd(){ seed |= 0; seed = seed + 0x6D2B79F5 | 0; var t = Math.imul(seed ^ seed>>>15, 1|seed); t = t + Math.imul(t ^ t>>>7, 61|t) ^ t; return ((t ^ t>>>14)>>>0)/4294967296; }

  var gParol = E('g',{},svg);
  var gB1 = E('g',{},svg), gB2 = E('g',{},svg), gB3 = E('g',{},svg), gBL = E('g',{},svg),
      gC = E('g',{},svg),
      gF1 = E('g',{},svg), gF2 = E('g',{},svg), gF3 = E('g',{},svg), gFL = E('g',{},svg), gBow = E('g',{},svg);

  /* parol: a star lantern that brightens as Advent goes on */
  parolGlow = E('circle',{'class':'pg',cx:CX,cy:52,r:66,fill:'url(#parolHalo)',opacity:0},gParol);
  E('line',{x1:CX,y1:0,x2:CX,y2:24,stroke:'#cdbf9a','stroke-width':1,opacity:.7},gParol);
  parolBody = E('g',{'class':'pg'},gParol);
  function star(R, r, rot){
    var p = [];
    for(var i=0;i<10;i++){ var a = rot + i*Math.PI/5, rad = (i%2) ? r : R; p.push(f1(CX+Math.cos(a)*rad)+','+f1(52+Math.sin(a)*rad)); }
    return p.join(' ');
  }
  [[-5,66,-7,90],[0,66,0,98],[5,66,7,90]].forEach(function(t){
    E('line',{x1:CX+t[0],y1:t[1],x2:CX+t[2],y2:t[3],stroke:'#e6b865','stroke-width':1.2,'stroke-linecap':'round',opacity:.85},parolBody);
  });
  E('polygon',{points:star(28,12,-Math.PI/2),fill:'url(#parolG)',stroke:'#e6b865','stroke-width':1.2,'stroke-linejoin':'round'},parolBody);
  E('polygon',{points:star(17,7.5,-Math.PI/2+Math.PI/5),fill:'none',stroke:'#b9843a','stroke-width':.8,'stroke-linejoin':'round',opacity:.8},parolBody);
  for(var pi=0;pi<5;pi++){
    var pa = -Math.PI/2 + pi*2*Math.PI/5;
    E('line',{x1:CX,y1:52,x2:f1(CX+Math.cos(pa)*28),y2:f1(52+Math.sin(pa)*28),stroke:'#b9843a','stroke-width':.7,opacity:.7},parolBody);
  }
  E('circle',{cx:CX,cy:52,r:3.2,fill:'#fff8e0'},parolBody);

  /* the wreath: layered evergreen sprigs */
  function sprigAt(x, y, tan, len, sw, col, parent){
    var ca = Math.cos(tan), sa = Math.sin(tan), n = 8;
    var d = 'M'+f1(x-ca*len/2)+','+f1(y-sa*len*.4)+' L'+f1(x+ca*len/2)+','+f1(y+sa*len*.4);
    for(var i=0;i<n;i++){
      var u = -.5 + (i+.5)/n, px = x+ca*len*u, py = y+sa*len*.8*u;
      for(var s=-1;s<=1;s+=2){
        var ang = tan + s*(.62+rnd()*.3), nl = 8+rnd()*5;
        d += ' M'+f1(px)+','+f1(py)+' L'+f1(px+Math.cos(ang)*nl)+','+f1(py+Math.sin(ang)*nl*.8);
      }
    }
    E('path',{d:d,stroke:col,'stroke-width':sw,'stroke-linecap':'round',fill:'none'},parent);
  }
  function layer(count, back, front, cols, len, sw, spread){
    for(var i=0;i<count;i++){
      var t = (i/count)*Math.PI*2 + (rnd()-.5)*.08;
      var x = CX + RX*Math.cos(t) + (rnd()-.5)*spread, y = CY + RY*Math.sin(t) + (rnd()-.5)*spread*.7;
      var tan = Math.atan2(RY*Math.cos(t), -RX*Math.sin(t)) + (rnd()-.5)*.8;
      sprigAt(x, y, tan, len, sw, cols[Math.floor(rnd()*cols.length)], Math.sin(t) < 0 ? back : front);
    }
  }
  var g1 = ['#0b2216','#0f2d1e'], g2 = ['#1a4430','#205238','#17402b'], g3 = ['#356b4d','#42795a','#2c5c42'];
  layer(130, gB1, gF1, g1, 44, 1.9, 26);
  layer(120, gB2, gF2, g2, 38, 1.5, 20);
  layer(80,  gB3, gF3, g3, 32, 1.2, 14);

  function cone(t, parent){
    var x = CX + RX*Math.cos(t), y = CY + RY*Math.sin(t);
    var g = E('g',{transform:'translate('+f1(x)+' '+f1(y)+') rotate('+Math.round(-30+rnd()*60)+')'},parent);
    E('ellipse',{rx:5.6,ry:8.6,fill:'#5b3a22'},g);
    for(var k=-1;k<=1;k++){ E('path',{d:'M-4,'+(k*4.6-1.6)+' Q0,'+(k*4.6+1.8)+' 4,'+(k*4.6-1.6),stroke:'#a06f40','stroke-width':1.2,fill:'none','stroke-linecap':'round'},g); }
    E('ellipse',{cx:-1.6,cy:-3,rx:1.6,ry:3,fill:'#fff','fill-opacity':.12},g);
  }
  [.6,1.9,2.75].forEach(function(t){ cone(t, gF3); });
  [4.15,5.27].forEach(function(t){ cone(t, gB3); });
  [.2,1.25,2.2,3.3,6.0].forEach(function(t){
    var back = Math.sin(t) < 0, x = CX + RX*Math.cos(t), y = CY + RY*Math.sin(t);
    [[0,0],[5,2],[-4,3]].forEach(function(o){ E('circle',{cx:f1(x+o[0]),cy:f1(y+o[1]),r:2.5,fill:'#a8324a'}, back ? gB3 : gF3); });
  });

  /* candles on the back arc */
  var weekCandle = ['cPurple','cPurple','cRose','cPurple'];
  var offs = [-112,-38,38,112];
  function candle(x, baseY, h, w, fill, delay){
    var top = baseY - h;
    var g = E('g',{},gC);
    E('rect',{x:x-w/2,y:top,width:w,height:h,rx:2,fill:'url(#'+fill+')'},g);
    E('ellipse',{cx:x,cy:top,rx:w/2,ry:2.2,fill:'#ffffff','fill-opacity':'.22'},g);
    E('line',{x1:x,y1:top,x2:x,y2:top-6,stroke:'#2a2118','stroke-width':1.3,'stroke-linecap':'round'},g);
    var fl = E('g',{'class':'flame',transform:'translate('+x+' '+(top-5)+')',style:'--d:'+delay+'s'},g);
    E('circle',{'class':'g',cx:0,cy:-11,r:30,fill:'url(#glowG)'},fl);
    E('path',{'class':'f',d:'M0,0 C-6,-4 -6.5,-13 0,-24 C6.5,-13 6,-4 0,0Z',fill:'url(#flameG)'},fl);
    return fl;
  }
  offs.forEach(function(dx,i){
    var y = CY - RY*Math.sqrt(1 - (dx/RX)*(dx/RX)) + 3;
    candles.push(candle(CX+dx, y, 66, 14, weekCandle[i], i*.7));
    for(var k=0;k<6;k++){
      var side = (k%2) ? 1 : -1;
      sprigAt(CX+dx+side*(4+rnd()*10), y+(rnd()-.3)*3, side>0 ? -.2+rnd()*.4 : Math.PI-.2+rnd()*.4, 22, 1.4, g3[k%3], gC);
    }
  });
  /* Christ candle */
  E('ellipse',{cx:CX,cy:CY-2,rx:26,ry:7,fill:'#6f5420'},gC);
  E('ellipse',{cx:CX,cy:CY-4,rx:24,ry:5.5,fill:'#a98332'},gC);
  christ = candle(CX, CY-4, 84, 16, 'cWhite', 1.3);

  /* 24 day lights, set into the greenery */
  for(var d=1; d<=24; d++){
    var ang = Math.PI + (d-1)*(Math.PI*2/24);
    var lx = CX + RX*Math.cos(ang), ly = CY + RY*Math.sin(ang);
    var grp = E('g',{'class':'dl','data-day':d,transform:'translate('+f1(lx)+' '+f1(ly)+')'}, Math.sin(ang) < 0 ? gBL : gFL);
    E('circle',{'class':'halo',r:12,fill:'url(#haloG)'},grp);
    E('circle',{'class':'ring',r:8,fill:'none',stroke:'#f4ecd9','stroke-width':1.2},grp);
    E('circle',{'class':'core',r:3.6,fill:'#9a8b62',opacity:'.8'},grp);
    var hit = E('circle',{r:11,fill:'transparent'},grp);
    var tt = E('title',{},hit); tt.textContent = 'Day '+d+' · December '+d;
    lights[d] = grp;
    (function(dd){ grp.addEventListener('click', function(){ go(dd); }); })(d);
  }

  /* a simple purple bow at the front */
  var bx = CX, by = CY + RY + 4;
  E('path',{d:'M'+(bx-3)+','+(by+3)+' L'+(bx-20)+','+(by+38)+' L'+(bx-9)+','+(by+33)+' L'+(bx-5)+','+(by+44)+' L'+(bx+5)+','+(by+4)+'Z',fill:'#4a3687'},gBow);
  E('path',{d:'M'+(bx+3)+','+(by+3)+' L'+(bx+20)+','+(by+38)+' L'+(bx+9)+','+(by+33)+' L'+(bx+5)+','+(by+44)+' L'+(bx-5)+','+(by+4)+'Z',fill:'#5d46a6'},gBow);
  E('path',{d:'M'+bx+','+by+' C'+(bx-22)+','+(by-20)+' '+(bx-48)+','+(by-12)+' '+(bx-42)+','+(by+2)+' C'+(bx-36)+','+(by+16)+' '+(bx-14)+','+(by+10)+' '+bx+','+by+'Z',fill:'#6a4fb8'},gBow);
  E('path',{d:'M'+bx+','+by+' C'+(bx+22)+','+(by-20)+' '+(bx+48)+','+(by-12)+' '+(bx+42)+','+(by+2)+' C'+(bx+36)+','+(by+16)+' '+(bx+14)+','+(by+10)+' '+bx+','+by+'Z',fill:'#6a4fb8'},gBow);
  E('path',{d:'M'+(bx-12)+','+(by-3)+' C'+(bx-26)+','+(by-9)+' '+(bx-36)+','+(by-5)+' '+(bx-35)+','+(by+1),stroke:'#9a82e0','stroke-width':1,fill:'none',opacity:.7},gBow);
  E('path',{d:'M'+(bx+12)+','+(by-3)+' C'+(bx+26)+','+(by-9)+' '+(bx+36)+','+(by-5)+' '+(bx+35)+','+(by+1),stroke:'#9a82e0','stroke-width':1,fill:'none',opacity:.7},gBow);
  E('ellipse',{cx:bx,cy:by,rx:7,ry:6,fill:'#4a3687'},gBow);
})();

function updateWreath(){
  var wi = weekIndex(sel);
  candles.forEach(function(c,i){ c.setAttribute('class', 'flame' + (i<=wi ? ' on' : '')); });
  christ.setAttribute('class', 'flame' + (sel===24 ? ' on' : ''));
  var b = .12 + .88*((sel-1)/23);
  parolGlow.style.opacity = (b*.9).toFixed(2);
  parolBody.style.opacity = (.4 + .6*b).toFixed(2);
  var n = 0;
  for(var d=1; d<=24; d++){
    var g = lights[d], isLit = !!data.lit[d];
    if(isLit) n++;
    g.setAttribute('class','dl' + (isLit?' lit':'') + (d===sel?' sel':''));
    var core = g.querySelector('.core');
    core.setAttribute('fill', isLit ? '#ffe4a3' : '#9a8b62');
    core.setAttribute('opacity', isLit ? '1' : '.8');
  }
  var labs = $('weeklabels').children;
  for(var i=0;i<4;i++){ labs[i].className = i<=wi ? 'on' : ''; }
  $('count').textContent = n + ' of 24 days lit';
}

/* ---------- day strip ---------- */
var daysNav = $('days'), dbtns = {};
WEEKS.forEach(function(w,wi){
  var grp = document.createElement('div'); grp.className = 'grp';
  var lab = document.createElement('span'); lab.className = 'caps glabel';
  lab.textContent = w.ordinal + ' week · ' + w.name;
  var row = document.createElement('div'); row.className = 'row';
  for(var d=w.from; d<=w.to; d++){
    var b = document.createElement('button');
    b.type = 'button'; b.className = 'dbtn'; b.textContent = d; b.dataset.day = d;
    (function(dd){ b.addEventListener('click', function(){ go(dd); }); })(d);
    row.appendChild(b); dbtns[d] = b;
  }
  grp.appendChild(lab); grp.appendChild(row); daysNav.appendChild(grp);
});
function updateStrip(){
  for(var d=1; d<=24; d++){
    var b = dbtns[d];
    b.className = 'dbtn' + (data.lit[d]?' lit':'') + (d===todayNum?' today':'') + (d===sel?' sel':'');
    b.setAttribute('aria-label', 'Day '+d+', Luke '+d+(data.lit[d]?', lit':'')+(d===todayNum?', today':''));
    if(d===sel) b.setAttribute('aria-current','true'); else b.removeAttribute('aria-current');
  }
}

/* ---------- prayer text ---------- */
function setLines(el, lines){
  el.textContent = '';
  lines.forEach(function(t){ var s = document.createElement('span'); s.textContent = t; el.appendChild(s); });
  var a = document.createElement('span'); a.className = 'amen'; a.textContent = 'Amen.'; el.appendChild(a);
}

/* ---------- render a day ---------- */
function render(){
  var wi = weekIndex(sel), w = WEEKS[wi];
  document.body.setAttribute('data-week', String(wi+1));
  $('weekline').textContent = w.ordinal + ' week of Advent · ' + w.name;
  $('dayTitle').textContent = 'Day ' + sel;
  var dt = new Date(2026, 11, sel);
  $('dateline').textContent = dt.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric'});
  var f = $('feast');
  if(FEASTS[sel]){ f.hidden = false; f.textContent = FEASTS[sel]; } else { f.hidden = true; }
  var ms = $('mass');
  if(MASS[sel]){ ms.hidden = false; ms.textContent = 'At Mass today · Gospel: ' + MASS[sel].gospel; } else { ms.hidden = true; }
  var sd = $('saint'), sv = SAINTS[sel];
  sd.open = false;
  if(sv){
    sd.hidden = false;
    $('saintSum').textContent = sv.rank + ' · ' + sv.name + (sv.desc ? ', ' + sv.desc : '');
    $('saintBio').textContent = sv.bio;
  } else { sd.hidden = true; }
  setLines($('openingText'), w.opening);
  $('chapterName').textContent = 'Luke ' + sel;
  var a = $('chapterLink'); a.href = BASE + sel; a.textContent = 'Open Luke ' + sel;
  var qs = $('qs'); qs.textContent = '';
  [[ 'Each day', ANCHOR ],[ w.name, w.q[0] ],[ w.name, w.q[1] ]].forEach(function(q){
    var li = document.createElement('li');
    var tag = document.createElement('span'); tag.className = 'tag caps'; tag.textContent = q[0];
    var p = document.createElement('p'); p.textContent = q[1];
    li.appendChild(tag); li.appendChild(p); qs.appendChild(li);
  });
  $('phraseIn').value = data.phrase[sel] || '';
  $('whyIn').value = data.why[sel] || '';
  $('shareBox').hidden = true; $('shareStatus').textContent = '';
  var ant = ANTIPHONS[sel];
  $('antiphon').hidden = !ant;
  if(ant){ $('antName').textContent = ant[0]; $('antText').textContent = ant[1]; }
  var mg = $('mag'); mg.hidden = !MASS[sel];
  $('magLink').href = BASE + 1;
  setLines($('closingText'), sel===24 ? EVE_CLOSING : w.closing);
  resetTimer();
  updateLight();
  updateWreath();
  updateStrip();
  $('prev').disabled = sel<=1; $('next').disabled = sel>=24;
  document.title = 'Advent with Luke · Day ' + sel;
}
function updateLight(){
  var lit = !!data.lit[sel];
  var btn = $('lightBtn');
  btn.textContent = lit ? 'Lit' : (sel===todayNum ? "Light today's candle" : 'Light the candle for Day ' + sel);
  btn.className = 'btn' + (lit ? '' : ' primary');
  var st = $('lightStatus');
  st.textContent = '';
  if(lit){
    st.appendChild(document.createTextNode('Day ' + sel + ' is lit. '));
    var u = document.createElement('button'); u.type='button'; u.className='btn quiet'; u.textContent='Undo';
    u.addEventListener('click', function(){ delete data.lit[sel]; save(); updateLight(); updateWreath(); updateStrip(); });
    st.appendChild(u);
  }
}
$('lightBtn').addEventListener('click', function(){
  if(data.lit[sel]) return;
  data.lit[sel] = true; save(); updateLight(); updateWreath(); updateStrip();
});

/* ---------- navigation ---------- */
function go(d){
  d = Math.max(1, Math.min(24, d));
  if(d === sel){ window.scrollTo({top:0}); return; }
  sel = d;
  try { location.hash = 'day-' + d; } catch(e){}
  render();
  window.scrollTo({top:0});
}
function fromHash(){
  var m = /^#day-(\d{1,2})$/.exec(location.hash || '');
  if(m){ var d = parseInt(m[1],10); if(d>=1 && d<=24) return d; }
  return null;
}
window.addEventListener('hashchange', function(){ var d = fromHash(); if(d && d!==sel){ sel = d; render(); window.scrollTo({top:0}); } });
$('prev').addEventListener('click', function(){ go(sel-1); });
$('next').addEventListener('click', function(){ go(sel+1); });

/* ---------- phrase + share ---------- */
$('phraseIn').addEventListener('input', function(){ data.phrase[sel] = this.value; save(); });
$('whyIn').addEventListener('input', function(){ data.why[sel] = this.value; save(); });
$('shareBtn').addEventListener('click', function(){
  var p = $('phraseIn').value.trim(), y = $('whyIn').value.trim(), st = $('shareStatus');
  if(!p){ st.textContent = 'Add your phrase first.'; $('phraseIn').focus(); return; }
  var text = 'Advent with Luke · Day ' + sel + ' · Luke ' + sel + '\n“' + p + '”' + (y ? '\n' + y : '');
  var box = $('shareBox');
  function fallback(){ box.hidden = false; box.value = text; box.focus(); box.select(); st.textContent = 'Select and copy the text below.'; }
  try {
    if(navigator.clipboard && navigator.clipboard.writeText){
      navigator.clipboard.writeText(text).then(function(){ box.hidden = true; st.textContent = 'Copied. Paste it into your message.'; }, fallback);
    } else { fallback(); }
  } catch(e){ fallback(); }
});

/* ---------- silence timer ---------- */
var C = 2 * Math.PI * 54;
var prog = $('prog'); prog.style.strokeDasharray = C.toFixed(2);
var dur = 180, left = 180, running = false, endAt = 0, tick = null, actx = null, started = false;
function fmt(s){ s = Math.max(0, Math.ceil(s)); var m = Math.floor(s/60), r = s % 60; return m + ':' + (r<10?'0':'') + r; }
function paint(){
  $('clock').textContent = fmt(left);
  prog.style.strokeDashoffset = (C * (1 - left/dur)).toFixed(2);
}
function setChips(disabled){ document.querySelectorAll('.chip').forEach(function(c){ c.disabled = disabled; }); }
function resetTimer(){
  clearInterval(tick); running = false; started = false; left = dur;
  $('tgo').textContent = 'Begin'; $('tstatus').textContent = ''; setChips(false); paint();
}
function chime(){
  try {
    if(!actx) return;
    var t0 = actx.currentTime;
    [[523.25,0],[783.99,.35]].forEach(function(n){
      var o = actx.createOscillator(), g = actx.createGain();
      o.type = 'sine'; o.frequency.value = n[0];
      g.gain.setValueAtTime(0.0001, t0+n[1]);
      g.gain.exponentialRampToValueAtTime(0.07, t0+n[1]+.05);
      g.gain.exponentialRampToValueAtTime(0.0001, t0+n[1]+3.2);
      o.connect(g); g.connect(actx.destination);
      o.start(t0+n[1]); o.stop(t0+n[1]+3.3);
    });
  } catch(e){}
}
function finish(){
  clearInterval(tick); running = false; left = 0; paint();
  $('tgo').textContent = 'Begin again'; $('tstatus').textContent = 'Time. Return gently.'; setChips(false);
  chime();
}
function update(){ left = (endAt - Date.now())/1000; if(left <= 0){ finish(); } else { paint(); } }
$('tgo').addEventListener('click', function(){
  if(running){
    clearInterval(tick); running = false; left = Math.max(0,(endAt - Date.now())/1000);
    this.textContent = 'Resume'; $('tstatus').textContent = 'Paused.'; paint(); return;
  }
  if(left <= 0) left = dur;
  try { if(!actx){ var AC = window.AudioContext || window.webkitAudioContext; if(AC) actx = new AC(); } if(actx && actx.state==='suspended') actx.resume(); } catch(e){}
  endAt = Date.now() + left*1000; running = true; started = true;
  this.textContent = 'Pause'; $('tstatus').textContent = 'Be still.'; setChips(true);
  clearInterval(tick); tick = setInterval(update, 250); update();
});
$('treset').addEventListener('click', resetTimer);
document.querySelectorAll('.chip').forEach(function(c){
  c.addEventListener('click', function(){
    dur = parseInt(c.getAttribute('data-min'),10) * 60;
    document.querySelectorAll('.chip').forEach(function(x){ x.setAttribute('aria-pressed', x===c ? 'true':'false'); });
    resetTimer();
  });
});

/* ---------- start ---------- */
var h = fromHash(); if(h) sel = h;
render();
})();
</script>
</body>
</html>
