<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="jt-wu5b0s"/><path class="dp51ijdeo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:soap-duotone-sharp" /></template>
<style>
.dp51ijdeo {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m13.823 11.553l2.013 4.025a2 2 0 0 1-.895 2.684l-5.009 2.504a2 2 0 0 1-2.683-.894l-4.025-8.05a2 2 0 0 1 .895-2.684l5.009-2.504a2 2 0 0 1 2.683.894zm-5.858-.984l.715-.357a1 1 0 0 1 1.342.447l2.236 4.472a1 1 0 0 1-.447 1.342l-.716.358m0 0l-.715.357a1 1 0 0 1-1.342-.447L6.802 12.27a1 1 0 0 1 .447-1.342l.716-.357M14.2 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m3.1 6.2a1.85 1.85 0 1 0 3.7 0a1.85 1.85 0 0 0-3.7 0M21 3h-.01");
}

.ft5dv1b6b {
  fill: none;
}

.jt-wu5b0s {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13.823 11.553l2.013 4.025a2 2 0 0 1-.895 2.684l-5.009 2.504a2 2 0 0 1-2.683-.894l-4.025-8.05a2 2 0 0 1 .895-2.684l5.009-2.504a2 2 0 0 1 2.683.894Z");
}

</style>
