<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="q7sip3boa"/><circle class="u4s6-9f0u"/><circle class="agobv66_w"/><path class="mrpigpbjb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:vodafone-mytone" /></template>
<style>
.agobv66_w {
  cx: 28.5px;
  cy: 25.5px;
  r: 3px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.mrpigpbjb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21 39.5h6m-4.5-14V16l9-3v12.5");
}

.q7sip3boa {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35.5 39.5c0 2.216-1.784 4-4 4h-15c-2.216 0-4-1.784-4-4v-31c0-2.216 1.784-4 4-4h19z");
}

.u4s6-9f0u {
  cx: 19.5px;
  cy: 25.5px;
  r: 3px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
