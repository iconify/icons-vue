<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="cbjzfyb8z"/><path class="m3sf_-slo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:mysql" /></template>
<style>
.cbjzfyb8z {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.497 42.498c-1-2-2-2.5-4.5-4c-2-1-3-2-4.5-3.5c2.5 0 5 0 7.5-.5c-2.5-3-5.5-5.5-9-6c-4.5-10-9.5-19-20-20c0 0-4.306-3.83-6.306-2.83c-1 1.5 2.306 5.83 2.306 5.83c.5 3.5 2 6 4 8c-2 5-2 9.5 2 12.5c1.5-.5.5-4.5 1.5-7c1.5 4 3 7.5 6 10");
}

.m3sf_-slo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.497 11.498c1 .25 1.25 0 1.5 1.5");
}

</style>
