<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ch26unbae"/><path class="ouo8w83vy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-circle-heart-corner-duocolor-sharp" /></template>
<style>
.ch26unbae {
  stroke-opacity: 0.4;
  d: path("M18 16.75c-.75-1.5-3-1.5-3 0s3 3 3 3s3-1.5 3-3s-2.25-1.5-3 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ouo8w83vy {
  d: path("M12.044 20.944A8.94 8.94 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.934-4.419");
}

</style>
