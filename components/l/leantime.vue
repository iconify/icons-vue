<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="o60_7xfpm"/><path class="q_ifzmbcn"/><path class="t24tkbbfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:leantime" /></template>
<style>
.o60_7xfpm {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 45.5A21.5 21.5 0 1 1 45.5 24");
}

.q_ifzmbcn {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 11v14h9m8.5 0h4m-4-1v1m4 0v-1M24 41.5v4");
}

.t24tkbbfd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 41.5A17.5 17.5 0 1 1 41.5 24");
}

</style>
