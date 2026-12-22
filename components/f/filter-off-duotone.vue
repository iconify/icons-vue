<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hafk0vmys"/><path class="gsuickbyd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-off-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gsuickbyd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707L17 9m-2.936 3.064a1 1 0 0 0-.064.35v4.968a1 1 0 0 1-.553.894l-2.553 1.277A.618.618 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1h1M4 2l14 14");
}

.hafk0vmys {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M14 12.414v4.968a1 1 0 0 1-.553.894l-2.553 1.277a.62.62 0 0 1-.601-.028A.62.62 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1h1l8.064 8.064a1 1 0 0 0-.064.35M17 9l-5-5h7a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707Z");
}

</style>
