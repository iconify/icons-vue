<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sv1icwb3s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tools-sharp" /></template>
<style>
.sv1icwb3s {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 9a4.743 4.743 0 0 1 6-6l-2 2l3 3l2-2a4.743 4.743 0 0 1-6 6l-6 6a2.121 2.121 0 1 1-3-3ZM3 3l3 3m12 9l2 2a2.121 2.121 0 1 1-3 3l-2-2Z");
}

</style>
