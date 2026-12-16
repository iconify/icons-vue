<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="lfqefhb0a"/><path class="m645n0qgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:webassembly" /></template>
<style>
.lfqefhb0a {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 9.5v29a4 4 0 0 0 4 4h29a4 4 0 0 0 4-4v-29a4 4 0 0 0-4-4H28.202q.008.098.01.199c0 2.338-1.893 4.241-4.24 4.241S19.73 8.047 19.73 5.699c0-.067.006-.133.009-.199H9.5a4 4 0 0 0-4 4m32.208 24.44h-6.163");
}

.m645n0qgw {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m29.98 38.481l4.608-13.911l4.608 13.911M28.917 24.57L25.44 38.481L21.962 24.57l-3.478 13.911l-3.478-13.911");
}

</style>
