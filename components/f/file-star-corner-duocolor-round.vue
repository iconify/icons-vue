<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z6mu33b_w"/><path class="q7ab3pq_a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-star-corner-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.q7ab3pq_a {
  d: path("M13 3H9a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h1.854M19 11.301V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4");
}

.z6mu33b_w {
  stroke-opacity: 0.4;
  d: path("m18 15.3l.9 1.8l2.1.3l-1.5 1.5l.3 1.8l-1.8-.9l-1.8.9l.3-1.8l-1.5-1.5l2.1-.3Z");
}

</style>
