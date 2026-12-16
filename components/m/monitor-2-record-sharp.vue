<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="b64nzlj2w"/><path class="bw1ubuhjt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:monitor-2-record-sharp" /></template>
<style>
.b64nzlj2w {
  d: path("M11 3L2 3L2 17L22 17L22 14M12 17L12 21M7 21L17 21M18 3C20.2091 3 22 4.7909 22 7C22 9.2091 20.2091 11 18 11C15.7909 11 14 9.2091 14 7C14 4.7909 15.7909 3 18 3Z");
}

.bw1ubuhjt {
  fill: currentColor;
  d: path("M18 6C18.5523 6 19 6.4477 19 7C19 7.5523 18.5523 8 18 8C17.4477 8 17 7.5523 17 7C17 6.4477 17.4477 6 18 6Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
