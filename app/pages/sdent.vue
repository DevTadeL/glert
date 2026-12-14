<template>
  <main ref="deck" class="deck">
    <!-- 1: the opening -->
    <section class="opening">
      <div class="church" />
      <div class="opening-text">
        <SdentPixelText class="line" text="One man." />
        <SdentPixelText class="line red" text="No weapon." />
        <SdentPixelText tag="h1" class="name" :text="title" />
      </div>
    </section>

    <!-- 2: the trailer -->
    <section class="trailer">
      <video data-src="trailer" poster="/sdent/trailer.jpg" playsinline controls />
    </section>

    <!-- 3: how it plays -->
    <section class="loop">
      <SdentPixelText tag="h2" text="Every attack against you|is your next weapon." />
      <ol>
        <li v-for="step in steps" :key="step.clip">
          <video :data-src="step.clip" muted loop playsinline />
          <SdentPixelText tag="h3" :text="step.name" />
          <p>{{ step.text }}</p>
        </li>
      </ol>
      <p class="again">The aura is spent. The next attack is already on its way.</p>
    </section>

    <!-- 4: the live demo -->
    <section class="demo">
      <SdentPixelText tag="h2" class="huge" text="0.07 s" />
      <p class="lead">That's the window for a perfect parry.</p>
      <div class="window" aria-hidden="true">
        <span class="perfect" /><span class="block" />
      </div>
      <div class="window-labels"><span>Perfect: you get the aura</span><span>Late: just a block (up to 0.4 s)</span></div>
      <SdentPixelText class="ask" text="Who wants to try?" />
    </section>

    <!-- 5: the playtest -->
    <section class="playtest">
      <div class="testing">
        <SdentPixelText tag="h2" text="Playtesting" />
        <p class="lead">We let people play, watch what they do, and change the game.</p>
      </div>
      <div class="findings">
        <div>
          <SdentPixelText tag="h3" text="Blocking was too good." />
          <div class="keys spam" aria-hidden="true"><kbd v-for="n in 9" :key="n" :style="{ animationDelay: `${n * 0.07}s` }">F</kbd></div>
          <p><b>Before:</b> everyone just mashed F.</p>
          <div class="keys" aria-hidden="true"><kbd class="one">F</kbd></div>
          <p><b>Now:</b> a block costs 1 second. Only a perfect parry is free.</p>
        </div>
        <div>
          <SdentPixelText tag="h3" text="The dash felt weird." />
          <div class="scene to-mouse" aria-hidden="true">
            <svg class="cursor" viewBox="0 0 8 11" shape-rendering="crispEdges"><path d="M0 0h1v1h1v1h1v1h1v1h1v1h1v1h1v1h1v1H5v1h1v2H4V9H3V8H2v1H1v1H0z" fill="currentColor" /></svg>
            <div class="hero"><i class="walk" /><i class="dash" /></div>
          </div>
          <p><b>Before:</b> it went to the mouse, wherever you were walking.</p>
          <div class="scene to-walk" aria-hidden="true">
            <svg class="cursor" viewBox="0 0 8 11" shape-rendering="crispEdges"><path d="M0 0h1v1h1v1h1v1h1v1h1v1h1v1h1v1h1v1H5v1h1v2H4V9H3V8H2v1H1v1H0z" fill="currentColor" /></svg>
            <div class="hero"><i class="walk" /><i class="dash" /></div>
          </div>
          <p><b>Now:</b> it goes where you're walking.</p>
        </div>
      </div>
    </section>

    <!-- 6: where it's going -->
    <section class="ending">
      <div class="church" />
      <div class="ending-text">
        <SdentPixelText tag="h2" text="He isn't there yet." />
        <div class="road">
          <div v-for="part in road" :key="part.name">
            <SdentPixelText tag="h3" :text="part.name" />
            <ul><li v-for="item in part.items" :key="item">{{ item }}</li></ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 7: the last word -->
    <section class="snowman">
      <video data-src="schneemann" muted loop playsinline />
      <div class="grim">
        <img src="/sdent/grim.png" alt="Grim, the burning skull">
        <p>“Questions? Go ahead. Just don't punch the snowman.”</p>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
