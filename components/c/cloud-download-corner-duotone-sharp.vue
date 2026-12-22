<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="w396uacko"/><path class="mi1hvskdb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-download-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mi1hvskdb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2m-3 7l3 3l3-3m-3 3v-6");
}

.w396uacko {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 11h-.018c-1.056 0-2.068.42-2.814 1.168l-3 3A4 4 0 0 0 11.12 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2");
}

</style>
