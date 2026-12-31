<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jx2spf54p"/><path class="xsd4depsm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ring-duocolor-round" /></template>
<style>
.jx2spf54p {
  stroke-opacity: 0.4;
  d: path("M12 9L7.78 5.625a.895.895 0 0 1-.073-1.332l1-1A1 1 0 0 1 9.414 3h5.172a1 1 0 0 1 .707.293l1 1a.895.895 0 0 1-.074 1.332z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xsd4depsm {
  d: path("M6 15a6 6 0 1 0 12 0a6 6 0 0 0-12 0");
}

</style>
