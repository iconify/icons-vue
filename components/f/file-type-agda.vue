<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="y2awtwbrk"/><path class="nxx0p9b3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-agda" /></template>
<style>
.nxx0p9b3e {
  fill: none;
  stroke: var(--svg-color--d2d2d2, #d2d2d2);
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--0-78px, 0.78px);
  d: path("m24.14 5.2l-8.64 8.64m12.96-6.49l-4.32 4.33m4.31-6.48l-4.31 4.32M13.34 5.2L9.02 9.52M15.5 5.2l-4.32 4.32m0-4.32l-8.64 8.64h4.31v4.32c0 4.75 3.9 8.64 8.64 8.64s8.64-3.89 8.64-8.64v-4.32l4.31-4.32");
}

.y2awtwbrk {
  fill: var(--svg-color--d2d2d2, #d2d2d2);
  d: path("M8.31 11.03a.6.6 0 0 1-.59.59a.6.6 0 0 1-.57-.59a.6.6 0 0 1 .57-.58a.6.6 0 0 1 .6.58m2.15 0a.6.6 0 0 1-.59.59a.6.6 0 0 1-.58-.59a.6.6 0 0 1 .58-.58a.6.6 0 0 1 .59.58");
}

</style>
