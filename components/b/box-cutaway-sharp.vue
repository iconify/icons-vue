<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gccekib0d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:box-cutaway-sharp" /></template>
<style>
.gccekib0d {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2L22 6.8477L22 17.1523L12 22L2 17.1523L2 6.8477L12 2ZM12 7L17 9.5L17 14.5L12 17L7 14.5L7 9.5L12 7ZM12 7L12 12L7 14.5M12 12L17 14.5M7 9.5L2 6.8477M17 9.5L22 6.8477M12 17L12 22");
}

</style>
