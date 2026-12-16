<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw0moabys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-point-x-sharp" /></template>
<style>
.aw0moabys {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 6L14 6L14 12L8 12L8 6ZM2 18L2 17C2 13 4.5 9 8 9M14 9C18 9 22 7 22 3L22 2M15.7071 14.7071L22.2929 21.2929M22.2929 14.7071L15.7071 21.2929");
}

</style>
