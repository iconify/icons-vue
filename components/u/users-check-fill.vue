<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="odcpeib0e"/><path class="odzcghb0k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:users-check-fill" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.odcpeib0e {
  d: path("M18.333 13.471C20.554 14.409 22 16.589 22 19L22 20C22 20.552 21.552 21 21 21M16 6L18 8.25L22 3.75");
}

.odzcghb0k {
  fill: currentColor;
  d: path("M8 12L10 12C13.866 12 17 15.134 17 19L17 20C17 21.105 16.105 22 15 22L3 22C1.895 22 1 21.105 1 20L1 19C1 15.134 4.134 12 8 12ZM13 6C13 8.209 11.209 10 9 10C6.791 10 5 8.209 5 6C5 3.791 6.791 2 9 2C11.209 2 13 3.791 13 6Z");
  stroke: none;
}

</style>
