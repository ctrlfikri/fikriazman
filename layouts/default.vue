<template>
<div>
<div class="fa"><nav><NuxtLink class="mark" to="/" aria-label="Fikri Azman, top">●○</NuxtLink><span class="hide">Fikri Azman, designer who codes</span><span><NuxtLink to="/">Home</NuxtLink><NuxtLink to="/projects">Work</NuxtLink><NuxtLink to="/about">About</NuxtLink><NuxtLink to="/contact">Hello</NuxtLink></span></nav></div>
<slot />
<div class="fa"><footer id="hello"><h2>say hi.</h2><p>Open to web developer, graphic designer and video editor roles, remote or on-site.</p>
<div class="links"><a href="/resume.pdf" download>Download resume</a><button class="copy">Copy my email</button><a href="mailto:fikriazmanofficial@gmail.com">fikriazmanofficial@gmail.com</a><a href="https://github.com/fikriazman" target="_blank">GitHub</a><a href="https://linkedin.com/in/fikriazman" target="_blank">LinkedIn</a><a href="https://dribbble.com/fikriazman" target="_blank">Dribbble</a></div>
<small>Fikri Azman, Seremban, Negeri Sembilan. All brand names and visuals are original works or design experiments.</small></footer></div>
</div>
</template>

<script setup>
import { onMounted } from 'vue'
useHead({ title: 'Fikri Azman', link: [{ rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Doto:wght@900&family=Schibsted+Grotesk:wght@400;600;900&display=swap' }] })
onMounted(() => {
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
.fa :where(*){box-sizing:border-box;margin:0;padding:0}.fa a{color:inherit;text-underline-offset:4px}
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
.fa .orb{position:fixed;left:0;top:0;width:200px;height:200px;margin:-100px;border-radius:50%;background:#fff;color:#000;mix-blend-mode:difference;display:grid;place-items:center;font:900 48px Doto,monospace;pointer-events:none;scale:0;transition:scale .25s;z-index:3}.fa .orb.on{scale:1}
.fa .chips{display:flex;flex-wrap:wrap;gap:12px;margin:28px 0}.fa [aria-pressed=true]{background:var(--ink);color:var(--paper)}
.fa .order{display:grid;justify-items:start;gap:24px}.fa .cup{width:min(300px,70vw);aspect-ratio:1;border:3px solid var(--ink);border-radius:50%;display:grid;place-items:center;background:linear-gradient(var(--ink),var(--ink)) bottom/100% var(--f,0%) no-repeat;transition:background-size .5s}
.fa .cup span{font:900 40px Doto,monospace;background:var(--paper);padding:4px 14px}.fa .send{font-weight:900;font-size:24px}
.fa .strip{display:flex;gap:2px;overflow-x:auto;scroll-snap-type:x mandatory;margin-top:24px;cursor:grab}.fa .strip article{flex:0 0 min(380px,78vw);scroll-snap-align:start;border:2px solid var(--ink);border-radius:200px 200px 0 0;padding:90px 30px 30px;text-align:center}.fa .strip article:hover{background:var(--ink);color:var(--paper)}.fa .strip b{display:block;font:900 80px Doto,monospace}.fa .strip strong{font-size:22px}
.fa .story{display:grid;grid-template-columns:1fr 1fr;gap:5vw}.fa .story article{min-height:80vh;display:flex;flex-direction:column;justify-content:center}.fa .story article h2{padding:0 0 20px}
.fa .pair{isolation:isolate;background:var(--paper);position:sticky;top:30vh;height:40vh;--d:100%}.fa .pair i{position:absolute;left:50%;top:50%;width:min(22vw,260px);aspect-ratio:1;border-radius:50%;translate:calc(-50% - var(--d)/2) -50%;background:#fff;mix-blend-mode:difference;transition:translate .7s}.fa .pair i+i{translate:calc(-50% + var(--d)/2) -50%}
.fa .pair[data-s="1"]{--d:70%}.fa .pair[data-s="2"]{--d:40%}.fa .pair[data-s="3"]{--d:0%}
.fa .wall{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:40px 20px}.fa .wall article[hidden]{display:none}.fa .wall b{display:grid;place-items:center;aspect-ratio:1;background:var(--ink);color:var(--paper);font-size:80px;transition:border-radius .5s,rotate .5s;margin-bottom:14px}.fa .wall article:is(:hover,:focus) b{border-radius:50%;rotate:-12deg}.fa .wall strong{font-size:28px}
.fa .live{font-size:clamp(32px,7vw,96px);line-height:1.1;overflow-wrap:anywhere;margin-bottom:40px;white-space:pre-wrap}.fa form{display:grid;gap:20px;max-width:640px;justify-items:start}.fa input,.fa textarea{width:100%;font:inherit;font-size:22px;color:inherit;background:none;border:0;border-bottom:2px solid var(--ink);padding:10px 0}
@media(max-width:700px){.fa .story{display:block}.fa .pair{isolation:isolate;background:var(--paper);top:0;height:30vh;background:var(--paper);z-index:1}.fa .story article{min-height:60vh}}
.fa:has(>nav){position:sticky;top:env(safe-area-inset-top,0px);z-index:5}@media(max-width:700px){.fa .pair{top:72px}}
@media(max-width:600px){.fa nav .hide{display:none}}
@media(prefers-reduced-motion:reduce){.fa :where(*){transition:none!important}html{scroll-behavior:auto}}
.fa .screen{border:2px solid var(--ink);border-radius:20px;overflow:hidden}.fa .bar{display:flex;justify-content:space-between;gap:12px;padding:12px 18px;border-bottom:2px solid var(--ink);font-size:14px}.fa .url{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.fa .view{aspect-ratio:16/10;position:relative;overflow:hidden;display:grid;place-items:center;color:#fff}.fa .view strong{font:900 clamp(30px,6vw,84px)/1.05 Doto,monospace;padding:6%;text-align:center}.fa .view iframe{position:absolute;left:0;top:0;width:1280px;height:800px;border:0;transform-origin:0 0;transform:scale(var(--k,1));pointer-events:none}.fa .view video{width:100%;height:100%;object-fit:cover}
.fa .film{display:flex;gap:20px;overflow-x:auto;align-items:center;padding-block:24px;scroll-snap-type:x mandatory}.fa figure{flex:none;scroll-snap-align:start;height:420px;display:flex;flex-direction:column;gap:8px}.fa figure>:first-child{flex:1;min-height:0;aspect-ratio:4/5;object-fit:cover;border-radius:16px;background:var(--ink);color:var(--paper);display:grid;place-items:center;font:900 24px Doto,monospace}.fa .tall>:first-child{aspect-ratio:9/16}.fa .wide>:first-child{aspect-ratio:16/9}@media(max-width:700px){.fa figure{height:300px}}
.fa .wall a{display:block;text-decoration:none}.fa .wall article:focus-within b{border-radius:50%;rotate:-12deg}.fa .phead{display:grid;justify-items:start;gap:20px;padding-top:40px}.fa .phead h2{padding:0}.fa .badge{width:min(340px,70vw);aspect-ratio:1;border-radius:50%;background:var(--ink);color:var(--paper);display:grid;place-items:center;font:900 72px Doto,monospace}.fa .next{display:block;font-size:clamp(40px,9vw,130px);font-weight:900;letter-spacing:-.05em;line-height:1.1;margin-top:120px}
</style>
