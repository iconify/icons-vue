<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="znfqslbol"/><path class="hy9oj_ben"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:soap-dispenser-duocolor-sharp" /></template>
<style>
.hy9oj_ben {
  d: path("M7 9h10v12H7Zm3 0V7h4v2");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.znfqslbol {
  stroke-opacity: 0.4;
  d: path("M12 7V3M9 3h6v2");
}

</style>
