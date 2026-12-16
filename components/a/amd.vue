<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="zv3_rbbqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:amd" /></template>
<style>
.zv3_rbbqv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m33.25 33.25l9.25 9.25v-37h-37l9.25 9.25h18.5zm-18.5 0V19.186l-9.229 9.228L5.5 42.5l14.085-.022l9.228-9.228z");
}

</style>
