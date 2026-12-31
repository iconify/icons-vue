<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="sqo6ocxat"/><path class="h_6lezd_h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chair-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h_6lezd_h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 13h14v4H5Zm2 4v4m10-4v4M7 13L8 3h8l1 10");
}

.sqo6ocxat {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 13L8 3h8l1 10h2v4H5v-4Z");
}

</style>
