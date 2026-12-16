<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="lyhwgvpzt"/><path class="j951gky2f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:open-streaming-platform" /></template>
<style>
.j951gky2f {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m11 24l-2-2v4z");
}

.lyhwgvpzt {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M14.5 24.5v-6h-10v11h13m12-11h-11V24h11v5.5h-4m7 0v-11h11v7h-7m-16 2h2v2h-2z");
}

</style>
