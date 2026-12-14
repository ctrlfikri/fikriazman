<template>
<main class="fa v"><header class="hero">
<div class="side"><p class="the">the</p><h1>de<span class="box">signer</span></h1><p class="pos">noun</p><p>Someone who makes it look good. I’m Fikri, and I design brands, posters and videos.</p></div><div class="side code" aria-hidden="true"><p class="the">the</p><h1>de<span class="box">veloper</span></h1><p class="pos">noun</p><p>Someone who makes it work right. Same Fikri, building with Nuxt, Django and PostgreSQL.</p></div><span class="meta plus" style="left:5vw;top:20px">+</span><span class="meta " style="right:5vw;top:28px">a portfolio in two halves</span><span class="meta " style="left:5vw;bottom:36px">Seremban, Malaysia</span><span class="meta plus" style="right:5vw;bottom:88px">+</span><button class="flipbtn" aria-pressed="false">Flip sides</button>
</header><section id="work"><h2>Things I’ve <span class="box">made</span></h2><div class="stack"><NuxtLink class="card" style="--i:0" to="/projects/dareia"><span class="logo"><img src="/dclogo.png" alt="" onerror="this.outerHTML='<b>brew</b>'"></span><strong>Dareia Coffee</strong><p>A warm brand identity for a coffee business.</p></NuxtLink><NuxtLink class="card" style="--i:1" to="/projects/dareia-thai"><span class="logo"><b>eat</b></span><strong>Dareia × Thai Food</strong><p>A website for a Thai, Western and coffee spot in Farlim, Penang.</p></NuxtLink><NuxtLink class="card" style="--i:2" to="/projects/ctrlpc"><span class="logo"><img src="/ctrlpclogo.png" alt="" onerror="this.outerHTML='<b>play</b>'"></span><strong>CTRLPC</strong><p>Short videos about custom PC builds and hardware.</p></NuxtLink><NuxtLink class="card" style="--i:3" to="/projects/progscale"><span class="logo"><img src="/progscalelogo.png" alt="" onerror="this.outerHTML='<b>ship</b>'"></span><strong>Progscale</strong><p>Web design and development for modern web apps.</p></NuxtLink><NuxtLink class="card" style="--i:4" to="/projects/ai-trading"><span class="logo"><img src="/self-work-logo.png" alt="" onerror="this.outerHTML='<b>bot</b>'"></span><strong>AI Trading</strong><p>A trading platform using AI models for prediction and automation.</p></NuxtLink><NuxtLink class="card" style="--i:5" to="/projects/ebook"><span class="logo"><b>read</b></span><strong>Trading Ebook</strong><p>A 120-page ebook with infographics and editorial storytelling.</p></NuxtLink></div></section>
<section><h2>Skills with <span class="box">gravity</span></h2><p>Grab one and throw it. Bigger means I’m stronger at it.</p><div class="pit"></div></section>
<section class="time"><h2>How I got <span class="box">here</span></h2><div class="year" aria-live="polite"><i></i><i></i><i></i><i></i></div><p class="what" aria-live="polite"></p><input type="range" min="0" max="5" value="0" aria-label="Drag through the years"></section></main>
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
const q=s=>document.querySelector('.fa '+s),all=s=>[...document.querySelectorAll('.fa '+s)];
all('.card').forEach(c=>{c.onpointermove=e=>{const b=c.getBoundingClientRect();c.style.rotate=`${-(e.clientY-b.top)/b.height+.5} ${(e.clientX-b.left)/b.width-.5} 0 7deg`};c.onpointerleave=()=>c.style.rotate=''});
const pit=q('.pit');let held,px,py;
const balls=[['Nuxt',150],['Photoshop',150],['CapCut',145],['Django',130],['Tailwind',135],['Vegas Pro',130],['PC builds',130],['PostgreSQL',125],['n8n',100],['Illustrator',115],['AI tools',105],['BSOD fixes',115]].map(([t,d],i)=>{const el=document.createElement('button');el.textContent=t;pit.append(el);const k=innerWidth<600?.65:1;el.style.width=el.style.height=d*k+'px';const b={el,r:d*k/2,x:60+i*97%300,y:60+i*31%200,u:i%3-1,w:0};el.onpointerdown=e=>{held=b;px=e.clientX;py=e.clientY;el.setPointerCapture(e.pointerId)};el.onpointermove=e=>{if(held!==b)return;b.u=e.clientX-px;b.w=e.clientY-py;b.x+=b.u;b.y+=b.w;px=e.clientX;py=e.clientY};el.onpointerup=el.onpointercancel=()=>held=null;return b});
(function tick(){if(!pit.isConnected)return;const W=pit.clientWidth,H=pit.clientHeight;if(W){balls.forEach(b=>{if(b!==held){b.w+=.45;b.x+=b.u*=.99;b.y+=b.w*=.99}});
balls.forEach((a,i)=>balls.slice(i+1).forEach(b=>{const dx=b.x-a.x,dy=b.y-a.y,d=Math.hypot(dx,dy)||1,o=a.r+b.r-d;if(o>0){const nx=dx/d,ny=dy/d;a.x-=nx*o/2;a.y-=ny*o/2;b.x+=nx*o/2;b.y+=ny*o/2;const v=((b.u-a.u)*nx+(b.w-a.w)*ny)*.6;if(v<0){a.u+=v*nx;a.w+=v*ny;b.u-=v*nx;b.w-=v*ny}}}));
balls.forEach(b=>{if(b.x<b.r){b.x=b.r;b.u*=-.6}if(b.x>W-b.r){b.x=W-b.r;b.u*=-.6}if(b.y<b.r){b.y=b.r;b.w*=-.5}if(b.y>H-b.r){b.y=H-b.r;b.w*=-.4}b.el.style.translate=`${b.x-b.r}px ${b.y-b.r}px`})}requestAnimationFrame(tick)})();
const years=[['2012','National boarding school. SPM, volleyball, creative competitions.'],['2017','Matriculation, science stream.'],['2018','BIT in Web Technology with Honours, finished 2022.'],['2020','Kopii Computer. Repairs and aftersales.'],['2023','Ssquad Global service desk, CTRLPC video and web, Dareia design.'],['2024','Full-stack work of my own: Django, Vue, PostgreSQL, n8n.']];
const cols=all('.year i');cols.forEach(c=>c.innerHTML=[0,1,2,3,4,5,6,7,8,9].map(n=>`<b>${n}</b>`).join(''));
const go=n=>{cols.forEach((c,i)=>c.style.translate=`0 ${-years[n][0][i]*10}%`);q('.what').textContent=years[n][1]};q('.time input').oninput=e=>go(+e.target.value);go(0);
})
</script>
