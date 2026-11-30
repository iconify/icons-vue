<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z5f5noeyu"/><path class="hw4a_v2yp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:line-dot-left-horizontal-duotone" /></template>
<style>
.hw4a_v2yp {
  d: path("M12 12L22 12");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.z5f5noeyu {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M13 12C13 15.3137 10.3137 18 7 18C3.6863 18 1 15.3137 1 12C1 8.6863 3.6863 6 7 6C10.3137 6 13 8.6863 13 12Z");
  stroke: none;
}

</style>
