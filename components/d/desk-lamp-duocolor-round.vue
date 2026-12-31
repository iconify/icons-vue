<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="gu_mvab4q"/><path class="ep178zbqs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:desk-lamp-duocolor-round" /></template>
<style>
.ep178zbqs {
  d: path("m10 7l2.521-2.521a1 1 0 0 1 1.101-.212l4.54 1.945a1.354 1.354 0 0 1 .424 2.202l-4.172 4.172a1.354 1.354 0 0 1-2.202-.424z");
}

.gu_mvab4q {
  stroke-opacity: 0.4;
  d: path("m8 21l-2.592-6.91a2 2 0 0 1 .337-1.984L10 7M4 21h9");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
