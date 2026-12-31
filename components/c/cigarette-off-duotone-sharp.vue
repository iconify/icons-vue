<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="a-6sp51wq"/><path class="einez3bht"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cigarette-off-duotone-sharp" /></template>
<style>
.a-6sp51wq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 19H3v-4h13Z");
}

.einez3bht {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M20 19H3v-4h13m-8 0v4M19 5c1.5.75 1.5 2.25 0 3s-1.5 2.25 0 3M3 2l19 19");
}

.ft5dv1b6b {
  fill: none;
}

</style>
