<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="imaynn-qj"/><path class="ia0yk9hsu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:studocu" /></template>
<style>
.ia0yk9hsu {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M29.934 42.5c6.85 0 12.402-5.553 12.402-12.403s-5.553-12.402-12.402-12.402l3.205 11.048a1.222 1.222 0 0 1-1.173 1.563h-13.9l-2.859 10.656a1.222 1.222 0 0 0 1.18 1.538z");
}

.imaynn-qj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M18.066 5.5c-6.85 0-12.402 5.553-12.402 12.403s5.552 12.403 12.402 12.403l-3.205-11.05a1.222 1.222 0 0 1 1.173-1.562h13.9l2.859-10.656a1.222 1.222 0 0 0-1.18-1.538z");
}

</style>
