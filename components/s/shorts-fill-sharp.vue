<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s4ea95c4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shorts-fill-sharp" /></template>
<style>
.s4ea95c4f {
  fill: currentColor;
  d: path("M18 4a1 1 0 0 1 1 1v3H5V5a1 1 0 0 1 1-1Zm1.344 6l2.614 8.713A1 1 0 0 1 21 20h-7a1 1 0 0 1-.928-.629L12 16.693l-1.072 2.678A1 1 0 0 1 10 20H3a.997.997 0 0 1-.958-1.287L4.656 10Z");
}

</style>
