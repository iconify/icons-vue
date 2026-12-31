<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="q-n7k5byt"/><path class="nbsa08bfc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.nbsa08bfc {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 1.177-1.823M10 5h9a2 2 0 0 1 2 2v9M6 12h.01M15 9h.01M18 9h.01M18 12h.01M8 15h6M2 3l19 19");
}

.q-n7k5byt {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 5h9a2.003 2.003 0 0 1 2 2v9Zm8 14H5a2.003 2.003 0 0 1-2-2V7c0-.787.46-1.5 1.177-1.823Z");
}

</style>
