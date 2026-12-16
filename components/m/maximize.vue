<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="jat2pebzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:maximize" /></template>
<style>
.jat2pebzd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23.823 7.671v17.065H6.758c-.99 0-1.485-1.197-.785-1.896L21.926 6.886c.7-.7 1.897-.204 1.897.785m0 33.716V24.323h17.064c.99 0 1.485 1.196.785 1.896L25.72 42.172c-.7.7-1.896.205-1.896-.785M29.433 5.5v6.461h6.461v6.461h6.461V5.5z");
}

</style>
