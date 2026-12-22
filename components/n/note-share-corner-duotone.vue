<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mr8r03jag"/><path class="wa4rs6y0i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-share-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mr8r03jag {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12.168 18.168A4 4 0 0 0 11.121 20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v5h-3a4 4 0 0 0-3.966 3.438a3.9 3.9 0 0 0 .183 1.883c.125.362.033.764-.237 1.035Z");
}

.wa4rs6y0i {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v5m-3 4h4v4m0-4l-6 6");
}

</style>
