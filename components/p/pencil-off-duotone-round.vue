<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="yjmoox1vh"/><path class="i_cabgn6m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pencil-off-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.i_cabgn6m {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m4 16l5.5-5.5M13 7l1-1a2.828 2.828 0 1 1 4 4l-1 1m-3.5 3.5L8 20m0 0H4v-4M2 3l19 19");
}

.yjmoox1vh {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12.5 7.5L14 6a2.828 2.828 0 1 1 4 4l-1.5 1.5Zm1 7L8 20H4v-4l5.5-5.5Z");
}

</style>
