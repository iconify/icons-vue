<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bm24oebjm"/><path class="ck2sl1nge"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:towel-duotone-sharp" /></template>
<style>
.bm24oebjm {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 5h10v15H7Z");
}

.ck2sl1nge {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 5v15h10V5M3 3v4m18-4v4M3 5h18M7 12h10M7 16h10");
}

.ft5dv1b6b {
  fill: none;
}

</style>
