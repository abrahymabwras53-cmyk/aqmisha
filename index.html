<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>دفتر الأقمشة</title>
<meta name="theme-color" content="#2c3e8f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="الأقمشة">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icon-192.png">
<link rel="apple-touch-icon" href="apple-touch-icon.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600&family=Readex+Pro:wght@500;700&display=swap">
<style>
/* Layout: one-column phone ledger — sticky header with counts, add sheet, filter chips, a stack of fabric "swatch tags" */
:root{
  --bg:#eef1f4; --surface:#ffffff; --ink:#1b2430; --muted:#5d6a79; --line:#d6dce3;
  --accent:#2c3e8f; --accent-ink:#ffffff; --accent-soft:#e3e7f6;
  --open:#b2560f; --open-soft:#fbeadb; --weighed:#1d7a52; --weighed-soft:#dcf1e6;
  --danger:#b3261e; --danger-soft:#fbe4e2;
  --f-display:"Readex Pro","IBM Plex Sans Arabic",Tahoma,sans-serif;
  --f-body:"IBM Plex Sans Arabic",Tahoma,"Segoe UI",sans-serif;
  --r:14px;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --bg:#12161c; --surface:#1b2129; --ink:#e7ebf0; --muted:#9aa6b4; --line:#2c3440;
  --accent:#8fa2f0; --accent-ink:#0f1530; --accent-soft:#232c4a;
  --open:#f0a868; --open-soft:#3a2716; --weighed:#6fd3a3; --weighed-soft:#16352a;
  --danger:#ff8a80; --danger-soft:#3d1c1a; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#12161c; --surface:#1b2129; --ink:#e7ebf0; --muted:#9aa6b4; --line:#2c3440;
  --accent:#8fa2f0; --accent-ink:#0f1530; --accent-soft:#232c4a;
  --open:#f0a868; --open-soft:#3a2716; --weighed:#6fd3a3; --weighed-soft:#16352a;
  --danger:#ff8a80; --danger-soft:#3d1c1a; color-scheme:dark}

*{box-sizing:border-box}
html,body{background:var(--bg)}
body{color:var(--ink);font-family:var(--f-body);font-size:16px;line-height:1.5;direction:rtl;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:0 96px;margin:0;-webkit-tap-highlight-color:transparent}
:root{padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
[hidden]{display:none!important}
img{max-width:100%}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:10;background:var(--bg)}
.wrap{max-width:560px;margin:0 auto;display:flex;flex-direction:column;gap:14px}
button,input{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}

header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);padding-block:14px 8px;display:flex;flex-direction:column;gap:10px}
.top{display:flex;align-items:center;justify-content:space-between;gap:12px}
h1{font-family:var(--f-display);font-weight:700;font-size:1.5rem;margin:0;letter-spacing:0}
.sync{font-size:.78rem;color:var(--muted)}
.counts{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.count{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:8px 10px;display:flex;flex-direction:column}
.count b{font-family:var(--f-display);font-size:1.3rem;font-variant-numeric:tabular-nums;line-height:1.2}
.count span{font-size:.78rem;color:var(--muted)}

.search{width:100%;padding:11px 14px;border-radius:12px;border:1px solid var(--line);background:var(--surface)}
.chips{display:flex;gap:6px;overflow-x:auto;scrollbar-width:none}
.chip{flex:none;border:1px solid var(--line);background:var(--surface);border-radius:999px;padding:6px 14px;font-size:.9rem}
.chip[aria-pressed="true"]{background:var(--ink);color:var(--bg);border-color:var(--ink)}

/* add form */
.add{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);padding:16px;display:flex;flex-direction:column;gap:12px}
.add h2{font-family:var(--f-display);font-size:1.05rem;margin:0}
.fields{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px}
.fields label{min-width:0}
.fields .full{grid-column:1/-1}
label{display:flex;flex-direction:column;gap:4px;font-size:.85rem;color:var(--muted)}
label input{padding:11px 12px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:1rem;min-width:0;width:100%}
.colorrow{display:flex;align-items:center;gap:8px}
.colorrow input{flex:1}
.dot{width:26px;height:26px;border-radius:50%;border:1px solid var(--line);flex:none;background:var(--swatch,transparent)}
.dot.unknown{background:repeating-linear-gradient(45deg,var(--line) 0 4px,transparent 4px 8px)}
.primary{background:var(--accent);color:var(--accent-ink);border:0;border-radius:12px;padding:13px;font-weight:600;font-size:1rem}
.primary:disabled{opacity:.5}
.ghost{background:transparent;border:1px solid var(--line);border-radius:12px;padding:11px;font-size:.95rem}
.add.editing{border-color:var(--accent);box-shadow:0 0 0 2px var(--accent-soft)}
.side{display:flex;flex-direction:column;align-items:flex-end;gap:2px;flex:none}
.edit{border:0;background:transparent;color:var(--accent);font-size:.85rem;font-weight:600;padding:2px 0}
.err{color:var(--danger);font-size:.85rem;margin:0}

