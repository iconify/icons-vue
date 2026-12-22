<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="toxp3xbeb"/><path class="vda1ofb2h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inboxes-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.toxp3xbeb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 9h5l2 2h4l2-2h5v12H3Z");
}

.vda1ofb2h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 9l2-6h14l2 6v12H3zm0 0h5l2 2h4l2-2h5M3 15h5l2 2h4l2-2h5");
}

</style>
