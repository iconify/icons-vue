<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_rw_pg3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:thumbs-down-off-sharp" /></template>
<style>
.b_rw_pg3y {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6.6569 2L22 2L22 14L18.6569 14M15.6 15.6L14 22L9 22L8 14L2 14L5.2727 5.2727M16 11.3431L16 2M1.7071 1.7071L22.2929 22.2929");
}

</style>
