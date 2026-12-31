<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="s0ona50wp"/><path class="niz94qbmg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:floor-lamp-duocolor-sharp" /></template>
<style>
.niz94qbmg {
  d: path("M9 3h6l3 7H6z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s0ona50wp {
  stroke-opacity: 0.4;
  d: path("M12 10v11m-4 0h8");
}

</style>
