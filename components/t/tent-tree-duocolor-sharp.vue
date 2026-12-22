<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a9sar1i3h"/><path class="fn7uboyfs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tent-tree-duocolor-sharp" /></template>
<style>
.a9sar1i3h {
  stroke-opacity: 0.4;
  d: path("m18 3l3 5h-1l1 7h-6l1-7h-1zm0 12v6");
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
