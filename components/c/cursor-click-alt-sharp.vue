<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ccgsyfxts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-click-alt-sharp" /></template>
<style>
.ccgsyfxts {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m11 11l9 3l-2 1l3 3l-3 3l-3-3l-1 2zm-5 0H3m8-5V3M7 7L5 5m10 2l2-2M7 15l-2 2");
}

</style>
