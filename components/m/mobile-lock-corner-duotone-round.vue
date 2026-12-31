<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="g9zmsacty"/><path class="cm73x6b-y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-lock-corner-duotone-round" /></template>
<style>
.cm73x6b-y {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.981 20.476A4 4 0 0 1 9 21H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h2a4 4 0 0 1 4 4v4.529M15 19a2 2 0 0 1 2-2h2a2 2 0 1 1 0 4h-2a2 2 0 0 1-2-2m1-2v-1a2 2 0 1 1 4 0v1");
}

.ft5dv1b6b {
  fill: none;
}

.g9zmsacty {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M11.639 16.29q-.282.556-.443 1.159l-.707 2.156l.027.056l.465.815A4 4 0 0 1 9 21H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h2a4 4 0 0 1 4 4v4.529h-.983l-.017.005Z");
}

</style>
