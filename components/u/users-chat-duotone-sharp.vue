<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="v4xp2r2nd"/><path class="jr4uhmbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:users-chat-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jr4uhmbqj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 12a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-1 9a3 3 0 0 1 6 0m7-9a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-1 9a3 3 0 0 1 6 0M12 7H8V3h8v4h-2l-2 3z");
}

.v4xp2r2nd {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 7H8V3h8v4h-2l-2 3Zm-8 5a2 2 0 1 1 3.999-.001A2 2 0 0 1 4 12m12 0a2 2 0 1 1 3.999-.001A2 2 0 0 1 16 12M3 21a3 3 0 1 1 6 0Zm12 0a3 3 0 1 1 6 0Z");
}

</style>
