<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ci8m93rcw"/><path class="pccdlyjhu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-image-duotone" /></template>
<style>
.ci8m93rcw {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m10 4l2 2h7a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2Z");
}

.ft5dv1b6b {
  fill: none;
}

.pccdlyjhu {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 6h7a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5zM3 18l3-3a1.414 1.414 0 0 1 2 0l1 1a1.414 1.414 0 0 0 2 0l3-3a1.414 1.414 0 0 1 2 0l5 5M7 10a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
