<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c6sked75p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inner-shadow-round" /></template>
<style>
.c6sked75p {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v10a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Zm16.646-3H7a3 3 0 0 0-3 3v12.646M20.464 5H8a3 3 0 0 0-3 3v12.464M20.873 6H9.5A3.5 3.5 0 0 0 6 9.5v11.373M21 7H11a4 4 0 0 0-4 4v10");
}

</style>
