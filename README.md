<!DOCTYPE html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="description" content="Harvey’s Christmas list: a live countdown to Christmas and a wish list with links to every gift.">
<title>Harvey’s Christmas List</title>
<style>
:root{
  --bg:#060a14;--bg2:#0d1530;--surface:rgba(255,255,255,.05);--surface2:rgba(255,255,255,.09);
  --border:rgba(255,255,255,.13);--text:#eaf1ff;--muted:#93a3c6;
  --a:#4de1ff;--b:#ff4d6d;--c:#7cffb2;--glow:rgba(77,225,255,.35);--grid:rgba(255,255,255,.04);
  --input:rgba(0,0,0,.35);--onaccent:#04101c;
  color-scheme:dark;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:light){
  :root:not([data-theme="dark"]){
    --bg:#f3f6fd;--bg2:#e3ebfb;--surface:rgba(255,255,255,.75);--surface2:#fff;
    --border:rgba(10,30,70,.14);--text:#0c1730;--muted:#52627f;
    --a:#0077c2;--b:#d6264a;--c:#0b8a54;--glow:rgba(0,119,194,.25);--grid:rgba(10,30,70,.05);
    --input:rgba(255,255,255,.9);--onaccent:#fff;color-scheme:light;
  }
}
:root[data-theme="light"]{
  --bg:#f3f6fd;--bg2:#e3ebfb;--surface:rgba(255,255,255,.75);--surface2:#fff;
  --border:rgba(10,30,70,.14);--text:#0c1730;--muted:#52627f;
  --a:#0077c2;--b:#d6264a;--c:#0b8a54;--glow:rgba(0,119,194,.25);--grid:rgba(10,30,70,.05);
  --input:rgba(255,255,255,.9);--onaccent:#fff;color-scheme:light;
}
:root[data-theme="dark"]{color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:border-box}
body{
  margin:0;min-height:100vh;color:var(--text);background-color:var(--bg);
  font-family:"Segoe UI",system-ui,-apple-system,"Helvetica Neue",Arial,sans-serif;line-height:1.5;
  background-image:
    radial-gradient(60rem 30rem at 15% -10%,var(--glow),transparent 60%),
    radial-gradient(50rem 28rem at 95% 10%,rgba(255,77,109,.18),transparent 60%),
    linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);
  background-size:auto,auto,44px 44px,44px 44px;background-attachment:fixed;
}
.snow{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0}
.snow i{position:absolute;top:-10px;width:4px;height:4px;border-radius:50%;background:var(--text);opacity:.5;animation:fall linear infinite}
@keyframes fall{to{transform:translateY(105vh) translateX(30px)}}
.snow i:nth-child(1){left:6%;animation-duration:14s}.snow i:nth-child(2){left:16%;animation-duration:19s;animation-delay:-6s}
.snow i:nth-child(3){left:27%;animation-duration:16s;animation-delay:-3s}.snow i:nth-child(4){left:38%;animation-duration:22s;animation-delay:-9s}
.snow i:nth-child(5){left:49%;animation-duration:15s;animation-delay:-12s}.snow i:nth-child(6){left:58%;animation-duration:20s;animation-delay:-2s}
.snow i:nth-child(7){left:67%;animation-duration:17s;animation-delay:-8s}.snow i:nth-child(8){left:76%;animation-duration:23s;animation-delay:-5s}
.snow i:nth-child(9){left:85%;animation-duration:18s;animation-delay:-11s}.snow i:nth-child(10){left:94%;animation-duration:21s;animation-delay:-1s}
.wrap{position:relative;z-index:1;max-width:1000px;margin:0 auto;padding:28px 20px 64px}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:36px}
.brand{font-size:.8rem;letter-spacing:.22em;text-transform:uppercase;color:var(--muted)}
.brand b{color:var(--a)}
button,input,textarea{font:inherit;color:inherit}
.btn{cursor:pointer;border:1px solid var(--border);background:var(--surface);border-radius:12px;padding:9px 16px;transition:transform .15s,border-color .2s,background .2s}
.btn:hover{border-color:var(--a);background:var(--surface2)}
.btn:active{transform:scale(.97)}
.btn:focus-visible,input:focus-visible,textarea:focus-visible,a:focus-visible{outline:2px solid var(--a);outline-offset:2px}
.btn.primary{background:linear-gradient(135deg,var(--a),var(--c));color:var(--onaccent);border:0;font-weight:700;box-shadow:0 8px 28px -8px var(--glow)}
.btn.danger:hover{border-color:var(--b);color:var(--b)}
h1{font-size:clamp(2.2rem,7vw,4.2rem);line-height:1.05;margin:0 0 10px;letter-spacing:-.03em;font-weight:800}
h1 span{background:linear-gradient(90deg,var(--a),var(--c),var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{color:var(--muted);max-width:52ch;margin:0 0 28px}
.card{background:var(--surface);border:1px solid var(--border);border-radius:22px;padding:22px;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
.count{margin-bottom:28px;text-align:center}
.count h2{margin:0 0 16px;font-size:.8rem;font-weight:600;letter-spacing:.22em;text-transform:uppercase;color:var(--muted)}
.clock{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.unit{background:var(--input);border:1px solid var(--border);border-radius:16px;padding:16px 6px}
.num{display:block;font-size:clamp(2rem,9vw,4rem);font-weight:800;font-variant-numeric:tabular-nums;letter-spacing:-.02em;line-height:1;color:var(--a);text-shadow:0 0 24px var(--glow)}
.lbl{display:block;margin-top:8px;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted)}
.merry{display:none;font-size:clamp(1.8rem,7vw,3rem);font-weight:800;color:var(--c)}
.count.done .clock{display:none}.count.done .merry{display:block}
.grid{display:grid;grid-template-columns:minmax(0,1fr);gap:20px}
@media (min-width:860px){.grid{grid-template-columns:340px minmax(0,1fr);align-items:start}}
h3{margin:0 0 14px;font-size:1.05rem}
label{display:block;font-size:.8rem;color:var(--muted);margin:12px 0 5px}
input,textarea{width:100%;background:var(--input);border:1px solid var(--border);border-radius:12px;padding:11px 13px}
input::placeholder,textarea::placeholder{color:var(--muted);opacity:.7}
textarea{resize:vertical;min-height:70px}
.row{display:flex;gap:10px;margin-top:16px;flex-wrap:wrap}
.err{color:var(--b);font-size:.85rem;min-height:1.2em;margin:8px 0 0}
.stats{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:14px}
.pill{font-size:.85rem;padding:5px 12px;border-radius:99px;border:1px solid var(--border);background:var(--input);color:var(--muted)}
.pill b{color:var(--text)}
.bar{height:6px;border-radius:9px;background:var(--input);overflow:hidden;margin-bottom:16px}
.bar div{height:100%;width:0;background:linear-gradient(90deg,var(--a),var(--c));transition:width .4s}
.filters{display:flex;gap:8px;margin-bottom:14px;flex-wrap:wrap}
.filters .btn{padding:6px 14px;font-size:.85rem}
.filters .btn[aria-pressed="true"]{border-color:var(--a);color:var(--a)}
ul{list-style:none;margin:0;padding:0;display:grid;gap:10px}
.item{display:grid;grid-template-columns:auto 1fr auto;gap:12px;align-items:start;background:var(--input);border:1px solid var(--border);border-radius:16px;padding:14px;transition:border-color .2s}
.item:hover{border-color:var(--a)}
.item.got .name{text-decoration:line-through;color:var(--muted)}
.item.got{opacity:.7}
.tick{width:22px;height:22px;margin-top:2px;accent-color:var(--c);cursor:pointer}
.name{font-weight:650;overflow-wrap:anywhere}
.meta{font-size:.85rem;color:var(--muted);overflow-wrap:anywhere}
.price{color:var(--c);font-weight:600}
.item a{color:var(--a);text-decoration:none;font-size:.85rem;display:inline-block;margin-top:4px}
.item a:hover{text-decoration:underline}
.acts{display:flex;gap:6px}
.acts .btn{padding:6px 10px;font-size:.8rem}
.empty{text-align:center;color:var(--muted);padding:28px 8px}
footer{margin-top:36px;text-align:center;color:var(--muted);font-size:.8rem}
@media (max-width:520px){.item{grid-template-columns:auto 1fr}.acts{grid-column:1/-1}.clock{gap:6px}.card{padding:16px}}
@media (prefers-reduced-motion:reduce){.snow{display:none}*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div class="snow" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
<div class="wrap">
  <header class="top">
    <div class="brand"><b>◆</b> Xmas / 2026 / Wish list</div>
    <button class="btn" id="theme" type="button" aria-label="Toggle light and dark theme">◐ Theme</button>
  </header>

  <h1>Harvey’s <span>Christmas List</span></h1>
  <p class="sub">Everything on my wish list in one place, with a link to each gift. Tick things off as they’re bought.</p>

  <section class="card count" id="count" aria-label="Countdown to Christmas">
    <h2 id="countTitle">Time until Christmas</h2>
    <div class="clock" role="timer">
      <div class="unit"><span class="num" id="d">--</span><span class="lbl">Days</span></div>
      <div class="unit"><span class="num" id="h">--</span><span class="lbl">Hours</span></div>
      <div class="unit"><span class="num" id="m">--</span><span class="lbl">Minutes</span></div>
      <div class="unit"><span class="num" id="s">--</span><span class="lbl">Seconds</span></div>
    </div>
    <div class="merry">🎄 Merry Christmas, Harvey! 🎁</div>
  </section>

  <div class="grid">
    <section class="card" aria-labelledby="formTitle">
      <h3 id="formTitle">Add a gift</h3>
      <form id="form" novalidate>
        <label for="fName">Gift name *</label>
        <input id="fName" maxlength="80" autocomplete="off" placeholder="e.g. Wireless headphones" required>
        <label for="fPrice">Price (£, optional)</label>
        <input id="fPrice" type="number" min="0" max="100000" step="0.01" inputmode="decimal" placeholder="49.99">
        <label for="fLink">Link (optional)</label>
        <input id="fLink" type="url" maxlength="500" autocomplete="off" placeholder="https://shop.example/product">
        <label for="fNote">Note (optional)</label>
        <textarea id="fNote" maxlength="200" placeholder="Colour, size, model…"></textarea>
        <p class="err" id="err" role="alert"></p>
        <div class="row">
          <button class="btn primary" id="save" type="submit">Add to list</button>
          <button class="btn" id="cancel" type="button" hidden>Cancel</button>
        </div>
      </form>
    </section>

    <section class="card" aria-labelledby="listTitle">
      <h3 id="listTitle">The list</h3>
      <div class="stats" aria-live="polite">
        <span class="pill"><b id="sCount">0</b> gifts</span>
        <span class="pill"><b id="sGot">0</b> got</span>
        <span class="pill">Left to buy <b id="sLeft">£0.00</b></span>
      </div>
      <div class="bar" aria-hidden="true"><div id="prog"></div></div>
      <div class="filters" role="group" aria-label="Filter list">
        <button class="btn" type="button" data-f="all" aria-pressed="true">All</button>
        <button class="btn" type="button" data-f="todo" aria-pressed="false">To get</button>
        <button class="btn" type="button" data-f="got" aria-pressed="false">Got</button>
        <button class="btn danger" type="button" id="clear" style="margin-left:auto">Clear all</button>
      </div>
      <ul id="list"></ul>
    </section>
  </div>
  <footer>Made for Harvey 🎅 · Your list is saved in this browser</footer>
</div>

<script>
(function(){
  "use strict";
  var KEY="harvey-xmas-list-v1";
  var $=function(id){return document.getElementById(id)};
  var items=[],filter="all",editId=null,clearTimer=null;
  var fmt=new Intl.NumberFormat("en-GB",{style:"currency",currency:"GBP"});

  /* ---------- storage ---------- */
  function load(){
    try{var r=localStorage.getItem(KEY);if(r){var p=JSON.parse(r);if(Array.isArray(p))return p}}catch(e){}
    return [
      {id:"a1",name:"Example: Wireless headphones",price:59.99,link:"",note:"Edit or delete me",got:false},
      {id:"a2",name:"Example: Lego set",price:34.5,link:"",note:"Replace with your own gifts",got:false}
    ];
  }
  function save(){try{localStorage.setItem(KEY,JSON.stringify(items))}catch(e){}}

  /* ---------- countdown ---------- */
  var pad=function(n){return String(n).padStart(2,"0")};
  function tick(){
    var now=new Date(),y=now.getFullYear();
    var start=new Date(y,11,25,0,0,0),end=new Date(y,11,26,0,0,0);
    var box=$("count");
    if(now>=start&&now<end){box.classList.add("done");$("countTitle").textContent="It’s here!";return}
    box.classList.remove("done");
    var target=now>=end?new Date(y+1,11,25,0,0,0):start;
    $("countTitle").textContent="Time until Christmas "+target.getFullYear();
    var diff=Math.max(0,target-now),sec=Math.floor(diff/1000);
    $("d").textContent=Math.floor(sec/86400);
    $("h").textContent=pad(Math.floor(sec%86400/3600));
    $("m").textContent=pad(Math.floor(sec%3600/60));
    $("s").textContent=pad(sec%60);
  }

  /* ---------- helpers ---------- */
  function cleanLink(v){
    v=v.trim();if(!v)return "";
    if(!/^https?:\/\//i.test(v))v="https://"+v;
    try{var u=new URL(v);if(u.protocol!=="http:"&&u.protocol!=="https:")return null;if(u.hostname.indexOf(".")<0)return null;return u.href}catch(e){return null}
  }
  function el(tag,cls,text){var e=document.createElement(tag);if(cls)e.className=cls;if(text!=null)e.textContent=text;return e}

  /* ---------- render ---------- */
  function render(){
    var list=$("list");list.textContent="";
    var shown=items.filter(function(i){return filter==="all"||(filter==="got"?i.got:!i.got)});
    if(!shown.length){list.appendChild(el("li","empty",items.length?"Nothing here yet.":"Your list is empty. Add your first gift!"))}
    shown.forEach(function(i){
      var li=el("li","item"+(i.got?" got":""));
      var cb=el("input","tick");cb.type="checkbox";cb.checked=i.got;cb.setAttribute("aria-label","Mark "+i.name+" as got");
      cb.addEventListener("change",function(){i.got=cb.checked;save();render()});
      var body=el("div");
      body.appendChild(el("div","name",i.name));
      if(i.price!=null){var m=el("div","meta");m.appendChild(el("span","price",fmt.format(i.price)));body.appendChild(m)}
      if(i.note)body.appendChild(el("div","meta",i.note));
      if(i.link){
        var a=el("a",null,"View product ↗");a.href=i.link;a.target="_blank";a.rel="noopener noreferrer nofollow";
        body.appendChild(a);
      }
      var acts=el("div","acts");
      var ed=el("button","btn","Edit");ed.type="button";ed.addEventListener("click",function(){startEdit(i.id)});
      var rm=el("button","btn danger","Remove");rm.type="button";rm.setAttribute("aria-label","Remove "+i.name);
      rm.addEventListener("click",function(){items=items.filter(function(x){return x.id!==i.id});if(editId===i.id)resetForm();save();render()});
      acts.appendChild(ed);acts.appendChild(rm);
      li.appendChild(cb);li.appendChild(body);li.appendChild(acts);list.appendChild(li);
    });
    var got=items.filter(function(i){return i.got}).length;
    var left=items.reduce(function(s,i){return s+(i.got||i.price==null?0:i.price)},0);
    $("sCount").textContent=items.length;$("sGot").textContent=got;$("sLeft").textContent=fmt.format(left);
    $("prog").style.width=(items.length?Math.round(got/items.length*100):0)+"%";
  }

  /* ---------- form ---------- */
  function resetForm(){
    editId=null;$("form").reset();$("err").textContent="";
    $("formTitle").textContent="Add a gift";$("save").textContent="Add to list";$("cancel").hidden=true;
  }
  function startEdit(id){
    var i=items.filter(function(x){return x.id===id})[0];if(!i)return;
    editId=id;$("fName").value=i.name;$("fPrice").value=i.price==null?"":i.price;
    $("fLink").value=i.link||"";$("fNote").value=i.note||"";$("err").textContent="";
    $("formTitle").textContent="Edit gift";$("save").textContent="Save changes";$("cancel").hidden=false;
    $("fName").focus();$("form").scrollIntoView({behavior:"smooth",block:"center"});
  }
  $("form").addEventListener("submit",function(e){
    e.preventDefault();
    var name=$("fName").value.trim();
    if(!name){$("err").textContent="Please enter a gift name.";$("fName").focus();return}
    var priceRaw=$("fPrice").value.trim(),price=null;
    if(priceRaw!==""){price=parseFloat(priceRaw);if(!isFinite(price)||price<0){$("err").textContent="Please enter a valid price.";return}price=Math.round(price*100)/100}
    var link=cleanLink($("fLink").value);
    if(link===null){$("err").textContent="That link doesn’t look right. Try a full web address.";$("fLink").focus();return}
    var note=$("fNote").value.trim();
    if(editId){
      items.forEach(function(i){if(i.id===editId){i.name=name;i.price=price;i.link=link;i.note=note}});
    }else{
      items.unshift({id:Date.now().toString(36)+Math.random().toString(36).slice(2,7),name:name,price:price,link:link,note:note,got:false});
    }
    save();resetForm();render();
  });
  $("cancel").addEventListener("click",resetForm);

  /* ---------- filters, clear, theme ---------- */
  Array.prototype.forEach.call(document.querySelectorAll("[data-f]"),function(b){
    b.addEventListener("click",function(){
      filter=b.getAttribute("data-f");
      Array.prototype.forEach.call(document.querySelectorAll("[data-f]"),function(x){x.setAttribute("aria-pressed",x===b?"true":"false")});
      render();
    });
  });
  $("clear").addEventListener("click",function(){
    var b=$("clear");
    if(b.dataset.armed){items=[];save();resetForm();render();b.textContent="Clear all";delete b.dataset.armed;clearTimeout(clearTimer);return}
    b.dataset.armed="1";b.textContent="Tap again to confirm";
    clearTimer=setTimeout(function(){b.textContent="Clear all";delete b.dataset.armed},3500);
  });
  $("theme").addEventListener("click",function(){
    var r=document.documentElement,cur=r.getAttribute("data-theme");
    if(!cur)cur=window.matchMedia&&window.matchMedia("(prefers-color-scheme: light)").matches?"light":"dark";
    r.setAttribute("data-theme",cur==="light"?"dark":"light");
  });

  items=load();render();tick();setInterval(tick,1000);
})();
</script>
</body>
</html>
