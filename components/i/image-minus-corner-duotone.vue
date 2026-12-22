<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hr3plvscx"/><path class="ys1-kwbui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hr3plvscx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 5v8h-6a3.998 3.998 0 0 0-2.645 7v1H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2");
}

.ys1-kwbui {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.355 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v8M3 16l4-4a1.415 1.415 0 0 1 2 0l2.675 2.675M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m3 9h6");
}

</style>
