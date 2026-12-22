<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pw8rnb_fw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-edit-corner-sharp" /></template>
<style>
.pw8rnb_fw {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.414 20.593C6.505 18.485 3 14.681 3 10a7 7 0 1 1 14 0M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m6 12v-3l4-4l3 3l-4 4Z");
}

</style>
