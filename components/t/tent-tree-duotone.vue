<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ddwvjmbhx"/><path class="pvcw5jppn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tent-tree-duotone" /></template>
<style>
.ddwvjmbhx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m20 8l.859 6.01A.87.87 0 0 1 20 15h-4a.868.868 0 0 1-.859-.99L16 8a.568.568 0 0 1-.486-.857l1.972-3.286a.6.6 0 0 1 1.028 0l1.972 3.286A.568.568 0 0 1 20 8M8 11l5 10H3Z");
}

.ft5dv1b6b {
  fill: none;
}

.pvcw5jppn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 21l7-14m3 14L6 7M3 21h18M20 8l.859 6.01A.867.867 0 0 1 20 15h-4a.867.867 0 0 1-.859-.99L16 8a.566.566 0 0 1-.486-.857l1.971-3.286a.6.6 0 0 1 1.03 0l1.97 3.286A.566.566 0 0 1 20 8m-2 7v6");
}

</style>
