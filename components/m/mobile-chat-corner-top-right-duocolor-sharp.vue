<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="c1vgusbgu"/><path class="igutvybbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-top-right-duocolor-sharp" /></template>
<style>
.c1vgusbgu {
  stroke-opacity: 0.4;
  d: path("M17 8h-1l-3 3V3h8v5z");
}

.igutvybbi {
  d: path("M9 3H3v18h10v-6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
