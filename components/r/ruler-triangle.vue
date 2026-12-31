<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="amzftob9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-triangle" /></template>
<style>
.amzftob9u {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 11l9.293 9.293c.26.26.076.707-.293.707H5a2 2 0 0 1-2-2V3c0-.369.446-.554.707-.293zM3 9h2m-2 4h4m-4 4h2");
}

</style>
