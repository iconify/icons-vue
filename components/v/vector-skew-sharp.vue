<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fmx34e-bq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-skew-sharp" /></template>
<style>
.fmx34e-bq {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 2L12 2L12 7L7 7L7 2ZM17 2L22 2L22 7L17 7L17 2ZM12 17L17 17L17 22L12 22L12 17ZM2 17L7 17L7 22L2 22L2 17ZM12 4.5L17 4.5M18.6667 7L15.3333 17M12 19.5L7 19.5M5.3333 17L8.6667 7");
}

</style>
