<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="avohsfpje"/><path class="o-b_wf4li"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-download-corner-duotone-sharp" /></template>
<style>
.avohsfpje {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 13.344h-.986l-.014.005l-.773 3.302a4 4 0 0 0 .308 3.361V21H3V3h10Z");
}

.ft5dv1b6b {
  fill: none;
}

.o-b_wf4li {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H3V3h10v10.344M15 18l3 3l3-3m-3 3v-6");
}

</style>
