<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k82vd-iih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-lock-corner-sharp" /></template>
<style>
.k82vd-iih {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 21H4V5h16v4M4 9h16M8 3v2m8-2v2m-1 12h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

</style>
