<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iafjytjbn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:university" /></template>
<style>
.iafjytjbn {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m20 6l-7.649 2.868a1 1 0 0 1-.702 0L4 6l7.649-2.868a1 1 0 0 1 .702 0zM3 21h18M20 6v3M6 12v5m4-5v5m4-5v5m4-5v5");
}

</style>
