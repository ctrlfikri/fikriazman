<template>
<main class="fa v">
  <section class="phead"><NuxtLink to="/projects">All work</NuxtLink><div class="badge">{{ p.word }}</div><h2>{{ p.name.split(' ').slice(0, -1).join(' ') }} <span class="box">{{ p.name.split(' ').pop() }}</span></h2><p>{{ p.line }}</p><p><small>{{ p.role }}<br>{{ p.tools }}</small></p></section>
  <section v-if="p.story"><h2>The <span class="box">story</span></h2><p>{{ p.story }}</p></section>
  <section><h2>What I <span class="box">did</span></h2><div v-for="d in p.did" :key="d" class="row"><b>●</b><p><strong>{{ d }}</strong></p></div></section>
  <section><h2><span class="box">Gallery</span></h2>
    <div class="film" tabindex="0">
      <figure v-for="s in p.shots" :key="p.slug + s.title" :class="s.shape">
        <div v-if="!s.src">your file here</div>
        <video v-else-if="/\.(mp4|webm)$/i.test(s.src)" :src="s.src" controls playsinline />
        <img v-else :src="s.src" :alt="s.title">
        <figcaption>{{ s.title }}</figcaption>
      </figure>
    </div>
    <NuxtLink class="next" :to="'/projects/' + next.slug">Next: {{ next.name }}</NuxtLink>
  </section>
</main>
</template>

<script setup>
import { computed } from 'vue'
// edit your project text and files here (files go in public/)
const projects = [
 {
  "slug": "dareia",
  "word": "brew",
  "name": "Dareia Coffee",
  "line": "A warm brand identity for a coffee business.",
  "role": "Graphic designer, 2023 to now",
  "tools": "Photoshop, Illustrator, Canva",
  "story": "",
  "did": [
   "Banners and flyers",
   "Menu panels",
   "Social media posters",
   "Campaign visuals"
  ],
  "shots": [
   {
    "title": "Menu before",
    "shape": "post",
    "src": "/before-menu.webp"
   },
   {
    "title": "Menu after",
    "shape": "post",
    "src": "/after-menu.webp"
   },
   {
    "title": "Mockup",
    "shape": "wide",
    "src": "/mokup.png"
   },
   {
    "title": "Voucher",
    "shape": "wide",
    "src": "/voucher.png"
   },
   {
    "title": "Coffees",
    "shape": "post",
    "src": "/coffees.png"
   },
   {
    "title": "1",
    "shape": "post",
    "src": "/1.webp"
   },
   {
    "title": "2",
    "shape": "post",
    "src": "/2.webp"
   },
   {
    "title": "3",
    "shape": "post",
    "src": "/3.webp"
   },
   {
    "title": "4",
    "shape": "post",
    "src": "/4.webp"
   },
   {
    "title": "5",
    "shape": "post",
    "src": "/5.webp"
   },
   {
    "title": "6",
    "shape": "post",
    "src": "/6.webp"
   },
   {
    "title": "7",
    "shape": "post",
    "src": "/7.webp"
   }
  ],
  "logo": "/dclogo.png"
 },
 {
  "slug": "dareia-thai",
  "word": "eat",
  "name": "Dareia × Thai Food",
  "line": "A website for a Thai, Western and coffee spot in Farlim, Penang.",
  "role": "Web design and development",
  "tools": "Live at dareiacoffeexthaifood.vercel.app",
  "story": "",
  "did": [
   "Menu and ordering flow",
   "Table and event booking",
   "Spin-the-wok dish picker",
   "Set lunch countdown"
  ],
  "shots": [
   {
    "title": "banner",
    "shape": "post",
    "src": "/banner.jpg"
   },
   {
    "title": "cafe",
    "shape": "post",
    "src": "/cafe.png"
   }
  ],
  "logo": ""
 },
 {
  "slug": "ctrlpc",
  "word": "play",
  "name": "CTRLPC",
  "line": "Short videos about custom PC builds and hardware.",
  "role": "Technician, web dev and video editor, 2023 to 2024",
  "tools": "CapCut, Vegas Pro, Vue",
  "story": "",
  "did": [
   "TikTok content",
   "Hardware reviews",
   "Company landing page"
  ],
  "shots": [
   {
    "title": "lol1",
    "shape": "tall",
    "src": "/lol1.gif"
   },
   {
    "title": "lol2",
    "shape": "tall",
    "src": "/lol2.gif"
   },
   {
    "title": "lol3",
    "shape": "tall",
    "src": "/lol3.gif"
   },
   {
    "title": "lol4",
    "shape": "tall",
    "src": "/lol4.gif"
   },
   {
    "title": "lol5",
    "shape": "tall",
    "src": "/lol5.gif"
   }
  ],
  "logo": "/ctrlpclogo.png"
 },
 {
  "slug": "progscale",
  "word": "ship",
  "name": "Progscale",
  "line": "Web design and development for modern web apps.",
  "role": "Web design and full-stack development",
  "tools": "Vue, WordPress, Photoshop, Canva",
  "story": "",
  "did": [
   "Web design",
   "Development"
  ],
  "shots": [
   {
    "title": "Home page",
    "shape": "wide",
    "src": ""
   },
   {
    "title": "Inner page",
    "shape": "wide",
    "src": ""
   },
   {
    "title": "Mobile view",
    "shape": "tall",
    "src": ""
   }
  ],
  "logo": "/progscalelogo.png"
 },
 {
  "slug": "ai-trading",
  "word": "bot",
  "name": "AI Trading",
  "line": "A trading platform using AI models for prediction and automation.",
  "role": "Self-driven, full stack",
  "tools": "Next.js, Python, FastAPI, TensorFlow, PostgreSQL",
  "story": "",
  "did": [
   "AI models for prediction",
   "Automation",
   "Web platform"
  ],
  "shots": [
   {
    "title": "Dashboard",
    "shape": "wide",
    "src": ""
   },
   {
    "title": "Signals",
    "shape": "wide",
    "src": ""
   },
   {
    "title": "Mobile view",
    "shape": "tall",
    "src": ""
   }
  ],
  "logo": "/self-work-logo.png"
 },
 {
  "slug": "ebook",
  "word": "read",
  "name": "Trading Ebook",
  "line": "A 120-page ebook with infographics and editorial storytelling.",
  "role": "Editorial design",
  "tools": "InDesign, Illustrator, Photoshop",
  "story": "",
  "did": [
   "Custom infographics",
   "Editorial layout"
  ],
  "shots": [
   {
    "title": "ebook",
    "shape": "post",
    "src": "/ebook.png"
   }
  ],
  "logo": ""
 }
]
const route = useRoute()
const index = computed(() => Math.max(0, projects.findIndex(x => x.slug === route.params.slug)))
if (!projects.some(x => x.slug === route.params.slug)) throw createError({ statusCode: 404 })
const p = computed(() => projects[index.value])
const next = computed(() => projects[(index.value + 1) % projects.length])
</script>
