<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="l_0n3dstb"/><path class="hrbxyqbnk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:person-hiking-sharp-fill" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.hrbxyqbnk {
  fill: currentColor;
  d: path("M12 7H6C5.4477 7 5 7.4477 5 8V14C5 14.5523 5.4477 15 6 15H11L12 7ZM15 3C15 4.1046 14.1046 5 13 5C11.8954 5 11 4.1046 11 3C11 1.8954 11.8954 1 13 1C14.1046 1 15 1.8954 15 3Z");
  stroke: none;
}

.l_0n3dstb {
  d: path("M18 12L14.5 12L12 8L11 14L13 17.5L14.0179 22.8118M18 8L18 23M8.8913 17.5145L8 19L5.8504 22.4738");
}

</style>
