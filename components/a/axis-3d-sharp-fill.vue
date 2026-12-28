<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wvocc7bbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:axis-3d-sharp-fill" /></template>
<style>
.wvocc7bbd {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 2L8 16L22 16M4.7071 5.2929L8 2L11.2929 5.2929M18.7071 12.7071L22 16L18.7071 19.2929M8 16L2 22M2 17L2 22L7 22");
}

</style>
