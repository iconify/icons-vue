<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="fbe3alblb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:calibre" /></template>
<style>
.fbe3alblb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 5.75h9v36.5h-9zM22 42.25V9.75h-7.5m7.5 32.5h-7.5m-9-34.5h9m-9 32.5h9m13-35l4.5 36m-9.4-35l4.5 36m.4-37l-4.9 1m4.9.98l-4.9 1m4.5 34.02l4.9-1m0-1.98l-4.9 1M16 13.25h4.5m-4.5 26h4.5m17-22.5l5 24m-12.387-22.5l5 24m-5-24l7.387-1.5m-2.387 25.5l7.387-1.5");
}

</style>
