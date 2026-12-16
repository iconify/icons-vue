<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="no_bo_6yp"/><path class="tln5l_rqo"/><path class="gt3abxblh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:verified-apps" /></template>
<style>
.gt3abxblh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m17.041 18.822l4.655 4.655l9.111-9.111");
}

.no_bo_6yp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M34.235 27.406V43.5L24 38.661L13.765 43.5V27.406");
}

.tln5l_rqo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M31.82 4.5H16.18L8.359 18.045L16.18 31.59h15.64l7.821-13.545z");
}

</style>
