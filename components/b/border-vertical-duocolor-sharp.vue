<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="now253bdc"/><path class="cblk1ibsl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:border-vertical-duocolor-sharp" /></template>
<style>
.cblk1ibsl {
  d: path("M3 3h.01M7 3h.01M17 3h.01M21 3h-.01M3 7h.01M21 7h-.01M3 12h.01M21 12h-.01M3 17h.01M21 17h-.01M3 21h.01M7 21h.01M17 21h.01M21 21h-.01M7 12h.01M17 12h.01");
}

.now253bdc {
  stroke-opacity: 0.4;
  d: path("M12 3v18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
