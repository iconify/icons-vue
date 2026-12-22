<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uvg5t9-zi"/><path class="vxkn-gb-f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-upload-corner-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uvg5t9-zi {
  stroke-opacity: 0.4;
  d: path("m21 18l-3-3l-3 3m3-3v6");
}

.vxkn-gb-f {
  d: path("M11.535 21H3V3h18v8.535M3 16l5-5l4.172 4.172M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
