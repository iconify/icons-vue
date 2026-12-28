<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="aguziqb4p"/><path class="ld80-fbvi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:table-arrow-right-fill" /></template>
<style>
.aguziqb4p {
  fill: currentColor;
  d: path("M6 3L18 3C19.6569 3 21 4.3431 21 6L21 9L3 9L3 6C3 4.3431 4.3431 3 6 3Z");
  stroke: none;
}

.ld80-fbvi {
  d: path("M11 21L6 21C4.3431 21 3 19.6569 3 18L3 6C3 4.3431 4.3431 3 6 3L18 3C19.6569 3 21 4.3431 21 6L21 11M3 9L21 9M3 15L11 15M9 9L9 21M15 18L21 18M18 15L21 18L18 21");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
