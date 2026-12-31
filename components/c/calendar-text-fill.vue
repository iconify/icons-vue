<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwvf-rbkb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-text-fill" /></template>
<style>
.cwvf-rbkb {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h1a3 3 0 0 1 3 3v1H3V7a3 3 0 0 1 3-3h1V3a1 1 0 0 1 2 0Zm-6 6h18v9a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3Zm13 3H8a1 1 0 0 0 0 2h8a1 1 0 0 0 0-2m-8 4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2Z");
}

</style>
