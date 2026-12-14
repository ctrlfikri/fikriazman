<template>
<main class="fa v"><section><h2>Six <span class="box">things</span></h2><p>Drag to spin. Tap one to open it.</p><div class="ring"><NuxtLink class="coin" to="/projects/dareia"><span class="logo"><img src="/dclogo.png" alt="" onerror="this.outerHTML='<b>brew</b>'"></span><strong>Dareia Coffee</strong></NuxtLink><NuxtLink class="coin" to="/projects/dareia-thai"><span class="logo"><b>eat</b></span><strong>Dareia × Thai Food</strong></NuxtLink><NuxtLink class="coin" to="/projects/ctrlpc"><span class="logo"><img src="/ctrlpclogo.png" alt="" onerror="this.outerHTML='<b>play</b>'"></span><strong>CTRLPC</strong></NuxtLink><NuxtLink class="coin" to="/projects/progscale"><span class="logo"><img src="/progscalelogo.png" alt="" onerror="this.outerHTML='<b>ship</b>'"></span><strong>Progscale</strong></NuxtLink><NuxtLink class="coin" to="/projects/ai-trading"><span class="logo"><img src="/self-work-logo.png" alt="" onerror="this.outerHTML='<b>bot</b>'"></span><strong>AI Trading</strong></NuxtLink><NuxtLink class="coin" to="/projects/ebook"><span class="logo"><b>read</b></span><strong>Trading Ebook</strong></NuxtLink></div></section>
<section><h2>Web <span class="box">showreel</span></h2><div class="flow"></div><div class="chips"><button class="prev" aria-label="Previous site">←</button><button class="nxt" aria-label="Next site">→</button></div></section>
<section class="gfx"><h2>Design and <span class="box">video</span></h2><div class="lane"><div></div></div><div class="lane back"><div></div></div></section></main>
</template>

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
const LIVE=true;
const q=s=>document.querySelector('.fa '+s),all=s=>[...document.querySelectorAll('.fa '+s)],still=matchMedia('(prefers-reduced-motion:reduce)').matches;
const ring=q('.ring'),coins=all('.coin');let a=0,drag=null,moved=0;
ring.onpointerdown=e=>{drag=e.clientX;moved=0};ring.onpointermove=e=>{if(drag===null)return;a+=(e.clientX-drag)*.008;moved+=Math.abs(e.clientX-drag);drag=e.clientX};ring.onpointerup=ring.onpointerleave=ring.onpointercancel=()=>drag=null;
coins.forEach(c=>{c.draggable=false;c.addEventListener('click',e=>{if(moved>8){e.preventDefault();e.stopImmediatePropagation()}},true);c.onfocus=()=>a=-coins.indexOf(c)*Math.PI/3});
(function spin(){if(!ring.isConnected)return;if(drag===null&&!still&&!ring.matches(':hover,:focus-within'))a+=.004;const R=Math.min(ring.clientWidth*.36,430);coins.forEach((c,i)=>{const t=a+i*Math.PI/3,z=Math.cos(t);c.style.transform=`translate3d(${Math.sin(t)*R}px,${z*50}px,0) scale(${.72+z*.28})`;c.style.zIndex=Math.round(z*10)+20;c.style.opacity=.45+.55*(z+1)/2});requestAnimationFrame(spin)})();
const sites=[['FX Terox','fxrox.vercel.app','Signal-first FX intelligence.','#0d0d0c',''],['Dareia × Thai Food','dareiacoffeexthaifood.vercel.app','Where Thai fire meets café calm.','#D3202A',''],['Geli-Geli Odyssey','oncallmassage.vercel.app','Slow the night down.','#0d0709',''],['Always Ahead','always-ahead-mockup.vercel.app','Freight and logistics.','#1B2E52',''],['HR Research Team','hrresearchteam.vercel.app','The maths behind market moves.','#141414','']];
const flow=q('.flow');let now=0;
const cardsW=sites.map(([name,url,line,bg],i)=>{const el=document.createElement('article');el.innerHTML=`<div class="view" style="background:${bg}"></div><a href="https://${url}" target="_blank" rel="noopener">${name} ↗</a>`;el.onclick=()=>{if(i!==now)show(i)};flow.append(el);return el});
function show(i){now=(i+sites.length)%sites.length;cardsW.forEach((el,n)=>{let d=(n-now+sites.length)%sites.length;if(d>sites.length/2)d-=sites.length;el.style.transform=`translateX(calc(-50% + ${d*58}%)) scale(${1-Math.abs(d)*.2}) rotateY(${-d*28}deg)`;el.style.zIndex=9-Math.abs(d);el.style.opacity=Math.abs(d)>1?0:1;el.inert=Math.abs(d)>1;
const [name,url,line,,clip]=sites[n],v=el.firstChild;if(d===0&&clip)v.innerHTML=`<video src="${clip}" autoplay muted loop playsinline></video>`;else if(d===0&&LIVE){v.innerHTML=`<iframe src="https://${url}" title="${name}" tabindex="-1"></iframe>`;v.style.setProperty('--k',v.clientWidth/1280)}else v.innerHTML=`<strong>${line}</strong>`})}
q('.prev').onclick=()=>show(now-1);q('.nxt').onclick=()=>show(now+1);show(0);
const timer=setInterval(()=>{if(!flow.isConnected)return clearInterval(timer);if(!still&&flow.offsetParent&&!flow.matches(':hover'))show(now+1)},5000);
// [file in public/, placeholder shape]
const rows=[[['horizontal banner-1.webp',2.6],['1.webp',.71],['vertical banner-1.webp',.4],['ramadan-1.webp',1],['crsl-1.jpeg',1],['mednes-1.webp',.71],['horizontal banner-2.webp',2.6],['2.webp',.71],['3.webp',.71],['voucher.png',1.8],['vertical banner-2.webp',.4],['4.webp',.71]],[['mffn-1.webp',1],['horizontal banner-3.webp',2.6],['ramadan-2.webp',1],['crsl-2.png',1],['vertical banner-3.webp',.4],['5.webp',.71],['mednes-2.webp',.71],['6.webp',.71],['ebook.png',.71],['crsl-3.jpg',1],['7.webp',.71],['mokup.png',1.5],['coffees.png',1]]];
all('.lane>div').forEach((lane,r)=>[...rows[r],...rows[r]].forEach(([f,ratio],i)=>{const img=new Image();img.alt=i<rows[r].length?f.replace(/\.\w+$/,''):'';img.onerror=()=>{const d=document.createElement('span');d.textContent=f;d.style.aspectRatio=ratio;img.replaceWith(d)};lane.append(img);img.src='/'+encodeURIComponent(f)}));
})
</script>
