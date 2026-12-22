<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="s3oncgb_c"/><path class="j037-5d7r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inboxes-duocolor" /></template>
<style>
.j037-5d7r {
  d: path("m3 9l1-3c.5-1.5 1-3 2-3h12c1 0 1.5 1.5 2 3l1 3v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s3oncgb_c {
  stroke-opacity: 0.4;
  d: path("M3 9h4c.64 0 1.36.36 2 1s1.36 1 2 1h2c.64 0 1.36-.36 2-1s1.36-1 2-1h4M3 15h4c.64 0 1.36.36 2 1s1.36 1 2 1h2c.64 0 1.36-.36 2-1s1.36-1 2-1h4");
}

</style>
