<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="o084xsy5v"/><path class="ewt0izihf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-close-corner-duotone-sharp" /></template>
<style>
.ewt0izihf {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 17H7l-4 4V3h18v9m-5 4l4 4m0-4l-4 4");
}

.ft5dv1b6b {
  fill: none;
}

.o084xsy5v {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M16.015 12A4 4 0 0 0 12 16.019V17H7l-4 4V3h18v9.12a4 4 0 0 0-1-.12Z");
}

</style>
