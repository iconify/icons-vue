<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abohfkhwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:monitor-2-off-sharp" /></template>
<style>
.abohfkhwc {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M17 17L2 17L2 3L3 3M7.6569 3L22 3L22 17.3431M12 17L12 21M7 21L17 21M1.7071 1.7071L22.2929 22.2929");
}

</style>
