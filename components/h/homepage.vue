<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="nt6xq7znk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:homepage" /></template>
<style>
.nt6xq7znk {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35.75 8.25a2.5 2.5 0 0 1 5 0m0 0v10.5m-5-10.5v34m-28.5-34a2.5 2.5 0 0 1 2.5-2.5m-2.5 2.5v34m2.5-36.5h28.5m-21.5 28.018l4.5-4.018l14.5 12.5m-24-12h5m0 0v3.518m-5-3.518v7.982m0 0l-4.5 4.018m33.5-23.5h-5");
}

</style>
