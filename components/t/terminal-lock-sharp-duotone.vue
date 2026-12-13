<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="qmy66kb_k"/><path class="d4sfo9bfe"/><path class="tl25mjbqc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:terminal-lock-sharp-duotone" /></template>
<style>
.d4sfo9bfe {
  fill: currentColor;
  d: path("M15 9L22 9L22 14L15 14Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qmy66kb_k {
  stroke-opacity: 0.4;
  d: path("M1.7191 4.7593L9.0001 11L1.6508 17.2993M19 19L10 19");
}

.tl25mjbqc {
  d: path("M15 9L22 9L22 14L15 14ZM16.5 9L16.5 7C16.5 5.8954 17.3954 5 18.5 5C19.6046 5 20.5 5.8954 20.5 7L20.5 9");
}

</style>
