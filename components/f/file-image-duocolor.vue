<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="oei_meb4f"/><path class="qvcpzubvw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-image-duocolor" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.oei_meb4f {
  stroke-opacity: 0.4;
  d: path("m5 17l2-2a1.414 1.414 0 0 1 2 0a1.414 1.414 0 0 0 2 0l2-2a1.414 1.414 0 0 1 2 0l4 4M8 9a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.qvcpzubvw {
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4");
}

</style>
