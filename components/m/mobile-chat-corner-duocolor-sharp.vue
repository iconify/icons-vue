<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="miug48bpo"/><path class="cevw4rbhq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-duocolor-sharp" /></template>
<style>
.cevw4rbhq {
  d: path("M11 21H3V3h10v8.128");
}

.miug48bpo {
  stroke-opacity: 0.4;
  d: path("M18 19h-1l-2 2v-6h6v4z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
