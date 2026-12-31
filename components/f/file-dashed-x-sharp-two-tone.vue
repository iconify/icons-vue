<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tqwy6lbqx"/><path class="aa5s-gbfn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-dashed-x-sharp-two-tone" /></template>
<style>
.aa5s-gbfn {
  d: path("M13.7071 15.7071L20.2929 22.2929M20.2929 15.7071L13.7071 22.2929");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tqwy6lbqx {
  stroke-opacity: 0.4;
  d: path("M4 7L4 2L10.5 2M20 8L14 2L14 8ZM11 22L4 22L4 17M4 14.5L4 9.5");
}

</style>
