<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="t0s76tbyf"/><path class="oxs06acls"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:network-hub-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.oxs06acls {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 12a3 3 0 1 0 6 0a3 3 0 0 0-6 0M3 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m0 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0M17 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m0 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0M9.879 9.879L7 7m2.879 7.121L7 17m7.121-7.121L17 7m-2.879 7.121L17 17");
}

.t0s76tbyf {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5a2 2 0 1 1 3.999-.001A2 2 0 0 1 3 5m14 0a2 2 0 1 1 3.999-.001A2 2 0 0 1 17 5m-8 7a3 3 0 1 1 6 0a3 3 0 0 1-6 0m-6 7a2 2 0 1 1 3.999-.001A2 2 0 0 1 3 19m14 0a2 2 0 1 1 3.999-.001A2 2 0 0 1 17 19");
}

</style>
