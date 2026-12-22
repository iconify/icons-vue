<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vvbdsqbqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-info-corner-fill-round" /></template>
<style>
.vvbdsqbqg {
  fill: currentColor;
  d: path("M4 7a5 5 0 1 1 10.001.001A5 5 0 0 1 4 7m11 10.692V21a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1a7 7 0 0 1 .363-2.226a6.99 6.99 0 0 1 5.703-4.711a6.99 6.99 0 0 1 6.769 3.079a1 1 0 0 1 .165.55M18 14h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2m1 4v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0");
}

</style>
