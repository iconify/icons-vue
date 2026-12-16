<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="f7njolbad"/><path class="u7czbubsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:rev" /></template>
<style>
.f7njolbad {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23.319 11.299L9.107 35.915a.787.787 0 0 0 .68 1.18h28.425a.787.787 0 0 0 .681-1.18L24.681 11.299a.787.787 0 0 0-1.362 0");
}

.u7czbubsy {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m23.174 19.88l-6.402 11.09a.954.954 0 0 0 .826 1.43h12.804a.954.954 0 0 0 .826-1.43l-6.402-11.09a.954.954 0 0 0-1.652 0");
}

</style>
