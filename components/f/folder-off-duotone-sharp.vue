<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="s7rj3_3-b"/><path class="jn6f18yer"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-off-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jn6f18yer {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 6h9v10m-2 4H3V4m6 0h1l2 2M2 3l19 19");
}

.s7rj3_3-b {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 20H3V4Zm2-4L9 4h1l2 2h9Z");
}

</style>
