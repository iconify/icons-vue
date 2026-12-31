<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="p0n2-bbfg"/><path class="inqo7ze8s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:floor-lamp-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.inqo7ze8s {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 3h6l3 7H6zm3 7v11m-4 0h8");
}

.p0n2-bbfg {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m15 3l3 7H6l3-7Z");
}

</style>
