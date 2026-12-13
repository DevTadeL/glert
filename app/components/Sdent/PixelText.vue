<template>
  <component :is="tag" class="pixel-text">
    <span class="sr">{{ text }}</span>
    <svg v-for="(line, i) in lines" :key="i" :viewBox="`0 0 ${line.width} 7`" :style="{ aspectRatio: `${line.width} / 7` }" shape-rendering="crispEdges" aria-hidden="true">
      <path :d="line.path" fill="currentColor" />
    </svg>
  </component>
</template>

<script setup lang="ts">
import { glyphs } from './font'

// Text in the game's pixel font, drawn as an SVG. The height comes from --size; "|" breaks the line.
const props = withDefaults(defineProps<{ text: string; tag?: string }>(), { tag: 'p' })

const lines = computed(() => props.text.toUpperCase().split('|').map((line) => {
  let x = 0
  let path = ''
  for (const ch of line) {
    const rows = glyphs[ch]
    if (!rows) { x += 4; continue }
    rows.forEach((row, y) => {
      for (let i = 0; i < 5; i++) if (row & (0x10 >> i)) path += `M${x + i} ${y}h1v1h-1z`
    })
    x += 6
  }
  return { path, width: Math.max(1, x - 1) }
}))
</script>

<style scoped>
.pixel-text { display: flex; flex-direction: column; gap: calc(var(--size) * 0.42); align-items: var(--align, flex-start); }
svg { height: var(--size); max-width: 100%; display: block; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
</style>
