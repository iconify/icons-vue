<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zg4-odx4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:text-to-music-sharp" /></template>
<style>
.zg4-odx4f {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 5L2 2L8 2L8 5M5 2L5 10M2.5 9L7.5 9M11 5L22 5L22 22L5 22L5 12M11.5 14C12.6046 14 13.5 14.8954 13.5 16C13.5 17.1046 12.6046 18 11.5 18C10.3954 18 9.5 17.1046 9.5 16C9.5 14.8954 10.3954 14 11.5 14ZM13.5 16L13.5 9L17.5 11L17.5 14");
}

</style>
