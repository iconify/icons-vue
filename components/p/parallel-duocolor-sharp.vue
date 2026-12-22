<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sef7m6heo"/><path class="mh8nqjbsx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:parallel-duocolor-sharp" /></template>
<style>
.mh8nqjbsx {
  d: path("m3 9l6-6m2 10l6-6m-2 14l6-6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.sef7m6heo {
  stroke-opacity: 0.4;
  d: path("M5 3h4v4m4 0h4v4m0 4h4v4");
}

</style>
