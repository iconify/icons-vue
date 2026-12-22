<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="eoyxtub-j"/><path class="odthb3bgb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:broom-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.eoyxtub-j {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18 21H6a2.235 2.235 0 0 1-2-3.236l2.553-5.106A3 3 0 0 1 9.236 11h5.528a3 3 0 0 1 2.683 1.658L20 17.764A2.234 2.234 0 0 1 18 21");
}

.odthb3bgb {
  d: path("M13 12a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm-4 5a1 1 0 0 1 2 0v3a1 1 0 0 1-2 0Zm4 0a1 1 0 0 1 2 0v3a1 1 0 0 1-2 0Z");
}

</style>
