<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="vymozwbci"/><path class="le5ei-bcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:collabora-online" /></template>
<style>
.le5ei-bcz {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m9.456 34.605l9.36-9.36a1.73 1.73 0 0 0 .003-2.446l-.003-.004l-9.36-9.36z");
}

.vymozwbci {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m9.456 34.605l8.54 8.45a1.48 1.48 0 0 0 2.11 0l18-18a1.49 1.49 0 0 0 .003-2.107l-.003-.003l-18-18A1.49 1.49 0 0 0 18 4.932l-.013.013l-8.5 8.5");
}

</style>
