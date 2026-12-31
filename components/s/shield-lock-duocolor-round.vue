<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uc0qux2xx"/><path class="b2jsh3bku"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shield-lock-duocolor-round" /></template>
<style>
.b2jsh3bku {
  d: path("M12 3q3.5 3 7 3a1 1 0 0 1 1 1v3c0 5.5-3.5 9-8 11c-4.5-2-8-5.5-8-11V7a1 1 0 0 1 1-1q3.5 0 7-3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uc0qux2xx {
  stroke-opacity: 0.4;
  d: path("M9 12a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1Zm1-1v-1a2 2 0 1 1 4 0v1");
}

</style>
