<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="jwxopqbcf"/><path class="c6m3wvrui"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:motorola-mobile-assistant" /></template>
<style>
.c6m3wvrui {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.148 16.037a8 8 0 0 0 1.6 9.024a8 8 0 0 0 8.527 1.81l9.68 9.68l4.596-4.596l-9.68-9.68a8 8 0 0 0-1.81-8.528a8 8 0 0 0-9.024-1.6l5.665 5.666l-3.889 3.89z");
}

.jwxopqbcf {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M45.138 20.07A21.5 21.5 0 0 1 45.5 24a21.5 21.5 0 0 1-.362 3.93m-9.02-21.69a21.5 21.5 0 0 1 5.559 5.522M27.6 45.196a21.5 21.5 0 0 1-3.6.304A21.5 21.5 0 0 1 2.5 24A21.5 21.5 0 0 1 24 2.5a21.5 21.5 0 0 1 3.781.335m13.896 33.403a21.5 21.5 0 0 1-5.71 5.623");
}

</style>
