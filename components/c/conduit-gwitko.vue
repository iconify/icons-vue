<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="n1o-zc46s"/><path class="hypoyygis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:conduit-gwitko" /></template>
<style>
.hypoyygis {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35.255 24L23.623 35.632a3 3 0 0 0 4.244 4.244L41.62 26.122a3 3 0 0 0 0-4.244L27.867 8.124a3.001 3.001 0 0 0-4.244 4.244z");
}

.n1o-zc46s {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M18 24L6.368 35.632a3 3 0 0 0 4.243 4.244l13.755-13.754a3 3 0 0 0 0-4.244L10.61 8.124a3.001 3.001 0 0 0-4.243 4.244z");
}

</style>
