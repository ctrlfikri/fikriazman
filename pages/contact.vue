<template>
<main class="fa v"><section><h2>Write it <span class="box">big.</span></h2><p class="live dot" aria-live="off">hello Fikri,</p><form><input name="n" required placeholder="Your name" aria-label="Your name"><textarea name="m" required rows="4" placeholder="Tell me about your idea" aria-label="Message"></textarea><button>Open in my email app</button></form></section></main>
</template>

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
const f=document.querySelector('.fa form'),live=document.querySelector('.fa .live');
f.oninput=()=>live.textContent='hello Fikri,\n'+f.m.value+(f.n.value?'\nfrom '+f.n.value:'');
f.onsubmit=e=>{e.preventDefault();location.href='mailto:fikriazmanofficial@gmail.com?subject='+encodeURIComponent('Hello from '+f.n.value)+'&body='+encodeURIComponent(f.m.value)};
})
</script>
