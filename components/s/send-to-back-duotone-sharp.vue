<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u6e-5obju"/><path class="hfhk31zbd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:send-to-back-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hfhk31zbd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h7v7H3Zm11 11h7v7h-7Zm0-6h2v2m-6 6H8v-2");
}

.u6e-5obju {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 3h7v7H3Zm11 11h7v7h-7Z");
}

</style>
