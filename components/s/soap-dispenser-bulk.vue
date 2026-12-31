<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kt4dmgbny"/><path class="n_veabewl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:soap-dispenser-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kt4dmgbny {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 8a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H9a3 3 0 0 1-3-3v-8a3 3 0 0 1 3-3");
}

.n_veabewl {
  d: path("M12 2h1a3 3 0 0 1 3 3a1 1 0 0 1-2 0a.997.997 0 0 0-1-1v3a1 1 0 0 1-1 1h2a1 1 0 0 1 0 2h-4a1 1 0 0 1 0-2h2a1 1 0 0 1-1-1V4H9a1 1 0 0 1 0-2Z");
}

</style>
