<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lqpyqgj7w"/><path class="xg35_mb8o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.lqpyqgj7w {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 5h7a4 4 0 0 1 4 4v6q0 .455-.101.899Zm7.899 13.899A4 4 0 0 1 17 19H7a4 4 0 0 1-4-4V9c0-1.313.636-2.537 1.716-3.284Z");
}

.xg35_mb8o {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M17.899 18.899q-.435.1-.899.101H7a4 4 0 0 1-4-4V9c0-1.36.679-2.561 1.716-3.284M10 5h7a4 4 0 0 1 4 4v6q-.001.464-.101.899M6 12h.01M15 9h.01M18 9h.01M18 12h.01M8 15h6M2 3l19 19");
}

</style>
