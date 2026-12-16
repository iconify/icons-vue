<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="otczkpbqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:clock-fast" /></template>
<style>
.otczkpbqm {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 4C10.1255 0.9058 15.9275 1.4563 19.3975 5.2712C22.8675 9.086 22.8675 14.914 19.3975 18.7288C15.9275 22.5437 10.1255 23.0942 6 20M3 8L6 8M2 12L7 12M3 16L6 16M12 6L12 12L17 12");
}

</style>
