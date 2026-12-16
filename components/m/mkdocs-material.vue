<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="cpk0fnbgt"/><path class="z8opisbzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:mkdocs-material" /></template>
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

.z8opisbzw {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24.5 33.5l-11-5.5V17zm5-2.349l-11-16.5zM13.5 17l5-2.349m11 16.5v-14zm0-14l5-2.349m0 0v14zm0 14.001l-5 2.349m-5 2.348l5-2.349m0-14l-6.462 4.308");
}

</style>
