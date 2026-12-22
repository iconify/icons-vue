<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qi24k7b1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inbox-round" /></template>
<style>
.qi24k7b1t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 12l2-6c.5-1.5 1.5-2 3-2h8c1.5 0 2.5.5 3 2l2 6v4a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4zm0 0h3c1.28 0 2.36.36 3 1s1.72 1 3 1s2.36-.36 3-1s1.72-1 3-1h3");
}

</style>
