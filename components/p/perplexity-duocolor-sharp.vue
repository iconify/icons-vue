<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ajgmb9h3q"/><path class="cabh7o-yx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:perplexity-duocolor-sharp" /></template>
<style>
.ajgmb9h3q {
  stroke-opacity: 0.4;
  d: path("M7 15H3V9h18v6h-4");
}

.cabh7o-yx {
  d: path("M12 3v18M7 9V4l5 5l5-5v5M7 21v-7l5-5l5 5v7M7 21l5-5l5 5");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
