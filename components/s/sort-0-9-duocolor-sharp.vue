<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h0aehgb6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sort-0-9-duocolor-sharp" /></template>
<style>
.h0aehgb6v {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m4 17l3 3l3-3m-3 3V4m8 2a2 2 0 1 1 4 0v2a2 2 0 1 1-4 0Zm0 10a2 2 0 1 0 4 0a2 2 0 0 0-4 0m4 0a5 5 0 0 1-2 4");
}

</style>
