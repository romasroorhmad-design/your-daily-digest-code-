# your-daily-digest-code-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Daily News Digest</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#6f6ad8;
  --card:#ffffff;
  --accent:#5b6cff;
  --danger:#ff6b6b;
  --text:#222;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Inter,system-ui,sans-serif;
  background:var(--bg);
}
.app{
  max-width:1100px;
  margin:40px auto;
  padding:28px;
  background:var(--card);
  border-radius:18px;
  box-shadow:0 30px 80px rgba(0,0,0,.25);
}
.header h1{margin:0;font-size:2rem}
.header p{margin:6px 0 0;color:#555}
.controls{
  display:flex;gap:12px;flex-wrap:wrap;margin:20px 0
}
select,button,input{
  padding:10px 14px;border-radius:10px;border:1px solid #ddd;font-size:14px
}
button{background:var(--accent);color:#fff;border:none;cursor:pointer}
button.secondary{background:#eef1ff;color:#333}
button:hover{opacity:.9}
.error{
  display:none;background:var(--danger);color:#fff;padding:12px;border-radius:10px;margin-bottom:12px
}
.tabs{display:flex;gap:10px;margin:10px 0;flex-wrap:wrap}
.tab{padding:8px 14px;border-radius:999px;background:#eee;cursor:pointer}
.tab.active{background:var(--accent);color:#fff}
.news{
  display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:18px
}
.card{
  border-radius:14px;overflow:hidden;background:#fff;box-shadow:0 8px 24px rgba(0,0,0,.12);cursor:pointer
}
.card.breaking{outline:3px solid red}
.card img{width:100%;height:170px;object-fit:cover}
.card .c{padding:14px}
.card h3{margin:0 0 8px;font-size:1rem}
.meta{font-size:.8rem;color:#777}
.summary{display:none;margin-top:8px;font-size:.9rem;color:#444}
.topics{font-size:.85rem;color:#555;margin-top:6px}
</style>
</head>
<body>
<div class="app">
  <div class="header">
    <h1>📰 Daily News Digest</h1>
    <p>Your personalized top stories of the day</p>
  </div>

  <div class="controls">
    <select id="country">
      <option value="us">US United States</option>
      <option value="gb">GB United Kingdom</option>
      <option value="ca">CA Canada</option>
      <option value="au">AU Australia</option>
      <option value="in">IN India</option>
    </select>

    <select id="category">
      <option value="">All</option>
      <option value="technology">Technology</option>
      <option value="business">Business</option>
      <option value="sports">Sports</option>
      <option value="health">Health</option>
      <option value="science">Science</option>
    </select>

    <button id="load">🔄 Load News</button>
    <button id="now">⚡ Fetch Now</button>
  </div>

  <div class="tabs">
    <div class="tab active" data-tab="top">Top</div>
    <div class="tab" data-tab="24h">Last 24h</div>
    <div class="tab" data-tab="foryou">For You</div>
    <div class="tab" data-tab="search">Search</div>
  </div>

  <div class="controls" id="searchBar" style="display:none">
    <input id="search" placeholder="Search news…" />
  </div>

  <div class="controls">
    <input id="topicInput" placeholder="Follow topic (AI, Gaza, Apple…)" />
    <button id="addTopic" class="secondary">Add Topic</button>
    <span id="topics" class="topics"></span>
  </div>

  <div class="error" id="error"></div>

  <div class="news" id="news"></div>
</div>

<script>
/* =================== STABLE CONFIG =================== */
// RSS via rss2json is used ONLY as a transport layer.
// If it fails, UI stays alive and error is shown instead of breaking.

const FEEDS={
  us:['https://rss.cnn.com/rss/edition.rss','https://feeds.foxnews.com/foxnews/latest'],
  gb:['https://feeds.bbci.co.uk/news/rss.xml','https://www.independent.co.uk/news/rss'],
  ca:['https://www.cbc.ca/cmlink/rss-topstories'],
  au:['https://www.abc.net.au/news/feed/51120/rss.xml'],
  in:['https://www.ndtv.com/rss/feed/news']
};

let tab='top';
let topics=JSON.parse(localStorage.getItem('topics')||'[]');
let lastBreaking=localStorage.getItem('lastBreaking');

/* =================== HELPERS =================== */
const $=id=>document.getElementById(id);
const clean=h=>{const d=document.createElement('div');d.innerHTML=h;return d.innerText};
const img=i=>i.enclosure?.link||'https://via.placeholder.com/600x350?text=News';

function saveTopics(){localStorage.setItem('topics',JSON.stringify(topics));renderTopics()}
function renderTopics(){ $('topics').innerText=topics.length?`Following: ${topics.join(', ')}`:'No topics followed'; }

/* =================== UI =================== */
document.querySelectorAll('.tab').forEach(t=>t.onclick=()=>{
  document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));
  t.classList.add('active');
  tab=t.dataset.tab;
  $('searchBar').style.display=tab==='search'?'flex':'none';
  fetchNews();
});

$('addTopic').onclick=()=>{
  const v=$('topicInput').value.trim();
  if(v&&!topics.includes(v)){topics.push(v);saveTopics()}
  $('topicInput').value='';
};

$('load').onclick=fetchNews;
$('now').onclick=fetchNews;
$('search').oninput=()=>tab==='search'&&fetchNews();

/* =================== CORE =================== */
async function fetchNews(){
  const err=$('error');err.style.display='none';
  const grid=$('news');grid.innerHTML='Loading…';

  try{
    let items=[];
    for(const f of FEEDS[$('country').value]){
      const r=await fetch(`https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(f)}`);
      const j=await r.json();
      if(j.items) items=items.concat(j.items);
    }

    items.sort((a,b)=>new Date(b.pubDate)-new Date(a.pubDate));

    if(tab==='24h'){
      const t=Date.now()-86400000;
      items=items.filter(i=>new Date(i.pubDate).getTime()>t);
    }

    if(tab==='search'){
      const q=$('search').value.toLowerCase();
      items=items.filter(i=>clean(i.title+i.description).toLowerCase().includes(q));
    }

    if(tab==='foryou'&&topics.length){
      items=items.filter(i=>topics.some(t=>clean(i.title+i.description).toLowerCase().includes(t.toLowerCase())));
    }

    render(items.slice(0,30));
    checkBreaking(items);

  }catch(e){
    grid.innerHTML='';
    err.innerText='Error loading news. Feeds may be temporarily blocked — try again later.';
    err.style.display='block';
  }
}

function render(items){
  const grid=$('news');grid.innerHTML='';
  if(!items.length){grid.innerText='No news found.';return}

  items.forEach(i=>{
    const p=new Date(i.pubDate);
    const breaking=Date.now()-p.getTime()<600000;
    const c=document.createElement('div');
    c.className='card'+(breaking?' breaking':'');
    c.innerHTML=`
      <img src="${img(i)}">
      <div class="c">
        <h3>${i.title}${breaking?' 🔴':''}</h3>
        <div class="meta">${p.toLocaleString()}</div>
        <div class="summary">${clean(i.description).split('.').slice(0,3).join('.')}.</div>
      </div>`;
    c.onclick=()=>{
      const s=c.querySelector('.summary');
      s.style.display=s.style.display==='block'?'none':'block';
    };
    grid.appendChild(c);
  });
}

function checkBreaking(items){
  for(const i of items){
    const p=new Date(i.pubDate);
    if(Date.now()-p.getTime()<600000 && i.title!==lastBreaking){
      lastBreaking=i.title;localStorage.setItem('lastBreaking',i.title);
      if(Notification.permission==='granted') new Notification('Breaking News',{body:i.title});
      else Notification.requestPermission();
      break;
    }
  }
}

renderTopics();
fetchNews();
setInterval(fetchNews,5*60*1000);
</script>
</body>
</html>
