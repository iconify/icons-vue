<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="e4-7kmbsp"/><path class="fn7uboyfs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tent-tree-duocolor" /></template>
<style>
.e4-7kmbsp {
  stroke-opacity: 0.4;
  d: path("m20 8l.859 6.01A.867.867 0 0 1 20 15h-4a.867.867 0 0 1-.859-.99L16 8a.566.566 0 0 1-.486-.857l1.971-3.286a.6.6 0 0 1 1.03 0l1.97 3.286A.566.566 0 0 1 20 8m-2 7v6");
}

.fn7uboyfs {
  d: path("m3 21l7-14m3 14L6 7M3 21h18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
