<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zczc9ccrp"/><path class="f2kfcibsf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-duocolor-round" /></template>
<style>
.f2kfcibsf {
  d: path("M4 8v8a4 4 0 0 0 4 4h2.127M20 11V8M4 8l1-2c.613-1.226 1.774-2 3-2h8c1.226 0 2.387.774 3 2l1 2M4 8h16");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zczc9ccrp {
  stroke-opacity: 0.4;
  d: path("M21 15v1a2 2 0 0 1-2 2h-5m3-3l-3 3l3 3");
}

</style>
