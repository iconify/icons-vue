<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="dad51x6bs"/><path class="wnecq7bhl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-pause-corner-duotone" /></template>
<style>
.dad51x6bs {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 6c-1.005.002-2.998 1.995-3 3c-.002-1.005-1.995-2.998-3-3c1.005-.002 2.998-1.995 3-3c.002 1.005 1.995 2.998 3 3m-9 7a2 2 0 0 1 2-2h8q.31 0 .606.094l-.296.933A4.03 4.03 0 0 0 12 15v6H5a2 2 0 0 1-2-2Z");
}

.ft5dv1b6b {
  fill: none;
}

.wnecq7bhl {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 21H5a2 2 0 0 1-2-2v-6a2 2 0 0 1 2-2h8q.318.001.606.094M9 11V9m-2 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m7 12v6m4-6v6");
}

</style>
