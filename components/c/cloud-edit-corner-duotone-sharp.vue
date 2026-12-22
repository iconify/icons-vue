<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qj88wgyhi"/><path class="os9kfzp_u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-edit-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.os9kfzp_u {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 19H7A5 5 0 0 1 7 9c1.912-6.693 10.223-6.072 10.949.987M14 21v-3l4-4l3 3l-4 4Z");
}

.qj88wgyhi {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 9c1.912-6.693 10.223-6.072 10.949.986l-.112.014c-.174 0-.346.023-.517.052l-.365.042l-.323.14a4 4 0 0 0-1.464.934l-4 4A4 4 0 0 0 10 18v1H7A5 5 0 0 1 7 9m7 9l4-4l3 3l-4 4h-3Z");
}

</style>
