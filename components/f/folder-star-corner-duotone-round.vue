<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gf3zdmjpg"/><path class="dj7dbxb7g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-star-corner-duotone-round" /></template>
<style>
.dj7dbxb7g {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.49 20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2h5a4 4 0 0 1 4 4v1.837M18 15.3l.9 1.8l2.1.3l-1.5 1.5l.3 1.8l-1.8-.9l-1.8.9l.3-1.8l-1.5-1.5l2.1-.3Z");
}

.ft5dv1b6b {
  fill: none;
}

.gf3zdmjpg {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 6h5a4 4 0 0 1 4 4v1.837h-.988a4.003 4.003 0 0 0-5.351 1.249a1 1 0 0 1-.598.419a4 4 0 0 0-2.394 1.67a4 4 0 0 0-.626 2.849c.047.297-.043.599-.243.823c-.199.222-.31.51-.31.808V20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5Zm6.9 11.1l2.1.3l-1.5 1.5l.3 1.8l-1.8-.9l-1.8.9l.3-1.8l-1.5-1.5l2.1-.3l.9-1.8Z");
}

</style>
