<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ky_vtacta"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:forklift-round" /></template>
<style>
.ky_vtacta {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 18v-5a2 2 0 0 1 2-2h9v7m-7 0h3m-4-7V6a2 2 0 0 1 2-2h.84a2 2 0 0 1 1.736 1.008L14 11M3 18a2 2 0 1 0 4 0a2 2 0 0 0-4 0m7 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8-14v14a2 2 0 0 0 2 2h1m-7-9h4");
}

</style>
