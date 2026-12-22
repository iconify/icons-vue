<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rwv5ytb5v"/><path class="rw4xicbhu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-off-duocolor" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rw4xicbhu {
  d: path("M12 4h7a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707L17 9m-2.936 3.064a1 1 0 0 0-.064.35v4.968a1 1 0 0 1-.553.894l-2.553 1.277A.618.618 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1h1");
}

.rwv5ytb5v {
  stroke-opacity: 0.4;
  d: path("m4 2l14 14");
}

</style>
