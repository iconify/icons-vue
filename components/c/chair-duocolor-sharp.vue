<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="bfn1vsbfa"/><path class="gjod9-oeu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chair-duocolor-sharp" /></template>
<style>
.bfn1vsbfa {
  stroke-opacity: 0.4;
  d: path("M7 13L8 3h8l1 10");
}

.gjod9-oeu {
  d: path("M5 13h14v4H5Zm2 4v4m10-4v4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
