<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xb8mxjjgv"/><path class="jy7jg2_hx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:code-playhead-fill" /></template>
<style>
.jy7jg2_hx {
  d: path("M6 3L2 7L6 11M18 3L22 7L18 11M2 18L6 18M12 18L22 18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xb8mxjjgv {
  fill: currentColor;
  d: path("M9 14C11.2091 14 13 15.7909 13 18C13 20.2091 11.2091 22 9 22C6.7909 22 5 20.2091 5 18C5 15.7909 6.7909 14 9 14Z");
  stroke: none;
}

</style>
