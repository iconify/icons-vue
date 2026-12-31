<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="df1hxjj1u"/><path class="xolgn9bzz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:panel-bottom-open-duocolor-sharp" /></template>
<style>
.df1hxjj1u {
  stroke-opacity: 0.4;
  d: path("m15 11l-3-3l-3 3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xolgn9bzz {
  d: path("M4 4h16v16H4Zm0 11h16");
}

</style>
