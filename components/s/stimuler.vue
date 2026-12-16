<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="cpk0fnbgt"/><path class="egvjbsb9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:stimuler" /></template>
<style>
.cpk0fnbgt {
  cx: 24px;
  cy: 24px;
  r: 21.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.egvjbsb9m {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.88 45.4V33.29c-.87-.18-1.37-.7-1.46-1.35l-.04-2.88L12.17 33l-2.39-3.62L24.31 17.1l5.02 7.61l-2.96 1.42l-.02 5.36c.12.96-.54 1.57-1.47 1.86l-.01 12.13m6.68-21.746l-5.45-8.21c.946-2.963 4.07-4.585 7.052-3.994c3.144.623 5.286 3.656 4.884 6.757c-.413 3.183-3.06 5.515-6.486 5.447");
}

</style>
