<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fbz7fwesp"/><path class="d54qcz3cw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:jacket-duotone-sharp" /></template>
<style>
.d54qcz3cw {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 3L5 5L3 15l4 1v5h10v-5l4-1l-2-10l-3-2M7 13v3m10-3v3M8 3l4 6l4-6Zm4 6v12");
}

.fbz7fwesp {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M8 3h8l3 2l2 10l-4 1v5H7v-5l-4-1L5 5Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
