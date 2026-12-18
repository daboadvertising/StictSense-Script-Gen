---
name: story-diamond
description: Screen and strengthen a long-form (10+ minute) YouTube outline or script for the four story transfers (wow fact, feeling, curiosity, proof) on an interactive diamond. Use with Script Gen in Stages 1, 3, 4 and 5, in DIAMOND mode, or whenever the user says "diamond", "screen this script" or "make the story better".
---

# StickSense Story Diamond

Adapted for long-form YouTube (first for StickSense, a strange-true-history channel) from
Kane Kallaway's Story Diamond. Kane's version turns short sales videos into buyers. A
long-form channel sells nothing: its "conversion" is a homepage
viewer who clicks and **watches a 10+ minute video to the end**,
then plays the channel's next video. The rule carries over unchanged: **every script
has to land all four transfers.** A Wikipedia-style retell usually lands two (wow fact
and proof). A story that holds lands all four.

The Script Gen skill and the user's channel-profile.md win wherever they differ from this skill: lane,
voice, retention rules, stages and gates, facts first, no Shorts, no subscribe call
before the payoff.

## The four transfers

| Transfer (JSON key) | For a long-form channel | What it does | The test |
|---|---|---|---|
| **Wow fact** (`value`) | A strange, true, specific fact a homepage viewer (the profile's audience, who knows nothing about the topic) has never heard. | Pays the viewer for staying; it is the lane's "wait, that really happened?" | New, specific, true, and something they'd retell tonight? |
| **Feeling** (`emotion`) | The viewer feels what the person in the story faced: dread, embarrassment, outrage, the absurdity of it. | Makes them care, so they stay through the background facts. | Do they feel it, or just hear about it? |
| **Curiosity** (`curiosity`) | An open question built through contrast: what everyone believed vs. what was really going on. | Holds them past 0:15, past the background section, to the payoff. | Is the big question clear by 0:30 and still open until the payoff? |
| **Proof** (`proof`) | Real, sourced specifics: dates, names, documents, newspapers, court records, what survives today. | Turns "no way" into "wait, really?" and earns the title and thumbnail promise. | Do sourced specifics back the exact thing the title and thumbnail promise? |

**The "ask" is the promise.** In Kane's version Proof justifies the ask. Here Proof
justifies the **promise of the title and thumbnail**, which the payoff (85-95% of the
runtime) must deliver. In the diamond JSON, mark the payoff beat with `"ask": true`; the
widget labels it "Payoff". The end line (within 20 s of the payoff) points to one
specific next video on the channel.

## When to use it

- **Stage 1, pitches**: add one line per idea: `Diamond: W/F/C/P` with a guess 0-3 for
  each. An idea with no surviving records can't reach Proof 2; one with no person to
  stand in for can't reach Feeling 2. Flag those. No widget here.
- **Stage 3, outline**: tag every beat with the transfers it carries. The outline must
  land all four (2+ each) before the GATE. Say the scores in one line.
- **Stage 4, script**: before posting, screen the script silently, apply the fixes,
  re-screen honestly, and publish the diamond (final stage, original scores as
  `before`) as a private page. In the Stage 4 post, give one line of scores, e.g.
  `Diamond: Wow 3 · Feeling 3 · Curiosity 3 · Proof 2 (proof gap: the 1912 letter is
  unsourced; Stage 5 checks it)`, and attach the page.
- **Stage 5, fact check**: every line tagged Proof must be SOLID, or be hedged with
  "reportedly" / "according to". A Proof line that turns out DISPUTED drops that
  corner; say so.
- **DIAMOND mode** (a fifth START mode, or whenever the user pastes a script or names a
  file in `ideas/` and says "diamond", "screen", "make the story better"): run Steps
  1-3 below with the widget at each step.

## Steps (DIAMOND mode)

1. **Screen.** Split the narration into beats (one paragraph or 2-4 sentences each,
   exact words; skip [VISUAL] cues and headers). Find the payoff beat. Tag each beat
   only with transfers it really carries; most carry one or none. Score each transfer
   0-3 (table below), check the order, give the verdict. Show the `screen` stage.
   Outside the widget: how many land, the biggest gap, and what fixing it will do.
2. **Strengthen.** One suggestion per transfer below 3, biggest gap first, plus any
   order breaks. Each is one concrete change: replace beat N or add after beat N, the
   new line in the channel's voice, why in one line, honest gain. Change as few beats as
   possible; for a 10-minute script, at most about 8 changes. Show the `optimize`
   stage with all suggestions on.
3. **The stronger script.** Apply exactly the changes kept ("keep changes: 1, 3"),
   re-screen honestly (don't assume 3s), show the `final` stage with `before`, and save
   the new narration next to the old one in `ideas/` with a `-diamond`
   suffix. If the script was already approved or recorded, say what changed so the user can
   decide whether to re-record. Never overwrite an approved script.

## Scoring (whole script, 0-3)

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Wow fact** | nothing surprising | familiar or vague ("people were shocked") | a real surprise, but generic or buried | specific, new, retellable surprises in every chapter, the strongest at the payoff |
| **Feeling** | no person to care about | a person named, feelings stated flatly | some scenes put us beside them | we're inside the moment: present tense, a physical detail, clear stakes, from the first 5 seconds |
| **Curiosity** | no open question | a light tease, or the answer given away early | a clear believed-vs-real question | the question is raised inside the scene by 0:30, re-hooked every 60-90 s in new words, and held until the payoff |
| **Proof** | no specifics | vague ("records show") | real specifics, but not on the promise itself | dated, named, sourced specifics that back exactly what the title and thumbnail promise |

A transfer **lands** at 2+. 4 of 4: holds to the end. 3: close. 2: a fact list, not a
story yet. 0-1: not holding yet.

**Order check (from the retention rules):**
- Feeling in the first 5 seconds: a character caught mid-act, matching the thumbnail.
- Curiosity opened inside the scene by 0:30. No summary, no "in this video".
- No background block in the first minute; context lands later where the story needs it.
- A wow fact or a turn every 60-90 seconds; each Format B chapter ends on a new question.
- Proof for the promise lands at or before the payoff (85-95%).
- End line within 20 seconds of the payoff, pointing to one next video on the channel.

## Tools to execute each transfer

- *Wow fact*: **term branding** (give the odd thing a name: "the rabbit
  births", "the goat-gland cure") and **contrast** ("everyone assumed A. Actually, B.").
  Save the biggest one for the payoff.
- *Feeling*: **put us in the scene** (present tense, one physical detail: the cold,
  the smell, the crowd), **stakes** (what it costs the person: money, name, life), and
  **thought narration about the viewer** ("You're thinking: surely somebody checked.").
  Never invent a historical person's thoughts or words; say "he must have" only where
  the record supports it.
- *Curiosity*: **contrast words** (but, actually, instead, turns out) and **loop
  openers**, each worded differently ("That wasn't the strangest part." / "The
  answer was in a drawer in London."). Never "Hold that thought", never numbered
  lists or countdowns.
- *Proof*: **embedded truths** (cut "maybe", "might", "probably" from SOLID facts)
  and **named records** ("The court transcript survives.", "The New York Times ran it
  on page one."). Keep "reportedly" / "according to" on DISPUTED details: facts are
  sacred, and a confident wrong fact is worse than a weak corner.

## The honesty rule

Never add facts, numbers, dates, names, quotes, dialogue or sources that aren't in the
research or the fact-checked script. When a stronger line needs a detail you don't
have, research it (web search) and mark it for Stage 5, or write a placeholder
(`[source needed: date of the trial]`). If the story truly has no proof, say Proof
stays weak and the topic may not fit the lane.

## How to talk to the user

Tight: headers, short lines, no filler. Screen honestly; a 1 is a 1. End every step
with the exact next prompt the user can copy (e.g. `Write the stronger script (keep
changes: 1, 2, 4)`).

## The diamond: show it at every DIAMOND step

Start from the template below each time and **change nothing but the JSON** in
`<script type="application/json" id="sd-data">` (valid JSON, double quotes, no
trailing commas, write `<\/` for any `</` inside text).

Show it, in this order of preference:
1. Inline, if the session has an inline HTML widget tool.
2. As a private page (artifact): wrap the template in
   `<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport"
   content="width=device-width,initial-scale=1"><title>StickSense Story Diamond</title></head><body
   style="margin:0 auto;padding:24px;max-width:728px;background:#0B0B0C">…</body></html>`.
   Publish once per script and update the same page at each step.
3. As a file: `ideas/<date>-diamond-<topic>.html` with that wrapper.

**The data:**

```json
{
  "stage": "learn | screen | optimize | final",
  "title": "the video's working title",
  "lines": [
    {"text": "one beat of narration, word for word", "tags": ["emotion","curiosity"]},
    {"text": "…", "tags": []},
    {"text": "the payoff beat", "tags": ["value","proof"], "ask": true}
  ],
  "scores": {"value": 2, "emotion": 1, "curiosity": 2, "proof": 2},
  "reasons": {"value": "one line: why this score", "emotion": "…", "curiosity": "…", "proof": "…"},
  "suggestions": [
    {"transfer": "emotion", "op": "replace", "line": 1, "text": "the exact new line, in the channel's voice",
     "why": "one line, tied to what the transfer does", "gain": 2, "on": true}
  ],
  "before": {"value": 2, "emotion": 1, "curiosity": 2, "proof": 2},
  "next": [{"label": "Write the stronger script", "prompt": "Write the stronger script", "withChoices": true}]
}
```

- Keys stay `value` (wow fact), `emotion` (feeling), `curiosity`, `proof`. Scores 0-3.
- `ask: true` marks the **payoff** beat.
- `suggestions` (optimize only): `op` is `replace` (beat N) or `insert` (after beat N;
  `0` = at the start). Beat numbers refer to the original script. `gain` is honest.
- `before` (final only): the original scores, drawn dashed.
- `next`: one or two buttons. In optimize, `"withChoices": true` adds the kept changes.
  Where buttons can't send messages they show as "Next: tell Claude …".

## The template

Copy this exactly. Only the JSON in the `sd-data` block changes.

```html
<div class="sd" id="sd">
<h2 class="sr-only">StickSense Story Diamond: how strongly a script delivers the four transfers that hold a viewer to the end (wow fact, feeling, curiosity and proof), where each one happens in the script, and suggested changes.</h2>
<style>
.sd{--sd-text:var(--text-primary,#f4f4f2);--sd-muted:var(--text-secondary,#a3a3a0);--sd-line:var(--border,rgba(255,255,255,.12));--sd-line2:var(--border-strong,rgba(255,255,255,.26));--sd-card:var(--surface-1,#171717);--sd-red:#E24B4A;color:var(--sd-text);font-family:var(--font-sans,system-ui,-apple-system,"Segoe UI",sans-serif);font-size:14px;line-height:1.6;padding:.5rem 0}
.sd .sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.sd-head b{font-size:18px;font-weight:500}.sd-head div{font-size:13px;color:var(--sd-muted)}
.sd-steps{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0 10px}
.sd-step{font-size:12px;padding:3px 10px;border-radius:999px;border:0.5px solid var(--sd-line);color:var(--sd-muted)}
.sd-step.on{border-color:var(--sd-red);color:var(--sd-text)}.sd-step.done{color:var(--sd-text)}
.sd-row{display:flex;gap:8px;flex-wrap:wrap;margin:8px 0;align-items:center}
.sd button{font:inherit;font-size:13px;padding:5px 12px;border-radius:8px;border:0.5px solid var(--sd-line2);background:transparent;color:var(--sd-text);cursor:pointer}
.sd button.on{border-color:var(--sd-red);background:rgba(226,75,74,.12)}
.sd-card{background:var(--sd-card);border-radius:12px;padding:14px 16px;margin:10px 0}
.sd-k{font-size:12px;color:var(--sd-muted)}
.sd-chip{display:inline-block;font-size:12px;padding:1px 9px;border-radius:999px;border:0.5px solid currentColor;margin:0 6px 0 0;white-space:nowrap}
.sd-meters{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:8px;margin:6px 0}
.sd-m{font-size:12px;color:var(--sd-muted)}.sd-m b{font-weight:500;color:var(--sd-text)}
.sd-mb{height:5px;border-radius:3px;background:var(--sd-line);overflow:hidden;margin-top:3px}.sd-mb i{display:block;height:5px;transition:width .35s}
.sd-ln{display:flex;gap:10px;padding:6px 8px;border-left:3px solid transparent;border-radius:0;cursor:pointer}
.sd-ln.hl{background:rgba(226,75,74,.10)}
.sd-ln .n{color:var(--sd-muted);font-size:12px;min-width:18px;padding-top:2px}
.sd-ln .t{flex:1;min-width:0;font-family:var(--font-voice,Georgia,serif);font-size:15px;line-height:1.6}
.sd-dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-left:4px;vertical-align:1px}
.sd-sug{display:flex;gap:10px;padding:10px 0;border-top:0.5px solid var(--sd-line)}
.sd-sug input{margin-top:4px;accent-color:#E24B4A;width:16px;height:16px;flex:none}
.sd .cn{cursor:pointer}.sd .cn:focus{outline:none}.sd .cn:focus-visible{outline:1px dashed var(--sd-line2)}
</style>
<div id="sd-head"></div>
<div class="sd-steps" id="sd-steps"></div>
<div class="sd-row" id="sd-demo" style="justify-content:center"></div>
<svg id="sd-svg" width="100%" viewBox="0 0 680 455" role="img" aria-label="Story diamond"></svg>
<div id="sd-verdict"></div>
<div id="sd-panel"></div>
<div id="sd-sugs"></div>
<div id="sd-script"></div>
<div class="sd-row" id="sd-next"></div>
</div>
<script type="application/json" id="sd-data">
{"stage":"learn","title":"","next":[{"label":"Screen a script","prompt":"DIAMOND: screen this script"}]}
</script>
<script>
(function(){
var D=JSON.parse(document.getElementById('sd-data').textContent);
var K=['value','emotion','curiosity','proof'];
var T={
value:{name:'Wow fact',full:'Wow-fact transfer',creates:'Wait, really?',does:'makes them think “wait, that really happened?”',color:'#1D9E75',what:'A strange, true, specific fact a homepage viewer has never heard and would repeat to a friend tonight.',why:'It is the promise of the lane. Each one pays the viewer for staying and resets their attention.',test:'Is it new to them, specific, and true? Would they retell it?',tools:'Term branding: give the odd thing a name. Contrast: “everyone assumed A. Actually, B.”'},
emotion:{name:'Feeling',full:'Feeling transfer',creates:'They care',does:'makes them care what happens',color:'#D4537E',what:'The viewer feels what the person in the story faced: dread, embarrassment, outrage, the absurdity of it. Felt, not described.',why:'A viewer who cares about the person stays through the background facts.',test:'Would they feel it, or just hear about it?',tools:'Put us in the scene: present tense, one physical detail. Stakes: what it costs the person. Thought narration: say what the viewer is thinking right now.'},
curiosity:{name:'Curiosity',full:'Curiosity transfer',creates:'Keeps them watching',does:'keeps them watching',color:'#EF9F27',what:'An open question built through contrast: what everyone believed vs. what was really going on. Opened inside the first scene, held until the payoff.',why:'Holds them past 0:15, past the background section, and to the payoff.',test:'Is the big question clear by 0:30, and still open until the payoff?',tools:'Contrast words: but, actually, instead, turns out. Loop openers, worded differently each time (never “Hold that thought”).'},
proof:{name:'Proof',full:'Proof transfer',creates:'Earns the promise',does:'makes the promise believable',color:'#378ADD',what:'Real, specific evidence: dates, names, documents, newspapers, court records, what survives today.',why:'This lane lives on “it really happened”. Proof turns “no way” into “wait, really?” and pays off the title and thumbnail.',test:'Do sourced specifics back the exact thing the title and thumbnail promise?',tools:'Embedded truths: no “maybe” on SOLID facts; keep “reportedly” on disputed ones. Name the record it comes from.'}};
var STAGES=[['learn','Meet the diamond'],['screen','Screen the script'],['optimize','Strengthen it'],['final','The stronger script']];
var EXAMPLES={ent:{label:'Fact-list script',scores:{value:2,emotion:0,curiosity:1,proof:2}},conv:{label:'Story that holds',scores:{value:3,emotion:3,curiosity:3,proof:3}}};
var C={x:340,y:225,r:158},KS=1,DIR={value:[0,-1],emotion:[1,0],curiosity:[0,1],proof:[-1,0]};
var NS='http://www.w3.org/2000/svg',svg=document.getElementById('sd-svg');
var stage=D.stage||'learn',lines=D.lines||[],sugs=(D.suggestions||[]).map(function(s,i){s._i=i;s._on=s.on!==false;return s;});
var S={corner:null,demo:'ent',view:'new',shown:{value:0,emotion:0,curiosity:0,proof:0},ghost:null,raf:0};
function $(id){return document.getElementById(id);}
function esc(s){return String(s==null?'':s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];});}
function el(n,a,p){var e=document.createElementNS(NS,n);for(var k in a)e.setAttribute(k,a[k]);(p||svg).appendChild(e);return e;}
function pt(k,f){return[C.x+DIR[k][0]*C.r*f,C.y+DIR[k][1]*C.r*f];}
function cl(v){v=+v||0;return Math.max(0,Math.min(3,v));}
function sc(o){var r={};K.forEach(function(k){r[k]=cl(o&&o[k]);});return r;}
function inHost(){return !!getComputedStyle(document.documentElement).getPropertyValue('--text-primary').trim();}
function applied(){return stage==='optimize'?sugs.filter(function(s){return s._on;}):[];}
function current(){
  if(stage==='learn')return sc(EXAMPLES[S.demo].scores);
  var b=sc(D.scores);applied().forEach(function(s){var g=s.gain==null?1:s.gain;if(typeof g==='object'){K.forEach(function(k){if(g[k])b[k]=cl(b[k]+g[k]);});}else if(T[s.transfer])b[s.transfer]=cl(b[s.transfer]+g);});return b;}
function felt(s){return K.filter(function(k){return s[k]>=2;}).length;}
function ghost(){if(stage==='optimize')return sc(D.scores);if(stage==='final'&&D.before)return sc(D.before);return null;}
function built(){
  if(stage!=='optimize'||S.view==='old')return lines.map(function(l){return{text:l.text,tags:l.tags||[],ask:l.ask};});
  var rep={},ins={},out=[];applied().forEach(function(s){var li=(+s.line||0)-1;if(s.op==='replace')rep[li]=s;else(ins[li]=ins[li]||[]).push(s);});
  (ins[-1]||[]).forEach(function(s){out.push({text:s.text,tags:[s.transfer],isNew:true});});
  lines.forEach(function(l,i){var r=rep[i];if(r){var tg=(l.tags||[]).slice();if(tg.indexOf(r.transfer)<0)tg.push(r.transfer);out.push({text:r.text,tags:tg,isNew:true,ask:l.ask});}else out.push({text:l.text,tags:l.tags||[],ask:l.ask});(ins[i]||[]).forEach(function(s){out.push({text:s.text,tags:[s.transfer],isNew:true});});});
  return out;}
function drawStatic(){
  var w=svg.getBoundingClientRect().width||680;KS=Math.max(1,Math.min(1.8,560/w));
  svg.innerHTML='';
  [1/3,2/3,1].forEach(function(f,i){el('polygon',{points:K.map(function(k){return pt(k,f).join(',');}).join(' '),fill:'none',stroke:i===2?'var(--sd-line2)':'var(--sd-line)','stroke-width':i===2?1:0.5,'stroke-dasharray':i===2?'':'3 4'});});
  K.forEach(function(k){var p=pt(k,1);el('line',{x1:C.x,y1:C.y,x2:p[0],y2:p[1],stroke:'var(--sd-line)','stroke-width':0.5});});
  el('polygon',{id:'sd-ghost',points:'',fill:'none',stroke:'var(--sd-muted)','stroke-width':1.5,'stroke-dasharray':'5 4'});
  el('polygon',{id:'sd-poly',points:'',fill:'rgba(226,75,74,.16)',stroke:'#E24B4A','stroke-width':2,'stroke-linejoin':'round'});
  K.forEach(function(k){
    var p=pt(k,1),g=el('g',{class:'cn',tabindex:0,role:'button','aria-label':T[k].full});
    el('circle',{cx:p[0],cy:p[1],r:24,fill:'transparent'},g);
    el('circle',{id:'sd-ring-'+k,cx:p[0],cy:p[1],r:13,fill:'none',stroke:T[k].color,'stroke-width':1.5,opacity:0},g);
    el('circle',{cx:p[0],cy:p[1],r:7,fill:T[k].color},g);
    var f1=14*KS,f2=12*KS,lx=p[0],ly,a='middle',sy;
    if(k==='value'){sy=p[1]-14;ly=sy-f2-4;}if(k==='curiosity'){ly=p[1]+14+f1*0.8;sy=ly+f2+4;}if(k==='emotion'){lx=p[0]+22;a='start';ly=p[1]-4;sy=ly+f2+3;}if(k==='proof'){lx=p[0]-22;a='end';ly=p[1]-4;sy=ly+f2+3;}
    var t1=el('text',{x:lx,y:ly,'text-anchor':a,'font-size':f1,'font-weight':500,fill:'var(--sd-text)',id:'sd-lab-'+k},g);t1.textContent=T[k].name;
    var t2=el('text',{x:lx,y:sy,'text-anchor':a,'font-size':f2,fill:'var(--sd-muted)'},g);t2.textContent=T[k].creates;
    var go=function(){S.corner=S.corner===k?null:k;renderPanel();rings();renderScript();};
    g.addEventListener('click',go);g.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();go();}});
  });
  K.forEach(function(k){el('circle',{id:'sd-v-'+k,r:4.5,fill:T[k].color,stroke:'var(--sd-text)','stroke-width':1,opacity:0});});
}
function rings(){var s=current();K.forEach(function(k){$('sd-ring-'+k).setAttribute('opacity',S.corner===k?1:0);$('sd-lab-'+k).textContent=T[k].name+'  '+s[k]+'/3';});}
function poly(s){return K.map(function(k){return pt(k,Math.max(.05,s[k]/3)).join(',');}).join(' ');}
function animateTo(target){
  cancelAnimationFrame(S.raf);var from={},t0=null,dur=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches?1:380;
  K.forEach(function(k){from[k]=S.shown[k];});
  var g=ghost();$('sd-ghost').setAttribute('points',g?poly(g):'');
  function step(ts){if(t0===null)t0=ts;var u=Math.min(1,(ts-t0)/dur),e=1-Math.pow(1-u,3);
    K.forEach(function(k){S.shown[k]=from[k]+(target[k]-from[k])*e;});
    $('sd-poly').setAttribute('points',poly(S.shown));
    K.forEach(function(k){var p=pt(k,Math.max(.05,S.shown[k]/3)),v=$('sd-v-'+k);v.setAttribute('cx',p[0]);v.setAttribute('cy',p[1]);v.setAttribute('opacity',1);});
    if(u<1)S.raf=requestAnimationFrame(step);}
  S.raf=requestAnimationFrame(step);
}
function verdictText(n){return n===4?'Holds to the end: all four land':n===3?'Close: one transfer missing':n===2?'A fact list, not a story yet':'Not holding yet';}
function renderVerdict(){
  var s=current(),n=felt(s),h='<div style="text-align:center;margin:-6px 0 4px"><span style="font-size:16px;font-weight:500">'+n+' of 4 transfers land</span> <span class="sd-k">· '+(stage==='learn'?esc(EXAMPLES[S.demo].label):verdictText(n))+'</span></div>';
  h+='<div class="sd-meters">'+K.map(function(k){return '<div class="sd-m"><b>'+T[k].name+'</b> '+s[k]+'/3<div class="sd-mb"><i style="width:'+(s[k]/3*100)+'%;background:'+T[k].color+'"></i></div></div>';}).join('')+'</div>';
  h+='<div class="sd-k" style="text-align:center">Fact-list scripts usually hit 2. Scripts that hold to the end hit all 4.</div>';
  $('sd-verdict').innerHTML=h;
}
function renderDemo(){
  if(stage!=='learn'){$('sd-demo').innerHTML='';return;}
  $('sd-demo').innerHTML=['ent','conv'].map(function(k){return '<button data-d="'+k+'" class="'+(S.demo===k?'on':'')+'">'+EXAMPLES[k].label+'</button>';}).join('');
  [].forEach.call($('sd-demo').querySelectorAll('button'),function(b){b.onclick=function(){S.demo=b.getAttribute('data-d');renderDemo();update();};});
}
function renderPanel(){
  var k=S.corner||(stage==='learn'?'value':null),s=current();
  if(!k&&stage!=='learn'){var w=K[0];K.forEach(function(x){if(s[x]<s[w])w=x;});k=w;}
  var t=T[k],r=(D.reasons||{})[k],h='<div class="sd-card" style="border-left:3px solid '+t.color+';border-radius:0">';
  h+='<div style="font-weight:500">'+t.full+' <span class="sd-k">· '+t.does+'</span></div>';
  if(stage!=='learn'){var g0=ghost(),moved=stage==='optimize'&&g0&&g0[k]!==s[k];h+='<div style="margin:6px 0"><span class="sd-chip" style="color:'+t.color+'">'+(moved?g0[k]+' → ':'')+s[k]+'/3</span>'+(r?(moved?'<span class="sd-k">Before: </span>':'')+esc(r):'')+'</div>';
    var nl=built().filter(function(l){return (l.tags||[]).indexOf(k)>=0;}).length;h+='<div class="sd-k">'+(nl?nl+(nl==1?' line carries':' lines carry')+' it (tap the corner to highlight)':'No line carries it yet')+'</div>';}
  h+='<div class="sd-k" style="margin-top:6px">What it is</div><div>'+t.what+'</div>';
  h+='<div class="sd-k" style="margin-top:6px">Why it holds</div><div>'+t.why+'</div>';
  h+='<div class="sd-k" style="margin-top:6px">Test</div><div>'+t.test+'</div>';
  h+='<div class="sd-k" style="margin-top:6px">Execute it better with</div><div>'+t.tools+'</div></div>';
  $('sd-panel').innerHTML=h;
}
function renderSugs(){
  if(stage!=='optimize'||!sugs.length){$('sd-sugs').innerHTML='';return;}
  var on=sugs.filter(function(s){return s._on;}).length;
  var h='<div class="sd-card"><div class="sd-k" style="margin-bottom:2px">Suggested changes · '+on+' of '+sugs.length+' on. Switch them on and off to see the diamond move.</div>';
  sugs.forEach(function(s){var t=T[s.transfer]||T.value,where=s.op==='replace'?'Replace line '+s.line:(+s.line||0)<1?'Add at the start':'Add after line '+s.line,g=typeof s.gain==='number'?s.gain:1;
    h+='<label class="sd-sug"><input type="checkbox" data-s="'+s._i+'"'+(s._on?' checked':'')+'><div style="flex:1;min-width:0"><div><span class="sd-chip" style="color:'+t.color+'">'+t.name+' +'+g+'</span><span class="sd-k">'+where+'</span></div><div style="margin-top:4px;font-family:var(--font-voice,Georgia,serif);font-size:15px">'+esc(s.text)+'</div>'+(s.why?'<div class="sd-k">'+esc(s.why)+'</div>':'')+'</div></label>';});
  $('sd-sugs').innerHTML=h+'</div>';
  [].forEach.call($('sd-sugs').querySelectorAll('input[data-s]'),function(c){c.onchange=function(){sugs[+c.getAttribute('data-s')]._on=c.checked;update();};});
}
function renderScript(){
  if(stage==='learn'||!lines.length){$('sd-script').innerHTML='';return;}
  var L=built(),h='<div class="sd-card"><div class="sd-row" style="margin:0 0 6px;justify-content:space-between"><span class="sd-k">'+(stage==='final'?'The stronger script':'The script, screened')+' · tap a corner to highlight it</span>';
  if(stage==='optimize')h+='<span>'+[['old','Original'],['new','With changes']].map(function(v){return '<button data-v="'+v[0]+'" class="'+(S.view===v[0]?'on':'')+'" style="font-size:12px;padding:3px 10px;margin-left:6px">'+v[1]+'</button>';}).join('')+'</span>';
  if(stage==='final')h+='<button id="sd-copy" style="font-size:12px;padding:3px 10px">Copy script</button>';
  h+='</div>';
  L.forEach(function(l,i){var tg=l.tags||[],c=tg.length?T[tg[0]].color:'transparent',hl=S.corner&&tg.indexOf(S.corner)>=0;
    h+='<div class="sd-ln'+(hl?' hl':'')+'" style="border-left-color:'+c+'"><span class="n">'+(i+1)+'</span><span class="t">'+esc(l.text)+'</span><span style="white-space:nowrap">'+tg.map(function(k){return T[k]?'<span class="sd-dot" title="'+T[k].full+'" style="background:'+T[k].color+'"></span>':'';}).join('')+(l.ask?' <span class="sd-chip" style="color:var(--sd-red)">Payoff</span>':'')+(l.isNew?' <span class="sd-chip" style="color:var(--sd-muted)">New</span>':'')+'</span></div>';});
  var miss=K.filter(function(k){return !L.some(function(l){return (l.tags||[]).indexOf(k)>=0;});});
  if(miss.length)h+='<div class="sd-k" style="margin-top:6px">Missing anywhere in the script: '+miss.map(function(k){return T[k].name.toLowerCase();}).join(', ')+'</div>';
  if(!L.some(function(l){return l.ask;}))h+='<div class="sd-k" style="color:var(--sd-red)">No payoff marked. Proof has no promise to earn yet.</div>';
  $('sd-script').innerHTML=h+'</div>';
  [].forEach.call($('sd-script').querySelectorAll('[data-v]'),function(b){b.onclick=function(){S.view=b.getAttribute('data-v');renderScript();};});
  var cp=$('sd-copy');if(cp)cp.onclick=function(){var txt=L.map(function(l){return l.text;}).join('\n');try{navigator.clipboard.writeText(txt).then(function(){cp.textContent='Copied';},function(){cp.textContent='Select and copy the lines above';});}catch(e){cp.textContent='Select and copy the lines above';}};
}
function renderHead(){
  if(inHost()){$('sd-head').innerHTML='';return;}
  $('sd-head').innerHTML='<div class="sd-head"><b>StickSense Story Diamond'+(D.title?' · '+esc(D.title):'')+'</b><div>Turn clicks into watch time: every script has to hit all four.</div></div>';
}
function renderSteps(){var i=STAGES.map(function(s){return s[0];}).indexOf(stage);$('sd-steps').innerHTML=STAGES.map(function(s,j){return '<span class="sd-step'+(j===i?' on':j<i?' done':'')+'">'+(j<i?'✓ ':(j+1)+' ')+s[1]+'</span>';}).join('');}
function renderNext(){var n=D.next||[],can=typeof window.sendPrompt==='function';$('sd-next').innerHTML=n.map(function(x,i){return can?'<button data-n="'+i+'">'+esc(x.label)+' ↗</button>':'<span class="sd-k">Next: tell Claude “'+esc(x.prompt)+'”</span>';}).join('');if(can)[].forEach.call($('sd-next').querySelectorAll('button'),function(b){b.onclick=function(){var x=n[+b.getAttribute('data-n')],p=x.prompt;if(stage==='optimize'&&x.withChoices){p+=' (keep changes: '+sugs.filter(function(s){return s._on;}).map(function(s){return s._i+1;}).join(', ')+')';}window.sendPrompt(p);};});}
function update(){renderVerdict();renderPanel();rings();renderSugs();renderScript();animateTo(current());svg.setAttribute('aria-label','Story diamond. '+felt(current())+' of 4 transfers land.');}
if(stage==='optimize'||stage==='final'){$('sd-script').parentNode.insertBefore($('sd-panel'),$('sd-script').nextSibling);}
drawStatic();renderHead();renderSteps();renderDemo();renderNext();update();
var lastK=KS;window.addEventListener('resize',function(){var w=svg.getBoundingClientRect().width||680,nk=Math.max(1,Math.min(1.8,560/w));if(Math.abs(nk-lastK)>0.05){lastK=nk;drawStatic();S.shown={value:0,emotion:0,curiosity:0,proof:0};update();}});
})();
</script>
```