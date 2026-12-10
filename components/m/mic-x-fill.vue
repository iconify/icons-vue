<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path clip-rule="evenodd" class="anjilacqd"/><path class="gza-6gb3k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:mic-x-fill" /></template>
<style>
.anjilacqd {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M5 5C5 2.7909 6.7909 1 9 1L9 1C11.2091 1 13 2.7909 13 5L13 11C13 13.2091 11.2091 15 9 15L9 15C6.7909 15 5 13.2091 5 11Z");
  stroke: none;
}

.gza-6gb3k {
  d: path("M15.9291 12C15.4439 15.3923 12.5265 18 9 18C5.134 18 2 14.866 2 11M9 18L9 22M5 22L13 22M16 2L22 8M22 2L16 8");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
