<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vl-s__0xr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:box-face-left-sharp" /></template>
<style>
.vl-s__0xr {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 6.8477L12 12L12 22L2 17.1523ZM6.0499 4.8844L12 2L22 6.8477L22 17.1523L15.4362 20.3342M14.6668 10.626L22 6.8477");
}

</style>
