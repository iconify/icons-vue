<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lsxaf93ca"/><path class="q3cnkesxd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-turn-up-right-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.lsxaf93ca {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M11 14c-3 0-6 4-8 7c1-8 3-13 8-13h2V3l8 8l-8 8v-5Z");
}

.q3cnkesxd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21c2-3 5-7 8-7h2v5l8-8l-8-8v5h-2c-5 0-7 5-8 13");
}

</style>
