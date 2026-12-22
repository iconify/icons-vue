<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="now253bdc"/><path class="ujqnicoem"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-duocolor" /></template>
<style>
.now253bdc {
  stroke-opacity: 0.4;
  d: path("M12 3v18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ujqnicoem {
  d: path("M21 12v5.491a2 2 0 0 1-1.45 1.923l-5.415 1.548a1 1 0 0 1-.275.038h-3.72a1 1 0 0 1-.275-.038l-5.414-1.548A2 2 0 0 1 3 17.491V6.51a2 2 0 0 1 1.45-1.923l5.415-1.548A1 1 0 0 1 10.14 3h3.72a1 1 0 0 1 .275.038l5.414 1.548A2 2 0 0 1 21 6.509zM6 7h.01");
}

</style>
