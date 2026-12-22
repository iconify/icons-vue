<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="avohsfpje"/><path class="bk1b1zb3y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-upload-corner-duotone-sharp" /></template>
<style>
.avohsfpje {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 13.344h-.986l-.014.005l-.773 3.302a4 4 0 0 0 .308 3.361V21H3V3h10Z");
}

.bk1b1zb3y {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H3V3h10v10.344M21 18l-3-3l-3 3m3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

</style>