/* list */
.list{display:flex;flex-direction:column;gap:10px;margin:0;padding:0;list-style:none}
.item{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);display:grid;grid-template-columns:10px 1fr;overflow:hidden}
.edge{background:var(--swatch,var(--line))}
.edge.unknown{background:repeating-linear-gradient(0deg,var(--line) 0 6px,transparent 6px 12px)}
.body{padding:12px 14px;display:flex;flex-direction:column;gap:10px;min-width:0}
.row1{display:flex;justify-content:space-between;align-items:flex-start;gap:10px}
.name{font-family:var(--f-display);font-weight:500;font-size:1.1rem;margin:0;overflow-wrap:anywhere}
.meta{display:flex;flex-wrap:wrap;gap:6px 14px;color:var(--muted);font-size:.9rem}
.meta strong{color:var(--ink);font-weight:600;font-variant-numeric:tabular-nums}
.date{font-size:.78rem;color:var(--muted);flex:none}
.status{display:flex;gap:6px;flex-wrap:wrap}
.pill{font-size:.78rem;padding:2px 10px;border-radius:999px;font-weight:600}
.pill.new{background:var(--accent-soft);color:var(--accent)}
.pill.open{background:var(--open-soft);color:var(--open)}
.pill.weighed{background:var(--weighed-soft);color:var(--weighed)}
.actions{display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px}
.act{border:1px solid var(--line);background:transparent;border-radius:10px;padding:9px 4px;font-size:.88rem;font-weight:500}
.act.on-open{background:var(--open-soft);border-color:transparent;color:var(--open)}
.act.on-weighed{background:var(--weighed-soft);border-color:transparent;color:var(--weighed)}
.act.gone{color:var(--danger)}
.actions.two{grid-template-columns:1fr 1fr}
.act.restore{background:var(--accent-soft);border-color:transparent;color:var(--accent)}
.pill.gone{background:var(--danger-soft);color:var(--danger)}
.item.is-gone .name,.item.is-gone .meta{opacity:.75}
.chip-gone span{font-variant-numeric:tabular-nums;opacity:.7;margin-inline-start:4px}
.confirm{display:flex;flex-direction:column;gap:8px;background:var(--danger-soft);border-radius:10px;padding:10px 12px}
.confirm p{margin:0;font-size:.9rem}
.confirm div{display:flex;gap:8px}
.confirm button{flex:1;border-radius:10px;padding:9px;border:0;font-weight:600}
.yes{background:var(--danger);color:var(--surface)}
.no{background:var(--surface);color:var(--ink)}
.empty{text-align:center;color:var(--muted);padding:28px 12px;border:1px dashed var(--line);border-radius:var(--r)}
.empty b{display:block;color:var(--ink);font-family:var(--f-display);margin-bottom:4px}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(20px + env(safe-area-inset-bottom,0px));background:var(--ink);color:var(--bg);padding:10px 18px;border-radius:999px;font-size:.9rem;z-index:20;max-width:calc(100% - 32px)}
@media (prefers-reduced-motion:no-preference){.item{animation:in .18s ease-out}@keyframes in{from{transform:translateY(4px);opacity:.6}}}
.backup{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);padding:16px;display:flex;flex-direction:column;gap:8px;margin-top:10px}
.backup h2{font-family:var(--f-display);font-size:1.05rem;margin:0}
.backup p{margin:0;color:var(--muted);font-size:.9rem}
.backup .note{color:var(--ink);font-weight:500}
.brow{display:grid;grid-template-columns:1fr 1fr;gap:8px}
</style>
</head>
<body>

