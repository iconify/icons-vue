<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_foxkb9v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:gradient-sharp" /></template>
<style>
.p_foxkb9v {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h18v18H3Zm3 4a1 1 0 1 0 2 0a1 1 0 0 0-2 0m0 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0m0 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0m5.5-7.5a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01m-.51 5a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01M17 7h.01M17 12h.01M17 17h.01");
}

</style>
