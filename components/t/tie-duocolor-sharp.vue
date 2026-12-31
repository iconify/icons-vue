<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="g4en1mbxn"/><path class="ivcflmbhg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tie-duocolor-sharp" /></template>
<style>
.g4en1mbxn {
  stroke-opacity: 0.4;
  d: path("M10 7L8 3h8l-2 4Z");
}

.ivcflmbhg {
  d: path("m14 7l3 9l-5 5l-5-5l3-9");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
