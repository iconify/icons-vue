<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a6uki8byl"/><path class="w-4gzh6rl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hiking-duocolor-round" /></template>
<style>
.a6uki8byl {
  stroke-opacity: 0.4;
  d: path("M13 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.w-4gzh6rl {
  d: path("M11 9H9a2 2 0 0 0-2 2v1a2 2 0 0 0 2 2h2zm0 5l2 3v4m-2-7l-3 7m3-11l3 3h3m0-3v11");
}

</style>
