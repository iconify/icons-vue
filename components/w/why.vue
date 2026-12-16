<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="wxsw4fbdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:why" /></template>
<style>
.wxsw4fbdt {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M20.105 9.463L24 2.5l3.895 6.963L34.75 5.38l-.108 7.978l7.977-.108l-4.082 6.855L45.5 24l-6.963 3.895l4.083 6.855l-7.978-.108l.108 7.978l-6.855-4.083L24 45.5l-3.895-6.963l-6.855 4.083l.108-7.978l-7.977.108l4.082-6.855L2.5 24l6.963-3.895L5.38 13.25l7.977.108l-.108-7.978z");
}

</style>
