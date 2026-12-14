<template>
<div class="fa">
<nav><a class="mark" href="#top" aria-label="Fikri Azman, top">●○</a><span class="hide">Fikri Azman, designer who codes</span><span><a href="#work">Work</a><a href="#path">Path</a><a href="#hello">Hello</a></span></nav>
<header class="hero" id="top">
<div class="side"><h1>look<br>good.</h1><p>I’m Fikri. I design brands, posters and videos. Move the circle to see my other side.</p></div>
<div class="side code" aria-hidden="true"><h1>work<br>right.</h1><p>I also build the website behind it, with Nuxt, Django and PostgreSQL.</p></div>
<button class="flipbtn" aria-pressed="false">Flip sides</button>
</header>
<section id="work"><h2>Things I’ve made</h2>
<details><summary>Dareia Coffee</summary><div><p>A warm brand identity for a coffee business: banners, flyers, menu panels, social posters and campaign visuals.</p><small>Graphic design, 2023 to now<br>Photoshop, Illustrator, Canva<br><a href="/projects/dareia-coffee">See the full case</a></small></div></details>
<details><summary>CTRLPC</summary><div><p>Short TikTok videos about custom PC builds and hardware reviews, plus the company landing page.</p><small>Video and web, 2023 to 2024<br>CapCut, Vegas Pro, Vue</small></div></details>
<details><summary>Progscale</summary><div><p>Web design and full-stack development for modern web applications.</p><small>Web design<br>Vue, WordPress, Photoshop</small></div></details>
<details><summary>AI Trading</summary><div><p>A self-driven trading platform using AI models for prediction and automation.</p><small>Full stack<br>Next.js, Python, FastAPI, TensorFlow</small></div></details>
<details><summary>Trading Ebook</summary><div><p>A 120-page ebook with custom infographics and editorial storytelling.</p><small>Editorial design<br>InDesign, Illustrator</small></div></details>
</section>
<section><h2>The menu</h2><div class="menu">
<ul><h3>code</h3><li style="--l:9">Nuxt.js</li><li style="--l:8.5">Tailwind CSS</li><li style="--l:8">Django</li><li style="--l:7.5">PostgreSQL</li></ul>
<ul><h3>design</h3><li style="--l:9">Photoshop</li><li style="--l:7">Illustrator</li></ul>
<ul><h3>video</h3><li style="--l:9">CapCut</li><li style="--l:8.5">Vegas Pro</li></ul>
<ul><h3>fix</h3><li style="--l:8.5">PC hardware</li><li style="--l:7.5">BSOD analysis</li></ul>
</div></section>
<section id="path"><h2>How I got here</h2>
<div class="row"><b>2012</b><p><strong>SPM, national boarding school</strong>Discipline, volleyball, creative competitions.</p></div>
<div class="row"><b>2017</b><p><strong>Matriculation, science stream</strong></p></div>
<div class="row"><b>2018</b><p><strong>BIT (Web Technology) with Honours</strong>Graduated 2022.</p></div>
<div class="row"><b>2020</b><p><strong>Kopii Computer</strong>Assistant technician and aftersales, to 2022.</p></div>
<div class="row"><b>2023</b><p><strong>Ssquad Global, CTRLPC, Dareia Coffee</strong>Service desk, then web, video and design.</p></div>
<div class="row"><b>2024</b><p><strong>Full-stack developer, self-employed</strong>Django, Vue, PostgreSQL, n8n and AI.</p></div>
</section>
<footer id="hello"><h2>say hi.</h2><p>Open to web developer, graphic designer and video editor roles, remote or on-site.</p>
<div class="links"><a href="/resume.pdf" download>Download resume</a><button class="copy">Copy my email</button><a href="mailto:fikriazmanofficial@gmail.com">fikriazmanofficial@gmail.com</a><a href="https://github.com/fikriazman" target="_blank">GitHub</a><a href="https://linkedin.com/in/fikriazman" target="_blank">LinkedIn</a><a href="https://dribbble.com/fikriazman" target="_blank">Dribbble</a></div>
<small>Fikri Azman, Seremban, Negeri Sembilan. All brand names and visuals are original works or design experiments.</small></footer>
</div>
</template>

