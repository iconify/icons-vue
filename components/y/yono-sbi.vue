<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="kvp1h43na"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:yono-sbi" /></template>
<style>
.kvp1h43na {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M25.192 45.5c11.854-.659 20.93-10.811 20.272-22.676S34.662 1.874 22.808 2.534C10.954 3.193 1.878 13.345 2.536 25.21c.608 10.944 9.338 19.682 20.272 20.29V27.57a3.586 3.586 0 1 1 2.384 0z");
}

</style>
