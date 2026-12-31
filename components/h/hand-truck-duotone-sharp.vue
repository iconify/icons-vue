<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ose4-mtjy"/><path class="o87rmzbiz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hand-truck-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.o87rmzbiz {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h2l5.298 14.127m2.575 1.17l7.49-2.808M9 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0m4.34-5.15l7.491-2.809l-2.809-7.49l-7.49 2.809z");
}

.ose4-mtjy {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13.341 13.85l-2.809-7.49l7.49-2.809l2.809 7.49Z");
}

</style>
