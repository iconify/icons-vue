<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-fsmztlr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-download-fill" /></template>
<style>
.o-fsmztlr {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h1a3 3 0 0 1 3 3v1H3V7a3 3 0 0 1 3-3h1V3a1 1 0 0 1 2 0Zm-6 6h18v9a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3Zm9.707 9.707l3-3a.999.999 0 1 0-1.414-1.414L13 16.586V13a1 1 0 0 0-2 0v3.586l-1.293-1.293a.999.999 0 1 0-1.414 1.414l3 3a1 1 0 0 0 1.414 0");
}

</style>