<script setup>
import { onMounted } from 'vue'
definePageMeta({ layout: false })
useHead({
  title: 'Fikri Azman, look good and work right',
  link: [{ rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Doto:wght@900&family=Schibsted+Grotesk:wght@400;600;900&display=swap' }]
})
onMounted(() => {
const hero=document.querySelector('.fa .hero'),flip=hero.querySelector('.flipbtn');
let touched=matchMedia('(prefers-reduced-motion:reduce)').matches,t=0;
function move(e){touched=true;const b=hero.getBoundingClientRect();hero.style.setProperty('--x',e.clientX-b.left+'px');hero.style.setProperty('--y',e.clientY-b.top+'px')}
hero.addEventListener('pointermove',move);hero.addEventListener('pointerdown',move);
(function drift(){if(touched||!hero.isConnected)return;t+=.008;hero.style.setProperty('--x',50+30*Math.cos(t)+'%');hero.style.setProperty('--y',50+22*Math.sin(t*1.7)+'%');requestAnimationFrame(drift)})();
flip.onclick=()=>flip.setAttribute('aria-pressed',hero.classList.toggle('flip'));
const copy=document.querySelector('.fa .copy');
copy.onclick=()=>navigator.clipboard.writeText('fikriazmanofficial@gmail.com').then(()=>copy.textContent='Copied',()=>copy.textContent='Copy the address beside this');
})
</script>

<style>
:root{--paper:#fff;--ink:#000;--mute:#767676;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--paper:#000;--ink:#fff;--mute:#999;color-scheme:dark}}
:root[data-theme=dark]{--paper:#000;--ink:#fff;--mute:#999}
html{scroll-behavior:smooth}body{margin:0;background:var(--paper)}
.fa{background:var(--paper);color:var(--ink);font:400 17px/1.5 'Schibsted Grotesk',system-ui,sans-serif;overflow-x:clip}
.fa *{box-sizing:border-box;margin:0;padding:0}.fa a{color:inherit;text-underline-offset:4px}
.fa :focus-visible{outline:3px solid var(--mute);outline-offset:4px}
.fa nav,.fa section,.fa footer{padding-inline:5vw}
.fa nav{display:flex;justify-content:space-between;align-items:center;height:72px;gap:12px}
.fa nav a{text-decoration:none;margin-left:20px}.fa nav .mark{margin:0;font-weight:900;font-size:22px;letter-spacing:-2px}
.fa .hero{position:relative;height:calc(100svh - 72px);min-height:480px;touch-action:pan-y;--x:72%;--y:38%;--r:clamp(90px,14vw,210px);cursor:crosshair;user-select:none}
.fa .side{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;padding:0 5vw}
.fa h1{font-size:clamp(64px,15vw,220px);line-height:.86;letter-spacing:-.06em;font-weight:900}
.fa .side p{margin-top:28px;max-width:30ch}
.fa .code{background:var(--ink);color:var(--paper);clip-path:circle(var(--r) at var(--x) var(--y))}
.fa .code h1,.fa .dot{font-family:Doto,monospace;letter-spacing:-.03em}
.fa .hero.flip{--r:160vmax!important}.fa .code{transition:clip-path .12s linear}
.fa button{font:600 15px 'Schibsted Grotesk',sans-serif;border:2px solid var(--ink);background:var(--paper);color:var(--ink);border-radius:99px;padding:12px 22px;cursor:pointer}
.fa button:hover{background:var(--ink);color:var(--paper)}
.fa .flipbtn{position:absolute;right:5vw;bottom:24px;z-index:2}
.fa h2{font-size:clamp(36px,6vw,80px);letter-spacing:-.05em;line-height:1;padding:120px 0 40px}
.fa summary{list-style:none;cursor:pointer;display:flex;align-items:center;justify-content:space-between;gap:16px;font-size:clamp(34px,8.5vw,128px);font-weight:900;letter-spacing:-.055em;line-height:1.15;border-top:2px solid var(--ink);transition:padding .3s}
.fa summary::-webkit-details-marker{display:none}
.fa summary::after{content:"";flex:none;width:.45em;height:.45em;border-radius:50%;border:.07em solid var(--ink);transition:.3s}
.fa summary:hover{padding-inline:.25em;background:var(--ink);color:var(--paper)}.fa summary:hover::after{border-color:var(--paper)}
.fa [open] summary::after{background:var(--ink);box-shadow:0 0 0 .07em var(--paper) inset}
.fa details div{display:flex;flex-wrap:wrap;justify-content:space-between;gap:16px;padding:24px 0 48px;font-size:20px}
.fa details p{max-width:44ch}.fa small{font-size:15px;color:var(--mute)}
.fa .menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:48px}
.fa h3{font:900 30px Doto,monospace;margin-bottom:20px}
.fa li{list-style:none;padding:12px 0;font-weight:600}
.fa li::after{content:"";display:block;width:160px;height:16px;margin-top:6px;background:linear-gradient(90deg,var(--ink) calc(var(--l)*16px),transparent 0),linear-gradient(90deg,var(--mute),var(--mute));-webkit-mask:radial-gradient(circle,#000 5px,transparent 5.5px) 0 0/16px 16px;mask:radial-gradient(circle,#000 5px,transparent 5.5px) 0 0/16px 16px}
.fa .row{display:grid;grid-template-columns:minmax(110px,1fr) 3fr;gap:20px;padding:20px 0;border-top:1px solid var(--mute)}
.fa .row b{font:900 clamp(20px,3vw,36px) Doto,monospace}.fa .row strong{display:block;font-size:22px}
.fa footer{background:var(--ink);color:var(--paper);margin-top:140px;padding-block:100px 40px}
.fa footer h2{padding:0;font-size:clamp(72px,18vw,270px)}
.fa footer .links{display:flex;flex-wrap:wrap;gap:24px;align-items:center;margin:40px 0 80px}
@media(max-width:600px){.fa nav .hide{display:none}}
@media(prefers-reduced-motion:reduce){.fa *{transition:none!important}html{scroll-behavior:auto}}
</style>
