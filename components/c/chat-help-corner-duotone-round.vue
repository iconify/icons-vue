<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hw0rodbbb"/><path class="z9vgsteol"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-help-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hw0rodbbb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 3h10a4 4 0 0 1 4 4v3.343h-.982a6.01 6.01 0 0 0-7.55 3.32c-.439 1.025-.63 2.245-.347 3.337H9c-1.055 0-2.225.228-3 1l-1 1c-.738.738-2-.524-2-2V7a4 4 0 0 1 4-4");
}

.z9vgsteol {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 17H9c-1.281 0-2.36.36-3 1l-1 1c-.738.738-2-.524-2-2V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v3.343M16 16a2 2 0 1 1 2 2m0 3h.01");
}

</style>
