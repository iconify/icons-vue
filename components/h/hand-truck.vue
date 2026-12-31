<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="by2uv0b6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hand-truck" /></template>
<style>
.by2uv0b6n {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h.614a2 2 0 0 1 1.873 1.298l4.81 12.83m2.576 1.17l7.49-2.81M9 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8.086-6.554l2.81-1.054a1 1 0 0 0 .584-1.287l-2.106-5.618a1 1 0 0 0-1.288-.585l-5.618 2.106a1 1 0 0 0-.585 1.288l2.107 5.618a1 1 0 0 0 1.287.585z");
}

</style>
