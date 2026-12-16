<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="ygucfu7zs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:real" /></template>
<style>
.ygucfu7zs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m13.965 10.442l-1.876-3.21H5.5l19.598 33.536l3.147-5.89L16.483 14.75h17.842l-3.418 5.127h5.303l3.418-5.127l2.872-4.308z");
}

</style>
