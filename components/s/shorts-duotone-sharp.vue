<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="yx992yblb"/><path class="n9adakycj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shorts-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.n9adakycj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m18 9l3 10h-7l-2-5l-2 5H3L6 9m0 0V5h12v4M6 9h12");
}

.yx992yblb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6 5h12v4l3 10h-7l-2-5l-2 5H3L6 9Z");
}

</style>