<div class="wrap">
  <header>
    <div class="top">
      <h1>دفتر الأقمشة</h1>
      <span class="sync" id="sync">جاري التحميل…</span>
    </div>
    <div class="counts">
      <div class="count"><b id="cAll">0</b><span>عندي</span></div>
      <div class="count"><b id="cOpen">0</b><span>مفتوح</span></div>
      <div class="count"><b id="cWeighed">0</b><span>موزون</span></div>
    </div>
  </header>

  <form class="add" id="addForm" autocomplete="off">
    <h2 id="fTitle">تنزيل قماش جديد</h2>
    <div class="fields">
      <label class="full">نوع القماش
        <input id="fType" placeholder="مثلاً: فليس قطن مونس" required>
      </label>
      <label>اللون
        <span class="colorrow"><span class="dot unknown" id="fDot"></span><input id="fColor" placeholder="بيج" required></span>
      </label>
      <label>الوزن
        <input id="fWeight" inputmode="decimal" placeholder="403" required>
      </label>
      <label>عدد الأتواب
        <input id="fRolls" inputmode="numeric" pattern="[0-9]*" placeholder="12">
      </label>
      <label>رقم الصبغة
        <input id="fDye" inputmode="numeric" pattern="[0-9]*" placeholder="4417">
      </label>
      <label class="full">رقم الزبون
        <input id="fCustomer" inputmode="numeric" pattern="[0-9]*" placeholder="215">
      </label>
    </div>
    <p class="err" id="fErr" hidden></p>
    <button class="primary" id="fSave" type="submit">سجّل القماش</button>
    <button class="ghost" id="fCancel" type="button" hidden>إلغاء التعديل</button>
  </form>

  <input class="search" id="q" type="search" placeholder="ابحث بالنوع، اللون، رقم الصبغة أو الزبون">
  <div class="chips" role="group" aria-label="تصفية">
    <button class="chip" data-f="all" aria-pressed="true">الكل</button>
    <button class="chip" data-f="new" aria-pressed="false">جديد</button>
    <button class="chip" data-f="open" aria-pressed="false">مفتوح</button>
    <button class="chip" data-f="notweighed" aria-pressed="false">غير موزون</button>
    <button class="chip" data-f="weighed" aria-pressed="false">موزون</button>
    <button class="chip chip-gone" data-f="gone" aria-pressed="false">لم يعد لدي <span id="cGone">0</span></button>
  </div>

  <ul class="list" id="list"></ul>
  <div class="empty" id="empty"><b>ما في أقمشة مسجلة بعد</b>اكتب نوع القماش ولونه ووزنه فوق واضغط «سجّل القماش».</div>
  <section class="backup" aria-labelledby="bTitle">
    <h2 id="bTitle">النسخة الاحتياطية</h2>
    <p>الأقمشة محفوظة على هالموبايل بس. اعمل نسخة احتياطية كل فترة وابعتها لحالك (واتساب أو الملفات)، لترجّعها إذا تغيّر الموبايل.</p>
    <p class="note" id="backupNote"></p>
    <div class="brow">
      <button class="ghost" id="bExport" type="button">اعمل نسخة احتياطية</button>
      <button class="ghost" id="bImport" type="button">رجّع من نسخة</button>
    </div>
    <input id="fileIn" type="file" accept=".json,application/json" hidden>
  </section>
</div>
<div class="toast" id="toast" hidden></div>

