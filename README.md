<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Kitchen Planner (standalone)</title>
<meta name="claude:search" content="An all-in-one kitchen planner. Plan the week's meals in a table or let AI fill it, build a sorted grocery list from the plan, track a pantry, save and scale recipes, follow step-by-step cook mode with timers, and get daily cooking reminders. Similar to Samsung Food or Mealime.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#faf7f2;--card:#fff;--tx:#2b2620;--mu:#7a7266;--ac:#d9622b;--ac2:#fbe6da;--bd:#e6dfd3;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1c1a17;--card:#27241f;--tx:#f1ece4;--mu:#a39a8c;--ac:#f08a56;--ac2:#3a2a20;--bd:#3b362e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1c1a17;--card:#27241f;--tx:#f1ece4;--mu:#a39a8c;--ac:#f08a56;--ac2:#3a2a20;--bd:#3b362e;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 system-ui,-apple-system,"Segoe UI",sans-serif}
main{max-width:900px;margin:0 auto;padding:16px}
h1{font-size:1.5rem;margin:0}h3{margin:14px 0 6px;font-size:1rem}
.hd{display:flex;justify-content:space-between;align-items:baseline;flex-wrap:wrap}.mu{color:var(--mu);font-size:.9rem}
.today{background:var(--ac2);border:1px solid var(--ac);border-radius:12px;padding:12px 14px;margin:10px 0 14px}
nav{display:flex;gap:6px;margin-bottom:14px;flex-wrap:wrap}
button{font:inherit;color:var(--tx);cursor:pointer}
nav button,.btn{border:1px solid var(--bd);background:var(--card);padding:8px 14px;border-radius:999px}
nav button.on,.btn.pri{background:var(--ac);border-color:var(--ac);color:#fff}.btn:disabled{opacity:.5}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:14px;margin-bottom:14px}
.wrap{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:560px}
th,td{border:1px solid var(--bd);padding:6px;text-align:left}th{background:var(--ac2);font-size:.85rem}
td.day{font-weight:600;white-space:nowrap}.tdy{background:var(--ac2)}
input,textarea,select{width:100%;font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:8px;padding:7px 9px}
td input{border:none;background:transparent;padding:4px}
.row{display:flex;gap:8px;margin:8px 0;flex-wrap:wrap;align-items:center}.row>input{flex:1;min-width:120px}
ul{list-style:none;margin:0;padding:0}
li{display:flex;align-items:center;gap:8px;padding:6px 0;border-bottom:1px solid var(--bd)}
li input[type=text]{flex:1;border:none;background:transparent}li.done input[type=text]{text-decoration:line-through;color:var(--mu)}
li input[type=checkbox]{width:20px;height:20px;accent-color:var(--ac)}
.x{border:none;background:none;color:var(--mu);font-size:1.1rem}
.hide{display:none}.g2{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.rc{border-top:1px solid var(--bd);padding-top:10px;margin-top:10px}.rc:first-child{border:none;margin:0;padding:0}
.pill{display:inline-block;background:var(--ac2);border-radius:999px;padding:2px 10px;font-size:.8rem;margin-right:6px}
#cook{position:fixed;inset:0;background:var(--bg);z-index:9;padding:calc(20px + env(safe-area-inset-top,0px)) 20px 20px;display:flex;flex-direction:column;gap:14px}
#cook .big{font-size:1.5rem;flex:1;overflow:auto}
</style>
</head>
<body>
<main>
<div class="hd"><h1>Kitchen Planner</h1><span class="mu" id="stat"></span></div>
<div class="today" id="today"></div>
<nav id="tabs"></nav>
<div id="view"></div>
</main>
<div id="cook" class="hide"></div>
<script>
const DAYS=["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],MEALS=["Breakfast","Lunch","Dinner"],AIS=["Produce","Meat & Fish","Dairy & Eggs","Pantry","Bakery","Frozen","Other"];
let S={plan:{},list:[],recipes:[],pantry:[],prefs:{diet:"",allergy:"",people:2,key:""},remOn:false,remTime:"16:00",lastNote:"",upd:0};
try{const r=localStorage.getItem("kp2");if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const $=id=>document.getElementById(id);
const h=(t,a={},...k)=>{const e=document.createElement(t);for(const[x,v]of Object.entries(a)){if(x=="class")e.className=v;else if(x.startsWith("on")||x=="value"||x=="checked"||x=="disabled")e[x]=v;else if(v!=null&&v!==false)e.setAttribute(x,v)}k.flat().forEach(c=>e.append(c));return e};
const stat=t=>{$("stat").textContent=t};
let ready=false,syncDoc=null,tmr,view="plan",undo=null;
function save(){S.upd=Date.now();try{localStorage.setItem("kp2",JSON.stringify(S))}catch(e){}clearTimeout(tmr);tmr=setTimeout(push,1200)}
async function push(){if(!syncDoc||!ready)return;try{await syncDoc.set(JSON.parse(JSON.stringify(S)));stat("Synced ✓")}catch(e){stat("Sync failed")}}
async function initSync(){try{const user=await claude.use("user"),db=await claude.use("db");if(!user||!db)return;const id=await user.id();syncDoc=db.doc("data/users/"+id+"/state");const snap=await syncDoc.get();if(snap.metadata&&snap.metadata.fromCache)return;
  if(snap.exists){const d=snap.data();if((d.upd||0)>S.upd){S=Object.assign(S,JSON.parse(JSON.stringify(d)));try{localStorage.setItem("kp2",JSON.stringify(S))}catch(e){}render();banner()}}
  ready=true;stat("Synced ✓");if(!snap.exists)push()}catch(e){}}
async function ai(p){let s=null;try{s=await claude.use("sample")}catch(e){}
  if(s)return s.json(p);
  const k=S.prefs.key;if(!k)throw{code:"nokey"};
  const r=await fetch("https://api.anthropic.com/v1/messages",{method:"POST",headers:{"content-type":"application/json","x-api-key":k,"anthropic-version":"2023-06-01","anthropic-dangerous-direct-browser-access":"true"},body:JSON.stringify({model:"claude-sonnet-5-5",max_tokens:3000,messages:[{role:"user",content:p}]})});
  if(r.status==429)throw{code:"rate_limited"};if(!r.ok)throw{code:"http"};
  const d=await r.json();return JSON.parse(d.content.map(c=>c.text||"").join("").replace(/```json|```/g,"").trim())}
const ctx=()=>"Household: "+S.prefs.people+" people. Diet: "+(S.prefs.diet||"none")+". Allergies/avoid: "+(S.prefs.allergy||"none")+". Pantry already has: "+(S.pantry.join(", ")||"nothing listed")+".";
const emsg=e=>e&&e.code=="nokey"?"Add your Anthropic API key in Settings to use the AI features.":e&&e.code=="na"?"The AI helper isn’t available in this view.":e&&e.code=="rate_limited"?"Too many requests. Try again in a moment.":"That didn’t work. Please try again.";
async function busy(b,label,fn){const o=b.textContent;b.disabled=true;b.textContent=label;try{await fn()}catch(e){alert_(emsg(e))}b.disabled=false;b.textContent=o}
let note="";function alert_(m){note=m;render()}
const todayIdx=()=>(new Date().getDay()+6)%7;
const fmt=n=>String(Math.round(n*100)/100);
const line=(i,f=1)=>(i.q?fmt(i.q*f)+" ":"")+(i.u?i.u+" ":"")+i.n;
const SCHEMA='{"title":string,"time":string,"servings":number,"cal":number (kcal per serving),"ing":[{"q":number,"u":string,"n":string,"a":one of '+JSON.stringify(AIS)+'}],"steps":[{"s":string,"m":number minutes of waiting/cooking or 0}],"tip":string}';

function banner(){const d=DAYS[todayIdx()],g=MEALS.filter(m=>S.plan[d+"|"+m]).map(m=>m+": "+S.plan[d+"|"+m]);
  $("today").textContent=g.length?"Today ("+d+") — "+g.join(" · "):"Nothing planned for today yet. Fill the meal table or tap “Plan my week with AI”."}

const TABS=[["plan","Meal plan"],["shop","Groceries"],["rec","Recipes"],["pan","Pantry"],["chef","AI Chef"],["set","Settings"]];
function tabs(){$("tabs").replaceChildren(...TABS.map(([id,n])=>h("button",{class:view==id?"on":"",onclick:()=>{view=id;note="";tabs();render()}},n)))}
function render(){const v=$("view");v.replaceChildren(...({plan:vPlan,shop:vShop,rec:vRec,pan:vPan,chef:vChef,set:vSet}[view])());
  if(note)v.prepend(h("div",{class:"card"},note))}

function vPlan(){
  const tb=h("table",{},h("tr",{},...["Day",...MEALS].map(x=>h("th",{},x))));
  DAYS.forEach((d,i)=>tb.append(h("tr",{},h("td",{class:"day"+(i==todayIdx()?" tdy":"")},d),...MEALS.map(m=>{const k=d+"|"+m;
    return h("td",{class:i==todayIdx()?"tdy":""},h("input",{value:S.plan[k]||"",placeholder:"…",oninput:e=>{S.plan[k]=e.target.value;save();banner()}}))}))));
  const b1=h("button",{class:"btn pri"},"Plan my week with AI"),b2=h("button",{class:"btn"},"Build grocery list from plan"),b3=h("button",{class:"btn"},"Clear plan");
  b1.onclick=()=>busy(b1,"Planning…",async()=>{const r=await ai(ctx()+" Plan a varied week of breakfast, lunch and dinner. Keep dishes short names. Reply ONLY JSON, no fences, an object whose keys are exactly like \"Monday|Breakfast\" for every day Monday–Sunday and meal Breakfast/Lunch/Dinner, values are dish names.");
    for(const k in r)if(typeof r[k]=="string")S.plan[k]=r[k];save();banner();note="";render()});
  b2.onclick=()=>busy(b2,"Building…",async()=>{const dishes=Object.values(S.plan).filter(Boolean);if(!dishes.length){alert_("Add some meals first.");return}
    const r=await ai(ctx()+" Dishes for the week: "+dishes.join("; ")+". List the ingredients to buy for "+S.prefs.people+" people, merge duplicates into totals, and leave out anything the pantry already has. Reply ONLY JSON, no fences: [{\"t\":\"2 lb chicken\",\"a\":one of "+JSON.stringify(AIS)+"}]");
    r.forEach(x=>{if(x&&x.t&&!S.list.some(l=>l.t.toLowerCase()==x.t.toLowerCase()))S.list.push({t:x.t,a:AIS.includes(x.a)?x.a:"Other",done:false})});save();view="shop";tabs();note="";render()});
  b3.onclick=()=>{if(b3.dataset.s){S.plan={};save();banner();render()}else{b3.dataset.s=1;b3.textContent="Tap again to confirm"}};
  return[h("div",{class:"card"},h("div",{class:"wrap"},tb),h("div",{class:"row"},b1,b2,b3),h("p",{class:"mu"},"Set diet, allergies and household size in Settings so the AI plans for you."))]}

function vShop(){
  const inp=h("input",{placeholder:"Add an item, e.g. 2 lb chicken"}),add=()=>{if(inp.value.trim()){S.list.push({t:inp.value.trim(),a:"Other",done:false});save();render()}};
  inp.onkeydown=e=>{if(e.key=="Enter")add()};
  const box=h("div",{class:"card"},h("div",{class:"row"},inp,h("button",{class:"btn pri",onclick:add},"Add")));
  if(!S.list.length)box.append(h("p",{class:"mu"},"Your list is empty. Build it from the Meal plan tab or a recipe."));
  AIS.forEach(a=>{const items=S.list.map((it,i)=>({it,i})).filter(x=>(x.it.a||"Other")==a);if(!items.length)return;
    box.append(h("h3",{},a),h("ul",{},...items.map(({it,i})=>h("li",{class:it.done?"done":""},
      h("input",{type:"checkbox",checked:it.done,onchange:e=>{it.done=e.target.checked;save();render()}}),
      h("input",{type:"text",value:it.t,onchange:e=>{it.t=e.target.value;save()}}),
      h("button",{class:"x","aria-label":"Delete",onclick:()=>{undo=S.list.splice(i,1)[0];save();render()}},"✕")))))});
  const cp=h("button",{class:"btn"},"Copy list"),row=h("div",{class:"row"},cp,
    h("button",{class:"btn",onclick:()=>{S.list=S.list.filter(i=>{if(i.done&&!S.pantry.includes(i.t))S.pantry.push(i.t);return!i.done});save();render()}},"Move checked to pantry"),
    h("button",{class:"btn",onclick:()=>{S.list=S.list.filter(i=>!i.done);save();render()}},"Remove checked"));
  if(undo)row.append(h("button",{class:"btn",onclick:()=>{S.list.push(undo);undo=null;save();render()}},"Undo delete"));
  cp.onclick=async()=>{const t=S.list.filter(i=>!i.done).map(i=>"• "+i.t).join("\n");try{await navigator.clipboard.writeText(t);cp.textContent="Copied ✓"}catch(e){cp.replaceWith(h("textarea",{rows:6,value:t}))}};
  box.append(row);return[box]}

function recCard(r,saved){
  let sv=r.servings||2;const ul=h("ul"),draw=()=>ul.replaceChildren(...r.ing.map(i=>h("li",{},line(i,sv/(r.servings||2)))));draw();
  const bar=h("div",{class:"row"});
  const mini=(t,f)=>h("button",{class:"btn",onclick:f},t);
  bar.append(mini("−",()=>{sv=Math.max(1,sv-1);sl.textContent=sv+" servings";draw()}));const sl=h("span",{},sv+" servings");bar.append(sl,mini("+",()=>{sv++;sl.textContent=sv+" servings";draw()}));
  const act=h("div",{class:"row"});
  const addB=mini("Add ingredients to list",()=>{let n=0;r.ing.forEach(i=>{if(S.pantry.some(p=>p.toLowerCase()==i.n.toLowerCase()))return;S.list.push({t:line(i,sv/(r.servings||2)),a:AIS.includes(i.a)?i.a:"Other",done:false});n++});save();addB.textContent="Added "+n+" ✓"});
  act.append(h("button",{class:"btn pri",onclick:()=>cook(r)},"Cook mode"),addB,
    mini("Put on today’s dinner",e=>{S.plan[DAYS[todayIdx()]+"|Dinner"]=r.title;save();banner();e.target.textContent="Added ✓"}));
  if(!saved)act.append(mini("Save recipe",e=>{r.id=Date.now();S.recipes.unshift(r);save();e.target.textContent="Saved ✓"}));
  else act.append(mini("Delete",()=>{S.recipes=S.recipes.filter(x=>x!==r);save();render()}));
  return h("div",{class:"rc"},h("h3",{},r.title),h("div",{},h("span",{class:"pill"},r.time||""),r.cal?h("span",{class:"pill"},"≈"+Math.round(r.cal)+" kcal/serving"):""),bar,h("b",{},"Ingredients"),ul,
    h("b",{},"Steps"),h("ol",{},...r.steps.map(s=>h("li",{style:"display:list-item;border:none"},s.s+(s.m?" ("+s.m+" min)":"")))),r.tip?h("p",{class:"mu"},"Tip: "+r.tip):"",act)}
function vRec(){const c=h("div",{class:"card"});if(!S.recipes.length)c.append(h("p",{class:"mu"},"No saved recipes yet. Ask the AI Chef and tap “Save recipe”."));S.recipes.forEach(r=>c.append(recCard(r,true)));return[c]}

let chefOut=null;
function vChef(){
  const q=h("textarea",{rows:3,placeholder:"e.g. Quick vegetarian dinner using chickpeas and spinach"}),go=h("button",{class:"btn pri"},"Get recipe"),pant=h("button",{class:"btn"},"What can I cook from my pantry?");
  const out=h("div");if(chefOut)out.append(recCard(chefOut,false));
  const run=(b,p)=>busy(b,"Cooking up ideas…",async()=>{const r=await ai(ctx()+" "+p+" Reply ONLY JSON, no fences: "+SCHEMA);chefOut=r;note="";render()});
  go.onclick=()=>{if(q.value.trim())run(go,"Request: "+q.value.trim())};
  pant.onclick=()=>run(pant,S.pantry.length?"Suggest one recipe I can make mostly from my pantry.":"Suggest one easy everyday recipe.");
  return[h("div",{class:"card"},h("p",{class:"mu",style:"margin-top:0"},"Ask for a recipe, a substitute or an idea. It respects your Settings."),q,h("div",{class:"row"},go,pant),out)]}

function vPan(){
  const inp=h("input",{placeholder:"Add what you have, e.g. rice, eggs"}),add=()=>{inp.value.split(",").map(x=>x.trim()).filter(Boolean).forEach(x=>S.pantry.push(x));save();render()};
  inp.onkeydown=e=>{if(e.key=="Enter")add()};
  return[h("div",{class:"card"},h("div",{class:"row"},inp,h("button",{class:"btn pri",onclick:add},"Add")),
    S.pantry.length?h("ul",{},...S.pantry.map((p,i)=>h("li",{},h("span",{style:"flex:1"},p),h("button",{class:"x","aria-label":"Remove",onclick:()=>{S.pantry.splice(i,1);save();render()}},"✕")))):h("p",{class:"mu"},"Items here are left off AI-built grocery lists and used for pantry recipe ideas."))]}

function vSet(){
  const f=(l,k,t="text")=>h("label",{},l,h("input",{type:t,value:S.prefs[k]||"",oninput:e=>{S.prefs[k]=t=="number"?Math.max(1,+e.target.value||1):e.target.value;save()}}));
  const perm=h("button",{class:"btn"},"Allow notifications");perm.onclick=()=>{try{Notification.requestPermission().then(p=>{perm.textContent=p=="granted"?"Notifications on ✓":"Notifications blocked"})}catch(e){perm.textContent="Not supported here"}};
  return[h("div",{class:"card"},h("div",{class:"g2"},f("Diet (e.g. vegetarian)","diet"),f("Allergies / avoid","allergy"),f("People in household","people","number")),h("div",{style:"margin-top:10px"},f("Anthropic API key (needed for AI features in this file)","key","password"),h("p",{class:"mu"},"Stored only in this browser on this device. Get a key at console.anthropic.com. AI use is billed to your account.")),
    h("h3",{},"Daily reminder"),h("div",{class:"row"},h("label",{},h("input",{type:"checkbox",style:"width:auto",checked:S.remOn,onchange:e=>{S.remOn=e.target.checked;save()}})," Remind me at "),
    h("input",{type:"time",value:S.remTime,style:"width:auto",onchange:e=>{S.remTime=e.target.value;save()}}),perm),
    h("p",{class:"mu"},"Reminders show as a browser notification while this page is open, and always in the banner at the top. Your data is saved in this browser on this device."))]}

let ct=null;
function cook(r){
  let i=0;const o=$("cook");o.classList.remove("hide");
  const draw=()=>{clearInterval(ct);const s=r.steps[i];o.replaceChildren(h("div",{class:"mu"},r.title+" — step "+(i+1)+" of "+r.steps.length),h("div",{class:"big"},s.s),
    h("div",{class:"row"},s.m?timer(s.m):"",h("button",{class:"btn",disabled:i==0,onclick:()=>{i--;draw()}},"Back"),
    i<r.steps.length-1?h("button",{class:"btn pri",onclick:()=>{i++;draw()}},"Next"):h("button",{class:"btn pri",onclick:close},"Done"),h("button",{class:"btn",onclick:close},"Exit")))};
  const close=()=>{clearInterval(ct);o.classList.add("hide")};
  function timer(m){let left=m*60;const b=h("button",{class:"btn"},"Start "+m+" min timer");b.onclick=()=>{clearInterval(ct);b.disabled=true;ct=setInterval(()=>{left--;b.textContent=Math.floor(left/60)+":"+String(left%60).padStart(2,"0");
    if(left<=0){clearInterval(ct);b.textContent="Time’s up!";try{if(Notification.permission=="granted")new Notification("Timer done")}catch(e){}}},1000)};return b}
  draw()}

setInterval(()=>{if(!S.remOn)return;const n=new Date(),hm=String(n.getHours()).padStart(2,"0")+":"+String(n.getMinutes()).padStart(2,"0"),key=n.toDateString();
  if(hm>=S.remTime&&S.lastNote!=key){S.lastNote=key;save();banner();try{if(Notification.permission=="granted")new Notification("What’s cooking today?",{body:$("today").textContent})}catch(e){}}},30000);
tabs();render();banner();initSync();
</script>
</body>
</html>
