<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w05z6o6ou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:history-x-sharp-fill" /></template>
<style>
.w05z6o6ou {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2.4508 8.8672L2.2352 9.8437C2.0789 10.5518 2 11.2748 2 12C2 17.5228 6.4772 22 12 22H13M22 13V12C22 6.4772 17.5228 2 12 2C9.241 2 6.6046 3.1399 4.7147 5.1499L4.2582 5.6354M3.4346 1.4564L4.0714 5.9149L8.5301 5.2781M12 5V12H18M15.707 15.707L22.293 22.293M22.293 15.707L15.707 22.293");
}

</style>
