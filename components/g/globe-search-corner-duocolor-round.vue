<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vzu00yb7q"/><path class="gu61fbcys"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:globe-search-corner-duocolor-round" /></template>
<style>
.gu61fbcys {
  d: path("M20.807 10.139a9.002 9.002 0 1 0-10.668 10.668M12 3c-2.21 0-4 4.03-4 9c0 1.119.091 2.19.257 3.179M12 3c1.764 0 3.26 2.566 3.792 6.129M3 12h6.865");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.vzu00yb7q {
  stroke-opacity: 0.4;
  d: path("M18 18a2.828 2.828 0 1 1-4-4a2.828 2.828 0 0 1 4 4m0 0l2 2");
}

</style>
