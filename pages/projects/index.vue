<template>
<main class="fa v"><section><h2>Five things, three crafts</h2><div class="chips filter"><button aria-pressed="true">all</button><button aria-pressed="false">design</button><button aria-pressed="false">video</button><button aria-pressed="false">code</button></div><div class="wall"><article tabindex="0" data-c="design"><b class="dot">brew</b><div><strong>Dareia Coffee</strong><p><a href="/projects/dareia-coffee">Open the full case</a></p></div></article><article tabindex="0" data-c="video"><b class="dot">play</b><div><strong>CTRLPC</strong><p>TikToks about PC builds</p></div></article><article tabindex="0" data-c="code"><b class="dot">ship</b><div><strong>Progscale</strong><p>Web design and development</p></div></article><article tabindex="0" data-c="code"><b class="dot">bot</b><div><strong>AI Trading</strong><p>AI-assisted trading platform</p></div></article><article tabindex="0" data-c="design"><b class="dot">read</b><div><strong>Trading Ebook</strong><p>120 pages of editorial design</p></div></article></div></section></main>
</template>

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
const fs=[...document.querySelectorAll('.fa .filter button')];
fs.forEach(b=>b.onclick=()=>{fs.forEach(x=>x.setAttribute('aria-pressed',x===b));document.querySelectorAll('.fa .wall article').forEach(a=>a.hidden=b.textContent!=='all'&&a.dataset.c!==b.textContent)});
})
</script>
