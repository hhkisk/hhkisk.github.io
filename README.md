<!doctype html><html lang="cs"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>body{margin:0}[hidden]{display:none!important}</style></head><body>
<title id="ttl">Hugovo portfolio</title>
<meta id="m1" name="claude:search" content="Osobní jednostránkové portfolio studenta informatiky a informačních studií v češtině. Obsahuje studium, reflexe předmětů, scénáře, zájmy, cíle a vizi budoucího já.">
<meta id="m2" name="claude:viewport-fit-sides" content="cover">
<link id="font" rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,800&amp;family=Source+Sans+3:wght@400;600&amp;display=swap">
<style id="css">
/* Layout: atlasová stránka; hero text + terč, pod tím sekce s nadpisem vlevo a obsahem vpravo */
:root{--bg:#eef2f1;--card:#fbfcfb;--ink:#14262f;--muted:#4f636c;--line:#c5d2d1;--red:#c22f38;--green:#1d7355;--cream:#eadfc4;--dark:#17232a;
--display:"Bricolage Grotesque","Trebuchet MS",sans-serif;--body:"Source Sans 3","Segoe UI",sans-serif}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e1a20;--card:#16262e;--ink:#e6eeec;--muted:#9fb3b8;--line:#2c4049;--red:#ff6a6f;--green:#57c69c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0e1a20;--card:#16262e;--ink:#e6eeec;--muted:#9fb3b8;--line:#2c4049;--red:#ff6a6f;--green:#57c69c;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
body{background:var(--bg);color:var(--ink);font:1.075rem/1.6 var(--body)}
.wrap{max-width:68rem;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
h1,h2,h3{font-family:var(--display);line-height:1.1;margin:0;text-wrap:balance}
p,ul{margin:0}
a{color:inherit}
a:focus-visible,button:focus-visible,svg:focus-visible{outline:3px solid var(--red);outline-offset:3px}
nav{display:flex;flex-wrap:wrap;gap:.35rem 1.4rem;padding-block:1rem;border-bottom:1px solid var(--line);font-weight:600}
nav a{text-decoration:none}
nav a:hover{color:var(--red)}
header{display:grid;grid-template-columns:1.25fr 1fr;gap:2.5rem;align-items:center;padding-block:3rem}
h1{font-size:clamp(3rem,9vw,6rem);font-weight:800;letter-spacing:-.02em}
h1 span{color:var(--red)}
.lead{font-size:1.3rem;max-width:32ch;margin-top:1rem;color:var(--muted)}
.board{text-align:center}
.board svg{width:100%;max-width:340px;cursor:crosshair;touch-action:manipulation}
.score{font-family:var(--display);font-weight:500;font-variant-numeric:tabular-nums;min-height:1.6em}
button{font:600 .95rem var(--body);background:none;color:var(--ink);border:1px solid var(--line);border-radius:4px;padding:.3rem .9rem;cursor:pointer}
section{display:grid;grid-template-columns:15rem 1fr;gap:1.5rem 2.5rem;padding-block:3rem;border-top:2px solid var(--ink);scroll-margin-top:1rem}
section>*{min-width:0}
h2{font-size:1.9rem;font-weight:800}
h3{font-size:1.25rem;font-weight:500}
.prose{max-width:62ch;display:grid;gap:.9rem}
.cols{display:grid;grid-template-columns:repeat(auto-fit,minmax(13rem,1fr));gap:1px;background:var(--line);border:1px solid var(--line)}
.cols>article{background:var(--card);padding:1.25rem;display:grid;gap:.6rem;align-content:start}
.tag{color:var(--green);font-weight:600;font-size:.95rem}
.courses{display:grid;gap:2rem}
.course{display:grid;gap:.5rem;max-width:64ch}
.course ul,.goals{padding-left:1.2rem}
.hobbies{display:grid;grid-template-columns:1fr 1fr;gap:1.75rem 2rem}
.hobbies div{border-top:4px solid var(--green);padding-top:.6rem}
.hobbies div:nth-child(odd){border-color:var(--red)}
.goals{list-style:none;padding:0;display:grid;max-width:64ch}
.goals li{padding-block:.9rem;border-bottom:1px solid var(--line)}
.goals li:first-child{padding-top:0}
.goals strong{display:block;font:500 1.2rem var(--display)}
footer{border-top:1px solid var(--line);padding-block:1.5rem;color:var(--muted)}
@media (max-width:760px){header,section{grid-template-columns:1fr}.cols{grid-template-columns:1fr}header{padding-block:2rem}}
@media (max-width:480px){.hobbies{grid-template-columns:1fr}}

.flow{display:grid;grid-template-columns:repeat(auto-fit,minmax(8.5rem,1fr));gap:.75rem;list-style:none;margin:0;padding:0;counter-reset:s}
.flow li{counter-increment:s;border:2px solid var(--ink);border-radius:50% 50% 8px 8px/18% 18% 8px 8px;padding:1rem .7rem;text-align:center;background:var(--card)}
.flow li::before{content:counter(s);display:block;color:var(--red);font:800 1.4rem var(--display)}
.stack{display:grid;gap:2rem}
dl{margin:0;display:grid;gap:.7rem}
dt{font-weight:600;color:var(--green);font-size:.95rem}
dd{margin:0}
.letter{background:var(--card);border:1px solid var(--line);padding:1.5rem;max-width:62ch}
.t{white-space:pre-wrap;overflow-wrap:anywhere}
div.t,p.t{display:block}
</style>
<div id="root"></div>
<script type="application/json" id="data">
{
 "name": "Hugo",
 "lead": "Student informatiky a informačních studií, kterého baví technika, mapy a šipky. Tohle portfolio vám pomůže mě trochu poznat a pochopit, jaký jsem.",
 "nav": [
  "Kdo jsem?",
  "Studium",
  "Semestr",
  "Nápady",
  "Informace",
  "Zájmy",
  "Cíle",
  "Budoucí já"
 ],
 "about": {
  "title": "Kdo jsem?",
  "paragraphs": [
   "Jsem Hugo, student, který má blízko k počítačům i k tomu, jak lidé hledají a zpracovávají informace. Začal jsem na střední škole se zaměřením na IT a dnes studuji v Brně na MUNI a v Olomouci na UPOL.",
   "Rád věci nejen používám, ale i tvořím. Programuji v různých jazycích a zkouším si psát vlastní rozšíření pro Chrome. Baví mě, když malý nástroj někomu ušetří čas.",
   "Když se do něčeho pustím, chci pochopit, jak to funguje uvnitř. Zároveň se učím, že hotové je někdy lepší než dokonalé."
  ]
 },
 "study": {
  "title": "Studium",
  "schools": [
   {
    "tag": "SŠ",
    "name": "Střední škola se zaměřením na IT",
    "text": "Tady jsem získal technické základy. Programování, sítě, hardware a práci s operačními systémy. Zjistil jsem, že mě technika nebaví jen jako koníček a chci v ní pokračovat."
   },
   {
    "tag": "Podruhé na KISKu",
    "name": "KISK, Filozofická fakulta MU",
    "text": "Informační studia propojují technologie, lidi a společnost. KISK studuji už podruhé a tentokrát vím mnohem lépe, co od studia očekávat. Hlavním cílem je ho dokončit!"
   },
   {
    "tag": "Učím se učit IT",
    "name": "Informatika, Pedagogická fakulta UPOL",
    "text": "Informatika s pedagogickým přesahem. Učím se nejen tomu, jak věci fungují, ale i jak je srozumitelně vysvětlit ostatním."
   }
  ]
 },
 "semester": {
  "title": "Co jsem si v semestru vyzkoušel a naučil se",
  "labels": [
   "Zkoušel jsem",
   "Zjistil jsem",
   "Co mě překvapilo",
   ""
  ],
  "courses": [
   {
    "tag": "UPOL",
    "name": "Grafická komunikace",
    "items": [
     "Navrhnout plakát od první skici po finální export a více se ponořit do problematiky rastrové a vektorové grafiky.",
     "Typografie je poměrně složitá. Každý prvek, obrázek, graf či dokonce čára by měla mít svůj smysl. Je bezpředmětné přidávat vizuální prvky, jen aby \"byly\".",
     "Nejvíc práce dalo ubírání. Každý zbytečný prvek navíc výstup může zhoršit.",
     "Mám sklon chtít tam dát všechno. Chci se naučit vybírat to podstatné."
    ]
   },
   {
    "tag": "UPOL",
    "name": "Dějiny výpočetní techniky",
    "items": [
     "Projít cestu od abaku a mechanických kalkulátorů přes děrné štítky až k mikroprocesorům. Tato cesta byla opravdu dlouhá a často jsem se do určitých části historie IT zamotával.",
     "Dnešní samozřejmosti stojí na spoustě slepých uliček a odvážných nápadů. Bez objevování a experimentování bychom se nikdy nedostali tam, kde nyní jsme (a kdo ví, kde ještě skončíme).",
     "Asi nejvíce mě zaujal příběh prvního československého počítače.",
     ""
    ]
   },
   {
    "tag": "KISK",
    "name": "Dekarbonizujeme Česko",
    "items": [
     "Zmapovat, odkud se berou emise, a porovnat řešení podle přínosu, ceny a proveditelnosti.",
     "Energetika, doprava, budovy, průmysl i zemědělství spolu souvisí a jedno řešení nestačí.",
     "Příjemně mě překvapil pragmatický přístup k ochraně životního prostředí. Jako jednotlivci se nemusíme soustředit na všechny oblasti, ale stačí si vybrat takovou oblast, kde víme, že máme možnost něco změnit a je nám blízká.",
     ""
    ]
   }
  ]
 },
 "ideas": {
  "title": "Nápady a scénáře",
  "cards": [
   {
    "tag": "Co kdyby...",
    "name": "Co kdyby na každou otázku odpovídala jen umělá inteligence?",
    "text": "Hledání by bylo rychlejší, ale hůř by se poznávalo, odkud odpověď pochází. Chtěl bych, aby každá odpověď ukazovala zdroje a míru nejistoty. A sám bych si musel hlídat, že stále umím hledat, pochybovat a analyzovat. Nechceme se stát otroky AI a ztratit schopnost kriticky myslet."
   }
  ]
 },
 "info": {
  "title": "Jak chápu svět informací",
  "intro": "Takhle vypadá moje cesta od otázky k odpovědi. Vše začíná informační potřebou, kterou se snažím vyřešit. Posledním krokem procesu je možné sdílení zpracovaných informací, pokud se to hodí.",
  "steps": [
   {
    "name": "Informační potřeba",
    "text": "Co přesně potřebuji vyřešit? Na co si potřebuju odpovědět?"
   },
   {
    "name": "Objevování informací a způsoby hledání",
    "text": "Vyhledávač, agregátory informací, AI, odborné články, příspěvky z konferencí atd."
   },
   {
    "name": "Evaluace informací",
    "text": "Co informace říkají? Skutečně odpovídají na mou informační potřebu? Kdo je autorem? Je důvěryhodný?"
   },
   {
    "name": "Zpracování informací",
    "text": "Píši si poznámky, používám různé metody (INSERT), využívám citační manažery (Zotero) atd."
   },
   {
    "name": "Sdílení informací ostatním",
    "text": "Pokud je to na místě, informace se snažím sdílet s ostatními, případně jim dávám feedback na jejich tvorbu."
   }
  ]
 },
 "hobbies": {
  "title": "Zájmy",
  "items": [
   {
    "name": "Cestování",
    "text": "Nejraději poznávám nová místa na vlastní kůži. Preferuji spíše neturistické oblasti, než hlavní města. Na cestách se učím orientovat a improvizovat. Navštívil jsem takhle několik zemí a zároveň mnoho krásných částí ČR."
   },
   {
    "name": "Šipky",
    "text": "Fakt rád hraji šipky. Nejdříve to začalo jako zábava v rámci posezení s kamarády, ale už nějakou dobu vlastním terč, takže mohu trénovat i doma. Musím se ale zlepšit v počítání skóre, neboť se soustředím hlavně na házení."
   },
   {
    "name": "Filmy",
    "text": "Dobrý příběh si nenechám ujít a po titulcích o něm rád debatuji. Nejsem vyhraněný na jeden specifický žánr či tvorbu od určitého režiséra. Rád se koukám i na \"špatné\" filmy a snažím se v nich najít něco zábavného a zajímavého."
   },
   {
    "name": "Geografie",
    "text": "Mapy, vlajky, hlavní města a otázka, proč věci leží zrovna tam, kde leží. Mapa je pro mě jeden z nejlepších způsobů, jak uspořádat informace. Zároveň ve volném čase hraji i GeoGuessr, což mi učení se nových věcí dokáže značně zpříjemnit."
   }
  ]
 },
 "goals": {
  "title": "Moje cíle do budoucna",
  "items": [
   {
    "name": "Dokončit bakalářské studium",
    "text": "Rozdělit závěrečnou práci na menší kroky a dotáhnout ji i státnice do konce."
   },
   {
    "name": "Lépe pracovat s time managementem",
    "text": "Poctivě si plánovat aktivity dopředu a nenechávat úkoly na poslední chvíli."
   },
   {
    "name": "Dokončit vlastní projekt",
    "text": "Vydat aplikaci nebo rozšíření, které budou používat i ostatní. Posunout se od vlastních prototypů k produkci něčeho, co by opravdu mohl někdo použít."
   },
   {
    "name": "Zlepšit angličtinu",
    "text": "Číst odbornou literaturu a mluvit bez zaváhání. Celkově se posouvat v této oblasti dál a pracovat na sobě."
   },
   {
    "name": "Navštívit nové zajímavé místo",
    "text": "Alespoň jednou ročně přidat na mapu další místo. "
   }
  ]
 },
 "future": {
  "title": "Budoucí já",
  "paths": [
   {
    "tag": "Chci být...",
    "name": "Učitel informatiky",
    "text": "Ukazuji žákům, jak technika funguje a jak se v informacích neztratit."
   },
   {
    "tag": "Chci dokázat…",
    "name": "Tvořit nástroje pro ostatní",
    "text": "Navrhuji jednoduché aplikace, které lidem pomáhají nezávisle na oblasti zájmu."
   },
   {
    "tag": "Nechci se stát...",
    "name": "Pasivní konzument",
    "text": "Jen scroluji, přebírám cizí názory a nevím, odkud se informace berou."
   }
  ],
  "letterTitle": "Dopis z roku 2031",
  "letter": "Čau Hugo,\n\nbakalářku máš dávno za sebou, i když jsi o tom v roce 2026 občas pochyboval. Time management zvládáš už mnohem lépe, než tomu bylo pár let zpět. Doufám, že jsi zůstal u šipek a třeba ses zapojil i do nějaké ligy. I ty mapy, cestování a poznávání světa tě snad neomrzelo a pokračuješ v tom.\n\nTvůj budoucí já"
 },
 "footer": "HH portfolio, 2026"
}
</script>
<script id="app">
function board(svg,out,reset){
  var NS='http://www.w3.org/2000/svg';
  var nums=[20,1,18,4,13,6,10,15,2,17,3,19,7,16,8,11,14,9,12,5];
  function el(n,a,p){var e=document.createElementNS(NS,n);for(var k in a)e.setAttribute(k,a[k]);(p||svg).appendChild(e);return e}
  function pt(r,d){var a=d*Math.PI/180;return (r*Math.sin(a)).toFixed(2)+' '+(-r*Math.cos(a)).toFixed(2)}
  function ring(r1,r2,a,b,f){el('path',{d:'M'+pt(r2,a)+'A'+r2+' '+r2+' 0 0 1 '+pt(r2,b)+'L'+pt(r1,b)+'A'+r1+' '+r1+' 0 0 0 '+pt(r1,a)+'Z',fill:f,stroke:'#8d9a9e','stroke-width':.8})}
  el('circle',{r:225,fill:'var(--dark)'});
  nums.forEach(function(n,i){
    var a=i*18-9,b=a+18,odd=i%2,base=odd?'var(--cream)':'var(--dark)',hot=odd?'#1d7355':'#c22f38';
    ring(16,99,a,b,base);ring(99,107,a,b,hot);ring(107,162,a,b,base);ring(162,170,a,b,hot);
    var xy=pt(197,i*18).split(' ');
    el('text',{x:xy[0],y:+xy[1]+8,'text-anchor':'middle',fill:'#eadfc4','font-size':24,'font-family':'var(--display)'}).textContent=n;
  });
  el('circle',{r:16,fill:'#1d7355'});el('circle',{r:6.5,fill:'#c22f38'});
  var darts=el('g',{}),total=0,count=0;
  function clear(){darts.textContent='';total=0;count=0}
  function throwAt(x,y){
    if(count===3)clear();
    x+=(Math.random()-.5)*22;y+=(Math.random()-.5)*22;
    var r=Math.hypot(x,y),d=(Math.atan2(x,-y)*180/Math.PI+369)%360,n=nums[Math.floor(d/18)],p,label;
    if(r<=6.5){p=50;label='Bull'}else if(r<=16){p=25;label='25'}else if(r>170){p=0;label='Mimo'}
    else if(r>=162){p=n*2;label='Double '+n}else if(r>=99&&r<=107){p=n*3;label='Triple '+n}else{p=n;label=String(n)}
    total+=p;count++;
    var g=el('g',{transform:'translate('+x+' '+y+')'},darts);
    el('path',{d:'M0 0L18 -26',stroke:'#cfd8da','stroke-width':4,'stroke-linecap':'round'},g);
    el('path',{d:'M14 -20L20 -44L27 -34L40 -38L25 -22Z',fill:'#f2b632',stroke:'#14262f','stroke-width':1.5},g);
    el('circle',{r:3.5,fill:'#fff',stroke:'#14262f'},g);
    out.textContent=count+'. šipka: '+label+' · celkem '+total;
  }
  svg.addEventListener('click',function(e){
    if(!e.detail){throwAt(0,-103);return}
    var p=svg.createSVGPoint();p.x=e.clientX;p.y=e.clientY;p=p.matrixTransform(svg.getScreenCTM().inverse());throwAt(p.x,p.y);
  });
  svg.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();throwAt(0,-103)}});
  reset.addEventListener('click',function(){clear();out.textContent='Klikni do terče a hoď si.'});
}
var data=JSON.parse(document.getElementById('data').textContent);
var root=document.getElementById('root');
function h(tag,attrs){var e=document.createElement(tag);for(var k in attrs||{})e.setAttribute(k,attrs[k]);for(var i=2;i<arguments.length;i++){var c=arguments[i];if(c)e.append.apply(e,[].concat(c).filter(Boolean))}return e}
function T(o,k,tag){var e=h(tag||'span',{'class':'t'});e.textContent=o[k];return e}
function list(arr,draw,box){arr.forEach(function(it,i){box.append(draw(it,i))});return box}
function sec(id,obj,body){return h('section',{id:id},T(obj,'title','h2'),h('div',{'class':'stack'},body))}
function cards(arr){return list(arr,function(c){var tag=T(c,'tag','p');tag.classList.add('tag');return h('article',{},tag,T(c,'name','h3'),T(c,'text','p'))},h('div',{'class':'cols'}))}
function render(){
  var d=data,ids=['kdo','studium','semestr','napady','informace','zajmy','cile','budoucnost'];
  var nav=h('nav',{'aria-label':'Sekce'},ids.map(function(id,i){var a=h('a',{href:'#'+id});a.textContent=d.nav[i];return a}));
  var svg=document.createElementNS('http://www.w3.org/2000/svg','svg');
  svg.setAttribute('viewBox','-230 -230 460 460');svg.setAttribute('role','button');svg.setAttribute('tabindex','0');svg.setAttribute('aria-label','Šipkařský terč, kliknutím hodíš šipku');
  var score=h('p',{'class':'score','aria-live':'polite'},'Klikni do terče a hoď si.'),reset=h('button',{type:'button'},'Vytáhnout šipky');
  board(svg,score,reset);
  var head=h('header',{},h('div',{},h('h1',{},'Ahoj, jsem ',h('span',{},T(d,'name')),'.'),h('p',{'class':'lead'},T(d,'lead'))),h('div',{'class':'board'},svg,score,reset));
  var sem=d.semester,info=d.info;
  var courses=list(sem.courses,function(c){var tag=T(c,'tag','p');tag.classList.add('tag');return h('article',{'class':'course'},tag,T(c,'name','h3'),h('dl',{},c.items.map(function(v,j){return v?h('div',{},h('dt',{},T(sem.labels,j)),h('dd',{},T(c.items,j))):null})))},h('div',{'class':'courses'}));
  var main=h('main',{},
    sec('kdo',d.about,list(d.about.paragraphs,function(p,i){return T(d.about.paragraphs,i,'p')},h('div',{'class':'prose'}))),
    sec('studium',d.study,cards(d.study.schools)),
    sec('semestr',sem,courses),
    sec('napady',d.ideas,cards(d.ideas.cards)),
    sec('informace',info,[h('div',{'class':'prose'},T(info,'intro','p')),list(info.steps,function(s){return h('li',{},T(s,'name','h3'),T(s,'text','p'))},h('ol',{'class':'flow'}))]),
    sec('zajmy',d.hobbies,list(d.hobbies.items,function(s){return h('div',{},T(s,'name','h3'),T(s,'text','p'))},h('div',{'class':'hobbies'}))),
    sec('cile',d.goals,list(d.goals.items,function(s){return h('li',{},T(s,'name','strong'),T(s,'text'))},h('ul',{'class':'goals'}))),
    sec('budoucnost',d.future,[cards(d.future.paths),T(d.future,'letterTitle','h3'),h('div',{'class':'letter'},T(d.future,'letter','p'))])
  );
  root.replaceChildren(h('div',{'class':'wrap'},nav,head,main,h('footer',{},T(d,'footer'))));
}
render();
</script></body></html>
