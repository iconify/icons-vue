<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="awkzkabrt"/><path class="zx40-bqle"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:filimo" /></template>
<style>
.awkzkabrt {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M41.98 36.696L6.02 42.5v-37l35.96 5.804z");
}

.zx40-bqle {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m11.519 11.957l27.57 4.029v16.027l-27.57 4.03z");
}

</style>
