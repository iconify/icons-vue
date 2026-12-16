<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="ss-ykr10r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:lorien" /></template>
<style>
.ss-ykr10r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.425 24c2.524 10.051 12.449 15.687 21.28 16.78C4.37 43.22 17.492 8.65 18.586 2.762C20.181 13.864 48.36 18.49 29.728 37.067");
}

</style>
