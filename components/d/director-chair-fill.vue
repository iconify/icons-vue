<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nxba-ybsz"/><path class="h4i1cpb3f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:director-chair-fill" /></template>
<style>
.h4i1cpb3f {
  d: path("M3 13L21 13M6 13L18 21M18 13L6 21");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.nxba-ybsz {
  fill: currentColor;
  d: path("M4 13L4 5C4 3.3431 5.3431 2 7 2L17 2C18.6569 2 20 3.3431 20 5L20 8L20 13L18 13L18 8L6 8L6 13L4 13Z");
  stroke: none;
}

</style>
