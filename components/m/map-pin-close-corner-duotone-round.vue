<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ko_zufbyd"/><path class="likqxqlps"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-close-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ko_zufbyd {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 16.019v.771c0 .156-.041.31-.111.449l-1.439 2.863l-.558.825C6.905 18.904 3 14.94 3 10a6.999 6.999 0 1 1 14 0a9.6 9.6 0 0 1-.212 2h-.773A4 4 0 0 0 12 16.019");
}

.likqxqlps {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.892 20.927C6.905 18.904 3 14.94 3 10a7 7 0 1 1 14 0q-.002.93-.175 1.811M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m8 7l4 4m0-4l-4 4");
}

</style>
