<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u8v18nblj"/><path class="rwbmsebbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bottle-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.rwbmsebbi {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 7V3h4v4c0 2 3 3 3 6v8H7v-8c0-3 3-4 3-6m0 0h4m-7 7h10");
}

.u8v18nblj {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 3h4v4h-4ZM7 14h10v7H7Z");
}

</style>
