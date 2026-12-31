<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="unay9r_4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:meta-duocolor-round" /></template>
<style>
.unay9r_4u {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 10.4c1.3-1.56 2.7-4.6 4.6-4.6c2.7 0 4.4 2.8 4.4 7.2c0 3-.6 5.2-2.2 5.2c-2 0-5.2-5.88-6.8-7.8c-1.3-1.56-2.7-4.6-4.6-4.6C4.7 5.8 3 8.6 3 13m0 0c0 3 .6 5.2 2.2 5.2c2 0 5.2-5.88 6.8-7.8");
}

</style>
