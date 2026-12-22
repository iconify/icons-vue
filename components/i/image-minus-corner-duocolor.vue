<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tk5lf8bih"/><path class="z6uq2ob5u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-duocolor" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tk5lf8bih {
  stroke-opacity: 0.4;
  d: path("M15 17h6");
}

.z6uq2ob5u {
  d: path("M12.355 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v8M3 16l4-4a1.415 1.415 0 0 1 2 0l2.675 2.675M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
