<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drgofii5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-pdf-sharp" /></template>
<style>
.drgofii5o {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V3h8m6 6v2m-6-8l6 6m-6-6v6h6M3 21v-6m0 0h2c1.1 0 2 .9 2 2s-.9 2-2 2H3m7-4h1q3 0 3 3t-3 3h-1Zm7 6v-6h4m-4 3h3");
}

</style>
