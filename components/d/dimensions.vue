<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbzc7kbbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:dimensions" /></template>
<style>
.dbzc7kbbj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 13C10 11.3431 11.3431 10 13 10L19 10C20.6569 10 22 11.3431 22 13L22 19C22 20.6569 20.6569 22 19 22L13 22C11.3431 22 10 20.6569 10 19ZM10 4L22 4M4 10L4 22M2 10L6 10M2 22L6 22M10 2L10 6M22 2L22 6");
}

</style>
