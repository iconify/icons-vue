<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gvn3lplna"/><path class="ioizl11hp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hiking-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gvn3lplna {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M9 9h2v5H9a2 2 0 0 1-2-2v-1a2 2 0 0 1 2-2");
}

.ioizl11hp {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 9H9a2 2 0 0 0-2 2v1a2 2 0 0 0 2 2h2zm0 5l2 3v4m-2-7l-3 7m3-11l3 3h3m0-3v11M13 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
