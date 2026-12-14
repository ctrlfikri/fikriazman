<template>
<main class="fa v"><section><h2>Web showreel</h2><div class="screen"><div class="bar"><span class="url"></span><a class="visit" target="_blank" rel="noopener">Visit site</a></div><div class="view"></div></div><div class="chips tabs"></div><button class="pause" aria-pressed="false">Pause reel</button></section><section><h2>Design and video</h2><p>Drag sideways.</p><div class="film" tabindex="0"></div></section><section><h2>Five things, three crafts</h2><div class="chips filter"><button aria-pressed="true">all</button><button aria-pressed="false">design</button><button aria-pressed="false">video</button><button aria-pressed="false">code</button></div><div class="wall"><article data-c="design"><NuxtLink to="/projects/dareia"><b class="dot">brew</b><div><strong>Dareia Coffee</strong><p>Brand, menus, campaigns</p></div></NuxtLink></article><article data-c="video"><NuxtLink to="/projects/ctrlpc"><b class="dot">play</b><div><strong>CTRLPC</strong><p>TikToks about PC builds</p></div></NuxtLink></article><article data-c="code"><NuxtLink to="/projects/progscale"><b class="dot">ship</b><div><strong>Progscale</strong><p>Web design and development</p></div></NuxtLink></article><article data-c="code"><NuxtLink to="/projects/ai-trading"><b class="dot">bot</b><div><strong>AI Trading</strong><p>AI-assisted trading platform</p></div></NuxtLink></article><article data-c="design"><NuxtLink to="/projects/ebook"><b class="dot">read</b><div><strong>Trading Ebook</strong><p>120 pages of editorial design</p></div></NuxtLink></article></div></section></main>
</template>

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
const fs=[...document.querySelectorAll('.fa .filter button')];
fs.forEach(b=>b.onclick=()=>{fs.forEach(x=>x.setAttribute('aria-pressed',x===b));document.querySelectorAll('.fa .wall article').forEach(a=>a.hidden=b.textContent!=='all'&&a.dataset.c!==b.textContent)});
const LIVE=true;
// name, address, headline, background, optional screen recording such as '/reel/fx.mp4'
const sites=[['FX Terox','fxrox.vercel.app','Signal-first FX intelligence.','#0d0d0c',''],['Dareia × Thai Food','dareiacoffeexthaifood.vercel.app','Where Thai fire meets café calm.','#D3202A',''],['Geli-Geli Odyssey','oncallmassage.vercel.app','Slow the night down.','#0d0709',''],['Always Ahead','always-ahead-mockup.vercel.app','Freight and logistics.','#1B2E52',''],['HR Research Team','hrresearchteam.vercel.app','The maths behind market moves.','#141414','']];
// add your files to public/reel/ and type the path as src. shape: tall, post or wide
const media=[{title:'Short video 1',shape:'tall',src:''},{title:'Poster 1',shape:'post',src:''},{title:'Campaign film',shape:'wide',src:''},{title:'Menu design',shape:'post',src:''},{title:'Short video 2',shape:'tall',src:''},{title:'Ebook spread',shape:'wide',src:''}];
const q=s=>document.querySelector('.fa '+s),view=q('.view'),tabs=q('.tabs'),pause=q('.pause');
const video=src=>Object.assign(document.createElement('video'),{src,muted:true,loop:true,playsInline:true});
let now=0,stop=matchMedia('(prefers-reduced-motion:reduce)').matches;
function show(i){now=i;const [name,url,line,bg,clip]=sites[i];q('.url').textContent=url;q('.visit').href='https://'+url;view.style.background=bg;
let el;if(clip){el=video(clip);el.autoplay=true}else if(LIVE){el=Object.assign(document.createElement('iframe'),{src:'https://'+url,title:name,tabIndex:-1})}else{el=Object.assign(document.createElement('strong'),{textContent:line})}
view.replaceChildren(el);[...tabs.children].forEach((b,n)=>b.setAttribute('aria-pressed',n===i))}
sites.forEach((s,i)=>{const b=document.createElement('button');b.textContent=s[0];b.onclick=()=>show(i);tabs.append(b)});
new ResizeObserver(()=>view.style.setProperty('--k',view.clientWidth/1280)).observe(view);
pause.setAttribute('aria-pressed',stop);pause.onclick=()=>{stop=!stop;pause.setAttribute('aria-pressed',stop)};
show(0);
const timer=setInterval(()=>{if(!view.isConnected)return clearInterval(timer);if(!stop&&view.offsetParent&&!q('.screen').matches(':hover'))show((now+1)%sites.length)},6000);
const seen=new IntersectionObserver(es=>es.forEach(e=>e.isIntersecting?e.target.play().catch(()=>{}):e.target.pause()));
media.forEach(m=>{const f=document.createElement('figure');f.className=m.shape;let el;
if(!m.src){el=document.createElement('div');el.textContent='your file here'}else if(/\.(mp4|webm)$/i.test(m.src)){el=video(m.src);el.controls=true;seen.observe(el)}else{el=Object.assign(document.createElement('img'),{src:m.src,alt:m.title})}
f.append(el,Object.assign(document.createElement('figcaption'),{textContent:m.title}));q('.film').append(f)});
})
</script>
