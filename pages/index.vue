<template>
<main class="fa v"><header class="hero">
<div class="side"><h1>look<br>good.</h1><p>I’m Fikri. I design brands, posters and videos. Move the circle to see my other side.</p></div>
<div class="side code" aria-hidden="true"><h1>work<br>right.</h1><p>I also build the website behind it, with Nuxt, Django and PostgreSQL.</p></div>
<button class="flipbtn" aria-pressed="false">Flip sides</button>
</header>
<section id="work"><h2>Things I’ve made</h2><div class="orb" aria-hidden="true"></div>
<details data-k="brew"><summary>Dareia Coffee</summary><div><p>A warm brand identity for a coffee business: banners, flyers, menu panels, social posters and campaign visuals.</p><small>Graphic design, 2023 to now<br>Photoshop, Illustrator, Canva</small></div></details>
<details data-k="play"><summary>CTRLPC</summary><div><p>Short TikTok videos about custom PC builds and hardware reviews, plus the company landing page.</p><small>Video and web, 2023 to 2024<br>CapCut, Vegas Pro, Vue</small></div></details>
<details data-k="ship"><summary>Progscale</summary><div><p>Web design and full-stack development for modern web applications.</p><small>Web design<br>Vue, WordPress, Photoshop</small></div></details>
<details data-k="bot"><summary>AI Trading</summary><div><p>A self-driven trading platform using AI models for prediction and automation.</p><small>Full stack<br>Next.js, Python, FastAPI, TensorFlow</small></div></details>
<details data-k="read"><summary>Trading Ebook</summary><div><p>A 120-page ebook with custom infographics and editorial storytelling.</p><small>Editorial design<br>InDesign, Illustrator</small></div></details>
</section>
<section><h2>Order your hire</h2><p>Tap what you need. I’ll fill the cup.</p><div class="order"><div class="chips"><button aria-pressed="false">Brand identity</button><button aria-pressed="false">Posters</button><button aria-pressed="false">Short videos</button><button aria-pressed="false">Video editing</button><button aria-pressed="false">Nuxt website</button><button aria-pressed="false">Django backend</button><button aria-pressed="false">n8n automation</button><button aria-pressed="false">PC troubleshooting</button></div><div class="cup" aria-hidden="true"><span>empty</span></div><p class="receipt" aria-live="polite">Nothing ordered yet.</p><a class="send" href="mailto:fikriazmanofficial@gmail.com">Email this order</a></div></section><section><h2>How I got here</h2><p>Drag sideways.</p><div class="strip" tabindex="0"><article><b>2012</b><strong>National boarding school</strong><p>SPM, discipline and volleyball.</p></article><article><b>2017</b><strong>Matriculation</strong><p>Science stream.</p></article><article><b>2018</b><strong>IT degree</strong><p>Web Technology, with Honours.</p></article><article><b>2020</b><strong>Kopii Computer</strong><p>Technician and aftersales.</p></article><article><b>2023</b><strong>Three hats</strong><p>Ssquad Global, CTRLPC, Dareia Coffee.</p></article><article><b>2024</b><strong>On my own</strong><p>Full-stack work with Django, Vue and n8n.</p></article></div></section></main>
</template>

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
const hero=document.querySelector('.fa .hero'),flip=hero.querySelector('.flipbtn');
let touched=matchMedia('(prefers-reduced-motion:reduce)').matches,t=0;
function move(e){touched=true;const b=hero.getBoundingClientRect();hero.style.setProperty('--x',e.clientX-b.left+'px');hero.style.setProperty('--y',e.clientY-b.top+'px')}
hero.addEventListener('pointermove',move);hero.addEventListener('pointerdown',move);
(function drift(){if(touched||!hero.isConnected)return;t+=.008;hero.style.setProperty('--x',50+30*Math.cos(t)+'%');hero.style.setProperty('--y',50+22*Math.sin(t*1.7)+'%');requestAnimationFrame(drift)})();
flip.onclick=()=>flip.setAttribute('aria-pressed',hero.classList.toggle('flip'));
const orb=document.querySelector('.fa .orb');
document.querySelectorAll('.fa details[data-k]').forEach(d=>{d.onpointermove=e=>{if(e.pointerType!=='mouse')return;orb.textContent=d.dataset.k;orb.style.translate=e.clientX+'px '+e.clientY+'px';orb.classList.add('on')};d.onpointerleave=()=>orb.classList.remove('on')});
const chips=[...document.querySelectorAll('.fa .order button')];
chips.forEach(c=>c.onclick=()=>{c.setAttribute('aria-pressed',c.getAttribute('aria-pressed')!=='true');const p=chips.filter(x=>x.getAttribute('aria-pressed')==='true').map(x=>x.textContent),n=p.length,cup=document.querySelector('.fa .cup');cup.style.setProperty('--f',n/chips.length*100+'%');cup.firstElementChild.textContent=n?(n<3?'single':n<6?'double':'full'):'empty';document.querySelector('.fa .receipt').textContent=n?'Your order: '+p.join(', ')+'.':'Nothing ordered yet.';document.querySelector('.fa .send').href='mailto:fikriazmanofficial@gmail.com?subject=My order&body='+encodeURIComponent('Hi Fikri, I need: '+p.join(', '))});
})
</script>
