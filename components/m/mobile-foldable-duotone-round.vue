<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="nh1t630ee"/><path class="udwpmj78z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.nh1t630ee {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 16.737a3 3 0 0 1-2.176 2.885l-4.555 1.301a2 2 0 0 1-.549.077h-3.44q-.28 0-.549-.077l-4.555-1.301A3 3 0 0 1 3 16.737V7.263a3 3 0 0 1 2.176-2.885l4.555-1.301Q9.999 3 10.28 3h3.44q.28 0 .549.077l4.555 1.301A3 3 0 0 1 21 7.263Z");
}

.udwpmj78z {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M21 12v4.737a3 3 0 0 1-2.176 2.885l-4.555 1.301a2 2 0 0 1-.55.077H10.28a2 2 0 0 1-.55-.077l-4.554-1.301A3 3 0 0 1 3 16.737V7.263a3 3 0 0 1 2.176-2.885L9.73 3.077A2 2 0 0 1 10.28 3h3.439a2 2 0 0 1 .55.077l4.554 1.301A3 3 0 0 1 21 7.263zM6 7h.01M12 3v18");
}

</style>
