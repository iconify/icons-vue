<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ktfh_-2rr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:seesaw" /></template>
<style>
.ktfh_-2rr {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 11L22 5M12 8L16.79 16.7817C17.0435 17.2465 17.0333 17.8105 16.763 18.2657C16.4928 18.7209 16.0026 19 15.4732 19L8.5268 19C7.9974 19 7.5072 18.7209 7.237 18.2657C6.9667 17.8105 6.9565 17.2465 7.21 16.7817L12 8");
}

</style>