// The publisher pitch, one full screen per topic. Arrow keys, space or a clicker move through it; scrolling works too.
const title = 'Daemonolith'
useHead({ title })

const steps = [
  { clip: 'parry', name: 'Parry', text: 'At the right moment.' },
  { clip: 'aura', name: 'Aura', text: 'You take their element: fire, ice, arcane, laser or lightning.' },
  { clip: 'schwert', name: 'Sword', text: 'Your fists become a blade. Your dash cuts through enemies.' },
  { clip: 'special', name: 'Special', text: 'Let it all out at once.' },
]
const road = [
  { name: 'Today', items: ['7 waves, 2 bosses', '5 elements', 'Playable from start to finish'] },
  { name: 'Next', items: ['Demon Courts: the current loop, expanded', 'New places and bosses', 'Music and sound'] },
  { name: 'What we need', items: ['Time to work on it full-time', 'Someone for sound', 'A partner for the release'] },
]

const deck = ref<HTMLElement>()
const urls: string[] = []
let observer: IntersectionObserver | undefined
let current = 0

const sections = () => Array.from(deck.value?.children ?? []) as HTMLElement[]

function go(to: number) {
  const all = sections()
  current = Math.max(0, Math.min(all.length - 1, to))
  all[current]?.scrollIntoView({ behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth' })
}

function onKey(e: KeyboardEvent) {
  if (e.metaKey || e.ctrlKey || e.altKey) return
  if (['ArrowRight', 'ArrowDown', 'PageDown', ' ', 'Enter'].includes(e.key)) { e.preventDefault(); if (!e.repeat) go(current + 1) }
  else if (['ArrowLeft', 'ArrowUp', 'PageUp'].includes(e.key)) { e.preventDefault(); if (!e.repeat) go(current - 1) }
  else if (e.key === 'Home') go(0)
  else if (e.key === 'End') go(sections().length - 1)
  else if (e.key === 'f') { if (document.fullscreenElement) document.exitFullscreen(); else document.documentElement.requestFullscreen() }
}

// Every clip is fetched whole up front: the server doesn't do partial requests (Safari won't stream without them),
// and the pitch keeps playing if the Wi-Fi drops.
async function load(video: HTMLVideoElement) {
  const file = `/sdent/${video.dataset.src}.mp4`
  try {
    const url = URL.createObjectURL(await (await fetch(file)).blob())
    urls.push(url)
    video.src = url
  } catch { video.src = file }
  if (video.closest('section')?.classList.contains('on')) video.play().catch(() => {})
}

onMounted(() => {
  deck.value?.querySelectorAll('video').forEach(load)
  window.addEventListener('keydown', onKey, { capture: true })
  // Only the screen you're on plays.
  observer = new IntersectionObserver((entries) => {
    for (const entry of entries) {
      const on = entry.isIntersecting
      entry.target.classList.toggle('on', on)
      if (on) current = sections().indexOf(entry.target as HTMLElement)
      entry.target.querySelectorAll('video').forEach((video) => {
        if (!on) { video.pause(); return }
        video.currentTime = 0
        video.play().catch(() => {}) // no sound allowed before the first key or click: the controls are there
      })
    }
  }, { threshold: 0.6 })
  sections().forEach(s => observer!.observe(s))
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKey, { capture: true })
  observer?.disconnect()
  urls.forEach(url => URL.revokeObjectURL(url))
})
</script>

<style scoped>
.deck {
  --bone: #f6e7c8; --fire: #ffb548; --blood: #e0433f; --stone: #17131f; --night: #0b090f; --dim: #b3a6b8;
  height: 100dvh; overflow-y: auto; scroll-snap-type: y mandatory;
  background: var(--night); color: var(--bone);
  font: 400 clamp(1rem, 1.55vw, 1.9rem)/1.4 'Iowan Old Style', Palatino, 'Palatino Linotype', Georgia, serif;
}
section { position: relative; min-height: 100dvh; scroll-snap-align: start; padding: 6vh 6vw; display: flex; flex-direction: column; justify-content: center; overflow: hidden; }
h2 { --size: clamp(1.4rem, 4vw, 5rem); color: var(--bone); }
h3 { --size: clamp(1rem, 1.5vw, 1.9rem); color: var(--fire); }
video { display: block; }

.church { position: absolute; inset: 0; background: url('/sdent/kirche.webp') center / cover; image-rendering: pixelated; }
.church::after { content: ''; position: absolute; inset: 0; background: linear-gradient(to top, var(--night) 4%, rgb(11 9 15 / 0.25) 55%, rgb(11 9 15 / 0.45)); }
.on .church { animation: walk-in 24s ease-out both; }
@keyframes walk-in { from { transform: scale(1); } to { transform: scale(1.14); } }

.opening { justify-content: flex-end; }
.opening-text { position: relative; display: grid; gap: 2.2vh; }
.line { --size: clamp(1.1rem, 2.6vw, 3.2rem); }
.red { color: var(--blood); }
.name { --size: clamp(1.9rem, 9vw, 12rem); color: var(--fire); margin-top: 2vh; }
.on .line, .on .name { animation: cut-in 0.01s both; }
.on .line { animation-delay: 0.8s; }
.on .red { animation-delay: 1.8s; }
.on .name { animation-delay: 3s; }
@keyframes cut-in { from { opacity: 0; } to { opacity: 1; } }

.trailer { padding: 0; background: #000; }
.trailer video { width: 100%; height: 100dvh; object-fit: contain; }

.loop { gap: 6vh; background: var(--stone); }
.loop ol { list-style: none; display: grid; grid-template-columns: repeat(4, 1fr); gap: 1.6vw; }
.loop li { display: flex; flex-direction: column; gap: 1.8vh; }
.loop video { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; image-rendering: pixelated; }
.loop li p { color: var(--dim); text-wrap: balance; }
.again { color: var(--bone); }

.demo { gap: 3vh; }
.huge { --size: clamp(5rem, 19vw, 24rem); color: var(--fire); }
.lead { font-size: 1.35em; }
.window { display: flex; height: 5vh; margin-top: 2vh; }
.perfect { flex: 7; background: var(--fire); }
.block { flex: 33; background: #3a3148; }
.window-labels { display: flex; justify-content: space-between; gap: 2rem; color: var(--dim); }
.window-labels span:first-child { color: var(--fire); }
.ask { --size: clamp(1.3rem, 3.4vw, 4.2rem); margin-top: 4vh; color: var(--bone); }

.playtest { gap: 6vh; background: var(--stone); }
.testing { display: grid; gap: 2.4vh; }
.testing h2 { color: var(--fire); }
.findings { --row: clamp(3rem, 6.4vw, 14vh); display: grid; grid-template-columns: 1fr 1fr; gap: 6vw; }
.findings h3 { --size: clamp(1rem, 1.9vw, 2.4rem); color: var(--bone); margin-bottom: 4vh; }
.findings p { color: var(--dim); margin-top: 1.4vh; }
.findings p:not(:last-child) { margin-bottom: 3.4vh; }
.findings b { color: var(--bone); }
.keys { display: flex; gap: 0.5vw; height: var(--row); align-items: center; }
kbd { font: 700 clamp(1rem, 1.8vw, 2.2rem)/1 ui-monospace, Menlo, monospace; display: grid; place-items: center; width: 3.8vw; min-width: 1.7rem; aspect-ratio: 1; background: #3a3148; color: var(--bone); border-bottom: 0.5vw solid #241d30; }
.on .spam kbd { animation: mash 0.28s steps(2) infinite; }
@keyframes mash { 50% { transform: translateY(0.5vw); border-bottom-width: 0; background: var(--blood); } }
.one { background: var(--fire); color: var(--night); border-bottom-color: #a8651b; }

/* The dash, with the game's own sprites: he walks right, the mouse is behind him. */
.scene { position: relative; height: var(--row); background: #3a3148; overflow: hidden; container-type: inline-size; }
.cursor { position: absolute; left: 7%; top: 16%; height: 34%; color: var(--bone); z-index: 1; }
.hero { position: absolute; bottom: 4%; left: 0; height: 88%; aspect-ratio: 58 / 62; transform: translateX(40cqw); }
.hero i { position: absolute; bottom: 0; height: 100%; image-rendering: pixelated; }
.walk { left: 0; width: 100%; background: url('/sdent/walk.png') 0 0 / 800% 100%; opacity: 0; }
.dash { right: 0; aspect-ratio: 122 / 63; background: url('/sdent/dash.png') 0 0 / 100% 100%; }
.to-mouse .dash { right: auto; left: 0; transform: scaleX(-1); }
.on .to-mouse .hero { animation: dash-back 2.6s linear infinite; }
.on .to-walk .hero { animation: dash-on 2.6s linear infinite; }
.on .walk { animation: steps 0.8s steps(8, jump-none) infinite, walking 2.6s step-end infinite; }
.on .dash { animation: dashing 2.6s step-end infinite; }
@keyframes steps { to { background-position-x: 100%; } }
@keyframes dash-back { 0% { transform: translateX(10cqw); } 60% { transform: translateX(62cqw); } 76%, 100% { transform: translateX(10cqw); } }
@keyframes dash-on { 0% { transform: translateX(-20cqw); } 60% { transform: translateX(32cqw); } 76% { transform: translateX(84cqw); } 100% { transform: translateX(105cqw); } }
@keyframes walking { 0% { opacity: 1; } 60% { opacity: 0; } 76% { opacity: 1; } }
@keyframes dashing { 0% { opacity: 0; } 60% { opacity: 1; } 76% { opacity: 0; } }

.ending .church::after { background: linear-gradient(to top, var(--night) 22%, rgb(11 9 15 / 0.35) 85%); }
.ending { justify-content: flex-end; }
.ending-text { position: relative; display: grid; gap: 6vh; }
.road { display: grid; grid-template-columns: repeat(3, 1fr); gap: 4vw; }
.road ul { list-style: none; margin-top: 2.4vh; display: grid; gap: 0.8vh; }

.snowman { padding: 0; }
.snowman video { width: 100%; height: 100dvh; object-fit: cover; image-rendering: pixelated; }
.grim { position: absolute; left: 6vw; right: 6vw; bottom: 7vh; display: flex; align-items: center; gap: 2vw; padding: 2.4vh 2.4vw; background: var(--night); font-size: 1.25em; }
.grim img { width: clamp(3rem, 6vw, 7rem); image-rendering: pixelated; flex: none; }

@media (max-width: 760px) {
  section { padding: 8vh 1.25rem; }
  .trailer, .snowman { padding: 0; }
  .deck { scroll-snap-type: y proximity; }
  .loop ol { grid-template-columns: 1fr 1fr; gap: 1.2rem; }
  .findings, .road { grid-template-columns: 1fr; gap: 2rem; }
  .playtest { gap: 4vh; }
  .findings h3 { margin-bottom: 1.6vh; }
  .findings p:not(:last-child) { margin-bottom: 1.8vh; }
  .snowman video { object-position: 62% center; }
  .grim { left: 1rem; right: 1rem; }
}
@media (prefers-reduced-motion: reduce) {
  .on .church, .on .line, .on .name, .on .spam kbd, .on .scene * { animation: none; }
}
</style>