<script>
(function(){
  // Arabic color names → swatch
  const COLORS = [
    [/فسفوري|فوسفوري|نيون/,'#d6ef2c'],[/جنزي|جينز/,'#4a6a8f'],[/عضمي|عظمي/,'#e6dcc8'],[/بيج|بيچ/,'#d9c3a0'],[/كريم/,'#efe3c8'],[/أوف ?وايت|اوف ?وايت|عاجي/,'#f2eee3'],
    [/أبيض|ابيض|بيضاء/,'#fafafa'],[/أسود|اسود|سوداء/,'#1c1c1c'],
    [/رمادي فاتح|سكني فاتح/,'#c4c7cc'],[/رمادي|سكني|رصاصي|فيراني/,'#8a8f96'],[/فحمي|انتراسيت/,'#3c3f44'],
    [/كحلي|نيفي/,'#1f2a4d'],[/سماوي|لبني/,'#9cc8e8'],[/فيروزي|تركواز/,'#2bb3b1'],[/أزرق|ازرق|زرقاء/,'#2f5fb3'],
    [/زيتي/,'#6b6b2e'],[/فستقي/,'#a8c97f'],[/أخضر|اخضر|خضراء/,'#2f8a4c'],
    [/عنابي|خمري|نبيذي|مارون/,'#6e1f2e'],[/أحمر|احمر|حمراء/,'#c62f2f'],[/وردي|زهري|بمبي/,'#efa3bb'],[/فوشي/,'#d62d8a'],
    [/بنفسجي|موف/,'#7b4fa3'],[/ليلكي|لافندر/,'#b8a3d9'],
    [/برتقالي|اورنج|أورنج/,'#e97a2b'],[/خردلي|مسطردي/,'#c99a1e'],[/أصفر|اصفر|صفراء|ليموني/,'#f0cf3a'],
    [/جملي|كاميل/,'#b98a52'],[/بني|شوكولا|قهوائي|بنية/,'#6b4428'],[/سكري/,'#e8dcc6'],[/ذهبي/,'#c8a24a'],[/فضي/,'#bfc3c8']
  ];
  const swatch = c => { c=(c||'').trim(); for(const [re,hex] of COLORS) if(re.test(c)) return hex; return null; };
  const paint = (el,c,cls) => { const h=swatch(c); el.classList.toggle('unknown',!h); if(h) el.style.setProperty('--swatch',h); else el.style.removeProperty('--swatch'); };

  const $ = id => document.getElementById(id);
  const digits=s=>String(s||'').trim().replace(/[٠-٩]/g,d=>'٠١٢٣٤٥٦٧٨٩'.indexOf(d));
  const state = { items: [], filter:'all', q:'', confirming:null, busy:new Set(), editing:null };
  let store = null; // {add, update, remove}

  // ---------- render ----------
  function relDate(ms){
    if(!ms) return '';
    const d=new Date(ms), now=new Date();
    const day=x=>new Date(x.getFullYear(),x.getMonth(),x.getDate()).getTime();
    const diff=Math.round((day(now)-day(d))/864e5);
    const t=d.toLocaleTimeString('ar',{hour:'numeric',minute:'2-digit'});
    if(diff===0) return 'اليوم '+t;
    if(diff===1) return 'أمس '+t;
    return d.toLocaleDateString('ar',{day:'numeric',month:'short'});
  }
  function el(tag,cls,text){const e=document.createElement(tag); if(cls) e.className=cls; if(text!=null) e.textContent=text; return e;}

  function render(){
    const all=state.items.filter(x=>!x.gone);
    const goneAll=state.items.filter(x=>x.gone).sort((a,b)=>(b.goneAt||0)-(a.goneAt||0));
    $('cAll').textContent=all.length;
    $('cOpen').textContent=all.filter(x=>x.opened).length;
    $('cWeighed').textContent=all.filter(x=>x.weighed).length;
    $('cGone').textContent=goneAll.length;
    const q=digits(state.q);
    const f=state.filter;
    const match=x=>!q||(`${x.type} ${x.color} ${x.weight} ${x.dye||''} ${x.customer||''}`).includes(q);
    let shown;
    if(f==='gone') shown=goneAll.filter(match);
    else {
      shown=all.filter(x=>{
        if(f==='new'&&(x.opened||x.weighed)) return false;
        if(f==='open'&&!x.opened) return false;
        if(f==='weighed'&&!x.weighed) return false;
        if(f==='notweighed'&&x.weighed) return false;
        return match(x);
      });
      if(q&&f==='all') shown=shown.concat(goneAll.filter(match));
    }
    const list=$('list'); list.replaceChildren();
    const empty=$('empty');
    if(f==='gone'&&!goneAll.length){ empty.hidden=false; empty.querySelector('b').textContent='ما في شي هون'; empty.lastChild.textContent='لما تضغط «لم يعد لدي» على قماش، بينتقل لهون وبيبقى محفوظ.'; }
    else if(f!=='gone'&&!all.length&&!shown.length&&!q){ empty.hidden=false; empty.querySelector('b').textContent='ما في أقمشة مسجلة بعد'; empty.lastChild.textContent='اكتب نوع القماش ولونه ووزنه فوق واضغط «سجّل القماش».'; }
    else if(!shown.length){ empty.hidden=false; empty.querySelector('b').textContent='ما في نتائج'; empty.lastChild.textContent='جرّب تغيير البحث أو التصفية.'; }
    else empty.hidden=true;

    for(const x of shown){
      const li=el('li','item'+(x.gone?' is-gone':''));
      const edge=el('span','edge'); paint(edge,x.color); li.append(edge);
      const b=el('div','body');
      const r1=el('div','row1');
      const side=el('div','side');
      side.append(el('span','date',relDate(x.createdAt)));
      const be=el('button','edit','تعديل'); be.type='button'; be.onclick=()=>startEdit(x); side.append(be);
      r1.append(el('p','name',x.type), side);
      const meta=el('div','meta');
      const m1=el('span',null,'اللون: '); m1.append(el('strong',null,x.color));
      const m2=el('span',null,'الوزن: '); m2.append(el('strong',null,String(x.weight)));
      const m3=el('span',null,'الأتواب: '); m3.append(el('strong',null,x.rolls!=null&&x.rolls!==''?String(x.rolls):'—'));
      const m4=el('span',null,'الصبغة: '); m4.append(el('strong',null,x.dye?String(x.dye):'—'));
      const m5=el('span',null,'الزبون: '); m5.append(el('strong',null,x.customer?String(x.customer):'—'));
      meta.append(m1,m2,m3,m4,m5);
      const st=el('div','status');
      if(x.gone) st.append(el('span','pill gone','لم يعد لدي'+(x.goneAt?' · '+relDate(x.goneAt):'')));
      if(!x.gone&&!x.opened&&!x.weighed) st.append(el('span','pill new','جديد'));
      if(x.opened) st.append(el('span','pill open','اتفتح'));
      if(x.weighed) st.append(el('span','pill weighed','موزون'));
      b.append(r1,meta,st);

      if(state.confirming===x.id){
        const c=el('div','confirm');
        c.append(el('p',null,`حذف «${x.type} – ${x.color}» نهائياً؟ ما بتقدر ترجعه بعدها.`));
        const row=el('div');
        const yes=el('button','yes','احذف نهائياً'); yes.type='button'; yes.onclick=()=>remove(x);
        const no=el('button','no','تراجع'); no.type='button'; no.onclick=()=>{state.confirming=null;render();};
        row.append(yes,no); c.append(row); b.append(c);
      } else if(x.gone){
        const a=el('div','actions two');
        const br=el('button','act restore','أرجعه للقائمة'); br.type='button'; br.onclick=()=>setGone(x,false);
        const bd=el('button','act gone','حذف نهائي'); bd.type='button'; bd.onclick=()=>{state.confirming=x.id;render();};
        if(state.busy.has(x.id)){br.disabled=bd.disabled=true;}
        a.append(br,bd); b.append(a);
      } else {
        const a=el('div','actions');
        const bo=el('button','act'+(x.opened?' on-open':''), x.opened?'✓ اتفتح':'اتفتح');
        bo.type='button'; bo.setAttribute('aria-pressed',String(!!x.opened)); bo.onclick=()=>toggle(x,'opened');
        const bw=el('button','act'+(x.weighed?' on-weighed':''), x.weighed?'✓ موزون':'موزون');
        bw.type='button'; bw.setAttribute('aria-pressed',String(!!x.weighed)); bw.onclick=()=>toggle(x,'weighed');
        const bg=el('button','act gone','لم يعد لدي'); bg.type='button'; bg.onclick=()=>setGone(x,true);
        if(state.busy.has(x.id)){bo.disabled=bw.disabled=bg.disabled=true;}
        a.append(bo,bw,bg); b.append(a);
      }
      li.append(b); list.append(li);
    }
  }

  let tt; function toast(msg){const t=$('toast'); t.textContent=msg; t.hidden=false; clearTimeout(tt); tt=setTimeout(()=>t.hidden=true,2200);}

  // ---------- actions ----------
  async function toggle(x,field){
    if(!store||state.busy.has(x.id)) return;
    state.busy.add(x.id); render();
    try{ await store.update(x.id,{[field]:!x[field]}); }
    catch(e){ toast('ما انحفظ التغيير، حاول مرة ثانية'); }
    finally{ state.busy.delete(x.id); render(); }
  }
  async function setGone(x,gone){
    if(!store||state.busy.has(x.id)) return;
    state.busy.add(x.id); render();
    try{
      await store.update(x.id, gone?{gone:true,goneAt:Date.now()}:{gone:false,goneAt:null});
      toast(gone?'انتقل لـ«لم يعد لدي» وبقي محفوظ':'رجع للقائمة');
    }catch(e){ toast('ما انحفظ التغيير، حاول مرة ثانية'); }
    finally{ state.busy.delete(x.id); render(); }
  }
  async function remove(x){
    if(!store) return;
    state.confirming=null;
    try{ await store.remove(x.id); toast('انحذف نهائياً'); }
    catch(e){ toast('ما انحذف، حاول مرة ثانية'); render(); }
  }

  const numOr=s=>s===''?null:(isNaN(Number(s))?s:Number(s));
  function clearForm(){
    ['fType','fColor','fWeight','fRolls','fDye','fCustomer'].forEach(id=>$(id).value='');
    paint($('fDot'),''); state.editing=null;
    $('addForm').classList.remove('editing'); $('fTitle').textContent='تنزيل قماش جديد';
    $('fSave').textContent='سجّل القماش'; $('fCancel').hidden=true; $('fErr').hidden=true;
  }
  function startEdit(x){
    state.editing=x.id;
    $('fType').value=x.type||''; $('fColor').value=x.color||''; $('fWeight').value=x.weight!=null?String(x.weight):'';
    $('fRolls').value=x.rolls!=null?String(x.rolls):''; $('fDye').value=x.dye?String(x.dye):''; $('fCustomer').value=x.customer?String(x.customer):'';
    paint($('fDot'),x.color);
    $('addForm').classList.add('editing'); $('fTitle').textContent='تعديل: '+(x.type||'');
    $('fSave').textContent='احفظ التعديل'; $('fCancel').hidden=false;
    $('addForm').scrollIntoView({behavior:'smooth',block:'center'}); $('fRolls').focus({preventScroll:true});
  }
  $('fCancel').addEventListener('click',clearForm);
  $('fColor').addEventListener('input',e=>paint($('fDot'),e.target.value));
  $('addForm').addEventListener('submit',async e=>{
    e.preventDefault();
    const type=$('fType').value.trim(), color=$('fColor').value.trim();
    const wRaw=digits($('fWeight').value).replace(',','.');
    const rRaw=digits($('fRolls').value), dye=digits($('fDye').value), customer=digits($('fCustomer').value);
    const err=$('fErr');
    if(!type||!color||!wRaw){err.textContent='اكتب النوع واللون والوزن.';err.hidden=false;return;}
    const weight=numOr(wRaw), rolls=numOr(rRaw);
    if(!store){err.textContent='الحفظ غير متاح هلق. افتح الصفحة وأنت مسجّل دخول.';err.hidden=false;return;}
    err.hidden=true; $('fSave').disabled=true;
    try{
      if(state.editing){
        const still=state.items.some(x=>x.id===state.editing);
        if(!still){clearForm();toast('هالقماش انحذف من القائمة');return;}
        await store.update(state.editing,{type,color,weight,rolls,dye,customer});
        clearForm(); toast('انحفظ التعديل');
      } else {
        await store.add({type,color,weight,rolls,dye,customer,gone:false,opened:false,weighed:false,createdAt:Date.now()});
        clearForm(); toast('انسجل القماش'); $('fType').focus();
      }
    }catch(e){
      err.textContent = e&&e.code==='quota_exceeded' ? 'القائمة امتلأت. احذف أقمشة ما عادت عندك.' : 'ما انحفظ، تأكد من الإنترنت وحاول مرة ثانية.';
      err.hidden=false;
    }finally{ $('fSave').disabled=false; }
  });
  $('q').addEventListener('input',e=>{state.q=e.target.value;render();});
  document.querySelectorAll('.chip').forEach(c=>c.addEventListener('click',()=>{
    state.filter=c.dataset.f;
    document.querySelectorAll('.chip').forEach(o=>o.setAttribute('aria-pressed',String(o===c)));
    render();
  }));

  render();

  // ---------- storage ----------
  function setItems(arr){ state.items=arr.sort((a,b)=>(b.createdAt||0)-(a.createdAt||0)); render(); }


  // ---------- storage: everything lives on this phone ----------
  const LS={get(k,def){try{const v=JSON.parse(localStorage.getItem(k));return v==null?def:v;}catch(e){return def;}},
            set(k,v){try{localStorage.setItem(k,JSON.stringify(v));return true;}catch(e){return false;}}};
  const DKEY='aqmisha-data-v1', BKEY='aqmisha-lastbackup';
  let data=LS.get(DKEY,[]);
  const newId=()=>'f'+Date.now().toString(36)+Math.random().toString(36).slice(2,7);
  function commit(){ if(!LS.set(DKEY,data)) toast('ما انحفظ! ذاكرة المتصفح ممتلئة أو محظورة'); setItems([...data]); updateBackupNote(); }
  store={
    add:async d=>{ data.push({...d,id:newId()}); commit(); },
    update:async(id,p)=>{ data=data.map(x=>x.id===id?{...x,...p}:x); commit(); },
    remove:async id=>{ data=data.filter(x=>x.id!==id); commit(); }
  };
  try{ navigator.storage&&navigator.storage.persist&&navigator.storage.persist(); }catch(e){}

  function updateBackupNote(){
    const t=LS.get(BKEY,0);
    $('backupNote').textContent = t ? 'آخر نسخة احتياطية: '+relDate(t) : 'ما عملت نسخة احتياطية بعد';
  }
  function setStatus(){
    $('sync').textContent = navigator.onLine===false ? 'بدون إنترنت · شغّال ✓' : 'محفوظ على الموبايل ✓';
  }
  window.addEventListener('online',setStatus); window.addEventListener('offline',setStatus);

  // backup: share the file (WhatsApp, Files…) or download it
  $('bExport').addEventListener('click',async()=>{
    const d=new Date(), stamp=`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
    const name=`aqmisha-backup-${stamp}.json`;
    const json=JSON.stringify({app:'aqmisha',version:1,exportedAt:Date.now(),fabrics:data},null,1);
    const blob=new Blob([json],{type:'application/json'});
    try{
      const file=new File([blob],name,{type:'application/json'});
      if(navigator.canShare&&navigator.canShare({files:[file]})){
        await navigator.share({files:[file],title:'نسخة احتياطية - دفتر الأقمشة'});
        LS.set(BKEY,Date.now()); updateBackupNote(); toast('انعملت النسخة الاحتياطية'); return;
      }
    }catch(e){ if(e&&e.name==='AbortError') return; }
    const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download=name;
    document.body.append(a); a.click(); a.remove(); setTimeout(()=>URL.revokeObjectURL(a.href),4000);
    LS.set(BKEY,Date.now()); updateBackupNote(); toast('انحفظ ملف النسخة الاحتياطية');
  });

  // restore: merge by id (existing entries are updated, new ones added, nothing deleted)
  $('bImport').addEventListener('click',()=>$('fileIn').click());
  $('fileIn').addEventListener('change',async e=>{
    const f=e.target.files&&e.target.files[0]; e.target.value='';
    if(!f) return;
    try{
      const obj=JSON.parse(await f.text());
      const arr=Array.isArray(obj)?obj:obj.fabrics;
      if(!Array.isArray(arr)) throw 0;
      const m=new Map(data.map(x=>[x.id,x])); let added=0, updated=0;
      for(const r of arr){
        if(!r||typeof r!=='object'||!r.type) continue;
        const id=typeof r.id==='string'&&/^[\w-]{1,60}$/.test(r.id)?r.id:newId();
        const clean={id,type:String(r.type),color:String(r.color||''),weight:r.weight??'',rolls:r.rolls??null,
          dye:r.dye!=null?String(r.dye):'',customer:r.customer!=null?String(r.customer):'',
          opened:!!r.opened,weighed:!!r.weighed,gone:!!r.gone,goneAt:r.goneAt||null,createdAt:Number(r.createdAt)||Date.now()};
        if(m.has(id)) updated++; else added++;
        m.set(id,clean);
      }
      data=[...m.values()]; commit();
      toast(`انرجع: ${added} جديد${updated?`، ${updated} محدّث`:''}`);
    }catch(err){ toast('هالملف مش نسخة احتياطية من دفتر الأقمشة'); }
  });

  setStatus(); updateBackupNote(); setItems([...data]);

  // offline support
  if('serviceWorker' in navigator){ window.addEventListener('load',()=>navigator.serviceWorker.register('./sw.js').catch(()=>{})); }

})();
</script>
</body>
</html>
