<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lon2yqb-x"/><path class="j8zh8fw9s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-close-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.j8zh8fw9s {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 3l9 7l-3 11H6L3 10zm-2 8l4 4m0-4l-4 4");
}

.lon2yqb-x {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m12 3l9 7l-3 11H6L3 10Z");
}

</style>
