<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wby26obif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:jet-fighter-sharp" /></template>
<style>
.wby26obif {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2L14.6 7.4L14.6 9.4L22 14.4L22 16L14.6 16L14.6 18.6L18 20.6L18 22L6 22L6 20.6L9.4 18.6L9.4 16L2 16L2 14.4L9.4 9.4L9.4 7.4ZM22 10L22 19M2 10L2 19");
}

</style>
