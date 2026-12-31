<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="kfhgxfbyo"/><path class="hgmcqlbcj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:donut-duocolor-sharp" /></template>
<style>
.hgmcqlbcj {
  d: path("M3 12a9 9 0 1 0 18 0a9 9 0 0 0-18 0m6 0a3 3 0 1 0 6 0a3 3 0 0 0-6 0");
}

.kfhgxfbyo {
  stroke-opacity: 0.4;
  d: path("m12.435 5.546l.8 1.025m3.052 1.82l1.256.336m.704 3.534l-.61 1.148m-2.195 4.068l-1.25-.358m-4.08.262l-1.295.113m-2.677-2.83l.444-1.222m.555-4.156l-.226-1.28");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
