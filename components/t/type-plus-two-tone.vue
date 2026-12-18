<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="s9pg1ebbx"/><path class="mvd0ddb6b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:type-plus-two-tone" /></template>
<style>
.mvd0ddb6b {
  d: path("M19 14L19 20M16 17L22 17");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s9pg1ebbx {
  stroke-opacity: 0.4;
  d: path("M2 6L2 5C2 3.8954 2.8954 3 4 3L16 3C17.1046 3 18 3.8954 18 5L18 6M10 3L10 21M6 21L14 21");
}

</style>
